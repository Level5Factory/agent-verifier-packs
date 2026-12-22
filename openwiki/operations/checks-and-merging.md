---
type: process
id: operations-checks-and-merging
title: Checks and merging
description: Which checks run on a pull request, and what has to pass before it merges by itself. In use today.
tags: [ci, pull-requests, contributing]
provenance:
  source: synthesis
verified:
  - by: openwiki/0.11.0
    at: 2026-12-22T12:39:56.200Z
sources:
  - id: openwiki-source-cd9ba4e69e55e460553a85cc
    resource: repo://.github/workflows/checks.yml
  - id: openwiki-source-4da3293eda4b985c138127a5
    resource: repo://.github/workflows/review-and-merge.yml
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "claude-code", at: "2026-12-22T12:39:56.200Z" }
---

# Checks and merging

This page describes what is in use today. The [README](https://github.com/Level5Factory/agent-verifier-packs/blob/main/README.md#contributing) has the short version, and says which changes a person merges.

## What runs on GitHub

`.github/workflows/checks.yml` runs on every pull request, and when a person pushes or merges to `main`. Six of its jobs have to pass: `checks / build`, `checks / types`, `checks / tests`, `checks / lint`, `checks / secrets` and `checks / security`. They come from a workflow that Level5Factory's repositories share. [The guide to the checks](https://github.com/Level5Factory/common-agent-infrastructure-operations/blob/main/docs/checks.md) says what each one runs.

The first pack needs a test from the start, because `checks / tests` fails on code without one.

`.github/workflows/review-and-merge.yml` runs beside it. It does nothing while the pull request is a draft. Once it is marked ready:

1. The job `call / review` waits for the six jobs above. If one of them fails, Claude does not review the change, and `call / review` fails too.
2. If all of them pass, Claude reviews the change.
3. If the review approves, `call / merge` merges the change, unless it is one that a person merges.

**A pull request has not merged?** Open the run of `call / review` first, and then the one of `call / merge`. The summary says why.

Both jobs come from a shared workflow too. The review needs the secret `CLAUDE_CODE_OAUTH_TOKEN` or `ANTHROPIC_API_KEY`. Without one, nothing is reviewed and nothing merges by itself. [The guide to review and merge](https://github.com/Level5Factory/common-agent-infrastructure-operations/blob/main/docs/review-and-merge.md) says what happens in every other case, such as a conflict or a pull request from a fork.

A merge that the workflow makes does not start the checks on `main` again.
