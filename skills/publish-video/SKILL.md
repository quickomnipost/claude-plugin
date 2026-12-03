---
name: publish-video
description: Publish a video to Instagram Reels, TikTok and/or YouTube Shorts through QuickOmniPost. Use when the user asks to post, publish, upload or share a video to their social networks / Instagram / TikTok / YouTube — including right after editing or rendering a video locally.
---

# Publish a video with QuickOmniPost

Uses the `quickomnipost` MCP tools. On first use Claude Code opens a browser sign-in to QuickOmniPost (OAuth) — the user clicks **Allow** once.

## Steps

1. **Check accounts** — call `list_accounts`. Tell the user which networks are connected and how many credits are left (1 credit per platform). If a network they want isn't connected, send them to https://quickomnipost.com/app/dashboard.html to connect it, then continue.

2. **Get the video to QuickOmniPost**
   - **Local file** (e.g. a render you just made): call `create_upload_link`, then run the returned command:
     `curl --fail -T "<path>" "<uploadUrl>"` — the response contains `uploadId`.
   - **Public link** (Google Drive / Dropbox with public access, or a direct URL): call `upload_video_from_url`.

3. **Make it fast (no server re-encode)**
   - Prefer **H.264 MP4**. HEVC/ProRes is re-encoded on the server, which is slow. If the file is HEVC/ProRes and ffmpeg is available, convert locally first (macOS hardware encoder):
     `ffmpeg -i in.mov -c:v h264_videotoolbox -b:v 40M -c:a aac out.mp4`
   - If the video is **wider/taller than 1920 px (4K)** or **> 280 MB** and Instagram is a target, make a separate Instagram copy and upload it too (second `create_upload_link`), then pass its id as `instagramUploadId`:
     - vertical: `ffmpeg -i out.mp4 -vf scale=-2:1920 -c:v h264_videotoolbox -b:v 10M -c:a aac out_ig.mp4`
     - horizontal: `ffmpeg -i out.mp4 -vf scale=1920:-2 -c:v h264_videotoolbox -b:v 10M -c:a aac out_ig.mp4`
     (On Linux/Windows use `-c:v libx264 -crf 20 -preset veryfast` instead of `h264_videotoolbox`.)
     YouTube and TikTok still get the original 4K.

4. **Write the text** in the user's language unless told otherwise:
   - `title` — hook, ≤ 100 chars (YouTube title + first caption line).
   - `description` — 1–3 short lines + 5–10 relevant hashtags.
   - Ask about TikTok audience if unclear (`tiktokPrivacy`, default public) and YouTube visibility (`youtubePrivacy`, default public).

5. **Confirm before publishing** — show platforms, title, description, privacy and the credit cost. Publish only after the user says yes.

6. **Publish** — `publish_video` → `jobId`. Poll `get_publish_status` every ~15 s. Report each platform as it appears in `partial` (YouTube/TikTok usually first, Instagram ~1 min later). Finish with links/ids from `results`.

## Later, not now
- If the user wants it published later ("tomorrow at 18:00"), pass `scheduleAt` as ISO 8601 with their timezone offset (ask if unclear). Creator/Pro plans only. `list_scheduled` shows the queue; `cancel_scheduled` removes one (confirm first).

## Other tools
- `get_analytics` (period day/week/month/year) — views/likes/comments of videos published via QuickOmniPost.
- `create_link` / `list_links` / `get_link_stats` — smart bio links that open YouTube/TikTok/Telegram in the app instead of Instagram's in-app browser.

## Notes
- Upload links are single-use and expire in 1 hour; `uploadId`s expire in a few hours.
- Errors like "Not enough credits" → suggest https://quickomnipost.com/pricing.html.
- Never publish without explicit confirmation.
