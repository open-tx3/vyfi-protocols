# VyFi DEX

[VyFinance](https://vyfi.io/) is a Cardano-native DeFi platform offering an AMM-based decentralised exchange, liquid staking, and yield-bearing vaults. The DEX is the foundational product: users swap between ADA and Cardano-native tokens, and liquidity providers deposit token pairs into pools to earn a share of swap fees. VyFi runs its own batcher infrastructure — users submit order intents on-chain, and VyFi's batchers execute them in batches against the pool UTxOs.

This tx3 covers the **user-facing order submission and cancellation** surface of the DEX: swap and liquidity intents, sent to per-pool order addresses. Batcher-side execution (consuming orders, updating pool state, distributing results) is not in scope.

Assistants preparing these transactions follow the protocol's consumption skill, [`SKILL.md`](./SKILL.md).

> **Do not submit orders built from this version.** Tx3 writes each order's datum inline, and VyFi's order validators are Plutus V1 scripts, which the ledger cannot run against an input with an inline datum. A submitted order could never be filled or cancelled, so its funds would stay locked. VyFi's own orders carry a datum hash. Prepare these transactions only to inspect them.

## Overview

VyFi uses a two-step order model:

1. **User submits the order** — the user sends funds + an inline datum to a pool-specific order script address. No validators execute on submission.
2. **Batcher processes the order** — VyFi infrastructure consumes the order alongside the pool UTxO and distributes the results back to users.

Each pool has its own order address; the correct address must be passed dynamically per call via the `OrderScript` party. Pool addresses, token identifiers, and current ratios are queried from the VyFi public API.

Scope of this tx3:

- Implemented: swap (both directions), add liquidity, remove liquidity — all user-side order submission.
- Not implemented: batcher consumption of orders, pool-state updates.

## Transactions

| Transaction | Description |
|---|---|
| `swap_a_to_b` | Swap ADA for a token |
| `swap_b_to_a` | Swap a token for ADA |
| `add_liquidity` | Deposit ADA + tokens into a liquidity pool |
| `remove_liquidity` | Withdraw liquidity by sending LP tokens |

## Documented operation

`swap_a_to_b` is the protocol's documented operation. [`invoke-args/swap_a_to_b.json`](./invoke-args/swap_a_to_b.json) is the argument shape used on mainnet. Its values are a past order's, so bind current chain references at run time:

- the user's base address and its `user_creds` (payment key hash followed by stake key hash);
- the order address of a live ADA pool, from the pool list below;
- a wallet that holds `swap_amount + process_fee` plus the network fee, with enough left over for a valid change output (at least about 1 ADA).

Resolve it to inspect it; do not sign or submit it (see above).

## Deployment (mainnet profile)

The `mainnet` profile (`.env.mainnet`) binds VyFi's deployment. Assistants read these values here, since a consumer may not show the profile's bound values:

| Value | Mainnet | Use |
|---|---|---|
| `process_fee` | `1900000` lovelace | Added to every order for VyFi's batcher; bound by the profile. Every pool in the pool list carries the same `processFee`. |
| Return deposit | `2000000` lovelace | ADA the batcher pays back with each result, taken from the order. Observed in every fill sampled on 2026-12-03 (swaps both ways, add and remove liquidity). |
| `order_ada` | `3900000` lovelace | `process_fee` + return deposit: the ADA that VyFi's own token-side orders (`swap_b_to_a`, `remove_liquidity`) carry. |
| Pool list | `https://api.vyfi.io/lp?networkId=1` | One entry per pool: `pair`, `isLive`, `unitsPair` (`lovelace/<policy id><asset name>` for an ADA pool), `orderValidatorUtxoAddress` (the `OrderScript` party) and `lpPolicyId-assetId` (the LP token, `<policy id>-<asset name>`). |

Every order address in the pool list is an enterprise address of a Plutus V1 order validator (308 of the 313 are known on chain as `plutusV1`; the other 5 have not been seen on chain yet). `OrderScript` is not bound by the profile: pass the pool's order address on every call.

Only the `mainnet` profile is configured; no other profile binds these values.

## Important considerations

- **No script execution on submission.** Order submissions are plain payments with inline datums — no validators are invoked. No collateral is needed.
- **Pool-specific order address.** The `OrderScript` party must be set to the correct order address for each pool. Pool data is available from the VyFi API.
- **Process fee.** VyFi batchers charge a process fee (currently 1.9 ADA) included in each order.
- **User credentials format.** The `user_creds` parameter is a 56-byte value: payment credential (28 bytes) concatenated with staking credential (28 bytes).
- **Batcher-side not implemented.** This tx3 covers user-facing order submission only. Batcher operations (consuming orders, updating pool state) are out of scope.

## Caller preparation

### All transactions

| Parameter | Source |
|---|---|
| `user_creds: Bytes` | 56-byte hex value: payment credential (28 bytes) + staking credential (28 bytes). Constructed from the user's wallet address by extracting the raw credential hashes and concatenating them. |
| `OrderScript` party address | The correct **pool-specific** order address. Query the VyFi API (`/lp?networkId=1`) for pool data including the order address. |

### `swap_b_to_a` / `remove_liquidity`

| Parameter | Source |
|---|---|
| `order_ada: Int` | ADA amount to include in the order UTxO (min UTxO + process fee). Must account for the tokens being sent. |

### `add_liquidity`

| Parameter | Source |
|---|---|
| `desired_lp: Int` | Desired LP token amount. Calculated from the current pool ratio. |

### Pool data (query VyFi API before any transaction)

| Value | Source |
|---|---|
| Pool order address (for `OrderScript` party) | VyFi API `/lp?networkId=1` |
| Token policy ID and asset name | VyFi API |
| Current pool ratio (for swap amounts, LP tokens) | VyFi API |
| Process fee | VyFi API (currently 1.9 ADA) |

## References

- **Homepage / app:** [vyfi.io](https://vyfi.io/)
- **Pool data API:** [`/lp?networkId=1`](https://api.vyfi.io/lp?networkId=1)
