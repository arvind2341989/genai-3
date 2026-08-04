# Snippet 01 — Gateway Boundary

~~~java
interface GenerativeModel {
    CandidateResponse generate(GenerationCommand command);
}

record GenerationCommand(
        String useCase,
        String promptVersion,
        List<PromptMessage> messages,
        ResponseContract contract,
        RequestBudget budget) {
}

record CandidateResponse(
        String requestId,
        String rawContent,
        Usage usage,
        CandidateState state) {
}

final class PolicyAssistant {
    private final GenerativeModel model;
    private final CandidateValidator validator;

    AnswerOutcome answer(PolicyQuestion question, AccessScope scope) {
        GenerationCommand command = commandFactory.create(question, scope);
        CandidateResponse candidate = model.generate(command);
        return validator.toOutcome(candidate, scope);
    }
}
~~~

## Review prompts

- Why is the return type CandidateResponse?
- Which SDK types should appear here?
- Where should timeout and token limits live?
- What should CandidateState represent?
- How would a fake GenerativeModel help deterministic tests?
