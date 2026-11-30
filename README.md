# DUNE landing page

Landing page and product videos for [DUNE](https://dune.dyzo.ai), the attendance, leave and salary app for teams of every size.

## Pages

| File | What it is |
|---|---|
| `index.html` | Landing page (English) |
| `product-video.html` | Animated product video, 16:9 (1920×1080) |
| `product-video-916.html` | Animated product video, 9:16 (1080×1920) for Reels/Shorts |

The landing page is static HTML: open it in a browser or serve the folder with any static host.

## Videos

Rendered MP4s are in `videos/`:

- `dune-product-video-16x9.mp4`: 1920×1080, 30fps, 41.5s
- `dune-product-video-9x16.mp4`: 1080×1920, 30fps, 41.5s

Light web copies used on the landing page are in `videos/web/` (1.6 MB and 1.3 MB, no audio) with poster images. The page shows the 16:9 video on desktop and the 9:16 video on phones (640px and below). A video loads only when its section scrolls into view, plays muted on a loop, and pauses when scrolled away. Visitors with reduced motion turned on get the poster and a Play button.

## Re-rendering a video

Needs Google Chrome and ffmpeg (`brew install ffmpeg`).

```bash
cd tools && npm install
python3 -m http.server 8765 --directory ..   # in another terminal
node record.js "http://localhost:8765/product-video.html?rec" ../videos/dune-product-video-16x9.mp4 30 1920 1080
node record.js "http://localhost:8765/product-video-916.html?rec" ../videos/dune-product-video-9x16.mp4 30 1080 1920
```

## Hosting

The page is an ad landing page at `https://dune.dyzo.ai/attendance-app/`, separate from the home page (`og:url` and `og:image` point there). It carries `noindex`, so search engines leave it out: keep it out of the sitemap, and don't block it in `robots.txt`, since Google Ads and Meta need to crawl it and search engines need to see the `noindex`. Put `index.html`, `favicon.svg`, `dune-by-dyzo.svg`, `img/` and `videos/web/` in an `attendance-app/` folder. Asset paths are relative, so `/attendance-app` without the trailing slash must redirect to `/attendance-app/`, or the images and videos load from the site root instead.

## Before going live

- Confirm salary slips, geo-fencing and the setup times with the product team.
- `img/app-punch.webp` shows a staff member's name, photo and the office address; get their consent or replace it.
