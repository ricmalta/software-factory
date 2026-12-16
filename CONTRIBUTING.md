# Contributing

Thanks for your interest. I maintain this alone for my own projects, so I may decline changes that don't fit them. Forks are welcome.

## Before you start

- **Bugs:** open an issue with the bug form. For vulnerabilities, follow [`SECURITY.md`](SECURITY.md) instead.
- **Anything larger than a small fix:** open an issue first, so you don't build something I won't merge.

## Rules for changes

[`AGENTS.md`](AGENTS.md) has the full list, for people and agents alike. The ones that matter most:

- Nothing specific to one project, language or package manager.
- Actions are pinned to a full commit SHA and images to a digest.
- Each job has only the permissions it needs. Explain any new one in the PR.
- New inputs have a default that keeps the current behaviour.
- If callers must change, update `examples/caller/` and say so in the changelog.

## Check your change

With Docker running, from the repository's root:

```bash
docker run --rm -v "$PWD:/repo" --workdir /repo rhysd/actionlint:1.7.12 \
  .github/workflows/*.yml examples/caller/.github/workflows/*.yml
docker run --rm -v "$PWD:/repo" --workdir /repo ghcr.io/zizmorcore/zizmor:1.33.1 --offline .github
```

CI runs the same checks. They can't tell whether a workflow behaves well, so also try prompt and workflow changes from a test project that calls your fork, and describe the result in the PR.

## Pull requests

- Use [Conventional Commits](https://www.conventionalcommits.org/) for commits and the PR title, and `<type>/<issue>-<short-description>` for branches.
- One change per PR, with a line under **Unreleased** in [`CHANGELOG.md`](CHANGELOG.md).
- AI-assisted changes are fine if you have read and tested them yourself.
- [@ricmalta](https://github.com/ricmalta) is the only code owner and reviews and merges every PR.

By contributing, you agree that your work is released under the [MIT license](LICENSE).
