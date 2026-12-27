---
name: seedgrow
description: "Use when asked to build, finish or implement a seeded project, or when seed.md is mentioned. Fills placeholder functions one at a time. Do NOT use for new projects; use seedcreate."
license: MIT
metadata:
  author: shisiradhikari
  tags:
    - implementation
    - testing
    - project-build
---

# Seedgrow

Finish a seeded project by following its plan. The plan's decisions were already made, so your job is to implement them, not redesign them.

## Purpose

Turn a skeleton made by `seedcreate` into a working project by implementing each contract in `seed.md` with tests.

## Prerequisites

- A `seed.md` file in the project root and the skeleton it describes.
- The project's runtime, dependencies and test command, as listed in `seed.md` under "Run and verify".

## Instructions

### 1. Read and check first

1. Read `seed.md`, then the source files and tests.
2. Run the existing tests and note the starting result.
3. List every function that is still a placeholder, and every open question in `seed.md`.
4. If an open question affects behavior, ask the user before implementing that function. A guess looks like finished work and is hard to spot later. Mark it "blocked" and continue with functions that don't depend on it.

If `seed.md` is missing, stop and suggest running the seedcreate skill first.

### 2. Implement one task at a time

Follow the order under "Next implementation steps" in `seed.md`. For each function:

1. Read its contract and its callers.
2. Check for a behavior test. If there is none, write one from the contract before the code.
3. Implement only that function, plus small private helpers if needed.
4. Run the tests. Fix failures before moving on.
5. Replace a placeholder test only once the real behavior is covered.

### 3. Boundaries

- Keep names, signatures, file structure and dependencies as planned. If the plan is wrong or impossible, explain why and ask.
- Do not weaken, skip or delete a test to make it pass.
- After three failed attempts on the same problem, stop and report the error and what you tried, so the user can take it to a stronger model.
- Do not add features, secrets or Git commits that were not requested.

### 4. Finish

Run all tests and start the app once. Update comments and `seed.md` where they still say "deferred". Then report:

- Done: functions implemented
- Blocked: open questions
- Checks: commands run and their real results
- Review: anything a stronger model should check against `seed.md`

## Examples

```text
/seedgrow
/seedgrow implement only reserve_stock
```

For `reserve_stock`, read its contract, write a failing behavior test, implement the function, then run the tests:

```python
def test_reserve_stock_rejects_quantity_above_available():
    with pytest.raises(InsufficientStock):
        reserve_stock(item_id=1, quantity=999)
```

## Limitations

- Does not redesign the plan or answer open questions on the user's behalf.
- Results depend on how complete the contracts in `seed.md` are.
- Passing tests show that the tested behavior works, not that the whole project is free of bugs.

## Troubleshooting

| Error | Cause | Solution |
|---|---|---|
| `seed.md` is missing | The project was not seeded | Stop and suggest running `seedcreate` |
| `seed.md` and the code disagree | One changed after seeding | Show the difference and ask which is correct |
| Tests fail before any change | Broken setup or an existing bug | Record the starting result and report it before implementing |
| The same problem fails three times | Wrong approach or unclear contract | Stop and report the error and what was tried |
