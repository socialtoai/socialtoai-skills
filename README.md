# SocialToAI skills: ask for the finished work, not the API call

[中文](README.zh.md)

Twelve skills that let your AI read public social media on X, Reddit, TikTok, Instagram, YouTube, LinkedIn, Xiaohongshu, Douyin and more, and hand back a finished job: a table you can use as it is, every row linked to the original post, with what it cost. **They read public content and do not post.** Your own platform accounts stay out of it. Published by the SocialToAI team.

## What you get back

A recorded run on the live service, 2026-12-10 ([the whole table](plugins/socialtoai/skills/brand-weekly-across-platforms/examples/example.md)):

> **You:** How was Notion talked about this week on X, Reddit, TikTok, Instagram and YouTube? One table, with the posts.
>
> **Your AI:** 140 posts read on 5 platforms, 111 about Notion: 49% positive, 31% neutral, 21% negative. Reddit is the outlier at 57% negative (13 of 23), mostly about the Free plan's new block limit; TikTok is 88% positive (22 of 25). A row per platform, the top posts of each with their links.
>
> **Spent:** 84 credits, $0.28.
>
> Only need alerts? Preview a smaller watch before spending anything on a table. For the five platforms above, the table costs 84 credits. A separate weekly watch uses its first run to set a baseline and sends links only when later checks find new posts. The table plus two checks costs 252 credits. Starting with 100 leaves 16 after the table, too little for the first check. A free watch pauses for insufficient credits. One free account allows one watch covering up to five platforms. Adding Xiaohongshu brings the six-platform table to 120 credits. Successful checks can cost credits even without new posts. Pause to stop future checks.

You can schedule checks for a brand or keyword after a quote and your confirmation. The first successful check records a baseline. Later checks can send new items by email, webhook or a Feishu, WeCom or Slack group. To get another full table, run the skill again.

## Install

```bash
# Any agent that reads Agent Skills: Claude Code, Codex, Cursor and more
npx skills add socialtoai/socialtoai-skills

# Only one skill
npx skills add socialtoai/socialtoai-skills --skill keyword-new-posts
```

```bash
# Claude Code plugin: also brings the MCP connection
/plugin marketplace add socialtoai/socialtoai-skills
/plugin install socialtoai@socialtoai
/mcp
```

Any other MCP client: add `https://mcp.socialtoai.com/mcp` and sign in. Setup for each client: [socialtoai-mcp](https://github.com/socialtoai/socialtoai-mcp).

Without the plugin, your AI asks you to connect the first time: one command or one address, then sign in. Signing in creates the account with **100 free credits, no card**. If credits run out midway, the skill hands over what is finished, gives you a link to buy more, and continues from where it stopped.

## The skills

Each skill states its cost and quotes before larger runs. Credits of the first three checked on 2026-12-10, the others on 2026-11-05.

| Skill | You hand it | You get | Credits, about | Example |
| --- | --- | --- | --- | --- |
| `brand-weekly-across-platforms` | A brand or competitor | This week's table across X, Reddit, TikTok, Instagram, YouTube, Xiaohongshu and more: attitude, what is said most, top posts with links | 84 (5 platforms), 120 (6) | [recorded](plugins/socialtoai/skills/brand-weekly-across-platforms/examples/example.md) |
| `keyword-new-posts` | A keyword and dates | New posts on every platform, de-duplicated into one table with links; one sentence makes it a daily push | 10–22 a round | [recorded](plugins/socialtoai/skills/keyword-new-posts/examples/example.md) |
| `comment-pain-table` | Post links from any platforms | Pain points, asks and alternatives mentioned, each linked to its comment | 6 (3 posts) | [recorded](plugins/socialtoai/skills/comment-pain-table/examples/example.md) |
| `reddit-x-complaints` | A product | Complaint clusters with shares, wishes, switching signals | 88 | [recorded](plugins/socialtoai/skills/reddit-x-complaints/examples/example.md) |
| `xiaohongshu-competitor-notes` | Competitor links or a keyword | Which notes beat the usual, taken apart, plus note ideas | 126–186 | [recorded](plugins/socialtoai/skills/xiaohongshu-competitor-notes/examples/example.md) |
| `douyin-comment-pain-points` | Video links or a keyword | Pain points ranked, in commenters' words | 62 | [recorded](plugins/socialtoai/skills/douyin-comment-pain-points/examples/example.md) |
| `comment-purchase-drivers` | Posts about a product | Why people buy and hesitate, with draft selling points | 62–132 | [recorded](plugins/socialtoai/skills/comment-purchase-drivers/examples/example.md) |
| `weekly-brand-report` | A brand and competitors | A report you can forward, compared with last week | 36–348 a week | [recorded](plugins/socialtoai/skills/weekly-brand-report/examples/example.md) |
| `overseas-reputation-check` | A brand's English name | Sentiment abroad, risk signals, English quotes with translations | 214 | [recorded](plugins/socialtoai/skills/overseas-reputation-check/examples/example.md) |
| `creator-shortlist` | A niche and a brief | A first-pass list with fit and red flags | 139 (Douyin) | [recorded](plugins/socialtoai/skills/creator-shortlist/examples/example.md) |
| `trending-topic-ideas` | A niche | 10 ideas with evidence from hot lists and breakouts | 118 | [recorded](plugins/socialtoai/skills/trending-topic-ideas/examples/example.md) |
| `wechat-account-digest` | An article link | A digest of the account, and an optional daily watch | 72 | [format only, not a recording](plugins/socialtoai/skills/wechat-account-digest/examples/example.md) |

Examples marked recorded are built from recorded runs; each says which parts came from the run. `socialtoai` is the reference skill behind them, with every platform, call and price (19 platforms, plus the Meta and Google ad libraries). Current prices, no key: https://api.socialtoai.com/v1/capabilities . $10 buys 3,000 credits; failed calls are free.

### Which one to pick

- **A brand across platforms:** `brand-weekly-across-platforms` gives this week's evidence table on every platform you name, with sample sizes and representative posts, marking profile-only links, and offers optional Monday checks for new posts after a separate scheduled baseline. `weekly-brand-report` is the report to forward: compared with last week and with up to 2 competitors, on up to 5 platforms. `overseas-reputation-check` reads a brand abroad, with translations.
- **Comments:** `comment-pain-table` works from post links on any platforms, mixed, and gives pains, asks and alternatives in one table. `reddit-x-complaints` starts from a product name and finds the Reddit and X threads itself. `douyin-comment-pain-points` does the same for Douyin videos. Both stay; use them when you have a name, not links.
- **What is new:** `keyword-new-posts` for a term on many platforms; `trending-topic-ideas` for what is hot in a niche.

## Support

Official website: [socialtoai.com](https://socialtoai.com/?utm_source=github&utm_medium=repository&utm_campaign=chatgpt-referrals). Official MCP server: `https://mcp.socialtoai.com/mcp`, listed in the official MCP Registry as `com.socialtoai/socialtoai`. Support: support@socialtoai.com. MIT licence. Published by the SocialToAI team.
