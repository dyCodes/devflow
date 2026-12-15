# DevFlow

**Understand the codebase. Build with clarity. Ship with confidence.**

DevFlow is a collection of nine standalone engineering skills for existing coding agents.

## Quick start

Requires Node.js with `npx`. In the root of your project, run:

```sh
npx skills@latest add dyCodes/devflow
```

The installer detects your coding agents and prompts you to choose:
- **Which skills to install** — start with the four core skills (`devflow-review`, `devflow-explain`, `devflow-plan`, `devflow-handoff`), or install all nine.
- **Which agents to target** — works with Cursor, Antigravity, Claude Code, Codex, GitHub Copilot, Windsurf, and other [Agent Skills](https://agentskills.io)-compatible tools.
- **Scope** — project-level (shared with your team) or global (`-g`, available across all your repositories).

Install a single skill directly if you only want one:

```sh
npx skills@latest add dyCodes/devflow --skill devflow-review
```

Open your project, start a fresh session, and invoke `/devflow-review` (or `$devflow-review` in Codex):

> Review my current diff against the requirements. Cite the relevant lines and keep the review read-only.

The skills work with the files and permissions available to your coding agent. Your host agent handles model inference and data processing. No DevFlow account, backend, or separate project initialization is required.

### Supported tools & manual install

`npx skills` maps each agent's directory automatically. If you prefer a manual install, copy any `skills/devflow-<name>/` folder into your tool's skills directory (use one install method per editor and project):

| Tool | Project directory | Invoke Review |
|---|---|---|
| Cursor | `.agents/skills/` or `.cursor/skills/` | Select `/devflow-review` in Agent chat |
| Antigravity | `.agents/skills/` | Run `/devflow-review` in the App or CLI |
| Claude Code | `.claude/skills/` | Run `/devflow-review` |
| Codex | `.agents/skills/` | Select `$devflow-review` |
| GitHub Copilot / Windsurf | `.agents/skills/` | Invoke via host skills menu |

Paths and commands follow the [skills CLI reference](https://github.com/vercel-labs/skills/blob/main/docs/agents.md), [Antigravity docs](https://antigravity.google/docs/skills/), [Codex docs](https://learn.chatgpt.com/docs/build-skills), and [Claude Code docs](https://code.claude.com/docs/en/skills). See [evals/README.md](evals/README.md#installation-smoke-tests) for host test status.

### Update, pin, or remove

- **List installed skills:** `npx skills list` (add `-g` for global installs).
- **Update:** `npx skills check` and `npx skills update`.
- **Team / reproducible installs:** Commit the generated `skills-lock.json` so teammates can restore the exact revision with `npx skills install --frozen-lockfile`, or pin a specific commit/tag with `npx skills@latest add dyCodes/devflow@<tag-or-sha>`.
- **Remove:** `npx skills remove devflow-review` (list additional skills to remove them too, or add `-g` for global installs).
- **Manual copies:** Compare your local copy before replacing it, and remove only the folders you copied.

## Skills

Typical loop: **Explain / Learn** → **Plan** → **Ticket** → *build* → **Simplify** → **Test** → **Review** → **Ship** → **Handoff**. Every skill works independently.

| Skill | Tier | Use it to |
|---|---|---|
| [Review](skills/devflow-review/SKILL.md) | Core | Find evidence-backed defects and check conformance to requirements. |
| [Explain](skills/devflow-explain/SKILL.md) | Core | Trace how code behaves or what changed, with source links and key tradeoffs. |
| [Plan](skills/devflow-plan/SKILL.md) | Core | Create, critique, or compare a plan against the current repo. |
| [Handoff](skills/devflow-handoff/SKILL.md) | Core | Transfer context or turn an agreed plan into one portable implementation prompt. |
| [Ticket](skills/devflow-ticket/SKILL.md) | Extended | Write a tracker-ready Feature, Bug, or Spike ticket, or slice a plan into vertical-slice tickets. |
| [Simplify](skills/devflow-simplify/SKILL.md) | Extended | Reduce complexity while preserving required behavior. |
| [Test](skills/devflow-test/SKILL.md) | Extended | Verify expected behavior and add focused regression coverage. |
| [Ship](skills/devflow-ship/SKILL.md) | Extended | Check delivery scope, validation, and risks before preparing a commit or PR. |
| [Learn](skills/devflow-learn/SKILL.md) | Extended | Work through a guided path with exercises and optional saved progress. |

## Repository

- `skills/`: independently installable, instruction-only workflows
- `evals/`: behavioral cases and evaluation instructions
- `docs/`: product direction and MVP boundaries

Website source lives in [dyCodes/devflow-web](https://github.com/dyCodes/devflow-web).

See the [product direction](docs/product.md) and [release checks](evals/README.md).

## Contributing & license

See [CONTRIBUTING.md](CONTRIBUTING.md) for issue and PR guidelines, [CHANGELOG.md](CHANGELOG.md) for release history, and [LICENSE](LICENSE) (MIT).
