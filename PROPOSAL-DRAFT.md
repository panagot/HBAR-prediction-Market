# Thrive Hedera Program – Proposal Draft  
## HBAR Predict Bot / Hedera prediction markets

---

## Project name (candidate)

**HBAR Predict** — AI-powered Twitter prediction markets on Hedera. *(Recommended title.)*

- **Bot handle:** @hbarpredictbot (or similar)
- Alternatives: Hedera Predict, HBAR Predict Bot, Predict on Hedera

---

## How it works (GrokMarkets-style flow)

Mirrors [GrokMarkets](https://grokmarkets.com/) / [@solpredictbot](https://twitter.com/solpredictbot): all interaction via Twitter; unique deposit address per handle; bets are tweets.

1. **Tweet to create** – User tweets e.g. `@hbarpredictbot create "Will X happen by date?"` → market goes live, shared on Twitter.
2. **Others bet** – Users reply to the market tweet with `yes 1` or `no 2` (amount in HBAR) to place bets.
3. **AI resolves** – AI (e.g. Grok or similar) determines outcome at resolution time; optional manual review.
4. **Auto payout** – Winners receive HBAR to their Twitter-derived address; no extra wallet step.

**Virality:** Every bet is a tweet → followers see markets and action → join and share. Unique HBAR address is derived from Twitter username (no seed phrase); balance and deposit info visible on profile.

---

## One-liner

We are building prediction markets on Hedera: users create and settle markets via a Twitter bot, with AI-assisted resolution and payouts in HBAR. Low fees and predictable costs on Hedera make high-volume, small-stake markets viable.

---

## Funding request

- **Amount:** 100,000 HBAR (approximately $10,000 at current valuation)
- **Rationale:** We are not requesting the program maximum (500,000 HBAR). This amount supports TestNet → MainNet deployment, infrastructure, and delivery of the four program milestones.

---

## Milestone alignment (Thrive Hedera LAUNCH)

| Milestone | % | HBAR | Our focus |
|-----------|---|------|-----------|
| Project acceptance | 10% | 10,000 | Application approved |
| M1 – TestNet deployment | 10% | 10,000 | Bot + backend live on Hedera TestNet; core flows working |
| M2 – MainNet launch | 20% | 20,000 | MainNet deployment; public users can create/bet/resolve |
| M3 – Sustained traction | 30% | 30,000 | Hit one of: $40K+ TVL, 400+ MAU, or 50K+ monthly tx |
| M4 – Token launch / adoption | 30% | 30,000 | Token or significant traction metrics; public reporting |

---

## What we’re building

- **Your Twitter = your wallet** – Every user gets a **unique HBAR deposit address derived from their Twitter username**. No seed phrases, no separate wallet app; the address is tied to their profile and shown on their bot profile.
- **Twitter-native prediction markets** – Create markets, place bets in HBAR with a tweet, resolve outcomes via a bot (e.g. @hbarpredictbot).
- **Built-in virality** – Because every bet is a tweet, markets and action are visible to followers; others see, join, and share. Betting with HBAR via tweets drives organic reach and growth.
- **HBAR settlement** – Users fund via their unique address; escrow and payouts in HBAR (and optionally HTS partner tokens later).
- **AI-assisted resolution** – Use of AI (e.g. Grok API or similar) to propose outcomes; validation and manual review where needed.
- **Hedera integration** – CryptoTransfer for payouts; HTS if we add token support; low, predictable fees for high transaction volume.

---

## Why Hedera

- **Low, predictable fees** – USD-pegged pricing; CryptoTransfer ~$0.0001. Ideal for many small prediction-market transactions.
- **Native token (HBAR)** – Simple UX: deposit HBAR, bet HBAR, get paid in HBAR.
- **HTS** – Optional path for partner tokens or market-specific tokens later.
- **Stable cost structure** – Easier to plan runway and unit economics for a high-tx product.

---

## Use of funds (100K HBAR / ~$10K)

- **Infrastructure & tooling** – Backend, Hedera SDK integration, monitoring, TestNet and MainNet deployment.
- **Twitter bot** – Development and ops for bot commands, rate limits, and user flows.
- **AI resolution** – API costs and tooling for resolution and review workflows.
- **Transaction fees & buffer** – Hedera tx fees and contingency.
- **Light marketing / bounties** – Early creators and testers to reach M3 (400 MAU or 50K tx or $40K TVL).

---

## Next steps

- [ ] Finalize project name and Twitter handle
- [ ] Flesh out technical architecture (backend, Hedera flows, bot API)
- [ ] Map exact M1–M4 deliverables to program requirements
- [ ] Draft full application answers for Thrive portal
- [ ] Prepare demo video and docs for TestNet (M1)

---

*Draft for Thrive Hedera LAUNCH application. Update as the proposal evolves.*
