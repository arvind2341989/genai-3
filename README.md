# Generative AI for Java Freshers

> A theory-first, Core-Java-oriented reference repository for learning generative AI without depending on Spring or runnable sample applications.

[![Curriculum](https://img.shields.io/badge/curriculum-10%20days-5b5bd6)](CURRICULUM.md)
[![Java](https://img.shields.io/badge/Java-17%2B-orange)](reference/java-ai-cheat-sheet.md)
[![Examples](https://img.shields.io/badge/examples-snippets%20only-2f855a)](snippets/README.md)
[![License](https://img.shields.io/badge/content-CC%20BY%204.0-blue)](LICENSE.md)

## Purpose

This repository helps Java freshers move from ordinary deterministic programs to AI-enabled application design. It explains the ideas before the APIs, maps unfamiliar AI concepts to familiar Java concepts, and makes learners reason about correctness, safety, cost, and maintainability.

The repository deliberately contains:

- detailed explanations rather than runnable projects;
- small, annotated Java fragments rather than complete applications;
- GitHub-rendered Mermaid diagrams;
- knowledge checks, interview questions, assignments, case studies, and rubrics;
- trainer notes and answer keys kept separate from learner-facing questions;
- provider-neutral design principles, with a focused OpenAI Responses API reference chapter.

It deliberately does not contain:

- Maven or Gradle build files;
- Java source trees or copy-and-run applications;
- Spring, Spring Boot, LangChain4j, or other orchestration frameworks;
- real API keys, production credentials, or model-specific business logic;
- claims that an LLM response is automatically correct.

## Audience

Learners should already understand Java syntax, classes, interfaces, exceptions, collections, records or POJOs, HTTP basics, and JSON at an introductory level. SQL and REST familiarity are helpful but not mandatory.

## Learning outcomes

After completing the course, a learner should be able to:

1. explain how generative AI, machine learning, transformers, tokens, embeddings, and LLMs relate;
2. design prompts with explicit context, constraints, output contracts, and evaluation criteria;
3. sketch a secure Java-to-model integration using boundaries and dependency inversion;
4. distinguish plain text, structured output, function calling, RAG, and agents;
5. design an embedding-based retrieval pipeline and explain its failure modes;
6. evaluate model output using test datasets, rubrics, and observable metrics;
7. identify prompt injection, data leakage, hallucination, unsafe output, and excessive agency;
8. reason about latency, token cost, rate limits, retries, caching, and fallbacks;
9. defend an AI application architecture in an interview or design review;
10. produce a capstone design dossier without relying on a framework.

## Course map

~~~mermaid
flowchart TD
    A["Foundations"] --> B["LLMs and tokens"]
    B --> C["Prompt design"]
    C --> D["Java integration boundaries"]
    D --> E["Structured outputs"]
    E --> F["Embeddings and RAG"]
    F --> G["Tools and agents"]
    G --> H["Safety and security"]
    H --> I["Evaluation"]
    I --> J["Production design and capstone"]
~~~

## Suggested routes

| Route | Recommended for | Start here |
| --- | --- | --- |
| Two-week instructor-led | Fresh graduates in classroom training | [Curriculum](CURRICULUM.md) |
| Self-paced | Learners studying independently | [Student guide](guides/STUDENT_GUIDE.md) |
| Interview revision | Learners preparing for placements | [Interview bank](interview/README.md) |
| Faculty preparation | Trainers delivering the material | [Faculty guide](guides/FACULTY_GUIDE.md) |
| Architecture revision | Java developers moving into AI work | [Architecture patterns](modules/12-production-architecture/README.md) |

## Repository structure

~~~text
.
├── modules/             # Fifteen concept chapters
├── diagrams/            # Mermaid sources and diagram index
├── snippets/            # Non-runnable Java fragments
├── assignments/         # Individual and capstone work
├── assessments/         # Pre-test, quizzes, exams, answer keys
├── interview/           # Question banks with concise answers
├── case-studies/        # Domain analysis exercises
├── guides/              # Faculty and student delivery guides
├── reference/           # Glossary and cheat sheets
└── templates/           # Reusable design and evaluation worksheets
~~~

See the annotated [repository map](REPOSITORY_MAP.md) for the intent of each area.

## How to use each module

Every module follows a repeatable learning loop:

1. Read the mental model and terminology.
2. Inspect the diagram and explain it in your own words.
3. Study the Java fragment as design notation, not as executable code.
4. Answer the checkpoint questions before opening the answer key.
5. complete the scenario exercise or assignment.
6. record one misconception that the module corrected.

## API currency note

AI APIs and model catalogs evolve quickly. The repository uses conceptual model aliases such as MODEL_ID in most snippets. The OpenAI chapter identifies the Responses API as the primary model interaction surface and links to official documentation. Before adapting a fragment, confirm the current SDK version, supported Java version, model availability, rate limits, pricing, retention controls, and feature compatibility.

## Start

- Trainers: open [Faculty guide](guides/FACULTY_GUIDE.md), then [Curriculum](CURRICULUM.md).
- Learners: take the [diagnostic assessment](assessments/00-pre-course-diagnostic.md), then begin [Module 1](modules/01-generative-ai-foundations/README.md).
- Reviewers: inspect the [coverage matrix](COVERAGE_MATRIX.md).

## Sources

Provider-specific facts in this repository link directly to official documentation. Conceptual explanations are intentionally provider-neutral.

- [OpenAI Java API library](https://developers.openai.com/api/reference/java/)
- [OpenAI Responses API reference for Java](https://developers.openai.com/api/reference/java/resources/responses/)
- [OpenAI structured outputs guide](https://developers.openai.com/api/docs/guides/structured-outputs)
- [OpenAI moderation guide](https://developers.openai.com/api/docs/guides/moderation)
- [OpenAI data controls](https://developers.openai.com/api/docs/guides/your-data)

## License

Course content is shared under [CC BY 4.0](LICENSE.md). Product names and trademarks belong to their respective owners.
