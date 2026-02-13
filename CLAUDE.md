# CLAUDE.md

## Project Overview

This is a learning and experimentation playground for the [Mermaid](https://github.com/mermaid-js/mermaid) diagramming library. It contains reference documentation and examples for understanding Mermaid's architecture, syntax, and codebase.

## Key Files

- `MERMAID_REFERENCE.md` — Comprehensive reference for the mermaid-js/mermaid codebase including architecture, development commands, testing patterns, and contributing conventions

## Purpose

This repo serves as a workspace for:

- Learning Mermaid diagram syntax and capabilities
- Understanding Mermaid's internal architecture and rendering pipeline
- Prototyping diagram definitions before contributing upstream
- Exploring the 25+ supported diagram types (flowchart, sequence, class, ER, gantt, etc.)

## Mermaid Quick Reference

### Diagram Syntax

Mermaid diagrams are defined in fenced code blocks with the `mermaid` language identifier. Each diagram starts with a type keyword:

```text
flowchart TD      — Flowcharts (top-down, left-right, etc.)
sequenceDiagram   — Sequence diagrams
classDiagram      — Class diagrams
erDiagram         — Entity-relationship diagrams
gantt             — Gantt charts
stateDiagram-v2   — State diagrams
pie               — Pie charts
gitGraph          — Git branch visualizations
mindmap           — Mind maps
```

### Useful Links

- Live Editor: <https://mermaid.live/>
- Documentation: <https://mermaid.js.org/>
- GitHub: <https://github.com/mermaid-js/mermaid>

## Guidelines

- When creating example diagrams, use Mermaid's official syntax documented at https://mermaid.js.org/
- Refer to `MERMAID_REFERENCE.md` for details on Mermaid's internals (parser systems, rendering pipeline, diagram registration)
- Mermaid uses two parser systems: Jison (legacy) and Langium (modern) — new diagram types should prefer Langium
