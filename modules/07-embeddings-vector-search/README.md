# Module 07 — Embeddings and Vector Search

## Learning objectives

- explain embeddings as numeric representations used for semantic comparison;
- calculate the meaning of a similarity score conceptually;
- distinguish semantic retrieval from keyword and database lookup;
- identify indexing, metadata, and threshold design concerns.

## Concept

An embedding maps content to a vector. Content with related meaning may be located near each other in the embedding space. “Near” is defined by a distance or similarity function and is task-dependent.

~~~mermaid
flowchart LR
    D["Documents"] --> C["Chunks"]
    C --> E["Embedding model"]
    E --> V["Vectors plus metadata"]
    Q["User question"] --> QE["Question vector"]
    QE --> S["Similarity search"]
    V --> S
    S --> K["Top-k candidates"]
~~~

## Cosine similarity intuition

For two vectors \(a\) and \(b\):

\[
\operatorname{cosineSimilarity}(a,b)=
\frac{a \cdot b}{\lVert a\rVert \lVert b\rVert}
\]

It compares direction rather than raw magnitude. A high score means the vectors are similar under that representation; it does not prove truth, authorization, freshness, or usefulness.

## Java fragment

~~~java
record EmbeddedChunk(
        String chunkId,
        String documentId,
        String text,
        float[] vector,
        Map<String, String> metadata) {
}

record SearchHit(
        EmbeddedChunk chunk,
        double similarityScore) {
}

interface SemanticIndex {
    List<SearchHit> search(
            float[] queryVector,
            int topK,
            Map<String, String> requiredMetadata);
}
~~~

Metadata filters may enforce tenant, document status, language, product, or access scope before candidates reach the model.

## Search approaches

| Approach | Strength | Weakness |
| --- | --- | --- |
| Keyword/BM25 | Exact terms, identifiers, explainability | Misses paraphrases |
| Vector | Semantic similarity | May miss exact rare terms |
| Hybrid | Combines lexical and semantic signals | More tuning and infrastructure |
| SQL filter | Exact structured constraints | Not a semantic search method |

## Important decisions

- Which embedding model and vector dimension?
- How will documents be chunked?
- Which metadata travels with each vector?
- Is search isolated by tenant and permission?
- Which similarity metric matches the index?
- How are top-k and thresholds selected?
- How are updated/deleted documents re-indexed?
- How are retrieval results evaluated?

## Failure modes

- chunks are too large and mix unrelated topics;
- chunks are too small and lose meaning;
- stale vectors remain after source deletion;
- access control is applied after retrieval;
- query and documents use incompatible embedding models;
- top-k is fixed without measuring recall and precision;
- numeric IDs are semantically weak and should use exact search;
- nearest candidates are returned even when none are relevant.

## Manual exercise

Given ten short policy paragraphs and three queries:

1. rank the most relevant paragraphs manually;
2. explain whether keyword, vector, or hybrid search would likely work;
3. define essential metadata filters;
4. identify a query for which the correct action is “no relevant result.”

## Knowledge check

1. What does an embedding represent?
2. Does a similarity score measure factual truth?
3. Why is metadata important?
4. When is keyword search preferable?
5. What happens when the index always returns top-k results?
