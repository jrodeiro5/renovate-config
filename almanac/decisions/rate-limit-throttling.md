---
title: "Rate-Limit Throttling"
summary: "Why prHourlyLimit (2) and branchConcurrentLimit (5) exist: GitHub secondary rate limits across 37 repos sharing schedule:weekly."
topics: [decisions, rate-limit]
sources:
  - id: default-json
    type: file
    path: default.json
---

# Rate-Limit Throttling

The preset caps PR creation at 2 per hour per repo and simultaneous branch pushes at 5 per repo. The two limits exist because 37 repos share `schedule:weekly`, so they all wake around the same time each week and would otherwise burst past GitHub's secondary rate limits.

## Context

All managed repos share `schedule:weekly`, so they wake together — around Monday 3am — and would all try to open PRs at once. The commit that introduced the limits recorded the worst-case arithmetic: 37 repos × `prHourlyLimit` (2) = 74 PRs/hr across the whole install, well under GitHub's secondary limit of 500 content-creating requests/hour and 80/min. The same commit notes that `branchConcurrentLimit` caps simultaneous branch pushes per repo.

## Decision

`default.json` sets `"prHourlyLimit": 2` and `"branchConcurrentLimit": 5` [@default-json]. `prHourlyLimit` caps the number of PRs Renovate opens per hour in a repo; `branchConcurrentLimit` caps the number of simultaneous branches a repo can have open at once.

## Consequences

- The worst-case burst is 74 PRs/hr across the install, comfortably below the 500/hr and 80/min secondary limits.
- A single repo cannot open more than 2 PRs in an hour, so a noisy dependency sweep is throttled rather than bursting.
- A single repo cannot push more than 5 branches concurrently, which keeps the per-repo branch-creation footprint bounded.
- The limits are preset-wide: every managed repo inherits them, and a repo that needs a different limit must override the preset locally.

The exact key values are listed in the [Preset Keys](../reference/preset-keys) reference. The [Preset Consumption](../architecture/preset-consumption) page explains how the preset reaches every managed repo.
