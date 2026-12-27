---
name: seedcreate
description: "Use when asked to seed, scaffold or bootstrap a new project skeleton. Writes a seed.md plan and placeholder functions. Do NOT use for implementing business logic; use seedgrow."
license: MIT
metadata:
  author: shisiradhikari
  tags:
    - scaffolding
    - planning
    - project-setup
---

# Seedcreate

Create a usable project scaffold that makes the shape and connections of the system clear without implementing its business logic. The central workflow is a deliberate two-stage handoff: first invest in a thorough project plan and durable specification; then generate the scaffold from that specification with minimal repeated analysis. This separates high-value design reasoning from mechanical scaffold work, enabling the planning to be done once and the scaffold to be produced by a lower-cost implementation pass when the platform supports model selection. Never sacrifice correctness or silently delegate missing decisions to the scaffold pass.

## Purpose

Turn a project idea into a reviewed plan (`seed.md`) and a connected skeleton whose business functions are visible placeholders. The `seedgrow` skill implements those placeholders later.

## Prerequisites

- A project description. The language and framework must be stated or agreed with the user.
- Write access to the project folder.
- The chosen language's runtime and package manager, needed only to run the checks in step 4.

## Instructions

### Core workflow: plan, then scaffold

Treat planning and scaffold generation as distinct responsibilities, even when one model performs both in sequence.

1. **Plan (deep reasoning):** Understand the request, inspect the existing repository, resolve consequential questions, and design the project before writing scaffold files. Develop a coherent specification of purpose, users, capabilities, chosen stack/runtime, architecture, modules, data model, integrations, workflows, operation contracts, validation and error boundaries, nonfunctional constraints, assumptions, unresolved questions, and deferred business rules. Think through the important workflows end-to-end and identify dependencies, edge cases, state transitions, and implementation order. Do not confuse a list of desired features with an implementable design.
2. **Make the plan durable:** Record the decisions and detailed contracts in root-level `seed.md` (see Section 3). It is the source of truth for the scaffold and future implementation. Ensure it contains enough information that a separate code agent can build the structural project without repeating discovery or inventing business semantics. Clearly mark decisions, assumptions, and open questions separately.
3. **Scaffold (execution):** Create the project structure and structural code directly from the approved plan and `seed.md`. Follow the selected framework's conventions, connect the modules, add precise comments and placeholders, and verify the resulting project. Do not re-open settled architecture decisions, expand scope, or implement business behavior in this phase. If the plan is insufficient or contradictory, stop and identify the exact gap; resolve it in the plan before continuing rather than guessing.

When multiple models or agents are available, use a higher-capability reasoning model for the planning stage and a lower-cost model for scaffold execution. Pass the complete `seed.md` and any necessary repository/context summary to the scaffold agent. The scaffold agent should not need the full discovery transcript. If model selection or delegation is unavailable, perform the same stages sequentially and preserve the handoff in `seed.md`.

### 1. Gather project requirements

Before writing files, establish enough detail to scaffold correctly. Ask concise questions for missing essentials, especially:

- Project purpose, users, and essential capabilities.
- Language and framework. **If either is unspecified or ambiguous, ask the user; do not choose or lock them silently.**
- Runtime/platform, package manager, database or external services, and deployment target when relevant.
- Required integrations, conventions, tests, and existing repository constraints.

Do not ask again for details the user has already provided. For broad requests, ask only the decisions that materially affect the scaffold. Do not start generating the project until the language/framework choice is clear. If a repository exists, inspect it first and preserve its conventions; do not overwrite user work.

Summarize the agreed scope and architecture briefly before substantial file creation. If the user asks to proceed with incomplete details, identify the consequential assumptions and get agreement rather than silently locking project decisions.

### 2. Define the scaffold boundary

Implement project infrastructure needed to make the skeleton coherent and runnable: directory structure, dependency manifests, basic configuration, domain/data models, route or command registration, interfaces, dependency injection/wiring, and minimal startup entry points. Add conventional tests and examples where they help establish the intended architecture.

