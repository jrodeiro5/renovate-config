---
title: "Adopting the preset"
summary: "How a managed repo adopts the shared Renovate preset by adding a stub renovate.json and keeping nothing else locally."
topics: [guides, adoption]
sources:
  - id: readme
    type: file
    path: README.md
  - id: default-json
    type: file
    path: default.json
---

Adopting the preset means giving a repo a minimal `renovate.json` that extends the shared preset, and letting the preset own every rule. The repo keeps nothing else locally: the preset supplies the schedule, dependency dashboard, minimum release age, automerge policy, rate limits, lock-file maintenance and vulnerability alerts [@default-json].

## When to use this

Use this guide when a new repository should start receiving the same Renovate behavior as the rest of the fleet, or when a repo currently has its own `renovate.json` that should be replaced by the shared preset.

## Steps

1. Create `renovate.json` in the repo root with the stub:

   ```json
   { "extends": ["github>jrodeiro5/renovate-config"] }
   ```

   This is the only content the stub needs — the preset is the single source of truth for the repo's Renovate behavior [@readme].

2. Commit the stub. Renovate picks it up on its next scheduled run (the preset schedules weekly) [@default-json].

## What the repo keeps locally

Nothing. Every rule — `minimumReleaseAge`, `packageRules`, `prHourlyLimit`, `branchConcurrentLimit`, `lockFileMaintenance`, `vulnerabilityAlerts`, and the rest — lives in the shared preset, not in the repo [@default-json]. A repo that needs a local override must do it in its own `renovate.json`, which is outside this guide's default path; the intended steady state is a stub only.

## Verification

After the stub lands, the repo's next Renovate run should open PRs (or the dependency dashboard) matching the preset's behavior — weekly schedule, 7-day minimum release age, minor/patch/pin/digest automerge, majors manual [@default-json]. If a repo already has a `renovate.json` with rules, replace it with the stub rather than merging the two, or the repo will drift from the fleet.

See [Shared preset](../concepts/shared-preset) for the concept, [Preset consumption](../architecture/preset-consumption) for how the stub flows into the preset, and [Preset keys](../reference/preset-keys) for the exact keys the preset sets.
