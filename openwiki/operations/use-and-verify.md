---
type: operations
title: "Standalone use, recovery and verification"
description: "Standalone use, recovery and verification with maintained source references and explicit evidence limits."
tags: [local, documentation]
sources:
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-d0a3e0a562bf9618b0522155
    resource: repo://REPO-NOTES.md
  - id: openwiki-source-8963e00a520ba6fd54c2ab71
    resource: repo://REVIEW.md
  - id: openwiki-source-cbd647eee54921144f512eef
    resource: repo://TESTING.md
generated: { by: "codex", at: "2026-10-19T15:25:14.656Z" }
verified:
  - by: openwiki/0.7.2
    at: 2026-10-19T15:42:23.559Z
---

# Standalone use, recovery and verification

## Install and run

Open ai-work-human-futures-offline.html directly in a browser; the README documents file:// and offline use. index.html is the matching self-contained site build. Development requires Node 20 or newer: npm run build, npm test, and npm run serve. Preview uses loopback port 4178 with the /ai-work-human-futures/ subpath. Edit src rather than generated HTML.

## Stop and recover

Close the browser tab or owning preview server normally. Rebuild generated HTML from src after source changes. Use the existing import/privacy controls and version checks; do not commit visitor profiles or private inputs. The test document distinguishes deterministic checks from browser/manual observations.

## Actual evidence and proposed work

Read [setup](../../README.md) and [testing/status](../../TESTING.md). Commands listed here are instructions, not claims that this documentation task executed them. Existing blockers, unchecked manual tests and historical test dates remain intact. Proposed work never replaces verified behavior.

This wiki was generated through the official OpenWiki Codex lifecycle. Viewing requires no model or OmniLAB. A separate scoped local documentation library can render these same approved Markdown pages with ordinary search and local diagram assets. Native viewer limitations and tool-installation details belong to the shared documentation-tool guide. No chat history or personal memory belongs in a project wiki.

[Start here](../quickstart.md)

## Repository notes and explained reviews

Use [repository notes](../../REPO-NOTES.md) to find maintained authorities and
[the review contract](../../REVIEW.md) for correctness/security evidence,
plain-language before/after explanations, draft fix tasks and human integration
review. These instructions do not enable inference or expand runtime permissions.
Queued reviews remain blocked while the local reviewer is unqualified.
