# FxTwitter Post Reader

Read a single X post whose URL or ID is known, without login and without opening a browser. Standing route: a known post → this ladder; discovery/search → a search tool; your own account data → the official X API.

All routes verified working on 2026-11-17 against a test post.

## The ladder (use in this order; if one fails, move to the next — never repeat a failed route)

### 1. FxTwitter (primary — richest data)
```
curl -s "https://api.fxtwitter.com/<user>/status/<post_id>"
```
- Username and post ID come from the post URL.
- JSON carries: full text (`text`), author info, likes / reposts / replies / views, media URLs (photos and mp4 direct URLs + thumbnails).
- Quote posts: the quoted post's full text is nested under `quote` — read it too.
- A trailing `https://t.co/...` in the text is the media link, not body text.

### 2. vxTwitter (fallback — when FxTwitter is down)
```
curl -s "https://api.vxtwitter.com/<user>/status/<post_id>"
```
- Nearly the same JSON but field names differ (`text` / `user_name` / `likes`; quote is under `qrt`). No `views`.
- Numbers can be stale — confirm exact counts on FxTwitter.

### 3. Official oEmbed (last resort — hardest to block)
```
curl -sL "https://publish.twitter.com/oembed?url=<url-encoded post URL>"
```
- `-L` is required (301 redirect). Fetch with curl; browser text fetch can fail on domain restrictions.
- Returns text and author only — no counts, and no direct image URLs (only the pic.twitter.com link inside the html).

### 4. Account profile (when the person, not a post, is the question)
```
curl -s "https://api.fxtwitter.com/<user>"
```
- Followers, bio, post count, join date.

## Rules
- Read-only. Never like, follow, reply, post, or log in through these routes.
- Public posts only. If a post is protected or deleted, say plainly that it cannot be read.
- FxTwitter and vxTwitter are unofficial volunteer-run services and do go down; that is what the ladder is for.
- Photo URLs: append `?name=orig` for the original size. For videos, check the thumbnail first and download the mp4 only when needed.
- Counts are "as of retrieval" — they grow between reads.
