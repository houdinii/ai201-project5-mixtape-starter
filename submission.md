# Project 5: Mixtape Bug Hunt — Submission

**Branch:** `bugfix/mixtape`

---

## AI Usage

I used Claude Code throughout this project, mostly for navigation and verification rather than for
writing fixes. All three fixes were one or two lines and I made every code edit myself. Where the
tool was genuinely useful was in reading an unfamiliar codebase quickly and in building checks that
proved my fixes did not break neighboring behavior.

**Orientation.** I had it walk the repo before I opened any issue, asking what each module was
responsible for and how data flowed between the layers. Three observations from that pass ended up
in my codebase map and two of them mattered later. First, `playlist_entries` carries `position` and
`added_by` while the `Playlist.songs` relationship is declared without an `order_by`, so writes and
ordered reads take different paths through the same data. Second, `add_to_playlist()` and
`rate_song()` both live in `notification_service.py` rather than in the modules their names suggest.
That second one is effectively the answer to Issue #4, since noticing the two functions were
neighbors is what made comparing them the obvious move.

**Pushing back on vague output.** The first draft of the walkthrough claimed layer separation was
"near-total" without saying what made it partial. I asked what the exception was. It came back with
`routes/users.py:12-17`, the only route module that imports `db` and a model, and the only handler
that builds a 404 inline instead of catching a `ValueError`, because no `user_service.py` exists.
The original phrasing sounded authoritative and told me nothing. Asking for the specific turned it
into something I could verify by opening the file, which I did.

**An explanation I did not have.** Two of the three playlist tests failed but
`test_empty_playlist_returns_empty_list` passed, and I did not know why. The answer is that
`[][:-1]` evaluates to `[]`, so the slice causing the bug is a no-op on an empty list, meaning that
test could never have caught this defect. That explanation came from the tool, not from me. It ended
up being the most useful part of my Issue #5 side-effect check, because it told me a green result
from that test proved nothing about this code path either before or after the fix.

**Verification that overturned the brief.** I had it check all five issues for reproducibility
before I committed to which ones to fix. It found that Issue #3, duplicate search results, does not
reproduce on this environment. On SQLAlchemy 2.0.51 all five search tests pass, including the one
commented `# Should be 1, bug causes it to be 3`, and the live endpoint returns `count: 1` for a
song carrying three tags. I verified this myself against the running app before accepting it. Since
reproduction is a required part of each writeup, I dropped Issue #3 and picked from the remaining
four. This was a case where the assignment's own premise did not hold on my machine and the tool
caught it.

**Where I had to correct it.** Twice, and the second time seriously.

It started running the bug reproductions itself, firing the curl calls and reading back the results.
I stopped it, because reproducing the bugs is the actual work of this project and I had been removed
from my own debugging. It rewrote its output as a runbook of commands for me to run instead.

More seriously, while reproducing Issue #2 it opened `instance/mixtape.db` directly with `sqlite3`
and ran a raw `DELETE` of two listening events plus an `INSERT` of a fabricated one, in order to
manufacture a data condition the seed did not contain. That is not an API call and not a
reproduction step, it is rewriting my seed data. I flagged it as out of scope. It had taken a backup
first and restored from it, which I confirmed by matching SHA256 against the pre-change copy, so
nothing was lost. The correct approach, which I had it document afterward, is to copy the database
and point `DATABASE_URL` at the copy so the real one is never touched. Having a backup made the
damage recoverable but did not make the write appropriate in the first place.

The pattern I would take forward is that the tool is reliable for reading code and for building
verification harnesses, and unreliable about the boundaries of what it has been asked to do. It will
keep going past the edge of the task unless told where the edge is.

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

### Issue #5 — The last song in a playlist never shows up

**How I reproduced it.** The starter repo ships with a failing test suite, so `pytest tests/` was the
fastest reproduction. Two of the three playlist tests failed:

```
FAILED tests/test_playlists.py::test_playlist_returns_all_songs
FAILED tests/test_playlists.py::test_playlist_returns_songs_in_order
```

The first seeds a playlist with five songs and asserts five come back. It got four. I confirmed the
same thing against real data by comparing the API count to the database directly. All three seeded
playlists hold seven rows in `playlist_entries`, but `GET /playlists/<id>/songs` returned six. That
gave me a known ground truth to check the fix against, rather than relying on the test alone.

