# EVM Copilot Skills

Agent skills for [EVM Copilot](https://www.luca3.com/copilot) — competitive intelligence for the EVM ecosystem.

## Install

### Prerequisites

First, add the EVM Copilot MCP server:

```bash
claude mcp add evm-copilot -- npx mcp-remote https://mcp.luca3.com/mcp
```

### Install the skill

```bash
npx skills add luca3/evm-copilot-skills
```

## Available Skills

### evm-copilot-researcher

Research the EVM competitive landscape. Search 18,000+ projects, validate ideas, check VC funding, and analyze market gaps.

**Example queries:**
- "Vet this idea: a cross-chain yield aggregator on Base"
- "Find dead lending protocols and why they failed"
- "Who's funding restaking projects?"
- "Search for EIPs about account abstraction"

## What It Does

| Tool | Description |
|---|---|
| `evm_copilot_gap_analysis` | Validate ideas: full/partial/false gap with funding signal |
| `evm_copilot_search_projects` | Search 18,000+ projects across all lifecycle stages |
| `evm_copilot_search_archives` | Search EIPs, ethresear.ch, Vitalik blog |
| `evm_copilot_search_vc_theses` | Search 54 VC investment theses |
| `evm_copilot_funding_landscape` | VC activity per category |
| `evm_copilot_analyze_cohort` | Ecosystem distribution analysis |

## Built by

[Lucathree Labs](https://www.luca3.com) | [@0xYudhishthra](https://x.com/0xYudhishthra)
