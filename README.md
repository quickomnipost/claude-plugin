# QuickOmniPost for Claude

Publish a video to **Instagram Reels, TikTok and YouTube Shorts** in one step — straight from Claude.
Edit and render a video with Claude, then say *“publish this to my socials”*.

## Install (Claude Code)

```
/plugin marketplace add quickomnipost/claude-plugin
/plugin install quickomnipost@quickomnipost
```

On first use a browser window opens — sign in to QuickOmniPost and click **Allow**.

## claude.ai / Claude Desktop / ChatGPT

Settings → Connectors → **Add custom connector** → URL:

```
https://quickomnipost.com/mcp
```

## Other clients (Codex, Cursor, …)

Create an API key at https://quickomnipost.com/app/connect-ai.html — the page has copy-paste setup for each client.

## Tools

| Tool | What it does |
|---|---|
| `list_accounts` | Connected networks + remaining credits |
| `create_upload_link` | One-time link to upload a local file (up to 4 GB) with `curl -T` |
| `upload_video_from_url` | Import from a public URL / Google Drive / Dropbox |
| `publish_video` | Publish to Instagram / TikTok / YouTube / Telegram, now or scheduled (`scheduleAt`) — 1 credit per platform |
| `list_scheduled` | Scheduled (pending) posts |
| `cancel_scheduled` | Cancel a scheduled post by id |
| `get_analytics` | Views/likes/comments for day/week/month/year vs previous period |
| `list_links` | QuickOmniLinks smart links with clicks |
| `create_link` | Create a smart bio link (opens apps, escapes the Instagram in-app browser) |
| `get_link_stats` | Link clicks by OS and source |
| `get_publish_status` | Per-platform progress and results |

You need a QuickOmniPost account (free plan available) with your social accounts connected:
https://quickomnipost.com

Privacy: https://quickomnipost.com/privacy.html · Terms: https://quickomnipost.com/terms.html

License: MIT
