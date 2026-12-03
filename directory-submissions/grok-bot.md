# Grok Bot marketplace

**Where:** https://x.ai/bot/marketplace/submit-a-plugin (open to outside developers since October 2026, per third-party
guides; check the form before relying on the fields below). xAI reviews each submission.
Not the same as Grok Build (coding agent, pull request to `xai-org/plugin-marketplace`): Gymmy is not a coding plugin.

Once published, put the plugin URL in `halle/lib/marketing/add-agent.ts` → `GROK_BOT_PLUGIN_URL`
(`https://x.ai/bot/plugin/<gymmy-id>`): the site switches « Ajouter Gymmy dans Grok » from the custom URL to the listing.
Never treg's plugin id (55647425); the code refuses it.

## Answers

| Field | Answer |
| --- | --- |
| Plugin name | Gymmy |
| MCP server URL | `https://hellogymmy.com/api/mcp` |
| Public GitHub repository | https://github.com/zdeadex/gymmy-mcp |
| Short description | Find gyms and fitness classes in France and Europe, see schedules and prices, and book a class or a trial. |
| Description | the long description in [README › Shared copy](README.md#shared-copy) |
| Category | Health & Fitness (else Lifestyle) |
| Auth | OAuth 2.1 + PKCE with Dynamic Client Registration. Public tools need no sign-in; member tools return the OAuth challenge. |
| Icon | `assets/icon-512.png` |
| Privacy / Terms | https://hellogymmy.com/en/privacy · https://hellogymmy.com/en/terms |
| Contact | contact@hellogymmy.fr |

## Testing instructions (paste)

```
No account needed for the public tools:
1. "Find a CrossFit gym near Lyon" -> search_gyms: gyms on Gymmy are bookable; others come from OpenStreetMap and are marked not bookable.
2. "A yoga class I can drop into in Paris tomorrow" -> search_classes.
3. On a bookable gym: get_schedule, get_prices, start_trial (a link; nothing is booked or charged).

Member tools (my_bookings, my_schedule, book_class, cancel_booking, book_dropin, join_gym, checkout_status, get_my_account):
calling one starts OAuth (e-mail code). We send a test member account by e-mail on request.
book_dropin and join_gym never charge in the chat: the first call returns a summary; after confirm: true they return
the gym's own Stripe Checkout link. book_class / cancel_booking change a booking; the assistant asks before calling them.
```
