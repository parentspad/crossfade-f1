# Handoff — Crossfade F1 upload page

State as of **4 December 2026** (America/Chicago). Written so a different agent system can continue from this public repository plus the separately held backend. Facts were checked against this repo's files, `git` history, GitHub Pages settings, and a private working copy of the Apps Script (used only to verify behavior). No secret values are recorded here.

## What this is

A phone-friendly, account-less upload page for crowd-sourced photos and video at Crossfade Design F1 events. Built by SimpleQuick Solutions for Crossfade Design, and meant to be reusable for later events.

- Public repo: `parentspad/crossfade-f1` (visibility: **public** — do not change it, and do not add private data).
- Live site: https://crossfadef1.parentspad.com
- GitHub Pages: built, custom domain `crossfadef1.parentspad.com`, HTTPS enforced, certificate approved (GitHub reported expiry **28 January 2027**). Source: branch `main`, path `/`, legacy Pages build.
- This repo's GitHub description: "SimpleQuick Solutions event media-collection tool for Crossfade Design (F1)". Topics: `event-media`, `showcase`, `uploads`.

## Repository contents

| Path | Role |
|---|---|
| `index.html` | Entire frontend: layout, capture-date readers, resumable upload client |
| `assets/crossfade-logo-white.png` | Header logo |
| `CNAME` | `crossfadef1.parentspad.com` |
| `robots.txt` | `User-agent: *` / `Disallow: /` |
| `README.md` | Product intro, how it works, stack, deploy, roadmap |
| `AGENTS.md` | Agent-neutral working rules |
| `CLAUDE.md` | One-line pointer to `AGENTS.md` |
| `docs/HANDOFF.md` | This file |

There is no package manifest, CI workflow, or backend source in this repository. No issues or pull requests existed on origin before this handoff PR.

## How the page behaves (verified in `index.html`)

- Title: "Crossfade F1 · Share your race footage". Meta robots: `noindex`.
- Contributor name is required and is stored in `localStorage` under the key `f1name`.
- File picker accepts `video/*,image/*`, skips empty files and files over **10 GB**, and caps a visit at **50** files.
- Capture time is read in the browser, with no libraries: image EXIF (including a text-date fallback), video `mvhd` QuickTime time, else `File.lastModified`. The page POSTs `captured`, `capturedLocal`, `dateSource`, `lastModified`, and the phone time zone to the backend when starting a session.
- Chunk size is **10 MiB**. The client can resume: OneDrive via `GET` upload URL → `nextExpectedRanges`; Google Drive-style URLs via `PUT` with `Content-Range: bytes */size`. A 404/410 on the session URL starts a new session.
- The page requests a screen wake lock while at least one upload is active, warns on `beforeunload` during work, and shows server error text from the session-create response. A finished file of the same name and size can come back as a duplicate (`dup`) and is treated as done.
- Commit `badf875` (31 October 2026) added tap-to-retry on a paused item and kept "Retry failed uploads" visible during uploads. That is what is on `main` now.

## Backend (not in this repo)

A Google Apps Script web app is the session broker. Its `/exec` URL is the `API` constant in `index.html`. Operational facts verified from the private script, recorded as names and behavior only:

- Deployed as a web app: **Execute as: Me**, **Who has access: Anyone**. The Apps Script project itself should stay private; it is allowed to hold the Graph app secret.
- Destination: Microsoft Graph resumable uploads into OneDrive, under a folder named **`Crossfade F1 Uploads`**, with one subfolder per race (or `Unsorted`). An upload log file named **`_manifest.csv`** is kept in that root folder.
- Race list used for folders: names containing **Miami**, **Canadian**, **United States**, or **Las Vegas** (Miami, Montreal, Austin / COTA, Las Vegas). Folder title format: `YYYY-MM <race name> - <city>` (for example, `2026-10 United States GP - Austin`).
- Sort window: **7 days before first practice** through **3 days after race day**. The calendar is loaded from the public Jolpica (Ergast successor) API, cached for about six hours, with a hardcoded fallback calendar in the script if that fetch fails.
- The server prefers a real capture date from the browser. `lastModified` is used only when it does not look like "just now." If there is no usable date, or the time falls outside every Crossfade race window, the file goes to **Unsorted**.
- Other script limits seen: 10 GB max, content type must be image or video, a per-minute request cap, and a short lock around folder creation to reduce duplicate subfolders.
- The previous public README said prep shots go to Unsorted. That was incorrect for files **inside** the window above; this handoff and the README were corrected on 4 December 2026.

Do not copy Apps Script source into this public repo.

## Git history (frontend)

`main` at review was `0d8143cac2619d06cfaedf1f332e17bb49d166da` (merge, 31 October 2026). Notable commits, all on 30–31 October 2026:

- `45dc828` — first upload page, logo, CNAME, robots.txt
- `d339496` — turn on uploads (Apps Script v1; `API` URL set in `index.html`)
- CNAME was deleted and re-created the same evening (`2f4768d`, `81ab190`)
- `adb8813` — auto-sort by capture date, resumable retries, SimpleQuick credit
- `0a29aa9` — OneDrive upload sessions (10 MiB chunks, `nextExpectedRanges` resume), show server errors
- `d5aaa54` — project README
- `badf875` — tap a paused upload to retry; keep Retry failed uploads visible during uploads

## Open work

From the README roadmap (not started in this repo):

- Reuse for other events and clients with custom branding and sort rules
- Pull in more media sources beyond phone uploads
- Hand-off into the editing pipeline for short- and long-form cuts

Also implicit:

- Keep the F1 calendar current each season (Jolpica should refresh itself; the fallback calendar in the script is a 2026 list and will need a deliberate update if Jolpica is down in a later year).
- Pages HTTPS certificate expiry reported as 28 January 2027 — confirm renewal well before then.

## Known issues

- **Backend source is not versioned in Git.** A successor needs access to the Google Apps Script project, not only this repo.
- **Graph credentials in the script:** the working backend used a Microsoft Graph **tenant ID**, **client ID**, and **client secret** in script source. Those values must stay out of this repo. They should be moved to Apps Script **Script Properties** (or another secret store), and the **client secret should be rotated** if it has ever lived in a working copy, chat log, or machine scratch directory.
- The public page can resume Google Drive-style session URLs, but the live script reviewed here creates **OneDrive** sessions only.
- There are no automated tests.

## Secrets and credentials (names only)

| Name | Where it lives | Notes |
|---|---|---|
| Google Apps Script web app URL | `index.html` (`const API`) | Already public; rotating it means a new deployment and a frontend change |
| Microsoft Graph tenant ID | Private Apps Script project | Name only here |
| Microsoft Graph client ID | Private Apps Script project | Name only here |
| Microsoft Graph client secret | Private Apps Script project (was in source in the working copy) | Rotate; never commit |
| OneDrive destination folder name | `Crossfade F1 Uploads` | Not a secret; do not publish the hosting mailbox in this public repo |
| Upload manifest | `_manifest.csv` in that folder | Contains contributor names and file metadata; keep private |

LocalStorage key `f1name` is not a credential.

## What a successor should read first

1. This file and `README.md`
2. `index.html` (the entire client)
3. The Google Apps Script project in the owner's Google account (the private backend)
4. Confirm OneDrive folder `Crossfade F1 Uploads` and `_manifest.csv` without downloading contributor media into Git
