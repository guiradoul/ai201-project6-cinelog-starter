# PR Response Doc — CineLog Watchlist Feature

## AI Usage
<!-- Fill in at the end — how you used AI tools during this project -->

## Comment 1 — Rename
**What I did:** Renamed `save_to_watchlist()` → `add_to_watchlist()` in `services/watchlist_service.py` to follow the project's `verb_to_noun` convention (matches `add_to_collection()`). Updated the function's docstring summary ("Save a film" → "Add a film") and the one call site in `routes/watchlist/watchlist.py` — both the `import` statement and the invocation inside `add_film()`.
**How I verified:** Ran a project-wide search (`grep -rn "save_to_watchlist" --include="*.py"`) which now returns zero matches; `grep -rn "add_to_watchlist"` confirms exactly three references — the definition plus the import and call in the route. No other module referenced the old name.

## Comment 2 — Deduplication
**What I did:**
**How I verified:**

## Comment 3 — Missing test
**What I did:**
**How I verified:**

## Comment 4 — Default visibility
**My position:**
**Reasoning:**
**Tradeoff acknowledged:**

## Comment 5 — Sort order
**My position:**
**Reasoning:**
**Engagement with reviewer's point:**

## Comment 6 — Rebase
**What conflicted:**
**How I resolved it:**
**How I verified no conflict remains:**

## PR Description
<!-- Written at the end — feature overview, design decisions, manual testing steps -->