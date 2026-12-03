# Gemini connected apps

**Where:** Google's Connected Apps platform, through the **Google Connected Console** (register the app's tools,
test, submit for review before publication). Reported as a **US-only beta**; review requirements not fully public.
A cloud-hosted MCP server is accepted, which Gymmy has.

What to do now:
1. Request access to the Connected Console with the Google account that owns hellogymmy.com (Search Console).
2. If access is granted, register `https://hellogymmy.com/api/mcp` and use the answers below.
3. Until then, users with Gemini Spark can add Gymmy as a custom connected app (inside Spark tasks only), with the same URL.

## Answers

- **App name:** Gymmy
- **Server:** `https://hellogymmy.com/api/mcp`, Streamable HTTP. OAuth 2.1 + PKCE, Dynamic Client Registration (member tools only).
- **Description, prompts, tools, links:** [README › Shared copy](README.md#shared-copy)
- **Data use:** tool arguments only (place, sport, date, class, offer). No conversation data stored. Payments on the gym's Stripe page, never in the chat.
- **Markets:** France, Belgium, Switzerland, Luxembourg, Portugal, Spain and the rest of Europe; English, French, Portuguese, Spanish, German.
  If the beta is US-only, say so in the request: Gymmy has no US gyms yet, so ask whether non-US listings are accepted.
