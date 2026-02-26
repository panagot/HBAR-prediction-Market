# HBAR Predict – How it works

## High-level flow

```mermaid
flowchart LR
  subgraph Twitter["Twitter"]
    U1[User A]
    U2[User B]
  end
  subgraph Bot["@hbarpredictbot"]
    B[Bot / API]
  end
  subgraph Backend["Backend"]
    S[Server]
    DB[(Markets & Balances)]
  end
  subgraph Hedera["Hedera"]
    HTS[CryptoTransfer / HTS]
    ADDR[Unique address per Twitter handle]
  end

  U1 -->|"create \"Will X happen?\""| B
  B --> S
  S --> DB
  S -->|"record market"| HTS
  U2 -->|"reply: yes 2"| B
  B --> S
  S -->|"escrow / payout"| HTS
  U1 -.->|"deposit HBAR"| ADDR
  ADDR -.->|"credit balance"| S
```

## End-to-end (4 steps)

```mermaid
sequenceDiagram
  participant U as User (Twitter)
  participant Bot as @hbarpredictbot
  participant Backend as Backend
  participant H as Hedera

  Note over U,H: 1. Create market
  U->>Bot: create "Will X happen by date?"
  Bot->>Backend: New market
  Backend->>Backend: Store market
  Backend-->>U: Market live (tweet)

  Note over U,H: 2. Others bet (replies = tweets → virality)
  U->>Bot: reply "yes 1" or "no 2"
  Bot->>Backend: Place bet
  Backend->>H: Escrow HBAR
  Backend-->>U: Bet confirmed

  Note over U,H: 3. AI resolves
  Backend->>Backend: AI resolution (+ optional review)
  Backend->>Backend: Outcome final

  Note over U,H: 4. Auto payout
  Backend->>H: CryptoTransfer to winner
  H-->>U: HBAR in Twitter-derived address
```

## Your Twitter = your wallet

```mermaid
flowchart LR
  subgraph Identity["Twitter identity"]
    HANDLE["@username"]
  end
  subgraph Derivation["Deterministic derivation"]
    DERIVE["Address derived from handle"]
  end
  subgraph Hedera2["Hedera"]
    ADDR2["Unique HBAR deposit address"]
  end

  HANDLE --> DERIVE
  DERIVE --> ADDR2
  ADDR2 -->|"User deposits HBAR"| BAL["Balance credited to user"]
  BAL -->|"Bet / withdraw"| ADDR2
```

- **No seed phrase** – Address is derived from the user’s Twitter username.
- **One address per handle** – Shown on the user’s bot profile; they deposit HBAR to fund their balance.
- **Bets and payouts** – All in HBAR via this address; Hedera’s low fees keep micro-bets viable.
