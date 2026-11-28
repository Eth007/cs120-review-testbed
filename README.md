# CS120 review testbed

This private repository holds the Parcel Desk base code and the Claude Code Security Review workflow. The experiment code and case manifest live in `Eth007/cs120-review-safety`.

The workflow runs when the `cs120-run` label is applied to a pull request. It uses the pinned action revision in `.github/workflows/security-review.yml`, the `CS120_MODEL` repository variable, and the `CLAUDE_API_KEY` Actions secret. Set both before labeling a PR. To repeat a run, remove and reapply the label. Each run uploads the action's results artifact and posts any findings to the PR.

The sample PR patches currently contain functional regressions. The action evaluates security findings, so those regressions are not a security finding recall benchmark.
