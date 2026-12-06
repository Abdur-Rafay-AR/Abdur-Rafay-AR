<p align="center">
  <img src="banner.svg" alt="Abdur Rafay - Reliable AI Systems &amp; Infrastructure" width="100%" />
</p>

<p align="center">
  <a href="https://abdur-rafay-ar.github.io/" target="_blank"><img src="https://img.shields.io/badge/Portfolio-Visit-141718?style=flat-square&logo=googlechrome&logoColor=white&labelColor=08090a" alt="Portfolio" /></a>
  <a href="https://linkedin.com/in/abdur-rafay-ar" target="_blank"><img src="https://img.shields.io/badge/LinkedIn-Connect-141718?style=flat-square&logo=linkedin&logoColor=white&labelColor=08090a" alt="LinkedIn" /></a>
  <a href="https://www.upwork.com/freelancers/~01e0e53ea3fc415198" target="_blank"><img src="https://img.shields.io/badge/Upwork-Hire-141718?style=flat-square&logo=upwork&logoColor=white&labelColor=08090a" alt="Upwork" /></a>
  <a href="mailto:abdurrafay.tech@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-141718?style=flat-square&logo=gmail&logoColor=white&labelColor=08090a" alt="Email" /></a>
</p>

<p align="center"><img src="divider.svg" width="100%" alt="" /></p>

## About

I'm Abdur Rafay, an AI Engineer based in Islamabad building reliable AI systems and developer infrastructure: deterministic debugging, persistent agent memory, static latency auditing, and real-time voice pipelines.

Most AI work fails somewhere other than the prompt: in state drift across agents, in unobservable tool loops, in a blocking call that adds half a second to a phone conversation, or in the deploy that nobody automated. I work on that whole surface, not just the model call.

