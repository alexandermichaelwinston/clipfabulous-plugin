---
name: product-shots
description: Use when the user wants product photos, catalog images, ecommerce listing images, or social thumbnails for something they sell (shoes, apparel, merch, home goods) made with ClipFabulous.
---

# Product shots with ClipFabulous

Follow the quote-then-approve workflow in the `clipfabulous-create` skill. This skill adds how to plan and write good product images.

## Plan the set before quoting

Ask at most one question if something essential is missing (the product, or where the images will be used). Otherwise pick sensible defaults and say what you chose.

Default set for one product, in this order:

1. **Hero shot:** product alone, centered, clean white or light-gray seamless background, soft studio light, sharp focus.
2. **Angle shot:** three-quarter view, same background, showing shape and side details.
3. **Lifestyle shot:** product in use in a setting that fits the brand (street, gym, home), natural light.
4. **Detail shot:** close-up of the material, sole, print, or logo area.

Offer the whole set with one total quote, or let the user pick single shots.

## Pick the aspect ratio by where it will be used

| Use | Aspect |
| --- | --- |
| Store listing, Instagram feed | 1:1 |
| Instagram or Facebook portrait post | 4:5 |
| Stories, Reels, TikTok cover | 9:16 |
| Website banner, YouTube thumbnail | 16:9 |

Only use aspect ratios that `list_image_models` reports as available.

## Write the prompt

Build each prompt in this order: product (type, color, material, distinguishing details), framing and angle, background, lighting, mood, and "photorealistic product photography". Keep one product per image.

Example: "Red and black men's running shoe with white midsole and mesh upper, three-quarter side view, centered on a seamless light-gray background, soft diffused studio lighting, sharp focus, photorealistic product photography."

## Logos, text and brand marks

Image models often misspell words and distort logos. Do not promise an exact logo or readable text inside the image. Recommend adding the real logo file and any text afterwards in a design tool, and leave clean space for it when the user plans to.

## After generation

Show each result with its link, then offer one next step: variations of the best shot, another aspect ratio, or a short promo video with the `promo-video` skill.
