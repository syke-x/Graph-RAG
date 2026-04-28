# PLAN.md — Graph RAG for Financial Fraud Detection

## Learning Project Structure
Each step has: **Goal** | **Concept** | **Key Design Decision** | **Status**

---

## PHASE 1 — Foundations & Graph Data Modeling
> **Theme**: Why graphs, and how to model financial fraud as a property graph

### Step 1.1 — Why Graph Databases? [~] IN PROGRESS
- **Goal**: Understand why relational databases break down for fraud detection and what property graphs give us
- **Concept**: Graph vs. relational storage; adjacency vs. joins; native graph traversal
- **Key Design Decision**: Neo4j (native graph) vs. PostgreSQL with JSONB or adjacency tables
- **Status**: [~] in progress — teaching session active

### Step 1.2 — Schema Design: Nodes, Edges, Properties [ ]
- **Goal**: Design the property graph schema for transactions, accounts, merchants, devices, IPs
- **Concept**: Entity vs. relationship modeling; property graph model; label design
- **Key Design Decision**: When to make something a node vs. a property vs. a relationship
- **Status**: [ ] todo

### Step 1.3 — Cypher Basics & Multi-hop Queries [ ]
- **Goal**: Write the core Cypher patterns that will drive fraud detection queries
- **Concept**: Pattern matching, variable-length paths, WHERE clauses on relationships
- **Key Design Decision**: Cypher (declarative) vs. Gremlin (imperative) — why Neo4j's choice matters
- **Status**: [ ] todo

### Step 1.4 — Python Project Scaffolding [ ]
- **Goal**: Set up the src/ layout, pyproject.toml, virtual environment, and dotenv wiring
- **Concept**: src/ layout import shadowing; pyproject.toml vs requirements.txt; Pydantic contracts
- **Key Design Decision**: uv vs pip-tools for dependency locking; neo4j driver vs py2neo
- **Status**: [ ] todo

---

## PHASE 2 — Data Ingestion & Graph Construction Pipeline
> **Theme**: ETL for graphs — entity resolution, edge creation, community detection

### Step 2.1 — Synthetic Dataset Generation [ ]
- **Goal**: Generate realistic transaction data using Faker + NetworkX with fraud labels
- **Concept**: What makes synthetic fraud data realistic (power-law distributions, ring structures)
- **Key Design Decision**: Faker+NetworkX vs. IEEE-CIS Kaggle dataset — tradeoffs
- **Status**: [ ] todo

### Step 2.2 — Pydantic Data Contracts [ ]
- **Goal**: Define Pydantic models for every entity type before writing ETL code
- **Concept**: Data contracts at pipeline boundaries; fail-fast validation
- **Key Design Decision**: Pydantic v2 vs dataclasses vs TypedDict for pipeline contracts
- **Status**: [ ] todo

### Step 2.3 — ETL Pipeline: CSV → Neo4j [ ]
- **Goal**: Ingest raw transaction data into the graph using batch MERGE operations
- **Concept**: MERGE vs CREATE in Cypher; idempotency; batch sizing for performance
- **Key Design Decision**: Full rebuild vs. incremental upsert strategy
- **Status**: [ ] todo

### Step 2.4 — Community Detection (Louvain) [ ]
- **Goal**: Run Louvain community detection to identify fraud rings in the graph
- **Concept**: What modularity optimization detects; why fraud rings cluster
- **Key Design Decision**: GDS (Graph Data Science library) vs. NetworkX for community detection
- **Status**: [ ] todo

---

## PHASE 3 — GraphRAG Indexing
> **Theme**: Why naive RAG fails on relational queries, and how community summaries fix it

### Step 3.1 — Why Naive RAG Fails on Graph Questions [ ]
- **Goal**: Prove with a concrete example why chunk-based RAG cannot answer multi-hop questions
- **Concept**: Chunking destroys relational context; retrieval by cosine similarity misses structure
- **Key Design Decision**: Microsoft GraphRAG vs. LightRAG — architectural comparison
- **Status**: [ ] todo

### Step 3.2 — GraphRAG Indexing Pipeline [ ]
- **Goal**: Build the indexing pipeline that creates community summaries from the graph
- **Concept**: How GraphRAG extracts entities, builds the community hierarchy, generates summaries
- **Key Design Decision**: Index depth (levels) vs. cost and query expressiveness
- **Status**: [ ] todo

### Step 3.3 — Local vs. Global Search [ ]
- **Goal**: Understand and implement query routing between local and global search modes
- **Concept**: Local = entity-anchored traversal; Global = thematic synthesis across communities
- **Key Design Decision**: When each search mode is appropriate; hybrid routing logic
- **Status**: [ ] todo

---

## PHASE 4 — Retrieval Layer
> **Theme**: Multi-hop traversal, hybrid retrieval, reranking

