# PR Response Doc — CineLog Watchlist Feature

This document records my responses to the six review comments left by
`@dev-lead` on the watchlist PR (`feature/watchlist` -> `main`), plus the two
stretch features I added. For each comment I note what I changed, why, and how
I verified it.

---

## Comment 1 — Rename `save_to_watchlist()` -> `add_to_watchlist()`

**What I did:**
Renamed the service function in `services/watchlist_service.py` and updated the
only call site, in `routes/watchlist/watchlist.py` (both the `import` line and
the call inside `add_film()`). This brings the watchlist in line with the
project's `verb_to_noun` convention documented in `CONTRIBUTING.md`
(`add_to_collection`, `remove_from_collection`, `get_collection`).

**How I verified:**
I did a project-wide search for `save_to_watchlist` and confirmed exactly two
references (the definition and the route import/call) before renaming, then
searched again afterward and got zero matches. I also imported the app and
listed the URL map to confirm the `/watchlist/<user_id>/add` route still
resolves, and the full test suite stays green.

---

## Comment 2 — Deduplication

**What I did:**
Added a duplicate guard to `add_to_watchlist()` that mirrors
`add_to_collection()` exactly: after the `FilmNotFoundError` check, it queries
`WatchlistEntry.query.filter_by(user_id=user_id, film_id=film_id).first()` and
raises a new `AlreadyInWatchlistError` if a row already exists. I also added a
DB-level `UniqueConstraint("user_id", "film_id", name="unique_user_film_watchlist")`
to `WatchlistEntry`, matching the constraint `CollectionEntry` already carries,
so the invariant is enforced at both layers. Finally I wired the route to catch
`AlreadyInWatchlistError` and return HTTP 409 (and `FilmNotFoundError` -> 404),
consistent with the collection endpoint.

**How I verified:**
I looked at `add_to_collection()` to confirm the pattern (app-level `.first()`
check that raises before insert, plus the model constraint). I then wrote a
smoke test: adding the same `(user, film)` twice raises
`AlreadyInWatchlistError` and the row count stays at 1, while a nonexistent film
still raises `FilmNotFoundError`. The dedup test in `tests/test_watchlist.py`
(`test_add_to_watchlist_duplicate_raises`) codifies this.

---

## Comment 3 — Missing test for nonexistent `film_id`

**What I did:**
Created `tests/test_watchlist.py` following the fixture and assertion structure
of `tests/test_collection.py`. The required test,
`test_add_to_watchlist_nonexistent_film_raises`, is the direct equivalent of
`test_add_to_collection_nonexistent_film_raises`: it uses the same `app`,
`sample_user`, and `sample_film` fixtures and asserts that adding an id that
isn't in the DB raises `FilmNotFoundError` (not a raw integrity error).

**How I verified:**
I used `test_add_to_collection_nonexistent_film_raises` as my model, including
its `"00000000-0000-0000-0000-000000000000"` fake id. I ran
`pytest tests/test_watchlist.py -v` (passes) and the full suite
`pytest tests/ -v` (all pass). Choosing the same UUID-string fake id was
deliberate: it works whether `film_id` is an integer (pre-rebase) or a UUID
(post-rebase), so the test survived the Comment 6 migration unchanged.

---

## Comment 4 — Default visibility (`public=True`)

**My position:**
I'm keeping the `public=True` default, but I'm making visibility an explicit
parameter on the endpoint so it's a choice we make on purpose instead of a
leftover default nobody looked at. That's the part of your comment I actually
agree with: the problem wasn't the value, it was that it was undocumented.

**Reasoning:**
CineLog is a community film app, not a private journal. The README builds the
whole thing around collections and the shared `average_rating`, and that rating
only means anything because people's activity is pooled and visible. A watchlist
is just "films I want to watch," which is exactly the kind of low-stakes thing
people are happy to let others see, the same way a public Letterboxd watchlist
works. If I default it to private, almost nobody flips the switch, and the social
side of the app (friends seeing what you plan to watch, recommending things back)
mostly never happens. Defaults decide behavior for most users, so I'd rather the
default point at what the product is actually for.

