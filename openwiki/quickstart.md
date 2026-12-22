---
type: guide
id: quickstart
title: Quickstart
description: What agent-verifier-packs is for, what it holds today, and where to go for each task.
tags: [quickstart, overview, packs]
provenance:
  source: synthesis
links:
  - rel: depends-on
    to: level5factory-agent-verifier/concepts-design
    note: What a pack is.
verified:
  - by: openwiki/0.11.0
    at: 2026-12-22T12:38:03.227Z
sources:
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "claude-code", at: "2026-12-22T12:38:03.227Z" }
---

# Quickstart

This repository is for packs of checks for [agent-verifier](https://github.com/Level5Factory/agent-verifier), which checks what an AI agent says and does. A pack is a check that runs only when a project's configuration names it.

## What exists today

**There are no packs here yet.** Besides this wiki, the repository holds a README, `AGENTS.md`, two licence files, and the workflows that check, review and merge pull requests.

The general packs, such as the one for licences, are planned in [agent-verifier itself](https://github.com/Level5Factory/agent-verifier/blob/main/docs/ARCHITECTURE.md#11-checks-that-agents-run-by-hand-today-moved-in). Which packs belong here has not been written down yet.

A pack needs the verifier to run it. [agent-verifier's quickstart](https://github.com/Level5Factory/agent-verifier/blob/main/openwiki/quickstart.md) says what of it exists.

## Where to go for a task

| Task | Start here |
| --- | --- |
| Learn what a pack, a suite and a rule are | [The design in short](https://github.com/Level5Factory/agent-verifier/blob/main/openwiki/concepts/design.md), in agent-verifier's wiki |
| Add a pack | [Work package V14](https://github.com/Level5Factory/agent-verifier/issues/14) of agent-verifier, which brings the interface for packs, a template and a guide for their authors |
| Open a pull request here | [Checks and merging](operations/checks-and-merging.md) |
| Update this wiki | [How this wiki is written](INSTRUCTIONS.md) |
