# AI Agents in Action, Second Edition: Level 2 extract (executive summary)

*Micheal Lanham, Manning, 2026. Personal study notes: one paragraph and 3 to 5 takeaways per chapter, written in my own words.*

**The book in one paragraph:** A practical guide to building LLM agents in Python, mostly with the OpenAI Agents SDK and the Model Context Protocol (MCP). It frames every agent as five functional layers (persona, tools and actions, reasoning and planning, knowledge and memory, evaluation and feedback) and works through each one, then moves on to multi-agent flows, deployment and production concerns, the agentic loop, and finally a modular "cognitive" architecture that monitors its own reasoning. The last chapter condenses everything into field-tested tips.

---

### 1. The rise of AI agents
An agent is an LLM given agency: it takes a goal, plans, picks tools, acts and learns, rather than only answering a prompt. The chapter separates four ways of using LLMs (direct chat, an assistant that rewrites requests, an assistant that uses tools with approval, an autonomous agent), introduces MCP as the common plug for tools, and sets out the five layers and three multi-agent patterns that structure the rest of the book.

**Takeaways**
- Agents run a sense-plan-act-learn loop; assistants handle one task with user approval, agents chain many tasks toward a higher goal.
- Tools (wrappers around APIs, databases and other systems) are what let an agent act outside its own code.
- MCP, released by Anthropic in November 2024, standardizes how agents discover and call tools, removing custom integration work.
- The five layers: persona, tools and actions, reasoning and planning, knowledge and memory, evaluation and feedback.
- Multi-agent systems come in three shapes: an assembly-line flow (simplest), hub-and-spoke orchestration, and collaborating teams (most powerful, but slower and costlier).

### 2. Core components: Large language models, prompting, and agents
LLMs predict tokens probabilistically, so understanding tokens and sampling settings is the basis for controlling cost, context size and output quality. Good prompts define the agent's persona, and the OpenAI Agents SDK turns that prompt into a runnable agent with typed inputs and outputs, tracing and tools.

**Takeaways**
- Measure tokens rather than characters to manage budgets and context windows; tune temperature, top-p and max tokens per agent role.
- Strong prompts have a clear persona, instructions up front, clear delimiters, few-shot examples and step-by-step reasoning, and avoid contradictions and over-complexity.
- Typed Pydantic schemas for input and output replace fragile string parsing and keep multi-agent chains stable.
- Built-in tracing shows every model call and tool call, which is essential for debugging.
- Keep each agent's tool list short: every tool adds tokens and another chance to pick wrong.

### 3. Actions with Model Context Protocol for AI agents
MCP is a JSON-RPC standard that lets any client (a desktop app or an agent) talk to servers that expose capabilities in a uniform way. The chapter builds an MCP server, inspects it, connects agents to local and remote servers, uses the reference servers, and wraps whole agents as servers so systems can be assembled from swappable blocks.

**Takeaways**
- An MCP server offers three kinds of capability: tools (actions), resources (data) and prompts (reusable templates).
- The architecture has three parts: client, server and the service behind it. An agent is just one kind of client.
- Transports: STDIO for a local subprocess with one caller, HTTP with SSE for remote, multi-client use. Switching is a small code change.
- The MCP inspector lets you try a server's tools by hand before wiring them to an agent.
- MCP supports all five layers, not just tools, and local, remote and hybrid deployments can be mixed to keep sensitive work local.

### 4. Architecting and building multi-agent systems
When one agent tries to do everything it becomes hard to extend and slow, so the chapter breaks it into a flow of specialized agents that pass concise, typed results to each other. It covers the decision and communication patterns for multi-agent systems, two kinds of handoff, and guardrails that stop bad data from spreading through the flow.

**Takeaways**
- Three decision patterns: flow, orchestrator and manager-worker. Start with simple flows and add an orchestrator only when central delegation is really needed.
- Put deterministic code or schema checks at decision points instead of trusting an LLM's judgment for pass/fail branches.
- Handoffs are either conversational (agents share the thread, faster) or pass-off (code routes between agents, more control).
- Input and output guardrails validate data and raise a tripwire you can catch and retry; guardrails can themselves be agents.
- Keep each agent below about 10 tools, scoped to its role; visualize flows and use traces to find loops and slow spots.

### 5. Agent reasoning and planning
LLMs don't plan by default, so agents need reasoning techniques added on top. The chapter compares chain-of-thought, ReAct, tree-of-thought and Reflexion, shows how to prompt agents to use them, and introduces the sequential thinking MCP server as a shared scratchpad for structured thought.

**Takeaways**
- Chain-of-thought makes reasoning explicit and debuggable at the cost of tokens and latency.
- ReAct adds tool use to the loop: reason, act, observe, repeat.
- Tree-of-thought explores several branches and prunes weak ones; strong for hard planning but very expensive.
- Reflexion pairs a solver with a critic that keeps sending work back until it passes a check.
- Match the pattern to the task, or combine them for reliability; validate reasoning output with schemas like any other agent output.

### 6. Working with memory and knowledge RAG for agents
Retrieval connects an agent to knowledge it was not trained on. The chapter explains embeddings and vector search, builds vector and hybrid search RAG agents with Chroma, and then adds memory through MCP, including graph memory and techniques to keep memory stores from growing noisy.

