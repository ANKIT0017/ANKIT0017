# Ankit Kumar

**AI Systems Engineer | Agent Harnesses, Runtime Reliability & Evaluation | Small Language Models**

Independent AI engineer building [MIRA](https://github.com/ANKIT0017/mira), a local-first agent runtime that makes multi-step tool-using agents more reliable through structured planning, runtime-managed state, tool execution control, failure recovery, replanning, and task verification. Computer Science and Statistics graduate (B.Sc. Hons., University of Delhi, 2026) based in Delhi, India.

[![MIRA Repo](https://img.shields.io/badge/MIRA-Repository-181717?style=flat-square&logo=github)](https://github.com/ANKIT0017/mira)
[![MIRA Demo](https://img.shields.io/badge/MIRA-Demo%20Video-000000?style=flat-square&logo=x)](https://x.com/anKit0017_/status/2030584336039518620)
[![Kaggle](https://img.shields.io/badge/Kaggle-ankit0017-20BEFF?style=flat-square&logo=kaggle&logoColor=white)](https://www.kaggle.com/ankit0017)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-ankit0017-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ankit0017)

---

## Featured Project: [MIRA](https://github.com/ANKIT0017/mira)

**Local-first agent runtime and harness** (Windows-first, with automatic cloud fallback) designed around one core thesis: **the model handles semantic reasoning and decisions; the runtime handles execution mechanics explicitly.**

- **Lifecycle & state management:** `RunController` enforces per-session locking, explicit `RunHandle` states, FIFO side-effect ordering, and immediate cancellation/abort; `ContextCompiler` and `ToolRecordStore` manage typed prompt sections, token budgets, artifacts, and relevance-ranked tool history outside the model.
- **Tool execution control:** Policy-driven result classification (`ToolPolicy`), bounded retries (`MAX_RETRIES_PER_STEP`), deterministic fallback steps before LLM replanning, and duplicate-side-effect blocking (`seen_calls` keyed on tool + args hash) for mutating actions.
- **Recovery & verification:** Replanning via `_revise_plan`, structured `need_input` clarification pauses, and postcondition checks for quantified todo/event tasks and todo title persistence—because a successful tool call is not the same as a completed task.
- **Model & tool layer:** Local inference via `llama.cpp` server (`gemma-4-E2B-it`) with automatic fallback routing across Groq, Gemini, Cerebras, SambaNova, and OpenRouter over a custom WebSocket tool bridge.

[Explore MIRA](https://github.com/ANKIT0017/mira) · [Watch demo video (X)](https://x.com/anKit0017_/status/2030584336039518620)

---

## Engineering Focus

- **Agent runtime architecture:** Separating model reasoning from task state, tool routing, lifecycle locking, and artifact provenance (`agent/agent.py`, `agent/run_controller.py`).
- **Tool-use reliability & failure recovery:** Structured validation, deterministic tool fallbacks, duplicate-side-effect protection, bounded repair loops, and targeted replanning.
- **Context & state management:** Typed context sections, token budgeting, short/long-term memory separation, and relevance-ranked tool record retrieval (`agent/context_compiler.py`, `agent/tool_records.py`).
- **Evaluation & diagnostics:** Task-completion and postcondition verification against simpler baselines rather than tool-call counts alone.
- **Small language model systems:** Local `llama.cpp` execution with cloud fallback routing for constrained desktop workflows.

---

## Selected Proof

- **Kaggle — [Kaggriculture](https://www.kaggle.com/competitions/147734):** **Silver Medal earned** — 454th out of 10,148 teams.
- **Kaggle — [Name That LLM](https://www.kaggle.com/competitions/170484):** **Ongoing competition** — approximately 400th and currently in the Silver-medal position as of 29 December 2026, pushing for Gold (final result pending; not yet an awarded medal).

*Summary: 1 earned Kaggle Competition Silver Medal; 1 live competition currently in Silver position.*

---

## Supporting Projects

- **[X Automation](https://github.com/ANKIT0017/X-Automation):** Python browser automation system with scheduled publishing/engagement workflows, session persistence, and rate limiting.
- **[ARID-ELLAR Dataset Compare](https://github.com/ANKIT0017/ARID-ELLAR-Dataset-compare):** Supporting code from computer-vision research at Delhi Technological University (DTU, June–September 2025) on low-light image enhancement and human action recognition using Vision Transformers and multimodal approaches.

---

## Links & Contact

- **GitHub:** [github.com/ANKIT0017](https://github.com/ANKIT0017)
- **MIRA Repository:** [github.com/ANKIT0017/mira](https://github.com/ANKIT0017/mira)
- **MIRA Demo Video:** [x.com/anKit0017_/status/2030584336039518620](https://x.com/anKit0017_/status/2030584336039518620)
- **Kaggle:** [kaggle.com/ankit0017](https://www.kaggle.com/ankit0017)
- **LinkedIn:** [linkedin.com/in/ankit0017](https://www.linkedin.com/in/ankit0017)
- **X:** [x.com/AnKit0017_](https://x.com/AnKit0017_)
