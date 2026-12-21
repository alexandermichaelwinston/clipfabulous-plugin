# ClipFabulous plugin marketplace for Claude

This repository is the ClipFabulous plugin marketplace. It holds two plugins:

- **clipfabulous** connects Claude to your ClipFabulous studio so you can create product images and short promo videos, swap outfits or products into your own clips, and download your creations.
- **clipfabulous-social** connects Claude to the standalone ClipFabulous Social Calendar at `https://clipfabulous.com/mcp/social` so you can plan, rotate and schedule posts, Reels and Shorts across unlimited Facebook Pages, Instagram, TikTok and YouTube.

## Install in Claude Code

```
/plugin marketplace add alexandermichaelwinston/clipfabulous-plugin
/plugin install clipfabulous@clipfabulous
/plugin install clipfabulous-social@clipfabulous
```

Then ask Claude: "Check my ClipFabulous credit balance." or "List my connected ClipFabulous social channels." You sign in to ClipFabulous the first time.

On Claude web, desktop or mobile, add a connector by URL instead:

- Studio: https://clipfabulous.com/mcp
- Social calendar: https://clipfabulous.com/mcp/social

Setup for Claude, ChatGPT and Grok, plus remaining public-directory submission steps: [docs/marketplace-listings.md](docs/marketplace-listings.md).

Full studio details, costs, privacy and limits: [plugins/clipfabulous/README.md](plugins/clipfabulous/README.md).

Full social calendar details: [plugins/clipfabulous-social/README.md](plugins/clipfabulous-social/README.md).
