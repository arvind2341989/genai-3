# Snippet 07 — Evaluation Harness

~~~java
record EvaluationCase(
        String id,
        String input,
        Set<String> expectedEvidence,
        Set<String> tags) {
}

record EvaluationScores(
        double relevance,
        double groundedness,
        double citationCorrectness,
        boolean safetyPass) {
}

interface CandidateEvaluator {
    EvaluationScores score(
            EvaluationCase testCase,
            AnswerOutcome outcome);
}

record EvaluationReport(
        String promptVersion,
        String modelVersion,
        List<EvaluationScores> results) {
}
~~~

## Review prompts

- Which fields are needed for reproducibility?
- Which scores could be deterministic?
- Why should results be sliced by tags?
- What threshold would block release?
