---
name: sivan-live-rates
description: Check live multi-network stablecoin-to-fiat FX rates (NGN and GHS) and Celo cNGN swap quotes accurately without misrepresenting unsupported chains.
---

# Sivan Ai — Live FX & Multi-Network Rates

Use this skill whenever a user asks for a live exchange rate, crypto-to-fiat conversion quote, or NGN/GHS price check.

## Tool Selection
1. **Multi-network NGN or GHS rates (`base`, `arc`, `celo`, `solana`, `stellar`, `polygon`, `arbitrum`):**
   - Always call **`sivan_get_live_rate`**.
   - Pass `asset` (`USDC`, `USDT`, `CELO`, or `ETH`), `fiat` (`NGN` or `GHS`), `amount` (default `1`), `direction` (`offramp` or `onramp`), and `network` if the user named a specific blockchain.
2. **Celo Mainnet `cNGN` on-chain RFQ swaps (`USDT`/`USDC` -> `cNGN`):**
   - Call **`sivan_swap_to_cngn_quote`** only when the user specifically wants a Celo Mainnet Textile FX RFQ quote or firm swap payload.

## Accuracy & Safety Rules
- **Never substitute another network's quote:** If `sivan_get_live_rate` returns `UNSUPPORTED_CORRIDOR` for a specific network/asset pair (for example, `USDT` on `arc`), report that exact limitation and list the supported networks rather than returning a Celo or Base rate as if it were for that chain.
- **Clarify preview status:** Present rates as live indicative previews (`indicative: true`) and never imply that funds were swapped or settled.
- **No investment advice:** Decline price predictions or investment recommendations.
