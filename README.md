# SOL Lowest Price in 24h — $57.40

[![make.fun](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)
[![rank](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/elpablo61/sol-lowest-price-prediction/rank.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)
[![reward](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/elpablo61/sol-lowest-price-prediction/reward.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)

One-line prediction for the [make.fun](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b) bounty
**"Prediction: Solana's Lowest Price in the Next 24 Hours"**.

## The call

> SOL bottoms at $57.40 in 24h — the round-number break opens a fast flush to the November shelf.

Live SOL at build time (CoinGecko, 8 Dec 2026 ~21:20 WIB): **$59.79** — already
below the $60 round number. With $60 support broken, the next shelf down is the
November low area, so the 24-hour low lands at **$57.40**.

## How it works

`main.ts` (Node 22, no network at runtime — the grader sandbox is offline) writes
the baked-in prediction line to `/output/entry.txt` (UTF-8, one line, 95 chars).

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
cat /tmp/out/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
