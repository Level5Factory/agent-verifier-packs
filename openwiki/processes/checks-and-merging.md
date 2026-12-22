---
type: process
id: processes-checks-and-merging
title: Checks and merging
description: Which checks run on a pull request, and what has to pass before it merges by itself. In use today.
tags: [ci, pull-requests, contributing]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-22T13:35:36.848Z
sources:
  - id: openwiki-source-cd9ba4e69e55e460553a85cc
    resource: repo://.github/workflows/checks.yml
  - id: openwiki-source-4da3293eda4b985c138127a5
    resource: repo://.github/workflows/review-and-merge.yml
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "coding-agent", at: "2026-12-22T13:35:36.848Z" }
---

# Checks and merging

This page describes what is in use today. The [README](https://github.com/Level5Factory/agent-verifier-packs/blob/main/README.md#contributing) has the short version, and names some of the changes that a person merges. [The guide to review and merge](https://github.com/Level5Factory/common-agent-infrastructure-operations/blob/main/docs/review-and-merge.md#what-happens-to-a-pull-request) names the rest, such as a change to a lockfile or to the settings of a linter.

## What runs on GitHub

`.github/workflows/checks.yml` runs on every pull request, and when a person pushes or merges to `main`. Each of its jobs has to pass: `checks / build`, `checks / types`, `checks / tests`, `checks / lint`, `checks / secrets`, `checks / security` and `checks / docs`, which checks the format of this wiki. They come from a workflow that Level5Factory's repositories share. [The guide to the checks](https://github.com/Level5Factory/common-agent-infrastructure-operations/blob/main/docs/checks.md) says what each one runs.

The first pack needs a test from the start, because `checks / tests` fails on code without one.

`.github/workflows/review-and-merge.yml` runs beside it. It does nothing while the pull request is a draft. Once it is marked ready:

1. The job `call / review` waits for every check on the commit. If one fails, Claude does not review the change, and `call / review` fails too.
2. If they pass, Claude reviews the change.
3. If the review approves, `call / merge` merges the change, unless it is one that a person merges.

The file lists some of the jobs under `checks:`, and `checks / docs` is not one of them. It has to pass all the same, because the workflow waits for [every check on the commit](https://github.com/Level5Factory/common-agent-infrastructure-operations/blob/main/docs/review-and-merge.md#know-before-you-rely-on-it).

**A pull request has not merged?** If Claude asked for changes, they are in its review on the pull request. Otherwise open the run of `call / review` first, and then the one of `call / merge`. The summary or the log of the job that stopped it says why.

Both jobs come from a shared workflow too. The review needs the secret `CLAUDE_CODE_OAUTH_TOKEN` or `ANTHROPIC_API_KEY`. Without one, nothing is reviewed and nothing merges by itself. The guide above says what happens in every other case, such as a conflict or a pull request from a fork.

A merge that the workflow makes does not start the checks on `main` again.
