# Prompt Patterns — Cheat Sheet

## Minimal contract

~~~text
Objective:
Trusted context:
Untrusted input:
Constraints:
Abstain when:
Output:
Evaluation criteria:
~~~

## Improvement questions

- Can the task be stated in one sentence?
- Is the audience defined?
- Are constraints compatible?
- Is data separated from instructions?
- Can the output be parsed/checked?
- Is missing evidence handled?
- Does the prompt leak sensitive content?
- Does a test set cover normal and adversarial cases?

## Avoid

- “Be 100% accurate.”
- “Never hallucinate.”
- security rules that exist only in prompt text;
- fake citations;
- private chain-of-thought requests;
- examples with credentials or real personal data;
- unlimited history.
