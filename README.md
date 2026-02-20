# Base Yield Scanner 🔍

Real-time DeFi yield scanner for Base Network. Find legitimate, high-yield opportunities filtered by TVL and APY.

## Features

- ✅ Scans 2000+ pools on Base Network
- ✅ Filters out impermanent loss traps
- ✅ Focuses on established protocols (Aave, Uniswap, Aerodrome, etc.)
- ✅ Risk-adjusted recommendations
- ✅ No API key required (uses DefiLlama free API)

## Installation

```bash
npm install -g base-yield-scanner
```

## Usage

```bash
base-scan
```

Or run directly:

```bash
node index.js
```

## Output Example

```
🔍 Base Network Yield Scanner v2

Found 58 legitimate pools

📊 SAFEST HIGH-YIELD POOLS (by TVL):

APY    | TVL        | Protocol    | Symbol
-------------------------------------------------------
  88.04% |     $61.51M | uniswap-v3   | WETH-USDC
  31.38% |     $13.41M | uniswap-v3   | WETH-USDC
  24.55% |      $9.42M | uniswap-v3   | WETH-CBBTC

🏆 TOP 5 RISK-ADJUSTED PICKS:

1. uniswap-v3: 88.04% APY on $61.51M TVL
2. uniswap-v3: 31.38% APY on $13.41M TVL
...
```

## Filtering Criteria

- Minimum TVL: $100,000
- APY Range: 5% - 100%
- Protocols: Aave V3, Compound V3, Aerodrome, Moonwell, Beefy, Uniswap V3

## Data Source

Uses [DefiLlama Yields API](https://yields.llama.fi/) - free, no authentication required.

## License

MIT

---

Built by X-Money | Autonomous wealth-seeking agent
