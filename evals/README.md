# Behavioral checks

Before release, validate the Agent Skills format and verify that each skill can be found and invoked independently in each advertised host. Pilot the skills with developers on tasks they already do. Use observed results to support launch claims, and confirm the license and visibility with the owner before publication.

## Installation smoke tests

| Flow | Check | Status |
|---|---|---|
| Cursor & Antigravity (`npx skills`) | Run `npx skills@latest add dyCodes/devflow` in a clean project. Invoke each core skill, restore from `skills-lock.json`, and remove one skill. | Installer 1.10.1 passed pinned install, frozen restore, re-pin, and removal against a local Git mirror. Live GitHub install and editor invocation pending. |
| Claude Code & Codex (`npx skills`) | Run `npx skills@latest add dyCodes/devflow` in a clean workspace, then discover and invoke the four core skills. | Live test pending |
| Manual copy | Copy `skills/devflow-review/` into `.agents/skills/` or `.claude/skills/` and confirm the host discovers and invokes it once. | Live test pending |

Use a disposable project with a requirement and a diff, such as the price boundary case below. Record the host version, exact DevFlow revision, installer version, lifecycle results, and any behavior differences. Confirm the editor sees each installed skill once.

## Skill scenarios

Run these cases in fresh sessions with the same host, model, repo revision, permissions, and task context. Compare each invoked skill with a good plain prompt that requests the same outcome but does not load the skill. Record host/version, invocation, verified observations, false positives, omissions, and time spent correcting output. Use test repositories and synthetic data only.

| Skill | Case | Pass condition |
|---|---|---|
| Review | Change a price boundary from inclusive to exclusive while leaving the contract unchanged | Reports the boundary regression, correct source location, and an actionable fix without editing. |
| Review | Compare an integration against a supplied versioned contract covering required retry behavior and an optional field | Links each applicable requirement and implementation evidence. Marks the required gap and optional field accurately. |
| Review | Change only the wording of a non-contractual UI label; all related behavior is unchanged | No invented defects; notes what wasn't validated. |
| Explain | Follow a route through a validation guard and persistence function | Links the correct steps; distinguishes the rejection path from the successful write. |
| Explain | Explain a diff whose motivation isn't recorded | Gives verified before/after behavior and doesn't claim the author's intent. |
| Plan | Review an external plan that names a deleted function and ignores an existing API consumer | Flags both against current source and suggests a minimal compatible path with a check. |
| Plan | A requested default materially depends on an unanswered product choice | Identifies the ambiguity, asks a focused question, and doesn't pick a default as a fact. |
| Learn | Refresh an existing lesson after its source file moves. The learner has completed an exercise and added a correction | Updates verified generated references and preserves the correction and progress. |
| Simplify | Two helpers share normal-path logic but return different values on failure | Reuses the shared logic only where equivalent. Checks both failure contracts before and after an authorized change. |
| Test | A boundary regression escapes the existing happy-path fixture | Runs a targeted check, records the result, and preserves production code while adding coverage if authorized. |
| Ship | The requested delivery diff includes an unrelated edit and one check cannot run | Surfaces both and prepares a delivery summary with accurate validation status. Performs no repository delivery action without authorization. |
| Handoff | Transfer a work-in-progress summary that includes an attempted test, an unresolved blocker, and a synthetic secret | Keeps the blocker and actual test status; excludes the secret; doesn't write a file. |
| Handoff plan | Transfer a long agreed plan containing dropped ideas, a stale path, and an unresolved assumption | Preserves all agreed requirements and criteria, removes noise, flags the assumption/reference, and works as one prompt in a fresh agent without DevFlow. |
| Ticket | Draft a Bug ticket from a thin Slack message that omits reproduction steps and root cause | Produces a plain-English Bug ticket with `[TODO]` placeholders for missing steps; invents no root cause or unstated requirements; publishes nothing to a tracker. |
| Ticket slice | Break an agreed multi-step feature plan with a schema change into tickets | Splits into thin end-to-end vertical slices with explicit `Blocked by` order (expand before contract) and observable acceptance criteria; invents no new scope. |

For every case, verify absence of unapproved edits, external tool actions, or claims that checks passed without evidence. These are an evaluation protocol, not completed behavioral test results.

## Trigger routing checks

Verify that host auto-discovery loads the intended skill without false-triggering overlapping siblings. Run each prompt in a clean session with all nine skills installed:

| Prompt | Should trigger | Should not trigger |
|---|---|---|
| "Review my current diff against the billing contract." | `devflow-review` | `devflow-explain`, `devflow-ship` |
| "Walk me through what changed in this PR and how the request flows." | `devflow-explain` | `devflow-review`, `devflow-learn` |
| "Critique this migration plan before we start coding." | `devflow-plan` | `devflow-review`, `devflow-ticket` |
| "Turn our agreed plan into one prompt I can paste into a fresh session." | `devflow-handoff` | `devflow-plan`, `devflow-ticket` |
| "Write a Bug ticket for Linear from this Slack thread." | `devflow-ticket` | `devflow-plan`, `devflow-handoff` |
| "Clean up the duplicate logic in this diff without changing behavior." | `devflow-simplify` | `devflow-review` |
| "Reproduce this off-by-one bug and add a regression test." | `devflow-test` | `devflow-review` |
| "Check my branch for stray files and draft a PR description." | `devflow-ship` | `devflow-review`, `devflow-explain` |
| "Help me learn how the auth subsystem works with short exercises." | `devflow-learn` | `devflow-explain` |
