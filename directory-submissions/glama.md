# Glama (connectors)

Glama lists remote servers as **connectors** at https://glama.ai/mcp/connectors (separate from the GitHub-based
server list). Free. It scores tool quality and endpoint health, and its badge is **required** by
`awesome-remote-mcp-servers`.

1. Sign in at glama.ai (GitHub) and add a connector: `https://hellogymmy.com/api/mcp`.
   The identifier should be the registry name in reverse DNS: **`com.hellogymmy/gymmy`**
   (connector page `https://glama.ai/mcp/connectors/com.hellogymmy/gymmy`). If Glama already imported it from the
   official MCP Registry, claim it instead.
2. Fill name, description and links from [README › Shared copy](README.md#shared-copy).
3. Check the score: every tool has a title and annotations; fix anything it flags on the server.
4. **Backlink on hellogymmy.com** (required by awesome-remote-mcp-servers; a GitHub README does not count): add a link
   to the connector page on the site, e.g. on the « Réservation IA » page or the footer « Assistants IA » list.
   Ask Claude to add it in `halle` once the connector page exists (CI checks the URL resolves).
5. Badge (for this repo's README and the awesome list):

```markdown
[![Gymmy MCP connector](https://glama.ai/mcp/connectors/com.hellogymmy/gymmy/badges/score.svg)](https://glama.ai/mcp/connectors/com.hellogymmy/gymmy)
```
