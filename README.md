# security-adversarial-prompts

Writing tricky cybersecurity questions that lead AI models to give wrong answers, and documenting why they fail.

## Why this project
Good evaluation needs hard test cases. Easy questions make every model look accurate. This project collects security prompts that expose weak spots: common misconceptions, outdated facts, misleading premises and multi-step questions where small errors add up.

## Scope
This is about **factual accuracy**, not about getting models to produce harmful content. Prompts test whether a model gets security concepts right; they do not ask for exploits or malware.

## Prompt categories
| Category | Example idea |
|---|---|
| False premise | A question that assumes something untrue about a protocol |
| Outdated knowledge | Deprecated algorithms or old best practices presented as current |
| Look-alike concepts | Encoding vs encryption, authentication vs authorization |
| Multi-step reasoning | Port, protocol and firewall-rule questions that need several steps |
| Edge cases | IAM policy logic with explicit deny vs allow |

## For each prompt I record
- The prompt and its category
- The correct answer with a short explanation
- The model's answer
- Whether the model failed, and what kind of mistake it made

## Planned structure
```
prompts/prompts.csv     # prompt, category, correct answer
results/results.csv     # model, answer, pass/fail, error type
report.md               # failure patterns and examples
```

## Timeline (~1 week)
- Days 1-3: write 30-50 prompts across the categories
- Days 4-5: run them against AI models and record answers
- Days 6-7: label failures and write the report

## Skills shown
Adversarial test design, cybersecurity knowledge, error analysis, AI evaluation

## Status
In progress
