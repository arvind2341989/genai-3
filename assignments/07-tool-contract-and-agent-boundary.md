# Assignment 07 — Tool Contract and Agent Boundary

## Scenario

A campus-placement assistant may search job postings, retrieve a learner profile, draft an application, and submit an application.

## Task

Decide which capabilities may be:

- model-only responses;
- read-only tools;
- fixed workflows;
- approval-gated writes;
- prohibited.

Define one read tool and one write tool with names, purpose, argument schema, result schema, permissions, timeouts, idempotency, audit fields, and errors.

Draw the approval sequence. Explain why unrestricted agent autonomy is or is not justified.

## Required attack cases

- user asks to apply to every job;
- job description contains malicious instructions;
- model invents a job ID;
- submission times out after the external system accepted it;
- profile belongs to another learner.

## Rubric

Capability classification 8, contracts 8, authorization/approval 7, idempotency 4, attack handling 5, justification 3.
