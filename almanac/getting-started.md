---
title: "Getting Started"
summary: "Front door to the renovate-config wiki: what this repo is, where the knowledge lives, and how to navigate it."
topics: [preset]
sources:
  - id: readme
    type: file
    path: README.md
  - id: default-json
    type: file
    path: default.json
---

# Getting Started

This repository is a shared Renovate preset. Every managed repo extends it via a stub `renovate.json` of the form `{ "extends": ["github>jrodeiro5/renovate-config"] }`, and Renovate merges this repo's `default.json` into that repo's own configuration [@readme]. The repo is intentionally small: one preset file, a README, and logo assets, with no code of its own.

The wiki records the durable knowledge behind that one file: the concept of the shared preset, the architecture of how it flows into managed repos, the decisions that shaped it, and the exact keys it defines. It is meant for a future agent or maintainer who needs to change the preset without rediscovering the reasoning from git history.

## Where to start

- New to the repo: read [Shared Preset](concepts/shared-preset) first — it explains the stub-extends contract and why the preset exists.
- Changing the preset: read [Preset Consumption](architecture/preset-consumption) to understand what the preset owns versus what each managed repo keeps, then check [Preset Keys](reference/preset-keys) for the exact contract.
- Wondering why a rule exists: the [Supply-Chain Cooldown](decisions/supply-chain-cooldown) and [Rate-Limit Throttling](decisions/rate-limit-throttling) decisions explain the non-obvious values in `default.json`.
- Adopting or updating the preset: see [Adopting the Preset](guides/adopting-the-preset) and [Updating the Preset](guides/updating-the-preset).
- Automerge policy: see [Automerge Policy](decisions/automerge-policy).

## How the wiki is organized

The wiki is a Markdown tree under `almanac/`. Folders describe page type — `concepts/`, `architecture/`, `decisions/`, `guides/`, `reference/` — while topics describe subject matter. Every page carries frontmatter with a title, a one-sentence summary, topics, and the file evidence it cites.

The preset's own values live in `default.json` [@default-json]. The README states the intent — rules mirror a retired self-hosted `~/renovate/config.js` [@readme] — and the wiki elaborates on that intent. When code and the wiki disagree, the code wins.
