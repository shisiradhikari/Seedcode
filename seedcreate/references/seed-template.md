# <Project name>: seed plan

<!-- Replace every <...> value. Keep all section headings and their order.
     If a section does not apply, write "Not applicable" and the reason.
     Put unknowns under "Open questions"; never present a guess as a decision. -->

## 1. Plan and project decisions

- **Purpose:** <what the project does and why>
- **Users:** <who uses it>
- **Essential capabilities:** <list>
- **Language / framework / runtime:** <names and versions>
- **Package manager:** <name>
- **Database and external services:** <list, or none>
- **Nonfunctional constraints:** <security, performance, deployment>

### Confirmed decisions

| Decision | Reason and trade-off |
|---|---|
| <decision> | <reason> |

### Assumptions

- <assumption, and what changes if it is wrong>

### Open questions

| ID | Question | Functions affected | Answer |
|---|---|---|---|
| Q1 | <question> | `<function>` | Unanswered |

## 2. Directory and file map

| File | Responsibility | Connects to |
|---|---|---|
| `<path>` | <responsibility> | `<path>` |

## 3. Architecture and connections

- **Module boundaries and dependency direction:** <description>
- **Route-to-service-to-model flow:** <description>
- **External integrations:** <description>
- **Error boundaries:** <where errors are caught and mapped>

### Data models

| Model | Fields and types | Relationships and constraints |
|---|---|---|
| `<Model>` | <fields> | <constraints> |

## 4. Function contracts

Repeat this block for every placeholder function or method.

### `<function signature>`

- **Location:** `<path>`
- **Purpose:** <responsibility and boundary>
- **Inputs and validation:** <meaning, types, preconditions>
- **Output:** <return type and meaning>
- **Errors:** <condition and resulting error>
- **Dependencies:** <services, repositories, clients>
- **Side effects:** <writes, calls, events, or none>
- **Callers / callees:** <list>
- **Open questions:** <question IDs, or none>
- **Status:** Deferred

## 5. Workflow and data flow

Repeat this block for each important workflow.

### <Workflow name>

1. <entry point>
2. <validation and transformation>
3. <persistence or integration>
4. <response or output>

- **Failure paths:** <condition and result>
- **State transitions:** <from and to, or none>

## 6. Deferred logic

Repeat this block for each complex algorithm.

### <Algorithm name>

- **Used by:** `<function>`
- **Inputs / outputs:** <description>
- **Invariants:** <what must always hold>
- **Edge cases:** <list>

```text
<pseudocode>
```

## 7. Run and verify

- **Setup:** `<command>`
- **Start:** `<command>`
- **Test:** `<command>`
- **Lint / type check:** `<command>`

| Environment variable | Purpose | Safe example |
|---|---|---|
| `<NAME>` | <purpose> | `<example, never a real secret>` |

## 8. Next implementation steps

List functions in dependency order, one small task per line.

1. [ ] `<function>` in `<path>`: test <behavior to cover>
