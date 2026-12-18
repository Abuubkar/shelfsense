---
status: accepted
date: 2026-12-19
---

# Query-parsing model: qwen3.5:2b-q4_K_M

The small model in query understanding (ADR 0014, step 3) is `qwen3.5:2b-q4_K_M` instead of `qwen2.5:3b-instruct`,
with thinking off (`think=False` on every model call) and the same prompt (`query/1`), schema and 2.5 s
`QUERY_TIMEOUT_S`. The rest of ADR 0014 (rules fast path, cache, degrade on any failure) is unchanged.

## Why

Measured on the reference Mac (M1 Pro, 16 GB), Ollama 0.40.6, under the production time limit:

| | qwen2.5:3b, dev | qwen3.5:2b, dev | qwen2.5:3b, test | qwen3.5:2b, test |
|---|---:|---:|---:|---:|
| Parse exact match (gate 0.75) | 0.762 | **0.875** | 0.650 | **0.800** |
| Parse slot F1 (gate 0.90) | 0.657 | **0.827** | 0.628 | **0.772** |
| Keyword F1 | 0.943 | 0.936 | 0.905 | 0.944 |
| Model-path p50 / p95 | 1.22 / 1.44 s | 1.36 / 1.54 s | 1.23 / 1.39 s | 1.36 / 1.50 s |
| Search nDCG@10 | 0.824 | 0.829 | 0.761 | 0.746 |
| Searches with no results | 3.8% | 2.5% | 2.5% | 2.5% |

- Better parses on both splits: on dev, 13 queries only it got right and 4 only the 3B did (McNemar p = 0.049).
  The gain is mostly materials ("wood bookcase", "glass coffee table": slot F1 0.32 → 0.89); it loses some colours
  and alpha sizes.
- About 0.1 s slower per model parse, well inside the 2.5 s limit; no parse degraded.
- Smaller: ~2.4 GB resident against ~2.3 GB for the 3B (`ollama ps` reports 1.6 GB; it under-counts this model).

## Considered options

- **Keep qwen2.5:3b-instruct**: worse on every parse metric on both splits.
- **qwen3.5:4b-q4_K_M**: timed out on every model parse under 2.5 s (slice 9 sweep).
- **qwen2.5:7b-instruct**: parses well only without the limit (41–45% of parses time out under it).

## Assumptions

- 80 dev and 40 test queries: the parse gain is consistent on both, but search nDCG moved by about 1.5 points either
  way (up on dev, down on test), which is within what 40 queries can resolve.
- The search-latency eval (`make eval-latency`, 1,000 searches) wasn't rerun; the model path should be ~0.1 s
  slower at p50, from the parse timings above.
- Slot F1 still misses its 0.90 gate, as before; prompt `query/2` (docs/backlog.md) is the next lever.

## Consequences

- `ollama pull qwen3.5:2b-q4_K_M` replaces `ollama pull qwen2.5:3b-instruct` in the setup steps.
- Cached parses are keyed by prompt version and model, so the switch starts with an empty parse cache.
- Switching back is a settings change (`QUERY_MODEL=qwen2.5:3b-instruct`).
