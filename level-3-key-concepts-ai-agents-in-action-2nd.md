# AI Agents in Action, Second Edition: Level 3 extract (key concepts)

*Micheal Lanham, Manning, 2026. Personal study notes, written in my own words: bullet notes per section with definitions, frameworks, diagrams described in words and short illustrative snippets. The snippets are minimal generic examples (mostly OpenAI Agents SDK and MCP Python SDK), not the book's listings. Exercises sections are left out.*

---

## 1. The rise of AI agents

### 1.1 Defining agents and agentic thinking
- **Agent (practical definition):** software that perceives its environment, decides what to do and acts toward a goal. An AI agent uses an LLM for the deciding. **Agentic** means a system actually behaves this way, with some autonomy, not just that it looks like an agent.
- **Assistant vs agent:** an assistant answers and stops, or uses a tool with your approval at each step. An agent pursues a goal over many steps and chooses the next step from what it observes. The book draws the line on autonomy.
- **Older roots:** rule-based systems, symbolic reasoning, BDI (belief-desire-intention), reinforcement learning and neuro-symbolic agents. LLMs mostly widen what one agent can handle.
- **Four interaction patterns (table in words):**
  | Pattern | Human approval | Autonomy | Typical use |
  |---|---|---|---|
  | Direct LLM chat | none, no tools | none | Q&A, drafting |
  | Tool-augmented LLM (proxy) | implicit, one tool per prompt | low | image generation, web search; the LLM rewrites your request for the tool |
  | Assistant | per action | medium | pair programming, document editing |
  | Agent | at goal level, risky steps gated | high | multistep research, repo-wide refactors, browser automation |
- **Autonomy is a spectrum:** real agents use graduated human-in-the-loop. Low-risk steps run alone, medium-risk ones may need confirmation, and high-stakes actions (sending email, buying, deleting) need explicit approval.
- **Sense-plan-act-learn (SPAL):** the agent's inner cycle. Sense = take in input and context, plan = LLM reasoning, act = run tools, learn = evaluate the result and update memory, then loop or return. It echoes the OODA loop, BDI and classic robotics sense-plan-act.
  - Goals break down into tasks, and each task maps to a tool. Feeding one tool's output into the next is **tool chaining** (example: travel to Calgary = search flights, book flight, book hotel, book transport).
- **Built-in model reasoning** reduces but doesn't remove the need to structure reasoning, especially for long tasks or weaker models.
- **Tools:** functions the agent can call, usually wrapping APIs, databases or apps, registered through a decorator or config so the model sees their name, inputs and description.
  - Tool failures (timeouts, rate limits, bad schemas, malformed arguments) should be normal control flow: return the error to the model, let it retry, fall back, ask or give up, and cap retries.
  - Before shared protocols, every agent needed its own wrapper per service (calendar, Slack, Postgres, Jira), with duplicated auth, retry and schema code.

### 1.2 Introducing the Model Context Protocol
- **MCP:** an open standard from Anthropic (November 2024) built on **JSON-RPC 2.0**, so requests and responses have the same shape whatever language the server is written in.
- **How it works:** run a server, register it with the agent, the agent calls `list_tools` to discover what's available, then picks and calls tools. An integration is built once per service instead of once per agent.
- **Problems it addresses:** inconsistent tool formats across LLM providers, unreliable response formats, fragmented integration code, being tied to one language, implementation effort, and the effort of building servers (SDKs in many languages).
- **Security:** an MCP server is a privileged surface the agent can call on its own. Vet the source, pin versions, use scoped credentials and least privilege, sandbox it, and gate high-stakes actions with a human.

