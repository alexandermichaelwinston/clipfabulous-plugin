---
name: clipfabulous-social
description: Use when the user asks to list connected social Pages or channels, draft or schedule a post, check the ClipFabulous content calendar, or publish to Facebook, Instagram, TikTok or YouTube with the ClipFabulous Social Calendar connector.
---

# ClipFabulous Social Calendar

These tools run on the user's ClipFabulous account at `https://clipfabulous.com/mcp/social`. They plan and schedule posts. They do not generate media or spend generation credits.

## 1. Check connections first

- Call `list_social_channels` once to see channels, connected Pages or accounts, and brand groups.
- Call `get_social_connection_status` when a channel is missing, expired, or the user asks to connect an account. Give them the returned `calendar_url` (https://clipfabulous.com/?calendar=1). Facebook, Instagram, TikTok and YouTube login happens in that calendar, not in this chat.
- Call `list_social_media` before attaching a saved ClipFabulous creation. Never invent a `media_id`.

## 2. Default every write to a draft

`create_scheduled_post`, `update_scheduled_post` and `schedule_alternating_campaign` save drafts unless both `confirm_publish=true` and `approved=true` are set.

1. Save the draft first.
2. Show the user the exact caption, destination Page or account, format, media, time zone and scheduled time.
3. Only after the user clearly says yes, call the same tool again with identical content, `confirm_publish=true` and `approved=true`.

Never set those flags without the user's approval in this conversation. If any caption, destination, media or time changes, save a new draft and ask again.

## 3. Scheduling is not instant publishing

- A confirmed write schedules delivery. The ClipFabulous worker publishes at the selected time.
- These tools never publish immediately.
- After scheduling, check `get_publication_status` or `list_content_calendar`. Claim a post is live only when status is `published`.
- If status is `failed`, `needs_review` or `awaiting_user`, show the recorded error and ask how to proceed. Do not retry a write blindly.

## 4. Destinations and formats

- Facebook: choose the exact Page `connection_id`. One Facebook login can save every eligible Page the user manages.
- Instagram: professional account linked to a Facebook Page. Feed posts and carousels need JPEG; Reels need MP4.
- TikTok: MP4. Direct public posting depends on TikTok approval; otherwise the clip may go to the TikTok inbox for a final review.
- YouTube: MP4. Use format `short` for Shorts; YouTube still decides Shorts eligibility.
- Carousels need at least two saved images. Instagram, TikTok and YouTube need saved media before a post can be scheduled.

## 5. Limits to tell the user plainly

- This connector does not create images or videos. Point generation requests to the ClipFabulous studio connector at `https://clipfabulous.com/mcp`.
- Brand groups are listed with the channels. Creating or renaming brands is done in the calendar UI.
- For help, billing, or deletion requests, point to https://clipfabulous.com/support/.
