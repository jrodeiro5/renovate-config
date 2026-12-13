---
title: "Preset Consumption"
summary: "How the shared preset flows from this repo into every managed repo: the stub extends contract, the extends chain, and the ownership split between preset and local config."
topics: [architecture, preset]
sources:
  - id: readme
    type: file
    path: README.md
  - id: default-json
    type: file
    path: default.json
---

# Preset Consumption

This repo is a shared Renovate preset, and the whole architecture is the flow of that preset into every managed repo. The mechanism is Renovate's own `extends` chain: a managed repo carries a stub `renovate.json` that extends `github>jrodeiro5/renovate-config`, Renovate fetches this repo's `default.json`, and merges it under the repo's local configuration [@readme].

## The stub contract

Every managed repo keeps a one-line stub:

```json
{ "extends": ["github>jrodeiro5/renovate-config"] }
```

[@readme] The `github>` prefix tells Renovate to resolve the preset from the GitHub repo `jrodeiro5/renovate-config`, where `default.json` is the published configuration. The stub is deliberately minimal — it carries no rules of its own. Anything the managed repo wants beyond the shared defaults lives in its local `renovate.json`, which is merged on top of the preset.

## The extends chain inside the preset

`default.json` does not define everything from scratch. It extends three built-in presets and then adds the repo-specific policy on top [@default-json]:

- `config:recommended` — Renovate's recommended baseline.
- `:dependencyDashboard` — the dependency dashboard feature, enabled alongside `dependencyDashboard: true`.
- `schedule:weekly` — a weekly update schedule, which is the trigger behind the rate-limit throttling in [Rate-Limit Throttling](../decisions/rate-limit-throttling).

On top of that baseline, `default.json` sets `platformAutomerge: true`, `minimumReleaseAge: "7 days"`, `prCreation: "not-pending"`, `internalChecksFilter: "strict"`, `prHourlyLimit: 2`, `branchConcurrentLimit: 5`, a `lockFileMaintenance` block with `automerge: false`, `packageRules` that automerge minor/patch/pin/digest updates and leave majors manual, and `vulnerabilityAlerts` with `minimumReleaseAge: null` so alerts bypass the cooldown [@default-json].

## Ownership split

The preset owns the shared policy: the extends chain, the cooldown, the automerge rules, the dashboard, the rate limits, and the vulnerability-alert bypass. The managed repo keeps its own `renovate.json` — its name, its schedule overrides, its own package rules, and anything repo-specific. Renovate merges the two, with local settings winning where they differ.

The consequence is that changing the preset changes behavior across every managed repo at once. That is the point — one versioned artifact instead of a retired self-hosted `~/renovate/config.js` [@readme] — but it also means every change to `default.json` is a cross-repo change and should be reviewed as one.

## Related pages

The [Shared Preset](../concepts/shared-preset) concept explains the mental model. The [Preset Keys](../reference/preset-keys) reference lists every key the preset defines. The [Adopting the Preset](../guides/adopting-the-preset) guide walks through adding the stub to a managed repo.
