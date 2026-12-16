# software-factory

Reusable GitHub Actions workflows that let Claude plan, develop and review changes in your projects. You drive the work with labels and comments on issues and pull requests, and a human always merges.

> [!WARNING]
> **Experimental, and meant for private repositories where you trust everyone who can comment.** The developer reads issue and PR comments while it can run commands and push code. In a public project, anyone's comment can try to steer it. Read [`SECURITY.md`](SECURITY.md) first.

```mermaid
flowchart TD
    idea["Idea in an issue"] -->|brainstorm| planner["Planner discusses it with you"]
    planner -->|ready-to-plan| breakdown["Breakdown"]
    breakdown -->|you approve| issues["Epic and sub-issues"]
    issues -->|ready-for-development| dev["Developer opens a PR"]
    dev --> ci["Your CI"]
    ci --> qa["QA review"]
    qa -->|blocking findings| dev
    qa -->|qa-passed| merge["You merge"]
    qa -->|fix rounds used up| human["ready-for-human"]
```

| Workflow | What it does |
|---|---|
| [`planner.yml`](.github/workflows/planner.yml) | Discusses an idea in an issue, then breaks it down into an epic and sub-issues once approved |
| [`developer.yml`](.github/workflows/developer.yml) | Implements an issue and opens a PR, or fixes findings on a PR |
| [`qa-review.yml`](.github/workflows/qa-review.yml) | Reviews PRs with a second model and hands blocking findings back to the developer |
| [`smoke-test.yml`](.github/workflows/smoke-test.yml) | Checks that a project can use this repository |

The inputs and their defaults are at the top of each file. The labels and the planning and review loops are in [`docs/labels.md`](docs/labels.md).

## Requirements

- A repository on github.com, with GitHub Actions.
- The [Claude GitHub App](https://github.com/apps/claude) installed on it.
- A Claude Code OAuth token from `claude setup-token`. Every run uses that account's Claude usage, and Actions minutes in private repositories. Turn caps, timeouts and the number of fix rounds are inputs.

## What lives where

- **Here:** the planner, developer and reviewer jobs, their generic prompts, and the hand-off between them.
- **In each project:** triggers, permissions, concurrency, CI and deploys, `AGENTS.md`, and `.github/actions/developer-setup` (toolchain, dependencies, network blocks). Project-specific rules go in `AGENTS.md`, or in the `project_rules` and `review_focus` inputs.

## Use it in a project

1. Install the Claude GitHub App on the project and add the `CLAUDE_CODE_OAUTH_TOKEN` secret.
2. In **Settings → Actions → General**, turn on "Allow GitHub Actions to create and approve pull requests". If allowed actions are restricted, allow this repository and the actions it uses too.
3. Create the labels in [`docs/labels.md`](docs/labels.md).
4. Copy the files you need from [`examples/caller/`](examples/caller/.github) and replace `FACTORY_SHA` with the full commit SHA of a release. From `ci.yml`, copy only the `qa-review` job.
5. If an organization owns the project, set the planner's `maintainer` input to your login. It defaults to the repository's owner.
6. Merge to the default branch, then run **Factory smoke test** by hand. Delete it once it passes.

Two things to know:

- Claude's action refuses to run when a workflow file on the PR's branch differs from the default branch. After changing a caller, update open PRs from the default branch.
- `developer.yml` uses the `developer-setup` action from the branch it checks out. A branch without it gets no toolchain.

## Versions

Pin a commit SHA with the version in a comment (`@<sha> # v0.1.0`), so a change here reaches your project only when you update the pin. Changes are listed in [`CHANGELOG.md`](CHANGELOG.md). Before 1.0, a minor version can need changes in your callers.

## Not built yet

- **Request changes** on a PR starts the developer, overrides the original issue, and resets the fix rounds.
- A retrospective per epic that proposes improvements to this repository and the project.

## Contributing and license

See [`CONTRIBUTING.md`](CONTRIBUTING.md). Report vulnerabilities privately, as described in [`SECURITY.md`](SECURITY.md). Released under the [MIT license](LICENSE).

Built with [Claude Code](https://claude.com/claude-code). This is an independent project, not affiliated with or endorsed by Anthropic or GitHub.