**Takeaways**
- Vector search captures meaning but misses exact terms, numbers and fresh updates; hybrid search (vector plus keyword, merged by rank fusion) covers both.
- Give the agent separate typed search tools and let it decide which to call.
- Knowledge is mostly static documents; memory grows from conversations and actions. Both use the same retrieval building blocks.
- Graph memory (entities, relations, observations) answers multi-step relationship questions that embeddings alone can't.
- Compress or forget old memories to control cost and noise, and always make agents cite the retrieved passages they rely on.

### 7. Building robust agents with evaluation and feedback
Evaluation should be designed in from the start, not added after something breaks. The chapter introduces test-driven agent development, builds grounding, critic and evaluation agents, and shows Arize Phoenix for tracing, experiments and human annotations.

**Takeaways**
- Test-driven agent development: write benchmarks first (including examples of wrong answers), expect failures, make the smallest prompt, tool or model change that passes, and rerun tests several times because results vary.
- Put tool guidance in the tool's name and docstring instead of cluttering the prompt.
- Grounding agents check that a RAG answer is supported by its sources and can act as output guardrails that retry, block or flag.
- Rubrics turn subjective quality into scored criteria that a critic agent can apply in a loop.
- Don't promote an agent to production without benchmarks, guardrails, critics, tracing and monitored latency, cost and quality.

### 8. Deploying agents and agentic systems
How an agent will be used decides how it is deployed: embedded for real-time voice, behind an API for request-response, or as an event-driven worker for long jobs. The chapter containerizes agents with Docker and Docker Compose and then covers the production concerns: communication, state, release management, observability, reliability, cost and security.

**Takeaways**
- Agents make good microservices because they are self-contained and easy to scale, replace and version.
- Pick the communication "wire" by latency: WebRTC or WebSockets for real time, HTTP with SSE for streamed responses, message buses for background work.
- Version prompts, tools and models together, pin exact versions, and promote changes through gates.
- Trace the whole path from UI to model, and use timeouts, fallbacks, circuit breakers and intent-based model routing for reliability and cost.
- Build security in: threat modeling, least privilege, proper secret handling, sandboxed tools and defenses against prompt injection and data exfiltration.

### 9. Understanding the agentic loop
The agentic loop is the engine behind any agent that has to iterate toward a goal instead of answering in one pass. It works at three levels: the inner sense-plan-act-learn step, a task loop, and a meta loop across multiple agents. The chapter builds a deep research agent, a task-queue agent, an orchestrator loop and a peer collaboration loop.

**Takeaways**
- Every loop needs an explicit goal, an iteration strategy and stop conditions.
- Carry state between iterations, but trim or summarize it so the context window doesn't overflow; use typed iteration output so the controller can decide what to do next.
- Layer the stop conditions: a hard iteration cap, a cost cap, goal reached, quality threshold, and detection of no further progress.
- Task loops track done, failed and pending items, retry with the previous error, and can run independent items in parallel.
- At the meta level, an orchestrator can replan mid-loop (at the cost of an extra LLM call per step), while collaborating agents take turns contributing and critiquing shared state.

### 10. Exploring the cognitive agent that thinks, monitors, and adapts
Agents that can reason still fail in typical ways: confident wrong answers, repeating themselves, sticking to a bad plan, guessing beyond their knowledge, and combining tools shallowly. The chapter answers these with architecture rather than more prompting: a cognitive agent built from separate modules around a shared workspace, with metacognition to watch its own reasoning and persistent memory to learn across sessions.

**Takeaways**
- Cognition here means how well the agent understands the task; metacognition means knowing when it is confident, guessing or stuck.
- The design draws on society of mind (cooperating specialist modules), global workspace theory (shared state the modules compete to update) and fast/slow thinking (routing questions to the right depth).
- Modules: perception, planning, execution, evaluation and attention around a cognitive workspace, plus a memory module on the MCP memory knowledge graph.
- Confidence gating, stagnation detection and knowing the limits of its knowledge are the most valuable production features, because they prevent confidently wrong answers.
- The path to more general agents is modular architecture, not only bigger models.

### 11. Tips for building agentic systems
A condensed checklist of practical advice, organized by the five layers, followed by blueprints for three common systems: a customer support agent, a RAG system and a deep research agent.

**Takeaways**
- Persona: write it like an API contract with a clear role, boundaries and a way to say "I don't know"; keep scope narrow and inject the date and user context at runtime.
- Tools: single-purpose, well-named and typed; control when they run, and plan for timeouts, retries and fallbacks.
- Reasoning: plan before acting, cap iterations, and add a quick self-review before finalizing.
- Knowledge and memory: use a retrieval tool rather than stuffing documents into prompts, combine search types, keep data fresh and separated by tenant, and keep session memory apart from long-term memory.
- Evaluation: trace everything, automate evaluations for every prompt or model change, collect human feedback, and add guardrails at inputs, tool calls and outputs.

---

### Appendixes
- **A. Setting up the sample code repository:** getting the book's Python code and environment running.
- **B. Node.js setup for local MCP servers:** installing Node.js so the npx-based MCP reference servers run locally.
