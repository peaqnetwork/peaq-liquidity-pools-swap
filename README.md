# MachineX Swap (JavaScript / ethers.js)

Perform a **single-pool swap** on **MachineX (peaq EVM)** using the SwapRouter `exactInputSingle` flow in **JavaScript** with **ethers.js v6**.

This README includes:
- Pool discovery via Factory `getPool()`
- TickSpacing handling (required by router)
- Basic output estimate + slippage-based `amountOutMinimum`
- ERC-20 approval
- Executing the swap

> ⚠️ **Important**: The `slot0`-based estimate is a *rough* quote (does not account for price impact, fees, or tick crossings). For production quoting, use an official Quoter/SDK if available.

---

## Requirements

- Node.js 18+
- `ethers` v6
- An EVM private key funded with the input token (e.g., **WPEAQ**, USDC, USDT, etc.)
- Native **PEAQ** for gas

Install deps:

```bash
npm i ethers dotenv

Project Layout

swap-project/
  .env
  abis.js
  swap.js

Environment Variables

RPC_URL=https://peaq.api.onfinality.io/public
PRIVATE_KEY=0x...

SWAP_ROUTER=0x723eA41937d7C1F5a4C5ccFa5bfF82210de17C71
FACTORY=0x2646DCbE025D21A2925fdaCeB639e998E17d6060

TOKEN_IN=0x3cD66d2e1fac1751B0A20BeBF6cA4c9699Bb12d7   # WPEAQ
TOKEN_OUT=0x5c3126bfB9A68a7021d461230127470b3824886B # SLC
AMOUNT_IN=1

POOL_ADDRESS=   # optional, if you already know the pool
TICK_SPACING=   # optional, required with POOL_ADDRESS (int24)

SLIPPAGE_BPS=50   # 0.50% (optional if MIN_OUT is set)
MIN_OUT=          # optional, absolute minimum output (set 0 for testing only)

