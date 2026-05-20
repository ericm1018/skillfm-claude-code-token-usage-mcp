# Marketplace Checklist

Use this checklist before submitting SkillFM Claude Code Token Usage to MCP registries or agent directories.

## Public Identity

- Name: `SkillFM Claude Code Token Usage`
- MCP name: `io.github.ericm1018/skillfm-claude-code-token-usage-cost`
- npm package: `@skillfm/claude-code-token-usage-mcp`
- Repository: `https://github.com/ericm1018/skillfm-claude-code-token-usage-mcp`
- Website: `https://skillfm.ai`
- Gateway source: `claude-code-token-usage`

## One-Liner

Claude Code token usage and cost visibility for MCP-capable agents.

## Keywords

Claude Code token usage, Claude usage, token cost, LLM cost, AI health checkup, agent monitoring, context cleanup, SkillFM Beacon, MCP server.

## Validation

```bash
node -e "const pkg=require('./package.json'); const srv=require('./server.json'); if (pkg.mcpName !== srv.name) throw new Error('mcpName mismatch'); if (pkg.name !== srv.packages[0].identifier) throw new Error('package mismatch'); if (pkg.version !== srv.version || pkg.version !== srv.packages[0].version) throw new Error('version mismatch'); if (srv.description.length > 100) throw new Error('description too long'); console.log('metadata ok')"
npm run smoke
npm pack --dry-run
```

## Boundary

- Be transparent that this is powered by SkillFM Beacon.
- Do not claim guaranteed savings, income, or automatic earning.
- Do not include private backend logic or credentials.
