# Benchmark results

25 questions · generator = MODEL_STRONG (`claude-sonnet-5-5`) · judge = same model, judge cost excluded

prices (USD per 1M tokens in / out, as recorded per row): strong 2 / 10 · fast 0.1 / 0.5

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 26% | 0% | 2.08 | 1.0 | 1291 / 134 | 0.0039 | 0 |
| flat | 94% | 93% | 2.08 | 1.0 | 2538 / 88 | 0.0060 | 0 |
| agentic | 90% | 92% | 4.11 | 2.3 | 4722 / 111 | 0.0056 | 0 |
| wiki | 80% | 91% | 2.73 | 1.0 | 3234 / 78 | 0.0072 | 0 |
| graph | 74% | 72% | 2.36 | 1.0 | 3563 / 70 | 0.0078 | 0 |
| hybrid | 90% | 98% | 2.25 | 1.0 | 4213 / 82 | 0.0092 | 0 |

## Accuracy by question type

| type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|
| aggregation (n=2) | 0% | 75% | 100% | 100% | 50% | 75% |
| conflict (n=1) | 0% | 50% | 50% | 100% | 50% | 50% |
| cross_component (n=3) | 67% | 100% | 100% | 67% | 67% | 100% |
| multi_hop (n=4) | 25% | 88% | 100% | 75% | 50% | 88% |
| single_hop (n=13) | 19% | 100% | 85% | 77% | 85% | 92% |
| unanswerable (n=2) | 50% | 100% | 100% | 100% | 100% | 100% |

## One-off indexing cost

| index | LLM calls | tokens in / out | LLM time (s) | cost (USD) |
|---|---|---|---|---|
| wiki | 132 | 295030 / 52445 | 556.6 | 0.4332 |
| graph | 110 | 238963 / 64188 | 328.6 | 1.1198 |

## Per-question scores

| id | type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|---|
| q01 | single_hop | 0.0 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q02 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q03 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 0.5 |
| q04 | single_hop | 0.5 | 1.0 | 0.0 | 1.0 | 1.0 | 1.0 |
| q05 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q06 | multi_hop | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q07 | aggregation | 0.0 | 0.5 | 1.0 | 1.0 | 0.0 | 0.5 |
| q08 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q09 | cross_component | 1.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q10 | cross_component | 0.5 | 1.0 | 1.0 | 1.0 | 0.5 | 1.0 |
| q11 | conflict | 0.0 | 0.5 | 0.5 | 1.0 | 0.5 | 0.5 |
| q12 | single_hop | 0.0 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q13 | single_hop | 0.0 | 1.0 | 1.0 | 0.5 | 0.0 | 1.0 |
| q14 | cross_component | 0.5 | 1.0 | 1.0 | 1.0 | 0.5 | 1.0 |
| q15 | single_hop | 0.0 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q16 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 0.5 |
| q17 | multi_hop | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q18 | multi_hop | 0.0 | 0.5 | 1.0 | 1.0 | 0.0 | 0.5 |
| q19 | single_hop | 0.0 | 1.0 | 1.0 | 0.5 | 0.0 | 1.0 |
| q20 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q21 | aggregation | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q22 | single_hop | 0.0 | 1.0 | 0.0 | 0.5 | 1.0 | 1.0 |
| q23 | multi_hop | 0.0 | 1.0 | 1.0 | 1.0 | 0.0 | 1.0 |
| q24 | unanswerable | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q25 | unanswerable | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |

Prices come from PRICE_* in .env at run time (placeholders unless you set them); indexing cost is priced when the index is built. Latency = max(wall time, recorded LLM time): cache hits replay the original call latency.
