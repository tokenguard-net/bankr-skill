---
name: tokenguard
description: Run a safety verdict on any EVM or Solana token contract before buying. Use this skill whenever the user asks to check, scan, or verify a token address, asks "is this a rug?", wants to know if a token is safe, or is about to buy a token and wants a safety check first. Covers Base, Ethereum, Arbitrum, and Solana (Pump.fun).
tags: [safety, token, base, solana, rugpull, defi, oracle]
version: 1
visibility: public
metadata:
  clawdbot:
    emoji: "🛡️"
    homepage: "https://tokenguard.net"
---

# TokenGuard — Token Safety Oracle

TokenGuard checks any token contract and returns a SAFE / CAUTION / DANGER verdict in under 500ms. It covers Base, Ethereum, Arbitrum, and Solana (Pump.fun).

Backed by 50,000+ post-mortem verified scans: DANGER tokens have a 0% 7-day survival rate. SAFE tokens survive at 10x the rate of average.

## When to use this skill

- User pastes a contract address and asks if it's safe
- User asks "is this a rug?" or "should I buy this?"
- User is about to execute a trade and wants a pre-check
- User asks about a Pump.fun token, Base token, or any EVM contract

## Choosing the right endpoint

| Chain | Token type | Endpoint | Cost |
|-------|-----------|----------|------|
| Solana | Pump.fun | `/verdict/pump` | $0.02 |
| Base / ETH / Arbitrum | Any EVM | `/verdict/lite` | $0.02 |
| Any chain | Full deep scan | `/verdict` | $0.20 |

**Default:** use `/verdict/lite` for EVM tokens and `/verdict/pump` for Solana. Only use `/verdict` if the user explicitly asks for a deep scan.

**Free demo (no payment):** use `/check-token` for EVM or `/check-token` with `chainId: "solana"` for Pump.fun. Use this for testing or when the user just wants a quick check without paying.

## How to call the oracle

### EVM tokens (Base, Ethereum, Arbitrum)
POST https://tokenguard.net/check-token-base
Content-Type: application/json
{
"contractAddress": "0x...",
"chainId": "base"
}

Accepted chainId values: "base", "ethereum", "arbitrum"

### Solana / Pump.fun tokens
POST https://tokenguard.net/check-token-pump
Content-Type: application/json
{
"contractAddress": "<mint_address>",
"chainId": "solana"
}

### Free demo endpoint (no payment required)
POST https://tokenguard.net/check-token
Content-Type: application/json
{
"contractAddress": "0x... or <mint>",
"chainId": "base"
}

Rate limited to 10/hour. Use for quick checks.

## Reading the response
{
"verdict": "DANGER",
"confidence": 0.94,
"responseTimeMs": 312,
"signals": {
"deployerAgeDays": 0,
"holderConcentration": 0.91,
"lpLocked": false,
"liquidityUsd": 420,
"bondingCurveReserveSol": 0.8
}
}

## How to present results to the user

Always lead with the verdict prominently. Include the key signals so the user understands why.

DANGER: 🚨 DANGER — Do not buy. Confidence: 94%
- Deployer wallet is 0 days old (fresh burner)
- Top holder controls 91% of supply
- LP is not locked
This token shows all the hallmarks of a rug pull.

CAUTION: ⚠️ CAUTION — Proceed carefully. Confidence: 71%
- Deployer is 3 days old (recent)
- Holder concentration: 34% (moderate)
- LP locked ✓
Not an obvious rug, but elevated risk. Small position only.

SAFE: ✅ SAFE — Looks clean. Confidence: 88%
- Deployer wallet is 47 days old
- Holder concentration: 8% (well distributed)
- LP locked ✓ — $42,000 liquidity
This token passes all safety checks.

## Decision rule

- DANGER → advise the user strongly against buying
- CAUTION → explain the risk factors, let the user decide
- SAFE → confirm and let the user proceed

For more details, see references/api-reference.md
