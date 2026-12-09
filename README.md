# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://zhulinsen.github.io/alphasift/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-09T15:36:53+00:00 · 132 saved runs

> For research only, not investment advice. Returns are close-to-close after a round-trip cost, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 | 8 | 0 | – | – | 0 | – | – |
| cn | 蓝筹收益质量 | 8 | 0 | – | – | 0 | – | – |
| cn | 资金热度 | 8 | 0 | – | – | 0 | – | – |
| cn | 双低选股 | 8 | 0 | – | – | 0 | – | – |
| cn | 低波质量 | 8 | 0 | – | – | 0 | – | – |
| cn | 趋势质量 | 8 | 0 | – | – | 0 | – | – |
| cn | 超跌反转 | 8 | 5 | +1.86% | 80% | 0 | – | – |
| cn | 稳健价值 | 8 | 0 | – | – | 0 | – | – |
| cn | 缩量回踩 | 8 | 0 | – | – | 0 | – | – |
| cn | 放量突破 | 8 | 0 | – | – | 0 | – | – |
| hk | 全球低估值 | 8 | 35 | +0.59% | 57% | 0 | – | – |
| in | 全球低估值 | 8 | 35 | -0.69% | 37% | 0 | – | – |
| jp | 全球低估值 | 8 | 35 | -1.52% | 29% | 0 | – | – |
| kr | 全球低估值 | 8 | 35 | +0.68% | 49% | 0 | – | – |
| tw | 全球低估值 | 8 | 35 | -4.56% | 20% | 0 | – | – |
| us | 全球低估值 | 6 | 0 | – | – | 0 | – | – |
| us | US Momentum Quality | 6 | 0 | – | – | 0 | – | – |

## Latest session

- **asia** finished 2026-12-09T15:32:28+00:00: 15/15 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
