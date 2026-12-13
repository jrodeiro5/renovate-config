---
title: Coverage Map
summary: Frozen page inventory for this first wiki build.
topics: [reference]
sources: []
---

## Page Inventory

### Root

- path: almanac/getting-started.md
  slug: getting-started
  purpose: Front door to the wiki — what this repo is, where knowledge lives, how to navigate.
  links: architecture/preset-consumption, reference/preset-keys, decisions/supply-chain-cooldown, decisions/rate-limit-throttling, decisions/automerge-policy, guides/adopting-the-preset, guides/updating-the-preset, concepts/shared-preset
  evidence: README.md, default.json

### Concepts

- path: almanac/concepts/shared-preset.md
  slug: shared-preset
  purpose: The concept of a shared Renovate preset consumed by managed repos through a stub renovate.json.
  links: architecture/preset-consumption, reference/preset-keys, guides/adopting-the-preset
  evidence: README.md, default.json

### Architecture

- path: almanac/architecture/preset-consumption.md
  slug: preset-consumption
  purpose: How the preset flows from this repo into every managed repo — the stub extends contract, the extends chain, and what the preset owns vs. what each repo keeps.
  links: concepts/shared-preset, reference/preset-keys, guides/adopting-the-preset
  evidence: README.md, default.json

### Decisions

- path: almanac/decisions/supply-chain-cooldown.md
  slug: supply-chain-cooldown
  purpose: Why the preset applies a 7-day minimumReleaseAge and why vulnerability alerts bypass it.
  links: reference/preset-keys, architecture/preset-consumption
  evidence: default.json, README.md, git log a4d64ea

- path: almanac/decisions/rate-limit-throttling.md
  slug: rate-limit-throttling
  purpose: Why prHourlyLimit and branchConcurrentLimit exist — GitHub secondary rate limits across 37 repos.
  links: reference/preset-keys, architecture/preset-consumption
  evidence: default.json, git log b282d02

- path: almanac/decisions/automerge-policy.md
  slug: automerge-policy
  purpose: The automerge policy — minor/patch/pin/digest automerge, majors manual, lock-file maintenance never automerged, internalChecksFilter strict.
  links: reference/preset-keys, decisions/supply-chain-cooldown
  evidence: default.json

### Guides

- path: almanac/guides/adopting-the-preset.md
  slug: adopting-the-preset
  purpose: How a managed repo adopts the shared preset via a stub renovate.json and what the repo keeps locally.
  links: concepts/shared-preset, architecture/preset-consumption, reference/preset-keys
  evidence: README.md, default.json

- path: almanac/guides/updating-the-preset.md
  slug: updating-the-preset
  purpose: How to change the shared preset safely — edit default.json, validate, commit, and what downstream repos experience.
  links: architecture/preset-consumption, reference/preset-keys, decisions/supply-chain-cooldown
  evidence: default.json, README.md

### Reference

- path: almanac/reference/preset-keys.md
  slug: preset-keys
  purpose: Exact lookup of every default.json key — value, meaning, and why it is set.
  links: architecture/preset-consumption, concepts/shared-preset, decisions/supply-chain-cooldown, decisions/rate-limit-throttling, decisions/automerge-policy
  evidence: default.json
