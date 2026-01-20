# Hummingbot MCP Server Development Instructions

Instructions for AI coding assistants working on Hummingbot MCP Server.

## Project Vision

Hummingbot MCP Server is an **MCP (Model Context Protocol) server** that enables Claude and Gemini CLI to interact with Hummingbot for automated cryptocurrency trading across multiple exchanges.

**Current Focus:** Supporting ETCswap connector for Ethereum Classic trading via Gateway.

**Architecture:**
```
Claude/Gemini CLI → MCP Server → Hummingbot API → Hummingbot Bots
                                        ↓
                                   Gateway → ETCswap DEX
```

## Tech Stack

**Framework & Runtime:**
- Python: 3.11+
- mcp[cli]: Model Context Protocol framework
- hummingbot-api-client: Hummingbot API client
- pydantic: Data validation
- aiohttp: Async HTTP client

**Development:**
- uv: Package manager (recommended)
- Docker: Production deployment
- Ruff: Linting (line-length: 140)

## Quick Start

```bash
# Clone and setup
git clone https://github.com/etcswap/hummingbot-mcp.git
cd hummingbot-mcp
git checkout etcswap

# Install with uv
uv sync

# Configure
cp .env.example .env
# Edit .env with API credentials

# Run
uv run main.py
```

> **Note:** This uses the ETCswap fork. Once merged upstream, use `https://github.com/hummingbot/mcp.git`.

## Core Architecture

### Project Structure

```
hummingbot-mcp/
├── main.py                    # Entry point
├── hummingbot_mcp/            # Main package
│   ├── server.py              # MCP server implementation
│   ├── hummingbot_client.py   # API client wrapper
│   ├── api_servers.py         # Multi-server management
│   ├── settings.py            # Configuration management
│   ├── exceptions.py          # Custom exceptions
│   ├── formatters/            # Output formatters
│   │   ├── base.py
│   │   ├── bots.py
│   │   ├── market_data.py
│   │   ├── portfolio.py
│   │   └── trading.py
│   └── tools/                 # MCP tools
│       ├── account.py         # Account management
│       ├── trading.py         # Order/position management
│       ├── portfolio.py       # Portfolio tools
│       ├── market_data.py     # Prices, orderbooks, candles
│       ├── history.py         # Trade history
│       ├── bot_management.py  # Bot deployment
│       ├── controllers.py     # Strategy controllers
│       ├── gateway.py         # Gateway management
│       ├── gateway_swap.py    # DEX swap tools
│       └── gateway_clmm.py    # V3 LP tools
├── config_examples/           # Claude Code configs
├── pyproject.toml             # Dependencies
├── .env.example               # Environment template
└── server.json                # Server configuration
```

### Key Files

| File | Purpose |
|------|---------|
| `hummingbot_mcp/server.py` | MCP server implementation |
| `hummingbot_mcp/tools/gateway_swap.py` | DEX swap tools |
| `hummingbot_mcp/tools/gateway_clmm.py` | V3 liquidity tools |
| `hummingbot_mcp/api_servers.py` | Multi-server management |

## MCP Tools

### Server Management
- `configure_api_servers` - Manage multiple API server connections

### Trading & Account
- Account setup and connector configuration
- Order placement and management
- Position management

### Portfolio
- Balances and distribution
- P&L tracking

### Market Data
- Prices, order books, candles
- Funding rates

### Gateway (DEX)
- `gateway_status` - Check Gateway status
- `gateway_balances` - Token balances
- `gateway_approve` - Token approvals
- `gateway_swap` - Execute swaps
- `gateway_clmm_*` - V3 LP operations

### Bot Management
- Bot deployment and control
- Controller configuration

## ETCswap Integration

### How ETCswap Works in MCP

ETCswap is accessed through Gateway tools. Users can use natural language to:

1. Check ETCswap status and balances
2. Execute swaps on ETCswap
3. Manage V3 liquidity positions
4. Approve tokens for trading

### Example Natural Language Commands

**Swaps:**
- "Swap 1 ETC for USC on ETCswap"
- "Get a quote for selling 5 ETC on ETCswap"
- "Check my ETC wallet balance"

**Liquidity:**
- "Add liquidity to the ETC-USC pool on ETCswap"
- "Show my ETCswap LP positions"
- "Collect fees from my ETCswap positions"
- "Remove liquidity from position 12345"

**Configuration:**
- "Start Gateway with passphrase admin"
- "Approve USC for ETCswap trading"
- "Add my ETC wallet to Gateway"

### Gateway Tool Parameters

For ETCswap operations, use:
- `chain`: `ethereum`
- `network`: `classic` (mainnet) or `mordor` (testnet)
- `connector`: `etcswap` (swaps) or `etcswap_lp` (liquidity)

### Key Tokens

| Token | Symbol | Address |
|-------|--------|---------|
| Wrapped ETC | WETC | `0x1953cab0E5bFa6D4a9BaD6E05fD46C1CC6527a5a` |
| Classic USD | USC | `0xDE093684c796204224BC081f937aa059D903c52a` |

## Configuration

### Environment Variables (.env)

```bash
HUMMINGBOT_API_URL=http://localhost:8000
HUMMINGBOT_USERNAME=admin
HUMMINGBOT_PASSWORD=admin
HUMMINGBOT_TIMEOUT=30.0
HUMMINGBOT_MAX_RETRIES=3
HUMMINGBOT_RETRY_DELAY=2.0
HUMMINGBOT_LOG_LEVEL=INFO
```

### Claude Code Configuration

Add to Claude Code settings:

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

### Docker Configuration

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

## Protected Files

Do not modify without explicit request:
- `hummingbot_mcp/server.py` - Core MCP server
- `hummingbot_mcp/settings.py` - Configuration management
- `main.py` - Entry point

## Coding Style

- Python 3.11+ type hints
- Async/await for API calls
- Ruff linting (line-length: 140)
- Pydantic for data validation

```bash
# Lint check
ruff check .

# Format
ruff format .
```

## Validation Requirements

**Before Any Commit:**
```bash
# Lint
ruff check .

# Test run
uv run main.py

# Test with Claude Code
# Add MCP server and test natural language commands
```

## Commit Format

```
<scope>: <description>

Co-Authored-By: Claude <noreply@anthropic.com>
```

**Scopes:**
- `feat:` - New features
- `fix:` - Bug fixes
- `tools:` - MCP tool changes
- `docs:` - Documentation

**Examples:**
```
feat: add ETCswap swap tool
tools: add ETC network to gateway tools
docs: add ETCswap usage examples
```

## Common Tasks

### Adding New MCP Tool

1. Create tool function in appropriate `tools/` module
2. Register with MCP server in `server.py`
3. Add formatter if needed in `formatters/`
4. Document tool parameters

### Adding Gateway Connector

1. Add connector to supported list in gateway tools
2. Update tool documentation
3. Test with natural language commands

## Ecosystem Context

This is part of the ETCswap/Hummingbot integration:

- **hummingbot-mcp** (THIS PROJECT): MCP server for AI assistants
- **hummingbot-api**: REST API (this connects to)
- **hummingbot-condor**: Telegram bot interface
- **hummingbot**: Python trading bot
- **hummingbot-gateway**: TypeScript DEX middleware (ETCswap connector)

**Related Repos:**
- `hummingbot-api` - REST API this MCP server connects to
- `hummingbot-gateway` - Gateway for DEX trading

**Branch:** This ETCswap integration is on the `etcswap` branch until merged upstream.

---

Last updated: 2025-01-20
