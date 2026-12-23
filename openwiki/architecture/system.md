---
type: architecture
title: "Components and data flow"
description: "Components and data flow with maintained source references and explicit evidence limits."
tags: [local, documentation]
verified:
  - by: openwiki/0.7.2
    at: 2026-10-19T15:42:23.559Z
sources:
  - id: openwiki-source-4519a903f5e72b8e826d671c
    resource: repo://MODEL.md
generated: { by: "codex", at: "2026-10-18T12:13:12.254Z" }
---

# Components and data flow

Plain HTML/CSS/JavaScript sources define deterministic scenario calculations, seeded uncertainty paths and presentation. A Node built-in-only build inlines the sources into two self-contained HTML artifacts. Visitor inputs remain browser-local under the documented privacy controls; no runtime AI, account or backend is required. Social weights are heuristics and do not silently alter technology curves.

```mermaid
flowchart LR
 A[Explicit user assumptions] --> M[Deterministic model and seeded paths]
 M --> C[Capability and work curves]
 A --> S[Heuristic social scenario weights]
 M --> V[Local browser presentation]
 S --> V
 B[Node build from src] --> H[Self-contained HTML]
```

## Authorities and decisions

Read the [maintained architecture](../../MODEL.md) for component contracts, design reasons and restrictions. This page routes to that source; it is not a second independently editable architecture. Documentation generation does not release or merge the working tree.

[Start here](../quickstart.md) · [Operations](../operations/use-and-verify.md)
