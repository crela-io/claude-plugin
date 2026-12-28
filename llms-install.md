# Installing the Crela MCP server in Cline

Crela is a marketplace for Windows and Linux apps and games. Its MCP server lets you search the
marketplace and publish software to it: precheck a build, submit it, follow the security review and
edit the product page.

There are two servers. Set up the hosted one first; add the local one only if the user wants to
check, submit or update a build or upload screenshots, a logo or a clip from disk.

## 1. Hosted server (no install, no API key)

Add this entry to `cline_mcp_settings.json` under `mcpServers`:

```json
{
  "mcpServers": {
    "crela": {
      "type": "streamableHttp",
      "url": "https://crela.io/mcp",
      "disabled": false
    }
  }
}
```

Search and the developer guidelines work right away. The first time a tool needs the user's
account, the server asks them to sign in to Crela in the browser. Do not ask for a password.

## 2. Local server (for builds and files on disk)

The local server is the npm package `@crela/mcp` and needs Node.js 18 or newer. It reads builds and
screenshots from disk, which the hosted server cannot do.

1. Ask the user to create an API key in their developer dashboard at
   https://crela.io/dashboard/developer/agent?ref=listing-cline (free account). The key starts with
   `crela_` and is shown only once.
2. Ask the user to paste the key into `cline_mcp_settings.json` themselves. Never ask for the key in
   the chat and never print it.
3. Add this entry next to the hosted one:

```json
{
  "mcpServers": {
    "crela-local": {
      "command": "npx",
      "args": ["-y", "@crela/mcp@1.19.2"],
      "env": { "CRELA_API_KEY": "crela_..." },
      "disabled": false
    }
  }
}
```

On Windows, if `npx` does not start, use `"command": "cmd"` and
`"args": ["/c", "npx", "-y", "@crela/mcp@1.19.2"]`.

## Check the setup

Call `search_software` on the hosted server with any query. With the local server, call
`get_submission_requirements`; it answers without uploading anything.

## Links

- How to submit with a coding agent: https://crela.io/developer?ref=listing-cline#submit-with-agent
- What the review checks: https://crela.io/developer-guidelines?ref=listing-cline
- Setup for other clients: https://crela.io/docs?ref=listing-cline#mcp-setup
- Questions: contact@crela.io
