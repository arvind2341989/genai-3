# Module 09 — Function Calling, Workflows, and Agents

## Learning objectives

- distinguish structured output from function/tool calling;
- separate model-selected intent from application-executed action;
- compare fixed workflows with agents;
- apply least privilege, approval, idempotency, and audit controls.

## Function calling flow

~~~mermaid
sequenceDiagram
    participant U as "User"
    participant A as "Java application"
    participant M as "Model"
    participant T as "Approved tool"
    U->>A: Request
    A->>M: Instructions and tool schemas
    M-->>A: Proposed tool name and arguments
    A->>A: Authorise and validate
    A->>T: Execute with least privilege
    T-->>A: Tool result
    A->>M: Tool result
    M-->>A: Final response
    A-->>U: Validated result
~~~

The model proposes. The Java application authorises and executes.

## Tool contract

~~~java
record ToolCall(String name, Map<String, Object> arguments) {}
record ToolContext(String userId, Set<String> permissions, String correlationId) {}

interface ToolExecutor {
    ToolResult execute(ToolCall call, ToolContext context);
}

final class ToolPolicy {
    Decision authorise(ToolCall call, ToolContext context) {
        // Deterministic allowlist, schema, permission, and risk checks.
        return Decision.REVIEW_REQUIRED;
    }
}
~~~

Never map a model-supplied tool name directly to reflection or an arbitrary URL.

## Structured output versus tool call

| Need | Mechanism |
| --- | --- |
| Return a typed answer to the user/application | Structured output |
| Ask the application to invoke approved capability | Function calling |
| Execute a known fixed sequence | Workflow |
| Let the model choose variable steps within controls | Agent |

## Workflow or agent?

~~~mermaid
flowchart TD
    T["Task"] --> K{"Steps known in advance?"}
    K -- "Yes" --> W["Deterministic workflow"]
    K -- "No" --> J{"Variable planning adds measurable value?"}
    J -- "No" --> S["Single model call or RAG"]
    J -- "Yes" --> A["Bounded agent with tools, budget, and approvals"]
~~~

Agents add flexibility but also compound latency, cost, nondeterminism, and security risk. Use the least complex approach that meets the requirement.

## Tool risk controls

- explicit allowlist and typed schema;
- authorization based on the authenticated user, not prompt claims;
- read-only tools by default;
- approval for external messages, purchases, deletion, or record changes;
- argument normalization and business validation;
- bounded calls, time, tokens, and monetary spend;
- idempotency keys for side effects;
- sanitised tool results;
- complete audit trail;
- stop and escalation conditions.

## Failure cases

- the model chooses a nonexistent tool;
- arguments are well-formed but unauthorized;
- tool result contains prompt injection;
- repeated retry duplicates a payment or booking;
- the agent loops;
- the final answer claims an action succeeded although the tool failed;
- the user changes intent while approval is pending.

## Knowledge check

1. Who executes a tool call?
2. Why is reflection unsafe for tool routing?
3. When is a workflow preferable to an agent?
4. What does least privilege mean for tools?
5. Why are idempotency keys important?

## Practice

Complete [Assignment 07](../../assignments/07-tool-contract-and-agent-boundary.md).
