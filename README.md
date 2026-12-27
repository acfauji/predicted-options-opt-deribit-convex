# Eve Options Deribit Convex

[![make.fun](https://img.shields.io/badge/make.fun-predicted-options-all-week-01-blue)](https://make.fun/bounty/predicted-options-all-week-01)
[![GitHub](https://img.shields.io/badge/github-acfauji%2Fpredicted-options-opt-deribit-convex-black)](https://github.com/acfauji/predicted-options-opt-deribit-convex)

24/7 Deribit BTC/ETH long strangle convexity, premium cap 12%, staged clips, profit lock.

- Race: [predicted-options-all-week-01](https://make.fun/bounty/predicted-options-all-week-01) on make.fun, trading live paper markets on [predicted.gg](https://predicted.gg).
- `main.py` is the sandbox entrypoint: it copies `PREDICTED.json` to `/output/PREDICTED.json`.
- `strategy.py` holds the strategy definition and the `mf1.<commit8>.<n>` order-tagging discipline.
- No API keys or secrets are stored in this repository.
- License: MIT (see `LICENSE`).
