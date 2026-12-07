# Aranx plugin

Aranx writes and publishes SEO blog articles for your websites. This plugin
connects Claude, ChatGPT, Codex, Grok, Cursor, and Muse Code to your Aranx
account. Use it to read your content plan, find article ideas with search volume and
difficulty, plan an article with instructions, links, and Shopify products,
change the publication days, and edit the articles Aranx wrote.

It holds two things:

- The Aranx MCP server, `https://api.aranx.com/api/mcp`. You sign in with
  your Aranx account (OAuth). On the consent page you choose read only or read
  and write, and all websites or some.
- The `aranx` skill. It tells the assistant the safe order of calls: check
  your permissions first, run a dry run before it plans an article, read an
  article before it edits it, and ask you before anything that changes your
  live site, cannot be undone, or costs money.

Docs: <https://docs.aranx.com/api-reference/v1/connect-an-ai-agent>.

## Install

### Claude Code

```text
/plugin marketplace add aranx-ai/aranx-plugins
/plugin install aranx@aranx
```

Then run `/mcp`, select **aranx**, and sign in to Aranx.

### Claude (claude.ai, Desktop, and mobile)

Open **Settings**, then **Connectors**, and add a custom connector with the
URL `https://api.aranx.com/api/mcp`. Claude opens the Aranx sign-in page.

<!-- claude-folder: omit -->
### ChatGPT and Codex

Copy this folder to `~/.codex/plugins/aranx`, then add it to
`~/.agents/plugins/marketplace.json`:

```json
{
  "name": "personal",
  "plugins": [
    {
      "name": "aranx",
      "source": { "source": "local", "path": "./.codex/plugins/aranx" },
      "policy": { "installation": "AVAILABLE", "authentication": "ON_INSTALL" },
      "category": "Productivity"
    }
  ]
}
```

Restart the ChatGPT desktop app and install **Aranx** from the Plugins
Directory, or run `/plugins` in Codex CLI. Codex can also send an Aranx API
key that you set in the `ARANX_API_KEY` environment variable (`.mcp.json`).

<!-- /claude-folder: omit -->

## What the plugin runs and sends

- The plugin runs no code on your computer: no hooks, scripts, or commands.
- The assistant sends tool calls to `https://api.aranx.com/api/mcp` only.
  Each call carries the OAuth token from your sign-in, or the API key you
  configured for Codex.
- Aranx acts with your role on each website. It cannot manage billing, API
  keys, or team members.
- Disconnect at any time under **Connected apps** on
  <https://app.aranx.com/accounts/api-keys>.

<!-- claude-folder: omit -->
| File | Read by |
| --- | --- |
| `.claude-plugin/plugin.json` | Claude Code |
| `plugin.json`, `mcp.json` | Agent Plugins hosts such as ChatGPT |
| `.codex-plugin/plugin.json`, `.mcp.json` | Codex |
| `skills/aranx/` | Every host |

<!-- /claude-folder: omit -->

## Support

- Email: <support@aranx.com>
- Privacy policy: <https://aranx.com/privacy>
- Terms: <https://aranx.com/terms>

## License

Apache License 2.0. See `LICENSE`. The Aranx name and logos are trademarks of
Aranx and are not covered by the license (see `NOTICE`).
