# engage

Static, phone-first checklist pages for a daily Instagram engagement routine (comment, follow, like),
served with GitHub Pages at `https://codingintheusa0402.github.io/engage/`.

Every page is a single self-contained `index.html` (inline CSS and JS, no build step, no dependencies).
The pages are **generated and committed by an external script that is not in this repo**; this repo only
holds the published output. Hand edits are overwritten by the next daily run.

## Pages

| Path | What it is | Updated by commits named |
|------|------------|--------------------------|
| `b7k7cy/` | "⏰ 오늘 소통 남은 것" reminder: one card per account with the day's follow / comment counts, linking to that account's checklist | `remind YYYY-MM-DD` |
| `j8t2pt/` | Daily checklist for the 💻 `he110w0r1.oi` account | `YYYY-MM-DD he1` |
| `bsqwqx/` | Daily checklist for the 📷 `owol.snap` account | `YYYY-MM-DD owo` |
| `zkra73/` | Checklist for the `3am.mystery` account (last generated 2026-11-16, no longer updated) | `YYYY-MM-DD 3am` |
| `index.html` | Empty placeholder (`noindex`) so the site root shows nothing | — |

Directory names are random slugs on purpose: the pages are only reachable by link.

## What a checklist page does

Each account page (Korean UI) has three sections:

1. **① 댓글 N** — post links, each with a ready-made comment and a **댓글 복사** button (Clipboard API,
   falls back to `document.execCommand('copy')`).
2. **② 팔로우 N** — new accounts to follow, plus like 2–3 recent posts.
3. **③ 좋아요 N** — existing accounts whose recent 1–2 posts get a like.

A header line shows the estimated time and reminds you to check that the Instagram app is on the right
account; an orange note appears when fewer matching accounts than usual were found.

- Tapping a link or a checkbox marks the row done (dimmed). Ticks are kept in `localStorage` on that
  device only, under the key `eng-<account>-<YYYY-MM-DD>`, so each day starts fresh.
- Opened inside the KakaoTalk in-app browser, the page redirects itself to the external browser
  (`kakaotalk://web/openExternal`).
- The reminder page links with `?d=YYYYMMDD`; the pages do not read it (it only makes each day's link unique).

## Privacy / indexing

- `robots.txt` disallows all crawlers, and every page carries `<meta name="robots" content="noindex,nofollow">`.
- `.nojekyll` makes GitHub Pages serve the files as-is.

## Running locally

No setup. Open any `*/index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000   # then open http://localhost:8000/bsqwqx/
```

## History

- 2026-11-30 → 2026-12-06: daily regenerations of `b7k7cy/`, `j8t2pt/` and `bsqwqx/` (new dates, targets,
  comments and counts). Page layout and behaviour unchanged.
