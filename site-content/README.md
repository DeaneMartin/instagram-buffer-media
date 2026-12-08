# Website content: Post of the day

This folder holds the inspiration and humour quote images made for the Instagram accounts **Real Farm Talk** (`@realfarmtalk`) and **Queenstown Tourism** (`@queenstowntourism`), plus a small JSON feed for each website to read.

```
site-content/
  README.md
  rft/
    feed.json
    YYYY-MM-DD-<slot>-<slug>.jpg     1080x1350
  qt/
    feed.json
    YYYY-MM-DD-<slot>-<slug>.jpg     1080x1350
```

`<slot>` is `inspiration` or `humour`.

## feed.json

A JSON array, **newest first**, capped at **60 entries**. Each entry:

| Field | Meaning |
| --- | --- |
| `date` | Post date, `YYYY-MM-DD` |
| `slot` | `"inspiration"` or `"humour"` |
| `publish_at` | The Instagram post time, ISO 8601 in UTC, e.g. `2026-12-08T12:30:00Z` |
| `image_url` | Public raw URL of the image on raw.githubusercontent.com |
| `quote` | The words painted on the image. A `/` separates lines; the last part is usually the smaller red tag line |
| `alt` | Alt text for the image |
| `caption_short` | A short line the website can show under the image |
| `ai_generated` | Always `true` for these quote images |
| `instagram_url` | The account page: `https://www.instagram.com/realfarmtalk/` or `https://www.instagram.com/queenstowntourism/` |
| `featured` | `true` for the humour post of the day |

Feed URLs:

- RFT: https://raw.githubusercontent.com/DeaneMartin/instagram-buffer-media/main/site-content/rft/feed.json
- QT: https://raw.githubusercontent.com/DeaneMartin/instagram-buffer-media/main/site-content/qt/feed.json

## How a website should use it

1. Fetch the feed for the site (`site-content/rft/feed.json` or `site-content/qt/feed.json`). Cache it for a few minutes; raw.githubusercontent.com caches for about 5 minutes.
2. Keep only entries whose `publish_at` has passed (compare with the current UTC time). This stops a post appearing on the website before it goes out on Instagram.
3. Of those, show the **newest** entry. If more than one entry shares that newest date, **prefer the one with `featured: true`** (the humour post).
4. Show the image from `image_url` with `alt` as its alt text, and `caption_short` underneath if wanted.
5. Link the image to `instagram_url`, and add a **"Follow us on Instagram"** button linking to the same `instagram_url`.
6. If `ai_generated` is `true`, show the label **"AI-generated image"**.
7. If the feed is empty, fails to load, or has no entry whose `publish_at` has passed, hide the Post of the day block.

### Example (JavaScript)

```js
async function postOfTheDay(feedUrl) {
  const feed = await (await fetch(feedUrl)).json();
  const now = Date.now();
  const live = feed.filter(e => Date.parse(e.publish_at) <= now);   // newest first
  if (!live.length) return null;
  const newestDate = live[0].date;
  const sameDay = live.filter(e => e.date === newestDate);
  return sameDay.find(e => e.featured) || sameDay[0];
}
```

## Adding entries (nightly routine)

- Images: push the JPEG as base64 to `cards/site-content__<account>__<YYYY-MM-DD-slot-slug>.jpg.b64` (one file per call), then trigger the decode workflow (id 436008213). The workflow writes it to `site-content/<account>/<YYYY-MM-DD-slot-slug>.jpg`. Check the raw URL loads.
- `feed.json`: add the new entry at the top, keep the array newest first, drop entries beyond 60, and commit the text file directly.
