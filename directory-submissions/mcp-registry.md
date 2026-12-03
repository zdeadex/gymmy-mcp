# Official MCP Registry (registry.modelcontextprotocol.io)

Gymmy is listed: **`com.hellogymmy/gymmy`**, active since 20 October 2026; version 1.1.0 published on 3 December 2026. The registry feeds VS Code,
GitHub and aggregators such as PulseMCP, so its description is what they search.

Check: `curl "https://registry.modelcontextprotocol.io/v0/servers?search=gymmy"`

## Version 1.1.0 (published)

[`../server.json`](../server.json) now has:
- a description with the words people search (98 characters, the limit is 100):
  « Find gyms and fitness classes in France and Europe: schedules, prices, trial links, class booking. »
- both endpoints in `remotes`: `/api/mcp` (sign-in when a member tool needs it) and `/api/mcp/member` (sign-in at connect).

It validates against `https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json`.

## Publish (needs the domain key; full steps in `halle/docs/agents/README.md`)

The registry proves the `com.hellogymmy` namespace with an Ed25519 key whose public half is served at
`https://hellogymmy.com/.well-known/mcp-registry-auth` (Railway `MCP_REGISTRY_PUBLIC_KEY`). With the private key
`key.pem` kept outside the repo (backed up in the password manager; it was replaced on 3 December 2026). The command below gives the 64 hex characters on macOS and Linux:

```bash
PRIV=$(openssl pkey -in key.pem -outform DER | tail -c 32 | xxd -p -c 64)
```

```bash
mcp-publisher login http --domain=hellogymmy.com --private-key=$PRIV
```

```bash
mcp-publisher publish
```

Then check that the version is 1.1.0 with the `curl` above. Bump `version` in `server.json` for every later change: the
registry refuses republishing the same version.
