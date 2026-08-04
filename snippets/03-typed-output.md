# Snippet 03 — Typed Output and Validation

~~~java
record AdviceCandidate(
        String summary,
        List<String> actionItems,
        List<String> evidenceIds,
        boolean sufficientEvidence) {
}

final class AdviceValidator {
    ValidationResult validate(
            AdviceCandidate candidate,
            Set<String> suppliedEvidenceIds) {

        List<String> errors = new ArrayList<>();

        if (candidate.summary().isBlank()) {
            errors.add("summary is blank");
        }
        if (!suppliedEvidenceIds.containsAll(candidate.evidenceIds())) {
            errors.add("candidate cites unknown evidence");
        }
        if (!candidate.sufficientEvidence()
                && !candidate.actionItems().isEmpty()) {
            errors.add("action items require sufficient evidence");
        }
        return ValidationResult.from(errors);
    }
}
~~~

## Review prompts

- Which syntactic validation happened before this code?
- Add three domain-specific checks.
- Is a nonblank summary necessarily relevant?
- When should the output go to human review?
