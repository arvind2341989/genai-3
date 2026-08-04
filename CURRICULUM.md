# Two-Week Curriculum

## Delivery model

- Duration: 10 training days
- Suggested time: 6 hours per day
- Format: concept briefing, guided analysis, snippet walkthrough, group exercise, assessment
- Java baseline: Java 17 language concepts, Core Java only
- Implementation policy: snippets are illustrative and incomplete by design

## Daily schedule

| Day | Modules | Main outcome | Classroom evidence |
| --- | --- | --- | --- |
| 1 | 01–02 | Explain GenAI and connect it to Java thinking | Concept map and diagnostic discussion |
| 2 | 03 | Explain tokens, context, transformers, and uncertainty | Token-budget worksheet |
| 3 | 04 | Design clear, testable prompts | Prompt improvement portfolio |
| 4 | 05–06 | Sketch an API boundary and typed output flow | Interface and record design |
| 5 | 07 | Explain embeddings and similarity search | Manual ranking exercise and mid-course test |
| 6 | 08 | Design a grounded RAG pipeline | Chunking and citation worksheet |
| 7 | 09 | Separate function calling, workflows, and agents | Tool-contract review |
| 8 | 10–11 | Build threat models and evaluation plans | Red-team and eval matrix |
| 9 | 12–13 | Design a production-ready AI feature | Architecture review |
| 10 | 14–15 | Understand multimodal concerns and present capstone | Final exam and design defense |

## Standard six-hour day

| Segment | Duration | Method |
| --- | ---: | --- |
| Retrieval practice | 20 min | Previous-day questions |
| Concept block A | 60 min | Explanation and diagram |
| Guided exercise | 50 min | Pairs or small groups |
| Concept block B | 60 min | Java mapping and trade-offs |
| Scenario workshop | 75 min | Design problem |
| Assessment | 35 min | Quiz or review |
| Reflection and interview drill | 20 min | Oral questions |

Breaks are not included in the six instructional hours.

## Assessment scheme

| Component | Weight |
| --- | ---: |
| Daily knowledge checks | 15% |
| Prompt engineering portfolio | 10% |
| Mid-course assessment | 15% |
| RAG and safety assignments | 20% |
| Capstone design dossier | 30% |
| Final interview-style viva | 10% |

Passing recommendation: 60% overall and at least 50% in safety/security.

## Capstone choices

Teams choose one:

- employee-policy assistant;
- passport application guidance assistant;
- banking FAQ and service navigator;
- campus placement preparation coach;
- airline support knowledge assistant.

The capstone is a design dossier, not a runnable system. Required artifacts are defined in [the capstone brief](assignments/10-capstone-design-dossier.md).

## Prerequisite bridge

Learners needing revision should review:

- interfaces and dependency inversion;
- records/POJOs and JSON mapping;
- checked versus unchecked exceptions;
- collections and streams;
- HTTP request/response fundamentals;
- concurrency vocabulary;
- unit-testing concepts.

The [Java-to-AI bridge](modules/02-java-to-ai-mental-models/README.md) explains how these concepts reappear in AI systems.
