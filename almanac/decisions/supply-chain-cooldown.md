---
title: "Supply-Chain Cooldown"
summary: "Why the preset applies a 7-day minimumReleaseAge and why vulnerability alerts bypass it with minimumReleaseAge: null."
topics: [decisions, supply-chain]
sources:
  - id: default-json
    type: file
    path: default.json
  - id: readme
    type: file
    path: README.md
---

# Supply-Chain Cooldown

The preset applies a 7-day `minimumReleaseAge` to every dependency update and then exempts vulnerability alerts from that cooldown. The 7-day window gives the ecosystem time to catch a compromised release before any managed repo consumes it; the vulnerability-alert bypass keeps security fixes from waiting a week.

## Context

The rules mirror a retired self-hosted `~/renovate/config.js`, which used a 7-day minimumReleaseAge cooldown against supply-chain worms [@readme]. The threat is a freshly published malicious or broken release: a repo that updates the moment a version ships would pull that release into production. A minimum age of 7 days means a managed repo only ever consumes a release that has already been sitting in the registry for a week, by which point most supply-chain incidents are known and the release is pulled or deprecated.

## Decision

`default.json` sets `"minimumReleaseAge": "7 days"` [@default-json]. On top of that, the `vulnerabilityAlerts` block sets `"minimumReleaseAge": null`, which overrides the global cooldown for vulnerability alerts specifically [@default-json]. The `vulnerabilityAlerts` block also sets `"enabled": true`, so alerts run and bypass the cooldown.

## Consequences

- Every dependency update waits at least 7 days after the release date, except vulnerability alerts.
- Security fixes do not wait a week: a critical CVE that lands in a dependency is consumed as soon as it is published, not seven days later.
- The cooldown applies to the preset globally, so it affects every managed repo at once — a managed repo cannot shorten it without overriding the preset locally.
- The `null` bypass is scoped to vulnerability alerts only; package updates still wait the full 7 days.

The preset is the owner of this policy, and the [Preset Consumption](../architecture/preset-consumption) page explains how it reaches every managed repo. The exact key values are listed in the [Preset Keys](../reference/preset-keys) reference.
