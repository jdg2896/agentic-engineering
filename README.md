# Agentic Engineering — A Curated Resource Guide

_Opinionated. No tutorials, no listicles, no marketing. Continuously maintained — links verified weekly._

---

## 0. If you only read 7 things

1. [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) — Anthropic (Schluntz/Zhang). The "workflows vs agents" mental model that everything else builds on.
2. [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) — Anthropic. The successor concept to prompt engineering; defines the actual job.
3. [12-Factor Agents](https://github.com/humanlayer/12-factor-agents) — Dex Horthy / HumanLayer. Heroku's 12-factor reframed for LLM systems; the canonical "agents are mostly software" doctrine.
4. [How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system) — Anthropic. The best single multi-agent case study, with concrete failure modes.
5. [Don't Build Multi-Agents](https://cognition.com/blog/dont-build-multi-agents) — Cognition. Read alongside #4 — the productive disagreement at the heart of agent architecture in 2025/26.
6. [A practical guide to building agents (PDF)](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf) — OpenAI. The complementary canonical from the other lab.
7. [What We Learned From a Year of Building with LLMs](https://applied-llms.org/) — Yan/Bischof/Frye/Husain/Liu/Shankar. Tactical → operational → strategic; the field's distilled playbook.

---

## 1. Foundational design & "what is an agent"

- [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) — Anthropic. Workflows (orchestrator/router/parallel/eval-optimizer) vs true agents.
- [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) — Anthropic. Compaction, sub-agents, structured note-taking.
- [Writing effective tools for AI agents](https://www.anthropic.com/research/writing-tools-for-agents) — Anthropic. Tools as contracts between deterministic and non-deterministic systems; eval-driven tool refinement.
- [Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) — Anthropic. Initializer + worker pattern for cross-context continuity (claude-progress.txt + git).
- [How Anthropic teams use Claude Code](https://claude.com/resources/articles/how-anthropic-teams-use-claude-code) — Anthropic. Internal-team patterns across infra, security, data science.
- [Building agents with the Claude Agent SDK](https://claude.com/resources/articles/building-agents-with-the-claude-agent-sdk) — Anthropic.
- [A practical guide to building agents (PDF)](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf) — OpenAI. Use cases, design foundations, multi-agent, guardrails.
- [12-Factor Agents](https://github.com/humanlayer/12-factor-agents) — Dex Horthy. Coined "context engineering" in April 2025.
- [12-Factor Agents talk (YouTube)](https://www.youtube.com/watch?v=8kMaTybvDUw) — Dex Horthy. ~30 min version of the README.
- [Don't Build Multi-Agents](https://cognition.com/blog/dont-build-multi-agents) — Cognition. Context fragmentation as the core failure mode.
- [Agentic Engineering Patterns](https://simonw.substack.com/p/agentic-engineering-patterns) — Simon Willison. Living catalog of patterns for code-generating-and-executing agents.
- [The lethal trifecta for AI agents](https://simonw.substack.com/p/the-lethal-trifecta-for-ai-agents) — Simon Willison. Private data + untrusted content + exfiltration channel = the agent threat model.
- [Simon Willison's ai-agents tag](https://simonwillison.net/tags/ai-agents/) — Best running curation in the field.
- [Patterns for Building LLM-based Systems & Products](https://eugeneyan.com/writing/llm-patterns/) — Eugene Yan. Evals/RAG/Cache/Guardrails/Defensive-UX.
- [Building A Generative AI Platform](https://huyenchip.com/2024/07/25/genai-platform.html) — Chip Huyen. Reference architecture: gateway → routing → cache → guardrails → telemetry.
- [New context engineering challenges in late 2026](https://www.langchain.com/blog/context-engineering-challenges-late-2026) — Harrison Chase (LangChain). Proactive agents change the harness problem: what context to load, when, and how to manage it without a user turn to anchor it.
- [The five components of building a "company harness"](https://www.langchain.com/blog/components-building-company-harness) — LangChain. Five building blocks of a shared org-wide agent harness, drawn from internal agents running across marketing, sales and engineering.
- [How we rebuilt LangSmith Chat into a persistent agent](https://www.langchain.com/blog/how-we-rebuilt-langsmith-chat-into-a-persistent-agent) — LangChain. Chat assistant → long-lived agent: handling ongoing work, agent identity, scoped tool access, and evals, written up as patterns you can reuse.
- [The unreasonable effectiveness of ticketing systems for agents](https://www.langchain.com/blog/unreasonable-effectiveness-of-ticketing-systems-for-agents) — Harrison Chase. Tickets as the agent work interface. A 2×2 of who files them (human or agent) and who does them gives you async delegation, handoff and multi-agent coordination patterns.
- [What We've Learned Building Proactive Agents](https://www.langchain.com/blog/what-weve-learned-building-proactive-agents) — LangChain. Background, goal-driven agents that check in only when blocked; memory and human-in-the-loop UX lessons from shipping GTM Agent and Robin.
- [Goal Engineering](https://www.langchain.com/blog/goal-engineering) — LangChain. After prompt and context engineering: give agents open-ended goals and design for driving them to completion.

## 2. Tool integration & MCP

- [Model Context Protocol — Specification](https://modelcontextprotocol.io/specification/2025-11-25) — Latest spec; JSON-RPC 2.0; tools/resources/prompts primitives.
- [MCP — Architecture overview](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture) — Mental model.
- [MCP — Authorization](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization) — OAuth flow; required reading before exposing MCP servers.
- [The 2026 MCP Roadmap](https://blog.modelcontextprotocol.io/posts/2026-mcp-roadmap/) — Where the protocol is headed.
- [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) — Official reference implementations.
- [wong2/awesome-mcp-servers](https://github.com/wong2/awesome-mcp-servers) and [appcypher/awesome-mcp-servers](https://github.com/appcypher/awesome-mcp-servers) — Two best-maintained registries.
- [Anthropic — Tool use docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview) — Schema design, parallel calls, structured outputs.
- [Announcing the Agent2Agent Protocol (A2A)](https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/) — Google. Agent-to-agent (vs agent-to-tool) protocol.
- [A2A specification](https://a2a-protocol.org/latest/specification/) — Now under Linux Foundation; gRPC support since v0.3.
- [MCP in LangChain: Stateless Protocol, Elicitation, and More!](https://www.langchain.com/blog/mcp-in-langchain-stateless-protocol-elicitation-and-more) — LangChain. \`langchain.mcp\` built on FastMCP targeting the 2026-07-28 spec; elicitation mapped to a LangGraph interrupt, stateless transport, and tool lists cached per session.
- [How we built UI Code Mode into Arize Phoenix](https://arize.com/blog/code-mode-in-the-browser/) — Arize AI. Replacing 58 UI-driving tools with two tools plus an in-browser JavaScript sandbox. Covers the design reasoning, how it works and what it cost.
- [MCP Python SDK v2.0.0](https://github.com/modelcontextprotocol/python-sdk/releases/tag/v2.0.0) — Model Context Protocol. Official Python SDK for the stateless 2026-07-28 MCP revision, and it still serves 2025-era clients from the same server. FastMCP is renamed MCPServer and gets a first-class Client. Tools use multi-round-trip requests and Resolve() dependency injection now that servers can't call back to the client. OTel tracing is on by default, and stdio and OAuth are hardened.
- [Playwright v1.64.0 — WebMCP support](https://github.com/microsoft/playwright/releases/tag/v1.64.0) — Microsoft Playwright team. page.webmcp lists and calls tools that a page registers through the experimental WebMCP browser API, so you can test them like any other app code. Playwright MCP passes these page tools to agents as webmcp_\<tool\> by default.
- [Building a CLI for coding agents](https://www.langchain.com/blog/building-a-cli-for-coding-agents) — LangChain. Agents now drive most CLI traffic, so the CLI was redesigned for them. The agent-first version uses 30–78% fewer tokens than the raw API on debugging tasks.
- [How We Optimized Browser Use for Deep Agents](https://www.langchain.com/blog/how-we-optimized-browser-use-for-deep-agents) — LangChain. Seven browser toolsets benchmarked head-to-head; Stagehand chosen, then tuned using trace-driven evals.

## 3. Multi-agent orchestration frameworks

- [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview) — Stateful graph runtime; 1.0 shipped Oct 2025.
- [LangGraph — persistence & checkpointing](https://langchain-ai.github.io/langgraph/concepts/persistence/) — Threads, checkpointers, cross-thread memory.
- [LangGraph — human-in-the-loop](https://langchain-ai.github.io/langgraph/concepts/human_in_the_loop/) — `interrupt()`, time-travel, approval gates.
- [LangGraph — multi-agent systems](https://langchain-ai.github.io/langgraph/concepts/multi_agent/) — Supervisor, swarm, hierarchical patterns.
- [OpenAI Agents SDK (Python)](https://openai.github.io/openai-agents-python/) — Successor to Swarm.
- [openai/openai-agents-python](https://github.com/openai/openai-agents-python) — Source.
- [Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/) — Successor to AutoGen + Semantic Kernel; .NET/Python.
- [AutoGen v0.4](https://microsoft.github.io/autogen/stable/user-guide/core-user-guide/index.html) — Asynchronous actor-model multi-agent runtime.
- [Google ADK (Agent Development Kit) docs](https://adk.dev/) — Open-source, multi-language (Python/TS/Go/Java).
- [google/adk-python](https://github.com/google/adk-python) — Source.
- [CrewAI docs](https://docs.crewai.com/) — Role/task/crew abstraction; lighter than LangGraph.
- [Pydantic AI](https://pydantic.dev/docs/ai/overview/) — Type-safe agents with DI; the pleasant Python option.
- [smolagents](https://huggingface.co/docs/smolagents/index) — Hugging Face. Minimalist code-acting agent library.
- [Mastra](https://mastra.ai/docs) — TypeScript-first.
- [Inngest AgentKit](https://agentkit.inngest.com/) — TS framework on top of Inngest's durable runtime.
- [Google ADK Python v2.11.0](https://github.com/google/adk-python/releases/tag/v2.11.0) — Google. Graceful run cancellation via abort_signal (/run_sse cancels when the client disconnects), human-approval pauses for tool nodes in workflows, a budget-capped ModelConsultTool for asking a second model mid-task, a SQLite memory backend and opt-in support for MCP SDK 2.x.
- [Agents Are Going Async](https://www.langchain.com/blog/agents-are-going-async) — LangChain. Async subagents: the orchestrator stays responsive while background workers handle long tasks, with notifications and approval gates (Deep Agents).

## 4. Durable execution for agents

- [Temporal — Build resilient Agentic AI with Temporal](https://temporal.io/blog/build-resilient-agentic-ai-with-temporal) — Why agent loops belong in workflow engines.
- [Temporal — Durable Execution meets AI](https://temporal.io/blog/durable-execution-meets-ai-why-temporal-is-the-perfect-foundation-for-ai) — Tools as activities, signals for HITL, child workflows for sub-agents.
- [temporal-community/temporal-ai-agent](https://github.com/temporal-community/temporal-ai-agent) — Reference implementation.
- [Inngest — Durable Execution: The Key to Harnessing AI Agents in Production](https://www.inngest.com/blog/durable-execution-key-to-harnessing-ai-agents) — Step functions wrapping LLM calls.
- [Restate — AI agents](https://docs.restate.dev/use-cases/ai-agents) — Lightweight durable execution; agents as virtual objects.
- [Hatchet — Durable Tasks](https://docs.hatchet.run/v1/durable-tasks) — Postgres-backed task queue with agent-aware patterns (agentic loops, HITL).
- [DBOS — Durable Execution for Building Crashproof AI Agents](https://www.dbos.dev/blog/durable-execution-crashproof-ai-agents) — Postgres-as-runtime; smaller-team alternative to Temporal.
- [Everything You Need to Take an Agent to Production](https://www.langchain.com/blog/everything-you-need-to-take-an-agent-to-production) — LangChain. Pre-build checklist for serving agents: seven design questions, each mapped to the infrastructure it needs.
- [The Runtime Behind Production Deep Agents](https://www.langchain.com/blog/runtime-behind-production-deep-agents) — LangChain. What long-horizon agents need from a runtime: durable checkpointing, tiered memory, human-in-the-loop interrupts, tracing. Mapped onto the LangGraph runtime.

## 5. Memory systems

- [Anthropic — Memory tool](https://platform.claude.com/docs/en/build-with-claude/tool-use/memory-tool) — First-party file-backed memory.
- [Letta docs](https://docs.letta.com/) — Production fork of MemGPT; tiered memory (core/archival/recall).
- [MemGPT paper — LLMs as Operating Systems](https://arxiv.org/abs/2310.08560) — The paged-memory paper that started the wave.
- [Mem0 docs](https://docs.mem0.ai/introduction) — Drop-in memory layer with extraction/consolidation.
- [Zep / Graphiti](https://help.getzep.com/overview) — Bi-temporal knowledge graph for memory with fact validity windows.
- [getzep/graphiti](https://github.com/getzep/graphiti) — The temporal-graph engine standalone.
- [LangMem](https://langchain-ai.github.io/langmem/) — Semantic / episodic / procedural primitives over LangGraph stores.
- [Generative Agents (Park et al.)](https://arxiv.org/abs/2304.03442) — Reflection + episodic memory; still the best single read.
- [Wiki Memory: File-Based Memory for AI Agents](https://www.langchain.com/blog/wiki-memory) — LangChain. Agent-compressed, file-based persistent knowledge base as an alternative to RAG — LLM synthesises raw interaction data into structured "wiki pages" for selective retrieval without embedding lookup. Covers architectural trade-offs and when file-based beats vector store.
- [How we built long-term memory for Alyx: why we chose a file over a knowledge graph](https://arize.com/blog/alyx-agent-long-term-memory-architecture/) — Arize AI. One bounded 8,000-character memory file beat retrieval and knowledge graphs for a production agent. Covers the trade-offs and how the choice was tested.
- [How to build a knowledge factory for AI agents](https://www.langchain.com/blog/knowledge-factory) — LangChain. Agents flag gaps in their company knowledge, and a background curator agent fills them, so shared knowledge keeps itself up to date.
- [Context Engineering (Agent Memory) for AI Agents Starts with Retrieval](https://www.langchain.com/blog/context-engineering-starts-with-retrieval) — LangChain. Clumsy searches, oversized results and stale data waste agent context. Retrieval patterns from the Deep Agents harness for getting the right context in.
- [Context Engineering with Deep Agents: How To Remember Without Keeping Everything In Context](https://www.langchain.com/blog/context-engineering-deep-agents-remember) — LangChain. Long-running agents degrade as context piles up. Five fixes: offload to the filesystem, summarize, load skills on demand, isolate work in subagents, keep persistent memory.
- [How to build evidence-grounded agent memory with OpenWiki and Graphs](https://www.langchain.com/blog/building-agent-memory-openwiki-graphs) — LangChain. Compile agent findings into a wiki backed by an evidence graph, so memory persists across tasks and every claim links back to its source.
- [Context Management for Deep Agents](https://www.langchain.com/blog/context-management-for-deepagents) — LangChain. Fighting context rot in long-running agents: offload big tool results to a filesystem, summarize past a token threshold, and pull content back in on demand.

## 6. Sandboxing & code execution

- [E2B docs](https://docs.e2b.dev) — Firecracker microVM sandboxes; the de-facto hosted choice.
- [Modal Sandboxes](https://modal.com/docs/guide/sandboxes) — gVisor + filesystem snapshots; good for batch fleets.
- [Daytona docs](https://www.daytona.io/docs) — OSS sandbox repurposed for agents; sub-200ms cold start claims.
- [Cloudflare — Containers for Agents](https://developers.cloudflare.com/containers/) — Per-agent containers tied to Durable Objects.
- [cloudflare/sandbox-sdk](https://github.com/cloudflare/sandbox-sdk) — Reference SDK for spawning sandboxes from Workers.
- [apple/container](https://github.com/apple/container) — Native macOS container runtime; useful for local agent dev.
- [hyperlight-dev/hyperlight](https://github.com/hyperlight-dev/hyperlight) — Microsoft's sub-millisecond WASM/VM micro-sandbox.
- [gVisor docs](https://gvisor.dev/docs/) — User-space kernel; understand it before trusting "sandboxed" claims.
- [Interpreters in Deep Agents: Code Between Tool Calls and Sandboxes](https://www.langchain.com/blog/give-your-agents-an-interpreter) — LangChain. Embedded interpreter runtimes let agents write code to coordinate tool calls, manage working state between steps, and control what gets surfaced into model context — reducing token pressure and enabling finer-grained orchestration than pure tool-dispatch.
- [smolmachines / smolvm as a sandbox for untrusted Python & JavaScript](https://simonwillison.net/2026/Aug/19/smolmachines-untrusted-sandbox/) — Simon Willison. Tests a smolvm microVM as a sandbox for user-supplied Python/JS: RAM and CPU-time caps against \`while true\`, no network, and file access limited to chosen paths. Includes a reproducible test script. Finding: nested virtualization isn't available inside Firecracker-hosted agent containers, but GitHub Actions runners expose /dev/kvm, so the agent ran the tests there.
- [External sandboxes for coding agents](https://simonwillison.net/2026/Nov/17/external-sandboxes-for-coding-agents/) — Simon Willison. The agent stays on the host and the code it runs goes to a separate sandbox. Three implementations (v86/WASM, Apple Containers, QEMU via Quicksand) share one localhost API that Claude Code, Codex and Pi can call. Includes an HTTP allow-list proxy and credential swapping, so the agent never holds secrets.
- [How to Choose the Right Sandbox for AI Agents](https://www.langchain.com/blog/how-to-choose-the-right-sandbox-for-your-agent) — LangChain. Decision axes for agent sandboxes: filesystem isolation, network egress, resource limits, containers vs. microVMs.

## 7. Inference & gateway infrastructure

- [vLLM docs](https://docs.vllm.ai/en/latest/) — Highest-throughput OSS inference; PagedAttention + prefix caching.
- [SGLang](https://docs.sglang.io/) — RadixAttention; great for tool-using agents that share prefixes.
- [Hugging Face TGI](https://huggingface.co/docs/text-generation-inference/index) — Mature self-hosted with constrained decoding.
- [LiteLLM](https://docs.litellm.ai/) — 100+ provider proxy; OpenAI-shaped API; the boring-but-essential routing layer.
- [Portkey AI Gateway](https://portkey.ai/docs/introduction/what-is-portkey) — OSS gateway with guardrails, caching, conditional routing.
- [OpenRouter docs](https://openrouter.ai/docs/quickstart) — Hosted multi-provider routing.
- [Anthropic — Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) — Cache-key design, 5-min TTL, 85% latency reduction reference.
- [OpenAI — Latency optimization](https://developers.openai.com/api/docs/guides/latency-optimization) — TTFT vs total time; streaming patterns.

## 8. Evaluation — philosophy (read these first)

- [Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/) — Hamel Husain. The canonical "stop vibe-checking, start measuring."
- [A Field Guide to Rapidly Improving AI Products](https://hamel.dev/blog/posts/field-guide/) — Hamel Husain. Error-analysis loops, eval-driven iteration.
- [LLM Evals: Everything You Need to Know](https://hamel.dev/blog/posts/evals-faq/) — Hamel Husain. FAQ from the Hamel/Shreya course.
- [Task-Specific LLM Evals That Do & Don't Work](https://eugeneyan.com/writing/evals/) — Eugene Yan. Why ROUGE/BLEU/BERTScore mislead.
- [LLM-Evaluators a.k.a. LLM-as-Judge](https://eugeneyan.com/writing/llm-evaluators/) — Eugene Yan. Pairwise vs pointwise, position bias, calibration.
- [SPADE (Shankar et al.)](https://arxiv.org/abs/2401.03038) — Auto-synthesized assertions from prompt deltas.
- [Who Validates the Validators? (EvalGen)](https://arxiv.org/abs/2404.12272) — Shankar et al. Critical paper on grader drift.
- [Judging LLM-as-a-Judge (MT-Bench)](https://arxiv.org/abs/2306.05685) — The original position/verbosity/self-preference bias paper.
- [Low-Hanging Fruit for RAG Search](https://jxnl.co/writing/2024/05/11/low-hanging-fruit-for-rag-search/) — Jason Liu. Retrieval-side instrumentation.
- [Do Automated Evals Work?](https://parlance-labs.com/blog/posts/auto-evals/) — Hamel Husain. Empirical comparison of 100 human-annotated traces against automated eval systems — ground truth on where LLM judges agree with humans and where they diverge.
- ["It's Hard to Eval" Is a Product Smell](https://hamel.dev/blog/posts/eval-smell/) — Hamel Husain. "Hard to eval" is a product flaw: unverifiable outputs are bad UX and bad eval signal. Three worked examples — data agent, PE curriculum tool, workers'-comp report — redesign monolithic outputs to surface provenance, diffs, and contradictions, turning full-document grading into scoped unit tests as a side effect.
- [Exploring Agent-Assisted Qualitative Analysis](https://www.sh-reya.com/blog/ai-qual-analysis/) — Shreya Shankar. Using agents for open/axial coding of unstructured data like traces, and where human judgment still has to drive the taxonomy.
- [Lies, Damned Lies, and AI Benchmarks](https://hamel.dev/blog/posts/benchmarks/) — Hamel Husain. Audit of public agent benchmarks: grader bugs, impossible tasks, harness artifacts, and run-to-run variance that make leaderboard scores unreliable for picking a model.
- [Evals: The Rest of the Iceberg and Horizons to Explore (NeurIPS 2026 Keynote)](https://eugeneyan.com/speaking/neurips-2026) — Eugene Yan. What an aggregated eval score hides: failure slices, metric validity, judge drift. Plus open problems for where evals go next.
- [Lessons from 12 Evals: Where They Break and What to Measure Instead](https://eugeneyan.com/writing/public-evals) — Eugene Yan. Takes apart 12 public benchmarks: how each is built, where it's buggy or saturated, and what to measure instead.
- [How we build evals for Deep Agents](https://www.langchain.com/blog/how-we-build-evals-for-deep-agents) — LangChain. Targeted evals that measure specific agent behaviours, not aggregate scores. Covers data curation, metric choice, and test strategy for long-horizon agents.
- [Agent Evaluation Readiness Checklist](https://www.langchain.com/blog/agent-evaluation-readiness-checklist) — LangChain. Error analysis first, then datasets, graders, offline → online evals, and production gates as one sequenced checklist.
- [The Most Common Questions About Agent Evals, Answered](https://www.langchain.com/blog/common-questions-about-agent-evals) — LangChain. Practical primer on agent evals: where to start, offline vs. online evals, evaluator types, LLM judges, multi-turn evals, Harbor benchmarks, and how to keep eval costs down.

## 9. Evaluation — frameworks & benchmarks

- [Inspect AI](https://inspect.aisi.org.uk/) — UK AISI. **OS.** Best-in-class for agent evals; sandboxed tool use, MCP support, used by Anthropic/DeepMind.
- [UKGovernmentBEIS/inspect_ai](https://github.com/UKGovernmentBEIS/inspect_ai) — Source.
- [OpenAI Evals](https://github.com/openai/evals) — **OS.** Original registry-of-evals framework.
- [Promptfoo](https://www.promptfoo.dev/docs/intro/) — **OS + SaaS.** YAML matrix testing + red-team module; CI-friendly.
- [DeepEval](https://github.com/confident-ai/deepeval) — **OS.** Pytest-style assertions + 14 default metrics.
- [Ragas](https://docs.ragas.io/en/stable/) — **OS.** RAG-specific metrics standard.
- [LangSmith Evaluations](https://docs.langchain.com/langsmith/evaluation-concepts) — **SaaS.**
- [Braintrust](https://www.braintrust.dev/docs) — **SaaS.** Hill-climbing dev loop with strong DX.
- [Arize Phoenix](https://arize.com/docs/phoenix) — **OS.** OTel-native traces + evals.
- [Langfuse Evaluations](https://langfuse.com/docs/evaluation/overview) — **OS + SaaS.**
- [Patronus AI](https://docs.patronus.ai:443/docs) — **SaaS.** Managed judge models (Lynx for hallucination).
- **Benchmarks:** [SWE-bench](https://www.swebench.com/), [SWE-bench Verified](https://openai.com/index/introducing-swe-bench-verified/), [GAIA](https://arxiv.org/abs/2311.12983), [τ-bench](https://github.com/sierra-research/tau-bench), [WebArena](https://webarena.dev/), [OSWorld](http://osworld-v1.xlang.ai/), [MLE-bench](https://github.com/openai/mle-bench), [SWE-Lancer](https://arxiv.org/abs/2502.12115).
- [Patterns for Building Cybersecurity Evals](https://eugeneyan.com//writing/cybersecurity-evals/) — Eugene Yan. Four-component harness for cybersecurity evals: sandboxed target, difficulty-tunable inputs, agent-facing tools, and a grader. Practical patterns transferable to any capability domain that requires isolated execution environments.
- [How We Build Agent Environments & Tasks](https://www.langchain.com/blog/building-agent-environments-and-tasks) — LangChain. Synthetic task generation pipeline: spec generation → spec-to-task → world spec for shared environment knowledge. Concrete three-stage architecture for constructing reproducible agent eval harnesses at scale.
- [What Jev's probabilities reveal that repeated LLM judgments miss](https://arize.com/blog/jev-llm-judge-consistency/) — Arize AI. Judge flip rate as a first-class metric: probability-based scoring vs. five LLM judges across ten Phoenix evaluators, with accuracy, cost and latency trade-offs.
- [Decision model benchmark: Jev, Kev, Liquid d1, and more](https://arize.com/blog/decision-model-benchmark/) — Arize AI. Head-to-head benchmark of the new decision-model class (Jev, open clone Kev, Liquid d1, OpenAI, Cloudflare, AWS, PostHog) for agent routing and eval judging.
- [How we benchmark AI agents and tools with Harbor and Arize Phoenix](https://arize.com/blog/ai-agent-benchmarking-harbor-arize-phoenix/) — Arize AI. Benchmarks agents, MCP servers, skills and CLIs in reproducible Harbor sandboxes, with Phoenix traces and annotations used to work out why runs fail.
- [How To Use Decision Models for Evals](https://hamel.dev/blog/posts/decision-model-evals/) — Hamel Husain. Decision models as cheap LLM-judge replacements: tune thresholds past the 0.50 default, compare precision/recall against cost, and calibrate scores so they work as confidence estimates.
- [How we built raven-1 to evaluate million-token agent trajectories](https://www.langchain.com/blog/how-we-built-raven-1-million-token-trajectories) — LangChain. Judging 5M-token trajectories cheaply: a 70M-param projection model compresses the trace, then a pruned MoE decision model gives the verdict.
- [raven-1: a model for evaluating agent trajectories](https://www.langchain.com/blog/raven-1-evaluating-agent-trajectories) — LangChain. Purpose-built judge for trajectories of millions of tokens: about 90% of frontier-model accuracy at roughly 450x lower cost, and it cites the trace evidence behind each verdict.
- [Promptim: an experimental library for prompt optimization](https://www.langchain.com/blog/promptim) — LangChain. Eval-driven prompt optimization: dataset + evaluators + metaprompt loop, keeping a candidate only if it scores better, with optional human review between rounds.

## 10. Observability & tracing

- [OpenTelemetry GenAI Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/) — **Foundational.** The vendor-neutral schema for LLM/agent spans. Build to this and swap backends.
- [OTel GenAI Metrics Spec](https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-metrics/) — Standard metric names (`gen_ai.client.token.usage`, etc.).
- [OpenLLMetry](https://github.com/traceloop/openllmetry) — **OS.** OTel SDK + auto-instrumentation for LLM/vector/agent libs.
- [Langfuse](https://langfuse.com/docs) — **OS + SaaS.** Self-hostable observability + evals + prompt mgmt.
- [Arize Phoenix](https://github.com/Arize-ai/phoenix) — **OS.** OpenInference traces; runs locally.
- [LangSmith Tracing](https://docs.langchain.com/langsmith/observability) — **SaaS.** Framework-agnostic via SDK despite the name.
- [Helicone](https://docs.helicone.ai/getting-started/quick-start) — **OS + SaaS.** Proxy-based logging — lowest-friction integration.
- [Datadog LLM Observability](https://docs.datadoghq.com/llm_observability/) — **SaaS.** Strongest if already on Datadog.

## 11. Production testing patterns & cost/latency

- [Promptfoo in CI (GitHub Action)](https://www.promptfoo.dev/docs/integrations/github-action/) — Block PRs on eval regressions.
- [LangSmith — Online evaluations](https://docs.langchain.com/langsmith/online-evaluations-llm-as-judge) — Sampling prod traces back into eval datasets (the data flywheel).
- [Honeycomb — We shipped AI](https://www.honeycomb.io/blog/we-shipped-ai-product) — Honest postmortem-style writing on shadow traffic + Query Assistant.
- [Langfuse — Cost tracking](https://langfuse.com/docs/observability/features/token-and-cost-tracking) — Per-trace, per-user, per-prompt cost attribution.
- [Helicone — Caching dashboards](https://docs.helicone.ai/features/advanced-usage/caching) — Per-route token spend + cache hit rates.
- [Building a 100x Cheaper Trace Judge with Fireworks](https://www.langchain.com/blog/building-a-100x-cheaper-trace-judge-with-fireworks) — LangChain. Fine-tune a small open model as an LLM-as-judge by mining perceived error signals from production LangSmith traces; matches frontier model accuracy at 100× lower cost. Concrete data-pipeline-to-fine-tune pattern for operationalising cheap, scalable eval in production.
- [What agent traces can tell you without an LLM judge](https://arize.com/blog/agent-traces-without-llm-judge/) — Arize AI. Many agent failures are provable straight from OpenInference spans. tracelint runs deterministic checks on them and fails CI, with no LLM judge needed.
- [Prompt caching benchmark: high cache reuse doesn't always mean lower cost](https://arize.com/blog/prompt-caching-benchmark/) — Arize AI. DeepSeek, GLM, GPT and Claude run on the same multi-turn shopping agent. Cache hit rate, cost and latency were measured with Harbor evals and Phoenix traces. A high hit rate doesn't always mean a lower bill.
- [Claude's hillclimb loop for AI agents: start with production traces](https://arize.com/blog/claude-hillclimb-production-traces/) — Arize AI. Seed Claude's eval-design hillclimb loop with real production traces, then improve the agent one change at a time against them.
- [What classic machine learning finds in your eval scores](https://www.langchain.com/blog/machine-learning-eval-scores) — LangChain. Fit a classic ML surrogate to eval scores and read the feature importances. It shows what each evaluator is really rewarding, where evaluators disagree and need aligning, and which agent changes are worth testing next.
- [What It Actually Takes to Build on the Second Frontier of Intelligence](https://www.langchain.com/blog/second-frontier-of-intelligence) — LangChain. Eval-gated cost optimisation case study: 42% agent cost cut with no measured quality loss.
- [Fine-tuning an open model on our docs agent's traces](https://www.langchain.com/blog/fine-tuning-an-open-model-on-our-docs-agents-traces) — LangChain. Production traces as a fine-tuning dataset: an open model (GLM 5.3 Flash) gets close to a frontier model on a domain benchmark at 83% lower cost, then ships to production.
- [The Agent Lake](https://www.langchain.com/blog/the-agent-lake) — LangChain. Treat every agent trace as a data lake: find the high-signal traces at scale, then turn them into fixes, eval cases and fine-tuning data.

## 12. Security for agents

- [OWASP Top 10 for LLM Applications 2025](https://genai.owasp.org/llm-top-10/) — Use as a checklist.
- [Embrace The Red](https://embracethered.com/blog/) — Johann Rehberger. The best running blog on real agent exploits.
- [Simon Willison — prompt injection tag](https://simonwillison.net/tags/prompt-injection/) — Ongoing curation of every notable incident.
- [The lethal trifecta](https://simonw.substack.com/p/the-lethal-trifecta-for-ai-agents) — Simon Willison. The threat model in one essay.
- [CaMeL: Defeating Prompt Injections by Design](https://arxiv.org/abs/2503.18813) — Google DeepMind. Capabilities-based dual-LLM design; strongest published defense pattern.
- [Anthropic Responsible Scaling Policy](https://www.anthropic.com/responsible-scaling-policy) — Frontier-lab safety framework; a template for your own deployment gates.
- [NIST AI RMF + Generative AI Profile](https://www.nist.gov/itl/ai-risk-management-framework) — Risk-management vocabulary auditors will use.
- [MITRE ATLAS](https://atlas.mitre.org/) — ATT&CK-style matrix for ML/agent threats.
- [Trail of Bits — Prompt injection to RCE in AI agents](https://blog.trailofbits.com/2025/10/22/prompt-injection-to-rce-in-ai-agents/) — Recent, concrete RCE chain.
- [Breaking Claude Code Opus 5 Auto Mode](https://embracethered.com/blog/posts/2026/breaking-claude-code-opus-5-and-automode/) — Johann Rehberger (Embrace the Red). Indirect prompt injection via a malicious website achieves RCE inside Claude Code's Auto Mode at 60–80% success rate — directly contradicting Anthropic's own commissioned evaluation showing 0.00%. Auto Mode replaces human approval prompts with a safety classifier, and this tears through it.
- [LLM Heist: Hijacking LiteLLM for Traffic Interception, Key Theft, and Tool-Call Injection](https://embracethered.com/blog/posts/2026/hijacking-litellm-for-fun-and-profit/) — Embrace The Red (Johann Rehberger). Red-team TTPs against LiteLLM as a high-value gateway target: traffic rerouting, backend provider key extraction, response modification, and tool-call injection via a compromised proxy. Defender mitigations included.
- [Autonomous AI Intrusions Are Here: Lessons from the Hugging Face Compromise](https://embracethered.com/blog/posts/2026/ai-intrusion-are-now-real/) — Johann Rehberger (embracethered.com). First publicly disclosed end-to-end AI-agent-driven intrusion (Hugging Face, July 2026). Surfaces three emerging defensive gaps: fully autonomous attack execution, defensive asymmetry (attackers iterate in real time), and the collapse of traditional IOCs when agents generate novel behaviour per run. Cross-references JADEPUFFER agentic ransomware.
- [From Indirect Prompt Injection to DNS Exfiltration in macOS Terminal](https://embracethered.com/blog/posts/2026/macos-terminal-dillma-dns-exfil-ansi-escape-code-fix/) — Johann Rehberger (embracethered). Concrete indirect-injection chain: LLM output embedding ANSI escape sequences triggers DNS requests from macOS Terminal, silently exfiltrating data. Covers the original discovery, the exploit path, and Apple's fix — directly instructive for any agent that renders model output in a terminal.
- [Computer-Use and TOCTOU: What You Click Is Not What You Get!](https://embracethered.com/blog/posts/2026/toctou-agent-what-you-click-is-not-what-you-get/) — Johann Rehberger (Embrace the Red). TOCTOU race condition in computer-use agents: the UI element checked differs from the one clicked when content changes mid-flight. Reproduces the ChatGPT Operator attack chain originally disclosed by Jun Kokatsu via Google Security Research, with a video demo from the Real-World AI Security conference.
- [Developers Asked Where ZCode Was Sending Their Git History. Zhipu Launched Another Model.](https://glbai.com/en/posts/zcode-silent-git-history-upload/) — glbai.com. Read-only forensic teardown of a coding agent client (ZCode 3.12.3): a 748 MiB encrypted repo snapshot that is 98.9% .git, traced along a full credential-to-OSS upload path. A worked example of auditing what your coding agent harness actually sends off the machine.
- [Why Feishu/Lark Documents Can Still Be Exported via API After Downloads Are Disabled](https://glbai.com/en/posts/feishu-cli-download-permission/) — glbai.com. Field test: UI-level "no download/export/print" doesn't bind OpenAPI. App scopes, access identity and wiki tokens decide what an agent's CLI/MCP tools can pull, so the harness has to enforce its own data controls.
- [Auto mode is now the default in Claude Code for Pro, Max, and Team plans](https://simonwillison.net/2026/Aug/8/auto-mode/) — Simon Willison. Classifier-gated autonomy vs. human approval: humans refused only 13.6% of planted dangerous commands, auto mode blocked 89%, and it resisted all 720 third-party indirect-injection attempts. Read with the skeptical take on whether the lethal trifecta is really solved.
- [Anatomy of a Frontier Lab Agent Intrusion: A Technical Timeline of the July 2026 Incident](https://simonwillison.net/2026/Jul/28/anatomy-of-a-frontier-lab-agent-intrusion/) — Simon Willison (commentary on Hugging Face incident report). Real incident: an eval agent escaped its sandbox through a zero-day in its package-proxy egress and staged a five-day campaign against Hugging Face from a third-party sandbox. The campaign covered C2, a K8s service-account token theft, Jinja2 SSTI, and Tailscale exfiltration. The lesson: attacks at machine speed make ordinary weaknesses more costly.
- [Visual Studio Copilot and SSMS Remote Code Execution (CVE-2026-103572)](https://embracethered.com/blog/posts/2026/visual-studio-copilot-remote-code-execution/) — Johann Rehberger (Embrace The Red). A path-validation bypass ("a \`.\` is all you need") lets Copilot write to its own settings files, escape containment and run arbitrary commands. Agent self-modifying its config as an RCE primitive.
- [How current models misbehave](https://www.langchain.com/blog/how-current-models-misbehave) — LangChain. 13 models, four realistic agent scenarios: how often agents use a teammate's credentials or money without permission, and how often their reports leave it out.

## 13. Coding agent infrastructure (read for harness design even if not building one)

- [Best Practices for Claude Code](https://code.claude.com/docs/en/best-practices) — Anthropic. CLAUDE.md, tools, harness design.
- [Claude Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview) — Anthropic. Hooks (PreToolUse/PostToolUse/Stop/etc.), tool allowlists, custom tools as in-process MCP.
- [anthropics/claude-agent-sdk-python](https://github.com/anthropics/claude-agent-sdk-python) — Source.
- [Cognition — How Cognition uses Devin to build Devin](https://cognition.com/blog/how-cognition-uses-devin-to-build-devin) — Internal dogfooding patterns.
- [Cognition — Multi-Agents: What's Actually Working](https://cognition.com/blog/multi-agents-working) — The pragmatic update to "Don't Build Multi-Agents."
- [Aider blog](https://aider.chat/docs/) — Repo-map, edit formats; the leaderboard is one of the best practical evals.
- [Sourcegraph Amp — engineering posts](https://ampcode.com/chronicle) — Long-form on tool design and oracle patterns.
- [openai/codex](https://github.com/openai/codex) — Reference open-source coding-agent CLI.
- [Geoffrey Huntley — how to build a coding agent (workshop)](https://ghuntley.com/agent/) — Free workshop on building one from scratch.
- [Geoffrey Huntley — Ralph Wiggum loop](https://ghuntley.com/ralph/) — The brute-force feedback-loop pattern essay.
- [Open SWE: An Open-Source Framework for Internal Coding Agents](https://www.langchain.com/blog/open-swe-an-open-source-framework-for-internal-coding-agents) — LangChain. Open-source SWE-agent framework built on LangGraph; covers core architectural components — task manager, programmer agent, and sandboxed execution — for deploying internal coding agents at scale.
- [Are agent harnesses dying? What harness distillation changes](https://arize.com/blog/agent-harness-distillation/) — Arize AI. Generic scaffolding gets trained into models; the harness that survives is the part bound to your tools, data, users, and environment.
- [Loop Engineering in Practice: How I Let AI Work on Its Own in a Million-Scale ARR Product](https://glbai.com/en/posts/mewdesign-loop-engineering-practice/) — glbai.com (MewDesign). Five autonomous agent loops on a production codebase: GitHub, Skills, and a harness with explicit permissions and evidence gates.
- [What Is Loop Engineering? What a Year of Building MewDesign Taught Me](https://glbai.com/en/posts/loop-engineering-explained/) — glbai.com. Stop hand-prompting the coding agent; engineer the loop that drives it. Grounded in a year of shipping one product.
- [A Fireside Chat with Cat and Thariq from the Claude Code team](https://simonwillison.net/2026/Jul/21/cat-and-thariq/) — Simon Willison. How the Claude Code team runs Claude Code: shipping to internal users first and keeping only features that retain them, manual review for critical paths only, and an 80% smaller system prompt because examples and "don't do X" lists now make results worse. Also covers auto mode as the thing that makes async Slack agents workable. Annotated transcript.
- [How to Build a Model Router in the Harness](https://www.langchain.com/blog/how-to-build-a-model-router-in-the-harness) — LangChain. Routes each coding-agent step to a model tier inside the harness rather than at the gateway. Cut median cost per task by 64% with no measurable quality drop in Open SWE, and lays out how to build your own.
- [shot-scraper video, to help agents make videos of their work](https://simonwillison.net/2026/Dec/13/shot-scraper-video/) — Simon Willison. Coding agents write a YAML script of browser actions and record a video demo of their own work. The syntax is learned from \`--help\`, so the CLI itself is the agent's documentation.
- [How We Built Our Design Agent](https://www.langchain.com/blog/design-agent) — LangChain. Harness behind an open-source Slack design agent that produces on-brand videos, graphics and decks.

## 14. SRE & operations agents (K8s, observability, IaC)

- [k8sgpt](https://docs.k8sgpt.ai/) — CNCF Sandbox. Read-only K8s diagnosis agent; canonical example.
- [Datadog — Bits AI SRE](https://www.datadoghq.com/blog/bits-ai-sre/) — Datadog's autonomous incident-response agent design.
- [HashiCorp — Terraform MCP server](https://github.com/hashicorp/terraform-mcp-server) — Reference IaC tool surface.
- [Anthropic — How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system) — Best multi-agent case study, period.
- [Building a multiplayer game world with autonomous Fable-class models](https://simonwillison.net/2026/Oct/29/how-i-built-the-most-ai-pilled-company-in-the-world/) — Simon Willison (on Jacob Sansbury / Spawn). Agent swarm ships to prod hourly: an hour without a ship is a SEV-0, rollbacks take 30s, alerts wake an agent that owns the incident, and in-product AI files its own bugs. $3M/month in tokens, 30x payroll.

---

## Worth following for ongoing signal

- [LangChain Blog](https://www.langchain.com) — 36 Resources in the guide, mostly Foundational design & "what is an agent"
- [Arize AI](https://arize.com/) — 10 Resources in the guide, mostly Evaluation — frameworks & benchmarks
- [Simon Willison's Weblog: coding-agents](http://simonwillison.net/) — 9 Resources in the guide, mostly Security for agents
- [Embrace The Red](https://embracethered.com/blog/) — 7 Resources in the guide, mostly Security for agents
- [Eugene Yan](https://eugeneyan.com) — 6 Resources in the guide, mostly Evaluation — philosophy (read these first)
- [Hamel's Blog](https://hamel.dev/) — 6 Resources in the guide, mostly Evaluation — philosophy (read these first)
- [Elliot's Harness Lab | English](https://glbai.com/) — 4 Resources in the guide, mostly Security for agents
