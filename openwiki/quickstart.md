---
type: guide
id: quickstart
title: Quickstart
description: What agent-verifier-packs is for, what it holds today, and where to go for each task.
tags: [quickstart, overview, packs]
links:
  - rel: depends-on
    to: level5factory-agent-verifier/concepts-design
    note: What a pack is.
verified:
  - by: openwiki/0.11.0
    at: 2026-12-22T14:05:00.474Z
sources:
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "coding-agent", at: "2026-12-22T14:05:00.474Z" }
---

# Quickstart

This repository is for packs for [agent-verifier](https://github.com/Level5Factory/agent-verifier), which checks what an AI agent says and does. A pack is one check or several that run only when a project's configuration names them.

## What exists today

**There are no packs here yet.** Besides this wiki, the repository holds a README, `AGENTS.md`, two licence files, and the workflows that check, review and merge pull requests.

The general packs, such as the one for licences, are planned in [agent-verifier itself](https://github.com/Level5Factory/agent-verifier/blob/main/docs/ARCHITECTURE.md#11-checks-that-agents-run-by-hand-today-moved-in). Which packs belong here has not been written down yet.

A pack needs the verifier to run it. [agent-verifier's quickstart](https://github.com/Level5Factory/agent-verifier/blob/main/openwiki/quickstart.md) says what of it exists.

## Where to go for a task

| Task | Start here |
| --- | --- |
| Learn what a pack, a suite and a rule are | [The design in short](https://github.com/Level5Factory/agent-verifier/blob/main/openwiki/concepts/design.md), in agent-verifier's wiki |
| Add a pack | [The guide to packs](https://github.com/Level5Factory/agent-verifier/blob/main/docs/PACKS.md#2-write-a-pack) and [its template](https://github.com/Level5Factory/agent-verifier/tree/main/templates/pack), in agent-verifier. The interface for packs may still change |
| Open a pull request here | [Checks and merging](processes/checks-and-merging.md) |
| Update this wiki | [How this wiki is written](INSTRUCTIONS.md) |
