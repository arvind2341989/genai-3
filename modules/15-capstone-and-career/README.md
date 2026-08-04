# Module 15 — Capstone and Career Preparation

## Learning objectives

- combine product, architecture, safety, evaluation, and operational decisions;
- present trade-offs clearly;
- answer interview questions with evidence and structure;
- identify next learning steps after a Core Java foundation.

## Design-review narrative

Use this order:

1. user problem and measurable success;
2. why generative AI is appropriate;
3. inputs, outputs, and human role;
4. deterministic Java boundaries;
5. model, retrieval, and tool responsibilities;
6. failure, security, privacy, and safety controls;
7. evaluation dataset and acceptance thresholds;
8. latency, reliability, cost, and rollout;
9. known limitations and alternatives.

## Capstone architecture questions

- What source of truth grounds the answer?
- What happens when evidence is missing?
- Can the model perform side effects?
- Which actions require approval?
- How are tenant and user permissions enforced?
- Which output properties are machine validated?
- What does the golden dataset contain?
- What telemetry enables root-cause analysis?
- How is a prompt/model/index change released?
- How does the system fail safely?

## Interview answer pattern

~~~text
Definition
→ practical Java example
→ important trade-off
→ failure mode
→ mitigation or measurement
~~~

Example: “RAG retrieves relevant approved content and includes it at inference time; it does not retrain the model. In Java I would isolate retrieval behind a port, enforce access filters before search, pass evidence IDs into the output contract, and measure Recall@k plus citation correctness. If no chunk meets the threshold, the assistant should abstain.”

## Freshers’ portfolio checklist

- one provider-neutral architecture diagram;
- two prompt versions with an evaluation comparison;
- one structured output schema and Java record;
- a RAG ingestion/query diagram;
- a tool schema with authorization controls;
- a threat model and red-team cases;
- a 20-case evaluation set;
- an architecture decision record;
- a five-minute capstone presentation.

## Next learning steps

After mastering this repository:

- implement a minimal Core Java HTTP or SDK adapter;
- learn dependency and secret management;
- practise JSON Schema validation;
- study vector indexes and information retrieval;
- add automated evaluation to CI;
- learn a Java AI framework only after understanding the underlying boundaries;
- explore production deployment, governance, and incident response.

## Final reflection

Write one page answering:

1. Which task should not use GenAI, and why?
2. Which system boundary is most important?
3. Which metric would you insist on before launch?
4. Which risk changed your original design?
5. What would you build next?

Proceed to the [capstone dossier](../../assignments/10-capstone-design-dossier.md) and [final examination](../../assessments/04-final-examination.md).
