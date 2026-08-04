# Architecture Decision Guide

| Question | If yes | If no |
| --- | --- | --- |
| Exact rules fully define answer? | Deterministic code | Consider model |
| Current approved knowledge required? | RAG/tool | Prompt/model knowledge may suffice only for low-risk generality |
| Exact identifier lookup? | SQL/keyword/tool | Vector search may help |
| Machine consumes result? | Structured output | Free text may be enough |
| Application action required? | Typed tool | Keep generation read-only |
| Steps known? | Workflow | Consider bounded agent |
| Consequential write? | Approval + idempotency | Normal validated execution |
| Insufficient evidence possible? | Typed abstention | Still test no-answer cases |

Always compare the proposed design with a simpler non-AI alternative.
