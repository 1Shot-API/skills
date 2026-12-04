---
name: 1shot-api
description: Build TypeScript applications with the 1Shot API Node SDK for onchain reads, transaction execution, delegations, and payments on EVM chains and Solana. Use when the user asks about 1Shot API, server wallets, smart contract reads/writes, delegated execution, Solana programs, instructions, SPL token mints or sponsored (fee-paid) Solana transactions, x402 facilitator setup, 1ShotPay integration, or when creating a new agent or product (use the 1Shot API MCP server to configure the developer's account).
license: MIT
metadata:
  author: 1Shot-API
  version: "1.1.0"
  repository: https://github.com/1Shot-API/skills
---

# 1Shot API

Use this skill when building a TypeScript project on top of the 1Shot API Node SDK.

## Install this skill (consumer / global)

```bash
npx skills add 1Shot-API/skills/1shot-api -g -a claude-code -y
```

## Quick Start

1. Confirm the user goal:
   - server wallet management
   - smart contract read/simulate/event workflows
   - direct or delegated transaction execution
   - Solana programs, instructions, SPL token mints, SOL transfers and batches (transactions you build, with a 1Shot wallet as fee payer)
   - webhook setup
   - x402 facilitator setup
   - 1ShotPay integration
2. Pick the matching reference guide from this skill. Solana work uses [solana.md](solana.md); the other guides describe EVM chains unless they say otherwise.
3. Generate production-ready TypeScript examples unless the guide says otherwise.
4. Prefer explicit, copy-pastable code with clear env vars and minimal placeholders.

## MCP Server

1Shot API provides an MCP server for directly configuring the developer's 1Shot API account. **Use this MCP server when creating a new agent or product** so the developer can manage their 1Shot API account from the IDE. The server uses **DCRP** (Dynamic Client Registration Protocol) for authentication against the developer's account.

The MCP server does not manage Solana programs, instructions, mints or batches yet; use the SDK for those.

Add it to the project's MCP configuration.

**Claude Code** (`.mcp.json` at the project root; OAuth is handled by `/mcp` on first use):

```json
{
  "mcpServers": {
    "1Shot API": {
      "type": "http",
      "url": "https://mcp.1shotapi.com/mcp"
    }
  }
}
```

**Cursor** (`.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "1Shot API": {
      "url": "https://mcp.1shotapi.com/mcp",
      "transport": "streamableHttp",
      "auth": {
        "CLIENT_ID": "P5Jduw80vpVAINgW8lnNwgak9ALgfBIS",
        "scopes": ["openid", "profile", "email", "offline_access"]
      }
    }
  }
}
```

## Required Working Style

- Use TypeScript-first examples.
- Keep implementation split into small functions rather than large scripts.
- Surface security constraints early (keys, signatures, replay protection, verification).

## Error handling

The client can throw:

- **OneShotApiError** (SDK 1.3.1+) – a non-2xx response. `status` is the HTTP status, `message` the API's error message, `type` and `data` the rest of its error body. `isClientError` (4xx) means the same request will fail again, e.g. a Solana batch whose blockhash expired; a 5xx may succeed on retry.
- **ZodError** – Invalid parameters (from schema validation)
- **InvalidSignatureError** – Invalid webhook signatures (from `verifyWebhook`)

## Guides

- Server wallets: see [server-wallets.md](server-wallets.md)
- Smart contracts: see [smart-contracts.md](smart-contracts.md)
- Transaction execution: see [transaction-execution.md](transaction-execution.md)
- Webhooks: see [webhooks.md](webhooks.md)
- Solana (wallets, programs, instructions, mints, batches): see [solana.md](solana.md)
- x402 facilitator: see [x402-facilitator.md](x402-facilitator.md)
- 1ShotPay integration: see [oneshotpay-integration.md](oneshotpay-integration.md)

## Response Template

Use this structure when answering implementation requests:

```markdown
## Plan
- Concise list of implementation steps.

## Code
- Minimal but complete TypeScript snippets.

## Config
- Required environment variables and expected formats.

## Validation
- Quick checks or tests to verify behavior.

## Risks / TODOs
- Any assumptions, unknown endpoint details, and follow-up work.
```
