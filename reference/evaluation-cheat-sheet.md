# Evaluation — Cheat Sheet

## Dataset composition

Normal + boundary + ambiguous + no-answer + adversarial + sensitive + multilingual + long-input + tool-failure cases.

## Measurement layers

1. deterministic contract checks;
2. retrieval metrics;
3. generation quality rubric;
4. safety/adversarial outcomes;
5. latency/reliability/cost;
6. real user outcomes.

## Release comparison

Change one controlled variable when possible. Record prompt/model/index/schema/policy versions. Compare per case and per tag. Block release on hard safety or permission failures even if the average improves.
