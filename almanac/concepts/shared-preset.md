---
title: "Shared Preset"
summary: "A shared Renovate preset: one repo whose default.json is merged into every managed repo through a stub renovate.json that extends it."
topics: [concepts, preset]
sources:
  - id: readme
    type: file
    path: README.md
  - id: default-json
    type: file
    path: default.json
---

# Shared Preset

A shared preset is a Renovate configuration published as a repository that other repos consume by extending it. In this repo, `default.json` is that preset: it defines the defaults every managed repo inherits, and each managed repo opts in with a stub `renovate.json` that points at it [@readme].

The stub is the entire local footprint:

```json
{ "extends": ["github>jrodeiro5/renovate-config"] }
```

[@readme] Renovate resolves the `github>` prefix against GitHub, reads `default.json` from this repo, and merges it under the repo's own configuration. A managed repo keeps its own `renovate.json` — its name, its schedule overrides, its own package rules — but inherits the shared defaults from this preset.

## Why the concept exists

Before this repo existed, the rules lived in a retired self-hosted `~/renovate/config.js` [@readme]. A shared preset replaces that with a versioned, reviewable artifact: the rules live in one repo with git history, and every managed repo inherits them consistently. Adopting the preset is a one-file change, and changing the preset changes behavior across all managed repos at once.

The preset encodes a small set of policy decisions rather than a full configuration: a 7-day `minimumReleaseAge` cooldown, minor/patch automerge, majors left manual, and vulnerability alerts that bypass the cooldown [@default-json] [@readme]. It is deliberately not a complete Renovate config — the managed repo remains the owner of its own repository-specific settings.

## Where the concept appears

The shared preset is the load-bearing concept of the wiki. The [Preset Consumption](../architecture/preset-consumption) page explains the mechanics of the stub-extends contract and the extends chain inside `default.json`. The [Preset Keys](../reference/preset-keys) reference lists every key the preset defines. The [Adopting the Preset](../guides/adopting-the-preset) guide walks through adding the stub to a managed repo.

## What it is not

The preset is not a replacement for a managed repo's own `renovate.json`. Renovate merges the preset under the local config, so local settings win where they differ. The preset is also not a package or a tool — it is a single JSON file with no code, no tests, and no runtime of its own.
