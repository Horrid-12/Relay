# Relay Architecture

Relay is a browser extension (Manifest V3, Firefox + Chrome) that synchronizes
your accepted HackerRank submissions into a GitHub repository. There is no
desktop app: the extension popup is the whole user interface, and an optional
Python CLI covers scheduled runs.

## 1. Extension shell (`extension/manifest.json`, `extension/popup/`)

- **Manifest** declares both `background.scripts` (Firefox non-persistent
  background page) and `background.service_worker` (Chrome), the popup action,
  icons, and the two host permissions that bound what the extension may touch
  (`www.hackerrank.com`, `api.github.com`). The `version` field is the single
  source of truth for the package filename and the popup badge.
- **Popup** (`popup.html` / `popup.css` / `popup.js`) holds the GitHub token,
  repository name, and an optional `_hrank_session` override, persisted in
  `chrome.storage.local`. It opens a `relay-sync` port, streams log lines from
  the worker, and disables the sync button while a run is in flight.

## 2. Sync engine (`extension/background.js`)

Runs entirely in the browser with no local server.

- **Cookie acquisition**: reads the `_hrank_session` cookie through the
  `cookies` permission, so no manual copy is needed; the popup field is only an
  override for cookies from another session.
- **Pagination**: walks the HackerRank REST API
  (`/rest/contests/master/submissions/?offset=...`) until it reaches the newest
  entry recorded in `submissions.json`, stopping early instead of re-fetching
  history.
- **Code extraction**: prefers `code` payloads from the list response, else
  falls back to the single-submission REST endpoint. Fetch requests send
  `credentials: "include"` because MV3 forbids setting the `Cookie` header
  manually and silently strips it.
- **Dedup and naming**: keeps only the newest submission per
  `(title, language)` pair, maps HackerRank language strings (`cpp`, `pypy3`,
  `csharp`, …) to extensions, and writes each solution under
  `submissions/<sanitized-title><extension>`.
- **GitHub integration**: authenticates with the token, creates the repository
  if missing, and commits through the contents API with SHA-conflict retries.
  The sync cursor is `submissions.json` stored in the repository itself, so any
  machine or browser continues where the last one stopped.
- **Generated index**: rebuilds the repository `README.md` from the tracked
  state on every sync — grouped by language, sorted, deduplicated, with links
  to both the file and the original problem. The file is generated output and
  is overwritten wholesale.
- **Failure policy**: a submission whose source HackerRank will not serve is
  skipped — no file, no state entry, retried on the next sync. Nothing is ever
  recorded before it is actually written.

## 3. Packaging and tests (`extension/tools/`)

- `package.ps1` reads the version from the manifest and emits
  `dist/relay-<version>.zip` plus an identical `.xpi` alias for Firefox.
- `selftest.js` exercises the pure helpers in a sandbox (language resolution,
  content building, file paths, README generation, base64).
- `synctest.js` runs a full sync against a stubbed HackerRank and GitHub,
  including the skipped-submission and re-sync scenarios.

## 4. Optional CLI (`scripts/`)

Kept for cron/Task Scheduler users; it shares the same state format, so both
tools can drive one repository.

- `relay.py`: `click` entry point, GitHub commits, state tracking, README
  generation.
- `spider.py`: `requests` + `beautifulsoup4` layer over the HackerRank REST API.
- `repair.py`: rewrites placeholder files left by old builds; dry run by
  default, never edits `submissions.json`.
- `config.py`: logging setup to `~/.logs/relay.log` (legacy URLs/regex unused).
