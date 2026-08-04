# Assignment 05 — RAG Design

## Scenario

Design a knowledge assistant for a company’s HR policies. Sources include policy PDFs, benefits FAQs, office notices, and obsolete archived documents. Employees from different countries and roles have different access.

## Deliverables

- source-governance table;
- ingestion and query Mermaid diagrams;
- chunking strategy with three example chunks;
- metadata schema;
- permission filtering design;
- query rewrite, retrieval, top-k, threshold, and reranking choices;
- grounded output contract;
- abstention and citation policy;
- update/deletion propagation;
- ten failure modes and controls.

## Design questions

- How will table content be handled?
- How will effective dates affect retrieval?
- How will exact policy codes be searched?
- How will the system respond to conflicts between old and new documents?
- What is the fallback when the index is unavailable?

## Rubric

Architecture 8, chunking/metadata 8, access control 6, grounding 6, lifecycle 4, failure analysis 5, clarity 3.
