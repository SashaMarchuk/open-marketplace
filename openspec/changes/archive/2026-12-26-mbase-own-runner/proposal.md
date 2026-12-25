## Why

A private derived marketplace whose account has no hosted Actions minutes left cannot run any `mb-*` workflow, and it must not edit them. `ci.osMatrix` is read from the pull request checkout, so a contributor could name a self-hosted runner there.

## What Changes

- The repository variable `MB_RUNNER` sends the Linux jobs of `mb-check`, `mb-evals` and `mb-release` to the marketplace's own runner. `mb-base-update` stays GitHub-hosted, because it runs fetched code before it publishes. Unset, nothing changes.
- The setup job accepts only GitHub-hosted labels in `ci.osMatrix`.
