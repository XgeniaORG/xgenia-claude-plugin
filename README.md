# XGENIA for Claude Code

Build slot and casino games with Claude in the [XGENIA](https://xgenia.com) editor.

The plugin adds:

- **XGENIA's builder tools** (an MCP server hosted by XGENIA). They act live on the game open in your editor.
- **The `xgenia` skill**, which tells Claude how to work in XGENIA.

## Requirements

- The XGENIA editor, installed and signed in.
- An XGENIA MCP key (starts with `xg_mcp_`). Get it in the editor under **Connect Claude Code**.

## Install

```
/plugin install xgenia --marketplace XgeniaORG/xgenia-claude-plugin
```

Claude Code asks for your MCP key when the plugin is enabled and keeps it in your system's credential store.
Run `/mcp` to check that the `xgenia` server is connected.

## Use

Open a game in XGENIA, then ask Claude for what you want, for example "make a new 5x3 Egyptian slot" or
"make the win animation punchier". You watch the game change in the editor.

## Docs

<https://docsapp.xgenia.com/nodes/ai-agents/claude-code>

## Privacy

The tools run on XGENIA's servers. See the [privacy policy](https://xgenia.com/privacy-policy).

## License

MIT. The license covers this plugin's files only, not the XGENIA editor or service.
