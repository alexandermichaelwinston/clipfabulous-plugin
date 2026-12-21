---
name: content-calendar
description: Use when the user wants to compose a feed post, Reel, Short or carousel, review the ClipFabulous content calendar or queue, attach saved creations, or check publication history.
---

# Content calendar with ClipFabulous Social

Follow the draft-then-approve workflow in the `clipfabulous-social` skill. This skill adds how to compose posts and read the calendar.

## Plan the post before saving

Ask at most one question if something essential is missing (the destination Page or account, or the caption). Otherwise pick sensible defaults and say what you chose.

Default composition:

1. Call `list_social_channels` and name the exact destination.
2. Call `list_social_media` if the post needs an image or video.
3. Choose a format: `feed`, `reel`, `short` or `carousel`.
4. Save with `create_scheduled_post` as a draft. Include `timezone` when the user names a local time.

Caption limits to respect: Facebook and YouTube 5000, Instagram and TikTok 2200. Keep the user's wording unless they ask you to rewrite it.

## Formats

| Format | Typical use | Media |
| --- | --- | --- |
| `feed` | Facebook Page or Instagram feed | Optional JPEG on Facebook; JPEG on Instagram |
| `carousel` | Multi-photo Facebook or Instagram post | At least two saved JPEGs, at most ten |
| `reel` | Instagram, Facebook or TikTok vertical video | Saved MP4 |
| `short` | YouTube Shorts | Saved MP4 |

Use `media_id` for one file and `media_ids` for a carousel. Only attach creations returned by `list_social_media`.

## Read the calendar

- `list_content_calendar` shows drafts, scheduled posts and the queue. Filter with `status` when the user asks for drafts, scheduled items or failures.
- `get_publication_status` reads one post by `post_id`.
- `list_publication_history` shows recent published, failed, needs-review and awaiting-user outcomes.
- `update_scheduled_post` needs `post_id`, `version`, `caption` and `channel`. Delivery that has already started cannot be edited.
- `cancel_scheduled_post` cancels a draft or scheduled post before delivery starts.

## After saving

Show the draft or scheduled post with its destination and time. Offer one next step: another Page, a rotation campaign with the `rotation-campaigns` skill, or a status check later. Do not claim the post is live until status is `published`.
