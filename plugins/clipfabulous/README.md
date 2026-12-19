# ClipFabulous for Claude

Create product images and short promo videos, swap outfits or products into your own clips, and download your saved creations with your ClipFabulous account, without leaving Claude.

## What's included

- **ClipFabulous connector** at `https://clipfabulous.com/mcp`. You sign in with your ClipFabulous account the first time Claude uses it.
- **Skills:**
  - `clipfabulous-create`: the safe workflow for every job: check your account, quote the credit cost, and only spend after you approve.
  - `product-shots`: plans hero, angle, lifestyle and detail photos for a product, with the right size for each platform.
  - `promo-video`: plans short silent promo clips for Reels, TikTok and Shorts, or puts your product into an existing clip.

## Install

In Claude Code:

```
/plugin marketplace add alexandermichaelwinston/clipfabulous-plugin
/plugin install clipfabulous@clipfabulous
```

Then ask: "Check my ClipFabulous credit balance." Claude opens the ClipFabulous sign-in the first time.

Using Claude on the web, desktop or phone instead? Add the connector by URL; see the [connector guide](https://clipfabulous.com/connector-guide.html).

## Example prompts

- "Check my ClipFabulous credit balance."
- "Make a product photo of a red running shoe on a white background, square."
- "Make a 5-second vertical video of the shoe spinning on a turntable."
- "Swap the jacket in this clip for my hoodie, clothing only."
- "Show my last 10 creations and give me download links."

## Costs

ClipFabulous tools spend credits from your ClipFabulous wallet. Claude always shows the exact credit quote first and starts a paid job only after you say yes. Checking your balance, listing creations and downloading do not spend generation credits.

## What it sends and where

The plugin runs no local code. It only connects Claude to the ClipFabulous server at `https://clipfabulous.com/mcp` over HTTPS. Your prompts, settings, and any media you choose to upload are sent to ClipFabulous to make your creations; some jobs are processed by ClipFabulous's model providers as described in the privacy policy.

- Privacy policy: https://clipfabulous.com/privacy/
- Terms: https://clipfabulous.com/terms/
- Support, billing and deletion requests: https://clipfabulous.com/support/

## Limits

- Videos are silent and made from text; animating a still photo is done in the ClipFabulous web studio.
- No music generation and no posting to social networks.
- Review faces, prints and audio in swapped clips before you share them.

## License

MIT. See [LICENSE](LICENSE).
