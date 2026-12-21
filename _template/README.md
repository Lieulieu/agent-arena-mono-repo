# <Team name>

| | |
|---|---|
| Team id | `arena-xxxxxxxxxx` |
| Built with | MCP / Solana Agent Kit / SDK / Eliza / GOAT / Other |
| Demo | https://youtu.be/… |
| Contact | X @… |

## What the agent does
Two or three sentences: what it trades or watches, and why it asks LongToKit first.

## How it decides
- Where new tokens come from (Rug Radar, your own feed, …).
- Which LongToKit call it makes (`safe_swap_quote`, `check_token`, …).
- What it does on `SAFE`, `CAUTION` and `BLOCK`.

## Run it
```bash
npm install
cp agent.env.example agent.env   # set LONGTOKIT_CLIENT_ID and the agent wallet key
npm run agent
```

| Variable | Meaning |
|---|---|
| `LONGTOKIT_CLIENT_ID` | Your team id |
| `LONGTOKIT_TIER` | `testnet` or `solana-mainnet` |
| `SOLANA_AGENT_PRIVATE_KEY` | Agent wallet (low balance, never committed) |
| `MAX_USDC_PER_CALL` | Spending cap per call |

## What is new
What did you build that others did not? (strategy, signals, UI, risk handling)
