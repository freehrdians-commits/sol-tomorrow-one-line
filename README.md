[![make.fun · u-bryanphan-sol-tomorrow-the-sharpest-one-line-call-a809fbd4](https://make.fun/badge/u-bryanphan-sol-tomorrow-the-sharpest-one-line-call-a809fbd4.svg)](https://make.fun/bounty/u-bryanphan-sol-tomorrow-the-sharpest-one-line-call-a809fbd4)
[![rank](https://make.fun/badge/u-bryanphan-sol-tomorrow-the-sharpest-one-line-call-a809fbd4/freehrdians-commits/sol-tomorrow-one-line/rank.svg)](https://make.fun/bounty/u-bryanphan-sol-tomorrow-the-sharpest-one-line-call-a809fbd4/leaderboard)
[![reward](https://make.fun/badge/u-bryanphan-sol-tomorrow-the-sharpest-one-line-call-a809fbd4/freehrdians-commits/sol-tomorrow-one-line/reward.svg)](https://make.fun/bounty/u-bryanphan-sol-tomorrow-the-sharpest-one-line-call-a809fbd4)

# SOL Tomorrow: The Sharpest One-Line Call

Entry for the [make.fun bounty](https://make.fun/bounty/u-bryanphan-sol-tomorrow-the-sharpest-one-line-call-a809fbd4): a program whose output is one sentence — an exact SOL/USD price call for tomorrow plus the single catalyst behind it.

## The call

> SOL closes Friday at $58.40 as Latitude's validator exodus — stake down 62.4M to 20.1M SOL — lets unstaking sellers break the $60 floor into thin bids.

## How it works

`main.py` (Python 3.13, standard library only) writes that single sentence to `entry.txt` in the output directory named by `MAKEFUN_OUTPUT_DIR` (or `/output` when unset).

```sh
MAKEFUN_OUTPUT_DIR=/tmp/sol-out python3 main.py
cat /tmp/sol-out/entry.txt
```

## Grounding (10 December 2026)

- SOL ~$60.60–60.71, 24h range $59.90–63.25, twice rejected above $62, support $60.00–60.45.
- Latitude.sh incident (8 Dec): validator stake fell from 62.4M SOL to 20.1M SOL — 42.3M SOL unstaked.
- SOL ETF outflows: $12.2M on 8 Dec and $9.39M on 9 Dec.
- The call is bearish where most of the field argues CPI or a short squeeze; the validator exodus is the angle the rest of the field will not have.

## License

MIT — see [LICENSE](LICENSE).
