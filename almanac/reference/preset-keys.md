---
title: "Preset keys"
summary: "Exact lookup of every key in the shared preset's default.json — value, meaning, and why it is set."
topics: [reference, preset]
sources:
  - id: default-json
    type: file
    path: default.json
---

This page is the exact lookup for every key in the shared preset's `default.json`. It covers the file's top-level keys and its `packageRules` entries, and states the value, meaning and rationale for each. Managed repos consume this preset verbatim through a stub `renovate.json`, so the values here are the values every managed repo runs [@default-json].

## Schema and extends

| Key | Value | Meaning |
| --- | --- | --- |
| `$schema` | `https://docs.renovatebot.com/renovate-schema.json` | Points the file at Renovate's official JSON schema for editor validation [@default-json]. |
| `extends` | `["config:recommended", ":dependencyDashboard", "schedule:weekly"]` | Pulls in Renovate's recommended base config, the dependency dashboard, and a weekly schedule [@default-json]. |

## Dashboard and automerge

| Key | Value | Meaning |
| --- | --- | --- |
| `dependencyDashboard` | `true` | Enables the dependency dashboard, an overview of open dependency PRs per repo [@default-json]. |
| `platformAutomerge` | `true` | Uses the platform's native automerge mechanism [@default-json]. |
| `prCreation` | `"not-pending"` | PRs are not created in a pending state [@default-json]. |
| `internalChecksFilter` | `"strict"` | Require internal checks to pass before a PR can be automerged [@default-json]. |

## Release age and rate limits

| Key | Value | Meaning |
| --- | --- | --- |
| `minimumReleaseAge` | `"7 days"` | Delays PRs for a package until it has been released for at least 7 days [@default-json]. |
| `prHourlyLimit` | `2` | Caps PR creation at 2 per hour per repo [@default-json]. |
| `branchConcurrentLimit` | `5` | Caps concurrent open branches per repo at 5 [@default-json]. |

## Lock-file maintenance and package rules

| Key | Value | Meaning |
| --- | --- | --- |
| `lockFileMaintenance` | `{ "enabled": true, "automerge": false }` | Opens lock-file maintenance PRs, but never automerges them — lock-file churn stays manual [@default-json]. |
| `packageRules` | Two entries (see below) | Per-update-type automerge rules [@default-json]. |

`packageRules` contains:

| Description | matchUpdateTypes | automerge |
| --- | --- | --- |
| `Safe automerge non-major` | `["minor", "patch", "pin", "digest"]` | `true` |
| `Majors manual` | `["major"]` | `false` |

## Vulnerability alerts

| Key | Value | Meaning |
| --- | --- | --- |
| `vulnerabilityAlerts` | `{ "enabled": true, "minimumReleaseAge": null }` | Enables vulnerability alert PRs and exempts them from the 7-day release-age cooldown — `minimumReleaseAge: null` clears the cooldown for these PRs [@default-json]. |

## See also

For the reasoning behind the automerge split, see [Automerge policy](../decisions/automerge-policy); for the release-age cooldown, see [Supply-chain cooldown](../decisions/supply-chain-cooldown); for rate limits, see [Rate-limit throttling](../decisions/rate-limit-throttling). For how the preset is consumed, see [Preset consumption](../architecture/preset-consumption) and [Shared preset](../concepts/shared-preset).
