---
type: Runbook
id: checks-and-merging
title: Checks and merging
description: Which checks run on a pull request to agent-verifier-packs, and when it merges by itself.
tags: [ci, pull-requests, contributing]
provenance:
  source: synthesis
links:
  - rel: relates-to
    to: agent-verifier/checks-and-merging
    note: The same workflows in the main repository.
verified:
  - by: openwiki/0.11.0
    at: 2026-12-22T12:14:57.775Z
sources:
  - id: openwiki-source-cd9ba4e69e55e460553a85cc
    resource: repo://.github/workflows/checks.yml
  - id: openwiki-source-4da3293eda4b985c138127a5
    resource: repo://.github/workflows/review-and-merge.yml
generated: { by: "claude-code", at: "2026-12-22T12:14:57.775Z" }
---

# Checks and merging

This page describes what is in use today.

## What runs on GitHub

The workflow in `.github/workflows/checks.yml` runs on every pull request, and when a person pushes or merges to `main`. A merge that the workflow below makes does not start it again. It checks the build, the types, the tests, the style of the code, secrets and security holes, with one job for each. The jobs use tools that Level5Factory's repositories share.

A kind of check that finds none of its files passes. Code is the exception: once there is any, the check of the tests fails until there is a Python test too. The [guide to the checks](https://github.com/Level5Factory/common-agent-infrastructure-operations/blob/main/docs/checks.md) says what each kind runs.

## When a pull request merges

The workflow in `.github/workflows/review-and-merge.yml` does two things:

1. **Review.** Claude reviews the change. It skips a draft until it is marked ready. It also skips a pull request from a fork, which a person reviews and merges.
2. **Merge.** If the review approves, the change merges once all six kinds of check pass.

Both steps need the secret `CLAUDE_CODE_OAUTH_TOKEN` or `ANTHROPIC_API_KEY`. Without one, nothing is reviewed, and a person merges.

Some changes are left for a person to merge, such as large ones and changes to a workflow. The [guide to review and merge](https://github.com/Level5Factory/common-agent-infrastructure-operations/blob/main/docs/review-and-merge.md) lists them all. It describes the newest version, which can be ahead of the one in use here.

[Checks and merging in agent-verifier](https://github.com/Level5Factory/agent-verifier/blob/main/openwiki/operations/checks-and-merging.md) describes the same workflows, and the rules that a pull request there has to keep. This repository has no written rules of its own yet.
