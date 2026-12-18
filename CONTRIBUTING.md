# Contributing to DevFlow

DevFlow is a small, instruction-only collection of [Agent Skills](https://agentskills.io). Good contributions keep each skill concise, verifiable, and focused on a single job.

## Reporting issues

Open an issue using the [Skill issue template](.github/ISSUE_TEMPLATE/skill-issue.md) when you run into a false trigger, missed defect, unclear output, or host compatibility bug.

- **One problem per issue.** Keep each report focused on a single skill or routing boundary.
- **Minimal reproduction first.** Include the prompt, relevant context or diff, host/model used, and what happened versus what you expected.
- **Don't paste full rewritten `SKILL.md` files** into an issue. Describe the failure mode first so we can agree on the smallest fix.

## Pull requests

Before opening a PR:

1. **Stay instruction-only and concise.** Skills are pure Markdown under `skills/devflow-<name>/SKILL.md`. Avoid adding build steps, host-specific plugin manifests, or redundant rules.
2. **Follow the Agent Skills spec.** Frontmatter must include `name` (matching the directory name), `description` (clear trigger + negative routing boundaries), and `license: MIT`.
3. **Explain the failure case.** Every wording change should address a concrete behavior gap or routing conflict, not stylistic rewrites.
4. **Test locally** against a real repo or the scenarios in [evals/README.md](evals/README.md):
   ```sh
   npx skills@latest add /path/to/local/devflow
   ```
   Or copy the modified `skills/devflow-<name>/` directory into your host's skills folder.
5. **Ensure CI passes.** Push to your fork/branch and verify the `Validate skills and docs` GitHub Action is green.

## License

By contributing, you agree that your contributions will be licensed under the [MIT License](LICENSE).