### Step 4.1 — Multi-hop Cypher Retrieval [ ]
- **Goal**: Build graph traversal queries driven by extracted entities from user questions
- **Concept**: Variable-length paths; relationship filters; subgraph extraction
- **Key Design Decision**: Traversal depth limit (latency vs. coverage tradeoff)
- **Status**: [ ] todo

### Step 4.2 — Hybrid Retrieval (Vector + Graph + Keyword) [ ]
- **Goal**: Combine vector similarity, Cypher traversal, and keyword filters into one retrieval result
- **Concept**: Ensemble retrieval; why each modality covers different failure modes
- **Key Design Decision**: Reciprocal Rank Fusion vs. learned reranker for score merging
- **Status**: [ ] todo

### Step 4.3 — Query Routing Logic [ ]
- **Goal**: Route incoming questions to local search, global search, or hybrid automatically
- **Concept**: Intent classification; entity extraction from NL queries; routing heuristics
- **Key Design Decision**: Rule-based router vs. LLM-as-router — latency and accuracy tradeoffs
- **Status**: [ ] todo

---

## PHASE 5 — Generation & Context Assembly
> **Theme**: Subgraph serialization, context budget management, prompt engineering

### Step 5.1 — Subgraph-to-Text Serialization [ ]
- **Goal**: Convert retrieved graph subgraphs into structured text the LLM can reason over
- **Concept**: Why raw Cypher output confuses LLMs; structured linearization patterns
- **Key Design Decision**: Tabular serialization vs. natural language description vs. JSON
- **Status**: [ ] todo

### Step 5.2 — Context Window Budget Management [ ]
- **Goal**: Build a context assembler that fits graph context + community summaries into the LLM window
- **Concept**: Token budgeting; priority ranking of context chunks; truncation strategies
- **Key Design Decision**: Hard truncation vs. summarization of overflow context
- **Status**: [ ] todo

### Step 5.3 — Prompt Engineering for Graph Data [ ]
- **Goal**: Design system and user prompts optimized for structured graph context
- **Concept**: Chain-of-thought for graph reasoning; grounding instructions; citation format
- **Key Design Decision**: Few-shot examples in prompt vs. fine-tuning for domain language
- **Status**: [ ] todo

---

## PHASE 6 — Evaluation Pipeline
> **Theme**: RAGAS metrics, golden datasets, regression testing

### Step 6.1 — Building a Golden Dataset [ ]
- **Goal**: Create 20-30 question/answer/context triples for evaluation
- **Concept**: What makes a good evaluation set; coverage of query types
- **Key Design Decision**: Manual curation vs. LLM-generated synthetic eval sets (and the risks)
- **Status**: [ ] todo

### Step 6.2 — RAGAS Evaluation [ ]
- **Goal**: Run RAGAS metrics (faithfulness, answer relevancy, context recall) on the pipeline
- **Concept**: What each metric measures; where automatic metrics break down
- **Key Design Decision**: RAGAS vs. DeepEval vs. manual human eval — what each catches
- **Status**: [ ] todo

### Step 6.3 — Regression Testing on Schema Changes [ ]
- **Goal**: Build a CI-style evaluation script that runs after every schema or retrieval change
- **Concept**: Why retrieval quality degrades silently; regression testing philosophy for RAG
- **Key Design Decision**: Threshold-based pass/fail vs. relative comparison to baseline
- **Status**: [ ] todo

---

## PHASE 7 — Observability & Debugging
> **Theme**: Langfuse tracing, latency breakdown, failure attribution

### Step 7.1 — Langfuse Integration [ ]
- **Goal**: Instrument every pipeline stage with Langfuse traces and spans
- **Concept**: What tracing gives you that logging cannot; span hierarchy for RAG pipelines
- **Key Design Decision**: Langfuse vs. LangSmith vs. Arize Phoenix — OSS vs. managed tradeoff
- **Status**: [ ] todo

### Step 7.2 — Latency Breakdown & Bottleneck Identification [ ]
- **Goal**: Use traces to identify which stage (retrieval vs. LLM call vs. serialization) is slowest
- **Concept**: Waterfall analysis; p50/p95/p99 latency targets for RAG systems
- **Key Design Decision**: How much instrumentation overhead is acceptable in production
- **Status**: [ ] todo

### Step 7.3 — Retrieval Failure vs. Generation Failure Attribution [ ]
- **Goal**: Build a debugging workflow to distinguish "graph returned wrong context" from "LLM hallucinated"
- **Concept**: The two failure modes of RAG; how each manifests in RAGAS metrics and traces
- **Key Design Decision**: Automated failure attribution vs. human-in-the-loop review
- **Status**: [ ] todo

---

## Completion Criteria
The system is complete when:
- [ ] An analyst can type a natural language question and receive a grounded, cited answer
- [ ] RAGAS faithfulness score ≥ 0.80 on the golden dataset
- [ ] Every pipeline stage is traced in Langfuse
- [ ] End-to-end latency for a simple query is < 10 seconds locally
