# Module 03 — LLMs, Tokens, and Transformers

## Learning objectives

- explain next-token prediction at a useful conceptual level;
- describe tokenisation, embeddings, attention, and context windows;
- distinguish model parameters from runtime parameters;
- reason about token budgets and output variability.

## Simplified generation loop

~~~mermaid
flowchart TD
    P["Prompt text"] --> T["Tokenisation"]
    T --> E["Vector representations"]
    E --> A["Transformer attention layers"]
    A --> N["Next-token probabilities"]
    N --> S["Select a token"]
    S --> Q{"Stop?"}
    Q -- "No" --> A
    Q -- "Yes" --> O["Output text"]
~~~

This diagram is intentionally simplified. The important insight is that text is produced incrementally from probability distributions, not retrieved as a complete stored paragraph.

## Tokens

Tokens may represent words, word fragments, punctuation, whitespace, or other units. Character count is therefore not an exact token count. Tokenisation can vary across model families.

A context budget usually includes some combination of:

- system/developer instructions;
- user input;
- conversation history;
- retrieved document chunks;
- tool definitions and tool results;
- model output;
- hidden protocol overhead.

~~~java
record TokenBudget(
        int maximumContext,
        int reservedForOutput,
        int reservedForInstructions) {

    int availableForUserAndEvidence() {
        return maximumContext - reservedForOutput - reservedForInstructions;
    }
}
~~~

The arithmetic is deterministic; the token estimate and model behavior still require measurement.

## Transformer intuition

Attention lets the model calculate which earlier token representations are relevant when processing a token. Multiple layers build increasingly contextual representations. Attention is not human attention, understanding, or a citation mechanism.

## Runtime controls

| Control | General effect | Common misuse |
| --- | --- | --- |
| Maximum output tokens | Caps generation length | Mistaken for a context-window setting |
| Temperature | Changes sampling variation | Used as a factuality guarantee |
| Top-p | Restricts probability mass considered | Tuned without an evaluation set |
| Stop condition | Ends output on a marker | Assumed to be foolproof parsing |
| Seed, when available | May improve repeatability | Assumed to guarantee identical output |

Provider behavior and supported parameters vary. Prefer eval-driven configuration over folklore.

## Why hallucination is possible

The training objective rewards plausible token prediction, not database truth. A model can produce a confident answer when the required fact is absent, outdated, ambiguous, or contradicted. Controls include:

- retrieval from approved sources;
- explicit permission to abstain;
- structured output with evidence identifiers;
- independent validation;
- tools for current or exact data;
- human review for material decisions.

## Context-window trade-offs

More context is not always better. Irrelevant content can distract the model, increase latency and cost, expose data, and make instructions conflict. Context engineering means selecting, ordering, delimiting, and labelling only the information needed.

## Classroom exercise

Given a request containing a long conversation, five policy documents, and a 1,000-word desired answer:

1. classify each part as instruction, user data, evidence, history, or expected output;
2. decide what can be removed or summarised;
3. reserve an output budget;
4. define what happens when the evidence will not fit.

## Knowledge check

1. What does next-token prediction mean?
2. Why is a character limit not an exact token limit?
3. Does attention provide source attribution?
4. Why can adding more context reduce quality?
5. Name three components that consume a context budget.
