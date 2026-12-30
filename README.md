# bilibili-creator-monitor: daily snapshots of Bilibili creators and their videos, in a CSV

[中文说明](#中文说明)

Track a few Bilibili creators (UP 主) and their newest videos, day by day: **followers**, **video count** and **total likes** for each creator, plus the **views, likes, coins, favorites, shares, comments and danmaku** count of their newest uploads. Every run adds one row per creator to `creators.csv` and one row per video to `videos.csv`, then prints a short report: how the follower numbers moved since the previous run, which videos were uploaded since then, and which gained the most views. One Python file, standard library only.

Part of [okdata](https://okdata.online/?src=gh-bilibili-creator-monitor): Chinese social media data in English, for people and AI agents. No Bilibili account, no Chinese phone number, no cookies, no browser automation. Run it by hand, from cron, or let the included GitHub Action take a snapshot every morning.

中文：每天记一遍关注的 B 站 UP 主：粉丝数、视频数、总获赞，以及最新视频的播放、点赞、投币、收藏、转发、评论和弹幕数。每次运行后 `creators.csv` 加 UP 主的一行，`videos.csv` 加视频的若干行，再打一份报告：粉丝和上次比怎么变的、有哪些新视频、哪些视频播放涨得最快。一个 Python 文件，只用标准库，本机跑、定时跑或让 GitHub Action 每天早上自动跑都行。

## Quick start

```bash
export OKDATA_API_KEY=okd_...  # get a key at okdata.online (free trial: $0.20 of credit)
python3 monitor.py --creator 946974 --creator 517327498 --videos 5
```

Saves the snapshot to `data/creators.csv` and `data/videos.csv`, then prints a report:

```console
Bilibili creator monitor, run 2026-11-23 18:10 China time (first run)

Creators (change since their previous snapshot):
  creator           UID         followers  change  videos  change  total likes
  罗翔说刑法        517327498  32,180,766       -     498       -  101,190,452
  央视新闻          456664753  25,024,971       -  11,328       -  513,614,964
  影视飓风          946974     19,162,175       -     939       -  132,819,766
  老师好我叫何同学  163637592  13,080,521       -     102       -   67,103,295

Videos posted in the last 7 days: 6
  影视飓风 · posted 2026-11-17 17:00 · 2,208,985 views · 71,947 likes · 15,714 coins · 12,790 favorites
    失败公司的成功产品？GoPro相机评测…
    https://www.bilibili.com/video/BV17osu6pEP9
  央视新闻 · posted 2026-11-23 09:46 · 44,798 views · 4,193 likes · 323 coins · 526 favorites
    从长期卧床到重拾生活自理能力！脑机接口技术让他们重新拥抱生活
    https://www.bilibili.com/video/BV1K5ynz8EwW
  央视新闻 · posted 2026-11-23 10:40 · 26,741 views · 3,396 likes · 38 coins · 281 favorites
    APEC的深圳启示：如何把一座城变成创新试验场？
    https://www.bilibili.com/video/BV148yJz8E9f
  央视新闻 · posted 2026-11-23 09:30 · 25,284 views · 3,297 likes · 338 coins · 276 favorites
    重新介绍一下，她叫段睿，不止“蔡磊之妻”丨相对论
    https://www.bilibili.com/video/BV1ndy5zTEMH
  央视新闻 · posted 2026-11-23 08:55 · 13,393 views · 2,201 likes · 44 coins · 154 favorites
    【财经老王】宏观数据和个体微观的温差来自哪儿？
    https://www.bilibili.com/video/BV1iYynzjE93
  ...and 1 more in videos.csv

First snapshot saved. Run it again tomorrow to see new videos, the biggest movers and how followers changed.
```

**How much**: $0.0025 per call; per creator one call for the profile, one for its uploads and one per video. Four creators with 5 videos each is 28 calls, $0.07. Run it once a day: the API may answer a repeat within a few hours from its cache (profiles up to 6 hours, video stats up to 1 hour), and `fetched_at` says when the numbers were read.

**Where the data comes from**: the okdata API ([okdata.online](https://okdata.online/?src=gh-bilibili-creator-monitor), not affiliated with Bilibili). The API key goes in the `OKDATA_API_KEY` environment variable. A new account usually comes with $0.20 of free credit.

**An actual run**: the report above was generated from one real run (23 calls, $0.044); the CSVs it saved are in [`examples/`](examples/). In that run the upload list of 老师好我叫何同学 timed out, so it has a profile row and no video rows.

## Options

```bash
python3 monitor.py --creator 946974 --creator 517327498 --videos 5 --lang zh
python3 monitor.py --creator https://space.bilibili.com/946974 --videos 10 --dry-run
python3 monitor.py --report-only --lang zh
```

- `--creator UID`: a creator's UID (mid, the number after `space.bilibili.com/` in the space link) or the full link. Repeat for each creator you want to follow.
- `--videos N`: newest videos to record per creator, one call each (default 5, max 60).
- `--out DIR`: folder for the CSV files (default `data`).
- `--top N`: new videos and movers to list in the report (default 5).
- `--lang en|zh`: language of the report (default `en`).
- `--budget USD`: refuse runs that could cost more (default 0.5).
- `--dry-run`: print the plan and the most it can cost, then stop.
- `--report-only`: print the report from the saved CSVs without calling anything.

## The CSVs

**`creators.csv`**: one row per creator per run, with the numbers as of that run.

| Column | Meaning |
|--------|---------|
| `run_at` | When this run happened (UTC, ISO 8601) |
| `creator` | The creator's UID (mid) |
| `name` | Display name at snapshot time |
| `followers` | Follower count |
| `videos` | Total video count (posts) |
| `likes` | Total likes the creator has received |
| `fetched_at` | When these numbers were read from Bilibili (a cached profile stays the same as an earlier run's) |

**`videos.csv`**: one row per video per run.

| Column | Meaning |
|--------|---------|
| `run_at` | When this run happened |
| `creator` | The creator's UID |
| `bvid` | The video's BV id |
| `url` | Direct link to the video |
| `title` | Title at snapshot time (up to 200 characters) |
| `published_at` | When the video was posted (UTC, ISO 8601) |
| `duration_s` | Length in seconds |
| `views` | View count |
| `likes` | Like count |
| `coins` | Coin count (投币) |
| `favorites` | Favorite count (收藏) |
| `shares` | Share count |
| `comments` | Comment count |
| `danmaku` | Danmaku count (弹幕) |
| `fetched_at` | When these numbers were read |

Cells beginning with `=` or `+` are prefixed with `'` so spreadsheets show them instead of treating them as formulas.

A later run appends new rows; earlier rows are never changed.

## Tests

```bash
python3 -m unittest discover -s tests
```

The tests run against a local mock of the API (no network, no cost) and check that the saved [`examples/`](examples/) are what the tool generates from that data.

## Run it daily with a GitHub Action

Fork this repository, then go to **Settings → Secrets and variables → Actions → Variables** and add:

- `CREATORS`: space-separated UIDs or space.bilibili.com links of the creators to follow, e.g. `946974 517327498`
- `VIDEOS`: newest videos to record per creator (optional; default 5)
- `REPORT_LANG`: `en` or `zh` (optional; default `en`)

Under **Secrets**, add `OKDATA_API_KEY` with your key. The workflow runs every morning at 00:41 UTC (08:41 China time) and commits the updated CSVs back to the `data/` folder. Without a key it skips quietly. If you are tracking competitors, consider making the repository private.

## Run it in Colab

Open [`bilibili_creator_monitor.ipynb`](bilibili_creator_monitor.ipynb) in Colab or Kaggle: [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/okdataapi/bilibili-creator-monitor/blob/main/bilibili_creator_monitor.ipynb)

Pick the creators to follow and run. It prints the report, the data as a table, and a chart of views.

## Let AI use it directly

The same Bilibili endpoints are also available through okdata's remote MCP server (`https://api.okdata.online/mcp`) for Claude Code, Cursor, Dify and other agents, so you can ask "how is 影视飓风's latest video doing on Bilibili?" or "which of the creators I follow gained the most followers this week?" and have Claude build the report from live data. Setup: [okdata.online/mcp](https://okdata.online/mcp/?src=gh-bilibili-creator-monitor).

## Notes

- A sample project by [okdata](https://okdata.online/?src=gh-bilibili-creator-monitor), not affiliated with Bilibili. The script only calls the okdata API.
- Public creators and public counts only. Use the data to study content and trends, not to build profiles of people.

---

## 中文说明

每天记一遍关注的 B 站 UP 主，把**粉丝数**、**视频数**、**总获赞**，以及最新视频的**播放量、点赞、投币、收藏、转发、评论和弹幕数**存进 CSV，每次运行后打一份简短报告：粉丝和上次比怎么变的、有哪些新视频、哪些视频播放涨得最快。一个 Python 文件，只用标准库。

[okdata](https://okdata.online/zh/?src=gh-bilibili-creator-monitor) 的示例项目（社交媒体数据的英文 API，给人和 AI 用）。不用 B 站账号、不用中国手机号、不用 Cookie、不用浏览器自动化。本机手动跑、定时任务跑，或让附带的 GitHub Action 每天早上自动跑一次。

## 快速开始

```bash
export OKDATA_API_KEY=okd_...  # 在 okdata.online 注册拿 Key（新注册的账户一般自带 $0.20 试用额度）
python3 monitor.py --creator 946974 --creator 517327498 --videos 5 --lang zh
```

把快照存进 `data/creators.csv` 和 `data/videos.csv`，再打一份报告：

```console
B 站 UP 主监控，2026-11-23 18:10（中国时间）运行，第一次运行

UP 主（和它上一次的记录相比）：
  UP 主             UID              粉丝  变化    视频  变化       总获赞
  罗翔说刑法        517327498  32,180,766     -     498     -  101,190,452
  央视新闻          456664753  25,024,971     -  11,328     -  513,614,964
  影视飓风          946974     19,162,175     -     939     -  132,819,766
  老师好我叫何同学  163637592  13,080,521     -     102     -   67,103,295

最近 7 天发布的视频：6 个
  影视飓风 · 2026-11-17 17:00 发布 · 播放 2,208,985 · 点赞 71,947 · 投币 15,714 · 收藏 12,790
    失败公司的成功产品？GoPro相机评测…
    https://www.bilibili.com/video/BV17osu6pEP9
  央视新闻 · 2026-11-23 09:46 发布 · 播放 44,798 · 点赞 4,193 · 投币 323 · 收藏 526
    从长期卧床到重拾生活自理能力！脑机接口技术让他们重新拥抱生活
    https://www.bilibili.com/video/BV1K5ynz8EwW
  央视新闻 · 2026-11-23 10:40 发布 · 播放 26,741 · 点赞 3,396 · 投币 38 · 收藏 281
    APEC的深圳启示：如何把一座城变成创新试验场？
    https://www.bilibili.com/video/BV148yJz8E9f
  央视新闻 · 2026-11-23 09:30 发布 · 播放 25,284 · 点赞 3,297 · 投币 338 · 收藏 276
    重新介绍一下，她叫段睿，不止“蔡磊之妻”丨相对论
    https://www.bilibili.com/video/BV1ndy5zTEMH
  央视新闻 · 2026-11-23 08:55 发布 · 播放 13,393 · 点赞 2,201 · 投币 44 · 收藏 154
    【财经老王】宏观数据和个体微观的温差来自哪儿？
    https://www.bilibili.com/video/BV1iYynzjE93
  ……另有 1 个，见 videos.csv

第一份快照已存下。明天再跑一次，就能看到新视频、播放涨得最多的视频和粉丝变化。
```

**价格**：每次调用 $0.0025；每个 UP 主一次 profile 调用、一次 uploads 调用，再加上每个视频一次 detail 调用。4 个 UP 主各拿 5 个视频，28 次调用，$0.07。建议一天跑一次：几小时内重复的请求可能直接用缓存回答（UP 主资料最长 6 小时，视频数据最长 1 小时），`fetched_at` 写明数字是什么时候读的。

**数据来源**：okdata API（[okdata.online/zh](https://okdata.online/zh/?src=gh-bilibili-creator-monitor)，和 B 站官方无关）。API Key 放在 `OKDATA_API_KEY` 环境变量里。新注册的账户一般自带 $0.20 试用额度。

**真实运行**：上面的报告从一次真实运行生成（23 次调用，$0.044）；存下的 CSV 在 [`examples/`](examples/)。那次运行里老师好我叫何同学的投稿列表超时，所以它只有 UP 主那一行，没有视频行。

## 选项

```bash
python3 monitor.py --creator 946974 --creator 517327498 --videos 5 --lang zh
python3 monitor.py --creator https://space.bilibili.com/946974 --videos 10 --dry-run
python3 monitor.py --report-only --lang zh
```

- `--creator UID`：UP 主的 UID（mid，空间链接 `space.bilibili.com/` 后面的数字）或完整链接。每个要关注的 UP 主重复一次。
- `--videos N`：每个 UP 主记录最新几个视频，每个视频一次调用（默认 5，最多 60）。
- `--out DIR`：CSV 文件的文件夹（默认 `data`）。
- `--top N`：报告里列出几个新视频和涨得最快的视频（默认 5）。
- `--lang en|zh`：报告语言（默认 `en`）。
- `--budget USD`：拒绝可能超过这个花费的运行（默认 0.5）。
- `--dry-run`：打印计划和最多会花多少钱，然后停下。
- `--report-only`：从已保存的 CSV 打印报告，不调用任何接口。

## CSV 文件

**`creators.csv`**：每个 UP 主每次运行一行，记录那次运行时的数字。

| 列 | 含义 |
|----|------|
| `run_at` | 这次运行的时间（UTC，ISO 8601） |
| `creator` | UP 主的 UID（mid） |
| `name` | 快照时的显示名称 |
| `followers` | 粉丝数 |
| `videos` | 总视频数（posts） |
| `likes` | UP 主收到的总获赞数 |
| `fetched_at` | 这些数字从 B 站读取的时间（缓存的 profile 和上一次运行的时间一样） |

**`videos.csv`**：每个视频每次运行一行。

| 列 | 含义 |
|----|------|
| `run_at` | 这次运行的时间 |
| `creator` | UP 主的 UID |
| `bvid` | 视频的 BV 号 |
| `url` | 视频链接 |
| `title` | 快照时的标题（最多 200 字符） |
| `published_at` | 视频发布时间（UTC，ISO 8601） |
| `duration_s` | 时长（秒） |
| `views` | 播放量 |
| `likes` | 点赞数 |
| `coins` | 投币数 |
| `favorites` | 收藏数 |
| `shares` | 转发数 |
| `comments` | 评论数 |
| `danmaku` | 弹幕数 |
| `fetched_at` | 这些数字读取的时间 |

以 `=` 或 `+` 开头的格子会加一个 `'` 前缀，这样电子表格软件会显示它们而不是当成公式运行。

后续运行追加新行；之前的行不会改变。

## 测试

```bash
python3 -m unittest discover -s tests
```

测试用本地的 API mock 运行（不走网络，不花钱），检查保存的 [`examples/`](examples/) 是不是工具从那些数据生成的。

## 用 GitHub Action 每天自动跑

Fork 这个仓库，然后去 **Settings → Secrets and variables → Actions → Variables** 添加：

- `CREATORS`：空格分隔的 UID 或 space.bilibili.com 链接，比如 `946974 517327498`
- `VIDEOS`：每个 UP 主记录最新几个视频（可选，默认 5）
- `REPORT_LANG`：`en` 或 `zh`（可选，默认 `en`）

在 **Secrets** 下添加 `OKDATA_API_KEY`，填你的 Key。工作流每天早上 00:41 UTC（中国时间 08:41）运行一次，把更新后的 CSV 提交回 `data/` 文件夹。没配 Key 的话这个任务会直接跳过，不会报错。盯竞品的话，建议把仓库设成私有。

## 在 Colab 里跑

在 Colab 或 Kaggle 里打开 [`bilibili_creator_monitor.ipynb`](bilibili_creator_monitor.ipynb)：[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/okdataapi/bilibili-creator-monitor/blob/main/bilibili_creator_monitor.ipynb)

选要关注的 UP 主，然后运行。它会打印报告、数据表格和播放量的图表。

## 让 AI 直接用

同样的 B 站接口也可以通过 okdata 的远程 MCP（`https://api.okdata.online/mcp`）接进 Claude Code、Cursor、Dify，直接问「影视飓风最新视频在 B 站表现怎么样？」「我关注的 UP 主里这周谁涨粉最多？」。接入方法见 [okdata.online/zh/mcp](https://okdata.online/zh/mcp/?src=gh-bilibili-creator-monitor)。

## 说明

- 这是 [okdata](https://okdata.online/zh/?src=gh-bilibili-creator-monitor) 的示例项目，和 B 站官方无关，脚本只调用 okdata 的接口。
- 只用公开 UP 主和公开的数字。请用来研究内容和趋势，不要用来给人建档案。

## License

MIT, see [LICENSE](LICENSE).
