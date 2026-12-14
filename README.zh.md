# SocialToAI 技能：要结果，不用拼接口

[English](README.md)

12 个技能，让 AI 读 X、Reddit、TikTok、Instagram、YouTube、LinkedIn、小红书、抖音等平台上的公开内容，交回一份做好的结果：一张能直接用的表，每行都能点回原帖，并写明花了多少积分。**只读公开内容，不发帖。** 不用你的平台账号。SocialToAI 团队发布。

## 你会拿到什么

2026-12-10 在线上真实跑的一次（[整张表](plugins/socialtoai/skills/brand-weekly-across-platforms/examples/example.md)）：

> **你：** 这周 Notion 在 X、Reddit、TikTok、Instagram、YouTube 上都被怎么说？出一张表，带帖子。
>
> **AI：** 5 个平台读了 140 条，111 条在说 Notion：正面 49%、中性 31%、负面 21%。Reddit 最特别，负面 57%（23 条里 13 条），主要是免费版新加的块数上限；TikTok 正面 88%（25 条里 22 条）。每个平台一行，下面列出各平台热度最高的帖子和链接。
>
> **花费：** 84 积分，$0.28。
>
> 只要新帖提醒，可以先看报价，跳过做表。上例五个平台做表 84 积分，另设每周提醒，第一轮记基线，之后有新帖才发链接。做表加两轮检查共 252 积分。免费账户有 100 积分，做表后只剩 16，余额不足时监控会暂停。想试提醒，请先缩小范围再确认。免费账户限一个监控，最多五个平台。加上小红书的六平台表共 120 积分。成功检查即使没有新帖也可能扣费，记得按需暂停。

品牌和关键词都能定时检查。先看报价，你确认后再创建。第一轮成功运行会记下已有内容，之后发现新增才发提醒。可以用邮箱、Webhook 或飞书、企业微信、Slack 群接收。要看新一期完整表格，需另跑一次。

## 安装

```bash
# 任何读 Agent Skills 的客户端：Claude Code、Codex、Cursor 等
npx skills add socialtoai/socialtoai-skills

# 只装一个
npx skills add socialtoai/socialtoai-skills --skill keyword-new-posts
```

```bash
# Claude Code 插件：连 MCP 连接一起装
/plugin marketplace add socialtoai/socialtoai-skills
/plugin install socialtoai@socialtoai
/mcp
```

其他 MCP 客户端：添加 `https://mcp.socialtoai.com/mcp`，登录即可。各客户端步骤见 [socialtoai-mcp](https://github.com/socialtoai/socialtoai-mcp)。

不装插件时，第一次用会请你接入：一条命令或一个地址，然后登录。登录时自动建账户，送 **100 积分，不用绑卡**。中途积分用完，技能会把做完的部分交给你，给一个购买链接，买完从停下的地方继续。

## 技能清单

每个技能都写明费用，跑得多之前会先报价。前三个的积分为 2026-12-10 查询，其余为 2026-11-05。

| 技能 | 你给它 | 你拿到 | 积分约 | 示例 |
| --- | --- | --- | --- | --- |
| `brand-weekly-across-platforms` | 一个品牌或竞品名 | 本周跨平台证据表：X、Reddit、TikTok、Instagram、YouTube、小红书等，每平台的正负面、主要说法、热度最高的帖子和链接 | 84（5 个平台），120（6 个） | [录制](plugins/socialtoai/skills/brand-weekly-across-platforms/examples/example.md) |
| `keyword-new-posts` | 关键词和起止日期 | 各平台新帖去重后的一张表，带链接；一句话改成每天推送 | 每轮 10–22 | [录制](plugins/socialtoai/skills/keyword-new-posts/examples/example.md) |
| `comment-pain-table` | 任意平台的帖子链接 | 痛点、诉求、提到的替代品三栏表，每条带出处评论链接 | 6（3 个帖子） | [录制](plugins/socialtoai/skills/comment-pain-table/examples/example.md) |
| `reddit-x-complaints` | 一个产品 | 抱怨分类和占比、期待、换用信号 | 88 | [录制](plugins/socialtoai/skills/reddit-x-complaints/examples/example.md) |
| `xiaohongshu-competitor-notes` | 竞品链接或关键词 | 跑赢平时的笔记、逐篇拆解、选题 | 126–186 | [录制](plugins/socialtoai/skills/xiaohongshu-competitor-notes/examples/example.md) |
| `douyin-comment-pain-points` | 视频链接或关键词 | 按占比排序的痛点，用评论者原话 | 62 | [录制](plugins/socialtoai/skills/douyin-comment-pain-points/examples/example.md) |
| `comment-purchase-drivers` | 讲产品的内容 | 为什么买、为什么犹豫、卖点草稿 | 62–132 | [录制](plugins/socialtoai/skills/comment-purchase-drivers/examples/example.md) |
| `weekly-brand-report` | 品牌和竞品 | 可以直接转发的周报，和上周对比 | 每周 36–348 | [录制](plugins/socialtoai/skills/weekly-brand-report/examples/example.md) |
| `overseas-reputation-check` | 品牌英文名 | 海外情绪、风险信号、英文原话和翻译 | 214 | [录制](plugins/socialtoai/skills/overseas-reputation-check/examples/example.md) |
| `creator-shortlist` | 领域和需求 | 初筛名单，含匹配理由和风险 | 139（抖音） | [录制](plugins/socialtoai/skills/creator-shortlist/examples/example.md) |
| `trending-topic-ideas` | 一个领域 | 10 个带证据的选题 | 118 | [录制](plugins/socialtoai/skills/trending-topic-ideas/examples/example.md) |
| `wechat-account-digest` | 一篇文章链接 | 公众号摘要，可选定时监控 | 72 | [仅格式示例，非录制](plugins/socialtoai/skills/wechat-account-digest/examples/example.md) |

标“录制”的示例来自真实录制，每个都写明哪些部分来自录制。`socialtoai` 是它们背后的参考技能，列出全部平台、调用和价格（19 个平台，另有 Meta 和 Google 两个广告库）。当前价格，不用 Key：https://api.socialtoai.com/v1/capabilities 。$10 = 3,000 积分，失败不扣。

### 该用哪一个

- **看一个品牌在各平台的表现：** `brand-weekly-across-platforms` 出本周跨平台证据表，你点名的平台都在一张表里，列出样本数量和代表帖，注明哪些只能回到作者主页，也能另设每周一检查，首次建立基线，此后有新增时发新帖提醒。`weekly-brand-report` 是可以转发的周报：和上周比、和最多 2 个竞品比，最多 5 个平台。`overseas-reputation-check` 看品牌在海外的口碑，带翻译。
- **读评论：** `comment-pain-table` 从帖子链接出发，任意平台混着来，一张表给出痛点、诉求和提到的替代品。`reddit-x-complaints` 从产品名出发，自己去 Reddit 和 X 找讨论帖；`douyin-comment-pain-points` 对抖音视频做同样的事。两个旧技能都保留：手里只有产品名、没有链接时用它们。
- **看有什么新内容：** 一个词在多个平台的新帖用 `keyword-new-posts`；一个领域现在什么火用 `trending-topic-ideas`。

## 支持

官网：[socialtoai.com](https://socialtoai.com/zh/?utm_source=github&utm_medium=repository&utm_campaign=chatgpt-referrals)。官方 MCP 服务：`https://mcp.socialtoai.com/mcp`，在官方 MCP Registry 的名字是 `com.socialtoai/socialtoai`。支持：support@socialtoai.com。MIT 许可。SocialToAI 团队发布。
