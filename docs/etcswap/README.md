# ETCswap Integration for Hummingbot MCP

This guide explains how to use ETCswap with Claude and Gemini via the Hummingbot MCP server.

## Overview

The MCP (Model Context Protocol) server enables AI assistants to interact with ETCswap for:

- Executing swaps via natural language
- Managing V3 liquidity positions
- Checking balances and prices
- Approving tokens for trading

## Prerequisites

1. **Hummingbot API** running
2. **Hummingbot Gateway** running with ETCswap connector
3. **MCP Server** configured in Claude Code or Gemini CLI
4. **Ethereum Classic wallet** added to Gateway

## Architecture

```
Claude/Gemini → MCP Server → Hummingbot API → Gateway → ETCswap
```

## Setting Up MCP for ETCswap

### Step 1: Install MCP Server

```bash
git clone https://github.com/etcswap/hummingbot-mcp.git
cd hummingbot-mcp
git checkout etcswap
uv sync
```

### Step 2: Configure Environment

Create `.env`:

```bash
HUMMINGBOT_API_URL=http://localhost:8000
HUMMINGBOT_USERNAME=admin
HUMMINGBOT_PASSWORD=admin
```

### Step 3: Add to Claude Code

```json
{
  "mcpServers": {
    "hummingbot-mcp": {
      "type": "stdio",
      "command": "uv",
      "args": [
        "--directory",
        "/path/to/hummingbot-mcp",
        "run",
        "main.py"
      ]
    }
  }
}
```

### Step 4: Start Services

```bash
# Start Hummingbot API
cd hummingbot-api && make deploy

# Start Gateway
cd hummingbot-gateway && pnpm start --passphrase=admin --dev
```

## Natural Language Commands

### Gateway Status

```
"Check if Gateway is running"
"Show Gateway status"
```

### Wallet Management

```
"Add my ETC wallet with private key 0x..."
"Check my ETC wallet balance"
"Show my ETCswap token balances"
```

### Token Approvals

```
"Approve USC for ETCswap trading"
"Approve WETC for the ETCswap router"
```

### Swaps

```
"Swap 1 ETC for USC on ETCswap"
"Get a quote for selling 5 ETC for USC"
"Execute a swap: buy 10 USC with ETC on ETCswap"
```

### Liquidity Management

```
"Show my ETCswap LP positions"
"Add liquidity to the ETC-USC pool"
"Remove liquidity from position 12345"
"Collect fees from my ETCswap positions"
```

### Price Information

```
"What's the price of ETC on ETCswap?"
"Get the ETC-USC price from ETCswap"
```

## Example Conversations

### Swap ETC for USC

**You:** "I want to swap 2 ETC for USC on ETCswap"

**Claude:** "I'll help you swap 2 ETC for USC on ETCswap. Let me get a quote first."

*[Calls gateway_swap tool]*

**Claude:** "Here's your swap quote:
- Selling: 2 ETC
- Receiving: ~39.50 USC
- Price: 19.75 USC per ETC
- Slippage: 0.5%

Would you like me to execute this swap?"

**You:** "Yes, execute it"

**Claude:** "Swap executed successfully!
- Transaction: 0x123...abc
- Sold: 2 ETC
- Received: 39.42 USC
- Gas used: 0.005 ETC"

### Add Liquidity

**You:** "Add liquidity to the ETC-USC pool with 1 ETC and 20 USC, price range 15-25"

**Claude:** "I'll create a V3 liquidity position on ETCswap.

Creating position:
- Pool: ETC-USC (0.3% fee)
- Lower price: 15 USC per ETC
- Upper price: 25 USC per ETC
- Deposit: 1 WETC + 20 USC

*[Calls gateway_clmm_add tool]*

Position created!
- Token ID: 12345
- Liquidity: 5.2K
- Status: In range"

### Check Positions

**You:** "Show my ETCswap liquidity positions"

**Claude:** *[Calls gateway_clmm_positions tool]*

"Your ETCswap LP positions:

| ID | Pool | Range | Status | Fees |
|----|------|-------|--------|------|
| 12345 | ETC-USC | 15-25 | In Range | $2.50 |
| 12346 | WETC-USC | 18-22 | Out of Range | $1.20 |

Would you like to manage any of these positions?"

## Tool Parameters

### gateway_swap

```
chain: ethereum
network: classic
connector: etcswap
base: ETC (or token symbol)
quote: USC (or token symbol)
amount: 1.0
side: sell (or buy)
```

### gateway_clmm_add

```
chain: ethereum
network: classic
connector: etcswap_lp
token0: WETC
token1: USC
fee: 3000
lowerPrice: 15.0
upperPrice: 25.0
amount0: 1.0
amount1: 20.0
```

### gateway_approve

```
chain: ethereum
network: classic
token: USC
spender: etcswap/router
```

## Key Tokens

| Token | Symbol | Address |
|-------|--------|---------|
| Wrapped ETC | WETC | `0x1953cab0E5bFa6D4a9BaD6E05fD46C1CC6527a5a` |
| Classic USD | USC | `0xDE093684c796204224BC081f937aa059D903c52a` |

## Connector Names

| Connector | Use Case |
|-----------|----------|
| `etcswap` | Swaps via Universal Router |
| `etcswap_lp` | V3 liquidity positions |

## Networks

| Network | Chain ID | Description |
|---------|----------|-------------|
| `classic` | 61 | Ethereum Classic mainnet |
| `mordor` | 63 | Mordor testnet |

## Cross-Chain Arbitrage

Ask Claude to help with arbitrage:

```
"Compare ETC prices on Coinbase and ETCswap"
"Is there an arbitrage opportunity between Coinbase ETC/USDC and ETCswap ETC/USC?"
```

USC is 1:1 with USDC through [Brale Platform](https://brale.xyz), enabling arbitrage strategies.

## Troubleshooting

### "Cannot reach Hummingbot API"

- Ensure API is running: `curl http://localhost:8000/`
- Check URL in `.env` file

### "Gateway not connected"

- Start Gateway: `pnpm start --passphrase=admin --dev`
- Check Gateway status via MCP: "Check Gateway status"

### "Wallet not found"

- Add wallet first: "Add my ETC wallet..."
- Use correct network (`classic`)

### "Insufficient allowance"

- Approve token first: "Approve USC for ETCswap"

### MCP Server Errors

- Check logs for detailed error messages
- Verify API credentials are correct
- Ensure all services are running

## Docker Deployment

For production, use Docker:

```json
{
  "mcpServers": {
    "hummingbot-mcp": {
      "type": "stdio",
      "command": "docker",
      "args": [
        "run", "--rm", "-i",
        "--network", "host",
        "--env-file", "/path/to/.env",
        "-v", "$HOME/.hummingbot_mcp:/root/.hummingbot_mcp",
        "hummingbot/hummingbot-mcp:latest"
      ]
    }
  }
}
```

## Resources

- [ETCswap Website](https://etcswap.org)
- [Brale Platform](https://brale.xyz) - USC/USDC bridge
- [MCP Documentation](https://modelcontextprotocol.io)
- [Gateway ETCswap Docs](../../hummingbot-gateway/docs/etcswap/)
