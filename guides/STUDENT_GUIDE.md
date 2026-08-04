# Student Guide

## What makes this course different

You will not begin by copying an API call. You will learn to state the problem, define the expected output, identify risk, and decide how the result will be checked. The Java fragments are architectural sketches. They intentionally omit dependencies, imports, credentials, networking, and application bootstrapping.

## Study routine

For each chapter:

1. write a five-line summary without looking at the page;
2. redraw the central diagram from memory;
3. explain the Java analogy and where it stops being accurate;
4. answer the checkpoint;
5. add a question to your interview notebook;
6. revise the chapter after 24 hours and after one week.

## How to read snippets

Ask:

- What is the input contract?
- What can fail?
- Which values are trusted?
- Which values came from the model?
- Where is validation performed?
- What should be logged without exposing personal data?
- What would a deterministic test assert?

Do not treat a model response like a return value from a pure Java method. The same request can produce different acceptable outputs, and fluent wording does not establish factual correctness.

## Portfolio

Keep these artifacts:

- prompt iterations with reasons for each change;
- an output schema and validation plan;
- a RAG chunking and retrieval design;
- a threat model;
- an evaluation dataset;
- a capstone architecture decision record;
- written answers to twenty interview questions.
