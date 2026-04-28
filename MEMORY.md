# MEMORY.md — Project Persistent Context
> Read this file at the start of every session before doing anything else.
> Last updated: 2026-04-28

---

## What We're Building
A Graph RAG system for financial fraud detection. A financial analyst asks natural language questions (e.g., "which merchants are 2 hops from known fraud accounts?"), and the system traverses a knowledge graph of transactions, accounts, merchants, devices, and IPs to generate grounded, cited answers.

---

## Why Graph RAG Over Naive RAG
> Filled progressively as we learn

- **Naive RAG failure mode**: Splits documents into chunks and retrieves by cosine similarity. This works for "tell me about topic X" but completely fails for relational questions like "what connects entity A to entity B through shared behaviors." Chunking destroys relational context; there is no chunk that contains a 3-hop fraud ring.
- **Graph layer adds**: Explicit relationship traversal, multi-hop reasoning, community-level synthesis that shows clusters of fraudulent behavior — not just individual document hits.
- *(More to be filled as Phase 3 is completed)*

---

## Key Decisions Log

### 2026-04-28 — Session 1

| Decision | Chosen | Rejected Alternative | Rationale |
|---|---|---|---|
| Graph DB | Neo4j | PostgreSQL + JSONB adjacency tables | Native index-free adjacency vs. O(log n) join cost per hop; Cypher pattern matching is declarative and optimized for graph traversal |
| Schema design | (in progress — Step 1.2) | — | — |
| Project language | Python only | — | Non-negotiable per project spec |
| Project layout | src/ layout | Flat layout | Prevents import shadowing (see Concepts) |
| Dependency management | pyproject.toml + uv | requirements.txt alone | Reproducibility: lock files pin transitive deps; uv is 10-100x faster than pip |
| Data contracts | Pydantic v2 models | Plain dicts / dataclasses | Catches shape bugs at pipeline boundaries, not silently at inference time |

---

## Concepts Mastered

### Phase 1 — Step 1.1: Why Graph Databases

**What came before — and why it broke:**
- Early fraud detection used **flat SQL tables** with foreign keys: transactions linked to accounts via account_id columns.
- Multi-hop queries (e.g., "find all accounts connected to a fraud account within 3 transactions") required **recursive CTEs or multiple self-joins**. Each hop = one additional JOIN, and JOINs in relational DBs are O(n log n) at best, O(n²) at worst on large tables.
- At scale (hundreds of millions of transactions), a 3-hop fraud ring detection query could take **minutes** because the database must look up index pages, merge result sets, and repeat for every hop level.
- The relational model forces you to **normalize relationships away** — the relationship itself (the transaction) becomes a row in a join table. The *structure of the network* is not a first-class citizen.

**What property graphs give us:**
- **Index-free adjacency**: Every node stores direct physical pointers to its neighboring nodes. Traversing from Account A → Transaction → Merchant does NOT require a join. It is a pointer dereference — O(1) per hop regardless of total graph size.
- **Relationships as first-class citizens**: An edge (Transaction) can carry its own properties (amount, timestamp, fraud_label) rather than being an anonymous link in a join table.
- **Pattern matching with Cypher**: Instead of writing 3 nested JOINs, you write the visual shape of the fraud pattern and the DB engine finds it. Declarative, not imperative.
- **Constant-time hop cost**: The cost of traversing 3 hops in Neo4j is ~3× the cost of traversing 1 hop — it does **not** grow with the size of the entire graph, only with the size of the local neighborhood. This is the fundamental scaling advantage.

**The key insight**: Fraud is fundamentally relational — it exists in the *structure* of connections, not in the properties of individual entities. A single account may look normal; it's the pattern of how accounts connect to shared IPs, devices, and merchants that reveals the ring. Relational DBs model entities well; graph DBs model *structure* well.

---

## Open Questions / Things to Revisit

1. **Graph Data Science (GDS) library vs. NetworkX** for community detection (Louvain) — will decide in Phase 2 Step 2.4. The question is whether to run Louvain inside Neo4j (GDS) or export the graph to Python (NetworkX). Tradeoff: GDS keeps everything in one system but requires GDS plugin; NetworkX gives more algorithmic flexibility.

2. **Microsoft GraphRAG vs. LightRAG** — will compare architectures in Phase 3. Key question: does Microsoft GraphRAG's global search (community-level synthesis) justify the higher indexing cost vs. LightRAG's lighter approach?

3. **neo4j Python driver vs. py2neo** — will decide in Step 1.4. Short answer: neo4j official driver is actively maintained; py2neo is community-maintained and lags behind Neo4j versions.

4. **LangChain vs. LlamaIndex** for orchestration — will decide before Phase 3. LangChain has better GraphRAG integrations; LlamaIndex has cleaner abstractions for index management. Neither is clearly dominant.

5. **OpenAI vs. local Ollama** — cost/privacy tradeoff: OpenAI is simpler and more capable but sends data externally; Ollama keeps everything local but requires significant hardware. Will revisit when setting up the generation layer.

---

## Session Log

### Session 1 — 2026-04-28
- **Phase**: 1 (Foundations)
- **Steps covered**: 1.1 (Why graph DBs — teaching complete)
- **Steps in progress**: 1.2 (Schema design)
- **What was built**: PLAN.md, MEMORY.md
- **Next**: Schema design for nodes, edges, and properties (Step 1.2)
