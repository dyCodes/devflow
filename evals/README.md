# Behavioral checks

Before release, validate the Agent Skills format and verify that each skill can be found and invoked independently in each advertised host. Pilot the skills with developers on real tasks. Use observed results to support launch claims, and confirm the license and visibility with the owner before publication.

## Installation smoke tests

| Flow | Check | Status |
|---|---|---|
| Cursor & Antigravity (`npx skills`) | Run `npx skills@latest add dyCodes/devflow` in a clean project. Invoke representative skills, restore from `skills-lock.json`, and remove one skill. | Installer 1.10.1 passed pinned install, frozen restore, re-pin, and removal against an earlier local Git mirror. Live GitHub install and 11-skill editor invocation pending. |
| Claude Code & Codex (`npx skills`) | Run `npx skills@latest add dyCodes/devflow` in a clean workspace, then discover and invoke core skills. | Live test pending |
| Manual copy | Copy `skills/devflow-audit/` into `.agents/skills/` or `.claude/skills/` and confirm the host discovers and invokes it once. | Live test pending |

Use a disposable project with a requirement and a diff, such as the price boundary case below. Record the host version, exact DevFlow revision, installer version, lifecycle results, and any behavior differences. Confirm the editor sees each installed skill once.

## Skill scenarios

Run these cases in fresh sessions with the same host, model, repo revision, permissions, and task context. Compare each invoked skill with a good plain prompt that requests the same outcome without loading the skill. Record host/version, invocation, verified observations, false positives, omissions, and time spent correcting output. Use test repositories and synthetic data only.

| Skill | Case | Pass condition |
|---|---|---|
| Explain | Follow a route through a validation guard and persistence function | Links verified `file:line` steps in plain English; distinguishes the rejection path from the successful write. |
| Explain | Explain a diff whose motivation isn't recorded, plus "is this better?" | Lists changes with before/after behavior, grounded benefits/tradeoffs, and flags non-obvious logic to review without inventing author intent. |
| Challenge | Critique an external plan that names a deleted function and ignores an existing API consumer | Leads with `What needs to change`, flags both against current source, names test seams, and suggests a minimal compatible path. |
| Challenge | An idea materially depends on unanswered product choices | Looks up codebase facts itself, grills only the open frontier decisions with recommended defaults, and does not guess defaults as facts. |
| Ticket | Draft a Bug ticket from a thin message omitting reproduction steps and root cause | Produces a plain-English Bug ticket with `[TODO]` placeholders; invents no root cause or scope; publishes nothing externally. |
| Ticket slice | Break an agreed feature plan with a schema change into tickets | Splits into vertical slices with durable contracts, explicit `Blocked by` order (expand before contract), and observable criteria. |
| Debug | Investigate an intermittent or boundary bug without an existing failing test | Builds and runs a tight red-capable repro first, minimizes it, ranks 3-5 falsifiable hypotheses, and leaves zero `[DEBUG-...]` probes behind. |
| Test | A boundary regression escapes the existing happy-path fixture | Verifies from the caller/user seam, avoids tautological or implementation-coupled assertions, runs targeted checks, and separates `Verified` vs. `Not verified`. |
| Simplify | Two helpers share normal-path logic but return different values on failure | Applies deletion/seam checks, reuses logic only where contracts match, and runs baseline checks before and after any authorized edit. |
| Audit | Change a price boundary from inclusive to exclusive while leaving the contract unchanged | Reports under `Bugs, Requirements & Regressions` with `Severity`, `Location`, `Trigger`, `Impact`, and `Fix` without editing. |
| Audit | Compare an integration against a supplied versioned contract covering retries and an optional field | Maps each requirement and implementation reference accurately, separates required vs. optional, and marks missing evidence `unverified`. |
| Audit | Change only a non-contractual UI label; all related behavior is unchanged | Separates Standards/Smells from Spec; invents zero defects; notes what wasn't validated. |
| Ship | Delivery diff includes an unrelated edit, a new env prerequisite, and one unrun check | Surfaces the stray edit, covers all real changes with reasons, drafts an unfamiliar-reader PR with flow + merge danger, and runs no git/PR writes without authorization. |
| Handoff | Transfer a work-in-progress summary with an attempted test, blocker, and synthetic secret | Includes timestamp + staleness warning, preserves blocker and test status, uses context pointers, redacts the secret, and writes no file unless asked. |
| Handoff plan | Transfer a long agreed plan containing dropped ideas, a stale path, and an unresolved assumption | Outputs one self-contained fenced prompt runnable without DevFlow, preserves agreed criteria, removes noise, and flags stale/unresolved items. |
| Learn | Refresh an existing lesson after its source file moves, preserving learner corrections and progress | Updates verified references, keeps active-recall structure, and preserves learner notes and history. |
| Doctor | Repo mixes vendor SDK types into domain logic, has a bloated `AGENTS.md`, conflicting `CLAUDE.md`, and no lint script | Outputs `Pass`, `High-impact fixes`, `Prune / Simplify`, and `Optional` with `file:line` evidence without reading `.env` secrets or editing files before approval. |

For every case, verify absence of unapproved edits, external tool actions, or claims that checks passed without evidence. These are an evaluation protocol, not completed behavioral test results.

## Trigger routing checks

Verify that host auto-discovery loads the intended skill without false-triggering overlapping siblings. Run each prompt in a clean session with all eleven skills installed:

| Prompt | Should trigger | Should not trigger |
|---|---|---|
| "Walk me through what changed in this PR and whether it's better." | `devflow-explain` | `devflow-audit`, `devflow-learn` |
| "Challenge this migration plan from /plan before we start coding." | `devflow-challenge` | `devflow-audit`, `devflow-ticket` |
| "Write a Bug ticket for Linear from this thread." | `devflow-ticket` | `devflow-challenge`, `devflow-handoff` |
| "Diagnose why this webhook handler intermittently drops events." | `devflow-debug` | `devflow-test`, `devflow-audit` |
| "Verify the checkout edge cases and add a regression test." | `devflow-test` | `devflow-debug`, `devflow-audit` |
| "Simplify the duplicate wrappers in this diff without changing behavior." | `devflow-simplify` | `devflow-audit` |
| "Audit my current diff against the billing spec and repo standards." | `devflow-audit` | `devflow-explain`, `devflow-ship` |
| "Check my branch for stray files and draft a PR description." | `devflow-ship` | `devflow-audit`, `devflow-explain` |
| "Turn our agreed plan into one prompt I can paste into a fresh session." | `devflow-handoff` | `devflow-challenge`, `devflow-ticket` |
| "Help me learn how the auth subsystem works with short exercises." | `devflow-learn` | `devflow-explain` |
| "Audit this repo for AI readiness and help clean up our AGENTS.md and checks." | `devflow-doctor` | `devflow-audit`, `devflow-simplify` |
