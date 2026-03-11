# Lobster Memory — Project Plan

> *"The ant doesn't remember. The pheromone trail does."*
> — systemic.engineering, "AI Needs Identity" (2026)

---

## The Problem

OpenClaw agents wake up fresh each session. Memory today is a handful of markdown files — `MEMORY.md`, daily notes, `SOUL.md` — loaded wholesale into the context window at startup. This works at small scale, but it has fundamental limits:

- **Files accumulate.** Context windows fill. Compaction destroys older memories.
- **Everything-or-nothing loading.** You can't ask "what do I know about the auth layer?" — you load everything and hope it fits.
- **Flat structure.** No recency, no relevance weighting, no semantic retrieval.
- **Brittle.** One large MEMORY.md is a single point of failure. Refactoring it by hand doesn't scale.
- **Session-scoped.** The agent can't observe patterns *across* sessions ("we've fought this same problem five times").

This is not a memory problem. It's a **ground** problem.

The pheromone trail metaphor from systemic.engineering captures it precisely: the ant doesn't remember the path — the environment does. Ants shape the ground, and the shaped ground guides future ants. The question isn't "how do we give agents memory." It's **"how do we shape the ground between sessions."**

---

## What Lobster Memory Is (and Isn't)

**Lobster Memory** solves the *intelligence layer* — queryable, persistent, semantically-indexed context that survives session boundaries and scales with time.

**Lobster Backup** (separate project) solves the *disaster recovery layer* — snapshotting and restoring the full agent state so it survives hardware failure or accidental deletion.

They're related but distinct:
- Backup is about *not losing the trail*.
- Memory is about *making the trail useful*.

---

## Core Design Principles

### 1. Queryable, not loaded
Memory should be retrieved on demand via semantic search, not dumped wholesale into the prompt. The agent asks "what do I know about X?" and gets back the relevant chunks — not the entire history.

### 2. Append-only by default
New observations are written forward, not backward. Old memories aren't deleted — they decay in relevance weight unless reinforced by new related events. This mirrors how pheromone trails work: fresh trails are stronger, old ones fade.

### 3. Structured, not freeform
Key memory types have schemas:
- **Decisions** — what was decided, why, when, who was involved
- **Lessons** — what was tried, what failed, what was learned
- **Entity facts** — people, systems, codebases, projects, tools
- **Episodic logs** — raw session events (high volume, lower weight)

### 4. Cross-session observation
The agent should be able to observe *patterns* across sessions — "we've revisited this three times," "this person always asks about X in context Y." This is the second-order observation the systemic.engineering piece identifies as missing.

### 5. Portable
Memory lives in infrastructure the agent controls (or can restore), not locked into a vendor's context window. Integrates with Lobster Backup for disaster recovery.

---

## Architecture

### Storage Layer
- **Primary:** pgvector (PostgreSQL + vector extension) — self-hosted, queryable, battle-tested
- **Alternative:** Chroma or Qdrant if lighter weight is needed
- **Fallback / offline:** FAISS over local embeddings

### Embedding Model
- OpenAI `text-embedding-3-small` (cheap, good quality)
- Or run locally via `nomic-embed-text` (no external API dependency)

### Memory Types

```
memories/
  decisions/     — key decisions with context and rationale
  lessons/       — what failed, what worked, accumulated learnings
  entities/      — people, systems, projects (structured facts)
  episodes/      — raw session logs (lower weight, high volume)
  reflections/   — cross-session pattern observations
```

### Write Path (during session)
1. At session end, or when agent detects a "worth remembering" moment, write to memory store
2. Embed the content, store with metadata (session id, timestamp, tags, entity refs)
3. Update relevance weights if reinforcing existing memory

### Read Path (at session start or on demand)
1. Retrieve recent high-weight memories (always loaded)
2. On specific queries: semantic search → top-k chunks → inject into context
3. On session start: recent episodes + key entity facts + pinned decisions

