# RAG — Cheat Sheet

## Offline

Source approval → parse → clean → chunk → metadata → embed → index → verify.

## Online

Authenticate → authorize scope → rewrite/query → retrieve → rerank → threshold → assemble → generate → validate citations → respond/abstain.

## Diagnose

| Symptom | First check |
| --- | --- |
| Wrong answer | Was relevant evidence retrieved? |
| Invented citation | Evidence-ID validator |
| Old answer | Source and index versions |
| Cross-user content | Pre-retrieval permission filter |
| High latency | Trace retrieval, rerank, model separately |
| Always answers | Threshold and abstention cases |

## Metrics

Recall@k, precision@k, MRR/nDCG, citation correctness, groundedness, answer relevance, no-answer accuracy, permission correctness, freshness.
