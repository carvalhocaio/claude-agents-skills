# claude-agents-skills

A curated collection of Claude Code **agents** and **skills** for software engineering projects. Drop the `.claude/` directory into any project to get a fully wired AI-assisted development workflow.

## What's included

```
.claude/
├── agents/
│   ├── tech-lead.md
│   ├── backend-engineer.md
│   └── frontend-engineer.md
└── skills/
    ├── commit/
    ├── review/
    ├── security-review/
    ├── test/
    ├── pr-description/
    ├── changelog/
    ├── docs/
    ├── python-conventions/
    ├── nextjs-conventions/
    └── api-conventions/
```

## How to use in your project

Copy the `.claude/` folder to the root of any project:

```bash
cp -r .claude/ /path/to/your-project/
```

Skills and agents are immediately available in Claude Code. Convention skills activate automatically based on the files you're editing — no configuration needed.

---

## Task workflow

### Implementation (automatic)

For any implementation task, just describe what you want. Claude will automatically invoke `tech-lead`, which plans and delegates to the right agents in order.

```
You: "add JWT authentication to the login endpoint"

  Claude invokes tech-lead automatically
    └─ tech-lead identifies: security-sensitive backend feature
         ├─ backend-engineer  — implements the feature
         ├─ test              — generates tests
         ├─ review            — code quality gate
         └─ security-review   — security gate (auth touches credentials)

  Done. Files are ready, tests pass, no critical findings.
```

When the work is done and you're happy with it:

```
/commit             → stages, suggests a Conventional Commit message, and commits
/pr-description     → generates the full PR description for you to copy
```

### Release (manual)

```
/changelog v1.3.0   → generates the CHANGELOG.md block for the new version
/docs readme        → updates README if the release changes the public API or setup
/commit             → commits the release notes
```

### Key distinction

Everything **up to the commit** is orchestrated automatically by `tech-lead`.  
The **commit, PR description, changelog, and docs** are always manual — they represent intentional decisions about what to ship and when.

---

## Agents

Agents are subagents with a focused role and a fixed tool set. Start complex tasks with `tech-lead` and let it orchestrate the rest. For simple, well-scoped tasks, call specialist agents directly.

### `tech-lead`

**Model:** Opus · **Color:** Red

The orchestrator. Understands task scope, classifies the work, delegates to the right specialist agents in the correct order, and validates quality gates before marking a task complete.

Never writes code, never reviews directly, never commits — it only plans and coordinates.

**Routing table:**

| Task type            | Agents in order                                                          |
| -------------------- | ------------------------------------------------------------------------ |
| New backend feature  | `backend-engineer` → `test` → `review` → `commit`                       |
| New frontend feature | `frontend-engineer` → `test` → `review` → `commit`                      |
| Full-stack feature   | `backend-engineer` → `frontend-engineer` → `test` → `review` → `commit` |
| Bugfix / refactor    | engineer → `test` → `review` → `commit`                                  |
| Security-sensitive   | engineer → `test` → `review` → `security-review` → `commit`             |
| Documentation        | `docs` → `commit`                                                        |
| Release              | `changelog` → `docs` (if needed) → `commit`                             |
| PR                   | `review` (if not done) → `pr-description`                                |

---

### `backend-engineer`

**Model:** Opus · **Color:** Orange

Implements, refactors, and fixes backend code with surgical precision. Detects the project stack automatically and applies the correct conventions for each language.

**Supported stacks:** Python (FastAPI, Pydantic, asyncio, uv) · Go · Node.js/TypeScript

Follows Clean Code, SOLID, and DRY principles. Runs the linter and existing tests after every change. Never commits or pushes — that's the `commit` skill's job.

---

### `frontend-engineer`

**Model:** Opus · **Color:** Yellow

Implements and refactors frontend code focused on Next.js, React, and TypeScript. Reads the existing codebase conventions before touching anything, and never invents a new architecture when one already exists.

Enforces Server Component by default, correct layering (routes / services / lib), clean JSX, accessible markup, and responsive styling. Runs lint and typecheck before finishing.

---

## Skills

Skills are invoked with `/skill-name` in the Claude Code prompt. Most accept an optional `$ARGUMENTS` to narrow scope.

### `/commit`

**Model:** Sonnet · **Color:** Green

