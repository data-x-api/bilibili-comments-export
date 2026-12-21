# B 站评论怎么导出？给视频链接，评论和楼中楼回复一条命令存成 CSV

B 站视频评论导出：把视频链接或 BV 号交给 `bili_comments.py`，评论（加 `--replies` 连楼中楼回复一起）存成 Excel 能直接打开的 CSV，要的话再存一份 JSON。**不用登录 B 站，不用 Cookie，不用开浏览器**，一个 Python 文件、只用标准库。按页付费：一页最多 20 条，每页 $0.002（2026-12-16 的价目，脚本每次运行前会读现价），**导出 1,000 条评论大约 $0.10**；出错和超时不收费。数据来自 [DataXAPI](https://dataxapi.com/zh/?ref=gh-bilibili-comments-export) 的接口。

[不装也能用：网页版免费试导](https://dataxapi.com/zh/tools/bilibili-comment-export/?ref=gh-bilibili-comments-export) · [注册领 Key（可免费试用）](https://dataxapi.com/zh/signin/?ref=gh-bilibili-comments-export&button=gh-bilibili-comments-export) · [评论接口说明](https://dataxapi.com/zh/apis/bilibili/videos/comments/list/?ref=gh-bilibili-comments-export) · [回复接口说明](https://dataxapi.com/zh/apis/bilibili/comments/replies/list/?ref=gh-bilibili-comments-export) · [English](#english)

## 安装

```bash
npx skills add data-x-api/bilibili-comments-export      # 装成 AI 助手的技能（Claude Code、Codex、Cursor 等）
# 或者直接用脚本（Python 3.9 以上，不用装任何依赖）：
git clone https://github.com/data-x-api/bilibili-comments-export && cd bilibili-comments-export
```

## 用法

```bash
python3 bili_comments.py https://www.bilibili.com/video/BV1ECeJ65EZS          # 默认 5 页，约 100 条
python3 bili_comments.py BV1ECeJ65EZS --pages 20 --replies --json              # 20 页评论，带回复，另存 JSON
python3 bili_comments.py BV1ECeJ65EZS --sort latest --pages 10                 # 最新的评论在前
python3 bili_comments.py --file videos.txt --all --max-spend 1                 # 一行一个视频，每个拉到最后一页，全程最多花 $1
```

还没有 Key 也可以先跑：脚本只打印这次要拉几页、最多花多少、真实输出长什么样、去哪领 Key，不调用收费接口。拿到 Key 后 `cp .env.example .env` 填进去（或 `export DATAXAPI_API_KEY=...`），再跑同一条命令。

链接里有 BV 号就行（`?p=2`、`spm_id_from` 这些参数不影响）。b23.tv 短链接请先在浏览器打开，复制地址栏里带 BV 号的链接。

## 真实运行

2026 年 12 月 16 日，用 DataXAPI 的 Key 跑：

```text
$ python3 bili_comments.py https://www.bilibili.com/video/BV1ECeJ65EZS --pages 2 --replies --json --max-spend 0.10
[1/1] BV1ECeJ65EZS
  评论第 1 页：19 条，扣费 $0.002
    回复 314106078721：5 条
    回复 314104409745：18 条
    回复 314115271329：20 条
    （第 1 页其余 15 行回复从略）
  评论第 2 页：20 条，扣费 $0.002
    回复 317628563008：12 条
    （第 2 页其余 12 行回复从略）
  评论 39 条，回复 291 条，存到 out/BV1ECeJ65EZS.csv, out/BV1ECeJ65EZS.json
调用 33 次，共扣费 $0.066。出错和超时不收费。
```

2 页评论 + 31 条评论各 1 页回复 = 33 次调用，330 行。导出的前 40 行在 [examples/BV1ECeJ65EZS.csv](examples/BV1ECeJ65EZS.csv)（评论者名字和编号已替换）：

| type | reply_to | published_at_beijing | author_level | text | likes | replies |
|---|---|---|---:|---|---:|---:|
| comment | | 2026-09-16 12:09:56 | 6 | 第一反应还以为是集体被GPT盗号了[doge_金箍] | 354 | 5 |
| reply | 314106078721 | 2026-09-16 15:07:57 | 6 | 只有橘鸦是AI[给心心] | 62 | |
| comment | | 2026-09-16 11:49:00 | 6 | AI确实很危险，我现在都买不起电脑和新手机了[大哭] | 381 | 18 |
| reply | 314104409745 | 2026-09-16 11:54:22 | 6 | 而且只会越来越买不起 | 32 | |

## 输出哪些列

每个视频一个 `out/<BV 号>.csv`（带 BOM，Excel 打开中文不乱码），加 `--json` 另存 `out/<BV 号>.json`（接口原样返回的评论和回复）。

| 列 | 意思 |
|---|---|
| `video_bv` | 视频 BV 号 |
| `type` | `comment` 一级评论，`reply` 楼中楼回复（紧跟在它的评论后面） |
| `comment_id` | 评论或回复的编号 |
| `reply_to` | 回复的是哪一条（一级评论为空） |
| `published_at_beijing` / `published_at_utc` | 发布时间，北京时间和 UTC 各一列 |
| `author_name` / `author_id` | 评论者昵称和 UID |
| `author_level` | 评论者的 B 站等级 |
| `text` | 评论正文（表情写成 `[doge]` 这样） |
| `likes` | 点赞数 |
| `replies` | 这条评论下的回复数（只有一级评论有） |

## 花多少

| 做什么 | 接口 | 怎么算 |
|---|---|---|
| 评论 | `bilibili.videos.comments.list` | 每页一次，一页最多 20 条 |
| 回复（`--replies`） | `bilibili.comments.replies.list` | 每条有回复的评论每页一次，一页最多 20 条 |

2026-12-16 两个接口都是每页 $0.002（[现价](https://dataxapi.com/prices.json?ref=gh-bilibili-comments-export)，脚本运行前也会读一次）。按热门排（默认）一页约 20 条：**1,000 条评论约 50 页，大约 $0.10**；按最新排一页少些（7 到 9 条），同样条数花得多些。带回复时，回复另按页算，拿到评论才知道有几条有回复。

花费上限：每次调用带 `X-Max-Price`，比现价贵就不调；整次运行不超过 `--max-spend`（默认 $0.50），到了就停，已拿到的照样存下。出错和超时不收费；同一页重试带同一个 `Idempotency-Key`，不会扣两次。

## 参数

| 参数 | 默认 | 说明 |
|---|---|---|
| 视频 | | 链接或 BV 号，可以给多个 |
| `--file` | | 一行一个视频的文本文件 |
| `--pages N` | 5 | 每个视频拉几页评论 |
| `--all` | 关 | 拉到最后一页（受 `--max-spend` 限制） |
| `--sort` | `popular` | `popular` 热门在前，`latest` 最新在前 |
| `--replies` | 关 | 同时拉楼中楼回复 |
| `--reply-pages N` | 1 | 每条评论拉几页回复 |
| `--max-spend` | 0.50 | 整次运行最多花多少美元 |
| `--json` | 关 | 另存一份 JSON |
| `--out` | `out` | 输出目录 |
| `--dry-run` | 关 | 有 Key 也只看计划和花费 |

## 在 AI 助手里用

装成技能（`npx skills add data-x-api/bilibili-comments-export`）后直接说：“把这个 B 站视频的评论导出成表格，带回复，先告诉我要花多少。”技能写法见 [SKILL.md](SKILL.md)。

也可以一行接上 DataXAPI 的远程 MCP，让 AI 直接调同样的接口：

```bash
claude mcp add --transport http dataxapi "https://api.dataxapi.com/mcp?ch=gh-bilibili-comments-export" --header "Authorization: Bearer $DATAXAPI_API_KEY"
```

其他客户端看 [MCP 接入说明](https://dataxapi.com/zh/mcp/?ref=gh-bilibili-comments-export)。

## 常见问题

**B 站评论导出要登录吗？** 不用。脚本用你的 DataXAPI Key 调接口，不需要 B 站账号、Cookie 或浏览器。

**能导出全部评论吗？** 加 `--all` 一页页拉到最后，花费受 `--max-spend` 限制，评论很多时把它调大。

**楼中楼回复怎么导出？** 加 `--replies`。每条有回复的评论默认拉 1 页（最多 20 条），要更多用 `--reply-pages`。

**能一次导出多个视频吗？** 能，命令后面给多个链接，或者用 `--file` 给一个列表，每个视频各存一个 CSV。

**导出 1 万条评论要多少钱？** 按热门排约 500 页，按 2026-12-16 的价目大约 $1.00，记得把 `--max-spend` 设到 1 以上。

## English

**How do I export Bilibili comments?** Give `bili_comments.py` a video link or BV number. It saves the comments, and with `--replies` the replies under them, to a CSV that opens in Excel, plus JSON with `--json`. No Bilibili login, no cookies, no browser: one Python file, standard library only. You pay per page: up to 20 comments a page at $0.002 a page (prices of 16 December 2026; the script reads the live price before it runs), so **1,000 comments cost about $0.10**. Errors and timeouts are not charged.

```bash
git clone https://github.com/data-x-api/bilibili-comments-export && cd bilibili-comments-export
python3 bili_comments.py https://www.bilibili.com/video/BV1ECeJ65EZS --pages 20 --replies --json
```

After exporting with `--replies --json`, compare each top-level comment’s reported reply count with the number of replies saved under its ID, as in [our Bilibili test with 290 replies reported and 278 exported](https://dev.to/dataxapi/how-to-export-bilibili-comments-to-csv-and-keep-the-creators-replies-402n).

Without a key it prints how many pages it would fetch, the most it could cost and where to get a key, and calls nothing. Columns: video BV, `comment`/`reply`, ID, what it replies to, time (Beijing and UTC), commenter name, ID and level, text, likes, reply count. [Try it in the browser, no install](https://dataxapi.com/tools/bilibili-comment-export/?ref=gh-bilibili-comments-export) · [Get a key (free trial)](https://dataxapi.com/signin/?ref=gh-bilibili-comments-export&button=gh-bilibili-comments-export) · [Endpoint docs](https://dataxapi.com/apis/bilibili/videos/comments/list/?ref=gh-bilibili-comments-export)

## 说明

- [DataXAPI](https://dataxapi.com/zh/?ref=gh-bilibili-comments-export) 的示例项目，和 B 站没有关系。只导出公开评论；分享导出结果前请去掉昵称等个人信息。
- 问题请开 issue 或写信到 support@dataxapi.com。MIT 许可。

## 中断后从哪一页接着导

```sh
python3 bili_comments.py BV1ECeJ65EZS --pages 2 --replies --max-spend 0.02 --out out/batch1 --resume
```

从第一次就加 `--resume`，中途停了用同一把 Key、同样的输入和目录再跑。已成功的页从本地读，按编号去重后重建 CSV。想继续取，调大页数或 `--max-spend`，它是整个目录累计的美元上限，包含未确认请求的预留。请求中断后 23 小时内沿用原请求标识。游标失效时保留旧目录，另开目录从头取，两批之间排序可能变化。目录里有原始页和游标，请保密，同一时间只跑一个进程。
