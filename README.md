# engage

Static GitHub Pages site with daily, phone-friendly Instagram engagement checklists (one page per account, plus a
daily reminder page). The pages are written in Korean and generated outside this repo; every commit here is a
regenerated page. Nothing in the repo is built or run.

Published at `https://codingintheusa0402.github.io/engage/`.

## Layout

| Path | What it is |
| --- | --- |
| `index.html` | Empty placeholder root page (`noindex`). |
| `robots.txt` | `Disallow: /` for all crawlers. |
| `.nojekyll` | Serve files as-is (no Jekyll build). |
| `b7k7cy/index.html` | Daily reminder "⏰ 오늘 소통 남은 것": one card per account with its remaining follows / comments / likes, linking to that account's checklist (`?d=YYYYMMDD`). |
| `j8t2pt/index.html` | Checklist for the 💻 he110w0r1.oi account. |
| `bsqwqx/index.html` | Checklist for the 📷 owol.snap account. |
| `zkra73/index.html` | Checklist for the 3am.mystery account (last regenerated 2026-11-16). |

Directory names are random slugs, and every page carries `noindex,nofollow`, so the pages are reachable only by link.

## What a checklist page does

Each account page shows the date, an estimated time, a reminder to check that the Instagram app is on the right
account, and a warning when only a few accounts matched that day's criteria. It then lists three sections:

1. **댓글 (comments)**: a post link plus a pre-written comment with a **댓글 복사** button (Clipboard API, with a
   `textarea` + `execCommand('copy')` fallback).
2. **팔로우 (follows)**: profiles to follow, then like 2–3 recent posts.
3. **좋아요 (likes)**: existing accounts to like 1–2 recent posts on.

Each row has a checkbox. Opening a link ticks it automatically. Ticks are saved only in the phone's `localStorage`
under the key `eng-<account>-<date>`, so a new day's page starts empty. Opened inside the KakaoTalk in-app browser,
a page redirects itself to the external browser (`kakaotalk://web/openExternal`).

The pages have no external scripts or styles and need no build step or configuration.

## Updating

Overwrite each folder's `index.html` with the newly generated page and push to `main`. Typical
daily commits are `YYYY-MM-DD he1` (`j8t2pt`), `YYYY-MM-DD owo` (`bsqwqx`) and `remind YYYY-MM-DD` (`b7k7cy`).
To preview locally, open the HTML file in a browser or run `python3 -m http.server` in the repo root.
