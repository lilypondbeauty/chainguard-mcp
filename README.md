# ChainGuard MCP & x402 API

Autonomous **EVM Pre-Flight Transaction Simulator**, **ERC-20 Honeypot & Proxy Auditor**, **Contract Intelligence**, and **Multi-Horizon Crypto Volatility Oracle** over **Streamable HTTP MCP** and **x402** (`USDC` on Base).

- **Remote MCP Endpoint:** `https://api.trychartpulse.com/mcp`
- **API Docs / OpenAPI:** `https://api.trychartpulse.com/openapi.json`
- **ERC-8004 Identity (Base):** `agentId 1238533`
- **Official MCP Registry:** `com.trychartpulse.api/chainguard`

## Tools

| Tool | Price | Description |
|---|---|---|
| `evm_decode_calldata` | Free | Decode EVM calldata selectors, ABI arguments & approval risks |
| `evm_gas_prices` | Free | Live gas prices (gwei + USD) across 6 EVM chains |
| `evm_preflight_simulate` | `$0.005 USDC` | Pre-signing EVM tx simulation (`SAFE`/`WARN`/`BLOCK`, revert decode, gas USD, traps) |
| `evm_token_audit` | `$0.010 USDC` | ERC-20 honeypot, buy/sell tax, proxy & DEX liquidity audit |
| `evm_contract_intel` | `$0.015 USDC` | Proxy resolution (`EIP-1967`/`UUPS`/`ZeppelinOS`), owner/multisig & verification |
| `quant_volatility_forecast` | `$0.010 USDC` | Probabilistic volatility & `p05..p95` price quantiles (`1h..24h`, VaR/CVaR) |

## Quick Connect (`mcp.json`)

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