For each business operation, create a function/method with the correct name, parameters, types, and return type. Its body must remain an unmistakable placeholder (such as `raise NotImplementedError` or the language's equivalent). Do not add business rules, fake-success responses, guessed defaults, or partial implementations.

Configuration and structural code may be functional where necessary to start the application or demonstrate routing/wiring. Keep this infrastructure minimal and distinguish it from business behavior. Do not add secrets or real credentials. Use environment-variable names and safe example configuration only.

At the top of every authored source file, add a structured module/file header that another AI or developer can use without first tracing imports. State the file path or role, purpose, main responsibilities, connections to callers/callees or data flow, and what is structural versus still deferred. Use the language's normal docstring/comment format; for HTML or Vue files, place the header where it remains valid markup. For manifests or formats that do not support comments, document their role in `seed.md` instead.

Add an informative docstring or function comment for **every authored function and method**, including placeholders, route handlers, dependency providers, callbacks, lifecycle hooks, and tests. Treat the comment as a handoff to a code agent implementing the function later: explain its responsibility and boundary, the meaning and preconditions of important inputs, output meaning, key callers/callees and dependencies, relevant side effects and failure behavior, and any unresolved decisions that must not be guessed. Scale detail to complexity: keep trivial helpers brief, but make service operations, routes, lifecycle hooks, and placeholders explicit enough to implement without tracing the entire codebase. Avoid merely paraphrasing the name or narrating obvious syntax. Use Python docstrings or language-appropriate JSDoc/comments. For a placeholder, put the docstring immediately inside the function, followed only by the explicit placeholder error—documentation does not count as business implementation. Keep comments consistent with `seed.md`.

Add short structural/logic comments around non-obvious sequences such as request/data flow, dependency wiring, validation boundaries, resource cleanup, branching, error mapping, and state transitions. Explain why the steps connect and what they hand off, not what an obvious line of syntax says. Do not use comments to invent or implement deferred business rules. Put complete contracts, rationale, and complex pseudocode in `seed.md`; keep source comments accurate and consistent with it.

For nontrivial mathematical, algorithmic, or otherwise complex logic, do not implement it. Write clear pseudocode or an algorithm outline in `seed.md`, including inputs, outputs, invariants, edge cases, and dependencies.

### 3. Write `seed.md`

Create a root-level `seed.md` as the authoritative scaffold specification. Before writing it, read [references/seed-template.md](references/seed-template.md) in this skill's folder and use its headings and order. Replace every `<...>` value and remove the template's instructions. Include:

1. **Plan and project decisions:** purpose, users, essential capabilities, selected language/framework/runtime, major design decisions, nonfunctional constraints, and explicit assumptions. Separate confirmed decisions, assumptions, and open questions; explain consequential trade-offs briefly so a later scaffold agent does not need to repeat design exploration.
2. **Directory/file map:** each important file's responsibility and how the pieces relate.
3. **Architecture and connections:** module boundaries, dependency direction, route-to-service-to-model flow, external integrations, and error boundaries.
4. **Function contracts:** for every placeholder function/method, document its location and purpose, inputs and validation expectations, output/return shape, errors or failure behavior, dependencies, side effects, and callers/callees. Make unspecified behavior explicit as an open question rather than inventing semantics.
5. **Workflow and data flow:** explain the end-to-end request/job/event lifecycle step by step, from entry point through transformations and persistence/integrations to response/output. Cover important success and failure paths, relevant state transitions, ownership, and boundaries between modules.
6. **Deferred logic:** pseudocode/algorithm for complex logic that will be implemented later, with edge cases and constraints.
7. **Run and verify:** setup, configuration variables, commands to run the skeleton, and checks/tests available at this stage.
8. **Next implementation steps:** an ordered plan for implementing the documented functions and tests in later changes.

Keep `seed.md` consistent with actual filenames and signatures. It must be a sufficient, durable handoff: a separate scaffold agent should be able to build the structure, types, wiring, and placeholders from it without redoing project analysis. Prefer explicit, testable contracts; flag unknowns instead of presenting guesses as decisions. If a choice is essential to a coherent scaffold, resolve it during planning or ask the user; do not defer it silently to scaffold generation.

### 4. Verify and hand off

Run available formatting, type, lint, and test checks appropriate to the selected stack. Verify the app can at least load/start when practical, and confirm that unimplemented business functions fail visibly rather than pretending to work. Resolve scaffold errors without crossing into business logic.

Summarize what was created, what remains intentionally unimplemented, and the exact next step for implementing logic. Do not create Git commits unless the user explicitly asks. A later implementation commit is a development stage, not permission to commit automatically. If a commit is requested, follow the applicable Git attribution and repository instructions.

## Examples

```text
/seedcreate an inventory API in Python with FastAPI and PostgreSQL
```

Expected result: `seed.md`, the project files and connected routes, with business functions left as placeholders:

```python
def reserve_stock(item_id: int, quantity: int) -> Reservation:
    """Reserve stock for an order. See the contract in seed.md, section 4."""
    raise NotImplementedError
```

If the request names no language or framework, ask before creating files.

## Limitations

- Does not implement business logic or complex algorithms.
- The skeleton is only as good as the answers behind it; open questions stay open in `seed.md`.
- Startup and tests cannot be verified if the required runtime or services are unavailable. Report this instead of claiming success.

## Troubleshooting

| Error | Cause | Solution |
|---|---|---|
| The plan is contradictory or incomplete | A decision was missed during planning | Stop, correct `seed.md`, then continue the scaffold |
| The target folder already has files | An existing project is present | Inspect it, keep its conventions and do not overwrite user work |
| The app does not start | Dependency, configuration or wiring error | Fix the structure only; do not add business logic to make it start |
