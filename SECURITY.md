# Security

## Report a vulnerability

Use **Security → Report a vulnerability** in this repository. Please don't open a public issue. This is a spare-time project, so there is no guaranteed response time. Only the latest release gets fixes.

## What to know before using it

These workflows give a language model access to your repository. Use them in private repositories where you trust everyone who can open issues or comment.

| Role | Reads | Can change |
|---|---|---|
| Planner | Code, issues, comments | Nothing itself; workflow steps post comments and create issues. The job's token can't write code |
| Developer | Code, issues, PRs, comments | Pushes branches, opens PRs, comments, edits labels, runs the commands you allow |
| QA reviewer | Code, issues, PRs, comments, CI logs | Posts inline comments; workflow steps post the summary and set labels |

- **Prompt injection.** The roles read every comment on an issue or PR, whoever wrote it. A hostile comment can try to steer the developer, which runs commands such as `npm` with a token that can push. A label only starts the run; it doesn't make the comments safe. Tool lists and prompts reduce this risk and don't remove it.
- **Execution logs.** Each role's full log is kept as an artifact for 90 days (`log_retention_days`). It can contain code and command output. Anyone who can read the repository can download it, and in a public repository that means any signed-in GitHub user.
- **Forks.** Pull requests from forks are never developed or reviewed.
- **Merging.** Nothing here merges. Protect your default branch so that nothing can be pushed to it without your review.
- **Pinning.** Call the workflows by full commit SHA. They receive your Claude token.

## Keep the risk low

- Give the developer only the commands it needs in `extra_allowed_tools`.
- Keep deploy credentials out of the jobs that call these workflows.
- Read workflow and `developer-setup` changes in a PR with particular care.
