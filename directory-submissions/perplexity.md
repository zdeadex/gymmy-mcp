# Perplexity

**Status of the catalog:** no clearly documented public submission. Third-party guides disagree: the most recent
(late October 2026) points to a long-form proposal for the connector catalog, Perplexity's API docs point to
partnerships by e-mail (api@perplexity.ai). Try the form first if it is linked from Settings → Connectors or
perplexity.ai; otherwise send the e-mail below.

**Works today without approval:** Pro, Max and Enterprise users add it themselves: Settings → Connectors →
« + Custom connector » → Remote → `https://hellogymmy.com/api/mcp`. The site's Perplexity page can say this instead of
« Bientôt » (`halle/lib/marketing/add-agent.ts`, `reservation-perplexity`: `{ kind: "url", url: GYMMY_MCP_URL }`, as for Gemini).

## E-mail (to api@perplexity.ai, subject below)

**Subject:** Connector proposal: Gymmy (gym and fitness class booking, remote MCP)

```
Hello,

I'm Adrien, founder of Gymmy (https://hellogymmy.com), the booking platform of independent gyms and studios in France and Europe.

We run a public remote MCP server, https://hellogymmy.com/api/mcp (Streamable HTTP, OAuth 2.1 + PKCE with Dynamic Client Registration for member tools). It answers the questions people already ask Perplexity: "a CrossFit gym near me", "a yoga class I can drop into tomorrow", "how much is a membership", with real schedules, prices and trial links, and, for signed-in members, their bookings and class booking.

It is already listed as an app in ChatGPT, in Claude's connectors directory and in the official MCP Registry (com.hellogymmy/gymmy). Docs and listing copy: https://github.com/zdeadex/gymmy-mcp

We would like Gymmy in Perplexity's connector catalog. Happy to provide a test account and anything your review needs.

Adrien
contact@hellogymmy.fr
```

Attach or paste the long description and example prompts from [README › Shared copy](README.md#shared-copy).
