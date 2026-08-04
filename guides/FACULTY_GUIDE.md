# Faculty Guide

## Teaching stance

Teach generative AI as a probabilistic subsystem inside a deterministic Java application. Repeatedly separate:

- model capability from application guarantee;
- a convincing answer from a verified answer;
- generation from retrieval;
- tool selection from tool execution;
- model output from trusted data;
- a demo from a production design.

## Recommended classroom pattern

1. Begin with a Java analogy.
2. Show where the analogy breaks.
3. Use the diagram to build a shared vocabulary.
4. Walk through the snippet without compiling it.
5. Introduce a failure case.
6. Ask groups to propose a control.
7. finish with two interview questions.

## Misconceptions to surface early

- “Temperature makes the model knowledgeable.”
- “RAG trains the model on company data.”
- “JSON mode guarantees the business schema.”
- “An agent is simply a chatbot.”
- “A vector database contains the answer.”
- “A low similarity score means the source is false.”
- “A successful HTTP 200 means the AI feature worked.”
- “Masking a UI field is enough to protect sensitive prompt data.”

## Demonstration policy

This repository has no runnable examples. A trainer may demonstrate an external sandbox, but assessment must focus on reasoning. Learners should be able to design the boundary, validation, evaluation, and safeguards even when SDK syntax changes.

## Facilitation prompts

- What would be deterministic in this design?
- What evidence supports this output?
- Which component owns the policy?
- What is the least authority the model needs?
- What happens when retrieval returns nothing?
- Which metric would detect regression?
- What data must never enter the prompt?

## Assessment administration

- Share question-only documents first.
- Randomize scenario order for different batches.
- Require written justification for architectural choices.
- Award partial credit for identifying a risk even when the proposed control is incomplete.
- Apply the safety minimum described in the curriculum.

Use [trainer answer notes](../assessments/ANSWER_KEYS.md) after learners submit.
