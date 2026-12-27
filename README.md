# Seedcreate and Seedgrow

Two skills to build a software project in two stages:

1. **`seedcreate`** plans the project and creates a skeleton with no business logic.
2. **`seedgrow`** fills in that logic, one function at a time.

The two stages are connected by `seed.md`, a plan file that `seedcreate` writes in the root of your project and `seedgrow` follows.

```
your idea  ->  /seedcreate  ->  skeleton + seed.md  ->  /seedgrow  ->  working project
```

## Why two stages

Planning needs the most careful reasoning. Once the decisions are written down in `seed.md`, the remaining work can be done in small steps without repeating the analysis. This lets you use a stronger model for planning and a lower-cost model for the rest.

## Install

Run these commands from this folder to make both skills available in all your projects:

```bash
mkdir -p ~/.claude/skills
cp -r seedcreate seedgrow ~/.claude/skills/
```

To use them in one project only, copy the folders into that project's `.claude/skills/` instead.

## Usage

### 1. Seed the project

In the folder for your new project, run `/seedcreate` with a description:

```
/seedcreate <describe your project, language and framework>
```

`seedcreate` will:

- Ask about anything important that is missing. It never picks the language or framework for you.
- Write the plan to `seed.md`.
- Create the file structure, configuration, data models, routes and wiring.
- Leave each business function as a visible placeholder, such as `raise NotImplementedError`.
- Run the available checks and confirm the app loads where practical.

### 2. Review `seed.md`

Read the plan before you continue, and answer its open questions. Changes are easiest to make at this point.

### 3. Grow the project

In the same project, run:

```
/seedgrow
```

`seedgrow` will:

- Read `seed.md`, the source files and the tests, then run the existing tests.
- List the remaining placeholders and open questions.
- Implement one function at a time, writing a behavior test first if there is none.
- Run the tests after each function and fix failures before moving on.
- Report what is done, what is blocked, which checks ran and what needs review.

If `seed.md` is missing, `seedgrow` stops and suggests running `seedcreate` first.

## What `seed.md` contains

- Project decisions, assumptions and open questions
- File map and architecture
- A contract for every placeholder function: inputs, outputs, errors and side effects
- Workflow and data flow
- Pseudocode for complex logic
- Commands to run and verify the project
- Ordered steps for implementation

## Rules the skills follow

| `seedcreate` | `seedgrow` |
|---|---|
| Does not implement business logic | Does not redesign the plan |
| Does not guess at missing decisions | Asks when an open question affects behavior |
| Does not overwrite existing work | Does not weaken, skip or delete tests to make them pass |
| Does not add secrets or real credentials | Stops and reports after three failed attempts at the same problem |

Neither skill creates Git commits unless you ask.

## Files

```
.
├── LICENSE
├── README.md
├── seedcreate/
│   ├── SKILL.md
│   └── references/
│       └── seed-template.md
└── seedgrow/
    └── SKILL.md
```

## Evaluation results

Both skills were checked on 2026-12-27 with NVIDIA [SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator) 1.5.0, using its Tier 1 static checks.

| Skill | Required checks | Quality before | Quality after |
|---|---|---|---|
| `seedcreate` | 9 of 9 passed | 87.2 (B) | 100 (A) |
| `seedgrow` | 9 of 9 passed | 87.2 (B) | 100 (A) |

**Fixed in both skills:** shorter descriptions that start with when to use the skill and say when not to, author and tags, and new Purpose, Prerequisites, Instructions, Examples, Limitations and Troubleshooting sections.

**Remaining suggestions, none blocking:**

- The skills are not inside a `skills/` folder. This is a layout convention and does not affect installation.
- The author entry in each skill has no email address. The email is listed below instead.
- `seedcreate` has one low-severity "expand scope" warning. It matches the instruction "Do not re-open settled architecture decisions, expand scope, ...", which forbids expanding scope, so we consider it a false positive.
- Copilot CLI and OpenCode may need a reload or restart to show new or edited skills.

**Not tested:** these scores cover the structure, documentation and security of the skill files. The AI-judged checks, duplicate-content checks (Tier 2) and live agent runs (Tier 3) were not run.

To run the checks again:

```bash
uv tool install 'skillevaluator[security]==1.5.0'
skillevaluator tier1 seedcreate --no-llm -o /tmp/seed-reports/seedcreate
skillevaluator tier1 seedgrow --no-llm -o /tmp/seed-reports/seedgrow
```

## Author

- **Name:** shisiradhikari
- **GitHub:** [shisiradhikari](https://github.com/shisiradhikari)
- **Email:** [shisiradhikari12@gmail.com](mailto:shisiradhikari12@gmail.com)

## License

Released under the [MIT License](LICENSE).
