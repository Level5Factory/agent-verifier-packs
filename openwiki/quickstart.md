---
type: Guide
id: quickstart
title: Quickstart
description: What agent-verifier-packs is for, what it holds today, and where to read about packs.
tags: [quickstart, overview, packs]
provenance:
  source: synthesis
links:
  - rel: references
    to: checks-and-merging
  - rel: depends-on
    to: agent-verifier/packs-and-suites
    note: What a pack is and how one is switched on.
verified:
  - by: openwiki/0.11.0
    at: 2026-12-22T12:14:57.775Z
sources:
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "claude-code", at: "2026-12-22T12:14:57.775Z" }
---

# Quickstart

This repository is for packs of checks for [agent-verifier](https://github.com/Level5Factory/agent-verifier), which checks what an AI agent says and does. A pack is a check that runs only when a project's configuration names it.

## What exists today

**There are no packs here yet.** The repository holds a README, two licence files, and the workflows that check pull requests. agent-verifier itself is still being designed, so nothing can run a pack yet.

agent-verifier's [list of work packages](https://github.com/Level5Factory/agent-verifier/blob/main/docs/roadmap/packages.json) puts its first general packs in a `packs` folder of that repository. Which packs belong here instead has not been written down yet.

## Where to go

| Task | Start here |
| --- | --- |
| Learn what a pack is | [Packs and suites](https://github.com/Level5Factory/agent-verifier/blob/main/openwiki/concepts/packs-and-suites.md), in the agent-verifier wiki |
| See when packs can be built | Package V13 in [agent-verifier's roadmap](https://github.com/Level5Factory/agent-verifier/blob/main/docs/ROADMAP.md#3-the-packages) |
| Open a pull request here | [Checks and merging](operations/checks-and-merging.md) |
| Update this wiki | [How this wiki is written](INSTRUCTIONS.md) |

## Licence

Everything here is under the Apache License 2.0 or the MIT licence, at the user's choice. A contribution comes under both.
