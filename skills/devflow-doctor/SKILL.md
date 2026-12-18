---
name: devflow-doctor
description: Audit a repository's architecture health, automated guardrails, and AI instruction files to make it cleaner and more reliable for engineers and coding agents. Use when evaluating codebase structure, coupling, broken lint/test loops, bloated AGENTS.md/CLAUDE.md files, or repeated agent friction. Do not use to audit a single PR diff, implement features, or debug a specific bug.
license: MIT
---

# Diagnose codebase & AI readiness

Run a **read-only diagnostic first**, grounded in observed maintenance friction and scaled to the repo's size. Never push extra architectural layers onto a healthy codebase, never read `.env` secret values, and never run untrusted commands.

1. **Architecture & maintainability friction:** Inspect hot-spot modules, entry points, and test discoverability for concrete problems: circular dependencies, high-churn God files, dead code, unused dependencies, competing legacy vs. new patterns (which cause agents to copy old code), or business logic tangled with UI/HTTP/DB/vendor types in ways that actually hurt testing or change isolation.
2. **Automated guardrails & feedback loops:** Inspect project scripts (`package.json`, `Makefile`, `pyproject.toml`, `Cargo.toml`), hooks, and CI. Check whether documented setup, build, lint, typecheck, and targeted test commands exist and work. Flag mechanical rules written only in prose that should be enforced by linters or CI instead.
3. **High-signal agent context:** Inspect `AGENTS.md`, `CLAUDE.md`, `.cursor/rules`, and architecture docs. Flag conflicting instruction files, stale or bloated prose to prune (recommend one lean root `AGENTS.md`, linking `CLAUDE.md` when used), and missing non-obvious repo conventions (exact verify commands, preferred patterns). Skip generic advice models already know.
4. **Session friction (when relevant):** If the user points to repeat mistakes from recent sessions, trace each one to the missing guardrail, coupling, or unclear convention.
5. **Report & apply safely:** If the existing architecture and setup fit the repo well, say so. Otherwise rank findings by **Impact** and **Effort** (`Finding`, `Evidence` with `file:line`, `Impact`, `Effort`, `Recommendation`) and group into `Pass`, `High-impact fixes`, `Prune / Simplify`, and `Optional` with incremental steps. Wait for explicit approval before creating or editing any file.
