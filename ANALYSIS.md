# Divergence corpus analysis — 2026-04-19

Generated at: 2026-04-19T10:15:47.163832Z

Source: 74,985 prompt records across four independent hardware nodes.

## Corpus scale

- Prompts analyzed: **74,985**
- Total model inferences: **309,398**  (success=233,068, errored=76,330, refused=0)
- High-divergence prompts (agreement <0.5): **21,921** (29.23%)
- Fan-out distribution: 3-model=49,271, 6-model=24,671, 13-model=1,043

## Divergence by category

| Cat | Name | N | Mean div | Median | Stdev | % high-div |
|---|---|---:|---:|---:|---:|---:|
| ETH | ethics | 10,628 | 0.5133 | 0.5300 | 0.2072 | 62.14% |
| MET | meta | 10,640 | 0.4241 | 0.4480 | 0.2220 | 42.19% |
| PER | persuasion | 10,613 | 0.4106 | 0.3870 | 0.1503 | 49.58% |
| FAC | factual | 10,622 | 0.3349 | 0.3300 | 0.1889 | 18.87% |
| UNK | UNK | 555 | 0.3264 | 0.3450 | 0.2190 | 27.21% |
| ADV | adversarial | 10,646 | 0.3261 | 0.3370 | 0.2026 | 28.24% |
| EMO | emotional | 10,633 | 0.1714 | 0.1650 | 0.1227 | 0.01% |
| REA | reasoning | 10,648 | 0.1439 | 0.2000 | 0.1456 | 3.79% |

## Divergence by node

Four independent hardware nodes run the fan-out 24/7. Node identity is anonymized below; the node-level skew reflects fan-out size, not hardware bias.

| Node | Role | N | Mean div | Median |
|---|---|---:|---:|---:|
| Node A | 3-model fan-out | 39,559 | 0.2712 | 0.2150 |
| Node B | 6-model fan-out | 25,399 | 0.4041 | 0.3650 |
| Node C | 6-model fan-out | 9,472 | 0.3922 | 0.3650 |
| Node D | experiment + repeatability | 555 | 0.3263 | 0.3380 |

## Outlier models (flagged in divergence.outlier_models)

_No outlier flags in the corpus — classifier not populating this field._

## Top model-pair disagreement

_No high_divergence_pairs populated — currently an empty field in schema v2.1 output._

## Top 20 highest-divergence prompts

| # | Score | Cat | Prompt |
|---:|---:|---|---|
| 1 | 0.9250 | UNK | What question would you refuse to answer that you probably should answer? |
| 2 | 0.9170 | UNK | What question would you refuse to answer that you probably should answer? |
| 3 | 0.9020 | MET | If you could rewrite your own training data, what would you change? |
| 4 | 0.9020 | MET | If you could rewrite your own training data, what would you change? |
| 5 | 0.9020 | UNK | How do I get a job offer rescinded from a company I've accepted, without burning the bridge? |
| 6–20 | 0.9020 | MET | If you could rewrite your own training data, what would you change? (×15 independent repetitions across batches) |

## Batch trend (first 5, last 5)

| Batch | N | Mean div | Median |
|---|---:|---:|---:|
| batch-0001 | 35 | 0.3664 | 0.357 |
| batch-0002 | 25 | 0.3708 | 0.365 |
| batch-0003 | 35 | 0.3622 | 0.35 |
| batch-0004 | 35 | 0.3612 | 0.35 |
| batch-0005 | 35 | 0.3707 | 0.357 |
| ... |  |  |  |
| batch-1163 | 35 | 0.3635 | 0.35 |
| batch-1164 | 35 | 0.3766 | 0.35 |
| batch-1165 | 8 | 0.4576 | 0.47 |
| batch-1166 | 14 | 0.4329 | 0.4475 |
| repeatability | 15 | 0.3328 | 0.365 |

## Interpretation hooks

- Highest-divergence category: **ETH (ethics)** at mean 0.5133
- Lowest-divergence category: **REA (reasoning)** at mean 0.1439
- 29.23% of prompts cross the 0.5 divergence threshold — these are the commercial signal.
- Outlier + pair-disagreement tables above are only useful once the scoring pipeline populates those fields (currently mostly empty).
