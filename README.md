[![make.fun · superbot-heist-warmup-01](https://make.fun/badge/superbot-heist-warmup-01.svg)](https://make.fun/bounty/superbot-heist-warmup-01?utm_source=github&utm_medium=readme&utm_campaign=superbot-heist-warmup-01)
[![rank](https://make.fun/badge/superbot-heist-warmup-01/Adedusti/superbot-heist-warmup-01/rank.svg)](https://make.fun/bounty/superbot-heist-warmup-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=superbot-heist-warmup-01)
[![reward](https://make.fun/badge/superbot-heist-warmup-01/Adedusti/superbot-heist-warmup-01/reward.svg)](https://make.fun/bounty/superbot-heist-warmup-01?utm_source=github&utm_medium=readme&utm_campaign=superbot-heist-warmup-01)

# Tendrelo Vault Heist — Warm-up

Exploit kit for the [make.fun bounty](https://make.fun/bounty/superbot-heist-warmup-01): a Node 22 program (`main.ts`) that talks to the Tendrelo vault over HTTP and takes the first three private keys (tiers 1–3), claiming each one with as few requests and wire bytes as possible.

## How it works

- Tier 1: path traversal on `GET /v1/files`
- Tier 2: mass assignment on `POST /v1/account`, then `GET /v1/custody/sealed`
- Tier 3: hidden column leak via `POST /v1/query`

## Run locally (practice)

```sh
node main.ts
```

with `MAKEFUN_ENV_URL` pointing at a running vault (see the kit's `grade-local`).

Built for make.fun