### 1.3 The five functional layers of an agent
- **Layers (diagram in words, a stack):** persona at the core, then tools and actions, reasoning and planning, knowledge and memory, evaluation and feedback. The first three are essential for almost every agent. The stack organizes capabilities; it is not a call order, since the layers interact throughout the loop.
- **Persona:** the system prompt: role, expertise, style, domain, constraints. It can be handwritten, drafted by another LLM, or even evolved automatically against performance metrics.
- **Tools and actions:** categories are task completion (changes the world), context retrieval (read-only lookups such as search or reading a file), reasoning and planning, knowledge and memory (read/write the agent's own stores), and feedback and evaluation.
- **Reasoning and planning:**
  - Model-native reasoning is enough for short tasks (1 to 3 steps), few tools, cheap reversible errors and a strong model in its home domain.
  - Add structured reasoning for long or branching tasks, many tools, expensive or irreversible actions, unfamiliar domains, a need for auditable traces, or weaker models.
  - Always add it for safety-critical or regulated work.
  - **Single-path** planning commits to one plan (fast, fragile). **Multipath** explores alternatives and picks the best (tree-of-thought; better but costlier). **External planners** (orchestration code, workflow engine or planning agent) hand the agent one step at a time.
- **Knowledge and memory:**
  - **Knowledge** = static reference material (documents, manuals, schemas), the same for every user, updated when the source changes, usually in vector stores, search indexes or graphs.
  - **Memory** = dynamic experience (conversation, preferences, past decisions), scoped to a user or session, usually in session stores, caches or per-user databases.
  - Conversational memory splits into **short-term** (recent turns in the context window) and **long-term** (persisted, retrieved when relevant).
  - The **context window** is the hard constraint: deciding what to leave out matters as much as what to retrieve. Bigger windows cost more and can hurt reasoning.
  - Both are delivered through **RAG** (retrieve the relevant pieces, add them to the context).
- **Evaluation and feedback:** external checks that harden output. Examples: **LLM-as-judge** scoring against a rubric, guardrails on input and output, agents used as tools, and an **actor-critic** pair where a critic reviews the actor's draft before it is committed. Internally this is the "learn" step.

### 1.4 Advancing to multi-agent systems
- **Why use several agents:** specialization (focused agents beat one overloaded agent), parallelism (fan out over many items), context management (each agent holds only its slice), and problems that are multi-agent by nature (simulations, negotiations, red team vs blue team).
- **Agent flow (assembly line):** specialized agents in sequence. Three ways to share context:
  - *Threaded:* one shared conversation (full context, but grows and distracts).
  - *Blackboard:* a structured shared workspace with named keys (organized, but needs an agreed schema).
  - *Chained:* each agent passes only its output on (simplest, the sensible default).
- **Orchestration (hub-and-spoke):** a primary agent plans and delegates to worker agents as if they were tools. One control point; easy to convert a tool-using agent into one. Downside: workers can't give feedback or collaborate beyond delegation.
- **Collaboration (teams):** role-based agents (for example product, developer, QA) talk to each other, critique and validate. Handles very complex problems but is chatty, repetitive and costly. Use only when simpler patterns can't solve it.
- **Rule of thumb:** pick the cheapest pattern that meets the requirement. The book focuses on the OpenAI Agents SDK, which handles flows and orchestration well.

### 1.5 Next steps
- Road map: MCP and multi-agent basics first, then one chapter per layer, then deployment, the agentic loop, metacognitive agents, and finally real systems (help desk, deep research, RAG). The book is about architecture and building blocks, not a full production operations manual.

---

## 2. Core components: Large language models, prompting, and agents

### 2.1 Understanding large language models
- **Probabilistic token machine:** text is tokenized into vocabulary indices; the model outputs a probability distribution over the whole vocabulary for the next token; a separate **sampling** (decoding) step picks one token. The distribution is fixed for a given input; the decoding strategy (greedy, top-k, nucleus) decides what comes out. Generation repeats until an end token.
- **Training:** predict the next token, measure the loss, adjust weights by backpropagation, billions of times. Knowledge lives in the weights of the attention and feed-forward layers, not in a lookup table.
- **Alignment (RLHF)** teaches instruction following and safe, helpful behavior. It does not add knowledge or improve reasoning; that comes from things like chain-of-thought fine-tuning and process reward models.
- **Tokens:** words and word pieces. Character length is a poor guide to token count: the same data as JSON took 13 tokens vs 6 as plain text, because braces, quotes and keys are tokens too.
  - Providers price input and output separately; output usually costs 2 to 5 times more.
  - Count tokens with `tiktoken`; the Agents SDK reports input and output tokens per call.
- **Generation parameters (they nudge, they don't guarantee):**
  | Parameter | Range | Effect | Use |
  |---|---|---|---|
  | temperature | 0 to 2 | flattens or sharpens the distribution | low for code and consistency, high for brainstorming |
  | top-p | 0 to 1 | samples only from the smallest set reaching probability p | below 0.9 for tight prose |
  | max_tokens | model-dependent | hard cap on output length | set just above the expected length; a cost guardrail |
  | presence_penalty | -2 to 2 | penalizes any token already used | 0.6 to 1.0 to push new topics |
  | frequency_penalty | -2 to 2 | penalizes tokens by how often they appeared | 0.2 to 0.8 against loops |
  - Tune temperature **or** top-p, not both. Usually you only change temperature (per role) and max_tokens.
  - Temperature 0 reduces but doesn't remove variation. A fixed **seed** with the same prompt and parameters gives repeatable output for debugging.
  - Role examples: coder agent = temperature 0, low frequency penalty (syntax may repeat); creative agent = high temperature and presence penalty.

### 2.2 Controlling LLMs with prompt engineering (agent persona)
- Prompting is how you make agents predictable and keep cost down; the persona is the core layer.
- **Core techniques:**
  - Assign a clear role ("You are a senior DevOps engineer…"); swapping persona strings creates researcher, critic or planner agents without code changes.
  - Put instructions first and fence user data with unique delimiters.
  - Be specific: length, audience, objective.
  - Define the output format (unnecessary with SDK typed outputs).
  - Few-shot examples act like mini unit tests; agents can retrieve similar examples from a vector store at runtime.
  - Chain-of-thought ("work this out step by step") gives an auditable trace a critic can inspect.
  - Phrase instructions positively (say what to do).
  - Replace vague words with numbers ("3 to 4 points, under 50 words").
  - Choose the model and settings for the task, then iterate: log prompt and output, tighten, rerun.
- **Prompt caching:** providers cache the static start of a prompt (persona, instructions, tool definitions) and bill cache hits at a fraction of the price. Put stable content first and dynamic content last; savings of up to 90% on input cost.
- **Think like the LLM:** write instructions as for a capable new hire with no background. You can describe a whole workflow with decisions in a prompt and the agent will follow it. A plain LLM tends to give up on loops after about three tries; an agent keeps going until the goal is met or clearly impossible.
- **Pitfalls and fixes:**
  - Too complicated → split into role-specific prompts or agent steps.
  - Contradictory rules ("concise" and "in depth") → read it as the model would; make priorities explicit.
  - Too simple → many round trips; consolidate or give the agent tools to branch itself.
  - Mixed delimiters → one style per prompt.
  - Too many rules → keep the critical ones; move the rest to chained prompts or a validating guardrail.
  - Variable output even at temperature 0 → be explicit, use delimiters, remove conflicts.

### 2.3 Building an agent with OpenAI Agents
- The book uses the **OpenAI Agents SDK**: light and extensible, learned from earlier frameworks. Code: github.com/cxbxmxcx/AI-Agent-Workflows.
- **Minimal agent:** an `Agent` with a name, instructions and model, run with `Runner`.
  ```python
  from agents import Agent, Runner, ModelSettings
  planner = Agent(
      name="Research planner",
      instructions="Break the user's topic into a 5-step research plan.",
      model="gpt-4o-mini",
      model_settings=ModelSettings(temperature=0),
  )
  print(Runner.run_sync(planner, "learn about AI agents").final_output)
  ```
- **Pin the model** explicitly, or the SDK uses the provider's current default.
- **Reasoning effort:** newer models expose a thinking or reasoning-effort setting. For routine agent steps set it to none or minimal; save higher effort for planning, tricky tool choice or a stuck loop.
- **Typed outputs:** set `output_type` to a Pydantic model so the next step gets structured data, not free text. You then don't need to describe the format in the prompt.
  - Strict JSON schema is on by default. A loose type such as `dict[int, str]` breaks it (extra properties allowed). Fix the type (for example a list of small models or a TypedDict) rather than turning strictness off.
  ```python
  from pydantic import BaseModel
  class Task(BaseModel):
      id: int
      description: str
  class Plan(BaseModel):
      tasks: list[Task]
  planner = Agent(name="Planner", instructions="...", output_type=Plan)
  ```
- **Tracing:** on by default with the OpenAI API; the Traces dashboard shows each workflow, LLM call and tool call. Wrap runs in `with trace("Research planning"):` to name them. Alternatives that work across providers: LangSmith, Langfuse, Arize Phoenix, W&B Weave (usually the right choice for production or multi-provider).

### 2.4 Enhancing agents through tool integration
- A chain of prompt steps without decisions is **prompt chaining**, not an agent. Tools give agency: the model decides when to use them.
- **Tools vs actions:** tools are capabilities (a local function, an MCP service, or a handoff to another agent); actions are what the agent does with them. Tools can be local, in another process, or remote over HTTP.
- Expose a function with `@function_tool`; the SDK builds the JSON tool description from the signature and docstring. Also say in the prompt when to use it.
  ```python
  from agents import function_tool
  @function_tool
  def get_research_sources() -> list[str]:
      """Return the sources the planner is allowed to use."""
      return ["arXiv", "company blogs", "news"]
  ```
- **Why to keep the tool list small:**
  - Overhead: every registered tool's description is sent on every call, used or not.
  - Complexity: more instructions, more variability.
  - Failure points: use retries with backoff, structured error returns, fallback tools and timeouts.
  - Decisions: a tool is a decision you delegate; if it can delete files, assume it may delete everything it can reach.
- **Tool chaining:** one tool's output feeds another (get sources, then look up each source's URL). Models can also make **parallel tool calls** in one turn when calls are independent, which cuts latency.
- Traces show the order, inputs, outputs and timing of each tool call, which is how you debug chains.

---

## 3. Actions with Model Context Protocol for AI agents

### 3.1 MCP fundamentals for agent development
- **Problems before MCP:**
  - Fragmented tool integration: each provider wanted its own tool schema, parameter typing, result format and call envelope, so supporting several providers meant doing the same work several times.
  - Inconsistent data access: a bespoke integration per filesystem, database or API.
  - No standard way for one agent to expose its capabilities to another.
  - Uneven security, access control and monitoring.
- **USB-C analogy:** one standard plug instead of a proprietary cable per device. MCP removes the per-provider schema work; you still handle auth, errors, server versions and availability yourself.
- **Three parts (diagram in words):** MCP **client** (Claude Desktop, an IDE, an agent) ↔ JSON-RPC 2.0 ↔ MCP **server** ↔ **service** behind it (database, API, filesystem, SaaS, even another agent). "Service" is the book's term, not MCP's.
- **Three capability primitives:**
  - **Tools:** actions; *model-controlled* (the agent decides when to call).
  - **Resources:** data such as files, records, config; usually *user- or app-controlled* (attached to the conversation).
  - **Prompts:** reusable templates for common workflows; also user-controlled.
  - Some clients only support tools, so servers sometimes wrap resources or prompts as tools. The OpenAI Agents SDK uses tools only, which is what the book sticks to.
- **Deployment patterns:**
  - *Local (STDIO):* server runs as a child process; low latency, no network, simple, one caller.
  - *Remote (HTTP + SSE):* separate machine or process; shared by many agents, scalable, multi-tenant.
  - *"Hybrid":* not a kind of server, but an agent using a mix of local servers (files, local Git, sensitive data) and remote ones (GitHub, Slack, web search) at once.
- **MCP across the five layers:** tools/actions (GitHub, Slack, filesystem servers), reasoning/planning (sequential thinking server), knowledge/memory (Postgres, Qdrant, Google Drive, memory servers), evaluation/feedback (LLM-as-judge servers, eval suites, human-approval routing).

### 3.2 Getting started with MCP servers
- **Claude Desktop** is used as the simplest test client; ChatGPT, Gemini, Cursor, VS Code, Claude Code, Windsurf and the Vercel AI SDK all speak MCP too. Appendix B covers setup.
- **FastMCP server:** decorate a function with `@mcp.tool()`. The signature becomes the parameter list, the **docstring becomes the description the agent uses to choose the tool**, and the return type tells it what to expect. Docstrings are prompts, not just documentation.
  ```python
  from mcp.server.fastmcp import FastMCP
  mcp = FastMCP("research-tools")

  @mcp.tool()
  def get_research_sources() -> list[str]:
      """List the sources the research planner may use."""
      return ["arXiv", "Wikipedia", "news"]

  if __name__ == "__main__":
      mcp.run()            # STDIO by default; mcp.run(transport="sse") for HTTP
  ```
- Install into Claude Desktop with the MCP CLI (`mcp install file.py`); Desktop asks permission before each tool call. If it fails, run the shown command in a terminal (common causes: uv missing, Python not on PATH, wrong path).
- **MCP Inspector** (`mcp dev file.py`, absolute path): lists tools exactly as the agent sees them, lets you call them with any arguments, shows raw JSON-RPC traffic and init errors. First thing to try when an agent won't pick a tool you know is registered.
- **Transports:**
  | | STDIO | SSE (HTTP) |
  |---|---|---|
  | How | client spawns server, JSON-RPC over stdin/stdout | server is an HTTP service: client POSTs to `/messages`, server streams back on `/sse` |
  | Reach | one-to-one, only the parent process | network-addressable, many clients |
  | Good for | local dev, CLI helpers, interactive containers | remote/cloud, behind proxies, browser streaming |
  - The transport comes from how the server is started, not from `uv` (which just runs it).
- **Assistant vs agent with MCP:** the real difference is the loop and autonomy, not permission prompts (coding agents ask permission and are still agents). An agent can chain one wrong call into ten, so use **defense in depth**: tool allowlists, sandboxing, output validation against schemas, rate limits and budget caps, human checkpoints for irreversible actions.
- **"Rogue agent" risks:** destructive actions, data exfiltration (read secrets + send messages), privacy (acting with the user's full permissions), cost runaways (a stuck loop on paid tools), and **prompt injection through tool output**, the highest-leverage attack: treat any external content as potentially hostile.

### 3.3 Using MCP servers for agents
- **Four ways to consume (table in words):** subprocess internal tools (STDIO), local external tools (STDIO), remote tool servers (SSE), remote agents or workflows exposed as servers (SSE).
- **Trade-off:** MCP adds a process, a connection and a protocol layer: a few ms per STDIO call, more over HTTP, and a new failure mode. Use MCP when the tool is genuinely external or shared across agents or teams; keep internal single-agent logic as in-process functions.
- **Local server over STDIO:** the SDK starts the server for the lifetime of an `async with` block and passes it to the agent.
  ```python
  from agents import Agent, Runner
  from agents.mcp import MCPServerStdio

  async with MCPServerStdio(params={"command": "python", "args": ["research_server.py"]}) as server:
      agent = Agent(name="Planner", instructions="...", mcp_servers=[server])
      result = await Runner.run(agent, "Plan research on AI agents")
  ```
- **Language-agnostic:** a Python agent can use a Node.js server launched with `npx` (for example `@modelcontextprotocol/server-filesystem`) with no bindings; only the protocol must match.
- **Same server over SSE:** start it separately with SSE transport, then swap to `MCPServerSse(params={"url": "http://localhost:8000/sse"})`. Only the constructor changes, and several agents can connect.
- **Reference servers:** Filesystem (read/write inside one folder), Sequential Thinking (decompose and plan), Google Drive, Google Calendar, Todoist, Notion, Slack, Brave Search, GitHub, Google Maps, Fetch (pull and preprocess web pages). Node-based ones need Node.js/npx.
- The filesystem server can list, read, write, create and delete in its folder, so point it at an isolated folder. Verify what any server can do on your agent's behalf.

### 3.4 Building MCP servers for agents
- **Example:** a time-travel tracker agent loops over events, records each with `record_event`, then summarizes using `load_journal`. The journal is **scratchpad memory**: each loop iteration is a fresh run, so without it the agent can't see earlier steps. Scratchpads also keep large information out of the context window.
- **Converting tools to a server:** move the functions into their own file with `@mcp.tool()` and connect the agent to it. This is an architectural shift: the agent now sees only a name, description, parameter schema and return type. The backing store (list, Postgres, Redis, API) can change without touching the agent; the tool schema is the contract.
- **Local vs remote consumption:** STDIO starts a private server per agent; SSE connects agents to one long-running server. With SSE, module-level state (the in-memory journal) becomes **shared across all connected agents**, which can cause duplicate entries. Design state for that.
- **Agents as servers:** an entire agent or pipeline can be wrapped as an MCP server and reused as a typed tool by other agents, giving LEGO-style composition.

---

## 4. Architecting and building multi-agent systems

- **Background:** the 2023 wave (AutoGPT, BabyAGI) showed unconstrained self-spawning loops are brittle. MetaGPT added company-style roles; CrewAI and AutoGen formalized teams. By 2024 the lesson was "the right shape of agents", not "more agents".

### 4.1 Architecting multi-agent systems
- **Three axes of any pattern:**
  - **Decision-making (command):** the authority to commit to the next action, plus the context available when deciding (too little = blind, too much = noise).
  - **Control:** the authority to execute (run tools, produce output). An agent can decide without executing, or execute without deciding.
  - **Communication:** what context flows between agents and how. Open = coordination but context bloat; closed = focus but possible duplicate work.
- **How the three patterns compare:** in a flow, all three pass down the line; in orchestration, deciding is central and control is handed to workers; in collaboration, deciding and control move between agents that share one channel.
- **Decision and control patterns:**
  | Pattern | Use when | Strengths | Weaknesses |
  |---|---|---|---|
  | Flow | a big goal decomposes cleanly | simple, easy to evaluate and debug | all-or-nothing; one failure fails the flow; weak decisions |
  | Orchestrator (manager-worker generalizes it into a hierarchy) | complex decisions, direct user interaction | runs only the agents needed; recovers from worker failures | hard to build, debug and evaluate; needs strong guardrails |
  | Collaboration | ambiguous goals with many possible outcomes | handles open problems | costly, slow, hard to evaluate |
- **Why limit communication:** cost (shared context is billed on every call that includes it) and selection accuracy ("lost in the middle" / context dilution). Example: in a three-company competitive analysis, each research subagent gets only its company, the rubric and the output schema; the synthesizer gets only the three results, not the orchestrator's planning notes.
- **Communication mechanisms:**
  | Mechanism | Pros | Cons |
  |---|---|---|
  | Message passing | simple, only what's needed, filters noise | only as good as the previous agent's output |
  | Shared thread | everyone sees history, more recoverable | context grows, more tokens, agents drift |
  | Tool exchange (agent as a tool, e.g. over MCP) | structured, minimal | a tool call per exchange |
- **Coordination (the fourth C) strategies:**
  - **Sequential pipeline:** each stage feeds the next. Hidden decisions: data shape between stages (schema changes ripple downstream) and failure handling (wrap each stage in retry with backoff). Costs: total latency is the sum of stages, fragility grows with length, no revision. Use when each stage truly depends on the previous.
  - **Parallel flow:** independent subtasks run at once, then a step merges. Not for dependent or tiny tasks.
  - **Hierarchical coordination:** a boss agent plans differentiated work, assigns roles, supervises and reconciles. Test: if the orchestrator could be replaced by a fan-out/fan-in primitive, it's just parallel flow.
  - **Iterative critique vs debate:** critique is one critic gating one worker (hierarchical). Debate is peers arguing toward consensus. Symmetric debate suits questions without a right answer; asymmetric (proposer + critic) suits work with an evaluable quality bar. Always add stop conditions: a max round count plus a convergence test or a critic pass.
  - **Voting / best-of-N:** several agents answer and a vote or judge picks. Only works with real diversity: different models (strongest, most expensive), then different prompts or framings (optimist, skeptic, expert). Identical agents share mistakes; a confident majority can still be wrong.
  - **Role-playing:** complementary roles in dialogue (CAMEL's AI user and AI assistant; client and developer). Useful for clarifying requirements or generating Q&A; adds latency and can go in circles.
  - **Conditional routing:** a router classifies the input and hands it to the right specialist (technical vs billing). Misclassification and mixed-domain queries are the risks.
  - **Peer-to-peer:** no coordinator; agents share results and converge. Fault-tolerant but hard to debug, prone to drift or deadlock.
- **Flexibility vs ownership:** the core tension. Start with the least agency that solves the problem, constrain it at the boundaries that matter (tool access, output schemas, budgets, human checkpoints for irreversible actions), and loosen it as the agent proves reliable. Higher stakes, tighter constraints.

### 4.2 Balancing agents with agentic flows
- **Why split a single agent:** overload (too many tools or too long a prompt; also overlapping tool descriptions like `search_documents` vs `search_files`), specialization, and cost/latency.
- **Numbers to remember:** an agent with 30 tools and a 4,000-token prompt picks tools measurably worse than one with 8 tools and 1,500 tokens. 30 tool schemas can add 6,000 to 12,000 tokens per call, roughly $0.02 to $0.04 per call before the user's prompt.
- **How to split:** by role, typically one agent per MCP server or tool family (research agent, thinking/planning agent, filesystem agent), each with role-specific instructions and only its tools. A flow of agents is prompt chaining where each node can also make tool decisions.
- **External decision points:** take decisions that must be repeatable out of the LLM and put them in code. Example: the research agent returns a typed `ResearchSourcesModel` (list of strings); code checks if it's empty and either runs the planning agent or substitutes a default.
  ```python
  sources = (await Runner.run(research_agent, topic)).final_output.sources
  if not sources:
      plan = "No sources found."
  else:
      plan = (await Runner.run(planner, str({"topic": topic, "sources": sources}))).final_output
  await Runner.run(file_agent, plan)
  ```
- Pass each agent a small labelled dict of just what it needs rather than the whole conversation history: fewer tokens, less confusion.

### 4.3 Understanding handoffs in agent flows
- **Three communication styles (diagram in words):** conversational (all agents on one thread: shared context, more overhead); pass-off (code calls each agent and controls input/output: full control, more code); SDK handoff with guardrails (filtered on the main thread; restoring the thread after a broken handoff is fiddly).
- **SDK handoffs:** set `handoffs=[next_agent]` and name the target agent in the instructions. Less orchestration code, but dependencies become implicit in prompts and harder to inspect.
- **Visualize** with `draw_graph(agent)` (MCP servers not shown) and the Traces view.
- **Naming:** agent names are identifiers in traces, graphs and routing; renaming breaks references. Use a convention like `domain.role.version` (`research.planner.v2`); past ~20 agents, keep an **agent registry**.
- **Monitor handoffs** with the `handoff()` wrapper and an `on_handoff` callback to log what data passes and why. Use callbacks to observe; use guardrails to block or correct.

### 4.4 Validating agent flows with guardrails
- **Guardrail = semantic circuit breaker:** stops execution before a risky action is committed, rather than filtering output afterwards.
- **Layer the cost:** deterministic checks first (regex, schemas, assertions, business rules), then small classifier models (toxicity, PII, prompt injection), and LLM guardrails only for truly semantic checks (does the plan meet a fuzzy bar, does the tool call match the user's intent). LLM validators can be wrong in the same direction as the agent, so never make them the only defense.
- **SDK guardrails:** `@input_guardrail` and `@output_guardrail` functions return a `GuardrailFunctionOutput` with `tripwire_triggered`; a trip raises an exception you catch.
  ```python
  @output_guardrail
  async def plan_long_enough(ctx, agent, output):
      return GuardrailFunctionOutput(output_info=None,
                                     tripwire_triggered=len(output.tasks) < 3)
  ```
- **Agents as guardrails:** a guardrail can run a small checker agent with a typed verdict; changing rules then means editing a prompt. Powerful but needs its own tests.
- SDK guardrails aren't meant for handoffs (handoffs are tools internally), so for agent-to-agent checks use **pass-off flows** with guardrails at the boundary.
- **Handoff failure modes:** shape failure (unexpected structure), context leakage (too much history or planning state), instruction injection (upstream content treated as commands; highest stakes). Put guardrails on high-stakes handoffs (writes, sends, irreversible actions), not every one.
- **Retry loop:** if the plan guardrail trips, send the feedback back to the planner and retry, with a hard maximum and a clear error when exhausted. For transient errors use exponential backoff with jitter to avoid a thundering herd.
- **Orchestrator as a node:** agents can be exposed with `agent.as_tool(...)` so an orchestration agent delegates to them. It works, but output was less stable (the plan lost the specific research tools). Rule: build a few successful flows before reaching for orchestration; improve instructions, structure outputs and add guardrails first.

---

## 5. Agent reasoning and planning

- **Two operations that fail separately:** **decomposition** (what are the pieces?) and **planning** (in what order, with which tools, how do pieces connect?). Diagnose which one broke before fixing.

### 5.1 Understanding LLM reasoning and planning
- Humans handle routine tasks ("leave home") with learned routines and an embodied world model; LLMs have neither, so agents need explicit decomposition and planning structures.
- **Non-reasoning models** answer in a single forward pass and tend to short-circuit into plausible but shallow answers on multistep problems.
- **Reasoning models** (OpenAI o-series, Claude with extended thinking, Gemini reasoning mode) spend a visible thinking phase first: better on hard problems, more tokens and latency. Still probabilistic: the same model may reason well once and short-circuit the next time.
- **CoT prompting** sits in between: it surfaces intermediate steps but adds no new capability; it helps strong models more than it rescues weak ones.
- The practical model-selection questions: how reliably does it reason on *your* tasks, at what token and latency cost, and is that worth it over a cheaper model plus CoT?
- Patterns shape and bias reasoning; they don't control it. Treat them as one lever among several (scale, data, post-training also matter).
- **Chain-of-thought:** one linear pass of intermediate steps before the answer, good when no outside information is needed. You can give the model a reusable step-by-step procedure for a class of problems.
  - Example: a time-travel puzzle (correct answer 26 days; models answer 6, 13, 26 or 27) improves when the prompt spells out how to track dates and viewpoints. If CoT still fails, adapt the steps to that model's style.
  - Pros: an inspectable trace. Cons: more tokens, latency and output.
- **ReAct (reason, act, observe):** a closed loop where each observation feeds the next thought, so the agent can recover and adapt. It is reactive (one step at a time) rather than plan-first. The loop itself lives in the agent framework, not the model. It is the structural basis of most production agents.
  - Sequence in words: query → reason about steps → call tool/MCP → observe → goal met? reply : reason again (continue or replan) → …
- **Planning:** produce an explicit plan stored *outside* the model (memory, scratchpad or context) that the agent rereads each step. The model has no persistent state, so the global view is an architectural property; subtasks, dependencies and progress must be written down. Example: a San Francisco itinerary revised after learning the Exploratorium is closed (plan, execute, observe, replan).

### 5.2 Instructing agents to reason and plan
- **Agent = LLM (the reasoning part) + tools, memory, orchestration and environment access.**
- **CoT agent:** a few words in the instructions ("think step by step: 1… 2… 3…, then answer") produce a visible thought process in the output.
- **ReAct agent:** give it tools and instructions like "For each step: Thought (what to do next), Action (call a tool), Observation (read the result); repeat until done, then give the final answer." The step-by-step thinking is no longer visible in the output, so rely on traces and logging.

### 5.3 Advanced reasoning patterns with agents
- Simple single-step agents don't need reasoning structures. Use them when there are multiple decisions, dependence on intermediate results, or single-pass output is unreliable.
- **Tree-of-thought (ToT):** a search procedure over reasoning paths, not a prompt trick.
  1. Generate several candidate first thoughts.
  2. Expand each branch a step further.
  3. Evaluate the partial solutions (e.g., "promising" vs "unlikely").
  4. Prune weak branches, expand the best; repeat.
  5. Stop at a satisfactory solution or max depth; take the best-scoring branch.
  - Branching and scoring can be prompted; pruning and backtracking need orchestration code (LangGraph or custom). Very token- and time-hungry. Reasoning models cover some of its ground natively.
- **Reflexion:** attempt → critique (hint, error analysis or suggestion) → retry with the critique in context, until it passes or a limit is hit. Usually a solver agent plus a critic agent plus code for hard limits.
  - Not real learning: no weights change; the model just conditions on richer context. Memory across sessions only exists if you store it.
  - Cheaper than ToT: depth on one path vs breadth across many.
  - The book's critic knows the answer, which is a weakness. Workaround: solve a few problems of a family with Reflexion, then store the resulting plans as hints or examples for the rest.
  - Feedback is injected through **dynamic instructions** (instructions built by a function at run time).
- **Choosing a pattern:**
  | Pattern | Best for | Cost | Avoid for | Example |
  |---|---|---|---|---|
  | CoT | logic puzzles, math | low | simple factual queries | Sudoku-like puzzles |
  | ReAct | knowledge-heavy tasks with tools | medium | tasks needing no tools | retrieval-augmented QA |
  | ToT | complex planning, games | high | time-sensitive work | strategy game search |
  | Reflexion | iterative improvement | medium-high | one-shot questions | debugging with hints |

### 5.4 Utilizing the sequential thinking MCP server
- **What it is:** Anthropic's reference server, a working-memory scratchpad. It doesn't think; it stores the agent's numbered thoughts (with revisions and branches) so the agent can reread and revise a global plan across calls.
- It exposes one tool, `sequentialthinking`, whose description (what the agent reads) explains fields such as the current thought, thought number, total thoughts, whether another thought is needed, and revision/branch markers. Agents also have a built-in parallel tool runner (`multi_tool_use.parallel`).
- With the right instructions the agent can run ReAct or ToT through it. In traces you see: thinking-tool call (reason) → domain tool call (act) → observation → thinking-tool call again.
- **Combining patterns:** CoT to draft the plan, ReAct plus ToT to execute and branch, Reflexion to critique and retry. Slow and token-heavy; reserve for complex, ambiguous tasks. Results depend heavily on the model.
- **Reuse a good plan:** once a plan solves a problem type, inject it (problem + plan) as an example in the instructions for similar problems.
- Validate reasoning output with schemas and guardrails like any other output; keep each agent under about 10 tools, since every tool inflates ReAct and thinking calls.

---

## 6. Working with memory and knowledge RAG for agents

- Without retrieval an agent only knows its training data: no yesterday's upload, no last week's policy, no memory of your last chat. **Retrieval** brings outside knowledge in; **memory** is retrieval applied to the agent's own past.

### 6.1 Understanding retrieval in AI applications
- Storage can be unbounded (it lives outside the model); what's bounded is what fits in one call's context window (roughly 200K to over 1M tokens today). Retrieval is the bridge: search the big store, bring only the relevant pieces into the call.
- **Forms of knowledge and memory:**
  | Type | Stored as | Retrieved by |
  |---|---|---|
  | Short-term memory (current thread) | conversation text | passed automatically as message history |
  | Long-term memory (past conversations) | summaries as text or in a vector DB | semantic/vector search |
  | Unstructured knowledge (PDFs etc.) | vector DB plus text index | semantic and keyword search |
  | Structured knowledge (tables, logs) | original format | SQL queries, log parsing |
- **Retrieval** = search given some context (usually the user's input). **Augmentation** = add what was found to the prompt. Together: **RAG**.
- **Two phases (diagram in words):** *Ingestion:* load documents → chunk → embed each chunk → store vectors in a vector DB. *Retrieval:* embed the query with the same model → find nearest chunks → add them to the prompt → LLM answers. The embedding model and the generating LLM are two different models.
- **Vector database:** answers "which rows are most similar to this vector?" rather than exact lookups. **Dense** vectors (384 to 3,072 floats, meaning spread over every dimension) vs mostly-zero **sparse** vectors. Examples: Pinecone, Qdrant, Weaviate, Turbopuffer, pgvector, Chroma (local/dev).
- RAG turns the model into a reasoning layer over current information (prices, weather, latest policy) instead of relying on what it memorized.
- **Semantic search pitfalls:** similar is not correct (no notion of truth); fixed top-K drops relevant item #11 (tune K, rerank); nearest-neighbor search is approximate (ANN), so misses happen.
- **TF-IDF (sparse, not semantic):** TF = occurrences ÷ words in the document; IDF = log(total docs ÷ docs containing the term). Example: "blue" in "The sky is blue and beautiful", corpus of 8 docs with blue in 4: TF ≈ 0.167, IDF = log10(2) ≈ 0.301, TF-IDF ≈ 0.050.
- **Cosine similarity** compares direction, not length: −1 to 1 (TF-IDF vectors are non-negative, so 0 to 1). **Cosine distance** = 1 − similarity, 0 (identical) to 2 (opposite); Chroma reports distances. Comparing all documents pairwise gives a symmetric matrix with 1s on the diagonal.
  ```python
  from sklearn.feature_extraction.text import TfidfVectorizer
  from sklearn.metrics.pairwise import cosine_similarity
  X = TfidfVectorizer().fit_transform(docs)
  sims = cosine_similarity(X)        # sims[i][j] = similarity of doc i and doc j
  ```

### 6.2 Vector databases and similarity search
- A toy in-memory vector DB (store vectors, rank by cosine) matches words and phrases but not meaning.
- **TF-IDF is still useful:** exact names, codes and rare keywords are often found better by TF-IDF/BM25 than by embeddings. The strongest systems use both (hybrid retrieval).
- **Embeddings:** neural networks trained to predict context, which forces them to encode meaning as geometry; "vehicles" lands near "cars". Dimensions aren't individually interpretable, only relationships are. OpenAI embeddings are 1,536-dimensional; PCA down to 3D lets you plot clusters of similar documents.
- General-purpose embeddings carry training biases and miss specialized domains (legal, medical, code, low-resource languages): evaluate several models on your own content and queries.
- **Chroma DB:** a simple local vector store: create a collection, add documents (embedded automatically or with your embedding function), query by text, get distances back.

### 6.3 Building practical RAG knowledge agents
- **Where vector-only search fails, and fixes:**
  | Problem | Example | Fix |
  |---|---|---|
  | Misses exact words/numbers | error code "P0420" | keyword or hybrid search |
  | Jargon and synonyms | "Freon" vs "refrigerant" | keyword search with synonym list, or hybrid |
  | Near-duplicates crowd top-K | 12 copies of one product sheet | MMR or dedup plus hybrid |
  | Related but no answer | "When was Model X released?" hits a comparison blog | two-stage: vector recall, then keyword/SQL filter or rerank |
  | Relationships | "Who reports to Alice's manager?" | graph or SQL tool |
  | Stale facts | yesterday's price change | keep facts in SQL, look them up live |
  | Ambiguity | "mouse care" returns computer mice | keyword category filters, hybrid boost |
  | Leaking restricted content | HR notes shown to wrong user | ACLs on the index plus permission-scoped filtering |
- **Search techniques compared:** keyword (precise, explainable, misses synonyms); vector (high recall, fuzzy, needs re-embedding on change); hybrid (best of both, two indexes and fusion tuning); relational SQL (exact, current, needs NL-to-SQL, no fuzziness); knowledge graph (multihop and explainable, hard to build and maintain).
- **Agents add a layer:** they can choose and combine search tools (vector or hybrid search, then a SQL lookup for precision).
- **Vector RAG agent:** chunk the original *Back to the Future* script by tokens, embed into Chroma, give the agent a `search_script` tool and grounding instructions. It answered "where/when does Doc tell Marty to meet?" but not "what happens at 1:15 AM?" because vector search isn't precise on that literal term.
- **Grounding:** constrain answers to the retrieved context instead of training data. Prompt patterns: "answer only from the provided context; if it isn't there, say so"; require a citation for each claim; quote the relevant passages first, then answer.
  - *Weak* grounding (consistent with sources, may add outside info) suits brainstorming and internal research. *Strong* grounding (every claim traceable, with citations) is needed for customer-facing, legal or medical use.
  - Grounding runs through the whole stack: chunk quality, retrieval relevance and evaluation. Always pair the instruction with verification (spot checks, automated citation checks, hallucination-rate evals).
- **Hybrid search and Reciprocal Rank Fusion (RRF):** run keyword (BM25) and vector search, then merge by rank only: score(doc) = Σ 1/(k + rank), with k ≈ 60. Raw scores on different scales don't matter; documents high in both lists win.
  ```python
  def rrf(rankings, k=60):
      scores = {}
      for ranked in rankings:                      # e.g. [keyword_ids, vector_ids]
          for rank, doc in enumerate(ranked, start=1):
              scores[doc] = scores.get(doc, 0) + 1 / (k + rank)
      return sorted(scores, key=scores.get, reverse=True)
  ```
- **Agent-directed hybrid:** instead of fusion inside one tool, give the agent separate `keyword_search` and `vector_search` tools, let it judge relevance, and require references for every answer. This found the 1:15 AM scene.

### 6.4 Adding memory to agents with MCP
- **Think in architecture, not psychology:** context window (what fits this call), external storage (persists across sessions), state management (scratchpads, plan trackers), retrieval (moves content from storage into context). "Short-term" and "long-term" are loose labels for inside vs outside the per-call limit.
  - *Sensory memory* = multimodal retrieval (CLIP-style image or audio embeddings): same mechanics, less mature.
  - *Short-term / working memory* = the conversation thread or a shared blackboard.
  - *Long-term memory* = semantic facts and concepts, possibly with keyword, relational or graph stores.
- Memories are usually small and updated often, so they're often stored without chunking; pick the store by what you need to remember (facts and stats → keyword/SQL; relationships → graph).
- **Graph memory via MCP:** the memory server stores **entities** (nodes), **relations** (edges) and **observations** (facts on an entity). "Micheal lives in Calgary" → nodes Micheal and Calgary, edge `lives_in`. Fast for "everything connected to X" and multihop questions.
  - Weaknesses: fuzzy questions ("somewhere cold?"), depends on the LLM extracting clean facts, and entity duplication ("Doc" vs "Doc Brown" become two entities).
- **Hybrid memory (graph + semantic, Chroma MCP server)**, driven purely by instructions. Every turn:
  1. Search the semantic store for similar memories.
  2. Pull entities and observations out of what was found.
  3. Look those entities up in the graph.
  4. Update both stores from the user's message.
  5. Answer from the combined memories.
- **Production reality:** the examples are ephemeral. Real memory needs persistent storage, access control, observability, eviction of stale facts and retrieval evaluation; the MCP server is a thin wrapper and the real work is extraction and retrieval logic.
- **Semantic, episodic, procedural:** episodic = events, procedural = steps/processes (both fit relational stores), semantic = meaning. **Semantic augmentation:** for each memory, generate the questions a user might ask to find it and index those too (reverse-engineer the retrieval).
- **Compression and forgetting:** cluster similar memories (e.g., k-means), summarize each cluster into one memory, prune stale items. Helps most with verbose or repetitive sources (prose more than code); memory benefits from periodic compression, knowledge mostly once at load. Multiple compression levels can serve different depths of detail.

---

## 7. Building robust agents with evaluation and feedback

- Evaluation and feedback make robustness **measurable and improvable**; they don't create it. A badly architected agent fails in ways no test suite can fix.

### 7.1 Introducing agent evaluation and feedback
- Internally, evaluation is the **learn** step of sense-plan-act-learn. Externally, add tests, evaluator agents and humans around the agent.
- **Two feedback paths:** straight back into the loop (critic, grounding check) to influence the next action, or into an **evaluation database** for later analysis, regression detection and training signal. A **feedback agent** can watch that database and produce reports, dashboards and alerts.
- **Three forms of evaluation:** deterministic tests (schema, right tool, exact known answer), LLM/agent evaluators (fuzzy natural-language judgments, rubric scoring, pairwise comparison), and humans (edge cases, policy, tone, real-world judgment).
- **Methods to use:**
  - **Red team testing:** do certain terms or patterns break it? Required for anything user-facing.
  - **Benchmark testing:** does it reach known goals, for the whole system and single agents?
  - **Human feedback:** thumbs up/down and comments are the foundation, but noisy: aggregate statistically, detect outliers and coordinated patterns, weight expert vs casual users, review flagged outputs.
  - **Grounding agent:** checks a response against its source (RAG context, tool results, memory, citations).
  - **Evaluation/critic agent:** checks reasoning, goal completion and action output, common in flows and collaboration.
- **Governance for multi-agent systems:**
  - **Agent collusion:** agents reinforcing each other's wrong answers through shared assumptions; a grounding agent on the same model tends to approve the same hallucinations.
  - Mitigations: use a *different model* for evaluators; failing that, a different prompt/persona ("find problems" not "confirm"); human review of flagged outputs plus a random sample of unflagged ones.
  - Also: a clear authority hierarchy for disagreements, logging every agent-to-agent message, escalation rules (human fallback when evaluators disagree or confidence is low), and least authority per agent. A colluding evaluation layer is worse than none because it gives false confidence.

### 7.2 Implementing test-driven agent development (TDAD)
- **Loop:** think (define benchmarks: expected answers and known-wrong answers) → test (expect failure; rerun each test several times) → prompt (smallest fix) → retest everything and refactor.
- "What good looks like" for agents is usually a **rubric**, not a unit test.
- **Test the whole behavior**, not only the final output: tools chosen, reasoning steps, grounding, step count, latency, cost, behavior on failure. A right answer reached through five wrong tool calls is not the same as one reached through two right ones.
- **Minimum change ladder (smallest first):** one word → a clause → a sentence → a new section → add/modify a tool → change model or parameters. Also delete things that no longer earn their place; bloated, self-contradicting prompts come from only ever adding.
- **Repeat runs:** LLMs vary, so run each passing test at least three times (more if output varies a lot). Automate and store runs.
- **When benchmarks conflict** (e.g., "think step by step" vs "answer instantly"):
  - Accept less than 100% (e.g., 90% across hundreds of benchmarks), using failures as wrong-answer examples.
  - Add a specialist agent for the failing subset; this creates a routing problem whose accuracy must be evaluated too.
  - Rebuild the instructions from scratch, focusing on the hardest benchmarks. Prefer refactoring before specializing.
  - Note: "mixture of experts" inside an LLM routes tokens to subnetworks; it is not the same as multiple agents.
- **Worked example (RAG agent over fictional material):**
  1. Persona only plus a string-match evaluator: fails everything, as expected.
  2. Output format and question-decomposition instructions: ~40%. Traces showed the agent accepted empty search results; it needs a **refine and retry query** strategy (synonyms, broader terms, subquestions).
  3. Fix the **tool**, not the prompt: rename it to signal keyword search and say in its docstring to use 1 to 2 word queries: ~60%.
  4. Two "failures" were evaluator bugs ("Photons." vs "photons"). Normalize case, punctuation and whitespace in evaluators; strict equality on language output is too brittle. Back to 5/5.
- **Where instructions belong:** tool guidance in tool names and docstrings, output format in typed output models, and only role and policy in the prompt. Use prompt-level tool guidance only when you can't edit the tool (e.g., a third-party MCP server). Long system prompts are fine when they carry real policy.
- **Agent evaluator:** an evaluation agent with a typed `pass/fail + feedback` output gets a dict of question, answer, expected key term and wrong example, so the RAG agent can answer in full sentences. Scores 80 to 100%, but showed the agent adding facts not in the database, which leads to grounding.

### 7.3 Employing grounding, critic, and evaluation agents
- **Three patterns (comparison in words):**
  - *Grounding agent:* for RAG/retrieval; checks the answer is supported by the context; can send feedback for regeneration or block.
  - *Critic agent:* scores generated content against criteria and forces regeneration until it passes, up to a retry ceiling.
  - *Evaluation with rubrics:* for complex mixed output; feedback can be returned alongside the output so users can judge it.
- **Retry ceiling is a design decision:** on exhaustion, return a safe static fallback (user-facing), raise a loud error (internal pipelines), escalate to a human (high stakes), or return the best attempt with a confidence flag.
- **Grounding agent setup:** pass the retrieved context to both the RAG agent and the grounding agent (e.g., a tool returning the last context). Keep it generic so it's reusable. Output a typed verdict with feedback. Options: send back as critique, block with a static answer, or attach the verdict to the answer; combine (reject three times, then block).
- **Grounding as a guardrail:** run the grounding agent inside an `@output_guardrail`; set `tripwire_triggered` when ungrounded; catch `OutputGuardrailTripwireTriggered` and return a static response or retry with the feedback.
- **Metrics vs rubrics:** structured outputs (labels, extracted fields) → accuracy, precision, recall, F1. Open-ended language → rubrics, LLM-as-judge, humans. Most agents need both; validate any rubric against human judgment or it will be consistently wrong.
- **Building a rubric (8 steps):** purpose → criteria (specific, measurable) → scale (1 to 5 or Excellent to Poor) → descriptions per level → apply → total score (sum or weighted) → consistency between evaluators → review and iterate.
  - Also record scores, and **log everything**, including the evaluators (an evaluator that wrongly passes or fails is a silent error source).
  - Useful behavioral criteria: hallucination rate, reasoning quality, tool-use correctness, error handling, alongside accuracy, grounding, structure, tone and completeness.
- **Rubric critic example:** an image agent uses the SDK's `ImageGenerationTool` with style guidelines; a critic agent with a vision tool scores the image against the style rubric (1 to 5) and passes at ≥ 2; loop until pass or limit. Asking the judge to grade first and then pass/fail is more consistent than a bare pass/fail.
  - **Threshold calibration:** too low ships bad output; too high burns retries or starves the system. Have humans label a sample, set the threshold where rubric and human judgment agree most, and revalidate whenever the rubric, agent or model changes.

### 7.4 Phoenix for evaluation and feedback
- **Arize Phoenix:** open source, local (Docker) or cloud. Traces, token and cost tracking, latency, sessions, metrics, datasets, experiments, evaluators and annotations. Built on OpenTelemetry. Alternatives: Langfuse (closest), LangSmith, W&B Weave, or plain OpenTelemetry with Honeycomb, Datadog or Grafana Tempo.
- **Connect:** run Phoenix (`docker run -p 6006:6006 arizephoenix/phoenix`), clear the SDK's default processors with `set_trace_processors([])`, register the Phoenix tracer provider, and wrap runs in a named `trace(...)`. UI at localhost:6006.
- **Metadata and sessions:** wrap runs in `using_session(...)` and `using_metadata({...})` (keep the agent `trace` inside) so you can filter traces by any field.
- **Experiments (the outer TDAD loop):** select spans → add to a dataset → Run Experiment gives starter code for a task plus evaluator over every example; feed results back into prompts, tools and policies.
- **Annotations:** define labels ("incorrect tool selection", "good response", "needs review"), attach them to spans in the UI or from code. They turn ad hoc judgment into queryable data, can be cross-referenced with latency and cost, and spans flagged as wrong become a **regression test set**.
- **Golden rule:** never promote an agent to production without evaluation and feedback loops: benchmarks, grounding and guardrails, rubric critics, tracing and monitored latency, cost and quality. Benchmark for stability, not just accuracy.

---

## 8. Deploying agents and agentic systems

### 8.1 Strategies for consuming agents
- How an agent is consumed usually decides how it's deployed. **Three patterns:**
  | Pattern | Good for | Watch out for |
  |---|---|---|
  | Embedded in the web app (agent in the browser) | simple, self-contained, real-time quick responses | prompts and keys exposed; poor for long-running or document-heavy RAG agents |
  | Web app + agent service backend | separation of concerns, long-running and RAG agents, still real-time | needs streaming support |
  | Microservice container (API, MCP or A2A) | long-running and RAG agents, self-contained | no front end of its own |
- **Browser-side pitfalls:** any API key in client code is public (dev tools); CORS blocks many LLM and tool endpoints; per-key rate limits break when users share a key. Browser logic is fine for prototypes and internal tools; customer-facing agents belong behind your own authenticated backend.
- **Microservices:** each concern runs as a small service in a container (Docker Desktop, Kubernetes, OpenShift). Agents fit well because they're isolated and self-contained, easy to swap, scale and version.
- **Real-time voice agent in the browser:** the Agents SDK has a JavaScript/Realtime version. The demo asks for the microphone and uses an **ephemeral (short-lived) key**; in production, mint ephemeral keys server-side after user login. A variant connects the voice agent to a remote MCP server with an access token.
- **Vibe-coded examples:** the chapter's deployment code was generated by AI and reviewed. Focus on the architecture; review generated code against your own standards (security, error handling under load, observability, dependencies).
- **Agent behind an API:** wrap the chapter 7 image agent in FastAPI with a POST endpoint (long-running, long input) returning image bytes; run with `uvicorn`.
  ```python
  from fastapi import FastAPI, Response
  app = FastAPI()

  @app.post("/generate")
  async def generate(req: dict):
      image_bytes = await run_image_agent(req["prompt"])
      return Response(content=image_bytes, media_type="image/png")
  ```
- **Voice agent + backend worker:** a browser `RealtimeAgent` has a `generateImageTool` that calls the backend agent, so the user can keep talking while the image is made. Real systems add a queue (Redis, SQS), a GPU worker pool, object storage for results, notifications and memory of in-flight requests ("is my image ready?").

### 8.2 Dockerizing agent systems
- **Picture in words:** a front-end browser agent uses several containerized agents as tools, via API or MCP. Usually one agent per container, but a whole flow can live in one. Run locally in Docker Desktop, at scale on Kubernetes, or as managed container apps on Azure, AWS or GCP.
- **Dockerfile:** ask an LLM to generate it from the app, then review and prune.
  ```dockerfile
  FROM python:3.12-slim
  WORKDIR /app
  COPY requirements.txt .
  RUN pip install --no-cache-dir -r requirements.txt
  COPY . .
  CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
  ```
  `docker build -t image-gen .` then `docker run --name image-gen -p 8000:8000 -e OPENAI_API_KEY=... image-gen` (a named container without `--rm` stays manageable in Docker Desktop).
- **Docker Compose:** one declarative YAML file starts and stops the whole multi-agent stack (e.g., voice web app, image agent, web-search agent). The full example is at github.com/cxbxmxcx/Agents-microservices; run with `docker compose up --build`, open localhost:8000.
- **Tunnels (ngrok, localtunnel):** good for webhooks, debugging and short demos. Anyone with the URL can reach your machine and your agent's auth is the only defense; use real cloud deployment for anything like production. `npx localtunnel --port 8000` (default password is your IP).

### 8.3 Considering advanced deployment strategies
- **Choose a runtime by latency (decision flow in words):** need very low-latency conversation → **edge** (browser/mobile, simple stateless tools, server-minted short-lived secrets); normal request/response → **synchronous API microservice**; long, bursty or retry-heavy jobs → **event-driven worker** on a queue. Start with API, move hot paths to the edge, offload heavy tools to workers.
- **Three "wires":** WebRTC/WebSocket (full-duplex, barge-in speech, token streaming), HTTP + SSE (request/response with streaming; easy to proxy, log and cache; MCP), and a message bus (Redis, NATS, Kafka: decoupled background work, results posted back when ready).
- **Front-door agent topology:** a light user-facing agent routes intents to specialized worker agents, each using whatever wire suits its latency and any internal pattern (flow, orchestrator, collaboration). Keep the front door simple; push complexity into typed, well-scoped workers.
- **State and idempotency:** conversation turns in fast stores (Redis, Postgres); long-term facts in shared semantic indexes. **Idempotent** = same result however often it's called (weather lookup yes, sending email no). Agents retry and replay, so make tools idempotent and cache them by key.
  ```python
  _cache = {}
  def lookup(key: str, fn, *args):
      if key not in _cache:
          _cache[key] = fn(*args)       # same key → same result, safe to replay
      return _cache[key]
  ```
- **Release engineering:** version prompts, tool schemas, tool servers, safety switches and model choices; promote through gates (offline tests → shadow traffic → small canary → full rollout with auto-rollback on SLO breach); record the exact model and tool versions per turn.
- **Observability (UI > gateway > agent > tools > model):**
  - Traces with correlation IDs (`session_id`, `turn_id`, `tool_call_id`).
  - Metrics: *operational* (p50/p95 latency, tool success, tokens per intent, errors, cost per session), *quality* (grounding rate, hallucination rate, evaluator pass rate, user feedback), *product* (task completion, escalation to human, resolution time, the KPI the agent exists for).
  - Structured JSON logs with PII redaction.
- **Reliability:** time budgets enforced by the caller (e.g., 1,500 ms for a quick reply, 15 to 60 s for tools); fallbacks (best-effort answer, smaller model, drop extras); circuit breakers on repeated tool failures; graceful degradation (if TTS is down, continue in text; if images are slow, send a link later). Don't show raw errors to users.
- **Cost control (measure cost per session, per resolved task and per user first; judge cost against value):**
  - *Context trimming:* summarize old turns, drop unneeded tool output and tool descriptions, pass role-specific context, constrain output length. Each can lose information; treat trimming as an evaluation decision.
  - *Caching:* prompt caching (stable content first, dynamic last; usually ≥1,024 tokens and byte-identical; up to 90% off input), response caching for idempotent tools, embedding caching. Typically 30 to 80% savings on hot paths. Cache deterministic, expensive, stable things (exchange rates for minutes, embeddings while text and model don't change); don't cache user-specific, auth-related or freshness-critical data, or whole agent outputs.
  - *Model routing by intent:* riskiest lever, because a wrong route means a wrong answer. Route with a frontier model first; switch to a small routing model only after measuring it stays close to that baseline.
  - Lower token counts also mean lower latency.

### 8.4 Security, safety, and governance in production
- **Threat model = map assets to surfaces.** Assets: provider keys, tool credentials, data read, data written/actions, logs, PII. Surfaces: client (anything there is public), gateway/API (auth, rate limits, validation), agent runtime (prompt injection, jailbreaks), tool servers incl. MCP (credentials, filesystem, code execution, egress), model provider (residency, training use, retention), storage (encryption, access, retention). Then rank risks: prompt injection, token leakage, SSRF via tools, supply chain, exfiltration.
- **Prompt injection** (highest-leverage attack): *direct* from the user, *indirect* from content the agent reads (web page, document, email, tool result, image text). Layered, partial defenses: sanitize input; **treat tool output as data, never instructions** (most important); filter output for exfiltration; human checkpoints on high-stakes actions.
- **Identity and access:** an agent acting for a user gets that user's permissions, never admin. Pass user authorization through to every tool call; RAG respects document permissions. Browser agents get ephemeral secrets minted after login. Log who used what.
- **Secrets:** never in images; inject at runtime (env vars or a secret manager); least privilege; rotate; don't hand secrets to the LLM.
- **Tool safety:** sandbox (seccomp, gVisor, Firecracker, container profiles); restrict filesystem paths and prefer ephemeral storage; deny network egress by default with an allowlist; cap memory, CPU and wall-clock time; don't assume third-party MCP servers follow best practice; use HTTPS with auth.
- **Prompt-level defenses:** instruction hierarchy (refuse instructions found in content), schema-first tools (strict JSON Schema, reject extra fields; wrap free-form tools), small strongly typed output sections, never execute user content (no eval, shell or dynamic import), allowlists over denylists. Safety rules cost tokens, so focus them on front-door and externally connected agents, and never rely on them alone.
- **Policy enforcement outside the prompt** (auditable, not overridable by injection):
  - Content safety filters on requests and responses.
  - Privacy and compliance (GDPR, HIPAA, SOX, residency, consent, deletion).
  - Audit logs (tamper-resistant, long retention).
  - Rate limiting and abuse prevention (also flags stolen credentials).
  - Access control (agents often run with more permissions than any one user).
  - **Human-in-the-loop**, designed properly: trigger on stakes (irreversible, financial, externally visible); show reviewers enough context to avoid rubber-stamping; durable state with async resume, timeouts and escalation; backstops (rate limits, dollar caps, sandboxes, post-hoc audit).
  - A **policy registry** of machine-enforceable rules with logged overrides and reason codes.
- Start content and policy safety early, and contain the agent's randomness "within a well-defined box".

---

## 9. Understanding the agentic loop

- The SPAL loop from chapter 1 is only the innermost layer. Looping *outside* the agent is what enables long-horizon work like deep research and collaborative workflows.

### 9.1 The three agentic loop layers
- **Layer 1, the inner loop (SPAL):** goal → sense current state (including context from earlier iterations) → plan next action → act with tools → evaluate → update state → goal met? exit : loop. It is agentic (not just a `while` loop) because the agent decides how to proceed, which tool, whether a result is good enough and when to stop; the developer sets the goal, tools and boundaries.
- **Core elements of every loop:** the **goal** (what), the **plan** or iteration strategy (how), the **state** (accumulated context/memory), the **tool** (how it acts) and the **decision** or termination condition (when it's done). Getting these right separates convergence from running forever or quitting early.
- **Layer 2, the task loop:** the goal, plan, state and decision are moved *outside* the agent into deterministic code, with the agent itself as the "tool". This extends the horizon from short goals to long ones (deep research) and avoids overflowing the context window; general LLMs aren't built for very long iterations. The plan may live in a sequential-thinking server, the state in memory or a database, and the decision is a check in code.
- **Layer 3, the meta loop:** an *agent* (not code) controls the layer 1/2 processes.
  - **Orchestration subtype:** one delegating agent holds the decide, state and plan elements and uses subagents as tools.
  - **Collaboration subtype:** several deciding agents are part of the loop and may share state and plan.

### 9.2 Layer 2: looping with a deep research agent
- What separates a good loop from a runaway cost generator: state management between iterations, termination conditions, and the tool connections.
- **Components (diagram in words):** long-horizon goal → init `ResearchState` and `ResearchPlan` → connect tools (MCP) → iteration body (one `Runner.run` with state as context) → parse typed output, update state and plan → termination gate → (loop or) synthesis agent → report.
- **State and plan objects** live outside the agent and are shared across iterations. A `to_context()` method serializes only what the agent should see (e.g., the last 5 findings plus open questions) to control context size; summarize older findings as they pile up.
  ```python
  class ResearchState(BaseModel):
      goal: str
      findings: list[str] = []
      follow_up_questions: list[str] = []
      iteration: int = 0
      def to_context(self) -> str:
          return str({"goal": self.goal, "recent_findings": self.findings[-5:],
                      "open_questions": self.follow_up_questions[:3]})
  ```
- **Tools:** e.g., Brave Search over STDIO MCP (needs `BRAVE_API_KEY`); any mix of search, database, file or API servers. Create servers with an `async with` so they always shut down, even on errors (no leftover processes or port clashes).
- **Typed iteration output is non-negotiable:** the controller needs fields like findings, `follow_up_questions`, `goal_satisfied`, confidence and subtopic updates. An empty question list or `goal_satisfied` signals the end. Don't describe the format in the instructions; the SDK injects it from `output_type`. Tell the agent in its instructions that it runs inside a loop.
- **Layered termination gate:**
  1. *Hard iteration limit* (always).
  2. *Budget limit* on tokens or cost.
  3. *Goal satisfaction* (ideal, but a biased self-assessment; consider a separate goal agent).
  4. *Quality threshold* from an evaluator.
  5. *Stagnation detection:* embed consecutive iteration summaries and compare by cosine similarity; if overlap is above ~85% twice in a row, stop and return what you have.
  - A failing agent is easy to catch (errors, empty results); a stagnating one produces plausible but repetitive output. Never deploy a loop without both an iteration cap and a cost ceiling.
- **Exploration order:** pop follow-up questions from the front and append new ones at the back = breadth-first; pop from the back = depth-first. Effectively a tree-of-thought search; tune to the use case.
- **Separate synthesis agent:** after the loop, give *all* findings (it runs once, so context pressure is lower) plus the final status (goal met or stopped early, so it can caveat) to a synthesis agent that writes the report. Don't let the research agent write the report on its last pass: it would start optimizing for structure during exploration.
- **When to use a loop:** iterative discovery, progressive refinement, batch processing, conditional branching (diagnostics, troubleshooting), multisource aggregation where sources are found along the way. Not for single-pass tasks (classification, simple QA, format conversion).
- **Repetitive task loop:** a well-defined queue (invoices, documents, endpoints, record migrations); one item per iteration; track completed, failed and pending; retry transient failures and feed the previous error back to the agent; no external plan needed. Independent items can run in parallel with `asyncio.gather` (watch rate limits). Adaptive budgets: the agent can estimate and request iterations within a hard developer ceiling.

### 9.3 Layer 3: multi-agent orchestration loops
- An LLM orchestrator holds the global plan and state, delegates subtasks to worker agents (research, analysis) as tools or handoffs, judges whether their output is adequate, and decides to loop again or finish. Typed models for the plan and each decision (e.g., target worker, task, done?).
- **Strength:** separates strategy (what next, replan?) from tactics (searching, analyzing); the orchestrator never calls a search tool itself and can **replan mid-loop** when findings show the decomposition was incomplete.
- **Cost:** every orchestrator decision is an extra LLM call (15 iterations = 15 extra calls). If the decomposition is known up front, a layer 2 loop with hardcoded dispatch is cheaper and faster; use orchestration when the decomposition is uncertain or must evolve.

### 9.4 Building collaborative agentic loops
- **Peers instead of a hierarchy:** agents share one state object and take turns contributing, critiquing and refining; a lightweight **turn manager** picks the next agent (usually round-robin, or driven by state); the agents decide together when the goal is met (consensus).
- **Typical triad:** researcher (generates findings) → critic (challenges and verifies, catches unsupported claims) → synthesizer (resolves contradictions into a narrative). Each sees the full shared state. Advanced versions let agents choose the next agent, or run their own layer 2 loop before handing to a critic.
- **Orchestration vs collaboration:** independent subtasks for specialists (pipelines, parallel search, batch transforms) → orchestration. Interdependent subtasks that benefit from multiple perspectives and adversarial review (research synthesis, document review, strategy) → collaboration. If unsure, start with orchestration (easier to debug).

---

## 10. Exploring the cognitive agent that thinks, monitors, and adapts

- Stacking reasoning patterns makes an agent more complicated, not smarter: a "toolbox of dull instruments with no craftsman". This chapter builds the craftsman: architecture that decides which primitive to use, monitors whether it's working and adapts.

### 10.1 Cognition and metacognition as engineering concepts
- **Five failure modes of capable-but-not-cognitive agents** (run 10 diverse queries and look for them in the logs):
  | Failure | What happens | Missing capability | Fix |
  |---|---|---|---|
  | Confident wrong answer | treats a table-of-contents or metadata hit as the answer | evidence evaluation | evaluation module |
  | Broken record | retries the same failed query three times | stagnation awareness | attention module |
  | Rigid plan | follows the standard fix though the user says it didn't work | model updating | planning module in replanning mode |
  | Overcommitted guess | invents an answer where it has no data | knowledge boundary detection | confidence gate |
  | Shallow composition | can do lookup A and B but not combine them | compositional reasoning | perception + planning modules |
- **Reasoning vs thinking:** CoT and ReAct improve answers to well-defined problems; cognition figures out what the problem is; metacognition knows whether it has. Static reasoning commits to one pattern chosen at design time with no feedback; a cognitive architecture selects, composes and monitors patterns, with a feedback loop from evaluation back to attention.
- **Cognition = quality of the agent's internal model of the task.** Four capabilities:
  | Capability | Present | Absent | Primitives |
  |---|---|---|---|
  | Task decomposition | invents subtask sequences for novel problems | treats complex queries as flat lookups | CoT, planning |
  | Dependency reasoning | orders steps correctly, parallelizes what it can | arbitrary order | ToT, sequential thinking |
  | Compositional tool use | chains tools in new ways | one query → one tool call | ReAct |
  | Model updating | revises the plan when evidence contradicts it | sticks to the first plan | Reflexion, replanning |
- **Metacognition = thinking about its own thinking.** Three parts:
  - *Confidence calibration:* expressed confidence correlates with correctness. Internal signals (token probabilities/entropy, retrieval scores, evidence consistency) predict correctness better than the model *saying* it's confident (the implicit-explicit confidence gap).
  - *Stagnation detection:* notices after about two iterations that findings aren't changing and pivots.
  - *Knowledge boundary awareness:* behaves differently outside its knowledge; benchmarks show models answer confidently even when the right option is missing.
- **Three theoretical foundations → components:**
  - *Minsky, society of mind:* intelligence emerges from many simple specialized parts → separate modules for understanding, planning, executing, evaluating (tighter than message-passing multi-agent systems: they share state).
  - *Baars, global workspace:* specialist processes backstage, one stage broadcasts the most important signal → a shared **cognitive workspace** all modules read and write.
  - *Kahneman, system 1 / system 2:* fast automatic vs slow deliberate thinking → an **attention** router that matches processing depth to complexity (also saves tokens and latency).

### 10.2 Mapping the mind into a cognitive agent architecture
- **Architecture (diagram in words):** the cognitive workspace in the center; around it perception, planning, execution, evaluation and attention modules; a memory module beside it connected to the MCP memory server; the chapter 9 agentic loop wraps everything.
- **Cognitive workspace:** a Pydantic model, richer than a research state because it models the agent's own reasoning. Six kinds of state: task representation, active hypotheses, intermediate results (findings), confidence state, execution history (incl. failed approaches), attention signals. The key field is **`active_signal`** (e.g., NONE, CONTRADICTION, STAGNATION, LOW_CONFIDENCE, KNOWLEDGE_GAP, TASK_COMPLETE): any module can raise one, and attention decides what to do.
  ```python
  class Workspace(BaseModel):
      task_type: TaskType | None = None        # e.g. SIMPLE, MULTI_STEP, CONTRADICTORY
      complexity: float = 0.0
      strategy: StrategyType | None = None     # e.g. DIRECT, DECOMPOSE, HYPOTHESIS_TEST
      findings: list[Finding] = []
      confidence: float = 0.5
      failed_approaches: list[str] = []
      active_signal: AttentionSignal = AttentionSignal.NONE
  ```
- **Perception module:** triage of the raw query: classify the task type, extract entities, note ambiguities and contradictions, estimate complexity. Below ~0.3 → system 1 fast path (skip planning and evaluation); above ~0.7 → full cognitive cycle.
- **Planning module:** chooses a strategy from task type and complexity (decision tree in words: simple → direct; multistep → decompose; contradictions flagged → **hypothesis test**), checks memory hits first and folds past experience into the plan; outputs a `PlanOutput`.
- **Execution module:** the simplest; runs the current step with MCP or function tools (e.g., filesystem server) and wraps each result as a **Finding** with content, source, relevance score and quality note, so evaluation can judge it.
- **Evaluation module:** the metacognitive core; after each step asks: is it working, is evidence consistent, are we progressing, continue or change course? Catches the confident wrong answer (evidence quality), the broken record (stagnation) and the rigid plan (contradictions), all before the user sees anything. Unlike Reflexion (post-hoc correction), it monitors in real time.
- **Attention module:** what makes this an architecture rather than a pipeline. Default cycle perceive → plan → execute → evaluate, but it reroutes on signals (contradiction → replan; stagnation → meta-plan; knowledge gap → memory). **Fast path:** low complexity plus a strong memory hit → answer straight from experience. Thresholds are static "cognitive personality" settings; keep them fixed until you know the system.
- **Memory module:** wraps the official `@modelcontextprotocol/server-memory` (local knowledge graph in a JSON file: entities, active-voice relations, observations). Problem types become entities, strategies that worked become observations, relations link related problems. Three behaviors: **proactive retrieval** before planning, **experience recording** after evaluation, **relation building** when a strategy works across problem types.
  - *Graph, not vectors:* vector stores find what looks similar; graphs find what is structurally related ("timeout errors under load" ↔ "connection pool exhaustion"). Swap in mcp-mem0 or mcp-memory-service for semantic search without changing the architecture.

### 10.3 Building and running the cognitive agent
- **Cognitive loop:** the outer layer 2 loop handles iteration, convergence and exit ("keep going or stop"); the inner cognitive cycle handles what to do next within an iteration, possibly several times (plan, execute, evaluate, replan, re-execute) until a step finishes without raising a signal. Attention sits at the boundary.
- **Complete agent:** two MCP servers (memory + filesystem), workspace initialized, loop run on a query; inspect traces afterwards.
- **Walkthrough:** "deployment pipeline fails intermittently under high traffic; raising timeouts didn't help."
  1. Perception: CONTRADICTORY, complexity 0.75, entities extracted.
  2. Memory: finds `connection_pool_exhaustion` ("looked like timeouts, fixed by raising max_connections").
  3. Planning: HYPOTHESIS_TEST with three hypotheses (pool exhaustion, health-check races, resource contention).
  4. Execute/evaluate hypothesis 1: official docs, relevance 0.8, confidence 0.5 → 0.65.
  5. Hypothesis 2: community blog, relevance 0.5, +0.05.
  6. Synthesis: acknowledges the timeout fix was tried, ranks pool exhaustion first, gives diagnostics per hypothesis.
  7. Memory records a new entity and a `shares_strategy_with` relation, so next time starts with higher confidence.
- **Confidence-gated execution:** a structural check of workspace confidence before presenting anything; below threshold, the answer is withheld or framed as uncertain.
- **Stagnation detection and pivoting:** if the last two steps' findings overlap heavily or confidence flatlines, route to META_PLAN with "previous approach failed" and the `failed_approaches` list so the planner won't repeat it.
- **Knowledge boundary awareness:** outside tool and memory coverage, switch to graceful degradation. Users tolerate "I don't know"; they don't tolerate confident wrong answers, so metacognition is the most valuable production feature.
- **Emergent behaviors (not programmed in any one module):**
  - *Curiosity:* low confidence + no memory → KNOWLEDGE_GAP → broader memory search → exploratory subgoals.
  - *Adaptive persistence:* failure + stagnation → new approach that avoids the failed one; recorded so future sessions avoid it too.
  - *Selective depth:* simple queries take the fast path, reported 3 to 5 times faster and cheaper with no measurable quality loss.
  - *Graceful degradation:* when resources run out, present partial results with uncertain claims marked and next steps suggested; record the boundary for earlier warnings next time.

### 10.4 Measuring cognitive capability and looking ahead
- **Diagnostic suite (one test per failure mode):** TOC-page retrieval (flags low-quality evidence?), no good search results (pivots within 3 iterations?), contradict the premise mid-conversation (replans?), uncovered topic (signals uncertainty within 2 iterations?), question needing two tool calls plus a join (decomposes and combines?). Fail more than two → the architecture will help; pass all five → individual reasoning patterns may be enough.
- **Production metrics:** cognitive efficiency (steps vs optimal for the task type), metacognitive calibration (confidence vs accuracy should be a diagonal), adaptation rate (iterations from stagnation to a successful pivot), knowledge boundary accuracy (false "unsure" on easy questions vs confident hallucinations).
- **Before/after:** compare a plain ReAct agent with the cognitive agent on the same queries (correctness, calibration, degradation rate, tokens), and the cognitive agent with an empty graph vs after 20 tasks to show compounding returns from experience.
- **Toward general agents:** the architecture is domain-agnostic; change perception's task types, execution's MCP servers and planning's strategies to move domains. Generalization is **architectural, not parametric**: separate, independently improvable modules for reasoning, monitoring, memory and adaptation (the direction ARC-AGI-2 tests).

---

## 11. Tips for building agentic systems

### 11.1 Field-tested tips organized by the five agentic layers
- **Persona (the core layer): treat it as an API contract, not prose.**
  - Crisp role and boundaries: what it does and doesn't do. Repeat critical rules at the top *and* bottom (counters recency and drift). Give an explicit "I don't know" way out.
  - Narrow scope: single-responsibility agents beat do-everything bots and are easier to test and cost-optimize.
  - Structured output (Pydantic/dataclass JSON) whenever code or other agents consume it: fewer parsing bugs, fewer tokens.
  - **Dynamic instructions:** inject runtime facts (date, org, user) through a function instead of hardcoding, but only relevant ones; over-injection bloats and confuses.
  ```python
  def instructions(ctx, agent) -> str:
      return (f"You are the billing assistant for {ctx.context.org}. Today is {date.today()}.\n"
              "Only answer billing questions. If you don't know, say so.")
  agent = Agent(name="billing.assistant.v1", instructions=instructions, output_type=Answer)
  ```
- **Tools (the agent's hands and senses):**
  - Single responsibility, clear names, crisp docstrings, typed parameters; the model learns to use tools from these.
  - Prefer function tools for your own code and APIs (schemas generated from type hints and docstrings; easy to test).
  - Control when tools run: `tool_choice` to force or forbid a tool on a turn, stop after the first tool call when one result is enough, parallel calls when independent; also say in the prompt when to use tools.
  - Use prebuilt or hosted tools (code, web, file search) and hardened MCP servers, after due diligence.
  - Plan for failure: timeouts, retries, friendly fallbacks, and errors the agent can understand and act on.
  - **Tool bloat:** every tool's description rides on every call; watch how many tools an MCP server exposes and keep the set focused on the role.
- **Reasoning and planning (multistep work needs a plan, a loop and stop conditions):**
  - ReAct or CoT instructions for nontrivial tasks.
  - Plan-then-execute for big goals: draft a checklist and record it (e.g., sequential thinking server).
  - Cap iterations and fail safely with a helpful message (signal `needs_followup` when limits are hit).
  - A quick self-review pass before finalizing.
  - For simple one-shot tasks, turn reasoning down or off. Don't assume a reasoning model will do the right thing unsupervised.
- **Knowledge and memory (always start with retrieval):**
  - RAG as a first-class tool over a knowledge base (vector store plus metadata filters) instead of stuffing documents into prompts.
  - Session threads for short-term context; user facts and preferences persisted in a vector/DB store and retrieved selectively; prune aggressively.
  - At scale: ANN indexes (HNSW, IVF), shard by domain, filter by metadata (product, version, date).
  - Hybrid search (semantic + keyword + hierarchical/graph).
  - Choose embeddings deliberately (quality vs dimensions vs cost; domain-specific or multilingual variants; dimension size drives storage).
  - Semantically coherent chunks; ground answers in retrieved context and say "don't know" when it's missing.
  - Keep data fresh and partitioned by role, type and tenant; plan for partitioning even if one index seems enough today.
- **Evaluation and feedback ("you don't improve what you don't measure"):**
  - Trace everything (prompts, tool calls, tokens, latency, outcomes) via SDK tracing or Phoenix, wired to your observability stack.
  - Automate evals: curated test sets plus LLM-as-judge on every prompt or model change.
  - Human-in-the-loop feedback, reviewed and acted on.
  - Guardrails and moderation at inputs, outputs and around high-risk tools; validate schemas; critic and guardrail agents.
  - AIOps: measure → observe → iterate, including downstream systems (databases, indexes).
  - **Picture in words:** agent deployment with an **eval and safety gate** in the middle that checks all output, backed by secondary critic/guardrail agents and a tracing/eval store. Minimum to start: logging, tests and simple guardrails.

### 11.2 Tips for building a customer support agent
- **Layer mapping:** persona = support role; tools = lookup APIs and escalation; reasoning = triage logic and HITL escalation; knowledge = RAG over manuals; evaluation = logs and HITL.
- **Tips:**
  - Narrow the charter: start with a few intents (orders, returns, status) and grow.
  - Ground every answer: RAG over manuals, policies and release notes, "use only the provided context", plus a grounding agent.
  - HITL as a feature: an `escalate_to_human` tool for complex or angry cases and large refunds; let customers rate the help.
  - Verify identity before exposing account data; the agent gets the user's role and tools only.
  - Resilience: retries, fallback models/tools, timeouts, friendly failure messages.
  - Cache popular answers ("refund policy") and throttle external APIs, without caching everything.
  - Per-conversation traces of searches and cited sources for audit.
- **Six-agent support system (flow in words):** user question → **triage** agent (resolve or hand to a human) → **retrieval** agent (finds information, drafts the answer) → **grounding** agent (checks grounding; decides if an action is needed and calls a scoped business API) → **guardrail** agent (validates the API result) → **answer** agent (composes the reply) → user thumbs up/down. For triage agents, design around the handoff choices and make the criteria for each path explicit.

### 11.3 Tips for building a RAG agent system
- RAG is usually the backbone inside bigger systems rather than facing users alone: "retrieval is the engine; agentic control adds routing, critique and tooling".
- **Tips:**
  - Use agents only when needed; if a one-shot RAG call works, skip the orchestrator. Add agents for routing (branched retrieval), diagnostics or actions.
  - Modular agents: triage/router → retriever → answerer, optionally a critic for corrective retrieval (**CRAG**).
  - Optimize retrieval: ANN indexes, metadata filters, domain-tuned embeddings, reranking, hybrid options.
  - Grounding discipline: "use only context", citations or source excerpts, a specialized grounding agent.
  - Observability: log retrieval recall, answer accuracy and the cases where it should have said "I don't know". A confident false answer is worse than "I don't know".
- **Expanded RAG system (in words):** multiple context sources and search types → grounding agent → **context-ranking** agent judges whether the documents answer the question → if not, a **refinement** agent rewrites the query and searches again, with a loop counter to stop.

### 11.4 Tips for building a deep research agent system
- Providers' built-in deep research covers the web; build your own when it must search internal knowledge bases, databases and document stores, and only when simpler systems can't do the job.
- **Tips:**
  - **Two-tier orchestration:** a research planner (the brain) delegates to stateless, tool-like workers (web searcher, extractor, analyst, summarizer) with no long memory.
  - Tool policy: force the planner to use retrieval/web tools for facts; forbid unsourced claims.
  - Self-critique and fact checks before finalizing (coverage, contradictions, missing perspectives).
  - Streaming UX: show partial findings and the evolving outline (or simple status messages) to cut perceived latency and allow checkpoint approvals.
  - Caching and budgets: cache repeated queries (clear regularly to avoid stale results), per-run token budgets with alerts, throttle web/API calls.
- **Tool or agent?** If a capability has to make decisions, it's an agent that uses tools; otherwise keep it a plain tool.
- **Flow in words:** planner ⇄ workers (search, extract, analyze) → planner → **critic** (enough to answer?) → if not, back to the planner for more context; if yes → **report writer**, which cites all the references found (which also grounds the report).

---

## Appendixes

### A. Setting up the sample code repository
- Clone the book's repository (github.com/cxbxmxcx/AI-Agent-Workflows), create a Python 3.11+ virtual environment, install the pinned `requirements.txt`, and copy `.env.example` to `.env` with your OpenAI API key (plus keys such as `BRAVE_API_KEY` for the search examples). Run one sample agent to check the setup.
- Two ways to run: the VS Code debugger configurations, or a manual `pip install` and command-line runs.

### B. Node.js setup for local MCP servers
- Many reference MCP servers are Node.js packages launched with `npx` (filesystem, sequential thinking, memory, Brave Search), and Claude Desktop needs Node for them too; install Node.js (npm and npx come with it) and confirm they're on the PATH. Also used for `localtunnel` in chapter 8.
