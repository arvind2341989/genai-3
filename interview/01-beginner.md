# Beginner Interview Questions

## 1. What is generative AI?

Generative AI produces new content such as text, code, images, or audio from learned patterns. Its outputs are probabilistic candidates and require application controls appropriate to the risk.

## 2. How is generative AI different from traditional programming?

Traditional programs execute explicit rules; a generative model predicts output from learned parameters. A production application combines both: model generation inside deterministic authorization, validation, and workflow code.

## 3. What is an LLM?

A large language model is a model trained on large text/token datasets to predict and generate language. “Large” generally refers to scale of data, computation, and parameters, not guaranteed correctness.

## 4. What is a token?

A token is a model-specific unit of text processing, possibly a word, fragment, punctuation, or whitespace pattern. Token count affects context capacity, latency, and cost.

## 5. What is a context window?

The context window is the maximum token capacity available to a model request and its relevant state/output under that API. Instructions, user input, history, evidence, tool schemas/results, and output compete for it.

## 6. What is a prompt?

A prompt is the runtime instruction and context supplied to a model. A useful prompt states the task, trusted context, constraints, abstention behavior, output contract, and quality criteria.

## 7. What is inference?

Inference is using a trained model to produce or score output. It differs from training, where learned parameters are adjusted.

## 8. What is temperature?

Temperature is a sampling control that generally changes output variation. It is not a factuality or intelligence setting; choose it through task evaluations.

## 9. What is hallucination?

Hallucination is plausible content not supported by reliable evidence. Controls include grounding, tools for exact/current facts, abstention, validation, and human review.

## 10. What is grounding?

Grounding connects model output to trusted context or sources. A grounded system should verify that cited evidence was actually supplied and permitted.

## 11. What is prompt engineering?

It is designing and testing instructions, constraints, examples, and output requirements. It includes versioning and regression evaluation, not just rewriting wording.

## 12. What is context engineering?

It is selecting, ordering, delimiting, and budgeting runtime information such as history, evidence, tools, and user state. It is broader than the text of the prompt template.

## 13. What is zero-shot prompting?

The model receives instructions without worked examples. It is compact but may be insufficient for ambiguous classifications or specialised formats.

## 14. What is few-shot prompting?

The prompt includes representative input/output examples. It can clarify a pattern but consumes context and may bias the model toward incomplete examples.

## 15. What is an embedding?

An embedding is a numeric vector representation used to compare semantic similarity. Similarity does not prove truth, permission, or freshness.

## 16. What is vector search?

Vector search retrieves nearby vectors according to a similarity or distance metric. It is useful for paraphrases but often combined with metadata filters and keyword search.

## 17. What is RAG?

Retrieval-augmented generation retrieves relevant external content and supplies it during generation. It does not retrain the model.

## 18. What is structured output?

Structured output constrains a model response to a machine-readable contract, commonly a schema. The application must still validate business rules and evidence.

## 19. What is function calling?

The model proposes a named tool/function and arguments; the application validates, authorizes, executes, and returns the result. The model does not directly gain Java method authority.

## 20. What is an AI agent?

An agent uses a model to choose variable steps and tools toward a goal within a loop. It needs strict tool scope, budgets, stop rules, approvals, and monitoring.

## 21. When should GenAI not be used?

When exact deterministic rules solve the task, evidence cannot be verified, risk is unacceptable, necessary data cannot be used safely, or the cost/latency does not justify value.

## 22. Why is fluent output not proof of correctness?

The generation objective favours plausible sequences, and confident language can be unsupported. Correctness requires evidence, validation, or external checks.

## 23. What is a model parameter?

A learned numeric weight inside the model. It is different from runtime configuration such as maximum output tokens or temperature.

## 24. What is multimodal AI?

It processes or generates more than one modality, such as text and images or audio. It introduces format, consent, privacy, accessibility, and provenance concerns.

## 25. What is an evaluation dataset?

A versioned collection of representative inputs, expected behavior, tags, and scoring criteria used to compare prompts, models, retrieval, and safeguards.