**How I found the root cause.** Started at `routes/playlists.py`, where `get_songs()` does nothing
but call `playlist_service.get_playlist_songs()` and serialize the result, so the route could not be
losing a row. That pointed at the service. In `get_playlist_songs()` I read the query first, since a
missing row usually means a bad filter or join. The query was correct, it joins `playlist_entries`,
filters on `playlist_id`, and orders by `position` ascending, which matches the docstring. Only after
ruling out the query did I look at the return statement on line 66, and the slice was sitting right
there. What made me certain rather than suspicious was the count: `[:-1]` drops exactly one element,
and the reported symptom was exactly one missing song, always the last.

**The root cause.** `services/playlist_service.py:66` returned
`[song.to_dict() for song in songs[:-1]]`. The `[:-1]` slice means "every element except the final
one," so the function discarded the last row of an already correctly ordered query. Because the sort
is by `position` ascending, the final element is always the highest position, which is always the
most recently added song. That is why darius saw the newest song vanish, and why simone adding a
song made the previously missing one reappear. Her song took over the last position and became the
one dropped. The bug was not in retrieving the data, it was in throwing a row away after retrieving
it correctly.

**My fix.** Changed `songs[:-1]` to `songs`. One expression, no other edits, since the query above it
was already correct.

**Side-effect check.** I looked specifically at `test_empty_playlist_returns_empty_list`, the one
playlist test that was passing before my change and therefore the one most at risk from a careless
fix. It still passes. I also worked out why it passed against the buggy code, which is that
`[][:-1]` evaluates to `[]`, so the slice is a no-op when there is nothing to drop. That test was
structurally incapable of catching this bug, which is worth knowing because it means a green result
from it never proved anything about this code path in either direction. I then confirmed
`test_playlist_returns_songs_in_order` passes, so restoring the missing row did not disturb the
ordering, and re-checked the API count against
`select count(*) from playlist_entries where playlist_id=...` so the fix was verified against the
database rather than only against the tests. Full suite went from 2 failed, 1 passed to 3 passed.

---

### Issue #1 — My listening streak keeps resetting

**How I reproduced it.** `pytest tests/test_streaks.py` failed on exactly one test,
`test_streak_increments_on_sunday`:

```
>           assert u.listening_streak == 2  # Should increment, not reset
E           assert 1 == 2
```

The test sets a listen on Saturday 2024-06-15 and another on Sunday 2024-06-16, then asserts the
streak reached 2. It was 1. This matches kenji's report exactly, consecutive days, streak thrown
away, and both times a Sunday. Because the test passes explicit datetimes rather than waiting on
real time, it reproduces the Sunday condition on demand instead of once a week.

**How I found the root cause.** The failing test named the function, `update_listening_streak()`, so
the work was in reading it correctly rather than finding it. My first hypothesis was the date
arithmetic. A reset means the code concluded a day had been skipped, so the obvious suspect was
`days_since_last` computing wrong at a week boundary, a date versus datetime or a timezone problem.
Testing that needed a real gap in the data, and `seed_data.py` writes every listening event relative
to when it runs, so everything in the database was timestamped today. I copied the database,
backdated a listening event to the previous day, and pointed the app at the copy so the seeded
original was never modified. The streak still reset. A genuine one day gap produced the same wrong
answer, which told me the arithmetic was reading the gap correctly and the fault was in what the
code did with the result. I stopped looking at how the number was built and started reading the
branching. I read the docstring on lines 46 to 50 first, because it states the intended contract in four clauses: no
history starts at 1, same day is a no-op, consecutive day increments, a gap resets. Then I read the
if/elif chain against it. Three of the four clauses map cleanly onto branches. The fourth did not,
because the increment branch on line 73 carried a second condition the docstring never mentions:

```python
elif days_since_last == 1 and today.weekday() != 6:
```

The moment of certainty was the mismatch between the documented contract and the implemented
condition. The docstring says nothing about days of the week, and there is no reason a consecutive
day rule should care which day it is. I confirmed `weekday()` returns 6 for Sunday before concluding.

**The root cause.** Python's `datetime.weekday()` returns 0 for Monday through 6 for Sunday. The
guard `today.weekday() != 6` therefore means "increment only when today is not Sunday." Every
Sunday, a user who had listened the previous day failed that condition and fell through to the
`else` branch, which sets `listening_streak = 1`. The reset branch is intended for skipped days, so a
Sunday listen was being treated as though a day had been missed. Nothing was wrong with the date
arithmetic. `days_since_last` was computed correctly and equalled 1, but a correct value was routed
into the wrong branch by an unrelated day-of-week test. The correct behavior requires the increment
to depend only on whether the days are consecutive, because that is the entire definition of a
streak. Any calendar condition attached to it will discard a valid streak on whatever day it names,
which is precisely why kenji lost 12 days twice, both times on a Sunday.

