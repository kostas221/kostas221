# Hi, I'm Konstantinos Zosimidis

**AI Systems Engineer** focused on reliable LLM applications, verifiable RAG, and safe agent execution.

My work centers on a single principle: **let LLMs reason and converse, while deterministic control planes enforce authority, money, permissions, and verification** — backed by pre-registered experiments, frozen held-out evaluations, and explicit threat models.

### Flagship Projects

| Project | Problem & Architecture | Verified Highlights | Stack |
|---|---|---|---|
| **[Reliable Refund Agent](https://github.com/kostas221/reliable-refund-agent)** | Transactional support agent with ACID PostgreSQL state machine, out-of-band customer confirmation, staff approval & idempotent ledger execution | **154/156** (`98.7%`) held-out · `pass³ = 50/52` · **0** unauthorized or duplicate refunds across 312 runs · ~5,200 CI tests | `Python` · `LangGraph` · `FastAPI` · `PostgreSQL 18` · `React` |
| **[Data Incident Investigator](https://github.com/kostas221/data-incident-investigator)** | Autonomous root-cause analysis separating source drops, load losses & SQL join regressions via `sqlglot` AST diffs & read-only sandboxes ([Live Viewer](https://kostas221.github.io/data-incident-investigator/)) | **6/6** `$0.00` deterministic baseline (`0.22s`) · **18/18** `pass³ = 1.00` (`$0.0054/run`, `gpt-6.1-terra`) · `143+` tests · Postgres 17 E2E | `Python` · `DuckDB` · `PostgreSQL 17` · `sqlglot` · `MCP` · `LangGraph` |
| **[Agent Action Guard](https://github.com/kostas221/agent-action-guard)** | Runtime tool authorization against indirect prompt injection with Ed25519 single-use permits, provenance rules & fail-closed hybrid judge | **`0/432`** Banking attack success on AgentDojo (vs `215/432` unguarded, simulated approver) · executable gap probes · `335+` tests | `Python` · `Ed25519` · `SQLite` · `AgentDojo` · `OpenAI API` |
| **[Z-AI Platform](https://github.com/kostas221/z-ai-platform)** | Bilingual (EN/EL) scientific PDF assistant with hybrid retrieval (`bge-m3` + BM25 → RRF), calibrated refusal gate, long-context router & PDF hidden-text defense | **37/40** (`92%`, 95% CI 80–97%) on 11 unseen papers · **210/218** (`96%`) page-grounded citations · React 19 + WCAG 2.1 AA CI | `Python` · `FastAPI` · `PostgreSQL` · `ChromaDB` · `PyTorch` · `React 19` |

### Engineering Principles

- **Deterministic authority over prompt guardrails:** State transitions, monetary amounts, SQL math, and execution permits are computed and enforced in backend code and database constraints — never trusted to model output.
- **Rigorous, reproducible evaluation:** Every major change is measured on frozen held-out sets with multi-trial reliability (`pass³`), confidence intervals (Wilson / paired bootstrap), and ablation ladders.
- **Honest failure boundaries:** Every repository ships with documented threat models, failure cases, and reproducible offline tests (`$0` API cost in CI).

### Technologies

`Python` · `FastAPI` · `PostgreSQL` · `LangGraph` · `DuckDB` · `MCP` · `sqlglot` · `PyTorch` · `React` · `TypeScript` · `Playwright` · `Docker` · `GitHub Actions`

### Connect

[LinkedIn](https://www.linkedin.com/in/konstantinos-zosimidis-87048022b) · Thessaloniki, Greece
