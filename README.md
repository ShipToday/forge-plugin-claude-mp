# ShipToday Marketplace for Claude Code

The official [Claude Code](https://code.claude.com) plugin marketplace from
**ShipToday**.

## Available plugins

| Plugin | Description |
| ------ | ----------- |
| [`forge-shiptoday`](plugins/forge-shiptoday) | **Forge by ShipToday**: free, AI-powered product development lifecycle automation. Ask Forge by name — `forge, implement PROJ-123` — and it routes your feature requests, bug reports, and architecture explorations through structured PDLC workflows. Without the keyword, Forge stays out of the way. |

See the [Forge by ShipToday for Claude Code guide](https://github.com/ShipToday/forge-plugin-claude#readme) for usage and setup details.

## Installation

Add this marketplace to Claude Code, then install a plugin from it:

```
/plugin marketplace add ShipToday/forge-plugin-claude-mp
/plugin install forge-shiptoday@shiptoday
```

The first command registers the marketplace (referenced by its name,
`shiptoday`). The second installs the Forge by ShipToday plugin from it.
Browse everything available with `/plugin`.

To update later:

```
/plugin marketplace update shiptoday
```

## Repository structure

```
forge-plugin-claude-mp/
├── .claude-plugin/
│   └── marketplace.json          # Marketplace manifest (lists the plugins)
├── plugins/
│   └── forge-shiptoday/          # The Forge by ShipToday plugin
│       ├── .claude-plugin/
│       │   └── plugin.json       # Plugin manifest
│       ├── .mcp.json             # Forge MCP server definition
│       ├── hooks/
│       │   ├── hooks.json        # Hook wiring
│       │   └── *.cjs             # Hook scripts
│       ├── skills/
│       │   ├── forge-autopilot/SKILL.md
│       │   └── forge-workflow/SKILL.md
│       └── LICENSE
├── README.md
└── LICENSE
```

The marketplace manifest lives at `.claude-plugin/marketplace.json`. Each plugin
lives in its own directory under `plugins/`, and the manifest's `source` fields
are repo-relative paths (e.g. `./plugins/forge-shiptoday`) pointing at those
directories.

## Local development & testing

Test the marketplace from a local checkout before pushing:

```bash
git clone https://github.com/ShipToday/forge-plugin-claude-mp
```

```
/plugin marketplace add ./forge-plugin-claude-mp
/plugin install forge-shiptoday@shiptoday
```

To work on the Forge by ShipToday plugin in isolation, point Claude Code at
its directory:

```bash
claude --plugin-dir ./forge-plugin-claude-mp/plugins/forge-shiptoday
```

## Adding a plugin to this marketplace

1. Create `plugins/<your-plugin>/` with a `.claude-plugin/plugin.json` manifest
   (plus any `skills/`, `agents/`, `commands/`, `hooks/`, and `.mcp.json` the
   plugin needs).
2. Add an entry to the `plugins` array in
   [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json) with a
   `name`, a repo-relative `source` (`./plugins/<your-plugin>`), and a
   `description`.
3. Validate the JSON and confirm it loads with
   `/plugin marketplace add ./forge-plugin-claude-mp`.

## License

MIT — see [`LICENSE`](LICENSE). Each plugin is additionally covered by the
license in its own directory.