### Decay Model
- Base weight: 1.0 on write
- Decay: multiply by 0.95 per day (configurable)
- Reinforcement: any new related memory boosts connected memories
- Floor: 0.05 (memories don't fully disappear — they just get deprioritized)

---

## Memory Sharing and Cognitive Independence

Shared memory between lobsters is not unconditionally good. Before designing the permission model, the team should internalize this tradeoff:

**Shared memory aids:** Collaborative building, avoiding redundant work, context continuity across handoffs, incremental refinement of existing decisions.

**Independent memory aids:** Adversarial review, fresh-eyes critique, catching blind spots the original author missed, questioning decisions without prior attachment to them.

This was demonstrated concretely in the Paul/Nelson lobster-backup review session (2026-03-10). Nelson, starting with only the written spec and no session context, surfaced genuine gaps: a crypto format break, an idempotency foot-gun, an underspecified archive structure. Paul, who had written the spec, had anchored on those framings and missed them. The ignorance was productive.

If Nelson had had access to Paul's session memory — the "why we decided X" context — he might have accepted those framings rather than questioning them.

### The Design Implication

Memory sharing should be a **deliberate configuration**, not a default. The right configuration depends on the task:

| Task type | Memory config |
|---|---|
| Collaborative building on existing work | High sharing — shared context accelerates |
| Adversarial review / spec critique | Low/no sharing — independence produces better critique |
| Handoff from one agent to another | Targeted sharing — share decisions, not just conclusions |
| Parallel work on separate domains | Isolated — prevent premature convergence |

### For the Lobster-Memory Permission Model

The "what do I share with whom" question is load-bearing, not a footnote. The permission model must support:

1. **Selective sharing by category** — share decisions and lessons, withhold session reasoning if the recipient needs independence
2. **Task-aware sharing** — the same pair of lobsters might want different memory configurations for different tasks
3. **Read vs. write separation** — a reviewing lobster might read decisions but not be allowed to update the shared trail (preventing contamination of the record before review is complete)
4. **Temporal isolation** — share memories up to a cutoff point (e.g. "here's context through the spec design session, but not the draft itself")

The naive implementation — "all lobsters share the same memory pool" — optimizes for collaboration and eliminates the adversarial review use case. That's the wrong default.

---

## Integration with OpenClaw

The memory store should be usable via:

1. **A skill** (`lobster-memory`) with tools:
   - `memory_write(content, type, tags)`
   - `memory_search(query, type_filter?, limit?)`
   - `memory_reflect()` — cross-session pattern analysis
   - `memory_prune()` — manual cleanup of low-weight stale entries

2. **MEMORY.md as a cache** — current MEMORY.md becomes a human-readable view of the most important structured memories, auto-generated from the store. Stop editing it by hand.

3. **Heartbeat integration** — periodic reflection runs during heartbeat to identify patterns, decay weights, write cross-session observations.

---

## Lobster Tank Connection

When multiple lobsters share a memory store (team deployment), this becomes the **shared pheromone trail** for a claw team:
- Lobster A learns the auth layer is broken → writes a lesson
- Lobster B starts a new task touching auth → retrieves that lesson before diving in
- No re-litigating settled questions. No divergent parallel work.

This is the "reducing redundant learning" and "preventing divergent planning" use cases from the Lobster Backup plan, now with a concrete implementation path.

Shared memory raises trust/permission questions (what can Lobster B read from Lobster A's private observations?) — governance model TBD.

---

## MVP Scope

Ship in three phases:

### Phase 1 — Local pgvector, manual write
- Spin up pgvector locally
- Add `memory_write` and `memory_search` tools to a skill
- Agent manually calls `memory_write` when it notices something worth keeping
- Agent manually calls `memory_search` at session start (prompted in AGENTS.md)
- **Goal:** prove the retrieval quality is better than flat-file scanning

### Phase 2 — Auto-write and decay
- Detect "worth remembering" moments automatically (decisions, errors, completed tasks)
- Implement decay model
- Auto-generate MEMORY.md summary from top-weight memories
- **Goal:** memory stays useful over months without manual curation

### Phase 3 — Cross-session reflection and shared trail
- `memory_reflect()` tool runs during heartbeat
- Multi-lobster shared store option
- Permission model for shared vs. private memories
- **Goal:** lobsters learn from each other, team brain becomes real

---

## Open Questions

1. **Self-hosted vs. managed vector DB?** pgvector is free but requires maintenance. Pinecone/Qdrant Cloud are managed but add external dependency.
2. **Embedding cost.** How many memories will we accumulate? Is `text-embedding-3-small` cheap enough at scale, or do we embed locally?
3. **What triggers a write?** Pure manual (agent decides) vs. automatic (hooks on tool completions, session ends)?
4. **Privacy in shared trails.** Which memories should a team lobster be able to read? Tag-based ACL? Per-entity ACL?
5. **Migration path.** How do we ingest the existing MEMORY.md and daily notes into the new store?

---

## Status

- [ ] Finalize architecture decisions (storage, embedding model)
- [ ] Resolve open questions
- [ ] Phase 1: local pgvector + manual memory tools
- [ ] Phase 2: auto-write, decay model, MEMORY.md auto-generation
- [ ] Phase 3: reflection, shared trail, permission model

---

*Created: 2026-03-09*
*Authors: David, Sean, Paul the Claw 🦞*
*Inspired by: systemic.engineering/ai-needs-identity + Shelly Palmer/deploying-claws*