**Tradeoff acknowledged:**
The real cost is privacy. Some people will add a film without noticing it's
visible, and once it's public you can't truly un-share it, so that's a one-way
risk that private-by-default would avoid. I'm not waving that away: the answer is
the explicit `public` parameter, so a privacy-conscious client can send
`public=false` today with no schema change, and the decision is written down here
so it's reviewable. If we ever add a genuinely sensitive kind of list, I'd change
the default for that specific list instead of flipping it for everything.

---

## Comment 5 — Sort order (date-added vs. alphabetical)

**My position:**
You're right, and I switched `get_watchlist()` to newest-first
(`date_added` descending) instead of alphabetical.

**Reasoning:**
What decided it for me is that `get_collection()` already sorts newest-first. The
collection and the watchlist are basically the same screen with a different
meaning, so it'd be confusing for one to be newest-first and the other A-Z; users
would have to remember which is which, and honestly so would we. On top of that,
a watchlist is a "what do I want to watch next" queue you add to right after you
hear about a film, so putting recent adds at the top matches how people actually
use it, and it gives instant feedback: you POST an add and the film is right
there at the top.

**Engagement with reviewer's point:**
Your reasoning, that people want to see what they added recently, is exactly the
case I care most about, so we agree on the main thing. The one spot alphabetical
genuinely wins is finding a specific title you already know is somewhere in a long
list ("where's Dune?"). But CineLog already handles find-a-specific-film through
the film browse filters (`/films/?genre=`, `/films/?year=`), so if in-list lookup
ever becomes a real need, the right move is an opt-in `?sort=title` param rather
than making alphabetical the default for everyone.

---

## Comment 6 — Rebase onto updated `main` (integer IDs -> UUIDs)

**What conflicted:**
While the PR was open, `main` merged `refactor: migrate film IDs from integer to
UUID`, which changed `Film.id`, `CollectionEntry.film_id`, and related columns
from `db.Integer` to `db.String(36)`. My branch still modeled
`WatchlistEntry.film_id` as `db.Integer` referencing `film.id`. Rebasing
`feature/watchlist` onto `origin/main` produced a content conflict in
`models.py`: `main` had rewritten the shared classes to UUIDs while my branch
had added the `WatchlistEntry` class using an integer foreign key.

**How I resolved it:**
I ran `git fetch origin` and `git rebase origin/main`. At the `models.py`
conflict I kept `main`'s UUID definitions for the shared models and changed
`WatchlistEntry.film_id` to `db.Column(db.String(36), db.ForeignKey("film.id"))`
so it matches the refactored `Film.id`. I also updated the now-stale docstrings
that described `film_id` as an integer (in `add_to_watchlist()` and the route
body example) to say UUID. The `WatchlistEntry.public` column, the
`UniqueConstraint`, and the `Film.watchlist_entries` relationship all carried
through the rebase. No `main` was ever merged into the branch, so the history
stays linear. (After resolving, I also rewrote the branch's commit history into
the clean conventional sequence shown below, so the final `feat` commit already
models `film_id` as a UUID.)

**How I verified no conflict remains:**
`git status` reported no unmerged paths after `git rebase --continue`, and the
rebase finished with "Successfully rebased and updated refs/heads/feature/watchlist".
I confirmed there are **no merge commits** on the branch with
`git log --merges origin/main..HEAD` (empty output), ran the full suite (all
tests pass), and ran an end-to-end script that creates a UUID `Film`, adds it to
a watchlist, and confirms the stored `film_id` is a 36-char UUID string.

---

## Stretch Features

