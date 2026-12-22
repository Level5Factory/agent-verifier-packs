---
type: guide
id: instructions
title: How this wiki is written
description: The brief for whoever updates this wiki, a person or an agent. It says what to cover and what to leave out.
tags: [documentation]
provenance:
  source: primary
---

# How this wiki is written

This is the brief for whoever updates this wiki. An agent writes it with [OpenWiki](https://github.com/langchain-ai/openwiki). The formats and the steps are the same in all of Level5Factory's repositories, and [their guide](https://github.com/Level5Factory/common-agent-infrastructure-operations/blob/main/docs/documentation.md) describes them.

## What to cover

- Which packs this repository holds, what each one checks, and how to switch it on. Give each pack a page once it is there.
- What a change goes through before it merges.

## What to leave out

- What concerns another repository, such as the design of the verifier. Link to [agent-verifier's wiki](https://github.com/Level5Factory/agent-verifier/blob/main/openwiki/quickstart.md).
- What the README says already. Link to it.
- Anything from another project, private or a client's. Examples are invented.
- Lists of files or functions.

## Rules for an update

- Update the wiki when a piece of work is finished, or before a release. The agent that did the work does it.
- Always use OpenWiki's update. Its init deletes everything here except this file.
- Never change the `id` of a page, or the `namespace` in `manifest.ai-xf.yaml`. Other wikis link by them.
- To link to a page of agent-verifier's wiki, write `to: level5factory-agent-verifier/<id>`, and link to the page on GitHub in the text.
- Write in British English, in short sentences.
