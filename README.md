# Social Content Dashboard · 社交媒体内容仪表盘

A one-page dashboard for Cindy Ng's Instagram (@cindyng_realestate) and 小红书 content. Load the export files and see which posts and topics work, which videos need a stronger opening, cover, middle or ending, and what to make next.

一页式内容仪表盘，支持 Instagram 和小红书：载入导出的文件，就能看到哪些帖子和主题表现好、哪些视频要改开头／封面／中段／结尾，以及下一条可以拍什么。

**Live page:** https://cindyngproperties.github.io/my-business-dashboard/

## How to use

**Instagram (.csv)**
1. Meta Business Suite → **Insights → Content → Export data** → **Instagram** → your account → **Post** → pick a date range → **Generate** → **Download export**.
2. Optional, per reel: in the Instagram app open the reel → **View insights** → type in the **skip rate**, **average watch time** and the second where the retention graph drops most.

**小红书 (.xlsx)**
1. Creator centre (creator.xiaohongshu.com) → **数据看板 → 内容分析**.
2. Set **50 条/页** so every note is on one page (the export only includes the page you are looking at), then press **导出数据**.
3. Optional, per video: type in the video's length (and, from 分析详情, the second where viewers drop).

Then press **Load export file** on the dashboard (or drop the files on the page). Switch between **Instagram**, **小红书** and **All platforms** at the top. Pick each video's style (Talking head, B-roll + text, Voiceover, Slideshow) to get the style battle.

## Privacy

- Files are read in your browser and kept in that browser only (localStorage). Nothing is uploaded; the page makes no requests to other sites.
- The published page contains no data. Never commit CSV or Excel files (`.gitignore` blocks them, and the publish workflow refuses to run if one is committed).

## What the lights mean

Each post is compared with your own median post on the same platform:

- **Winner**: 1.5× your median views or more
- **Fix opening** (IG): skip rate over 65% (or, without a skip rate, a reel well under your median views)
- **Fix cover** (小红书): cover click rate under ¾ of your usual
- **Fix middle**: viewers watched less than 35% of the video
- **Fix payoff**: got views, but few shares + saves (per 1,000 reached on IG, per 1,000 views on 小红书)

## Files

- `index.html`: the whole dashboard (HTML, CSS and JavaScript in one file, no build step; reads .xlsx with the browser's own unzip)
- `.github/workflows/publish-site.yml`: publishes `index.html` to GitHub Pages on every push to `main`

Earlier versions of this repository held a business dashboard starter; it is still in the git history.
