---
name: DeepResearch
description: Systematic multi-phase deep research on any topic. USE WHEN deep research, deep dive, thorough investigation, systematic study, comprehensive analysis, research topic deeply, exhaustive research.
version: 1.0.0
---

# DeepResearch

Systematic multi-phase research framework with multi-agent orchestration, external tool integration, and knowledge persistence.

## Workflow Routing

| Trigger | Depth | Workflow |
|---------|-------|----------|
| "quick deep research", "standard research on" | standard (2-3 min) | `Workflows/Standard.md` |
| "deep research", "deep dive into" | deep (5-10 min) | `Workflows/Deep.md` |
| "exhaustive research", "comprehensive study" | exhaustive (10-20 min) | `Workflows/Exhaustive.md` |

Default depth: **deep** (when user says "deep research [topic]")

## Context Files

| File | Load When |
|------|-----------|
| `ResearchFramework.md` | Always — 5-phase architecture |
| `SourceMatrix.md` | Always — data source orchestration rules |
| `HypothesisProtocol.md` | deep/exhaustive — hypothesis methodology |
| `OutputFormat.md` | Always — report template and persistence |

## Parameters

- **topic**: Research subject (required)
- **depth**: standard / deep / exhaustive (default: deep)
- **sources**: Optional local files/directories as input
- **interactive**: true/false — pause between phases for user input (default: false)
- **language**: Output language (default: 中文为主，专业术语英文)