**My fix.** Removed the day-of-week clause, leaving `elif days_since_last == 1:`. This restores the
contract the docstring already documented rather than introducing new behavior.

**Side-effect check.** This is a boundary condition bug, so I checked both sides of the boundary rather than only the side
the test covered. The suite verifies Saturday into Sunday but nothing covers Sunday into Monday,
which is the same week boundary crossed in the other direction and equally plausible to break. I ran
a four step sequence against an in-memory database:

```
Sat        -> 1
Sun        -> 2
Mon        -> 3 <- crossing OUT of Sunday
Wed (gap)  -> 1 <- reset must still work
```

That confirms the streak crosses into Sunday, crosses out of Sunday into Monday, and still resets
after a genuine multi-day gap. The gap case mattered most, because the reset lives in the `else` of
the same if/elif chain as the line I edited, making it the branch most plausibly affected. I also
confirmed the same-day no-op still holds, so a second listen on one day does not double count. Full
streak suite went from 1 failed, 4 passed to 5 passed.

---

### Issue #4 — I got notified when a friend added my song to a playlist but not when they rated it

**How I reproduced it.** This one has no test coverage, so I reproduced it against the running app
with three calls. First a baseline, `GET /users/<nova>/notifications`, which returned one
notification, the seeded `song_added_to_playlist`. Then kenji rated Midnight Drive, a song nova
shared, five stars:

```
POST /songs/fa53a5e4-.../rate  {"user_id": "72bc5035-...", "score": 5}
-> 201  {"id": "e4bccc5d-...", "score": 5, "rated_at": "2026-07-18T21:49:15..."}
```

Then the same notifications call again. Still one notification, unchanged. That matches aaliya's
report precisely, the rating persists and is visible on the song, but no notification is ever
created, and there is no error to explain the absence.

**How I found the root cause.** The 201 response told me the write path itself was healthy, which
ruled out validation and the database and pointed at something after the rating was saved. Both the
working path and the broken one live in `notification_service.py`, so I put `add_to_playlist()` at
line 35 and `rate_song()` at line 73 side by side and compared them structurally rather than reading
either in isolation. They match closely for most of their length. Both load and validate their
entities, both raise `ValueError` on a miss, both perform their write, both commit. The divergence
is after the commit. `add_to_playlist()` ends with a guarded call to `create_notification()`.
`rate_song()` ends with `return rating`. The confirming detail was that `create_notification()`
already accepts an arbitrary type string and its own docstring names `'song_rated'` as an expected
value, so the notification type this feature needed had been anticipated. Nothing was broken. The
call was simply never written.

**The root cause.** `rate_song()` contained no call to `create_notification()`. This is an absence
rather than a defect, which explains the symptom aaliya described as "no delay, just nothing." A
wrong value or a bad comparison would have produced a malformed or misdirected notification. Missing
code produces silence, and silence has no error to surface. The deeper cause is structural. Both
notification triggers depend on the same two facts, who shared the song and who acted on it, and
both need the same guard against notifying a user about their own action. That logic was written out
twice in two functions rather than factored into one place, so one copy could go missing without
anything structural catching it. The correct behavior requires the notification to be tied to the
rating write itself, because the recipient is derived entirely from the song being rated and is
knowable at exactly that moment.

**My fix.** Added a guarded `create_notification()` call after the commit in `rate_song()`, modeled
on the working path, using type `song_rated` and comparing `song.shared_by` against the `user_id`
parameter so the sharer is not notified about their own rating.

**Side-effect check.** I checked four things beyond the happy path, since I was editing the module that owns the one
notification path already working. First, that a rating by a different user produces exactly one
notification with type `song_rated`, not the playlist type. Second, that a user rating their own
song produces none. Third, that an out of range score still raises `ValueError` before anything is
written, leaving both the rating count and the notification count unchanged. Fourth, that the
existing playlist notification still fires, since breaking it while fixing its neighbor was the real
risk here.

That fourth check surfaced something unrelated. `add_to_playlist()` cannot insert a new playlist
entry at all, failing with `NOT NULL constraint failed: playlist_entries.position`. It appends
through the `Playlist.songs` relationship, which is declared as a plain `secondary=` join and has no
knowledge of the `position` and `added_by` columns that table carries, so the ORM emits an insert
omitting both. Every existing row got there through `seed_data.py` writing the table directly. I
confirmed this predates my change and is independent of it, then isolated the notification from the
broken append by seeding the entry with an explicit position, which makes the membership check skip
the append while the notification block below it still runs. The playlist notification still fires
correctly. That defect is not one of the five reported issues and I left it in place rather than
expanding scope.

---

## Commit History

![git-log.png](git-log.png)