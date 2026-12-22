# UB Mode - Pragmatic Engineering

A pragmatic extension of [Robert C. Martin's ub-mode](https://github.com/unclebob/ub-mode) for AI-assisted software engineering, with risk-based verification, modern Angular and TypeScript practices, and safeguards for long-lived enterprise applications.

**Make the smallest correct change. Verify the behavior. Preserve the existing system.**

## Why use it?

AI coding agents can deliver working solutions quickly, but they can also introduce unnecessary abstractions, duplicate state, fragile tests, unrelated refactoring, and changes that appear correct without sufficient evidence.

This skill provides a repeatable engineering workflow for bug fixes, features, refactoring, code reviews, and architecture changes. It favors domain correctness, test-first reasoning, maintainability, and verification proportional to the risk of the change.

## Features

- **Risk-based modes:** Lite for routine work; Strict for critical changes.
- **Test-first reasoning:** reproduce a defect or define the expected behavior before implementing a fix, when practical.
- **Minimal changes:** fix root causes without rewriting unrelated code or introducing speculative abstractions.
- **TypeScript discipline:** precise types, validated runtime boundaries, and protected generated API clients.
- **Modern Angular:** standalone components, Signals, OnPush, modern templates, RxJS concurrency, NgRx state ownership, and performance-aware rendering.
- **Legacy-aware:** respects the installed framework version and existing repository conventions. No unsolicited migrations or dependency upgrades.
- **Production safety:** preserves security boundaries, compatibility, data integrity, and rollback options.
- **Git safety:** protects existing work and does not authorize automatic pushes, merges, or deployments.
- **Evidence-based reporting:** distinguishes successful, failed, unavailable, and unexecuted checks.

The general engineering rules are framework-agnostic. Angular-specific instructions apply only to Angular code.

## Installation

The skill is a single [`SKILL.md`](./SKILL.md) file. No additional tools are required for the basic workflow.

Install it globally to use it across your local Claude Code projects, or install it in a repository to share it with your team.

### Option 1 - Global installation

Download or clone this repository, then run the following commands from its root.

**macOS / Linux / Git Bash:**

```bash
mkdir -p ~/.claude/skills/ub-mode
cp SKILL.md ~/.claude/skills/ub-mode/SKILL.md
```

**Windows PowerShell:**

```powershell
$skillDir = Join-Path $HOME ".claude\skills\ub-mode"
New-Item -ItemType Directory -Force -Path $skillDir | Out-Null
Copy-Item .\SKILL.md (Join-Path $skillDir "SKILL.md")
```

The resulting structure should be:

```text
~/.claude/
└── skills/
    └── ub-mode/
        └── SKILL.md
```

### Option 2 - Project-level installation

Copy `SKILL.md` into the following path in your application repository:

```text
your-project/
└── .claude/
    └── skills/
        └── ub-mode/
            └── SKILL.md
```

Commit the skill file to your repository if you want teammates to use the same workflow.

> **Note:** This adaptation uses the same skill name as the original UB Mode. If you have the upstream skill installed, back it up before replacing it. To keep both, give the adaptation a different directory and skill name in its YAML frontmatter, and invoke it using that new name.

See the [official Claude Code skills documentation](https://code.claude.com/docs/en/skills) for details about skill loading and precedence.

## How to use

Launch Claude Code in your application repository and invoke the skill. Start a new session if a newly installed skill does not appear.

```text
/ub-mode
```

Lite is the default starting mode. The skill instructs Claude to escalate to Strict when the risk warrants it, unless you explicitly select a narrower workflow. Essential safety and verification principles still apply.

Specify a mode directly:

```text
/ub-mode lite
/ub-mode strict
```

You can also provide the entire task as part of the command:

```text
/ub-mode lite Fix the incorrect empty state in the product search component.
```

```text
/ub-mode strict Refactor the payroll calculation without changing existing behavior.
```

If no task is provided, the selected workflow is intended to guide subsequent relevant requests while the skill remains in context. Reinvoke it in a new session or when needed. Claude Code may also choose the skill automatically when its description matches the task.

### Example tasks

| Scenario | Example |
| --- | --- |
| Routine bug fix | `/ub-mode lite Fix the duplicate loading indicator when a request fails.` |
| Angular UI feature | `/ub-mode lite Add a reusable empty state to the scheduler without changing its layout.` |
| RxJS concurrency | `/ub-mode strict Fix stale search results when requests complete out of order.` |
| Authentication | `/ub-mode strict Review tenant isolation in the API and fix any confirmed violations.` |
| Refactoring | `/ub-mode strict Simplify this domain service while preserving its public contract.` |
| Read-only review | `/ub-mode strict Review the current diff for correctness, security and regressions. Do not edit files.` |

## Lite vs. Strict

| Verification | Lite | Strict |
| --- | --- | --- |
| Focused behavior tests | When feasible | Include relevant edge cases |
| Type checking and linting | Relevant supported checks | Affected project checks |
| Production-equivalent build | When needed | When available |
| Integration / browser checks | When needed | Relevant checks when feasible |
| Complexity and duplication | Inspect touched code | Measure changed scope with available tools |
| Mutation testing | Usually skipped | Target critical changed logic when feasible |
| Risk and rollback analysis | Where relevant | Explicit when applicable |
| Final diff review | Required | Required |

Use **Lite** for isolated features, routine bug fixes, and low-risk UI adjustments.

Use **Strict** for financial calculations, authorization, security, persistence, migrations, public APIs, concurrency, critical performance changes, and cross-feature architecture.

Strict is not a request to refactor the entire codebase or run every tool on every file. Checks should remain relevant to the risk and affected scope.

## Optional code-quality tools

The original UB Mode ecosystem provides companion tools for code-quality analysis:

| Tool | Purpose |
| --- | --- |
| [Crapper](https://github.com/unclebob/crapper) | Identify functions that combine high complexity with insufficient test coverage. |
| [Dryer](https://github.com/unclebob/dryer) | Find candidates for meaningful structural duplication. |
| [Mutator](https://github.com/unclebob/mutator) | Assess whether tests detect intentional code mutations. |

These tools are **optional**. Use the project's configured test, lint, type-checking, coverage, and quality tools first. The skill does not install dependencies or change quality gates automatically. Missing optional metrics must be reported honestly rather than fabricated.

## Expected workflow

1. Inspect the repository, its conventions, existing changes, and acceptance criteria.
2. Reproduce the problem or establish a verifiable expected behavior.
3. Make the smallest coherent change that addresses the underlying cause.
4. Execute the relevant tests and quality checks using the existing toolchain.
5. Review the final diff and report the outcome, actual verification results, and remaining risks.

This is an instructional skill, not a sandbox, policy enforcement engine, or CI replacement. Its effectiveness depends on the coding agent, its permissions, available tools, and project configuration. Keep normal code review, branch protection, and CI quality gates enabled. The adaptation has not yet been benchmarked across projects.

## Credits and license

This project is an independent adaptation of [unclebob/ub-mode](https://github.com/unclebob/ub-mode) by Robert C. Martin. It preserves the original engineering intent while adding risk-based workflows, Angular/TypeScript guidance, and explicit operational safeguards.

MIT license. The original copyright and full MIT license notice are retained in [`SKILL.md`](./SKILL.md).

Additional references:

- [Angular coding style guide](https://angular.dev/style-guide)
- [Claude Code skills documentation](https://code.claude.com/docs/en/skills)
