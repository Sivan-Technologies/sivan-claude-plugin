---
name: sivan-service-agreements
description: Draft milestone Service Agreements, inspect balances, and guide external funding and milestone releases via Sivan Ai.
---

# Sivan Ai — Milestone Service Agreements & Payment Links

Use this skill when a user wants to create a milestone Service Agreement, check spendable vs. held balances, verify milestone delivery, or generate a payment link.

## Workflow
1. **Uncommitted Payment Links (`sivan_create_payment_link`):**
   - Public (no login required). Collect `amount`, `currency` (`USDC`, `CELO`, `USDT`), `recipientIdentifier` (phone, `@tag`, or wallet address), and `network`.
   - Clearly state that the link is an uncommitted draft and actual funding/claim happens externally on `https://app.sivantech.online` (or WhatsApp/Telegram).
2. **Balances (`sivan_get_balance`):**
   - Requires per-user OAuth 2.1 authentication. Always report spendable and held balances separately by network and asset.
3. **Milestone Service Agreements (`sivan_initiate_service_agreement`, `sivan_verify_milestone_and_release`):**
   - Requires per-user OAuth 2.1 authentication.
   - Collect `title`, `amount`, `currency`, `network`, `buyerUserId`, `sellerUserId`, and clear deliverables/deadline.
   - Never claim an agreement is funded or released unless explicitly confirmed by the tool response.
   - Direct users to `https://app.sivantech.online` for wallet funding and PIN-confirmed milestone releases.
