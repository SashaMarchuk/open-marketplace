## ADDED Requirements

### Requirement: MB-GH-006 Own runner by variable
When the repository variable `MB_RUNNER` holds a JSON label list, the Linux jobs of `mb-check`, `mb-evals` and `mb-release` SHALL run on that runner, except on a pull request in a public repo; without it they SHALL run on `ubuntu-latest`. `mb-base-update` SHALL always run on `ubuntu-latest`. The check workflow SHALL fail on a `ci.osMatrix` label that is not GitHub-hosted.

#### Scenario: Own label in the matrix
- **WHEN** `ci.osMatrix` contains `self-hosted`
- **THEN** the setup job fails and no check leg starts (test tools/tests/github.test.mjs)
