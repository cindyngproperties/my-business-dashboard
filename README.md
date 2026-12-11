# IG Content Dashboard · Instagram 内容仪表盘

A one-page dashboard for @cindyng_realestate's Instagram content. Load the post export from Meta Business Suite and see which posts and topics work, which reels need a stronger opening, middle or ending, and what to make next.

一页式 Instagram 内容仪表盘：载入 Meta Business Suite 导出的 CSV，就能看到哪些帖子和主题表现好、哪些 Reels 要改开头／中段／结尾，以及下一条可以拍什么。

**Live page:** https://cindyngproperties.github.io/my-business-dashboard/

## How to use

1. Meta Business Suite → **Insights → Content → Export data** → **Instagram** → your account → **Post** → pick a date range → **Generate** → **Download export**.
2. Open the dashboard and press **Load IG export (.csv)** (or drop the file on the page).
3. Optional, per reel: in the Instagram app open the reel → **View insights** → type in the **skip rate**, **average watch time** and the second where the retention graph drops most. Pick each reel's **video style** (Talking head, B-roll + text, Voiceover, Slideshow).

## Privacy

- The CSV is read in your browser and kept in that browser only (localStorage). Nothing is uploaded; the page makes no requests to other sites.
- The published page contains no Instagram data. Never commit CSV or Excel files (`.gitignore` blocks them, and the publish workflow refuses to run if one is committed).

## What the lights mean

Each post is compared with your own median post:

- **Winner**: 1.5× your median views or more
- **Fix opening**: skip rate over 65% (or, without a skip rate, a reel well under your median views)
- **Fix middle**: viewers watched less than 35% of the reel
- **Fix payoff**: got views, but few shares + saves for its reach

## Files

- `index.html`: the whole dashboard (HTML, CSS and JavaScript in one file, no build step)
- `.github/workflows/publish-site.yml`: publishes `index.html` to GitHub Pages on every push to `main`

Earlier versions of this repository held a business dashboard starter; it is still in the git history.
