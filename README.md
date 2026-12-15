# yo

How I work with AI agents (Claude Code, Codex, Cursor…), ready to take to any computer.

## Install

```bash
npx skills add mnlt/yo -g
```

Needs Node. Pick the agent installed on that computer. Then, as the first message: "use yo" (or `/yo` in Claude Code).

Without Node: ask the agent to "clone github.com/mnlt/yo and copy its skills into your skills folder".

## What's inside

- `skills/yo`: the core. Invoke it at the start.
- `skills/harness-review`: reviews how an AI product is built.
- `skills/change-receipt`: turns a code change into a plain-language receipt I can approve without reading code.
- `learnings.md`: the record of failures.

## Routine

- At the end of a session or a test: if something went wrong, add a line to `learnings.md`.
- If a lesson repeats twice: it moves into the core as a warning.
- With each new model: delete whatever is no longer needed.
