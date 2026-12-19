---
name: clipfabulous-create
description: Use when the user asks to create, edit, check, or download images or videos with ClipFabulous, check their ClipFabulous credits, or swap clothing, a character, or an object in an existing video clip.
---

# Create with ClipFabulous

ClipFabulous tools run on the user's own ClipFabulous account and spend credits from their ClipFabulous wallet. Follow this workflow for every creation.

## 1. Check the account first

- Call `get_profile` once to confirm which account is connected.
- Call `check_credit_balance` before the first paid job in a conversation and tell the user their balance.
- For images, call `list_image_models`; for video, call `list_video_models`. Pick settings from what these return. Never guess a model, resolution, or price.

## 2. Always quote before spending

Every paid tool (`generate_image`, `edit_saved_image`, `generate_video`, `character_swap`) works in two steps:

1. Call it with `confirm_cost=false`. This returns an exact credit quote and, for video and swaps, a `request_id` and `expected_credits`.
2. Show the user the quote in one line: what will be made, the settings, and the credit cost.
3. Only after the user clearly says yes, call the same tool again with identical settings, `confirm_cost=true`, and the `request_id` and `expected_credits` from the quote.

Never set `confirm_cost=true` without the user's approval in this conversation. If the user changes any setting, get a new quote.

## 3. Wait for results without starting duplicates

- Video and swap jobs run in the background. Check them with `get_video_status` or `get_character_swap_status`, no more often than every 10 seconds.
- If a call times out, check the status of the existing job. Never start a second job for the same request; reuse the same `request_id` on retries.
- When a job finishes, give the user the result link. For a fresh download link later, use `get_creation_download` with the job ID.

## 4. Working with the user's own media

- `edit_saved_image` only edits images already saved in the user's ClipFabulous account; find the `source_id` with `list_creations`. Ask the user to confirm they have the rights to edit it (`confirmed_rights=true`).
- For `character_swap`, the source video must be 4 to 30 seconds and the user must confirm they have rights to it. Use `list_character_swap_assets` to reuse uploads, or upload new media with `begin_character_asset_upload`, then the returned upload link, then `finalize_character_asset_upload`.
- Use `edit_mode=clothing` to change only outfits (product placement), `character` to replace a person, `object` to change one product.
- Tell the user to review faces, prints and audio in swapped clips before posting.

## 5. Limits to tell the user plainly

- `generate_video` makes silent clips from text only. It does not animate a photo; that is done in the ClipFabulous web studio.
- These tools do not generate music or post to social networks.
- For help, billing, or deletion requests, point to https://clipfabulous.com/support/.
