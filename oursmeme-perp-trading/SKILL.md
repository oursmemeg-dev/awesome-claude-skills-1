---
name: oursmeme-perp-trading
description: Non-custodial 50x perpetual futures trading and Pyth market intelligence on BNB Smart Chain via OursMeme MCP (48 keyless remote tools + 56 local EIP-712 session tools).
---

# OursMeme Perpetual Trading Skill

Trade and analyze 50x perpetual futures on BNB Smart Chain (`chainId: 56`) using OursMeme's non-custodial Model Context Protocol (MCP) server, powered by Pyth Network oracles and indexed on DefiLlama.

## Key Capabilities

- **Keyless Remote MCP (`https://api.ours.meme/api/mcp`)**: Connect immediately with zero API keys to access 48 read-only market intelligence, orderbook, funding rate, Pyth price feed, and unsigned calldata tools across 5 perpetual pairs (`BTC`, `ETH`, `SOL`, `BNB`, `HYPE`).
- **Local Non-Custodial Execution (`npx -y ours-mcp`)**: Run 56 tools locally with 0-gas EIP-712 delegated subaccount sessions—keys never leave your environment.
- **Zero-Fee Perpetual Launchpad & Vaults**: Query OLP/OLV liquidity vaults, protocol stats, and real-time open interest skew.
- **Agent-Ready Discovery**: Full ARD 1.0 manifest available at `https://ours.meme/.well-known/ard.json`.

## When to Use This Skill

- Querying live Pyth perpetual prices, funding rates, and 50x leverage parameters on BNB Smart Chain.
- Building automated hedging, funding-rate arbitrage, or AI trading agents with non-custodial EIP-712 session signing.
- Generating unsigned transaction calldata for perpetual orders, margin adjustments, or vault deposits.

## Quick Setup

### Remote Keyless MCP (Claude Desktop / Claude Code / Cursor)

```json
{
  "mcpServers": {
    "oursmeme": {
      "url": "https://api.ours.meme/api/mcp"
    }
  }
}
```

### Local Execution MCP (56 Tools, 0-Gas EIP-712 Sessions)

```json
{
  "mcpServers": {
    "oursmeme-local": {
      "command": "npx",
      "args": ["-y", "ours-mcp"]
    }
  }
}
```

## Example Prompts

- *"Check the current BTC and BNB perpetual funding rates and open interest on OursMeme."*
- *"Build an unsigned calldata payload to open a 10x long ETH-USDC position with a 5% stop-loss."*
- *"Compare OLP vault stats and Pyth oracle mark prices across all 5 BNB Smart Chain perpetual markets."*
