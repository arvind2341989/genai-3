# Trainer Answer Keys

Accept equivalent answers that demonstrate the required reasoning.

## Diagnostic

1 B, 2 C, 3 C, 4 A, 5 B, 6 A, 7 B, 8 B, 9 A, 10 B.

11. Authentication establishes identity; authorization decides permitted actions/resources.
12. Examples: timeout, connection reset, provider 5xx, rate limit when policy permits retry.
13. It may be malformed, malicious, private, or outside the user’s authority.
14. High-level policy depends on an abstraction; provider details implement it.
15. Clear category/context and an actionable next step, without exposing secrets.

## Module 01

1. Model generation is probabilistic and may vary or be unsupported.
2. Exact calculation, database lookup, access decision, or validation.
3. Training learns parameters; inference uses the trained model.
4. It ties output to approved evidence.
5. Independent validation, evidence, restricted authority, and human approval.

## Module 02

1. Decoupling, testability, provider replacement, and clean domain boundaries.
2. Invalid content, refusal, hallucination, policy failure, missing evidence.
3. In deterministic application code.
4. Similarity is fallible and not exact key matching.
5. Prompt assembly, authorization, schema validation, evidence-ID checks, retry mapping.

## Module 03

1. Incremental selection from probabilities over possible next tokens.
2. Token boundaries are model-specific and can be subwords/punctuation.
3. No; it computes contextual relationships.
4. Irrelevance, distraction, conflicts, cost, or truncation.
5. Instructions, user input, history, evidence, tools/results, output.

## Module 04

1. They separate sections but cannot enforce authorization or control.
2. When the task is ambiguous and representative examples clarify it.
3. Explicit output, constraints, cases, and measurable rubric.
4. Reproducibility, telemetry, rollback, and regression comparison.
5. Prompt engineering writes instructions; context engineering selects and structures runtime information.

## Module 05

1. Prevent provider coupling and leakage into domain logic.
2. Authentication, invalid input, contract/business failure, policy rejection.
3. It leaks through source/history and cannot be safely rotated.
4. Transport success means the call completed; business success means usable validated output.
5. Correlation ID, prompt/model version, latency, tokens, validation status, retry count.

## Module 06

1. No.
2. Adherence to the supplied supported schema.
3. Models can invent IDs.
4. A harmless formatting defect with a strict attempt budget.
5. Callers need to distinguish absence of answer from an accepted result.

## Module 07

1. A numeric representation useful for similarity.
2. No.
3. Permissions, tenant, language, freshness, and source scope.
4. Exact identifier, rare term, or literal phrase lookup.
5. The nearest result may still be irrelevant.

## Module 08

1. It adds context during inference and does not update model weights.
2. Preserve nearby context across boundaries; balance duplication.
3. To prevent information disclosure.
4. Check whether relevant evidence was retrieved before judging generation.
5. Abstain, clarify, or route; do not invent.

## Module 09

1. The application.
2. It can expose arbitrary methods and bypass an allowlist.
3. When steps are known and variable planning adds no measured value.
4. Minimal tools, data, permissions, duration, and calls.
5. To prevent duplicate side effects after retry.

## Module 10

1. They may contain malicious, obsolete, unauthorized, or sensitive text.
2. Malicious instructions embedded in retrieved/tool content.
3. Prompts do not know verified identity or enforce permissions.
4. Allowlist, permissions, read-only default, approval, budgets, idempotency, audit.
5. Moderation supplies signals; application policy selects actions.

## Daily quiz guidance

Day 1: use Module 01–02 definitions. Day 2: tokens are model units; generation is probabilistic; context includes instructions/history/evidence/tools/output; irrelevant context distracts; temperature is not factuality.

Day 3: task/context/constraints/output/evaluation; context engineering selects runtime information; delimiters are not authorization; examples clarify patterns; versions enable regression and rollback.

Day 4: adapter isolation; HTTP success differs from accepted content; valid JSON guarantees syntax only; check schema/domain/evidence/policy; repair only harmless bounded defects.

Day 5: vectors represent content; cosine compares direction; metadata enforces scope; exact IDs favor keyword; top-k can force irrelevant matches.

Day 6: inference-time context, not weights; parse/chunk/embed/index; overlap preserves continuity; inspect retrieved evidence; abstain when insufficient.

Day 7: application authorizes; structured output returns data while function calling proposes an action; prefer workflows for known steps; prevent duplicates; bound calls/time/tokens/cost.

Day 8: malicious instructions in external content; tool results are model input; deterministic tests include schema, auth, evidence, retry; Recall@k measures retrieval; model judges can be biased/unstable.

Day 9: model and action risks differ; scope/config/source/policy belong in cache keys; streaming exposes pre-validation content; cost per successful task includes failure; versions enable diagnosis.

Day 10: remote URLs can expose internal networks/data; captions/alt text/transcripts; start with problem/suitability/requirements; no runnable implementation; disclose uncertainty and scope.

## Prompt practical scoring notes

The prompt should define the fresher audience, evidence-only rule, length, non-runnable fragment, misconceptions, abstention, and a typed output. Trusted trainer notes and untrusted learner text must be separately delimited, while acknowledging that delimiters do not enforce security. Suitable deterministic checks include word limit, required fields, code-fragment presence/type, and evidence-ID validation. Secrets, unnecessary personal data, and raw sensitive prompt/output content should not be logged.

## Mid-course scoring notes

Award full credit when answers include both definition and implication. The gateway fragment should isolate SDK details; exception categories should separate retryable and permanent failures; typed output must be checked at syntax, schema, domain, evidence, policy, and quality layers.

Scenario expected elements: enums/records with allowed values and an explicit insufficient state; untrusted learner input separated from trusted course rules; adversarial and insufficient cases; validation/secret protection; correlation/configuration telemetry without raw sensitive logs.

## Final examination scoring notes

Section A should match module definitions. Section B awards one mark per correct, explained element up to the question maximum.

Section C expects ports for model, retrieval, safety/validation, and telemetry; provider-neutral records; transport/contract/policy/grounding failures; bounded retry for transient failures only; and deterministic tests such as permission filters or evidence-ID validation.

Section D:

- baggage: RAG from approved policy;
- booking: permission-aware read tool;
- meal change: approval-gated write tool;
- architecture must keep model proposals separate from Java authorization;
- write tool needs booking/passenger binding, allowed meal values, deadline, permission, confirmation, idempotency, audit;
- threats include injection, cross-passenger access, data leakage, duplicate update, false success, denial of wallet;
- evaluations must include normal, no-answer, unauthorized, malicious document, failed tool, and duplicate/retry cases;
- metrics should cover quality, safety, latency/reliability, and cost.
