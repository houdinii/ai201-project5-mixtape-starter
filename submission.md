# Project 5: Mixtape Bug Hunt — Submission

**Branch:** `bugfix/mixtape`

---

## AI Usage

<!-- TODO — write last, but capture instances in EVIDENCE.md as they happen.
     Rubric needs:
       - at least 2 specific uses during codebase navigation or debugging (what was asked, what it explained)
       - at least 1 instance of verifying AI output, or the AI being incomplete and being course-corrected
       - specific enough that it couldn't be mistaken for "I used AI to help with code"
-->

---

## Codebase Map

*Written during orientation, before any bug investigation. Expanded working notes in
`codebase_walkthrough.md`.*

Mixtape is a Flask JSON API with no UI and no root route, so blueprints mount only at `/songs`,
`/playlists`, `/users`, and `/feed`, so a 404 at `/` is expected behavior rather than a fault. (The instructions
slightly ambiguous, and I initially expected an app to live at '/' before I started digging in.)

### Main files and what each one does

**`app.py`** — application factory. `create_app()` configures SQLite, registers the four blueprints
with their URL prefixes, and calls `db.create_all()`. The `db = SQLAlchemy()` object is created at
module scope and imported by `models.py` and every service. That module-level singleton is why the
app has to be started with `flask run` rather than `python app.py`, which would import it twice. This
is a common pattern seen in other Flask apps as well.

**`models.py`** — seven entities (`User`, `Tag`, `Song`, `ListeningEvent`, `Rating`, `Playlist`,
`Notification`) and three association tables (`friendships`, `song_tags`, `playlist_entries`). Every
model carries its own `to_dict()`, so serialization is the model layer's job. Two details shape
everything above it:

- `playlist_entries` is not a plain join table. It carries `position` and `added_by`. But the
  `Playlist.songs` relationship is declared without an `order_by`, so it cannot see position. That
  gives two access paths to the same data: the ORM relationship for membership tests and appends,
  and a direct query against the join table when order matters.
- `User.listening_streak` is a stored column while `ListeningEvent` is the full play history, and
  nothing reconciles the two. The streak is a cached state that is written on each listen and read
  back verbatim. It is never recomputed from the event log. I have a feeling this will come up later
  in the process.

**`routes/`** — four blueprints, fourteen endpoints. Handlers parse JSON, check that required fields
are present, call exactly one service function, serialize, and translate errors. Services raise
`ValueError`; routes catch it and return 404 on GETs, 400 on POSTs. There are no custom exception
classes, so the status code comes from which route caught the error rather than from the error
itself.

**`services/`** — one module per feature area, holding all business logic and importing nothing from
Flask. `streak_service` records listening events and advances or resets the streak.
`feed_service` builds the "listening now" feed against a 24-hour `RECENT_THRESHOLD` constant and
dedupes to the most recent event per friend, with `get_activity_feed()` as the deliberately
unfiltered sibling. `search_service` matches a query against song title and artist. `playlist_service`
creates playlists and performs the position-ordered read of their contents. `notification_service`
owns `create_notification()` plus the write paths for playlist additions and ratings.

**`seed_data.py`** — populates 5 users, 13 songs, 3 playlists of 7 entries each, 11 listening events,
and the friendship graph. The listening timestamps are relative to when the seed runs.

**`tests/`** — three pytest modules covering three of the five services, run with `pytest tests/`.
Every module is built the same way. An `app` fixture calls `create_app()` with
`{"TESTING": True, "SQLALCHEMY_DATABASE_URI": "sqlite:///:memory:"}`, creates the schema, yields
inside an app context, and drops it afterward, so each test gets a clean in-memory database. That
config override is exactly the seam `create_app(config=None)` exists to provide. A second fixture
then seeds the specific data shape that module needs, and the tests themselves call service
functions directly rather than going through HTTP, so they test the service layer in isolation
without touching the routes.

- `test_streaks.py` calls `update_listening_streak()` with hand constructed UTC datetimes rather
  than real elapsed time, which is how it can test multi day behavior instantly. Five tests cover
  the streak contract clause by clause: a new user starting at 1, incrementing across consecutive
  days, not double counting two listens on the same day, resetting after a skipped day, and
  incrementing across a Saturday into a Sunday. Its `user` fixture creates a single bare `User`.
- `test_search.py` seeds three songs chosen to vary on one axis, tag count. One song has no tags,
  one has a single tag, one has three. Tags are attached with raw `song_tags.insert()` statements
  rather than through the relationship. The five tests check that a basic query matches on artist,
  that a query returns an empty list on no match, and that each of the three songs appears exactly
  once in results regardless of how many tags it carries.
- `test_playlists.py` seeds one playlist holding five songs, inserting `playlist_entries` rows
  directly with explicit `position` values 1 through 5. Three tests check that all five songs come
  back, that they come back in position order, and that an empty playlist returns an empty list
  rather than raising.

`feed_service` and `notification_service` have no test coverage at all.

### Data flow: a friend adds your song to a playlist

`POST /playlists/<playlist_id>/songs` with `{song_id, added_by}` reaches `add_song()` in
`routes/playlists.py`, which rejects the request with a 400 if either field is missing and otherwise
calls `notification_service.add_to_playlist()`. That function loads the song, the adding user, and
the playlist, raising `ValueError` if any is absent. It appends the song to `playlist.songs` which is guarded
by a membership check so re-adding is a no-op, which writes the row into `playlist_entries`, then
commits. It then compares `song.shared_by` against the adding user, and when they differ calls
`create_notification()` to insert a `song_added_to_playlist` row addressed to the original sharer,
with the message body rendered in full at creation time. The sharer retrieves it through
`GET /users/<id>/notifications` → `notification_service.get_notifications()`, with the newest first.

Reading the playlist back is handled by a different module: `GET /playlists/<playlist_id>/songs` goes
to `playlist_service.get_playlist_songs()`, which joins `Song` to `playlist_entries`, filters to the
playlist, and orders by `position` ascending.

### Patterns I noticed

- **Routes are uniformly thin, with one exception.** Every handler delegates immediately to a
  service, except `GET /users/<user_id>`, which queries the `User` model directly because no
  `user_service.py` exists. It is the only route module that imports `db` or a model, and the only
  handler that builds its 404 inline rather than by catching a `ValueError`.
- **Module names don't tell you where writes happen.** `add_to_playlist()` and `rate_song()` both
  live in `notification_service`, so `routes/playlists.py` imports its write path from one module
  and its read paths from another.
- **Transaction ownership is inconsistent.** `update_listening_streak()` mutates the user without
  committing and leaves that to its caller, while every other mutating service function commits
  itself.
- **Derived state is cached rather than recomputed**, as described above for streaks. This is a code smell.
- **Ordering lives in the join table, not in the relationship.** This, too, feels like a code smell.

---

## Root Cause Analysis

<!-- One `### Issue #N — <title>` per bug, each with all five fields as sub-headings:
     How I reproduced it / How I found the root cause / The root cause / My fix / Side-effect check.
     Target: 4 entries (3 required + 1 stretch). -->

---

## Regression Test

<!-- Stretch. Name the test, what behavior it verifies, and why it would have failed
     against the buggy code. Both halves are required for the point. -->

---

## Commit History

<!-- Screenshot of `git log --oneline` on bugfix/mixtape. -->