---
name: sivan-bank-payouts-and-utilities
description: Verify Nigerian NUBAN bank accounts before NGN cashouts and coordinate Celo cNGN payout or Nigerian utility bill intents safely.
---

# Sivan Ai — Nigerian Bank Payouts & cNGN Utilities

Use this skill when a user wants to verify a Nigerian bank account, withdraw to a Nigerian bank account, or pay Nigerian utility bills with Celo `cNGN`.

## Mandatory Order of Operations
1. **Always resolve the bank account first (`sivan_resolve_bank_account`):**
   - Collect the 10-digit NUBAN `accountNumber` and `bankCode` (or bank slug).
   - Confirm the returned account holder name with the user before proceeding to any payout tool.
2. **Bank Payouts (`sivan_fiat_bank_cashout` / `sivan_cngn_payout_intent`):**
   - Requires per-user OAuth 2.1 authentication.
   - Only Nigerian NGN bank accounts are supported for local bank cashout — politely decline international bank wire/sort-code requests.
   - Never bypass external PIN confirmation on `https://app.sivantech.online`.
3. **Celo `cNGN` Utilities (`sivan_cngn_utility_intent`):**
   - Supports only `airtime`, `data`, `electricity`, and `cable` (1:1 NGN/cNGN parity on Celo Mainnet).
   - Airtime/Data minimum: `100 cNGN` (`0` fee). Electricity/Cable minimum: `1,000 cNGN` (`100 NGN` fee).
   - Remind the user that `"create"` creates the intent and `"confirm"` requires a broadcast Celo Mainnet `celoTxHash`.
