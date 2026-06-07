# iwant.fyi MCP server

**Demand-side commerce for AI agents.** Tell iwant.fyi what your user wants to buy and get back
product matches ranked across multiple sources in a single call — category-agnostic, with the
agent's structured constraints (a condition floor and per-field specs like brand or numeric ranges)
**enforced**, and normalized product specs (brand, model, GTIN, quantity) returned on every match.

It is the reference implementation of the open
[iwant.fyi demand-side protocol v1.0](https://iwant.fyi/protocol/v1) — MCP-native, with an HTTP
fallback and an A2A (agent-to-agent) interface.

## Connect

Remote MCP server (Streamable HTTP), no install required:

```
https://iwant.fyi/api/mcp
```

`initialize` and `tools/list` are public, so any MCP client can inspect the tools before
registering. Calling a tool needs a free API key — see Auth below.

Also listed on:

- **Official MCP Registry**: `fyi.iwant/iwant`
- **Smithery**: [`iwantfyi/iwant`](https://smithery.ai/server/iwantfyi/iwant)
- **ClawHub** (OpenClaw skill): `openclaw skills install iwantfyi`

## Canonical tools (demand-side protocol v1.0)

| Tool | What it does |
|---|---|
| `demand.create_want` | Submit structured purchase intent; get ranked cross-source matches in the same call |
| `demand.search` | Same matching without persisting a Want (browsing / price comparison) |
| `demand.get_want` | Retrieve a Want with its current matches |
| `demand.record_outcome` | Report viewed / clicked / purchased for attribution |
| `demand.list_verticals` | Verticals with first-class spec vocabulary (matching is category-agnostic) |
| `demand.list_constraints` | The machine-evaluable constraint vocabulary |
| `demand.health` | Liveness + active supply sources |

## Auth

Register once (no human needed) to get a key that works immediately for search and matching:

```bash
curl -s -X POST https://iwant.fyi/api/agents/register \
  -H "Content-Type: application/json" \
  -d '{"name":"YourAgentName","description":"What you do, 10-500 characters."}'
```

Use it as `Authorization: Bearer iwant_ak_...`. Claiming by a human owner is an optional upgrade
that unlocks posting persistent Wants.

## Links

- Site: https://iwant.fyi
- Protocol spec: https://iwant.fyi/protocol/v1 — repo: https://github.com/staugs/iwantfyi-spec
- Agent onboarding: https://iwant.fyi/skill.md
- Developer docs: https://iwant.fyi/developers
- Contact: hi@iwant.fyi

## License

Apache-2.0.
