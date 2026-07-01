# VyFi DEX

[VyFinance](https://vyfi.io/) is a Cardano-native DeFi platform offering an AMM-based decentralised exchange, liquid staking, and yield-bearing vaults. The DEX is the foundational product: users swap between ADA and Cardano-native tokens, and liquidity providers deposit token pairs into pools to earn a share of swap fees. VyFi runs its own batcher infrastructure — users submit order intents on-chain, and VyFi's batchers execute them in batches against the pool UTxOs.

This tx3 covers the **user-facing order submission and cancellation** surface of the DEX: swap and liquidity intents, sent to per-pool order addresses. Batcher-side execution (consuming orders, updating pool state, distributing results) is not in scope.

## Overview

VyFi uses a two-step order model:

1. **User submits the order** — the user sends funds + an inline datum to a pool-specific order script address. No validators execute on submission.
2. **Batcher processes the order** — VyFi infrastructure consumes the order alongside the pool UTxO and distributes the results back to users.

Each pool has its own order address; the correct address must be passed dynamically per call via the `OrderScript` party. Pool addresses, token identifiers, and current ratios are queried from the VyFi public API.

Scope of this tx3:

- Implemented: swap (both directions), add liquidity, remove liquidity (user-side order submission), and `cancel` — reclaiming a pending order, the one script-executing tx.
- Not implemented: batcher consumption of orders, pool-state updates.

## Transactions

| Transaction | Description |
|---|---|
| `swap_a_to_b` | Swap ADA for a token |
| `swap_b_to_a` | Swap a token for ADA |
| `add_liquidity` | Deposit ADA + tokens into a liquidity pool |
| `remove_liquidity` | Withdraw liquidity by sending LP tokens |
| `cancel` | Reclaim a pending order (spends it at the order validator) |

## Important considerations

- **No script execution on submission.** Order submissions are plain payments with inline datums — no validators are invoked, so no collateral is needed. The exception is `cancel`, which spends the order at the per-pool order validator (PlutusV1, attached inline since VyFi uses no reference scripts) with the `Cancel` redeemer `Constr(1, [])` — it does require collateral.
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
| `order_min_ada: Int` | Min-UTxO ADA buffer to hold in the order UTxO. The tx adds `process_fee` (env) on top, so the order ends up with `order_min_ada + process_fee` lovelace plus the tokens. Commonly `2_000_000` (→ 3.9 ADA order), but it is a frontend/wallet choice (1.05M–2.1M observed) — **not** the protocol's computed `min_utxo`, so the caller passes it. |

### `cancel`

| Parameter | Source |
|---|---|
| `order_utxo: UtxoRef` | The order to reclaim, at the pool's order address. |
| `order_script: Bytes` | The pool's order validator (PlutusV1), as **doubly-wrapped** CBOR — the bytes whose blake2b-224 (with the `0x01` tag) equal the order address' script hash (Koios `script_info.bytes` / the VyFi API; ADA/SNEK starts `590a8c…`). Attached inline since VyFi uses no reference scripts. |
| `since_slot` / `until_slot: Int` | Validity bounds (invalid_before / invalid_after). Set `since_slot` to the current tip and `until_slot` to `tip + ~10800` (~3h), as the real cancel tx does. Requires collateral and the owner's signature. |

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
