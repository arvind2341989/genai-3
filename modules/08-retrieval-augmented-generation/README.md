# Module 08 — Retrieval-Augmented Generation

## Learning objectives

- explain ingestion, retrieval, augmentation, generation, and citation;
- distinguish RAG from training and fine-tuning;
- design chunking, metadata, and abstention strategies;
- identify retrieval and generation failures separately.

## RAG pipeline

~~~mermaid
flowchart TD
    subgraph I["Offline ingestion"]
        D["Approved documents"] --> P["Parse and clean"]
        P --> C["Chunk"]
        C --> E["Embed"]
        E --> X["Index with metadata"]
    end
    subgraph O["Online answer"]
        Q["Question"] --> R["Retrieve"]
        X --> R
        R --> A["Assemble grounded prompt"]
        A --> G["Generate"]
        G --> V["Validate citations and policy"]
    end
~~~

RAG does not retrain the language model. It supplies selected external context at inference time.

## Component responsibilities

| Component | Responsibility |
| --- | --- |
| Source registry | Track approved origin, owner, version, status |
| Parser | Extract text and structure |
| Chunker | Preserve enough semantic context |
| Embedder | Produce compatible vectors |
| Index | Store vectors and filterable metadata |
| Retriever | Return relevant permitted candidates |
| Reranker | Improve ordering using another signal |
| Prompt assembler | Delimit context and manage token budget |
| Generator | Draft answer from supplied evidence |
| Validator | Check citation IDs, format, policy, abstention |

## Grounded answer contract

~~~java
record Evidence(
        String evidenceId,
        String sourceTitle,
        String version,
        String excerpt) {
}

record GroundedAnswer(
        String answer,
        List<String> evidenceIds,
        boolean sufficientEvidence) {
}
~~~

Validation must confirm that every evidence ID was included in the request and is visible to the current user.

## Chunking choices

| Strategy | Useful for | Risk |
| --- | --- | --- |
| Fixed size | Simple uniform text | Splits concepts and headings |
| Sentence/paragraph | Prose documents | Uneven size |
| Heading-aware | Manuals and policy | Requires reliable structure |
| Semantic | Topic boundaries | More processing and tuning |
| Parent-child | Fine retrieval plus wider context | More complex assembly |

Overlap can preserve continuity but creates duplication and can crowd the prompt.

## Retrieval failure versus generation failure

~~~mermaid
flowchart TD
    W["Wrong answer"] --> E{"Relevant evidence retrieved?"}
    E -- "No" --> RF["Retrieval failure"]
    E -- "Yes" --> U{"Answer supported by evidence?"}
    U -- "No" --> GF["Generation or prompt failure"]
    U -- "Yes" --> V{"Business expectation correct?"}
    V -- "No" --> EF["Evaluation/specification failure"]
    V -- "Yes" --> OK["Investigate presentation or user feedback"]
~~~

Without this separation, teams keep rewriting prompts when the index is stale.

## Security

Retrieved text is untrusted input even if it comes from an internal document. Documents can contain malicious instructions, secrets, personal data, or obsolete policy. Controls include:

- access filters before retrieval;
- trusted source allowlists;
- document lifecycle and deletion propagation;
- instruction/data separation;
- prompt-injection detection and safe tool design;
- citation validation;
- minimum-evidence and abstention rules.

## Knowledge check

1. Why is RAG not training?
2. What is the purpose of chunk overlap?
3. Why should authorization be enforced before retrieval?
4. How do you distinguish retrieval from generation failure?
5. What should happen when no evidence passes the relevance threshold?

## Practice

Complete [the RAG design assignment](../../assignments/05-rag-design.md) and [retrieval evaluation assignment](../../assignments/06-retrieval-evaluation.md).
