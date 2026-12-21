# Hi, I'm Benyi Zheng 👋

> Software Engineering undergraduate at Xiamen University, focused on **Java backend engineering, AI agents, and RAG evaluation**.

- 🎓 **Education:** Undergraduate, Xiamen University
- 🔭 **Interest:** Java Backend, AI Agents & RAG Evaluation
- 📫 **Email:** `zhengbenhu@163.com`


---

## 🚀 Projects

### [AnythingLLM Evals](https://github.com/Bensonbenyi/anything-llm-evals)

A RAG evaluation and optimization suite built around AnythingLLM.

- Built a synthetic Chinese corpus of 400 documents and an evaluation set with 200 core questions and 40 robustness cases, covering retrieval, multi-hop reasoning, and abstention.
- Instrumented the RAG pipeline with OpenTelemetry and Arize Phoenix, then ran four paired experiments to compare retrieval and generation settings.
- Set up a 20-case PR regression check in GitHub Actions and a separate 160-case local release check. Verified that deliberately degrading retrieval triggered six hard checks.

**Stack:** Node.js, Python, OpenTelemetry, Arize Phoenix, GitHub Actions

### [DevFlow AI](https://github.com/Bensonbenyi/DevFlow-AI)

A Java backend platform for enterprise software development workflows. It uses a coding agent to turn development tasks into reviewable patches, with humans making the final decision.

- Orchestrates task execution with a persistent queue, bounded tool calls, and isolated Docker workers. Changes are proposed as Git patches against a pinned revision.
- Streams execution events over SSE, supports replay after reconnection, and records human review and acceptance decisions.
- **Roadmap:** Expand automated verification and distributed scheduling, including dead-letter handling, and add Redis caching for repository metadata and task state.

**Core stack:** Java 21, Spring Boot, WebFlux, R2DBC, PostgreSQL, Docker, SSE

---

## 🌱 Open Source Contributions

### [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) &nbsp; ![Stars](https://img.shields.io/github/stars/Mintplex-Labs/anything-llm?style=social&label=%E2%AD%90%20Stars)

Contributed fixes across agent tools, model-provider integrations, RAG retrieval, and backend reliability. [View all my merged PRs](https://github.com/Mintplex-Labs/anything-llm/pulls?q=is%3Apr+is%3Amerged+author%3ABensonbenyi).

| PR | Selected contribution |
| --- | --- |
| [#7628](https://github.com/Mintplex-Labs/anything-llm/pull/7628) | Fixed model discovery for CometAPI, PPIO, and GiteeAI so users can load model lists before saving provider settings. |
| [#7392](https://github.com/Mintplex-Labs/anything-llm/pull/7392) | Cleared stale MCP clients after unexpected transport closure so users can restart the connection without restarting the app. |
| [#7328](https://github.com/Mintplex-Labs/anything-llm/pull/7328) | Fixed an undersized LanceDB candidate pool that could return too few results after reranking. |
| [#7182](https://github.com/Mintplex-Labs/anything-llm/pull/7182) | Made router deletion and fallback to the system model atomic for affected workspaces. |
| [#7049](https://github.com/Mintplex-Labs/anything-llm/pull/7049) | Resolved pending clarification requests immediately when an agent session is aborted. |
| [#6934](https://github.com/Mintplex-Labs/anything-llm/pull/6934) | Prevented infinite recursion when the agent file tool copies a directory into one of its own subdirectories. |

### [Orca](https://github.com/stablyai/orca) &nbsp; ![Stars](https://img.shields.io/github/stars/stablyai/orca?style=social&label=%E2%AD%90%20Stars)

| PR | Selected contribution |
| --- | --- |
| [#74793](https://github.com/stablyai/orca/pull/74793) | Fixed bot-owner notifications so the explicit “None” sound setting takes precedence over platform defaults, with regression cases for Windows and Linux. |
