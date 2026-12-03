# Glama (connectors)

Glama lists remote servers as **connectors** at https://glama.ai/mcp/connectors (separate from the GitHub-based
server list). Free. It scores tool quality and endpoint health, and its badge is **required** by
`awesome-remote-mcp-servers`.

1. Glama already imported Gymmy from the official MCP Registry: https://glama.ai/mcp/connectors/com.hellogymmy/gymmy
   (healthy, 15 tools). **Claim it**: sign in at glama.ai, open that page, click « claim ownership » and copy the token
   (`glama_claim_…`). Put it in Railway `GLAMA_CLAIM_TOKEN` (web service), redeploy, check
   `curl https://hellogymmy.com/.well-known/glama.json`, then click verify in Glama. Keep the variable: removing it loses
   the verified ownership. Other ways Glama offers: a DNS TXT record `_glama-claim.hellogymmy.com`, or the registry namespace.
2. Fill name, description and links from [README › Shared copy](README.md#shared-copy).
3. Check the score: every tool has a title and annotations; fix anything it flags on the server.
4. **Backlink on hellogymmy.com** (required by awesome-remote-mcp-servers; a GitHub README does not count): add a link
   to the connector page on the site, e.g. on the « Réservation IA » page or the footer « Assistants IA » list.
   Ask Claude to add it in `halle` once the connector page exists (CI checks the URL resolves).
5. Badge (for this repo's README and the awesome list):

```markdown
[![Gymmy MCP connector](https://glama.ai/mcp/connectors/com.hellogymmy/gymmy/badges/score.svg)](https://glama.ai/mcp/connectors/com.hellogymmy/gymmy)
```
