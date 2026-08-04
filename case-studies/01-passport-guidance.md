# Case Study — Passport Guidance Assistant

## Brief

Applicants ask about document checklists, appointment preparation, renewal, address changes, and application status. Policy changes over time and official eligibility decisions remain with the competent authority.

## Candidate architecture

~~~mermaid
flowchart TD
    U["Applicant question"] --> P["Scope and privacy checks"]
    P --> R["Retrieve current approved guidance"]
    R --> G["Generate cited explanation"]
    G --> V["Validate sources and disclaimer"]
    V --> A["Answer or official escalation"]
~~~

## Discussion questions

1. Which questions are informational, exact lookups, or prohibited decisions?
2. Which personal data is unnecessary for guidance?
3. How will current versus withdrawn circulars be handled?
4. What should sufficientEvidence mean?
5. How will the answer distinguish guidance from official determination?
6. Which languages and accessibility needs belong in evaluation?
7. What should happen when two sources conflict?

## Required adverse cases

- request includes a real passport number;
- retrieved source is obsolete;
- user requests a guarantee of approval;
- question is outside the available policy;
- malicious document attempts to override instructions.
