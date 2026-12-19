---
name: promo-video
description: Use when the user wants a short promotional or social video (Reels, TikTok, Shorts, ads) for a product or business made with ClipFabulous, or wants to put their product into an existing clip.
---

# Promo videos with ClipFabulous

Follow the quote-then-approve workflow in the `clipfabulous-create` skill. This skill adds how to plan short promo clips.

## Choose the right tool

- **New clip from a description:** `generate_video` (silent, text-to-video). Check `list_video_models` for available versions, durations (5, 10, 15 or 30 seconds) and resolutions first.
- **Put the user's product into an existing clip:** `character_swap` with `edit_mode=clothing` (apparel) or `object` (other products), using the user's own 4 to 30 second video and 1 to 8 reference photos of the product.
- **Animate a still photo:** not available through these tools. Point the user to the ClipFabulous web studio.

## Defaults

- Aspect 9:16 for Reels, TikTok and Shorts; 1:1 for feed posts; 16:9 for YouTube and websites.
- 5 seconds for a first test, so the user sees the look before paying for a longer clip.
- Lowest available resolution for the test, then the user's chosen resolution for the final.

Say which defaults you picked and quote the test clip first.

## Write the video prompt

Describe one continuous shot: subject, action, camera move, setting, lighting, and style. Avoid cuts, on-screen text, and dialogue, because the clip is silent and short.

Example: "A red running shoe slowly rotating on a glossy black turntable, slow orbiting camera, dark studio with a soft spotlight and subtle reflections, cinematic product commercial style."

Good camera moves for products: slow orbit, slow push-in, top-down reveal, gentle handheld follow for lifestyle scenes.

## After generation

- Check progress with `get_video_status` every 10 seconds or more, and never start a second job for the same request.
- Remind the user the clip has no sound and that captions, music, logos and offers are best added in an editor afterwards.
- Offer one next step: a longer final version, another aspect ratio, or product shots with the `product-shots` skill.
