# awesome-remote-mcp-servers (punkpeye)

Gymmy is a hosted server, so it belongs in **awesome-remote-mcp-servers**, not awesome-mcp-servers (installable
servers only). Rules from its CONTRIBUTING.md:

- **Glama connector first** ([`glama.md`](glama.md)): the badge is required, and CI checks the connector exists.
- **Backlink:** hellogymmy.com must link to the Glama connector page. Put the URL of that page in the PR description.
- **Star the repository** with the account that opens the PR (required).
- CI calls `initialize` on the endpoint and labels the auth it detects. If it disagrees with the marker, change the marker.
- Alphabetical order inside the category, one sentence of up to 120 characters ending with a period.

## Entry (section « 🏋️ Health & Fitness », between « GLP-1 Buyer Guide Prices » and « JustGains » as of December 2026)

```markdown
- [Gymmy](https://hellogymmy.com) `https://hellogymmy.com/api/mcp`
  [![Gymmy MCP connector](https://glama.ai/mcp/connectors/com.hellogymmy/gymmy/badges/score.svg)](https://glama.ai/mcp/connectors/com.hellogymmy/gymmy)
  🔓 - Find gyms and classes in France and Europe, schedules, prices and trial links; sign in to book with your membership.
```

Marker: 🔓, because the endpoint answers without authentication and the public tools work signed out. If CI labels
it OAuth (member tools), switch to 🔐.

## Steps

```bash
gh repo fork punkpeye/awesome-remote-mcp-servers --clone
cd awesome-remote-mcp-servers && git checkout -b add-gymmy
# edit README.md, add the entry above under Health & Fitness in alphabetical order
git commit -am "Add Gymmy (gym and fitness class booking)"
git push -u origin add-gymmy
```

Then open the pull request on github.com. Description:

```
Adds Gymmy, a hosted MCP server to find gyms and fitness classes in France and Europe (schedules, prices, trial links) and, signed in, book or cancel classes.
Endpoint: https://hellogymmy.com/api/mcp (Streamable HTTP; OAuth 2.1 + PKCE for member tools).
Glama connector: https://glama.ai/mcp/connectors/com.hellogymmy/gymmy
Backlink to the Glama connector on our site: https://hellogymmy.com/en (footer, « Gymmy in AI assistants »)
```
