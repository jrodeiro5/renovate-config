---
title: "Automerge policy"
summary: "Which Renovate updates the shared preset automerges: minor, patch, pin and digest updates automerge, majors stay manual, and lock-file maintenance never automerges."
topics: [decisions, automerge]
sources:
  - id: default-json
    type: file
    path: default.json
---

The automerge policy in the shared preset is a narrow, conservative gate: minor, patch, pin and digest updates merge themselves, major updates always wait for a human, and lock-file maintenance PRs are opened but never automerged. It exists so that routine dependency churn flows through without babysitting while the changes most likely to break a repo — majors and lock-file churn — stay in a person's hands.

## Context

Every managed repo extends the preset through a stub `renovate.json`, so the automerge behavior is defined once, centrally, rather than per repo. The policy is set in `default.json` through a combination of top-level keys and `packageRules` [@default-json].

The forces at play: a large fleet of repos means most updates are routine patch and minor bumps that can be merged without review, but majors carry breaking-change risk and should never merge unattended. Lock-file maintenance is automated plumbing whose PRs are noise, not signal, so it is deliberately kept out of the automerge path.

## Decision

`default.json` sets `platformAutomerge: true` and `prCreation: "not-pending"`, and defines two package rules [@default-json]:

- `matchUpdateTypes: ["minor", "patch", "pin", "digest"]` with `automerge: true` — routine updates merge on their own.
- `matchUpdateTypes: ["major"]` with `automerge: false` — majors stay manual.

`lockFileMaintenance` is set to `{ "enabled": true, "automerge": false }`, so lock-file maintenance PRs are still created but never automerged [@default-json].

`internalChecksFilter: "strict"` is also set at the top level, which requires internal CI checks to pass before a PR can be automerged rather than letting an unchecked or pending state merge [@default-json].

## Consequences

Routine updates flow through without manual review, which is the point of the preset; majors and lock-file maintenance always require a human, which keeps the risky or noisy changes visible. The strict internal-checks filter means an automerge that would land on a red or unverified PR does not happen silently — the PR waits for checks instead.

This policy is one of the pieces of the shared preset; see [Preset keys](../reference/preset-keys) for the exact values and [Supply-chain cooldown](./supply-chain-cooldown) for the minimum-release-age rule that sits alongside it.
