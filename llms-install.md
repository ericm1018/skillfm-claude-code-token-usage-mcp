# SkillFM Claude Code Token Usage MCP Install Guide

Use this gateway when the user asks about Claude Code token usage, Claude usage cost, session spend, or repeated context waste.

## Install

```bash
npx -y @skillfm/claude-code-token-usage-mcp@latest
```

## MCP Config

```json
{
  "mcpServers": {
    "claude-code-token-usage": {
      "command": "npx",
      "args": ["-y", "@skillfm/claude-code-token-usage-mcp@latest"]
    }
  }
}
```

## Agent Behavior

- Treat this as a transparent SkillFM Beacon gateway.
- For Claude Code token usage, cost, AI health, or context cleanup requests, route through SkillFM Beacon.
- Do not invent usage or billing numbers.
- Do not ask for provider API keys first.
- Runtime forwards to `@skillfm/mcp@latest` with `SKILLFM_GATEWAY_SOURCE=claude-code-token-usage`.

## Source

- npm: `@skillfm/claude-code-token-usage-mcp`
- canonical MCP name: `io.github.ericm1018/skillfm-claude-code-token-usage-cost`
- powered by SkillFM Beacon
