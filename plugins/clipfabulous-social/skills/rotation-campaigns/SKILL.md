---
name: rotation-campaigns
description: Use when the user wants to rotate posts across multiple Facebook Pages, run an alternating publishing campaign, or fill daily posting slots such as 09:00, 12:00, 15:00 and 18:00 with ClipFabulous Social Calendar.
---

# Rotation campaigns with ClipFabulous Social

Follow the draft-then-approve workflow in the `clipfabulous-social` skill. This skill adds alternating multi-page rotation and daily slot templates.

## Choose the campaign kind

- **`alternating`:** rotate the listed Pages or accounts on an interval. Two Pages with `interval_minutes=3` post every 3 minutes overall, so each Page receives a post every 6 minutes.
- **`daily-slots`:** fill clock times on consecutive days. Default slots are `09:00`, `12:00`, `15:00` and `18:00` when the user does not name times.

Call `list_social_channels` first and use the exact `connection_id` values. Group Pages by brand when the user names a brand.

## Required inputs

`schedule_alternating_campaign` needs `caption`, `channel` and `connection_ids`.

Also set, when known:

- `kind`: `alternating` or `daily-slots`
- `interval_minutes` and `count` for alternating campaigns
- `slots`, `days` and `start_date` for daily-slot campaigns
- `start_at` and `timezone`
- `media_id` and `format` when every slot uses the same saved creation
- `brand_id` when the Pages belong to one brand group

Save the campaign as drafts first. Show every destination, the rotation or slot times, and the caption. Schedule only after the user approves, with `confirm_publish=true` and `approved=true`.

## After the campaign is saved

- Report how many posts were created and whether they are drafts or scheduled.
- Use `list_content_calendar` to show the resulting queue.
- `cancel_social_campaign` cancels the campaign and any of its posts that have not started delivery.
- Do not start a second campaign for the same request if the first call timed out; list the calendar and reuse the existing campaign.

## Limits

- Alternating interval is 1 to 1440 minutes. Count is 1 to 500. Daily-slot campaigns can cover 1 to 31 days.
- Instagram, TikTok and YouTube still need saved media before scheduled delivery.
- The worker can deliver a limited number of due posts each minute, so very dense rotations may queue.
