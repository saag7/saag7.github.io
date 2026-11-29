+++
date = '2026-11-29T16:45:00Z'
draft = false
title = 'Agent Memory Architectures Compared: OS Paging, Extraction Layers, Temporal Graphs, and Repo State'
description = 'A first-principles architectural comparison of how modern AI agents persist, mutate, and retrieve state across long horizons—evaluating Letta, Mem0, Zep, and filesystem memory.'
categories = ['context-engineering-memory']
tags = ['context-engineering', 'agent-memory', 'ai-agents', 'system-design']
ShowToc = true
TocOpen = false
+++

## Why Flat Chat History and Naive RAG Break

Every long-running agent hits the same wall: a context window is working RAM, not a database. Appending raw conversation transcripts and tool outputs to every turn quickly degrades reasoning quality as attention spreads thin across stale diagnostics, superseded instructions, and irrelevant chatter—while also breaking prompt-cache prefixes every time early turns are truncated.

The standard reflex is to bolt on static vector RAG: chunk past messages, embed them, and retrieve the top-k matches before each generation. That works for read-only documentation, but it breaks down for live agent state because vector similarity has no concept of **state mutation** or **time**:

* **Stale facts outrank current truth:** If a user switches identity providers from Okta to Auth0 in session twelve, a vector query for "SSO setup" still retrieves ten historical chunks mentioning Okta alongside the single chunk mentioning Auth0.
* **No provenance boundary:** Untrusted text scraped from a tool output or external webpage gets embedded into the same semantic space as confirmed user preferences or system rules.
* **No control over write hygiene:** Everything gets stored indiscriminately, turning the vector index into an append-only junk drawer.

Choosing an agent memory architecture is therefore not a database selection problem—it is a **control-plane problem**. You are deciding who owns the write path, how conflicting state resolves over time, and what gets assembled into the prompt on every turn.

---

## Memory Tiers Mapped to Concrete Storage

Before comparing frameworks, it helps to separate the four distinct kinds of state an agent manages, because each mutates at a different rate:

1. **Working Memory (In-Context State):** Pinned system instructions, active task scratchpads, and bounded persona/user blocks visible on every turn.
2. **Episodic Memory (Event & Trajectory Logs):** Timestamped records of past sessions, tool calls, and outcomes—useful for auditing what happened and avoiding repeated mistakes.
3. **Semantic Memory (Facts & Entity Relationships):** Distilled, queryable knowledge about users, projects, and domain entities that persists across sessions.
4. **Procedural Memory (Rules, Runbooks & Skills):** Versioned instructions, coding conventions, and workflow definitions that govern *how* the agent operates.

Most production pain comes from forcing all four tiers through a single storage mechanism.

---

## Architecture Deep-Dive & Trade-Offs

To compare the four dominant patterns fairly, we evaluate each across the same four axes: **Control Plane (Write Path)**, **Read Path & Context Assembly**, **Latency & Token Economics**, and **Primary Failure Modes**.

### 1. OS-Style Paging / Stateful Runtime (Letta / MemGPT)

Letta (built on the MemGPT architecture) treats the LLM as an operating system kernel managing a three-tier memory hierarchy: bounded **Core Memory** blocks pinned inside the main context window (RAM), searchable **Recall Memory** for recent dialogue history (disk cache), and unlimited **Archival Memory** for long-term storage (cold disk).

* **Control Plane (Write Path):** Synchronous and model-driven. The agent itself invokes explicit memory tools (`core_memory_replace`, `core_memory_append`, `archival_memory_insert`) inside its reasoning loop to edit its own pinned blocks or push notes to archival storage.
* **Read Path & Context Assembly:** Core memory blocks are injected directly into the system prompt on every turn (zero retrieval failure risk), while recall and archival tiers are queried on demand when the agent decides to call search tools.
* **Latency & Token Economics:** Higher per-turn token and latency overhead. Every memory update or archival lookup consumes a full LLM reasoning step, and memory tool schemas occupy prompt budget on every call.
* **Primary Failure Modes:**
  * *Model self-editing drift:* Over long horizons, weaker models can overwrite critical constraints with noisy observations or treat memory edits as a substitute for answering the user.
  * *Tool-call thrashing:* Without careful prompt discipline, the agent either forgets to query archival storage when needed or wastes multiple turns paging irrelevant chunks.

### 2. Out-of-Band Extraction & Hybrid Retrieval (Mem0)

Rather than wrapping your agent inside a stateful runtime, Mem0 operates as a pluggable memory layer that sits alongside an existing agent loop (`add()` after a turn, `search()` before the next turn).

* **Control Plane (Write Path):** Asynchronous and pipeline-driven. When conversation turns are passed to `add()`, an out-of-band extraction model distills raw dialogue into compact atomic facts, scopes them by `user_id`, `agent_id`, and `session_id`, and resolves duplicates or contradictions (`ADD`, `UPDATE`, `DELETE`).
* **Read Path & Context Assembly:** Pre-turn injection. Before the primary agent generates a response, the orchestrator queries the memory store using semantic search (optionally fused with BM25 and entity graph traversal) and injects the top-k retrieved facts into the prompt.
* **Latency & Token Economics:** Low read-path latency and zero extra reasoning turns for the primary agent, paid for by background LLM extraction calls on the write path.
* **Primary Failure Modes:**
  * *Extraction lossiness:* Background summarizers routinely strip nuance, edge-case qualifiers, or exact code/config details when compressing dialogue into short atomic sentences.
  * *Silent conflict resolution errors:* Automated `UPDATE`/`DELETE` classifiers can merge distinct entities or discard valid historical exceptions without surfacing an audit trail.