- **Experience:** Former Member of Technical Staff at **Lythe Labs** (San Francisco); engineering background spanning six international remote roles ([timeline &amp; details](https://abdur-rafay-ar.github.io/)).
- **Open-Source Studio:** Founder of **[Arclat](https://github.com/arclat-ai)**, building local-first developer diagnostics and security scanners for AI agent teams.
- **Research &amp; Education:** Undergraduate AI Researcher completing a BS in Artificial Intelligence at Bahria University (BUIC E-8).

<p align="center"><img src="divider.svg" width="100%" alt="" /></p>

## Flagship Systems

### [Athar](https://github.com/Abdur-Rafay-AR/athar) · [PyPI](https://pypi.org/project/athar/) `Solo`
Local-first, time-travel debugger and observability engine for multi-agent LLM systems. Records execution DAGs into SQLite (WAL mode) so developers can scrub timelines, mutate intermediate state, and fork-and-replay from any node without re-running preceding steps.  
`Python` · `FastAPI` · `SQLite WAL` · `LangGraph`

### [Relay](https://github.com/arclat-ai/relay-mcp) · [PyPI](https://pypi.org/project/relay-arclat/) `Arclat (Founder)`
Local MCP server and CLI that audits Python AI and voice-agent codebases for latency bottlenecks using an AST engine. Ranks issues by latency cost, runs a verification pass to clear false positives, and applies fixes directly inside editors and Claude Code with zero external APIs.  
`Python` · `MCP` · `AST Analysis` · `asyncio`

### [Crucible](https://github.com/Abdur-Rafay-AR/crucible) `Solo`
On-machine multi-agent collaboration engine built around persistent, searchable, self-compacting memory. Agents research, critique, and adjudicate over a shared SQLite memory layer using hybrid BM25 + embedding recall and local models via Ollama, with zero core external dependencies.  
`Python` · `SQLite` · `Ollama` · `BM25`

<p align="center"><img src="divider.svg" width="100%" alt="" /></p>

## Developer Tooling &amp; Org Engineering

| Project | Ownership | What It Does | Stack | Links |
|:---|:---:|:---|:---|:---:|
| **ai-cache** | Solo · PyPI | Transparent local SQLite response cache across OpenAI, Anthropic, and Gemini to eliminate repeated API round-trips and token spend. | Python, SQLite | [Source](https://github.com/Abdur-Rafay-AR/ai-cache) · [PyPI](https://pypi.org/project/ai-cache/) |
| **mcpie** | Arclat · OSS | Static security scanner for MCP servers (`npm audit` style) detecting tool poisoning, over-broad permissions, rug pulls, and credential exposure. | TypeScript, MCP | [Source](https://github.com/arclat-ai/mcpie) |
| **Voice Agent Starter Kit** | Lythe Labs (Core Author) | Real-time `ASR → LLM → TTS` WebSocket pipeline. Built the transport layer, VAD &amp; barge-in cancellation, Cartesia TTS adapter, `MemoryManager` with unit tests, latency telemetry, and Docker setup. | FastAPI, WebSockets, Deepgram, Groq | [Source](https://github.com/lythelab/voice-agent-starter-kit) |

## Upstream Contributions

- **[Arize-ai/phoenix](https://github.com/Arize-ai/phoenix)** ([PR #15561](https://github.com/Arize-ai/phoenix/pull/15561)): Added the `GET /v1/model_providers` REST endpoint with pagination, auth scoping, automated OpenAPI schema generation, and pytest regression coverage.
- **[docling-project/docling-core](https://github.com/docling-project/docling-core)** (IBM, [PR #725 / `c057766`](https://github.com/docling-project/docling-core/commit/c057766c2854b71276ab48d089519acabea3a3e9)): Exposed `json.dumps` serialization kwargs (`ensure_ascii`, `sort_keys`) in `save_as_json` with unit tests covering non-ASCII encoding guarantees.

<p align="center"><img src="divider.svg" width="100%" alt="" /></p>

## Engineering Decisions &amp; Trade-offs

- **SQLite WAL over hosted state/vector DBs (`Athar`, `Crucible`, `ai-cache`):** Chosen for single-file ACID snapshots, deterministic local replay, and zero-ops setup; trades off multi-node write concurrency in favor of local debuggability and low overhead.
- **Static AST auditing + verification pass over runtime-only profiling (`Relay`):** Catches synchronous blocking calls inside async voice/agent loops before deployment without instrumenting live traffic; trades off dynamic call-graph visibility (handled by `Athar`) for deterministic local scans.
- **Hybrid BM25 + dense embedding recall (`Crucible`):** Keeps exact symbol and identifier matching intact where pure embeddings blur terms; requires tuning fusion weights and keeping embedding footprint small for local execution.

<p align="center"><img src="divider.svg" width="100%" alt="" /></p>

## Core Stack

- **Languages:** Python, TypeScript, JavaScript, SQL
- **Agent &amp; Voice Systems:** MCP, AST Static Analysis, LangGraph, WebSockets, VAD / Streaming Audio, Deepgram, Groq
- **Storage &amp; Backend:** FastAPI, SQLite (WAL), PostgreSQL, Redis, Hybrid BM25 + Embeddings, ChromaDB
- **Infrastructure &amp; QA:** Docker, GitHub Actions (CI/CD), pytest, AWS, Google Cloud

**Credentials:** IBM AI Developer · NVIDIA AI Infrastructure &amp; Operations · AWS &amp; DeepLearning.AI Generative AI with LLMs · Stanford &amp; DeepLearning.AI Supervised ML ([Credly](https://www.credly.com/users/abdur-rafay.658ecb38))

<p align="center"><img src="divider.svg" width="100%" alt="" /></p>

## Activity

<p align="center">
  <img src="stats/activity.svg" alt="GitHub Activity" width="560" />
</p>

<p align="center"><img src="divider.svg" width="100%" alt="" /></p>

<p align="center">
  <a href="https://abdur-rafay-ar.github.io/" target="_blank">Portfolio</a> &nbsp;&middot;&nbsp;
  <a href="https://linkedin.com/in/abdur-rafay-ar" target="_blank">LinkedIn</a> &nbsp;&middot;&nbsp;
  <a href="https://www.upwork.com/freelancers/~01e0e53ea3fc415198" target="_blank">Upwork</a> &nbsp;&middot;&nbsp;
  <a href="https://medium.com/@abdurrafay432007" target="_blank">Medium</a> &nbsp;&middot;&nbsp;
  <a href="https://abdur-rafay-ar.github.io/resume/" target="_blank">Résumé</a> &nbsp;&middot;&nbsp;
  <a href="mailto:abdurrafay.tech@gmail.com">Contact</a>
</p>
