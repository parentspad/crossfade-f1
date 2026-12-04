# Crossfade F1 — Event Media Collection

**A SimpleQuick Solutions design tool, for Crossfade Design.**

Live at **https://crossfadef1.parentspad.com**

## What it is

A reusable, phone-friendly upload page for collecting crowd-sourced photos and video at live events. Formula 1 is the first use: fans, crew and contributors open the page on their phones and send their footage straight in. No app, no account, and no race picker.

## How it works

- Contributors enter a name and pick files on their phone. The page reads each file's **capture timestamp** in the browser (image EXIF or video QuickTime date; it falls back to the file's last-modified time when no capture date is found).
- Large videos upload in resumable 10 MiB chunks, so a dropped connection can pick up where it left off. A paused or failed item can be retried from the list; "Retry failed uploads" stays available during a batch. Keep the page open until every bar is full.
- Media lands in private cloud storage (OneDrive), not in this repo. The browser asks a Google Apps Script web app for an upload session, then PUTs chunks to that session URL.
- The **server** decides the race folder. It matches the file's capture time (not a user-selected race) against Crossfade's four races — **Miami, Canada (Montreal), Austin (COTA) and Las Vegas**. The window is **seven days before the first practice day through three days after race day**, so setup, prep, and teardown in that window go in the race folder. Anything outside those windows, or with no usable date, goes to **Unsorted**.

```mermaid
flowchart LR
  P[Phones at the event] -->|chunked, resumable upload| S[Upload service]
  S -->|capture timestamp| R{Which race?}
  R --> M[Miami] & C[Canada] & A[Austin] & V[Las Vegas] & U[Unsorted]
```

## Intent and vision

The tool is built to be reused for future events with different audiences. The bigger goal is **consolidating media from many sources and contributors into one organized place**, so that editing into short-form and long-form videos can start on command. When Steven says start, the footage is already there and sorted, ready for the editor to cut.

## Stack

- **This repo:** static GitHub Pages site (HTML and JavaScript only; no build step). EXIF and MP4 date reading run in the browser. Custom domain in `CNAME`. `robots.txt` and a `noindex` meta tag discourage crawling.
- **Not in this repo:** Google Apps Script web app that creates Microsoft Graph resumable upload sessions into OneDrive and chooses the race folder.

Agent notes: [AGENTS.md](AGENTS.md). Successor handoff: [docs/HANDOFF.md](docs/HANDOFF.md).

## How to run and deploy

There is no compile or test suite.

- **Local preview:** open `index.html` or serve the repo root with any static file server. Uploads still call the deployed Apps Script URL in `index.html` (`const API`).
- **Frontend deploy:** merge to `main`. GitHub Pages publishes from the root of `main`. The custom domain is `crossfadef1.parentspad.com` (see `CNAME`). HTTPS is enforced on Pages.
- **Backend changes:** edit and redeploy the Google Apps Script web app (Execute as: Me; Who has access: Anyone). Do **not** commit Apps Script source or cloud credentials to this public repository.

Limits encoded in the page: photos and videos only, up to 10 GB each, up to 50 files per visit.

## Roadmap

- Reuse for other events and clients with custom branding and sort rules
- Pull in more media sources beyond phone uploads
- Hand-off into the editing pipeline for short- and long-form cuts

---

This repo holds only the public upload page. Uploaded media and the backend stay private. This README is updated as the project progresses.
