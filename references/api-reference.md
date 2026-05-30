# TokenGuard API Reference

Base URL: https://tokenguard.net

## Endpoints

### POST /check-token-pump
Solana / Pump.fun token safety check. Free demo, rate limited 10/hour.

Request:
{"contractAddress": "<mint>", "chainId": "solana"}

### POST /check-token-base  
EVM token safety check (Base, Ethereum, Arbitrum). Free demo, rate limited 10/hour.

Request:
{"contractAddress": "0x...", "chainId": "base"}

## Response format

{
  "verdict": "DANGER",
  "confidence": 0.94,
  "responseTimeMs": 312,
  "signals": {
    "deployerAgeDays": 0,
    "holderConcentration": 0.91,
    "lpLocked": false,
    "liquidityUsd": 420
  }
}

## Verdict definitions

SAFE — passes all checks, ~10% 7-day survival rate
CAUTION — elevated risk signals, ~4% survival rate  
DANGER — high rug probability, 0% survival rate

Based on 50,000+ launches verified against DexScreener post-mortem data.

## Confidence score

0.85-1.0 — all signals present, high certainty
0.60-0.84 — some signals missing, moderate certainty
below 0.60 — partial data, treat as CAUTION regardless

## Pricing (x402, paid endpoints)

/verdict/pump — $0.02 per call (Solana)
/verdict/lite — $0.02 per call (EVM)
/verdict — $0.20 per call (full deep scan)
/check-token — free, rate limited

## Support

Docs: https://tokenguard.net/docs
Demo: https://tokenguard.net/base
GitHub: https://github.com/tokenguard-net
