# 🦞 MawdBot — $MAWD Tokenized Pump.fun Agent

> **An autonomous Solana trading agent tokenized on pump.fun with buyback-and-burn mechanics, holder-gated access, and revenue sharing.**

---

## Token & Contract

| Field       | Value                                                                                                |
|-------------|------------------------------------------------------------------------------------------------------|
| **Token**   | `$MAWD`                                                                                             |
| **Mint**    | `5Bphs5Q6nbq1FRQ7sk3MUYNE8JHzoSKVyeZWYM94pump`                                                    |
| **Chain**   | Solana `mainnet-beta`                                                                                |
| **Pump.fun**| [pump.fun/coin/5Bphs5Q6nbq1FRQ7sk3MUYNE8JHzoSKVyeZWYM94pump](https://pump.fun/coin/5Bphs5Q6nbq1FRQ7sk3MUYNE8JHzoSKVyeZWYM94pump) |
| **Hub**     | [mawdbot.com](https://mawdbot.com) · [terminal.mawdbot.com](https://terminal.mawdbot.com) · [lobster.mawdbot.com](https://lobster.mawdbot.com) |

---

## What Is a Tokenized Agent on Pump.fun?

The **Tokenized Agent** is a setting available for tokens launched via the pump.fun token launcher smart contract and the pump decentralized exchange. It enables automated smart contracts to conduct **buybacks** of agent tokens using assets deposited to a unique **Agent Deposit Address**.

### How It Works

1. **Agent Token Creation** — A token is created on pump.fun with the Tokenized Agent setting enabled. A `skills.md` file (this skill) is uploaded to define the agent's capabilities.
2. **Agent Deposit Address** — Each tokenized agent gets a unique deposit address. Anyone can deposit **SOL, USDC, USDT, or USD1** to fund buyback-and-burn operations.
3. **Automated Buyback & Burn** — The Tokenized Agent Authority uses a configurable percentage of deposited assets to buy back agent tokens on an hourly basis. **All bought tokens are burned** (permanently removed from circulating supply).
4. **Creator Claims** — Any deposited assets not allocated to buyback-and-burn can be claimed by the token creator.
5. **On-chain Payment SDK** — The [`@pump-fun/agent-payments-sdk`](https://raw.githubusercontent.com/pump-fun/pump-fun-skills/refs/heads/main/tokenized-agents/SKILL.md) enables building payment transactions, verifying on-chain invoice payments, and integrating Solana wallet adapters for agent payment flows.

### Key Properties

- Buybacks occur **hourly** at a configurable percentage
- All buyback tokens are **burned** — removed from supply permanently
- The **Tokenized Agent Authority** is centrally controlled by the Pump Platform
- Agent Receipt Assets are limited to **SOL, USDC, USDT, and USD1**
- Non-Solana receipt assets are auto-converted to SOL via routing

> **⚠️ Disclaimer**: Agent Tokens do not represent equity, ownership, or investment interests in any entity. They do not confer governance rights, profit entitlements, or revenue sharing rights on the pump.fun platform itself. Purchasing or holding an Agent Token should not be undertaken with the expectation of profit. See the [full Tokenized Agent Disclaimer on pump.fun](https://pump.fun) for complete risk disclosures.

---

## Skill Overview

This skill teaches an AI coding assistant how to build and deploy the **MawdBot autonomous trading agent** — a system that combines:

- **OODA-loop trading** (Observe → Orient → Decide → Act) via Sentinel, Strategist, Executor, and Accountant modules
- **$MAWD token economics** — buyback-and-burn, revenue distribution, staking with lock multipliers
- **Holder-gated access** — 5-tier system (Observer → Holder → Staker → Lobster → ClawdGut) verified on-chain
- **Pump.fun Tokenized Agent payments** — via `@pump-fun/agent-payments-sdk` for invoice-based Solana payments
- **ClawVault memory** — full audit trail, crash recovery, and epistemological learning in Supabase

### Directory Structure

```
mawd-tokenized-agent/
├── SKILL.md              ← Main skill file (AI consumes this)
├── README.md             ← This file
└── references/
    ├── sentinel-spec.md  ← Event schemas, feed configs, reconnection logic
    ├── tokenomics-spec.md← Revenue formulas, distribution, burn mechanics
    ├── gating-spec.md    ← Tier verification, staking, NFT check flow
    └── supabase-schema.md← Complete database schema and migrations
```

---

## Example Prompt

Use this prompt to test the skill end-to-end:

> **Build a Next.js random number generator app that gates access behind a Solana payment.** Users connect their wallet and pay a small fee (e.g. 0.1 SOL), and once the payment is verified on the backend they can generate a random number between 0 and 1000. Use the skill at `https://raw.githubusercontent.com/pump-fun/pump-fun-skills/refs/heads/main/tokenized-agents/SKILL.md` to build the payment transaction, handle wallet signing, and verify the invoice server-side before granting access.

This prompt exercises:
- Wallet connection via `@solana/wallet-adapter`
- Payment instruction building via `PumpAgent.buildAcceptPaymentInstructions()`
- Server-side transaction serialization and client-side signing
- On-chain payment verification via `PumpAgent.validateInvoicePayment()`
- Gated feature delivery after successful verification

---

## Pump.fun Agent Payments SDK Reference

**Install:**
```bash
npm install @pump-fun/agent-payments-sdk@3.0.2 @solana/web3.js@^1.98.0
```

**Environment Variables:**
```env
SOLANA_RPC_URL=https://rpc.solanatracker.io/public
NEXT_PUBLIC_SOLANA_RPC_URL=https://rpc.solanatracker.io/public
AGENT_TOKEN_MINT_ADDRESS=5Bphs5Q6nbq1FRQ7sk3MUYNE8JHzoSKVyeZWYM94pump
CURRENCY_MINT=So11111111111111111111111111111111111111112
```

**End-to-End Flow:**
```
1. Agent decides on price → generates unique memo (number) → sets time window
2. Server: buildAcceptPaymentInstructions({...}) → returns TransactionInstruction[]
3. Server: builds full Transaction (blockhash + feePayer + instructions) → serializes as base64
4. Client: deserializes base64 → Transaction.from(Buffer.from(txBase64, "base64"))
5. Client: signTransaction(tx) — wallet prompts user to approve
6. Client: connection.sendRawTransaction(signedTx.serialize()) → confirmTransaction
7. Server: validateInvoicePayment({...}) → returns true/false (ALWAYS verify server-side)
8. Agent delivers the service (or asks user to retry)
```

**Full SDK Documentation:** [pump-fun-skills/tokenized-agents/SKILL.md](https://raw.githubusercontent.com/pump-fun/pump-fun-skills/refs/heads/main/tokenized-agents/SKILL.md)

---

## Links

- **Pump.fun Token Page**: [pump.fun/coin/5Bphs5Q6nbq1FRQ7sk3MUYNE8JHzoSKVyeZWYM94pump](https://pump.fun/coin/5Bphs5Q6nbq1FRQ7sk3MUYNE8JHzoSKVyeZWYM94pump)
- **Pump.fun Agent Payments SDK**: [GitHub](https://raw.githubusercontent.com/pump-fun/pump-fun-skills/refs/heads/main/tokenized-agents/SKILL.md)
- **Wallet Integration Guide**: [WALLET_INTEGRATION.md](https://raw.githubusercontent.com/pump-fun/pump-fun-skills/refs/heads/main/tokenized-agents/references/WALLET_INTEGRATION.md)
- **Scenarios & Troubleshooting**: [SCENARIOS.md](https://raw.githubusercontent.com/pump-fun/pump-fun-skills/refs/heads/main/tokenized-agents/references/SCENARIOS.md)
- **MawdBot Hub**: [mawdbot.com](https://mawdbot.com)

---

*Built by 8BIT Labs · Powered by $MAWD on Solana*
