# Aranx plugins

The public marketplace of the Aranx plugin. Aranx writes and publishes SEO
blog articles for your websites. The plugin connects Claude, ChatGPT, Codex,
and other agents to your Aranx account through the Aranx MCP server and adds
the `aranx` skill. Claude Code installs `plugins/aranx-claude`. The other
hosts read `plugins/aranx`.

## Install in Claude Code

```text
/plugin marketplace add aranx-ai/aranx-plugins
/plugin install aranx@aranx
```

Then run `/mcp`, select **aranx**, and sign in to Aranx.

Other hosts and details: [plugins/aranx/README.md](plugins/aranx/README.md)
and <https://docs.aranx.com/api-reference/v1/connect-an-ai-agent>.

## About this repository

Aranx copies this repository from its main repository on every release, so
pull requests here are not merged. Write to <support@aranx.com> with
questions or problems.

Apache License 2.0. See `LICENSE`. The Aranx name and logos are trademarks of
Aranx and are not covered by the license (see `NOTICE`).
