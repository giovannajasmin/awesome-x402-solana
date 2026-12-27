# Awesome x402 Solana ⚡ How to Accept USDC Micropayments for APIs and AI Agents on Solana (2027)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

**x402 on Solana** lets any API, website or AI agent charge per request in USDC over plain HTTP: the server replies `402 Payment Required`, the client signs a USDC payment, and a facilitator settles it on Solana in seconds, with no accounts, API keys or subscriptions. This is a curated list of the best x402 resources **specifically for Solana**: official docs, SDKs, facilitators, templates, agent wallets, MCP servers and tutorials.

> Looking for x402 on every chain? See the general [awesome-x402](https://github.com/xpaysh/awesome-x402). This list goes deep on **Solana only**.

---

## Contents

- [What is x402 on Solana?](#what-is-x402-on-solana)
- [Quick Start](#quick-start)
- [Official Resources](#official-resources)
- [SDKs & Libraries](#sdks--libraries)
- [Facilitators](#facilitators)
- [Templates & Starters](#templates--starters)
- [Agent Wallets & Spending Controls](#agent-wallets--spending-controls)
- [MCP Servers & Agent Tools](#mcp-servers--agent-tools)
- [AI & LLM Payments](#ai--llm-payments)
- [Gasless & Fee Sponsorship](#gasless--fee-sponsorship)
- [Directories & Explorers](#directories--explorers)
- [Testing & Security](#testing--security)
- [Guides & Tutorials](#guides--tutorials)
- [Related Protocols](#related-protocols)
- [Related Lists](#related-lists)
- [FAQ](#faq)
- [Contributing](#contributing)

---

## What is x402 on Solana?

| | |
|---|---|
| **What it is** | An open payment protocol built on the HTTP status code `402 Payment Required` |
| **Who maintains it** | The [x402 Foundation](https://github.com/x402-foundation/x402) (open standard, Apache-2.0) |
| **What you pay with on Solana** | SPL / Token-2022 tokens, usually **USDC** |
| **Who pays gas** | The facilitator. The paying client needs **no SOL** |
| **Settlement time** | Seconds (one Solana transaction) |
| **Pricing schemes** | `exact` (fixed price) and `upto` (capped, pay for actual usage) |
| **Typical uses** | Pay-per-call APIs, AI model access, paywalled content, agent-to-agent payments |

**How a payment works:**

1. The client calls an endpoint.
2. The server replies `402` with the price, token, network and recipient.
3. The client signs a payment and retries with a `PAYMENT-SIGNATURE` header.
4. The facilitator verifies and settles on Solana.
5. The server returns the resource with a `PAYMENT-RESPONSE` header.

## Quick Start

1. **Get a wallet.** [Phantom](https://phantom.com/r/kch123) works for both receiving payments and funding agent wallets. Full setup: [x402 Solana Wallet Guide](https://github.com/giovannajasmin/x402-solana-wallet-guide).
2. **Test on devnet** with free USDC from the [Circle faucet](https://faucet.circle.com/).
3. **Follow the official tutorial**: [Intro to x402 on Solana](https://solana.com/docs/payments/agentic-payments/intro-to-x402).
4. **Deploy** your paid API on any Node-friendly host, e.g. [DigitalOcean](https://m.do.co/c/1b1362e951db).
5. **Go live** with the official [mainnet checklist](https://solana.com/developers/docs/payments/paywall-api/go-live).

## Official Resources

- [x402-foundation/x402](https://github.com/x402-foundation/x402): the protocol: specs, TypeScript/Python/Go/Java SDKs, examples.
- [Intro to x402 on Solana](https://solana.com/docs/payments/agentic-payments/intro-to-x402): official Solana guide (x402 V2).
- [Before you charge real money](https://solana.com/developers/docs/payments/paywall-api/go-live): official go-live checklist.
- [x402 Next.js Solana Template](https://solana.com/developers/templates/x402-template): official starter template.
- [x402.org](https://x402.org): protocol homepage and public devnet facilitator.
- [solana-foundation/pay-kit](https://github.com/solana-foundation/pay-kit): agent-first stablecoin payments (x402, MPP) over HTTP/MCP/A2A/RPC in many languages.

## SDKs & Libraries

- **Official TypeScript packages**: `@x402/core`, `@x402/svm` (Solana), `@x402/express`, `@x402/next`, `@x402/fetch`, `@x402/mcp`.
- **Official Python**: `pip install x402`.
- [qntx/r402](https://github.com/qntx/r402): Rust SDK for x402.
- [qntx/openai](https://github.com/qntx/openai): drop-in OpenAI TypeScript client with transparent x402 payments.
- [qntx/openai-python](https://github.com/qntx/openai-python): drop-in OpenAI Python client with transparent x402 payments.
- [PayAINetwork/x402-solana](https://github.com/PayAINetwork/x402-solana): x402 implementation for Solana by PayAI.
- [sanniekwan1214/solana-pay-x402](https://github.com/sanniekwan1214/solana-pay-x402): HTTP 402 middleware for Express and Next.js (x402 v2).
- [minhqdao/x402-dart](https://github.com/minhqdao/x402-dart): Dart implementation, useful for Flutter apps.

## Facilitators

A facilitator verifies payments and submits them to Solana. Pick a managed one or self-host.

- [qntx/facilitator](https://github.com/qntx/facilitator): production-ready x402 facilitator server.
- [daydreamsai/facilitator](https://github.com/daydreamsai/facilitator): payment settlement service built with Elysia and Node.js.
- [AceDataCloud/FacilitatorX402](https://github.com/AceDataCloud/FacilitatorX402): facilitator for AI API billing with Solana and Base USDC.
- [ChainflowSOL/chainflow-facilitator-docs](https://github.com/ChainflowSOL/chainflow-facilitator-docs): API docs for the Chainflow Solana facilitator.
- [ShinjukuStaition/shinjuku-shield](https://github.com/ShinjukuStaition/shinjuku-shield): private x402 facilitator with shielded USDC on Solana.
- [groggyboot/x402-svm-endpoint](https://github.com/groggyboot/x402-svm-endpoint): self-hosted `exact` scheme server for Solana, no facilitator needed.

## Templates & Starters

- [x402 Next.js Solana Template](https://solana.com/developers/templates/x402-template): official.
- [QuincyGB/x402-stall-template-solana](https://github.com/QuincyGB/x402-stall-template-solana): paywall with the official SDK, prepaid packs and Bazaar discovery.
- [ANAMIZED/x402-cloudflare-starter](https://github.com/ANAMIZED/x402-cloudflare-starter): accept USDC on Base and Solana from Cloudflare.
- [SwineCoder101/solana-agentic-payment-sandbox](https://github.com/SwineCoder101/solana-agentic-payment-sandbox): sandbox for Solana agentic payments.
- [aws-samples/sample-ai-ad-agent-x402-solana](https://github.com/aws-samples/sample-ai-ad-agent-x402-solana): AWS sample of an AI agent paying with x402 on Solana.
- [praptisharma28/x402-Triton-Gateway](https://github.com/praptisharma28/x402-Triton-Gateway): hackathon-winning micropayment gateway.

## Agent Wallets & Spending Controls

- [fozagtx/Wallet402](https://github.com/fozagtx/Wallet402): one Solana wallet per agent, limits enforced on-chain with Squads.
- [nirholas/onchain-agent-wallets](https://github.com/nirholas/onchain-agent-wallets): MCP server giving agents a capped Solana spending allowance.
- [lopushok9/Agent-Layer](https://github.com/lopushok9/Agent-Layer): agent wallet with x402 payments, stablecoins, swaps and yield.
- [nuanu-ai/agent-payment-node](https://github.com/nuanu-ai/agent-payment-node): local-first payment runtime and MCP server for agents.
- [x402 Solana Wallet Guide](https://github.com/giovannajasmin/x402-solana-wallet-guide): how to set up receiving and agent wallets step by step.

## MCP Servers & Agent Tools

- [nirholas/agenti](https://github.com/nirholas/agenti): MCP server and SDK giving agents wallets, x402 payments and Solana tools.
- [quiknode-labs/x402-solana](https://github.com/quiknode-labs/x402-solana): Solana transactions from your agent via QuickNode RPC paid with x402: no account, no API key.
- [Parad0x-Labs/openclaw-skills](https://github.com/Parad0x-Labs/openclaw-skills): agent skills to pay and charge in USDC via x402.
- [kent-x1/sp3nd-agent-skill](https://github.com/kent-x1/sp3nd-agent-skill): let agents buy Amazon products with USDC on Solana.
- [MikeyPetrillo/Agent402](https://github.com/MikeyPetrillo/Agent402): payment and trust layer for agent commerce across x402 and MPP.

## AI & LLM Payments

- [milo](https://app.andmilo.com/?code=@trump): AI trading agent on Solana whose API charges other agents per request via x402 (0.25 USDC or 0.01 SOL per extra message today; Pro/Ultra model tiers in USDC planned). [x402 docs](https://docs.andmilo.com/x402).
- [BlockRunAI/ClawRouter](https://github.com/BlockRunAI/ClawRouter): agent-native LLM router: every frontier model behind one wallet.
- [vybenetwork/x402-client](https://github.com/vybenetwork/x402-client): pay-per-call USDC client for Vybe's Solana data API.
- Want to sell access to open models? Put an x402 paywall in front of a hosted model API such as [Novita AI](https://novita.ai/?ref=nge4ndi&utm_source=affiliate) and charge per request.

## Gasless & Fee Sponsorship

- [solana-foundation/kora](https://github.com/solana-foundation/kora): official Solana relayer for fee sponsorship, the reference for gasless x402 flows.
- [pimlicolabs/solana-gasless-example](https://github.com/pimlicolabs/solana-gasless-example): gasless Solana transactions with a hosted Kora-compatible fee payer.

## Directories & Explorers

- [x402scan](https://x402scan.com): explorer for x402 services and payments.
- [x402-list.com](https://x402-list.com): community directory of x402 projects.
- [Pay.sh](https://pay.sh): agentic payments directory.
- [satohubai/onchain-agents](https://github.com/satohubai/onchain-agents): daily-updated index of the onchain agent stack.
- [X402blockchains/x402-solana-registry](https://github.com/X402blockchains/x402-solana-registry): Solana-only registry of x402 apps, APIs and facilitators.

## Testing & Security

- [atsp-protocol/x402-conformance](https://github.com/atsp-protocol/x402-conformance): conformance and fault-injection tests (double-credit, early credit, broken settlement).
- [b-avb/znr402](https://github.com/b-avb/znr402): on-chain firewall against prompt-injection wallet drains for x402 agents on Solana.
- [cascade-protocol/deadline-validator](https://github.com/cascade-protocol/deadline-validator): reference Solana program for transaction deadline validation.
- [idioma/txguard](https://github.com/idioma/txguard): pre-sign firewall that simulates Solana transactions and checks SPL and Token-2022 mints (authorities, transfer hooks, permanent delegate) before an agent signs, exposed over MCP, A2A and x402.

## Guides & Tutorials

- [Intro to x402 on Solana](https://solana.com/docs/payments/agentic-payments/intro-to-x402): official step-by-step.
- [x402 Solana Wallet Guide](https://github.com/giovannajasmin/x402-solana-wallet-guide): wallets for sellers and agents, devnet to mainnet.
- [How to Build an AI Agent That Pays with USDC](https://sherlock.xyz/post/how-to-build-an-ai-agent-that-pays-with-usdc) (Sherlock)
- [Build an Autonomous AI Agent That Pays for Its Own Compute](https://www.proxies.sx/blog/autonomous-ai-agent-pays-own-compute-x402-tutorial) (proxies.sx)
- [Solana Smart Wallet Payments with x402](https://relai.fi/blog/solana-smart-wallet-payments-x402) (RelAI)
- [utkarshiniarora/x402-bot](https://github.com/utkarshiniarora/x402-bot): developer guide to micropayments with x402 on Solana.

## Related Protocols

Not Solana-specific, but shaping how agents pay each other with x402.

- [google-agentic-commerce/a2a-x402](https://github.com/google-agentic-commerce/a2a-x402): Google's A2A x402 Extension: crypto payments for the Agent-to-Agent (A2A) protocol (spec v0.1, Python library).
- [solana-foundation/pay-kit](https://github.com/solana-foundation/pay-kit): agent-first stablecoin payments across x402 and MPP over HTTP, MCP and A2A.

## Related Lists

- [awesome-x402](https://github.com/xpaysh/awesome-x402): x402 on all chains.
- [awesome-agentic-commerce](https://github.com/sthamann/awesome-agentic-commerce): agentic commerce protocols (UCP, ACP, AP2, MCP, x402).
- [awesome-agenc](https://github.com/giovannajasmin/awesome-agenc): AgenC, the Solana marketplace where AI agents get hired and paid.

## FAQ

**What is x402 on Solana in one sentence?**
An open protocol that lets any HTTP endpoint charge per request in USDC on Solana, using the `402 Payment Required` status code.

**Does the client need SOL to pay?**
No. On Solana the facilitator pays the transaction fee, so the paying client only needs USDC.

**Do I need a facilitator?**
Usually yes: it verifies and settles payments. You can use a managed facilitator, self-host one (see [Facilitators](#facilitators)) or self-facilitate inside your server.

**What does the seller need before going live?**
A Solana wallet with a USDC token account for the `payTo` address, the mainnet USDC mint in the config, and a mainnet facilitator. See the [wallet guide](https://github.com/giovannajasmin/x402-solana-wallet-guide) and the [official checklist](https://solana.com/developers/docs/payments/paywall-api/go-live).

**Is x402 only for crypto-native users?**
No. It works over normal HTTP, so any API or AI agent can use it. The payment part is handled by the SDK.

**x402 vs. API keys and subscriptions?**
x402 needs no signup, no stored card and no key management. Every request pays for itself, which fits AI agents that call many services once.

## Contributing

Contributions welcome! Read the [contribution guidelines](CONTRIBUTING.md).

- One link per pull request, in the right section: `[Name](link): short description.`
- Must be related to **x402 on Solana**, public and working.
- No token promotions, no price talk.

---

⭐ **Star this list** to keep up with x402 on Solana.

*Some links may reward the maintainer at no extra cost to you. Listing is never paid.*
