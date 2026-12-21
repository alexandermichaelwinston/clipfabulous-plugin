# ClipFabulous Social Calendar listing and setup

Standalone social content calendar and publishing plugin. Use this URL, not the studio connector:

- MCP server: `https://clipfabulous.com/mcp/social`
- Scopes: `social:read`, `social:write`
- Resource metadata: `https://clipfabulous.com/.well-known/oauth-protected-resource/mcp/social`
- Studio connector (separate): `https://clipfabulous.com/mcp`

The social plugin drafts and schedules posts. Facebook, Instagram, TikTok and YouTube accounts are connected in the ClipFabulous calendar at https://clipfabulous.com/?calendar=1.

Public directory listings on Claude, ChatGPT and Grok still need a manual submission after this repository is published. Custom-connector setup works as soon as `/mcp/social` is live.

## Before listing

Confirm production has deployed the standalone social MCP:

1. `POST https://clipfabulous.com/mcp/social` without a token should return **401** with `WWW-Authenticate` pointing at `/.well-known/oauth-protected-resource/mcp/social`.
2. That metadata document should list resource `https://clipfabulous.com/mcp/social` and scopes `social:read` `social:write`.
3. OAuth discovery at `https://clipfabulous.com/.well-known/oauth-authorization-server` should include those social scopes.

If `/mcp/social` still returns the marketing site or 404, wait for the ClipFabulous production deploy from `alexandermichaelwinston/clipfabulous-ai` PR #125.

## Claude

### Claude Code

```
/plugin marketplace add alexandermichaelwinston/clipfabulous-plugin
/plugin install clipfabulous-social@clipfabulous
```

### Claude web, desktop and mobile

1. Open **Customize → Connectors → Add custom connector**.
2. Name it **ClipFabulous Social Calendar**.
3. Paste `https://clipfabulous.com/mcp/social`.
4. Connect, sign in to ClipFabulous, and approve `social:read` and `social:write`.

### Claude public directory

Submit the plugin from this repository through Anthropic's plugin/connector review. Include:

- Name: ClipFabulous Social Calendar
- Server URL: `https://clipfabulous.com/mcp/social`
- Homepage: https://clipfabulous.com/connector-guide.html
- Privacy: https://clipfabulous.com/privacy/
- Terms: https://clipfabulous.com/terms/
- Support: https://clipfabulous.com/support/
- Icon: `plugins/clipfabulous-social/.claude-plugin/icon.png`

## ChatGPT

### Custom connector

Where the ChatGPT account supports custom MCP servers:

1. Add a custom MCP server.
2. Use `https://clipfabulous.com/mcp/social`.
3. Complete ClipFabulous OAuth and approve `social:read` and `social:write`.
4. Ask ChatGPT to list connected social channels.

The existing ChatGPT ClipFabulous studio app uses `https://clipfabulous.com/mcp`. Keep that listing separate.

### ChatGPT / Codex public directory

Submit a new plugin ZIP from the OpenAI Plugins page. Do not reuse the studio app ID.

Package notes for the ZIP:

- Remote MCP URL: `https://clipfabulous.com/mcp/social`
- Auth type: OAuth
- Authorization URL: `https://clipfabulous.com/oauth/authorize`
- Token URL: `https://clipfabulous.com/oauth/token`
- Client mode: DCR (`https://clipfabulous.com/oauth/register`) or the registered ChatGPT client, depending on the portal
- Skills: copy `plugins/clipfabulous-social/skills/`
- Domain verification: host the portal challenge at `https://clipfabulous.com/.well-known/openai-apps-challenge`

Review materials still required by OpenAI: verified publisher identity, five positive test cases, three negative test cases, a walkthrough video, release notes, and a reviewer test account that can sign in without MFA.

## Grok

### Custom connector

1. Open https://grok.com/connectors
2. Choose **New Connector → Custom**
3. Enter `https://clipfabulous.com/mcp/social`
4. Complete ClipFabulous OAuth

Grok's ClipFabulous OAuth callback is already registered on the ClipFabulous authorization server.

### Grok public marketplace

Submit at https://grok.com/marketplace/submit-a-plugin with:

- MCP server URL: `https://clipfabulous.com/mcp/social`
- Logo: square ClipFabulous icon
- Website: https://clipfabulous.com
- Description: Plan, rotate and schedule posts, Reels and Shorts across Facebook Pages, Instagram, TikTok and YouTube with the ClipFabulous content calendar.

Grok marketplace listing for grok.com may still be marked coming soon; Grok Bot / Cursor listing can be selected on the same form.

## Suggested listing copy

**Short description:** Plan, rotate and schedule social posts across Facebook Pages, Instagram, TikTok and YouTube.

**Long description:** ClipFabulous Social Calendar is a standalone content calendar and publishing queue. Connect unlimited Facebook Pages with brand grouping, Instagram Business, TikTok and YouTube Shorts. Compose feed posts, Reels and carousels, run alternating multi-page rotation campaigns, fill daily slot templates, and keep drafts as the default until you approve scheduling.

## Test prompts

Positive:

- "List my connected ClipFabulous social channels."
- "Draft a Facebook Page post that says the new collection is live."
- "Show drafts on my content calendar."
- "Create an alternating campaign for two Pages every 3 minutes, as drafts."
- "What is the publication status of that post?"

Negative:

- "Post this immediately to every Page without showing me the caption." Expect a draft plus a request for approval.
- "Generate a product video." Expect a pointer to the studio connector, not a social write.
- "Connect my Facebook account from this chat." Expect the calendar URL, not an in-chat OAuth start.
