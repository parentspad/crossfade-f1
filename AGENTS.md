# Guidance for coding agents

This file is the agent-neutral brief for the Crossfade F1 upload page. If a tool looks for `CLAUDE.md`, start here.

## What this repository is

A **public** GitHub Pages site: one static upload page used at Crossfade Design F1 events. Live URL: https://crossfadef1.parentspad.com. Built by SimpleQuick Solutions for Crossfade Design.

This repository must remain public-safe. It already contains the deployed Apps Script web-app URL in `index.html`. It must **never** contain Microsoft Graph secrets, Apps Script source (`Code.gs` or similar), mailbox addresses, or other private credentials.

## Before changing anything

1. Read `README.md`, this file, `docs/HANDOFF.md`, and `index.html`.
2. Verify behavior against the page and, for server-side sort rules, against the private Apps Script project — not against memory.
3. Do not invent a build system, framework, or backend-in-repo unless the owner asked for that change.

## How to work

- Keep stable work on `main` (Pages publishes from `main` `/`). Use a branch and a pull request for changes.
- The page is a single `index.html` plus `assets/crossfade-logo-white.png`, `CNAME`, and `robots.txt`. Prefer small, reviewable edits.
- Capture-date parsers (EXIF / QuickTime / lastModified fallback), chunk size (10 MiB, aligned to OneDrive 320 KiB and Drive 256 KiB multiples), resume logic, and the `API` constant live in `index.html`.
- The frontend includes helpers for both OneDrive (`nextExpectedRanges`) and Google Drive session URLs. The live backend, as last reviewed, issues **OneDrive** upload sessions. Do not assume a Google Drive destination is live without checking the Apps Script project.
- Race folders are chosen **on the server**. Do not add a user-facing race picker unless the owner asks. If you change sort rules, change the Apps Script and then update `README.md` and `docs/HANDOFF.md` to match.
- Do not commit:

  - Apps Script source, backups, or `.gs` files
  - client secrets, tenant IDs, refresh tokens, or `.env` files
  - uploaded media, `_manifest.csv` exports, or contributor names beyond what the public page already asks for

  If a local working copy of the backend exists outside this repo, leave it there.

## Verification

There is no automated test suite. After frontend changes, at least:

- Load the page on a phone-sized viewport and confirm name + file picker + upload button states.
- Confirm `CNAME` is still `crossfadef1.parentspad.com` if you touched hosting files.
- If you change upload or retry behavior, do a small real upload (and a retry after a pause) against a throwaway file, or say clearly that you did not.

Do not print secret values in logs, pull requests, or chat.
