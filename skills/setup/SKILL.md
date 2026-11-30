---
name: setup
description: Set up the Systra Tools MCP server, including the personal key. Use when Systra tool calls fail with an authorisation error or the user is installing the plugin for the first time.
---

# Setting up Systra Tools

The Systra MCP server is reached over HTTPS and authenticates with a personal
key in the `Authorization` header.

## Steps

1. The key is optional: without one the server answers with the free sample
   components. For the full library, ask the user to open
   https://systra.tools/mcp and copy their Premium key.
2. Put the key in the environment rather than in a file that gets committed:

   ```
   export SYSTRA_MCP_KEY="..."
   ```

   On Windows, set it as a user environment variable of the same name.
3. Restart the editor so the MCP server picks the variable up.
4. Verify with `list_categories`. It should return the list of categories. If it
   returns an authorisation error, the key was revoked: create a new one on
   the same page.

## ChatGPT, Codex and Claude

There is no key to copy. Free content works without signing in. For Premium,
follow the Systra account linking prompt when offered; the user signs in and
approves access on Systra. Only accounts with active Premium receive Premium
source and media. If the connection stops working, reconnect through the
host's plugin settings. Do not request passwords or personal API keys in the
conversation.

## Configuration reference

```json
{
  "mcpServers": {
    "systra-tools": {
      "url": "https://systra.tools/api/mcp",
      "headers": { "Authorization": "Bearer ${SYSTRA_MCP_KEY}" }
    }
  }
}
```

Never write the key itself into a file inside the repository, and never echo
it back into the conversation.
