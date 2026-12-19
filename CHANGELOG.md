# Changelog

Notable changes, newest first, in the style of [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versions follow [Semantic Versioning](https://semver.org/); before 1.0, a minor version can need changes in callers.

## Unreleased

### Added

- Planner: discusses an idea in an issue and creates an approved epic with sub-issues.
- Developer: implements an issue on one branch and one PR, or fixes review findings on that PR.
- QA review: reviews PRs with a second model and hands blocking findings back.
- Smoke test and example callers.

### Changed

- Developer: a run that ends without a pull request, a push or a comment now comments on the issue or PR with the run link and fails, instead of passing silently.
- Developer: `ls`, `cat`, `head`, `tail` and `wc` are allowed by default, and the prompt tells the model which commands run and to avoid `cd` and `&&`, so fewer of its commands are refused. Callers don't need to change.
