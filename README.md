# Tovana agent plugin

This plugin connects AI coding agents to [Tovana](https://tovana.ai). Your agent can then check what a code change touches across your repositories, find the file and line behind each fact, and start work from a ticket's brief.

Every agent connects to the same Tovana MCP server, `https://app.tovana.ai/mcp/`. This repository holds the package each agent's plugin system needs. The packages hold only manifests, that address and the Tovana logo. They run no code on your machine and store no keys: you sign in to Tovana in your browser, and every tool is read-only and limited to what you may read in your Tovana account.

| Agent | Install |
|-------|---------|
| Claude Code | `/plugin marketplace add tovanaai/tovana-agent-plugin`, then `/plugin install tovana@tovana` |
| Cursor | Add this repository as a plugin marketplace in Cursor Settings → Plugins, then install `tovana` |
| OpenAI Codex | `codex plugin marketplace add tovanaai/tovana-agent-plugin`, then `/plugins` in Codex and install `tovana` |
| Google Antigravity | `agy plugin install https://github.com/tovanaai/tovana-agent-plugin` |
| Gemini CLI | `gemini extensions install https://github.com/tovanaai/tovana-agent-plugin` |
| ChatGPT, Claude.ai, any other MCP client | Add `https://app.tovana.ai/mcp/` as a remote MCP server or connector in its settings |

The first time Tovana is used, the agent opens Tovana's sign-in page in your browser. In Claude Code, run `/mcp` and choose `tovana` to sign in.

## Claude Code for a whole team

Add this to your repository's `.claude/settings.json`. Everyone who opens the repository in Claude Code is then offered the plugin:

```json
{
  "extraKnownMarketplaces": {
    "tovana": { "source": { "source": "github", "repo": "tovanaai/tovana-agent-plugin" } }
  },
  "enabledPlugins": { "tovana@tovana": true }
}
```

## Updates

Tools and their guidance are updated on Tovana's side, so you get them at your next session without updating anything. The packages change only when the address or the descriptions change. To fetch a new version in Claude Code, run `/plugin marketplace update tovana`; other agents update from this repository in their own way (for Gemini CLI, `gemini extensions update tovana`).

## More than one Tovana account

If you belong to several Tovana accounts, a plugin can't tell which one you mean, and Tovana answers `account_required`. Add the server yourself with the account in the address. In Claude Code:

```
claude mcp add --transport http tovana "https://app.tovana.ai/mcp/?account=<your-account>"
```

In other agents, use the same address in their MCP settings.

## Your account admin

Your Tovana admin can see each connection on the MCP connections page and can end it. If your account allows only verified AI clients, ask your admin before you connect.

## Copyright

Copyright © 2026 Tovana AI. All rights reserved.

Tovana is a trademark of Tovana AI. Use of the Tovana service is governed by Tovana AI's terms and your agreement with Tovana AI.
