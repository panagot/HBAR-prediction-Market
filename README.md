# HBAR Predict

**AI-powered Twitter prediction markets on Hedera.** Your Twitter = your wallet. Bet in HBAR with a tweet.

- **Bot:** @hbarpredictbot (coming soon)
- **Repo:** [github.com/panagot/HBAR-prediction-Market](https://github.com/panagot/HBAR-prediction-Market)
- **Thrive Hedera:** Applying for 100K HBAR (~$10K); see [PROPOSAL-DRAFT.md](PROPOSAL-DRAFT.md).

---

## How it works

1. **Tweet to create** – `@hbarpredictbot create "Will X happen by date?"` → market goes live on Twitter.
2. **Others bet** – Reply with `yes 1` or `no 2` (amount in HBAR). Every bet is a tweet → built-in virality.
3. **AI resolves** – Outcome at resolution time; optional manual review.
4. **Auto payout** – Winners get HBAR to their **Twitter-derived address** (no seed phrase; address from username).

Unique HBAR deposit address per Twitter handle; Hedera’s low fees make micro-bets and high volume viable.

---

## Repo contents

| Item | Description |
|------|-------------|
| [index.html](index.html) | Landing page (diagram, how it works). Deploy to Vercel. |
| [docs/architecture.md](docs/architecture.md) | Mermaid flow diagrams (high-level, sequence, wallet derivation). |
| [PROPOSAL-DRAFT.md](PROPOSAL-DRAFT.md) | Thrive Hedera application proposal (100K HBAR, milestones). |
| [Form-fill-Thrive-Hedera.md](Form-fill-Thrive-Hedera.md) | Copy-paste answers for Thrive project form. |

---

## Deploy: GitHub + Vercel

### 1. Create GitHub repo

- Repo: **https://github.com/panagot/HBAR-prediction-Market**

### 2. Push updates

From your machine:

```bash
cd path/to/HBARPREDICTBOT
git add .
git commit -m "Update docs"
git push origin main
```

### 3. Deploy on Vercel

- Go to [vercel.com](https://vercel.com) → **Add New** → **Project**.
- Import the **HBAR-prediction-Market** repo.
- **Root Directory:** leave default (repo root).
- **Build:** Vercel will detect a static site (no build step for plain HTML).
- Deploy. Your site will be at `https://hbarpredictbot-xxx.vercel.app` (or your custom domain).

Use the **Vercel URL** (or your custom domain) as the **Project Website URL** in the Thrive form. Use the **GitHub repo URL** as the **GitHub Repository URL**.

---

## Links for Thrive form

- **GitHub Repository URL:** `https://github.com/panagot/HBAR-prediction-Market`
- **Project Website URL:** Your Vercel URL (e.g. `https://hbar-prediction-market.vercel.app`) or custom domain
