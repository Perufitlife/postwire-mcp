# Installing PostWire MCP (instructions for an AI agent)

PostWire is a hosted MCP server. There is nothing to build or clone. Two ways to install; prefer the first.

## Option 1: remote server (recommended)

- URL: `https://postwire.io/api/mcp`
- Transport: Streamable HTTP
- Auth: OAuth 2.1 sign-in on first use, or an API key sent as `Authorization: Bearer pw_live_...`

Get an API key (free plan, no card): ask the user to open https://postwire.io/dashboard.html, sign up, and copy the key. Do not invent a key; if the user has none, tell them to get one and stop.

Add to the MCP settings file:

```json
{
  "mcpServers": {
    "postwire": {
      "url": "https://postwire.io/api/mcp",
      "type": "streamableHttp",
      "headers": { "Authorization": "Bearer pw_live_REPLACE_WITH_USER_KEY" },
      "disabled": false
    }
  }
}
```

## Option 2: local npm bridge (stdio)

```json
{
  "mcpServers": {
    "postwire": {
      "command": "npx",
      "args": ["-y", "postwire-mcp"],
      "env": { "POSTWIRE_API_KEY": "pw_live_REPLACE_WITH_USER_KEY" }
    }
  }
}
```

## Check it works

Call `list_platforms` (works without a key), then `my_account`. If `my_account` shows no connected accounts, call `create_connect_link` and give the returned link to the user; they connect each network on that page.

## Notes

- Posting goes to real accounts. Show drafts from `generate_posts` to the user before calling `post_to_social`.
- Docs: https://postwire.io/mcp/ and the README in this repository.
