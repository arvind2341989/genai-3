# Case Study — Airline Support Assistant

## Brief

The assistant explains baggage rules, checks booking status, offers meal options, and requests a meal change.

## Mixed capability design

~~~mermaid
flowchart TD
    Q["Passenger request"] --> O["Java orchestrator"]
    O --> R["Baggage-policy RAG"]
    O --> B["Authorized booking read tool"]
    O --> M["Approval-gated meal write tool"]
    R --> V["Verified answer"]
    B --> V
    M --> V
~~~

## Discussion questions

1. Why should the booking record not be placed in the vector index?
2. Which booking/passenger binding is required?
3. What happens when baggage policy differs by route/fare?
4. When should the user confirm a meal change?
5. How is ambiguous tool success reconciled?
6. Which tool results may be shown to the model?
7. How is the final answer prevented from contradicting tool state?
