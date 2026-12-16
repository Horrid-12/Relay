# Relay

Relay is a Firefox and Chrome extension that syncs your accepted HackerRank
submissions straight into a GitHub repository. It reads your HackerRank session
cookie from the browser, so there is nothing to copy and no desktop app or
Python install to manage.

Built on the original idea by [Sanket Gautam](https://github.com/sanketgautam/Apparate),
rebuilt on HackerRank's REST API with secure state management in your own repo.

---

## Screenshots

<table>
<tr>
<td valign="top">
<img src="extension/screenshots/01-popup-default.png" alt="Relay popup, empty state" width="340"><br>
<sub><b>Default popup.</b> GitHub token field with a <b>Get Token in Browser</b> shortcut (opens the GitHub token page pre-scoped to <code>repo</code>), repository name, collapsed optional cookie section, and the live LOG panel.</sub>
</td>
<td valign="top">
<img src="extension/screenshots/02-popup-configured.png" alt="Relay popup, configured with cookie section expanded" width="340"><br>
<sub><b>Configured.</b> Token stored masked and persisted for the next popup open. Cookie section expanded: leave it empty and the <code>_hrank_session</code> cookie is auto-read from your logged-in HackerRank tab.</sub>
</td>
</tr>
<tr>
<td valign="top">
<img src="extension/screenshots/03-popup-syncing.png" alt="Relay popup syncing with live log" width="340"><br>
<sub><b>Syncing.</b> The button locks to <b>Syncing...</b> while the log streams each step: HackerRank session init, GitHub auth, repository/index load, then per-submission fetching.</sub>
</td>
<td valign="top">
<img src="extension/screenshots/04-popup-sync-complete.png" alt="Relay popup after a completed sync" width="340"><br>
<sub><b>Sync complete.</b> A submission whose source HackerRank will not return is <code>SKIPPED</code> &mdash; no file written, retried next sync. Successful submissions are committed, <code>submissions.json</code> updated, and the repo <code>README.md</code> regenerated.</sub>
</td>
</tr>
</table>

<sub>Screenshots use sample token, repository and log values.</sub>

---

## Features

- **No credential copying**: the extension reads your `_hrank_session` cookie
  from the browser while you are logged in to HackerRank.
- **Fast and native API auth**: calls the HackerRank REST API directly instead
  of automating a browser, so Cloudflare challenges and parental-control blocks
  do not apply.
- **Secure state persistence**: sync progress lives in `submissions.json` in
  your GitHub repository, in plain JSON.
- **Auto-generated README**: the repo's `README.md` is rewritten from the
  tracked state on every sync, grouping solutions by language and linking each
  file.
- **No silent data loss**: a submission whose source HackerRank will not return
  is skipped and reported, never written as an empty placeholder, and retried
  on the next sync.
- **Local processing (extension)**: code extraction and processing happen in
  your browser; only you talk to `hackerrank.com` and `api.github.com`. The
  optional Python CLI runs the same logic locally on your machine.
- **Cross-browser**: one Manifest V3 codebase, packaged as both `.zip` (Chrome,
  Edge) and `.xpi` (Firefox).

---

## Requirements

- Firefox **109+** (Manifest V3 declares `strict_min_version: 109.0`)
- Chrome / Edge **Manifest V3 compatible** (no minimum version declared)
- A GitHub Personal Access Token with the `repo` scope
- You must be logged in to HackerRank (so the extension can read the cookie)

The manifest declares both `background.scripts` (Firefox non-persistent
background page) and `background.service_worker` (Chrome). Each browser uses
the one it supports.

---

## Install

### Firefox (temporary, for personal use)

1. Open `about:debugging#/runtime/this-firefox`
2. Click **Load Temporary Add-on…**
3. Browse to `extension/dist/relay-<version>.xpi` (or the `.zip`) — you do
   **not** have to select the source folder each time.

### Chrome / Edge

1. Open `chrome://extensions` (or `edge://extensions`)
2. Enable **Developer mode** (top-right)
3. Click **Load unpacked**
4. Unzip `extension/dist/relay-<version>.zip` into a folder, then select that
   folder.

> You can also skip the build script and point "Load Temporary Add-on…"
> directly at `extension/manifest.json` — the archives in `dist/` are just a
> convenient distributable copy.

---

## Usage

1. Log in to HackerRank in a normal tab.
2. Click the **Relay** toolbar icon.
3. Paste your GitHub token and the repository name you want to sync to.
4. Leave the session cookie field empty to auto-read it, then click
   **Sync Submissions**.

The extension will:

- paginate your HackerRank submissions via the REST API,
- extract the accepted solutions from each submission page,
- create the repository if needed and commit each solution under `submissions/`,
- keep `submissions.json` in the repository as the sync state,
- regenerate `README.md` from that state on **every** sync, listing your
  solutions grouped by language with links to each file. The generated
  README is fully overwritten, so any manual edits are reverted on the next
  sync.

Sync only runs while the browser is open. The GitHub token is kept in
`chrome.storage.local`, scoped to this extension; the extension itself may only
talk to `hackerrank.com` and `api.github.com`.

### When HackerRank will not return the source

Occasionally HackerRank declines to hand back the code for a submission. The
extension then **skips that submission entirely**: no file is written, and no
entry is added to `submissions.json`. It is reported as `SKIPPED` in the log.

This is deliberate, and it is what makes the sync self-healing. The cursor is
the newest entry in `submissions.json`, so a submission that is never recorded
stays permanently *ahead* of the cursor and is retried on the next sync — the
moment HackerRank starts serving its source again, it is written and indexed
with no further action. Older builds instead wrote a
`// Could not fetch code snippet` placeholder and recorded it, which moved the
cursor past the failure and stranded it forever.

---

## Package

Run `extension/tools/package.ps1` to produce ready-to-load archives in
`extension/dist/`:

- `relay-<version>.zip` — Chrome/Edge (unzip, then **Load unpacked**) and
  Firefox (**Load Temporary Add-on…**)
- `relay-<version>.xpi` — Firefox alias of the same zip

---

## Layout

```
extension/manifest.json     MV3 manifest (Firefox + Chrome compatible)
extension/background.js     sync engine: HackerRank spider + GitHub push
extension/popup/            toolbar popup UI
extension/screenshots/      popup captures used in this README
extension/icons/            generated toolbar icons
extension/tools/gen_icons.py  toolbar icon generator
extension/tools/package.ps1   packaging script -> dist/relay-<version>.zip/.xpi
extension/tools/selftest.js   headless logic self-test  (node tools/selftest.js)
extension/tools/synctest.js   end-to-end sync test against a stubbed HR + GitHub
scripts/                    optional Python CLI and repair tool
```

Run both extension test suites before packaging:

```bash
node extension/tools/selftest.js
node extension/tools/synctest.js
```

---

## Optional CLI

The extension is the app. The Python CLI does the same sync from a terminal, for
scheduling with cron or Task Scheduler, and shares the same `submissions.json`
state format, so either tool can drive the same repository.

```bash
pip install -r requirements.txt
python -m scripts.relay
```

All options are prompted interactively (the token and cookie are hidden). You
can also pass them as arguments to skip the prompts:

```
Options:
  --repo TEXT    Name of GitHub repository to store submissions
  --user TEXT    Username of your HackerRank account
  --cookie TEXT  Session Cookie (_hrank_session) of your HackerRank account
  --token TEXT   GitHub Personal Access Token with 'repo' scope
  --help         Show this message and exit.
```

### HackerRank cookie authentication (CLI)

The CLI calls the HackerRank REST API directly using your session cookie, which
avoids Cloudflare bot-detection challenges and parental controls that block
headless browsers. (The extension skips this step and reads the cookie from the
browser for you.)

1. Log into HackerRank in your normal browser.
2. Press **F12** to open Developer Tools.
3. Go to the **Application** (Chrome/Edge) or **Storage** (Firefox) tab.
4. Expand **Cookies** and select `https://www.hackerrank.com`.
5. Find the cookie named `_hrank_session`.
6. Copy its **Value** and pass it to `--cookie`.

---

## Repairing Existing Solution Files

Earlier versions of Relay wrote the literal text `// Could not fetch code
snippet` as if it were your code, and then recorded that submission in
`submissions.json`. Because the sync cursor is the newest tracked submission,
those placeholders were skipped forever and never retried. If your repository
already contains such files, they are repairable:

```bash
# dry run — reports what would change, writes nothing
python -m scripts.repair

# then, once the report looks right
python -m scripts.repair --apply
```

All options are prompted interactively. Pass arguments to skip prompts.

The tool matches each broken file back to its submission through the
`Problem Link` header inside the file, re-fetches the real source, and writes it
back to the file's existing path. It never edits `submissions.json`, and it
never claims a fix it did not make — if HackerRank no longer serves that
source, the file is reported as still broken and left alone.

Recovering an old submission depends on HackerRank still having its source
stored; some very old submissions are gone for good and must be resubmitted
from HackerRank.

---

## GitHub Access Token Setup

1. Go to **GitHub Settings** → **Developer Settings** → **Personal Access
   Tokens** → **Tokens (classic)**.
2. Generate a new token with the `repo` scope.
3. Paste it into the popup's **GitHub Access Token** field (or use **Get Token
   in Browser** to open the pre-filled page), or pass it to `--token` on the CLI.

