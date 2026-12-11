# BellAgent 🔔

**The bell rings. The agent is already working.**

BellAgent is an autonomous research agent for tokenized stocks on Base, built for
Stocks Maxxing Season (Agentic Stock Finance track).

Live: https://sdwous.github.io/bell-agent/

## What the agent does

Every research cycle, BellAgent runs a transparent four-phase loop:

1. **PLAN** — declares the cycle: universe, scoring model, decision rules.
2. **OBSERVE** — loads the tokenized-stock universe (NVDAc, MSFTc, TSLAc, COIN,
   AAPLc, AMZNc, METAc, GOOGLc) with 30-day reference series, source-labelled.
3. **SCORE** — computes a deterministic conviction score (0–100) per name from
   30-day momentum, daily volatility and drawdown from the 30-day high.
4. **DECIDE + PUBLISH** — allocates a $10,000 paper portfolio across
   ACCUMULATE names (per-name cap, cash buffer), and publishes a cited research
   memo. The memo can be timestamped by signing it with a Base wallet
   (`personal_sign`, no transaction, no custody).

**Autopilot mode** runs the whole cycle on its own every 20 seconds — the agent
works while NYSE is closed, because tokenized stocks on Base trade 24/7.
The header shows the live Base mainnet block number (public RPC) next to the
NYSE session status.

## Design principles

- **Paper-first, read-only.** No trading, no custody, no orders — the agent
  researches and recommends a simulated portfolio only. Safe for anyone,
  anywhere.
- **Deterministic.** Same inputs → same scores → same memo, every time.
  Every number in the memo cites the panel it came from.
- **Honest sourcing.** Reference prices come from the agent's deterministic
  model anchored to public market levels and are labelled as such in the UI.
- **Zero dependencies.** One static HTML file; runs anywhere.

## Run locally

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

## Architecture

```
index.html
├─ Universe + deterministic seeded series generator (30d per asset)
├─ Scoring engine: momentum / volatility / drawdown → conviction 0–100
├─ Decision engine: ACCUMULATE / WATCH / AVOID + capped paper allocation
├─ Memo publisher: cited memo + optional wallet signature (personal_sign)
├─ Autopilot scheduler (20s cycles) + decision log (plan→observe→score→decide)
└─ Live context: Base mainnet block via public RPC, NYSE session clock
```

Not financial advice. Research simulation only.