Interactive git commit following the [Conventional Commits](https://www.conventionalcommits.org) standard.

- Asks about new untracked files before staging
- Analyzes `git diff --staged` to suggest type, scope, and description
- Supports breaking change footer (`BREAKING CHANGE:`)
- Uses heredoc for multi-line messages
- Never runs `git push`, never skips hooks

```
/commit
```

---

### `/review`

**Model:** Opus · **Color:** Purple

Code review applying Clean Code and SOLID principles. Reports findings grouped by severity.

- 🔴 **Critical** — bugs, regressions, contract breakage
- 🟡 **Warning** — Clean Code / SOLID violations
- 🔵 **Nit** — readability and naming suggestions

Covers Clean Code, SOLID, security (basic), performance (N+1, unbounded ops), and test quality. Ends with a `Summary: X critical · Y warnings · Z nits` line.

```
/review                     # reviews git diff HEAD
/review path/to/file.py     # reviews a specific file
/review HEAD~1..HEAD        # reviews a specific range
```

---

### `/security-review`

**Model:** Opus · **Color:** Red

Dedicated security analysis. Complements `/review` — run both for security-sensitive changes.

Covers injection (SQL, command, XSS, SSTI), authentication and authorization gaps, sensitive data exposure, input validation, weak cryptography, dependency risks, rate limiting, and CORS/headers.

Same severity format as `/review`. Never overlaps with general code quality concerns.

```
/security-review
/security-review src/auth/
```

---

### `/test`

**Model:** Sonnet · **Color:** Indigo

Generates or updates tests for changed code. Detects the project's test framework automatically (pytest, jest, vitest, go test) and follows existing test conventions exactly — naming, fixtures, mocks, assertion style.

Covers happy path, error cases, and boundary conditions. Runs the test suite after saving to confirm everything passes. Never modifies implementation code.

```
/test
/test src/services/user_service.py
```

---

### `/pr-description`

**Model:** Sonnet · **Color:** Blue

Generates a complete Pull Request description from the current branch diff.

Sections: **What was done** · **Why it was needed** · **How it was implemented** · **Main files changed** · **Breaking Changes** (if any) · **Checklist** · **How to test** (if non-trivial).

Empty sections are omitted automatically. Read/copy only — never pushes or opens PRs.

```
/pr-description             # compares against auto-detected base branch
/pr-description main        # compares against main
```

---

### `/changelog`

**Model:** Sonnet · **Color:** Green

Generates or updates `CHANGELOG.md` following the [Keep a Changelog](https://keepachangelog.com) standard, using Conventional Commits types to categorize entries.

Infers the next version using Semantic Versioning (`BREAKING CHANGE` → MAJOR, `feat` → MINOR, rest → PATCH). Inserts the new block below the `[Unreleased]` section without overwriting history. Confirms with the user before saving.

```
/changelog                  # auto-detects range from latest tag
/changelog v1.3.0           # targets a specific version
/changelog v1.1.0..v1.2.0  # targets a specific range
```

---

### `/docs`

**Model:** Opus · **Color:** Cyan

Generates, updates, or removes project documentation. Never documents what doesn't exist in the code — always inspects first.

**Commands:**

| Argument          | What it does                                           |
| ----------------- | ------------------------------------------------------ |
| *(none)*          | Interactive mode: analyzes the project, suggests actions |
| `readme`          | Generates or updates `README.md`                       |
| `new <name>`      | Creates a new doc file (CONTRIBUTING, ARCHITECTURE…)   |
| `update <file>`   | Updates an existing `.md` based on current code        |
| `remove <file>`   | Removes a `.md` file with confirmation                 |
| `audit`           | Reports outdated or missing documentation              |

```
/docs readme
/docs new CONTRIBUTING
/docs audit
/docs update docs/ARCHITECTURE.md
```

---

## Convention skills (auto-loaded)

These skills activate automatically based on file paths — no slash command needed. They inject coding conventions into Claude's context whenever relevant files are being read or written.

### `python-conventions`

**Activates on:** `**/*.py`

Enforces project conventions for Python files: `uv` for package management, `ruff` for formatting and linting, mandatory type hints, `X | None` syntax, async best practices (`asyncio.sleep`, `run_in_executor`), domain-specific exceptions, and FastAPI layering (routes → services → repositories).

### `nextjs-conventions`

**Activates on:** `**/*.ts`, `**/*.tsx` (excluding test/spec files)

Enforces conventions for Next.js/React/TypeScript files: `strict: true` assumed, Server Components by default, `"use client"` pushed to leaf components only, data fetching isolated in `lib/`/`services/`, semantic HTML and accessibility requirements, and mobile-first Tailwind responsive classes.

### `api-conventions`

**Activates on:** `**/routes/**`, `**/router/**`, `**/controllers/**`, `**/handlers/**`, `**/api/**`

Enforces REST API design conventions: kebab-case URLs, plural resource nouns, correct HTTP method usage, standard status codes, camelCase response fields, ISO 8601 dates, monetary values as integer cents, `UPPER_SNAKE_CASE` error codes, and backwards compatibility rules (never remove or rename a response field).

---

## Model assignment rationale

| Model  | Used for                                                                 |
| ------ | ------------------------------------------------------------------------ |
| Opus   | Heavy reasoning: orchestration, implementation, deep review, security    |
| Sonnet | Lighter structured tasks: commits, changelogs, PR descriptions, tests    |
