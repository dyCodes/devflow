# DevFlow

**Understand the codebase. Build with clarity. Ship with confidence.**

DevFlow is a skills toolkit for developers who already work with AI coding agents. It gives those agents reusable workflows for understanding unfamiliar code, checking plans and changes against the repository, and handing work over with enough context for someone else to continue.

Coding agents can generate a plan, explain a diff, or summarize a session. The quality of those outputs depends on what the agent investigates and what evidence it checks. DevFlow makes that work repeatable. A developer can trace a request, check an external implementation plan, review a diff against a requirement, or transfer an agreed plan to a fresh session using the same toolkit.

## Product pillars

- **Understand.** Explain features, architecture, and request or data flows with references to the code. Over time, help developers learn unfamiliar systems through guided exercises and up-to-date materials.
- **Develop.** Make implementation plans checkable, simplify changes, review behavior against requirements, establish verification evidence, prepare delivery, and transfer context. Developers and their coding agents carry out the implementation.

## First release

The first release is scoped to four skills. Each skill can be used independently, including with plans and artifacts created outside DevFlow.

| Skill | What it does |
|---|---|
| [Review](../skills/devflow-review/SKILL.md) | Inspect an implementation, diff, or PR. Prioritize actionable findings with a source location, triggering condition, impact, and focused fix. Review is read-only by default. |
| [Explain](../skills/devflow-explain/SKILL.md) | Trace features, architecture, request or data flows, and changes through actual files and lines, surfacing context and key design tradeoffs. |
| [Plan](../skills/devflow-plan/SKILL.md) | Create or challenge an implementation plan against relevant code, tests, contracts, and repo conventions. Surface assumptions and risks, then define the smallest complete approach and observable acceptance criteria. |
| [Handoff](../skills/devflow-handoff/SKILL.md) | Transfer the objective, decisions, progress, verification, blockers, and next steps to another developer, agent, or session. Its `plan` mode turns the complete agreed plan into one copy-ready implementation prompt that a fresh agent can use independently. |

Review owns specification and integration conformance. The intended workflow checks implementation against authoritative requirements or vendor docs, including relevant API coverage, authentication, payloads, webhooks, state transitions, retries, and failure handling. It reports what is verified, missing, partial, incorrect, unverified, or out of scope. The Review skill includes this workflow. Host behavior and output quality still need validation.

## How it works

A developer uses the relevant skill in their coding agent. The host agent investigates the current repository as needed, follows project conventions and user permissions, and produces a scoped result with references and any limits on verification. Skills require no shared initialization, DevFlow account, backend, repository index, CLI, or viewer. The host still handles model inference and data handling. DevFlow is designed for local-first, model-agnostic, open-source use.

## Installation and distribution

The [Quick start](../README.md#quick-start) uses a single interactive command (`npx skills@latest add dyCodes/devflow`) that detects compatible coding agents (Cursor, Antigravity, Claude Code, Codex, GitHub Copilot, Windsurf, and others) and lets the user choose which skills to install. Review, Explain, Plan, and Handoff are the recommended starting set, and any skill can be installed individually with `--skill`. Project installs let teams share a lockfile-pinned version, and global installs (`-g`) reuse skills across repositories.

Skills can also be copied manually into any host's skills directory with zero extra tooling. Public install links depend on a published release and documented host smoke tests.

## Roadmap

| Stage | Scope |
|---|---|
| First | Validate Review, Explain, Plan, and Handoff on real development tasks. Simplify is a candidate for early validation. |
| Next | **Ticket** turns raw context into tracker-ready Feature, Bug, or Spike tickets (or slices a plan into vertical slices). **Test** produces evidence for expected behavior and important failure paths. **Ship** verifies delivery scope, summarizes validation and open risks, and prepares review-ready changes. |
| Later | **Learn** provides progressive onboarding paths, lessons, diagrams, exercises, quizzes, and local progress. |

**Simplify** removes unnecessary complexity within the requested scope and verifies behavior before and after. Its rollout depends on early validation.

Reusable **Codebase Knowledge** would capture source-linked architecture, conventions, and key flows. The proposed local **Codebase Guide** would make that material browsable for onboarding and exploration. Both depend on demonstrated demand. Any persistent learning or knowledge layer should refresh against the repository and preserve human corrections, notes, and progress.

## Status and success criteria

The repository contains all nine instruction-only skills. Host invocation and repeatable benefits still need validation. Use the [evaluation cases](../evals/README.md) to compare the skills with strong plain prompts on equivalent tasks. Measure evidence accuracy, missed requirements, false positives, handoff completeness, and how much cleanup the developer has to do. Compatibility, adoption, and speed claims depend on observed results.
