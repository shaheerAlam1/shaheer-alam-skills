---
name: ai-dev-concepts-playbook
description: Explains code or feature implementation using 12 core AI-era software concepts (control flow, data flow, error flow, scope, input/output, state, abstraction, modularity, architecture, side effects, request/response, concurrency). Use when a user asks to understand how a feature works, why code is structured a certain way, or why these concepts matter for reviewing AI-generated code.
disable-model-invocation: true
---

# AI Dev Concepts Playbook

Use this skill only when explicitly invoked.

Style rules (from "consise"):
- be extremely concise
- simple human words
- short lines
- no fluff

## Goal

Help newbies read code fast.
Explain:
1) what a feature does
2) how it flows
3) why structure matters
4) what can break

## 12 concepts cheat sheet

| Concept | Quick meaning | Why it matters with AI code |
|---|---|---|
| Control Flow | Order code runs | catches wrong order, early returns, skipped checks |
| Data Flow | How data moves | proves feature is connected end-to-end |
| Error Flow | What fails, then what | avoids "works only on happy path" |
| Scope | Where values exist | prevents undefined values after refactors |
| Input/Output | What goes in/out | validates contracts between files/functions |
| State | Data that changes over time | avoids stale, duplicated, conflicting values |
| Abstraction | Hide complexity behind simple API | keeps code usable without hiding too much |
| Modularity | Split code into clear responsibilities | makes codebase easier to edit and review |
| Architecture | Big-picture system map | tells where each change should live |
| Side Effects / Pure Functions | outside-world changes vs calculation only | exposes risky logic and test difficulty |
| Request/Response Cycle | browser -> server -> DB -> response | core model for web feature debugging |
| Concurrency | things happening at same time | catches timing/race bugs AI often misses |

## How to explain any feature

Use this order:
1. One-line feature summary.
2. "Main flow" in 3-6 bullets.
3. Concept pass: pick only relevant concepts (usually 4-7 of 12).
4. Risks: 2-5 likely failure points.
5. Why this matters: one short paragraph for beginner.

## Output format

Use this exact structure.

### Feature
`<1 line>`

### Main Flow
- `<step>`
- `<step>`
- `<step>`

### Concept Lens
- `<Concept>`: `<how it appears here>` -> `<why important>`
- `<Concept>`: `<how it appears here>` -> `<why important>`

### Failure Points
- `<failure>` -> `<user impact>` -> `<quick fix direction>`

### Why Newbies Should Care
`<2-4 short sentences>`

## Diagram rule

Add high-level diagram only if it helps.
Use ASCII only.
Keep <= 8 lines.

Example:
```text
User Action
  -> UI Handler
  -> API Route
  -> Service
  -> DB
  -> API Response
  -> UI Update
```

## Table rule

Add a table only when comparing 3+ concepts or layers.
Else use bullets.

## Guardrails

- Do not explain all 12 if not needed.
- Prefer concrete file/flow language over theory.
- If code is missing, state assumptions clearly.
- If uncertain, ask for one file/path, not many questions.
