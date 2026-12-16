# Labels

**Planner**, **developer** and **QA reviewer** are the factory's roles, all played by Claude; **human** is the maintainer. `ready-for-development` always means development by Claude; work for a person gets `ready-for-human`.

Each project needs these labels. The workflows use the exact names.

| Label | Set by | Meaning |
|---|---|---|
| `brainstorm` | human | Discuss this idea with the planner |
| `ready-to-plan` | human | The idea is settled: the planner proposes a breakdown |
| `needs-triage` | anyone, planner | A maintainer needs to evaluate this issue |
| `needs-info` | developer, human | Waiting for more information |
| `ready-for-development` | human, QA | Starts the developer on the issue or PR; removing it cancels the run |
| `ready-for-human` | QA, human | Needs a human: the fix rounds are used up, or the work isn't for Claude |
| `wontfix` | human | Won't be done |
| `needs-qa` | human, developer | Review this PR now (removed when the review starts) |
| `qa-passed` | QA | The latest review found nothing blocking (removed by the next push) |

## Planning

1. A human writes an idea in an issue and adds `brainstorm`. The planner replies with options, a recommendation and up to 3 questions, and keeps **Decisions so far** in one comment. Each comment by the maintainer gets another reply.
2. The human adds `ready-to-plan`. The planner posts a breakdown. (`brainstorm` can stay; remove `ready-to-plan` to go back to discussing.)
3. The human quotes the breakdown and writes `approved` (or `aprovado`) below the quote, and nothing else. The workflow creates the epic, the sub-issues and their dependencies as `needs-triage`, and closes the idea. Any other comment gets a revised breakdown.
4. A human adds `ready-for-development` to each issue to build.

Only the maintainer (the repository's owner, or the `maintainer` input) is answered. One run works on an issue at a time and one waits: if you comment right after approving and nothing is created, approve again.

## Development and review

1. A human adds `ready-for-development` to an issue. The developer works on a new branch and opens a PR. If an earlier run left an open PR or a branch for the issue, it continues there.
2. The project's CI runs, then the QA reviewer checks CI results, spec, standards, correctness and security. Its summary starts with `<!-- qa-review round=N sha=… -->`.
3. Nothing blocking: `qa-passed`, and a human merges.
4. Blocking findings: the developer is started on the PR. It fixes or disputes each one, replies with `<!-- qa-fix round=N -->` and pushes, and QA reviews the new commits.
5. After `max_fix_rounds` (default 2), blocking findings get `ready-for-human`.

## Branches and pull requests

One issue has one branch and one PR, and every QA fix is pushed to that same branch.

- **Branch:** `<type>/<issue>-<short-description>`, e.g. `feat/108-spec-filters`. Earlier work is found by the issue number, so keep it in the name. `agent/issue-<n>` is still recognised.
- **PR title and commits:** [Conventional Commits](https://www.conventionalcommits.org/), e.g. `feat(search): add spec filters`. Squash merging makes the PR title the commit on the default branch.
- If an issue has several open PRs, or several branches without one, the developer stops and comments on the issue.
- After each run the workflow checks that there is one open PR, and for new work its branch name and title. The check fails the run and comments; it doesn't close or rename anything.

## Reviews by hand

On PRs not opened by the Claude App, the review is only posted. Add `ready-for-development` to have the developer fix the findings.

The marker comments (`planner-…`, `qa-…`) are an interface: rounds are counted from them, so don't change their format in one workflow only.
