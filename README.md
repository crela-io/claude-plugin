# Crela plugin for Claude Code

Publish your Windows and Linux apps and games on [Crela](https://crela.io/developer?ref=plugin-claude)
without leaving Claude Code. Crela is a marketplace for software and games you buy once and keep;
every build goes through an automated security review before it is listed.

## Install

```
/plugin marketplace add crela-io/claude-plugin
/plugin install crela@crela
```

The plugin connects the hosted Crela MCP server (`https://crela.io/mcp`). It needs no API key: the
first time a tool needs your account, you sign in to Crela in the browser.

Already using the Crela connector from claude.ai? Then Claude Code uses that connection instead of the
one in the plugin, and the skills work the same way. Run `/mcp` to see it and to sign in.

To check, submit or update a build, or to upload screenshots and clips from disk, run
`/crela:setup-local` once. It starts `npx -y @crela/mcp setup`, which creates an API key in the
browser and adds the local server to Claude Code.

## Skills

| Skill | What it does |
|---|---|
| `/crela:publish` | Learn the rules, precheck the build, fix the findings, submit with screenshots, follow the review |
| `/crela:update` | Ship a new version of a tool that is already on Crela |
| `/crela:status` | Review status and report, with a fix for every finding |
| `/crela:listing` | Text, price, product page, cover, screenshots, logo and clip |
| `/crela:setup-local` | Set up the local server for everything that reads files from disk |

You can also just ask, for example "publish this game on Crela".

## Links

- How to submit with a coding agent: https://crela.io/developer?ref=plugin-claude#submit-with-agent
- What the review checks: https://crela.io/developer-guidelines?ref=plugin-claude
- MCP setup for other clients: https://crela.io/docs?ref=plugin-claude#mcp-setup

## License

MIT
