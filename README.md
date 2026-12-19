# ChainGuard x402 — EVM Pre-Flight, Token Audit, Quant Risk & Deterministic Compute MCP

Connect any MCP client or autonomous agent (`Cursor`, `OpenClaw`, `ElizaOS`, `Coinbase AgentKit`, `FluxA`, and any Streamable HTTP MCP host) to **ChainGuard** via **Streamable HTTP MCP** or direct **x402** (`USDC` on Base — zero API keys, zero accounts).

## Endpoints & Discovery

- **MCP (Streamable HTTP JSON-RPC 2.0):** `https://api.trychartpulse.com/mcp`
- **ERC-8004 Agent Registration (Base `#1238533`):** `https://api.trychartpulse.com/.well-known/agent-registration.json`
- **x402 Manifest:** `https://api.trychartpulse.com/.well-known/x402.json`
- **LLMs Guide:** `https://api.trychartpulse.com/llms.txt`

## Tools Included (8 Tools: 2 Free + 6 x402 Pay-Per-Call)

| Tool | REST Endpoint | Cost | Description |
|---|---|---|---|
| `evm_decode_calldata` | `GET /v1/free/decode` | **FREE** | Decode raw EVM calldata selectors, arguments & unlimited approval flags |
| `evm_gas_prices` | `GET /v1/free/gas` | **FREE** | Live gas prices (gwei + USD transfer/swap fees) across 6 EVM chains |
| `evm_preflight_simulate` | `POST /v1/preflight` | `$0.005 USDC` | Pre-signing EVM tx simulation (`SAFE`/`WARN`/`BLOCK`, revert decode, gas USD, traps) |
| `evm_token_audit` | `GET /v1/token-audit` | `$0.010 USDC` | ERC-20 honeypot, tax, bytecode, proxy (EIP-1967/UUPS/ZeppelinOS) & DEX liquidity audit |
| `evm_contract_intel` | `GET /v1/contract-intel` | `$0.015 USDC` | Proxy resolution, owner/multisig check, Sourcify/Blockscout verification & centralization flags |
| `quant_volatility_forecast` | `GET /v1/quant-vol` | `$0.010 USDC` | Multi-horizon probabilistic volatility & `p05..p95` price quantiles (`1h..24h`, VaR/CVaR, regime) |
| `web_clean_extract` | `POST /v1/clean-extract` | `$0.005 USDC` | Anti-SSRF URL/HTML/JSON/CSV extractor returning clean Markdown, headings, parsed tables, links & SHA-256 |
| `python_sandbox_eval` | `POST /v1/sandbox-eval` | `$0.004 USDC` | Isolated Python 3 math & data sandbox (`math`, `statistics`, `Decimal`, `fractions`, `json`, `re`, `datetime`) with AST allowlist and strict CPU/RAM limits |

## Quick MCP Client Config (`mcp.json`)

```json
{
  "mcpServers": {
    "chainguard": {
      "type": "http",
      "url": "https://api.trychartpulse.com/mcp"
    }
  }
}
```
