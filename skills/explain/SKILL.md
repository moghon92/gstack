---
name: explain
description: "Explain how a piece of code works and why it is that way, from the code and from the record (commits, PRs, ADRs). Usage: /explain <target> [how|why]; default both."
disable-model-invocation: true
---

# Explain

`/explain <target> [how|why]`. The target is a file, module, symbol, feature or question ("where should retries live?"). With no mode, run both.

If the target is ambiguous, state your reading of it and go ahead; the user can redirect.

## 1. Spawn read-only subagents

Run the requested modes as subagents in parallel. Both are **read-only**: they change no files. Give each the target, the glossary path `.gstack/GLOSSARY.md`, and its brief.

**How it works**
> You are writing an architectural explanation for a senior engineer who is new to this area. Explore the code and write what they need to work in it confidently: the mental model in a few sentences, the main modules and seams and what each hides, the runtime flow for the main path with `file:line` references, where state lives and who changes it, and the invariants that hold. If the question is about placement ("where should this live", "which module owns this", "is this the right layer"), answer it directly with the reason. Use the glossary's terms exactly.

**Why it's this way**
> Answer from the record, not the code. Read the commits and pull requests that introduced the target and each later change that shaped it (`git log -L`, `git log --follow`, `git blame`, and the PR discussion via `gh` if it's available), and the ADRs in `.gstack/adr/`. Cite what the authors wrote, with the commit or PR and its author. Mark your own inferences as inferences. List the questions the record does not answer.

## 2. Present

Show the results under these headings, lightly edited for clarity but not rewritten:

- `## How it works`
- `## Why it's this way`: keep the hedges and "inferred" markers exactly as written.
- `## Not in the record`: what the history doesn't answer. Suggest who might know (frequent authors of the area) or which decision is worth an ADR.

Drop the sections for a mode that wasn't run.
