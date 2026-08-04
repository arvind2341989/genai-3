# Java Snippet Library

These fragments are reading exercises, not runnable examples. They intentionally omit package declarations, imports, build dependencies, credential configuration, concrete SDK versions, and bootstrapping.

| Fragment | Design question |
| --- | --- |
| [Gateway boundary](01-gateway-boundary.md) | How does domain code avoid provider coupling? |
| [Prompt assembly](02-prompt-assembly.md) | How are trusted instructions separated from user data? |
| [Typed output](03-typed-output.md) | How is model output mapped and validated? |
| [RAG contracts](04-rag-contracts.md) | How are evidence and access scope represented? |
| [Tool policy](05-tool-policy.md) | How does the application control actions? |
| [Resilience](06-resilience.md) | How are retries and fallbacks bounded? |
| [Evaluation](07-evaluation-harness.md) | How are deterministic checks separated from quality scoring? |

For every fragment, identify:

1. the trust boundary;
2. missing production details;
3. deterministic and probabilistic behavior;
4. failure outcomes;
5. useful tests.
