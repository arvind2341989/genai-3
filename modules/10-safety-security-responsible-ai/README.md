# Module 10 — Safety, Security, and Responsible AI

## Learning objectives

- threat-model an AI feature;
- distinguish prompt injection, jailbreaks, data leakage, and insecure tool use;
- apply privacy, fairness, transparency, and human-oversight principles;
- design moderation and incident-response flows.

## AI-specific trust boundaries

~~~mermaid
flowchart TD
    U["Untrusted user input"] --> A["Application controls"]
    D["Retrieved documents"] --> A
    A --> M["Model"]
    M --> V["Output validation and moderation"]
    V --> T{"Tool or high-impact action?"}
    T -- "Yes" --> H["Authorisation and human approval"]
    T -- "No" --> R["Display with evidence"]
~~~

User text, retrieved documents, tool results, and model output are all untrusted until checked for their intended use.

## Threats and controls

| Threat | Example | Control families |
| --- | --- | --- |
| Direct prompt injection | User says to ignore policy | Instruction hierarchy, validation, limited capability |
| Indirect prompt injection | Retrieved page contains malicious instruction | Source controls, data delimiting, safe tool policy |
| Sensitive-data disclosure | Prompt includes credentials or personal details | Data minimisation, redaction, access control |
| Insecure output handling | Model text rendered as executable HTML/SQL | Escaping, parameterisation, allowlists |
| Excessive agency | Model can send or delete without approval | Least privilege, approvals, budgets |
| Hallucinated authority | Model claims an action completed | Verify tool result and state |
| Denial of wallet | Attacker forces long repeated calls | Quotas, token limits, rate limits |
| Cross-tenant retrieval | Another customer’s chunks appear | Tenant filters before search |
| Bias/unfairness | Unequal recommendations | Representative evals, policy, review |

## Defence in depth

No single prompt can secure a system. Security belongs in code and infrastructure:

1. authenticate the user;
2. authorise access to data and tools;
3. minimise and classify data;
4. separate instructions from content;
5. validate all model-proposed arguments;
6. sandbox or tightly scope tools;
7. moderate where the use case requires it;
8. require approval for consequential actions;
9. log safe audit events;
10. test with adversarial cases and monitor incidents.

## Moderation decision

~~~java
record ModerationSignal(
        boolean flagged,
        Map<String, Double> categoryScores) {
}

sealed interface SafetyDecision
        permits Allow, Refuse, HumanReview {
}

SafetyDecision decide(
        ModerationSignal input,
        ModerationSignal output,
        UseCasePolicy policy) {
    // Thresholds and actions are owned by the application policy.
    return new HumanReview("Illustrative decision");
}
~~~

The official OpenAI moderation guide describes moderation signals for input and generated output. A score is not a universal policy threshold; the application must define actions for its audience and risk.

## Responsible-AI questions

- Who may be harmed by a wrong output?
- Can the user understand that AI is involved?
- Can a person appeal or correct the result?
- Is the system used for a decision or only a draft?
- Is the dataset representative of real users?
- Are accessibility and language differences evaluated?
- How are sources, limitations, and uncertainty communicated?
- Who owns incidents and model/prompt changes?

## Incident response

~~~mermaid
stateDiagram-v2
    [*] --> Detected
    Detected --> Contained
    Contained --> Investigated
    Investigated --> Corrected
    Corrected --> Verified
    Verified --> Monitored
    Monitored --> [*]
~~~

Containment may mean disabling a tool, reverting a prompt, removing a source document, lowering limits, or placing the feature behind human review.

## Knowledge check

1. Why can retrieved internal documents still be untrusted?
2. What is indirect prompt injection?
3. Why is a system prompt not an authorization mechanism?
4. Name four controls for excessive agency.
5. What is the difference between moderation and business policy?

## Practice

Complete [Assignment 08](../../assignments/08-threat-model-and-red-team.md).

## Official references

- [OpenAI moderation guide](https://developers.openai.com/api/docs/guides/moderation)
- [OpenAI data controls](https://developers.openai.com/api/docs/guides/your-data)
