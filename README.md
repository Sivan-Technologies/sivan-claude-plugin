# Sivan Ai — Claude Plugin & Remote MCP Connector

Connect Claude, Claude Desktop, and Claude Code to **Sivan Ai** (`https://api.sivantech.online/mcp`) for:
- **Live FX & Multi-Network Rates** (`NGN` and `GHS` across `base`, `arc`, `celo`, `solana`, `stellar`, `polygon`, `arbitrum`)
- **Uncommitted Payment Links** (`Celo`, `Stellar`)
- **Nigerian Bank Account Verification** (`NUBAN` lookup)
- **Milestone Service Agreements & Balances** (OAuth 2.1 + PKCE via `https://app.sivantech.online/oauth/authorize`, with external PIN confirmation)

## Install in Claude Code
```bash
claude mcp add sivan-ai --transport http https://api.sivantech.online/mcp
```

## Install in Claude.ai
1. Open **Claude.ai → Plugins → Add custom connector** (or **Add marketplace** once hosted on GitHub).
2. Enter `https://api.sivantech.online/mcp` and enable **Sign in when needed** for personal balances and Service Agreements.

## Links
- Website: https://www.sivantech.online/
- Docs: https://docs.sivantech.online
- Privacy Policy: https://www.sivantech.online/privacy
- Terms of Service: https://www.sivantech.online/terms
