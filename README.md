# Artlist MCP marketplace

A Claude plugin marketplace with one plugin, `artlist`, which connects Claude to the
Artlist MCP server at `https://mcp.artlist.io/mcp` (streamable HTTP).

## Install

### Claude Code

```
/plugin marketplace add thorbenoppenlander/artlist-mcp
/plugin install artlist@artlist-mcp
```

Then run `/mcp`, pick `artlist` and sign in to Artlist if it asks.

### Claude apps (claude.ai / desktop)

Add this repository as a plugin marketplace (`thorbenoppenlander/artlist-mcp`), then
install the `artlist` plugin from it. The plugin brings the Artlist MCP server with it.

## Layout

```
.claude-plugin/marketplace.json        # marketplace catalog
plugins/artlist/.claude-plugin/plugin.json
plugins/artlist/.mcp.json              # points at https://mcp.artlist.io/mcp
```

## Use without the marketplace

Claude Code:

```
claude mcp add --transport http artlist https://mcp.artlist.io/mcp
```

Claude apps: Settings → Connectors → Add custom connector → URL `https://mcp.artlist.io/mcp`.
