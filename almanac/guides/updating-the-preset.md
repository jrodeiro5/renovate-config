---
title: "Updating the preset"
summary: "How to change the shared preset safely: edit default.json, validate the JSON, commit, and what downstream repos experience."
topics: [guides, maintenance]
sources:
  - id: default-json
    type: file
    path: default.json
  - id: readme
    type: file
    path: README.md
---

Updating the preset means editing `default.json` in this repo and committing. Because every managed repo extends this preset through a stub `renovate.json`, a change here propagates to the whole fleet on the next Renovate run — there is no per-repo deploy step [@readme].

## When to use this

Use this guide when a rule in the preset needs to change — for example a different minimum release age, a new automerge rule, or a rate-limit adjustment.

## Steps

1. Edit `default.json`. The file is the entire preset: its `$schema` points at Renovate's official schema, and its `extends` chain pulls in `config:recommended`, `:dependencyDashboard` and `schedule:weekly` [@default-json]. Change only the keys that need to change; the rest of the fleet depends on them.

2. Validate the JSON before committing. The file is plain JSON — a parse error or an unknown key is the most likely failure mode. Check that the file parses and that every key is a key Renovate accepts, since the preset is consumed verbatim by every managed repo.

3. Commit the change. Keep each change to one concern.

## What downstream repos experience

Managed repos do not receive a notification or a re-deploy. They pick up the new rules on their next scheduled Renovate run — weekly, per the preset's `schedule:weekly` — and any change to automerge or release-age behavior applies to the PRs opened from that run onward [@default-json]. A change to `minimumReleaseAge`, for example, is visible in how freshly-published versions become eligible for PRs; a change to `packageRules` changes which update types automerge.

Because the preset is shared, a careless edit affects every managed repo at once. Read [Preset keys](../reference/preset-keys) for the exact meaning of each key before changing one, and check the related decision pages — [Supply-chain cooldown](../decisions/supply-chain-cooldown) for the release-age rule, [Preset consumption](../architecture/preset-consumption) for how the preset flows downstream — before editing.

## Recovery

If a change causes a fleet-wide problem, revert the commit in this repo. The preset's history makes the change easy to identify; reverting restores the previous rules for the next run.
