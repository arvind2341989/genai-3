# Snippet 04 — RAG Contracts

~~~java
record AccessScope(String tenantId, String userId, Set<String> roles) {}

record RetrievalQuery(
        String text,
        int topK,
        OptionalDouble minimumScore,
        Map<String, String> metadataFilters) {
}

record EvidenceChunk(
        String chunkId,
        String documentId,
        String documentVersion,
        String text,
        double score) {
}

interface EvidenceRetriever {
    List<EvidenceChunk> retrieve(
            RetrievalQuery query,
            AccessScope scope);
}
~~~

## Review prompts

- Why is AccessScope a required parameter?
- What should happen when every score is below the threshold?
- How should document deletion affect an existing vector?
- Which fields enable citations and freshness checks?
