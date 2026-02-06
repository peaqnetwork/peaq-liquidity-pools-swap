# MachineX Swap (JavaScript / ethers.js)

This guide shows how to perform a **single‑pool swap** on MachineX using the SwapRouter `exactInputSingle` flow **in JavaScript** with `ethers.js` v6. It includes pool discovery, slippage calculation, approval, and the swap call.

## Requirements

- Node.js 18+
- `ethers` v6
- An EVM private key with PEAQ/USDC/USDT/etc on peaq

Install:

```bash
npm i ethers dotenv
```

## Quick Start Layout

```
swap-project/
  .env
  abis.js
  swap.js
```

## Environment Variables

```bash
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
```

Notes:
- **PEAQ is native**, swaps use **WPEAQ**. If you want to swap "PEAQ", set `TOKEN_IN` to WPEAQ.
- If there is **no direct pool**, use a multi‑hop route or create the pool.
- SwapRouter expects **tickSpacing** (not fee tier). You must pass the pool's tickSpacing.

## Minimal ABIs

```js
export const ERC20_ABI = [
  "function decimals() view returns (uint8)",
  "function balanceOf(address) view returns (uint256)",
  "function allowance(address,address) view returns (uint256)",
  "function approve(address,uint256) returns (bool)",
];

export const FACTORY_ABI = [
  "function getPool(address,address,int24) view returns (address)",
];

export const POOL_ABI = [
  "function token0() view returns (address)",
  "function token1() view returns (address)",
  "function tickSpacing() view returns (int24)",
  "function liquidity() view returns (uint128)",
  "function slot0() view returns (uint160 sqrtPriceX96, int24 tick)",
];

export const ROUTER_ABI = [
  "function exactInputSingle((address tokenIn,address tokenOut,int24 tickSpacing,address recipient,uint256 deadline,uint256 amountIn,uint256 amountOutMinimum,uint160 limitSqrtPrice)) returns (uint256 amountOut)"
];
```

## Full JS Example (Single‑Pool Swap)

