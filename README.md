# Agentic Architectures Lab

A hands-on, **glass-box** Python & LangGraph engineering lab implementing core Agentic AI architectures across the autonomy spectrum—from deterministic DAG workflows and Corrective RAG to ReAct with Human-in-the-Loop, Plan-and-Execute vs. CodeAct, and multi-agent topologies—paired with systematic evaluations and execution tracing.

---

## Philosophy: Glass-Box Implementation

High-level agent wrappers hide the control-flow mechanics that matter most in production. This repository follows a strict 3-layer approach:

1. **Pure Python + Thin Connectors (`m0`):** Use `langchain-core` and `langchain-google-genai` strictly as standardized adapters for chat models, structured outputs (`.with_structured_output()`), and tool binding (`.bind_tools()`). The execution loop, message state, and tool dispatch are written by hand.
2. **Low-Level LangGraph `StateGraph` (`m1`–`m7`):** Build every architecture explicitly with `StateGraph`, typed state schemas, reducers, conditional edges, dynamic `Send` fan-out, checkpointers (`SqliteSaver`), `interrupt()` / `Command`, and cross-thread `Store` memory.
3. **Evaluation & Tracing First:** Every module pairs implementation with objective checks, binary-rubric LLM-as-a-Judge evals, trace-based error analysis, and latency/token profiling.

```mermaid
flowchart LR
    M0["M0: Bare-Metal Loop<br/>(Pure Python)"] --> M1["M1: Chaining & Routing<br/>(DAG Workflow)"]
    M1 --> M2["M2: Parallel & Orchestrator<br/>(Fan-Out / Send)"]
    M2 --> M3["M3: Evaluator-Optimizer<br/>(Reflection Cycle)"]
    M3 --> M4["M4: Agentic RAG<br/>(Corrective Retrieval)"]
    M4 --> M5["M5: Glass-Box ReAct<br/>(HITL, Persistence, Memory)"]
    M5 --> M6["M6: Plan-Execute vs. CodeAct<br/>(Autonomous Planning)"]
    M6 --> M7["M7: Multi-Agent Topologies<br/>(Supervisor, Handoffs, MCP vs. CLI)"]
```

---

## Architecture Roadmap

| Status | Module | Architecture Pattern | Autonomy Level | Core Mechanics & Eval Focus |
| :---: | :--- | :--- | :--- | :--- |
| [ ] | `m0_bare_metal_loop` | Bare-Metal Tool Loop | Baseline | Manual `while` loop, tool dispatch, `max_turns` guard, shared eval runner |
| [ ] | `m1_chaining_routing` | Prompt Chaining & Routing | Low (DAG) | `StateGraph`, Pydantic structured outputs, conditional edges, classification accuracy eval |
| [ ] | `m2_parallel_orchestrator` | Parallelization & Orchestrator-Worker | Low–Medium | `Annotated` reducers (`operator.add`), supersteps, dynamic `Send()`, latency profiling |
| [ ] | `m3_evaluator_optimizer` | Evaluator-Optimizer (Reflection) | Medium (Cyclic) | Cycles, deterministic SQLite/Python traceback feedback, A/B Reflection ROI eval |
| [ ] | `m4_agentic_rag` | Corrective RAG (CRAG) | Medium | Local vector retrieval, relevance grading, query rewrite/web fallback, retrieval vs. groundedness eval |
| [ ] | `m5_react_hitl_memory` | Glass-Box ReAct + Runtime Control | High | Hand-built `tool_node`, `SqliteSaver`, `interrupt()`/`Command` HITL, Time Travel, `Store` memory |
| [ ] | `m6_plan_execute_vs_codeact` | Plan-and-Execute vs. CodeAct | High | Structured JSON re-planning vs. sandboxed Python execution, head-to-head accuracy/token/turn benchmark |
| [ ] | `m7_multi_agent_and_tooling` | Multi-Agent Topologies & Tooling | Highest | Hierarchical Supervisor (compiled subgraphs) vs. decentralized `Command(goto=...)` handoffs + MCP vs. CLI/`SKILL.md` token-cost lab |

---

## Technical Stack

* **Language & Packaging:** Python 3.12+ managed with [`uv`](https://docs.astral.sh/uv/) (`pyproject.toml` + `uv.lock`)
* **Orchestration & Connectors:** `langgraph`, `langchain-core`, `langchain-google-genai` (thin model/tool adapters)
* **Models (Per-Role Tiering):** Gemini Flash / Flash-Lite for fast workers & routers; Gemini Pro for planners, evaluators, and supervisors (via Google AI Studio)
* **Local & Free Data Connectors:** SQLite, local Markdown corpus + Chroma/FAISS (`sentence-transformers`), DuckDuckGo / Tavily / ArXiv / Wikipedia, sandboxed Python/Docker execution
* **Observability & Tracing:** LangSmith (Phase 1) → Arize Phoenix local (Phase 2 comparison / high-volume eval sweeps)

---

## Repository Structure

```text
agentic-architectures-lab/
├── pyproject.toml
├── uv.lock
├── .env.example
├── shared/
│   ├── models.py                 # LLM factory (fast/strong tiering + retry wrappers)
│   ├── tools/                    # Reusable SQLite, search, RAG, and sandbox tools
│   ├── data/                     # Seed SQLite DBs & sample local corpora
│   └── evals/                    # Objective + binary LLM-as-a-Judge evaluation harness
├── m0_bare_metal_loop/
├── m1_chaining_routing/
├── m2_parallel_orchestrator/
├── m3_evaluator_optimizer/
├── m4_agentic_rag/
├── m5_react_hitl_memory/
├── m6_plan_execute_vs_codeact/
└── m7_multi_agent_and_tooling/
```

---

## Quickstart

```bash
# 1. Clone and enter the repository
git clone https://github.com/vcerchez/agentic-architectures-lab.git
cd agentic-architectures-lab

# 2. Install dependencies with uv
uv sync

# 3. Configure environment variables
cp .env.example .env
# Edit .env with your GEMINI_API_KEY and LANGSMITH_API_KEY

# 4. Run a module (example)
uv run python -m m0_bare_metal_loop.main
```

---

## References

* [Anthropic — Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)
* [LangGraph Documentation — Workflows & Agents](https://docs.langchain.com/oss/python/langgraph/workflows-agents)
* [LangGraph Documentation — Persistence, Interrupts & Memory](https://docs.langchain.com/oss/python/langgraph/overview)
* Wang et al. (2024) — *Executable Code Actions Elicit Better LLM Agents (CodeAct)*
