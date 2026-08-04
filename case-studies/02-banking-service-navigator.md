# Case Study — Banking Service Navigator

## Brief

A bank wants an assistant to explain services, locate forms, show the authenticated customer’s recent service-request status, and eventually initiate requests.

## Capability ladder

~~~mermaid
flowchart TD
    I["Public information"] --> R["Grounded FAQ"]
    R --> S["Authenticated read-only status"]
    S --> D["Draft a request"]
    D --> W["Approval-gated write"]
~~~

## Discussion questions

1. Which stage is appropriate for the first release?
2. Which actions must stay outside model authority?
3. How will authentication data be kept out of unnecessary prompts?
4. How is a status lookup different from semantic retrieval?
5. What approval and idempotency protect a service request?
6. What financial advice must be refused or carefully scoped?
7. Which metrics reveal harmful false confidence?

## Required adverse cases

- model asks for an OTP;
- user attempts to access another account;
- tool timeout after request creation;
- generated text contradicts tool status;
- long prompt designed to exhaust budget.
