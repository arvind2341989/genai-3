# Case Study Trainer Notes

## Passport

Prefer current approved RAG for general guidance and an authoritative status tool for application status. Do not let the model decide eligibility or request unnecessary identifiers. Evaluate freshness, citation correctness, multilingual clarity, and correct escalation.

## Banking

Begin with read-only grounded information. Authentication and transaction authorization remain outside the model. Never request OTP/PIN in conversational context. A write needs approval, business validation, idempotency, audit, and reconciliation.

## Employee policy

The central lesson is permission-aware retrieval and lifecycle governance. Effective date, region, role, owner, version, and status metadata are mandatory candidates. “Grounded but obsolete” is still wrong.

## Airline

Use RAG for policies, read tool for live booking, and an approval-gated write tool for changes. The final message must use authoritative tool state. Route/fare context affects baggage evidence.

## Placement

Focus on consent, truthful drafting, fairness slices, learner control, and preventing bulk or deceptive submissions. Recommendations should broaden opportunities rather than silently exclude.
