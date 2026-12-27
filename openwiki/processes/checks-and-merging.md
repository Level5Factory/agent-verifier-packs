---
type: process
id: processes-checks-and-merging
title: Checks and merging
description: Which checks run on a pull request, and what has to pass before it merges by itself. In use today.
tags: [ci, pull-requests, contributing]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-27T12:48:59.334Z
sources:
  - id: openwiki-source-cd9ba4e69e55e460553a85cc
    resource: repo://.github/workflows/checks.yml
  - id: openwiki-source-df6b122c1fbe7edcfc736971
    resource: repo://.github/workflows/code-scanning.yml
  - id: openwiki-source-4da3293eda4b985c138127a5
    resource: repo://.github/workflows/review-and-merge.yml
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "coding-agent", at: "2026-12-22T13:35:36.848Z" }
---

# Checks and merging

This page describes what is in use today. The [README](https://github.com/Level5Factory/agent-verifier-packs/blob/main/README.md#contributing) has the short version.

## What runs on GitHub

`.github/workflows/checks.yml` runs on every pull request, and when a person pushes or merges to `main`. Each of its jobs has to pass: `checks / build`, `checks / types`, `checks / tests`, `checks / lint`, `checks / secrets`, `checks / security` and `checks / docs`, which checks the format of this wiki. They come from a workflow that Level5Factory's repositories share. [The guide to the checks](https://github.com/Level5Factory/common-agent-infrastructure-operations/blob/main/docs/checks.md) says what each one runs.

The first pack needs a test from the start, because `checks / tests` fails on code without one.

`.github/workflows/code-scanning.yml` has GitHub's CodeQL look for security faults in the workflows, and in Python code once there is any, on every pull request, when a person pushes or merges to `main`, and once a week. It adds two checks: `scan / scan` says that the scan ran, and `CodeQL` fails if the change brings a finding of the severity error, critical or high. [The guide to the checks](https://github.com/Level5Factory/common-agent-infrastructure-operations/blob/main/docs/checks.md#githubs-own-code-scanning) says what to do with a finding.

`.github/workflows/review-and-merge.yml` runs beside both. It does nothing while the pull request is a draft. Once it is marked ready:

1. The job `call / review` waits for every check on the commit. If one fails, Claude does not review the change, and `call / review` fails too.
2. If they pass, Claude reviews the change.
3. If the review approves, `call / merge` merges the change. No kind of file is left to a person, but GitHub can refuse the workflow a change to a file in `.github/workflows/`. [These commands](https://github.com/Level5Factory/agent-infrastructure-operations#review-and-merge) then merge it. The label `hold` keeps a pull request open.

The file lists some of the jobs under `checks:`, and `checks / docs` is not one of them. It has to pass all the same, because the workflow waits for [every check on the commit](https://github.com/Level5Factory/common-agent-infrastructure-operations/blob/main/docs/review-and-merge.md#know-before-you-rely-on-it).

**A pull request has not merged?** If Claude asked for changes, they are in its review on the pull request. Otherwise open the run of `call / review` first, and then the one of `call / merge`. The summary or the log of the job that stopped it says why.

Both jobs come from a shared workflow too. The review needs the secret `CLAUDE_CODE_OAUTH_TOKEN` or `ANTHROPIC_API_KEY`. Without one, the workflow reviews and merges nothing. The secret `PRIVATE_TERMS` can hold words that must not become public. Each review is searched for them before it is posted. [The guide to review and merge](https://github.com/Level5Factory/common-agent-infrastructure-operations/blob/main/docs/review-and-merge.md) says what happens in every other case, such as a conflict or a pull request from a fork.

A merge that the workflow makes does not start the checks or the scan on `main` again.