---

## Architecture Overview

- **`extension/background.js`**: sync engine. Paginates the HackerRank REST API,
  extracts accepted solutions, deduplicates, commits files through the GitHub
  contents API, keeps `submissions.json`, and rebuilds `README.md`.
- **`extension/popup/`**: toolbar popup — credentials, sync button, live log.
- **`extension/manifest.json`**: MV3 manifest, single source of the version
  used by the package script and the popup badge.
- **`scripts/relay.py`**: optional CLI orchestrator over the same workflow.
- **`scripts/spider.py`**: REST API layer used by the CLI.
- **`scripts/repair.py`**: repair CLI for repositories containing placeholder
  files from old builds. Dry run by default.
- **`extension/tools/`**: `selftest.js` (unit tests), `synctest.js`
  (end-to-end sync tests against a stubbed HackerRank and GitHub), and
  `package.ps1` (builds the `.zip`/`.xpi`).

See [`Architecture.md`](Architecture.md) for a component-level breakdown.

---

## Credits and Acknowledgments

- Original concept and implementation by **[Sanket Gautam](https://github.com/sanketgautam)**: [sanketgautam/Apparate](https://github.com/sanketgautam/Apparate)
- Maintained by **[Horrid-12](https://github.com/Horrid-12/Relay)**

---

## License

This project is open-source under the MIT License.
