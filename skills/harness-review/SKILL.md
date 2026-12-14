---
name: harness-review
description: Reviews how an AI product is built (prompts, tools, feedback, memory, evals) and points out what is good, what is scaffolding that will expire, and what is missing. Use it when entering a repo that calls a model.
---

# Reviewing the harness of an AI product

## When

- When starting work in a repo that calls an AI model: Anthropic, OpenAI or other SDKs, prompts in files, `claude -p`, MCP servers, agents. If you detect it, offer the review in one line before starting the task. Don't run it unless the user says yes, or asked for it.
- When the user asks to review how an AI product is built.

## Core idea

The harness is everything around the model. Some parts gain value with each new model (good tools, good feedback, a good verifier, good instructions) and others expire (scaffolding: rules and workarounds for what the model can't do well yet). For each part, always ask: who controls this, the harness or the model? What the harness decides on the model's behalf is usually scaffolding.

## Step 1: explore

Find, with file and line:
- The prompts and where they are assembled.
- Each model call: which model, which effort, which output format.
- The tools or action format the model can use.
- The code that reads and corrects the model's answers.
- The evals and tests, and whether they can be run.
- The telemetry on what users accept, undo or ask for.

## Step 2: review part by part

For each row, say what is there, who controls it, and a verdict: good, scaffolding, missing or not applicable.

| Part | What to look at |
| --- | --- |
| System prompt / instructions | Does it give the goal, context and what counts as done, with principles rather than recipes? |
| Tools (action space) | Can the model do what the task requires? Are they clearly described, with enforced output format where needed? |
| Execution environment | Where do actions run and where does state live? Can things be undone? |
| Observations / feedback | Does the model see the result of what it does, or does it act blind? |
| Context engineering | Who decides what goes into the context? Are there heuristics choosing for the model? |
| Memory | What persists between turns and sessions, and who decides what is kept? |
| Guardrails / permissions | What does it do on its own and what needs approval? Is reversibility the criterion? |
| Verifier / evaluator | Does someone other than the generator judge the result within the task, with concrete criteria? |
| Agent loop / orchestration | Is there a loop of act, observe and correct, or is it a single answer? |
| Evals (outside the harness) | Do they measure what the user sees or only the format? Do they cover each patch rule? |
| Reward / feedback signals | Is what happens in the real world captured, and does it feed the evals? |

## Step 3: hunt for scaffolding

Typical signs:
- Code that corrects or completes the model's output after receiving it.
- Format repair and retries for malformed answers.
- Loose rules in the prompt tied to a specific failure.
- The harness choosing what information the model sees, using heuristics.
- A small model or low effort compensated with many rules.

For each one, apply two tests: if the model were ten times better tomorrow, would this be worth more or less? Is there an eval proving it is still needed?

## Output

1. A three-line verdict.
2. The table of parts, with file and line for each finding.
3. The list of scaffolding found.
4. Three actions, ordered from cheapest to most valuable.
5. What you could not run or check.

Don't change code unless asked.
