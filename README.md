# DevFlow

**Understand the codebase. Build with clarity. Ship with confidence.**

AI skills for software engineers. DevFlow is a set of eleven standalone engineering workflows for existing coding agents, built for speed without giving up verification, clean code, or clear PRs, with zero repo setup.

## Why DevFlow

- **Works alongside native IDE commands:** Built-in `/plan` and `/review` are fast and agreeable. `/devflow-challenge` pressure-tests ideas and plans against your real repo, and `/devflow-audit` separates real bugs and missed requirements from code-style feedback.
- **Zero setup, zero lock-in:** No init script, no required glossary or local ticket folder, and no dependencies between skills. Install one skill or all eleven in any agent.
- **Single-file and lightweight:** Every skill is one short Markdown file you can read in seconds, with no hidden scripts or extra folders.
- **Evidence over guesses:** Read-only by default unless you approve edits, with exact `file:line` citations, secret redaction, and clear `Not verified` notes.

## Quick start

Requires Node.js with `npx`. In the root of your project, run:

```sh
npx skills@latest add dyCodes/devflow
```

The installer detects your coding agents and prompts you to choose:
- **Which skills to install:** install all eleven skills, start with a few essentials (`devflow-audit`, `devflow-explain`, `devflow-challenge`, `devflow-handoff`), or pick individually.
- **Which agents to target:** works with Cursor, Antigravity, Claude Code, Codex, GitHub Copilot, Windsurf, and other [Agent Skills](https://agentskills.io)-compatible tools.
- **Scope:** project-level (shared with your team) or global (`-g`, available across all your repositories).

Install a single skill directly if you only want one:

```sh
npx skills@latest add dyCodes/devflow --skill devflow-audit
```

Open your project, start a fresh session, and invoke `/devflow-audit` (or `$devflow-audit` in Codex):

> Audit my current diff against the requirements and repo standards. Cite the relevant lines and keep it read-only.

The skills work with the files and permissions available to your coding agent. Your host agent handles model inference and data processing. No DevFlow account, backend, or project initialization is required.

### Supported tools & manual install

`npx skills` maps each agent's directory automatically. If you prefer a manual install, copy any `skills/devflow-<name>/` folder into your tool's skills directory (use one install method per editor and project):

| Tool | Project directory | Invoke Audit |
|---|---|---|
| Cursor | `.agents/skills/` or `.cursor/skills/` | Select `/devflow-audit` in Agent chat |
| Antigravity | `.agents/skills/` | Run `/devflow-audit` in the App or CLI |
| Claude Code | `.claude/skills/` | Run `/devflow-audit` |
| Codex | `.agents/skills/` | Select `$devflow-audit` |
| GitHub Copilot / Windsurf | `.agents/skills/` | Invoke via host skills menu |

Paths and commands follow the [skills CLI reference](https://github.com/vercel-labs/skills/blob/main/docs/agents.md), [Antigravity docs](https://antigravity.google/docs/skills/), [Codex docs](https://learn.chatgpt.com/docs/build-skills), and [Claude Code docs](https://code.claude.com/docs/en/skills). See [evals/README.md](evals/README.md#installation-smoke-tests) for host test status.

### Update, pin, or remove

- **List installed skills:** `npx skills list` (add `-g` for global installs).
- **Update:** `npx skills check` and `npx skills update`.
- **Team / reproducible installs:** Commit the generated `skills-lock.json` so teammates can restore the exact revision with `npx skills install --frozen-lockfile`, or pin a specific commit/tag with `npx skills@latest add dyCodes/devflow@<tag-or-sha>`.
- **Remove:** `npx skills remove devflow-audit` (list additional skills to remove them too, or add `-g` for global installs).
- **Manual copies:** Compare your local copy before replacing it, and remove only the folders you copied.

## Skills

Eleven independent workflows organized around how engineers work. Use any skill on its own, in any order.

### 01. Understand & Prepare

| Skill | Use it to |
|---|---|
| [Explain](skills/devflow-explain/SKILL.md) | Walk through code or a diff in plain English with verified lines, before/after behavior, tradeoffs, and decisions worth reviewing. |
| [Learn](skills/devflow-learn/SKILL.md) | Study an unfamiliar codebase through short lessons, exercises before answers, and local notes that refresh safely. |
| [Challenge](skills/devflow-challenge/SKILL.md) | Pressure-test an idea with focused questions, or check a plan from `/plan` for wrong paths, missed callers, and simpler options. |
| [Doctor](skills/devflow-doctor/SKILL.md) | Audit codebase architecture health, coupling/boundaries, fast lint/test guardrails, and `AGENTS.md` hygiene. |

### 02. Scope, Debug & Verify

| Skill | Use it to |
|---|---|
| [Ticket](skills/devflow-ticket/SKILL.md) | Turn messy notes into clean Feature, Bug, or Spike tickets, or split a plan into small end-to-end tickets. |
| [Debug](skills/devflow-debug/SKILL.md) | Reproduce a hard or flaky bug with a failing check before guessing fixes, shrink the repro, rank causes, and clean up debug logs. |
| [Test](skills/devflow-test/SKILL.md) | Test real user and caller behavior instead of internal mocks, run live local checks with exact output, and add regression tests. |
| [Simplify](skills/devflow-simplify/SKILL.md) | Cut duplicate logic and unnecessary wrappers while keeping public behavior intact and checking tests before and after. |

### 03. Audit, Ship & Handoff

| Skill | Use it to |
|---|---|
| [Audit](skills/devflow-audit/SKILL.md) | Report real bugs and missed requirements separately from code-style feedback, checking callers, security, and external specs. |
| [Ship](skills/devflow-ship/SKILL.md) | Check your branch for stray files and secrets, draft a clear PR with context, flow, proof, and rollback risk, or run approved git steps. |
| [Handoff](skills/devflow-handoff/SKILL.md) | Pass timestamped progress, blockers, and links across tools or teammates, or pack an agreed plan into one portable prompt. |

## Repository

- `skills/`: eleven single-file Markdown skills
- `evals/`: behavioral checks, routing checks, and installation smoke tests
- `docs/`: product direction and design boundaries

Website source lives in [dyCodes/devflow-web](https://github.com/dyCodes/devflow-web).

See the [product direction](docs/product.md) and [release checks](evals/README.md).

## Contributing & license

See [CONTRIBUTING.md](CONTRIBUTING.md) for issue and PR guidelines, [CHANGELOG.md](CHANGELOG.md) for release history, and [LICENSE](LICENSE) (MIT).
