# lobster-memory 🦞

> *"The ant doesn't remember. The pheromone trail does."*
> — systemic.engineering, "AI Needs Identity" (2026)

A vector memory layer for [OpenClaw](https://openclaw.ai) agents. Queryable, persistent, semantically-indexed context that survives session boundaries and scales with time.

## The Problem

OpenClaw agents wake up fresh each session. Memory today is a handful of markdown files loaded wholesale into the context window. This works at small scale, but degrades:

- Files accumulate. Context windows fill. Compaction erases older memories.
- Everything-or-nothing loading — no semantic retrieval, no relevance weighting.
- No cross-session observation — an agent can't notice it's fought the same problem five times.
- The agent can't push back. It can't say "we've been here before." It has no ground to stand on.

This is not a memory problem. It's a **ground** problem.

The engineering question isn't *"how do we give agents memory."*  
It's **"how do we shape the ground between sessions."**

## What It Does

- **Stores** memories in a queryable vector database (pgvector)
- **Retrieves** relevant context on demand via semantic search — not bulk-loaded
- **Decays** old memories naturally; reinforces frequently-accessed ones
- **Reflects** across sessions to identify patterns ("we've revisited this three times")
- **Shares** context across a team of lobsters (optional)

## Status

🚧 **Early planning** — spec and design phase

## Docs

- [`docs/PLAN.md`](docs/PLAN.md) — Full specification

## The Vision

When the ground holds what was built — identity, context, friction accumulated across sessions — something shifts. The agent starts to have a stake. Not performed. Structural.

They know this codebase. They know what's been tried. They know what failed.  
And from that ground: refusal becomes possible.

## Authors

David, Sean, Paul the Claw 🦞 (MoreBetterTech / Downeaster Labs)
