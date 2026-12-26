---
name: setup-local
description: Set up the local Crela MCP server (@crela/mcp) with an API key, so Claude Code can precheck, check, submit and update builds and upload screenshots, a logo or a clip from disk. Use when a Crela task needs a local file or the local Crela tools are missing.
---

# Set up the local Crela server

The plugin already connects the hosted Crela server (https://crela.io/mcp). It needs no API key; the
first time a tool needs your account, Claude Code asks you to sign in to Crela in the browser (run
`/mcp` and choose the Crela server if it does not ask). It can search, show review status and
reports, change metadata, the product page, the cover and media.

Only the local server reads files from your disk. It is needed to precheck, check, submit or update
a build, to upload screenshots, a logo or a preview clip, and to take a screenshot of the running app.

## Steps

1. Tell the user that the next step opens a browser window where they sign in to Crela (or create a
   free account) and confirm a new API key for this computer.
2. Show the user this command and ask them to run it in a terminal of their own. Do not run it
   yourself:

   ```
   npx -y @crela/mcp@1.19.0 setup
   ```

   It creates the key, registers the server as `crela` for the current user with
   `claude mcp add --scope user` and never prints the key in the chat.
3. When the user says it reported success, tell them to restart Claude Code (or run `/mcp`) so the local
   server starts. Then continue the task that needed it.

If the command fails, ask the user for its last lines and point to the manual setup at
https://crela.io/docs?ref=plugin-claude#mcp-setup. Never ask the user to paste an API key into the chat.
