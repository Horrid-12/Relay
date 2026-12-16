# Relay Bug Tracker

## Open Bugs

### 1. A Failure Older Than the Newest Commit Is Never Retried
- **Severity**: Medium (silent, one-off data loss)
- **Description**: `submissions.json` is a single newest-first list and both sync engines treat `state[0]` as the cursor: pagination halts the moment that link is reached. A submission whose source could not be fetched is now correctly left out of the index, so it stays *ahead* of the cursor and is retried — but only while newer submissions keep succeeding. If a newer submission commits successfully first, the cursor moves above the failure and the older failure becomes unreachable by any future sync.
- **Impact**: For a batch like `[C ok, B fails, A ok]`, `B` is lost. `A` is still saved, because the code commits every retrievable submission rather than stopping at the first failure — stopping there would strand `A` as well and lose strictly more.
- **Required Fix**: Needs a real change to the state format, e.g. a separate `pending` list of unretrievable submissions that sync drains independently of the main cursor. That alters the format shared by the CLI and extension, so it has been deliberately deferred. Pinned by `extension/tools/synctest.js` scenario 4 and the matching Python case so the current trade-off is deliberate rather than accidental.
- **Workaround**: `python -m scripts.repair --apply` re-fetches by submission id and is not subject to the cursor at all.

## Closed Bugs
- ✅ **Windows File Path Sanitization** — premise was incorrect
  - **Original claim**: HackerRank titles with colons (e.g., `Python: Division`) would create files with illegal Windows characters, breaking `git clone`.
  - **Reality**: GitHub normalises paths server-side; colons, quotes, `?`, `!`, `/`, `\` are dropped. `Horrid-12/HackerRank-Solutions` clones cleanly on Windows.
  - **Tooling consequence**: The local name computed from the title is *not* the name on disk. `scripts/repair.py` now writes to `item.path` (the actual GitHub path) rather than recomputing from the title.

- ✅ **Solution files committed as `// Could not fetch code snippet`**, which then became permanent
  - **Root cause**: two defects compounding. `spider.py` wrote that string as if it were source when HackerRank would not return a submission's code; the extension behaved the same way. Worse, the placeholder was *committed* and *recorded in `submissions.json`*. The sync cursor is the first entry of that file, so every recorded submission — placeholder or not — was treated as already synced and skipped forever. Because the index holds the newest submission first, a single successful fetch moved the cursor above every older failure and stranded them permanently. In `Horrid-12/HackerRank-Solutions`, 20 of 43 files are placeholders: a contiguous block of 19 from one old run plus one isolated straggler.
  - **Fix**: a failed fetch now yields no file and no index entry (`scripts/spider.py`; `extension/background.js` `fetchCode()` returns `null`). The index only ever holds genuinely retrieved submissions, so the cursor never advances past a failure and the next sync retries it automatically. Verified end to end in `extension/tools/synctest.js` (scenarios 2-3: a skipped submission stays ahead of the cursor and is written on the following run).
  - **Recovery**: `scripts/repair.py` re-fetches the real source for the already-broken files and writes it back in place. It never modifies `submissions.json`, so a repair cannot itself mask a failure.
- ✅ Submissions.json 404 Error (URL encoding fixed)
- ✅ Code missing for C++ and PyPy (Language mapping fixed)
- ✅ Code extraction failing on extension (Fixed via REST API fallback & `credentials: include`)
- ✅ Commit flood from overwriting existing solutions (Fixed via deduplication logic)
- ✅ README claimed a pre-built `dist/Relay.exe` that is not in the repo (moot in 1.1.0: the desktop build and `dist/` were removed)
- ✅ **GUI Crashes on Startup When `browser_login` Was Saved** — dead code path
  - **Cause**: `_toggle_browser_login()` referenced widgets (`self.entry_pass`, `self.opt_browser`) that were never created. The error was swallowed by a bare `except Exception: pass`.
  - **Resolution**: Entire desktop GUI (`relay_gui.py`) and unused `browser_login`/`browser_name` parameters on `Spider` were deleted in 1.1.0.

- ✅ **README Advertised a Binary That Was Not Shipped** — stale instructions
  - **Cause**: README pointed to `dist/Relay.exe` which didn't exist in a fresh clone (gitignored).
  - **Resolution**: Fixed first by documenting `python build.py`, then fully resolved in 1.1.0 by deleting the PyInstaller pipeline entirely — the extension is the only distribution artifact.

- ✅ **Version Numbers Inconsistent Across Interfaces** — no shared version constant
  - **Cause**: GUI reported `v0.2`, extension reported `0.4.0`, no CHANGELOG.
  - **Resolution**: Unified at 1.0.0, then fully closed in 1.1.0 by removing the GUI. `extension/manifest.json` is now the single version source; `package.ps1` and popup badge both read from it.
