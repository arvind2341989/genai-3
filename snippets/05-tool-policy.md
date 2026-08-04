# Snippet 05 — Tool Policy

~~~java
record ProposedToolCall(
        String callId,
        String toolName,
        Map<String, Object> arguments) {
}

enum RiskTier { READ_ONLY, REVERSIBLE_WRITE, IRREVERSIBLE }

final class ToolAuthorizer {
    ToolDecision decide(
            ProposedToolCall call,
            AuthenticatedPrincipal principal,
            ToolRegistry registry) {

        ToolDefinition tool = registry.requireAllowlisted(call.toolName());
        tool.schema().validate(call.arguments());
        principal.permissions().requireAll(tool.requiredPermissions());

        return tool.riskTier() == RiskTier.READ_ONLY
                ? ToolDecision.approved()
                : ToolDecision.humanApprovalRequired();
    }
}
~~~

## Review prompts

- Why does the prompt not determine user permissions?
- What additional checks are needed before a write?
- Where does idempotency belong?
- How should the application represent tool failure to the model and user?
