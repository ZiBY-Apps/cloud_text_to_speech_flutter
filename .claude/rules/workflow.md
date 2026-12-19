---
description: "Decisions, planning questions, dev-orchestrate, diagnostic commands"
---

# Workflow

## Decisions

- Do not change an approved decision on your own. If you think a decision is wrong, tell the user.

## Planning of non-trivial changes

- Call the skill `mattpocock-skills:grilling` yourself before a plan when:
  - the user describes a new feature, an architecture idea, or a refactoring;
  - the requirements are ambiguous or have several interpretations;
  - the change touches several layers (UI, services, database) or has irreversible effects (data migration, schema, public API).
- Do not call it for typing fixes, typos, cosmetics, or a local edit in one file.
- Ask one question at a time with `AskUserQuestion`. Wait for the answer. Explore the codebase between the questions.
- Write each question and each option in plain language. Make each option clear without the code.
- When you call `openspec-explore`, call `mattpocock-skills:grilling` too.
- After the questions, do not write code. Write the result as an OpenSpec change: `openspec-propose` for a feature, `openspec-propose-fix` for a bug fix.

## Dev orchestrator

- In the main context, run each code-changing task through the skill `dev-orchestrate:dev-orchestrate`: feature, bug fix, refactoring, test edit, OpenSpec change. Call the skill yourself.
- Give the orchestrator the task with its done criteria.
- Do not edit code in the main context.
- Do not call the orchestrator for a task that changes no code: a question, code reading, a documentation edit.

## Processes

- Run read-only diagnostic commands (`ps`, `top`, `lsof`) without a question.
