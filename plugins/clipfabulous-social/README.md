# ClipFabulous Social Calendar for Claude

Plan, rotate and schedule feed posts, Reels, carousels and YouTube Shorts across unlimited Facebook Pages, Instagram Business, TikTok and YouTube with your ClipFabulous content calendar, without leaving Claude. This standalone plugin is a Metricool-style social calendar and publishing queue. It does not generate images or videos; use the [ClipFabulous studio plugin](../clipfabulous/README.md) for that.

## What's included

- **ClipFabulous Social Calendar connector** at `https://clipfabulous.com/mcp/social`. You sign in with your ClipFabulous account the first time Claude uses it and approve `social:read` and `social:write`.
- **Skills:**
  - `clipfabulous-social`: the safe workflow for every calendar job: list connected Pages and channels, save drafts by default, and schedule only after you approve the exact caption, destination and time.
  - `content-calendar`: compose feed posts, Reels, Shorts and carousels, attach saved ClipFabulous creations, and review queue status.
  - `rotation-campaigns`: plan alternating multi-page rotation campaigns and daily slot templates (09:00 / 12:00 / 15:00 / 18:00).

## Install

In Claude Code:

```
/plugin marketplace add alexandermichaelwinston/clipfabulous-plugin
/plugin install clipfabulous-social@clipfabulous
```

Then ask: "List my connected ClipFabulous social channels." Claude opens the ClipFabulous sign-in the first time.

Using Claude on the web, desktop or phone instead? Add a custom connector named **ClipFabulous Social Calendar** with the server URL `https://clipfabulous.com/mcp/social`. See the [connector guide](https://clipfabulous.com/connector-guide.html).

Facebook Pages, Instagram, TikTok and YouTube accounts are connected in the ClipFabulous calendar at https://clipfabulous.com/?calendar=1, not inside the assistant.

## Example prompts

- "List my connected Facebook Pages and brand groups."
- "Draft a Reel for the Texas Merch Page using my latest saved clip."
- "Show this week's content calendar."
- "Rotate these two Pages every 3 minutes, as drafts first."
- "Schedule daily posts at 09:00, 12:00, 15:00 and 18:00 after I approve the captions."

## Drafts and publishing

Writes default to drafts. Scheduling requires you to review the exact caption, destinations and times, then confirm. The ClipFabulous worker publishes at the selected time. Nothing is posted immediately from these tools. Never treat a post as live until publication status reports `published`.

## What it sends and where

The plugin runs no local code. It only connects Claude to the ClipFabulous server at `https://clipfabulous.com/mcp/social` over HTTPS. Calendar drafts, captions, destinations and schedule times are sent to ClipFabulous so it can store and later publish them. Platform tokens stay on ClipFabulous and are never returned to the assistant.

- Privacy policy: https://clipfabulous.com/privacy/
- Terms: https://clipfabulous.com/terms/
- Support, billing and deletion requests: https://clipfabulous.com/support/

## Limits

- This plugin does not generate images, videos or music, and it does not spend ClipFabulous generation credits.
- Connecting or reconnecting Facebook, Instagram, TikTok or YouTube happens in the ClipFabulous calendar UI.
- Instagram professional accounts must be linked to a Facebook Page.
- TikTok direct public posting depends on TikTok Content Posting approval; until then clips may go to the TikTok inbox for a final review.
- YouTube still decides Shorts eligibility from duration and format.
- Live publishing also depends on each platform app review for external accounts.

## License

MIT. See [LICENSE](LICENSE).
