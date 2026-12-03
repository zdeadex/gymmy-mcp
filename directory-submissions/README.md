# Directory submissions

Where Gymmy is listed, where it is not yet, and the copy-paste answers for each form. Same server everywhere:
`https://hellogymmy.com/api/mcp` (public tools; member tools ask for sign-in) and `https://hellogymmy.com/api/mcp/member`
(sign-in at connect). Same facts everywhere: see [shared copy](#shared-copy).

Order of work: the consumer assistants first (people ask them where to train), then the MCP directories that feed
other tools and rankings, then the curated lists. Each form below is filled from a Gymmy account; nothing here is
sent automatically.

| # | Where | Status | How | File |
| --- | --- | --- | --- | --- |
| 1 | ChatGPT app | ✅ published | — | `plugin.json` (`extensions.com.openai`) |
| 2 | Claude connectors directory | 🟡 Community; Verified needs a public bookable gym | claude.ai/directory/manage | [`../claude-connector/SUBMISSION.md`](../claude-connector/SUBMISSION.md) |
| 3 | **Grok Bot marketplace** | ❌ | form x.ai/bot/marketplace/submit-a-plugin | [`grok-bot.md`](grok-bot.md) |
| 4 | **Perplexity connectors** | ❌ (site says « soon ») | proposal form / partnerships e-mail | [`perplexity.md`](perplexity.md) |
| 5 | **Gemini connected apps** | ❌ | Google Connected Console (US beta, review) | [`gemini.md`](gemini.md) |
| 6 | **Glama connectors** | ✅ claimed (3 December 2026) | glama.ai/mcp/connectors | [`glama.md`](glama.md) |
| 7 | **Smithery** | ❌ | `smithery mcp publish` or dashboard | [`smithery.md`](smithery.md) |
| 8 | **mcp.so** | ❌ | mcp.so/submit | [`mcp-so.md`](mcp-so.md) |
| 9 | **awesome-remote-mcp-servers** | ❌ ready to open (6 done, backlink in the site footer) | pull request | [`awesome-remote-mcp-servers.md`](awesome-remote-mcp-servers.md) |
| — | Official MCP Registry (feeds VS Code, GitHub, PulseMCP) | ✅ `com.hellogymmy/gymmy` 1.1.0 (published 3 December 2026) | `mcp-publisher` | [`mcp-registry.md`](mcp-registry.md) |
| — | mcprush, Cursor, VS Code, Claude Code plugin, Codex, Le Chat | ✅ | — | README |

Not worth it for Gymmy now: Canva, Vercel (no use for a gym search). Later, for agents that act for a member
(« book my classes for the week »): Composio, Manus, OpenBot.

Check the ranking after each listing: mcptop.com (search « gymmy »).

## Shared copy

**Name:** Gymmy · **Website:** https://hellogymmy.com · **Docs:** https://github.com/zdeadex/gymmy-mcp ·
**Privacy:** https://hellogymmy.com/en/privacy · **Terms:** https://hellogymmy.com/en/terms ·
**Support:** contact@hellogymmy.fr · **Icon:** [`assets/icon-512.png`](../assets/icon-512.png) (512×512), [`assets/mark.svg`](../assets/mark.svg)
**Category:** Health & Fitness (else Lifestyle) · **Auth:** OAuth 2.1 + PKCE, Dynamic Client Registration; public tools without sign-in.

**One-liner (≤ 120):**
> Find gyms and fitness classes in France and Europe, see schedules and prices, and book a class or a trial.

**Short description (≤ 300):**
> Gymmy finds gyms and studios (CrossFit, HYROX, yoga, Pilates, boxing, dance, climbing, padel) in France and Europe, with schedules, prices and trial links. Connect a Gymmy account to see your bookings and book or cancel classes. Payments happen only on the gym's own Stripe page.

**Long description:**
> Gymmy is the booking platform of independent gyms and studios in France and Europe: CrossFit, HYROX, fitness, yoga, Pilates, boxing, martial arts, dance, climbing and padel. Ask for a gym near you, its schedule for the next 14 days, its prices, a trial class, or a class you can drop into tomorrow. Gyms not on Gymmy yet come from OpenStreetMap and public sources and are clearly marked as not bookable. Connect your Gymmy account (e-mail code, OAuth) to see your gyms and bookings, book a class with your membership or cancel one under your gym's own rules, or buy a drop-in or a membership. Nothing is charged in the chat: after you confirm, Gymmy returns the gym's own Stripe Checkout page.

**Example prompts:**
1. Find a CrossFit gym near Lyon.
2. A yoga class I can drop into in Lisbon tomorrow morning?
3. How much is a membership at that gym, and can I try a class?
4. What are my bookings this week? (signed in)
5. Book me into Saturday's 10:00 class, then cancel it. (signed in)

**Tools (15):** `search_gyms`, `get_gym`, `get_schedule`, `get_prices`, `start_trial`, `search_classes` (no sign-in);
`book_dropin`, `join_gym`, `checkout_status`, `get_my_account`, `my_gyms`, `my_bookings`, `my_schedule`, `book_class`,
`cancel_booking` (sign-in). Every tool has a title and `readOnlyHint` / `destructiveHint`.

**Test account for reviewers:** a member account at the internal test gym (hidden from public search), sent by
e-mail on request. Never in a form field that is published.
