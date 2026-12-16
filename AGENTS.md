# AGENTS.md: software-factory

Reusable workflows called by other repositories. `CLAUDE.md` is a symlink to this file. Read `README.md` for the design and `docs/labels.md` for the planning and review loops.

## Rules

- **Nothing project-specific here**: no hosts, package managers, paths or product rules. Add an input, or leave it to the project's `AGENTS.md` or `developer-setup` action.
- In a called workflow, the `github` context, `GITHUB_TOKEN` and `./` paths are the **project's**. Files in this repository aren't on the runner, so prompts and scripts stay inside the workflow YAML.
- Inputs, secrets, label names, marker comments (`<!-- planner-… -->`, `<!-- qa-review … -->`, `<!-- qa-fix … -->`), the branch pattern (`<type>/<issue>-…`) and required permissions are the public interface. New inputs need a default that keeps the current behaviour. Add every notable change to `CHANGELOG.md` under **Unreleased**, and say there when a caller must change.
- A called workflow can't have more permissions than its caller. When a job needs a new one, update `examples/caller/` too.
- The model does the judging. Workflow steps do whatever must not fail: labels, hand-offs, published comments, approvals, created issues.
- The planner has no code-write permission and no Claude App token. Keep it that way.
- Never let a workflow merge a pull request, or approve a change to this repository.
- Pin actions to a full commit SHA and images to a digest. Start workflows with `permissions: {}`.
- Pass values into `run:` scripts through `env`, never with `${{ }}` inside the script.
- Workflows must pass actionlint and zizmor (`.github/workflows/ci.yml`).
- This repository is public: no private project names, code, logs or personal data in files, examples or commit messages.
