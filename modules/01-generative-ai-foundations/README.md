# Module 01 — Generative AI Foundations

## Why this matters

Traditional software follows rules written by developers. A generative model learns statistical patterns from data and produces new content. A Java application that uses such a model therefore combines two very different kinds of behavior: deterministic control flow and probabilistic generation.

## Learning objectives

By the end, learners can:

- distinguish AI, machine learning, deep learning, and generative AI;
- compare discriminative and generative tasks;
- explain training, inference, parameters, prompts, and outputs;
- identify appropriate and inappropriate GenAI use cases;
- describe why a model output is a candidate, not automatically a fact.

## Concept hierarchy

~~~mermaid
flowchart TD
    AI["Artificial intelligence"] --> ML["Machine learning"]
    ML --> DL["Deep learning"]
    DL --> GEN["Generative models"]
    GEN --> TEXT["Text and code"]
    GEN --> MEDIA["Image, audio, video"]
~~~

The hierarchy is useful but not a quality ranking. A rule engine can be the correct solution when the rules are explicit and stable.

## Core terms

| Term | Working definition |
| --- | --- |
| Model | A learned mathematical system that maps input to predicted output |
| Training | Adjusting model parameters using data and an optimization objective |
| Inference | Using a trained model to generate or score an output |
| Parameter | A learned numeric value inside a model |
| Prompt | Instructions and context supplied at inference time |
| Token | A unit of input/output processed by a language model |
| Modality | A form of information, such as text, image, or audio |
| Hallucination | Plausible-looking content not supported by reliable evidence |
| Grounding | Connecting output to trusted context or sources |

## Generative versus discriminative

A discriminative system commonly estimates a label or boundary: “Is this transaction suspicious?” A generative system produces content: “Draft an explanation for why the transaction was flagged.” One application may use both.

| Question | Better starting point |
| --- | --- |
| Is an exact rule sufficient? | Deterministic code |
| Is a fixed label required? | Classifier or deterministic rules |
| Is language transformation required? | Generative model |
| Must every answer be traceable to current documents? | Retrieval plus controlled generation |
| Would a wrong answer cause irreversible harm? | Human approval or a non-generative solution |

## Java mental model

The following fragment is design notation. It shows that uncertainty should appear in the domain contract.

~~~java
// Illustrative fragment: types and behavior are intentionally incomplete.
record GeneratedDraft(
        String text,
        List<String> evidenceIds,
        double confidenceSignal,
        ReviewStatus reviewStatus) {
}

interface DraftGenerator {
    GeneratedDraft propose(DraftRequest request);
}
~~~

The method is named propose rather than decide. That name reminds callers that validation or human review may still be required.

## Lifecycle

~~~mermaid
sequenceDiagram
    participant D as "Developer"
    participant A as "Java application"
    participant M as "Trained model"
    participant R as "Reviewer"
    D->>A: Define task and controls
    A->>M: Prompt plus context
    M-->>A: Candidate output
    A->>A: Validate and apply policy
    A-->>R: Result plus evidence
~~~

## Suitable starter use cases

- summarising low-risk internal text with source links;
- drafting content that a person reviews;
- extracting fields into a validated schema;
- classifying and routing support requests;
- answering questions from an approved knowledge base;
- generating test ideas that developers judge.

## Warning signs

- the requirement says “must always be correct” but supplies no verification source;
- the model is expected to authorize money movement or identity changes;
- personal or confidential data is copied into a prompt without governance;
- success is measured only by whether a demo looks impressive;
- no owner exists for unsafe, stale, or disputed output;
- a deterministic lookup would be simpler.

## Misconceptions

1. **The model stores a database of sentences.** Models learn patterns; they do not behave like exact record stores.
2. **Larger always means better.** Quality must be assessed for the actual task, latency, cost, and risk.
3. **Fluent means correct.** Language quality and factual support are separate dimensions.
4. **AI replaces application code.** The Java application still owns authentication, authorization, validation, policy, persistence, and side effects.

## Knowledge check

1. Why is a generated answer not equivalent to a value returned by a pure Java function?
2. Give one task better solved with deterministic code.
3. What is the difference between training and inference?
4. Why is grounding important?
5. Identify two controls for a high-impact output.

Answers are in [the central key](../../assessments/ANSWER_KEYS.md#module-01).

## Practice

Complete [Assignment 01](../../assignments/01-use-case-selection.md).
