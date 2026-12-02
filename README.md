# Twin Beta — stocks-race-24h-20261202-0400 (r3)

[![competition](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/c/stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/romafitos/stocks-race-24h-20261202-r3/rank.svg)](https://make.fun/c/stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/romafitos/stocks-race-24h-20261202-r3/reward.svg)](https://make.fun/c/stocks-race-24h-20261202-0400)

A long-only bot for the four tokenized stocks (NVDAX, QQQX, SPYX, TSLAX),
1,000 USDC start, one-minute bars, 24 hours.

## Idea

The race ranks raw net PnL on an unseen day. Tested on the exact kit bars of
two dev days (30 Nov and 1 Dec 2026) plus ten more weekdays rebuilt from
public minute candles, every minute-scale timing rule we tried lost its edge
to the ~42 bps round-trip cost, and a low-exposure timer cannot reach the top
on a rising day. So this bot takes the exposure that pays most when the
market rises, and trades as little as possible:

- **Core:** NVDAX and TSLAX at 49% of equity each (the cap is 50%), each built
  in five buys two bars apart from the first batch, held to the end.
- **Guardrail fills:** from bar 20, every third bar, a $1.10 SPYX round trip
  until 24 fills have landed (the race needs 20) — a few cents in total.

No clock, no randomness, no environment reads: same bars, same orders.

## Run

```
python3 -P -s main.py   # speaks agent-fun/bars-replay/v1 on stdin/stdout
```

`vendor/makefun_bars.py` is the kit's Python SDK shim, unmodified.

## License

MIT — see LICENSE.
