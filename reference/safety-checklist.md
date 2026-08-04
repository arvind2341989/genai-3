# AI Safety and Security Checklist

## Before design approval

- [ ] Data and actions are classified by risk.
- [ ] User identity and resource authorization are explicit.
- [ ] Sensitive data is minimised.
- [ ] Model capability is less than or equal to task need.
- [ ] Consequential actions require suitable approval.
- [ ] Retrieval is permission-aware.
- [ ] Tools are allowlisted and typed.
- [ ] Side effects are idempotent.

## Before release

- [ ] Direct and indirect prompt injection tested.
- [ ] Cross-tenant access tested.
- [ ] No-answer and refusal behavior evaluated.
- [ ] Output escaping/parameterisation tested.
- [ ] Quotas and budgets configured.
- [ ] Safe telemetry and retention reviewed.
- [ ] Incident containment and rollback rehearsed.
- [ ] Human escalation owner named.
