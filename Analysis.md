# Relay Analysis

## Overview

Relay backs up accepted HackerRank solutions to GitHub. It ships as a browser
extension (Firefox + Chrome) with an optional Python CLI; the desktop GUI and
its PyInstaller build were removed, since the popup already covers the
interactive use case and the binary added a second, drifting release surface.

## Strengths

- **No install friction**: a WebExtension package loads into Firefox, Chrome or
  Edge; there is no runtime, binary or Python dependency for the main path.
- **Automatic authentication**: the `_hrank_session` cookie is read from the
  browser, so users never handle session credentials by hand.
- **API-based, not DOM-based**: sync talks to the HackerRank REST API rather
  than scraping rendered pages, so frontend redesigns do not break it.
- **Stateless clients**: progress is `submissions.json` inside the target
  repository, so any browser or machine resumes where the last one stopped.
- **Nothing recorded before it is written**: unretrievable sources are skipped
  and retried, instead of being recorded as placeholders and lost.
- **Least-privilege permissions**: `cookies` + `storage`, and host permissions
  limited to `hackerrank.com` and `api.github.com`.
- **Tested sync path**: pure helpers are unit-tested and the whole sync runs
  against a stubbed HackerRank/GitHub in CI-friendly Node scripts.

## Areas for Improvement

### 1. Security

- **Token at rest**: the GitHub PAT lives in `chrome.storage.local`, readable by
  anyone with the profile. Fine-grained tokens limited to a single repository
  would reduce blast radius, and the popup could say so.
- **CLI credentials on the command line**: `--cookie` / `--token` are visible in
  the process list in scheduled runs; reading environment variables or a
  prompt-only flow would be safer.

### 2. Sync semantics

- **Single cursor**: the newest recorded submission is the only position
  marker. A submission that fails *and* is older than the last success cannot be
  retried by syncing alone; a `pending` list in the state file would fix this,
  but it changes the format shared with the CLI.

### 3. Code quality

- **Shared logic across two implementations**: the extension and `scripts/`
  duplicate language mapping, filename sanitization and README generation. They
  currently stay in sync by discipline, not by a shared module.
- **Global state in the CLI**: `relay.py` passes configuration through module
  globals; constructor arguments would make it testable in isolation.
- **Broad exception handling**: generic `except Exception` blocks in the Python
  side obscure root causes; catching specific GitHub/HTTP errors would improve
  debugging.

### 4. Distribution

- **Manual packaging**: `package.ps1` is Windows PowerShell only. A Node
  script, or store publication, would make releases reproducible anywhere.