### 3. Temporal Knowledge Graphs (Zep / Graphiti)

Zep—powered by its open-source **Graphiti** engine—models agent memory as a **bi-temporal knowledge graph** rather than flat vector chunks. Every node and relationship edge tracks both *valid time* (when a fact became true and stopped being true in the real world) and *transaction time* (when the system ingested the source episode).

* **Control Plane (Write Path):** Structured entity-and-edge ingestion. Incoming episodes are parsed into entities and relationships; when new information contradicts an existing edge, the old edge is marked invalid (`valid_to` timestamp set) rather than deleted, preserving historical state.
* **Read Path & Context Assembly:** Single-call hybrid retrieval combining cosine vector similarity, BM25 full-text search, and graph traversal filtered by temporal validity—returning a compact subgraph without requiring LLM-in-the-loop reranking.
* **Latency & Token Economics:** Higher write-path compute and infrastructure complexity (graph database plus entity-resolution extraction), rewarded by sub-200ms retrieval latency and high accuracy on multi-hop or point-in-time queries.
* **Primary Failure Modes:**
  * *Entity resolution fragmentation:* Slight naming variations across sessions can split one real-world concept into disconnected nodes unless entity deduplication is tightly tuned.
  * *Over-engineering for simple workloads:* For stateless assistants or static user preferences, maintaining a graph database adds operational overhead without outperforming simpler stores.

### 4. Filesystem / Repo-First Memory (`CLAUDE.md`, Markdown Notes, Skills)

Coding and CLI agents popularized a deceptively simple alternative: storing structured markdown files, project rules, and runbooks directly inside the workspace filesystem.

* **Control Plane (Write Path):** Explicit file operations (`write`, `edit`, `git commit`) executed either by developers or by an agent operating on a scoped directory.
* **Read Path & Context Assembly:** Deterministic hierarchical loading (such as loading root rule files at session start) paired with targeted file search (`glob`, `grep`, `read_file`) when the agent enters a specific directory or invokes a skill.
* **Latency & Token Economics:** Near-zero infrastructure footprint and predictable token budgets—you pay only for the exact files loaded into context, with high prompt-cache stability because static file prefixes remain unchanged across turns.
* **Primary Failure Modes:**
  * *Recall ceiling at scale:* Once notes grow into hundreds of files, lexical path and keyword search misses conceptually related facts that do not share exact terms.
  * *Instruction bloat:* Without regular pruning, root markdown files accumulate stale rules that consume context budget on every single turn.

---

## Side-by-Side Comparison Matrix

| Dimension | OS Paging (Letta) | Extraction Layer (Mem0) | Temporal Graph (Zep) | Filesystem / Repo |
| :--- | :--- | :--- | :--- | :--- |
| **Memory Owner** | The agent via in-loop tools | External extraction pipeline | Graph ingestion + temporal logic | Developer / explicit file edits |
| **Write Execution** | Synchronous (tool call) | Asynchronous (`add()` worker) | Structured graph ingestion | Explicit file write / Git commit |
| **Read Mechanism** | Pinned blocks + agent search | Pre-turn top-k retrieval | Hybrid vector + BM25 + graph | Deterministic load + file search |
| **Prompt Cache Stability** | Low (core blocks mutate often) | Medium (injected context varies) | Medium (subgraph varies) | High (static file prefixes) |
| **Temporal / State Versioning** | Manual (model overwrites block) | Classifier-based (`UPDATE`/`DELETE`) | Native bi-temporal edge validity | Native via Git history & diffs |
| **Operational Footprint** | Stateful runtime + DB | Vector/KV store + worker | Graph DB + extraction pipeline | Plain filesystem / Git repo |

---

## Production Synthesis: Separating State by Mutation Rate

The clearest pattern emerging in production agent systems is **separating memory by mutation rate and auditability** rather than forcing everything into one store:

1. **Keep procedural rules and project specs in versioned files:** Anything that governs *how* the agent should behave belongs in Git-tracked markdown or skill files where humans can review diffs, revert regressions, and preserve prompt-cache prefixes.
2. **Use an out-of-band or temporal store for user and entity state:** Anything that changes across conversations—user preferences, organizational relationships, project status—belongs in a scoped memory layer (like Mem0) or a bi-temporal graph (like Zep/Graphiti) so outdated facts are invalidated cleanly instead of polluting retrieval.
3. **Enforce provenance and isolation boundaries:** Always filter reads by `tenant_id` and `user_id` at the storage layer, and never allow raw, unvalidated tool outputs to write directly into procedural or core instruction memory.

When you design around mutation rate and write ownership first, framework selection stops being guesswork and becomes a straightforward engineering trade-off.

---

## References

* [Anthropic Engineering — Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
* [Letta (MemGPT) Documentation — Memory Blocks & Archival Storage](https://docs.letta.com/)
* [Mem0 — Persistent Context & Memory Layer for AI Agents](https://mem0.ai/)
* [Zep / Graphiti — Temporal Knowledge Graph Architecture for Agent Memory](https://www.getzep.com/ai-agents/temporal-knowledge-graph/)