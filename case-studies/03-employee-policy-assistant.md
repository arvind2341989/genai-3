# Case Study — Employee Policy Assistant

## Brief

Employees in multiple locations and roles need answers from benefits, leave, travel, and remote-work policies. Some policies are restricted and some have effective dates.

## Access-aware RAG

~~~mermaid
flowchart TD
    Q["Employee question"] --> A["Authenticated access scope"]
    A --> H["Hybrid retrieval with role and region filters"]
    H --> C["Current evidence chunks"]
    C --> G["Cited answer"]
    G --> V["Citation, privacy, and policy validation"]
~~~

## Discussion questions

1. Which metadata fields enforce region, role, and effective date?
2. How will deleted policies leave the index?
3. When is exact search needed?
4. Which questions should be routed to HR?
5. How will cross-region language differences be evaluated?
6. How will employee feedback correct source content rather than only prompts?
7. What should safe logs contain?
