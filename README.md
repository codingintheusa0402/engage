# engage

Static, phone-friendly daily checklist pages for Instagram engagement (comments, follows, likes),
served with GitHub Pages at `https://codingintheusa0402.github.io/engage/`.

The pages are **generated and committed by an external script**. Nothing in this repo builds them,
and you don't edit them by hand. Each run overwrites one page with that day's list.

## Layout

| Path | What it is | Updated by commit |
| --- | --- | --- |
| `index.html` | Empty placeholder root (`noindex`, title `.`) | — |
| `j8t2pt/index.html` | Daily checklist for the 💻 `he110w0r1.oi` account | `YYYY-MM-DD he1` |
| `bsqwqx/index.html` | Daily checklist for the 📷 `owol.snap` account | `YYYY-MM-DD owo` |
| `zkra73/index.html` | Checklist for the 🌙 `3am.mystery` account (last generated 2026-11-16) | `YYYY-MM-DD 3am` |
| `b7k7cy/index.html` | "⏰ 오늘 소통 남은 것" reminder: one card per account with what's left, linking to that account's page with `?d=YYYYMMDD` | `remind YYYY-MM-DD` |
| `robots.txt` | `Disallow: /` for all crawlers | — |
| `.nojekyll` | Serve files as-is (no Jekyll build) | — |

The folder names are random slugs, and every page sets `noindex,nofollow`, so the pages stay out of search results.

## What an account page contains

Each account page is one self-contained HTML file (inline CSS and JS, dark theme, max width 640 px, Korean UI):

1. **① 댓글 N**: posts to comment on. Each row links to the post, shows a short topic line and a
   suggested comment, and has a **댓글 복사** button. The button copies the text through the Clipboard API, or
   through a hidden `<textarea>` + `execCommand('copy')` when that API isn't available.
2. **② 팔로우 N**: accounts to follow (follower count and a short description), then like 2–3 recent posts.
3. **③ 좋아요 N**: existing accounts whose 1–2 recent posts to like.

An optional orange note at the top explains a short list (e.g. "⚠️ 오늘은 조건 맞는 계정이 2곳뿐이에요").

Behaviour:
- **Checkboxes are saved in `localStorage` on that device only**, keyed `eng-<account>-<date>`. Tapping a
  link marks its row done after 400 ms, and done rows fade to 35 % opacity. A new day gets a new key, so the
  list starts fresh, and old lists don't pile up.
- **KakaoTalk in-app browser**: if the user agent contains `KAKAOTALK`, the page reopens itself in the
  external browser via `kakaotalk://web/openExternal?url=…`.

## Running / hosting

- No setup, dependencies or build step. GitHub Pages serves the repo root as-is.
- Preview locally by opening any `*/index.html` in a browser, or run `python3 -m http.server` in the repo root
  and visit `http://localhost:8000/bsqwqx/`.
- There is no config or environment variable in this repo. The generator that writes the pages keeps its own
  settings outside it.