```js
import "dotenv/config";
import { ethers } from "ethers";
import { ERC20_ABI, FACTORY_ABI, POOL_ABI, ROUTER_ABI } from "./abis.js";

const {
  RPC_URL,
  PRIVATE_KEY,
  SWAP_ROUTER,
  FACTORY,
  TOKEN_IN,
  TOKEN_OUT,
  AMOUNT_IN,
  POOL_ADDRESS,
  TICK_SPACING,
  SLIPPAGE_BPS,
  MIN_OUT,
} = process.env;

const COMMON_TICK_SPACINGS = [10, 50, 100, 200];

const Q192 = 2n ** 192n;

function sortTokens(a, b) {
  return a.toLowerCase() < b.toLowerCase() ? [a, b, true] : [b, a, false];
}

function applySlippage(amountRaw, slippageBps) {
  if (slippageBps <= 0) return amountRaw;
  if (slippageBps >= 10000) return 0n;
  return (amountRaw * BigInt(10000 - slippageBps)) / 10000n;
}

function estimateOutRaw(amountInRaw, tokenInIsToken0, sqrtPriceX96) {
  const priceX192 = BigInt(sqrtPriceX96) * BigInt(sqrtPriceX96);
  if (tokenInIsToken0) {
    return (amountInRaw * priceX192) / Q192;
  }
  return (amountInRaw * Q192) / priceX192;
}

async function findPool(factory, tokenA, tokenB) {
  const [token0, token1] = sortTokens(tokenA, tokenB);
  for (const spacing of COMMON_TICK_SPACINGS) {
    const pool = await factory.getPool(token0, token1, spacing);
    if (pool !== ethers.ZeroAddress) {
      return { pool, tickSpacing: spacing };
    }
  }
  return { pool: ethers.ZeroAddress, tickSpacing: null };
}

async function main() {
  const provider = new ethers.JsonRpcProvider(RPC_URL);
  const wallet = new ethers.Wallet(PRIVATE_KEY, provider);

  const factory = new ethers.Contract(FACTORY, FACTORY_ABI, provider);
  const router = new ethers.Contract(SWAP_ROUTER, ROUTER_ABI, wallet);

  const tokenIn = new ethers.Contract(TOKEN_IN, ERC20_ABI, provider);
  const tokenOut = new ethers.Contract(TOKEN_OUT, ERC20_ABI, provider);

  const decimalsIn = await tokenIn.decimals();
  const decimalsOut = await tokenOut.decimals();
  const amountInRaw = ethers.parseUnits(AMOUNT_IN, decimalsIn);

  // Find pool + tickSpacing
  let pool = POOL_ADDRESS && POOL_ADDRESS.trim() !== "" ? POOL_ADDRESS.trim() : null;
  let tickSpacing = null;
  if (!pool) {
    const found = await findPool(factory, TOKEN_IN, TOKEN_OUT);
    pool = found.pool;
    tickSpacing = found.tickSpacing;
  } else {
    if (!TICK_SPACING || TICK_SPACING.trim() === "") {
      throw new Error("TICK_SPACING is required when POOL_ADDRESS is provided");
    }
    tickSpacing = Number(TICK_SPACING);
  }

  if (pool === ethers.ZeroAddress) {
    throw new Error("Pool not found for given tokens");
  }

  const poolContract = new ethers.Contract(pool, POOL_ABI, provider);
  const [token0, token1, poolTickSpacing, poolLiquidity] = await Promise.all([
    poolContract.token0(),
    poolContract.token1(),
    poolContract.tickSpacing(),
    poolContract.liquidity(),
  ]);

  if (poolLiquidity === 0n) {
    throw new Error("Pool has zero liquidity");
  }
  if (tickSpacing !== null && Number(poolTickSpacing) !== Number(tickSpacing)) {
    throw new Error("Tick spacing mismatch for the pool");
  }

  // Price from slot0
  const slot0 = await poolContract.slot0();
  const tokenInIsToken0 = TOKEN_IN.toLowerCase() === token0.toLowerCase();
  const estimatedOutRaw = estimateOutRaw(amountInRaw, tokenInIsToken0, slot0.sqrtPriceX96);

  let amountOutMinRaw;
  if (MIN_OUT && MIN_OUT.trim() !== "") {
    amountOutMinRaw = ethers.parseUnits(MIN_OUT, decimalsOut);
  } else {
    const slippage = Number(SLIPPAGE_BPS || "50");
    amountOutMinRaw = applySlippage(estimatedOutRaw, slippage);
  }

  // Approve if needed
  const allowance = await tokenIn.allowance(wallet.address, SWAP_ROUTER);
  if (allowance < amountInRaw) {
    const approveTx = await tokenIn.connect(wallet).approve(SWAP_ROUTER, ethers.MaxUint256);
    await approveTx.wait();
  }

  // Swap
  const params = {
    tokenIn: TOKEN_IN,
    tokenOut: TOKEN_OUT,
    tickSpacing: Number(poolTickSpacing), // int24
    recipient: wallet.address,
    deadline: Math.floor(Date.now() / 1000) + 20 * 60,
    amountIn: amountInRaw,
    amountOutMinimum: amountOutMinRaw,
    limitSqrtPrice: 0,
  };

  const tx = await router.exactInputSingle(params);
  const receipt = await tx.wait();
  console.log("Swap tx:", receipt.hash);
}

main().catch((err) => {
  console.error(err);
  process.exit(1);
});
```

## Run It

```bash
node swap.js
```

## Common Errors and Fixes

- **`pool not found`**: no pool for those tokens/tick spacing.
- **`Too little received`**: `amountOutMinimum` is too high. Increase slippage or set `MIN_OUT=0` for testing (unsafe in production).
- **`STF`**: transfer failed (insufficient balance or allowance).

## Debug Checklist (Practical)

- Confirm balances and allowances for `TOKEN_IN`.
- Confirm `TOKEN_IN`/`TOKEN_OUT` match `pool.token0()`/`pool.token1()`.
- Confirm `pool.tickSpacing()` matches the value passed to `exactInputSingle`.
- If swaps revert due to slippage, either:
  - increase `SLIPPAGE_BPS`, or
  - set `MIN_OUT=0` for a one‑off test.

## Example Addresses (peaq)

- SwapRouter: `0x723eA41937d7C1F5a4C5ccFa5bfF82210de17C71`
- Factory: `0x2646DCbE025D21A2925fdaCeB639e998E17d6060`
- WPEAQ: `0x3cD66d2e1fac1751B0A20BeBF6cA4c9699Bb12d7`
- SLC: `0x5c3126bfB9A68a7021d461230127470b3824886B`
- PEAQ/SLC pool: `0xd0b3fb450CcB8505CF154E5d1cBFD866e6ef04C1` (tickSpacing = 100)
