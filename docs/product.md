# DevFlow

**Understand the codebase. Build with clarity. Ship with confidence.**

AI skills for software engineers. DevFlow is an open-source set of eleven engineering workflows for developers who work with AI coding agents. It gives existing agents repeatable workflows for understanding unfamiliar code, checking repo AI readiness, challenging ideas and plans, reproducing bugs before fixing, catching real regressions, and handing work over cleanly.

Coding agents can already generate a plan, summarize a diff, or draft a PR. The difference is what they inspect and verify before answering. DevFlow packages senior engineering habits into short, single-file Markdown workflows that work in any repository and any Agent Skills-compatible editor.

## Design principles

- **Work alongside native IDE commands, don't duplicate them.** Native `/plan` and `/review` are optimized to be fast and agreeable. DevFlow adds pre-build scrutiny (`/devflow-challenge`), read-only audits that separate bugs and missed requirements from style feedback (`/devflow-audit`), optional repo readiness checks (`/devflow-doctor`), and the workflows native IDEs skip (`explain`, `learn`, `ticket`, `debug`, `test`, `simplify`, `ship`, `handoff`).
- **Zero setup, zero lock-in.** No init wizard, no required tracker config, no repo scaffolding, and no dependencies between skills. Every skill works standalone on code, diffs, or plans created anywhere.
- **Single-file and lightweight.** Each `SKILL.md` is self-contained with no extra reference folders or hidden scripts, so agents never miss rules and humans can audit any skill in seconds.
- **Evidence over guesses.** Skills inspect real callers, tests, contracts, and checks first, stay read-only unless approved, redact secrets, and state clearly what was not verified.

## The eleven skills

All eleven skills ship today across three stages of engineering work:

| Stage | Skills | Purpose |
|---|---|---|
| **01. Understand & Prepare** | [Explain](../skills/devflow-explain/SKILL.md), [Learn](../skills/devflow-learn/SKILL.md), [Challenge](../skills/devflow-challenge/SKILL.md), [Doctor](../skills/devflow-doctor/SKILL.md) | Walk through code or diffs in plain English; learn unfamiliar repos with exercises; pressure-test ideas or native `/plan` outputs; audit codebase architecture health, guardrails, and `AGENTS.md` hygiene. |
| **02. Scope, Debug & Verify** | [Ticket](../skills/devflow-ticket/SKILL.md), [Debug](../skills/devflow-debug/SKILL.md), [Test](../skills/devflow-test/SKILL.md), [Simplify](../skills/devflow-simplify/SKILL.md) | Write clean tickets or small end-to-end slices; reproduce bugs with a failing check before guessing; test real user/caller behavior; trim duplicate code and wrappers with before/after checks. |
| **03. Audit, Ship & Handoff** | [Audit](../skills/devflow-audit/SKILL.md), [Ship](../skills/devflow-ship/SKILL.md), [Handoff](../skills/devflow-handoff/SKILL.md) | Separate real bugs and missed requirements from code-style feedback; verify branch scope and draft clear PRs with rollback risk; pass timestamped context or portable plan prompts. |

## How it works

A developer runs the skill in their coding agent. The host agent inspects the repo as needed, follows project conventions and user permissions, and returns a scoped result with `file:line` references and clear verification limits. DevFlow requires no account, backend, index, CLI, or custom viewer; the host handles model inference and data handling.

## Installation and distribution

The [Quick start](../README.md#quick-start) uses one interactive command (`npx skills@latest add dyCodes/devflow`) that detects compatible coding agents (Cursor, Antigravity, Claude Code, Codex, GitHub Copilot, Windsurf, and others) and lets you install all eleven skills or pick individual skills via `--skill`. Project installs let teams share a `skills-lock.json`-pinned version, and global installs (`-g`) reuse skills across repos.

Skills can also be copied manually into any host's skills directory with zero extra tooling. Public install links and compatibility claims depend on live smoke tests recorded in [evals/README.md](../evals/README.md).

## Status and evaluation criteria

The repository contains all eleven single-file skills. Host invocation and repeatable gains over plain prompts are tested using [evals/README.md](../evals/README.md): measuring evidence accuracy, missed requirements, false positives, trigger routing accuracy, handoff completeness, and developer cleanup time.