### Stretch #1 — `remove_from_watchlist(user_id, film_id)`
Added following the `remove_from_collection()` pattern: it looks up the
`(user, film)` entry, raises a new `NotInWatchlistError` if it's absent, and
otherwise deletes it and returns `True`. Exposed as
`DELETE /watchlist/<user_id>/remove` (returns 200 on success, 404 if the film
isn't on the list). Covered by `test_remove_from_watchlist_deletes_entry` and
`test_remove_from_watchlist_missing_raises`.

### Stretch #2 — An extra test I chose: per-user dedup scoping
`test_same_film_allowed_on_two_users_watchlists` adds the same film to **two
different users'** watchlists and asserts both succeed (two rows exist). I chose
this edge case because the deduplication I added in Comment 2 and the
`UniqueConstraint` are scoped to `(user_id, film_id)`, not to `film_id` alone. A
naive constraint or check could accidentally make a film globally addable only
once — a real regression risk for a multi-user app — and this test locks in the
correct per-user scoping.

### Stretch #3 — Explicit visibility toggle
`add_to_watchlist()` now takes `public=True` as a parameter, and the
`POST .../add` endpoint reads `data.get("public", True)`, so callers can set
visibility explicitly instead of relying on the default. This is what makes the
Comment 4 default a *deliberate* choice. Covered by
`test_add_to_watchlist_respects_public_flag`.

---

## Commit History

Final history on the branch (rebased on `main`, Conventional Commits, no merge
commits). Screenshot of `git log --oneline origin/main..HEAD`:

![git log --oneline origin/main..HEAD](docs/commit-history.png)

The same output as text (in case the image doesn't render):

```
docs: add pr-response.md with review responses and design decisions
test: cover watchlist add, dedup, visibility, removal, and per-user scoping
feat: add remove_from_watchlist endpoint and public visibility parameter
test: add test for nonexistent film_id in add_to_watchlist
fix: sort watchlist by date added for consistency with get_collection
fix: add deduplication check to prevent duplicate watchlist entries
fix: rename save_to_watchlist to add_to_watchlist per naming convention
feat: add watchlist model, service, and REST endpoints
```

---

## PR Description

**What the feature does.**
Adds a watchlist so users can save films they want to watch (distinct from the
collection, which is films they've already watched). It introduces a
`WatchlistEntry` model, a `watchlist_service` with `add_to_watchlist`,
`remove_from_watchlist`, and `get_watchlist`, and REST endpoints under
`/watchlist`: `GET /watchlist/<user_id>` (list, newest first),
`POST /watchlist/<user_id>/add` (add, optional `public` flag), and
`DELETE /watchlist/<user_id>/remove`. Adds are de-duplicated per user and
validate that the film exists.

**Design decisions made.**
- **Default visibility:** watchlist entries default to `public=True` to support
  CineLog's community-discovery model, but visibility is an explicit,
  overridable request parameter so the default is intentional, not inherited.
  (See Comment 4.)
- **Sort order:** `get_watchlist()` returns entries newest-first
  (`date_added` descending) to stay consistent with `get_collection()` and to
  match how a "want to watch" queue is actually used. (See Comment 5.)

**How to manually test.**
There is no film-creation endpoint (films are read-only/seeded), so create a
user and a film once via a shell, then use their UUIDs with `curl`.

1. Start the app: `python app.py` (runs at `http://127.0.0.1:5000`).
2. In a second terminal, seed a user and a film and print their ids:

```bash
python -c "from app import create_app, db; from models import User, Film; \
app=create_app(); ctx=app.app_context(); ctx.push(); \
u=User(username='demo', email='demo@example.com'); f=Film(title='Dune', year=2021); \
db.session.add_all([u,f]); db.session.commit(); print('USER', u.id); print('FILM', f.id)"
```

3. Add the film to the watchlist (replace `<USER>` / `<FILM>`):

```bash
curl -X POST http://127.0.0.1:5000/watchlist/<USER>/add \
  -H "Content-Type: application/json" -d "{\"film_id\": \"<FILM>\"}"
```
   Expect `201` with the entry (`public: true`). Add a private one with
   `-d "{\"film_id\": \"<FILM>\", \"public\": false}"`.

4. Adding the same film again returns `409` (dedup). A bogus film id returns
   `404`.
5. List the watchlist (newest first):

```bash
curl http://127.0.0.1:5000/watchlist/<USER>
```

6. Remove it:

```bash
curl -X DELETE http://127.0.0.1:5000/watchlist/<USER>/remove \
  -H "Content-Type: application/json" -d "{\"film_id\": \"<FILM>\"}"
```
   Expect `200`; removing again returns `404`.

7. Run the automated tests: `pytest tests/ -v` (all green).
