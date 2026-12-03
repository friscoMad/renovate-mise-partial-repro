# Mise partial-selector lockfile upgrades rejected as downgrades

Reproduction for [Renovate discussion #48593](https://github.com/renovatebot/renovate/discussions/48593).

## Current behavior

With Renovate 44.252.7, the native mise manager discovers newer versions within the `2` and `3.12` selectors, but drops their lockfile-only updates with `Unexpected downgrade detected: skipping`.

| Tool | Selector | Locked version | Example newer version |
| --- | --- | --- | --- |
| awscli | `2` | `2.36.50` | `2.43.1` |
| python | `3.12` | `3.12.13` | `3.12.16` |

## Run

With Docker available and a GitHub token already configured in `GITHUB_COM_TOKEN`, run this from the repository root:

```sh
docker run --rm \
  -e GITHUB_COM_TOKEN \
  -e LOG_LEVEL=debug \
  -e LOG_FORMAT=json \
  --mount "type=bind,source=$PWD,target=/usr/src/app" \
  --workdir /usr/src/app \
  renovate/renovate:44.252.7 \
  renovate --platform=local --dry-run=lookup
```

This runs extraction and lookup only. No mise installation or artifact generation is needed. Platform download metadata is omitted from the reduced lockfile because the lookup does not need it. Exact candidates may advance as new upstream tags are published.

The warning contains a concrete `compareValue` such as `3.12.13`, while the proposed update has `newValue: "3.12"`, `newVersion: "3.12.16"`, and `isLockfileUpdate: true`.

## Expected behavior

Offer newer matching versions in `mise.lock`, keeping `awscli = "2"` and `python = "3.12"` unchanged in `mise.toml`.

## Cause

For lockfile-only updates, `newValue` intentionally preserves the manifest selector. The downgrade guard compares this value against the locked version. The default `semver-coerced` versioning accepts the selectors as concrete `2.0.0` and `3.12.0` versions, so the guard incorrectly rejects genuine upgrades. It should compare the concrete `newVersion` for lockfile updates.

## Validation

The failure was observed with the same selectors and lockfile versions in a self-hosted Renovate 44.252.7 run. Deterministic upstream lookup-worker regression tests use fixed release responses, so the red/green test does not depend on registry contents or credentials. The Docker command above is provided for native-manager reproduction; it was not run locally while preparing this repository.

Prepared with OpenAI Codex (GPT-6).
