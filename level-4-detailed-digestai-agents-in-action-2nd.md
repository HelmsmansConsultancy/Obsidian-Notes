# AI Agents in Action, Second Edition: Level 4 extract (detailed digest)

*Micheal Lanham, Manning, 2026. Personal study notes, based on a full read of the book and written in my own words. Each section walks through the book's examples and reasoning. Code is condensed and paraphrased rather than copied from the book's listings. Exercises sections are left out. Each chapter ends with space for my own notes and questions.*

**Stack and running examples:** almost all code uses the **OpenAI Agents SDK** for Python (`Agent`, `Runner`, `function_tool`, guardrails, handoffs, tracing) and the **Model Context Protocol** (FastMCP servers, `MCPServerStdio`/`MCPServerSse` clients). Recurring examples: a research-planning agent that grows into a deep research system, a "time travel" puzzle used to test reasoning, a RAG agent over the original *Back to the Future* script, an image-generation agent with a style critic, and a troubleshooting "cognitive agent". Code is in github.com/cxbxmxcx/AI-Agent-Workflows.

---

## 1. The rise of AI agents

**Framing.** Chatbots answer; we want systems that *do* things: book the flight rather than list flights, update the tracker rather than describe the changes. That is what agents add. The book aims to take you "from prompt tinkerer to agent architect" with small, readable examples rather than long production code. It touches on production concerns (security, compliance, observability) but is explicitly not an operations manual.

### 1.1 Defining agents and agentic thinking
- **Agent, in general:** something that perceives its environment, decides what to do and acts toward a goal. In reinforcement learning it's a learner interacting with an environment; elsewhere it loosely means software that works on your behalf. The common core is perceive → decide → act.
- **Agentic:** a system that actually exhibits agency (perceiving, deciding and acting with some autonomy toward a goal), not one that merely resembles an agent. Philosophers want intention or adaptability too; for engineering, the practical definition is enough.
- **Assistant vs agent:** a generative assistant responds and stops. An agent works over multiple steps and chooses the next one from what it observes. Autonomy and persistence are what move a system from reactive to active. Features like providers' "Deep Research" blur the line, so it's worth knowing the underlying patterns.
- **Long history:** rule-based systems, symbolic reasoning, belief-desire-intention (BDI) architectures, RL agents and neuro-symbolic systems all offer patterns. LLMs mainly widen the scope of what one agent can reason about.

#### 1.1.1 Agent, assistant and LLM patterns
- **Evolution:** early ChatGPT/Claude = type a prompt, get text. Next step: the LLM calls a tool (image generation, web search). With image tools, the LLM acts as a **proxy**: it rewrites your request into a better prompt for the tool.
- **The book's line (autonomy):** an *assistant* can use tools for you but needs approval per step and can't plan and complete several tasks alone. An *agent* reasons, plans and executes tasks (emails, presentations, flights, research) on its own.
- **It's a spectrum:** production agents use graduated human-in-the-loop. Low-risk steps run autonomously, medium-risk may need confirmation, and high-stakes actions (send email, buy, delete) are gated regardless of autonomy. "Autonomous" in this book means able to plan and execute multistep work, not "should run unsupervised everywhere".
- **Four interaction patterns (table):**
  | Pattern | Approval | Autonomy | Use cases | Examples |
  |---|---|---|---|---|
  | Direct LLM chat | none (no tools) | none | Q&A, drafting, brainstorming | original ChatGPT (2022), early Claude |
  | Tool-augmented LLM | implicit, one tool per prompt | low | image generation, web search, lookups | ChatGPT with DALL·E, Gemini with Search |
  | Assistant | per task/action | medium | pair programming, cited research, document editing | GitHub Copilot Chat, Cursor, Claude in Excel |
  | Agent | goal-level, risky actions gated | high | multistep research, repo-wide refactors, browser automation | Claude Code, OpenAI Operator, Devin |
- **Assistant vs agent, side by side (figure in words):** the assistant answers a weather question with one tool call after asking permission. The agent is given a goal ("show my five most important emails"), and picks and chains email and notification tools itself.
- In an assistant, the LLM knows its tools, pauses for approval, runs the tool and rephrases the result. An agent interprets the goal, plans, identifies decision points, executes and decides, maybe checking in at milestones. Agency is powerful but must be kept from doing unknown things.

#### 1.1.2 Thinking like agents: sense-plan-act-learn
- **Agency** = the ability to make decisions and use tools to complete a goal, which requires the LLM to reason through the tasks.
- **Goals → tasks → tools (table):** create an image → one image tool; travel to Calgary (YYC) → search flights, book flights, book hotel, book transport; buy a computer → search, compare features and prices, order. Tools can be task-specific (image) or general (web search). Feeding one tool's output into the next is **tool chaining**.
- **SPAL cycle:** sense (input and context) → plan (LLM reasoning) → act (tool execution) → learn (evaluate output, update memory) → done? return : loop. It echoes OODA (observe-orient-decide-act), BDI and robotics sense-plan-act.
- In practice: the agent gets tools; on a goal it loads its instructions, makes an internal plan (which tools, how, what to chain), observes results and decides whether the goal is complete.
- **Built-in reasoning:** with older models (GPT-4) you had to prompt for step-by-step planning. Most frontier models now have a reasoning/thinking mode, but quality varies: small, old or out-of-distribution models skip steps. Built-in reasoning reduces but does not remove the need for reasoning patterns, especially for long tasks or non-frontier models.

#### 1.1.3 Agents act with tools
- OpenAI's ChatGPT established the tool-use pattern: the model must be told a tool's inputs and how to handle its outputs. Tools are extended functions ("tool functions") wrapping APIs, databases, apps or other resources; frameworks register them with a decorator or config entry.
- **Tool failures are normal control flow:** timeouts, unexpected schemas, rate limits, outages, malformed arguments. A good agent surfaces the error to the model, which decides to retry, fall back, ask the user or abandon, with a cap on retries to avoid runaway loops. This separates a demo from a production system.
- **The plumbing problem:** an agent that reads your calendar, posts to Slack, queries Postgres and creates Jira tickets needs four wrappers, four sets of API changes and duplicated auth, retry and schema code; across a team, most effort goes into plumbing. Protocols like MCP move this to shared, discoverable external tool servers.

### 1.2 Introducing the Model Context Protocol
- **MCP:** open standard from Anthropic (November 2024), built on **JSON-RPC 2.0** (a lightweight RPC message format), so calls look the same whatever language a server uses. What made it stick: a simple protocol that can wrap any codebase into a compact server.
- **Flow (figure in words):** run and register a server → on a task, the agent calls `list_tools` → chooses, executes, learns, revises → collects results. If no prebuilt server exists, someone builds one, but once per integration rather than once per agent, and it can be shared.
- **Problems it solves ("USB-C for LLMs and agents"):**
  - *Inconsistent tool access:* providers differ from OpenAI's tool JSON; MCP abstracts it.
  - *Unreliable data responses:* standardized response formats cut data errors.
  - *Fragmented integrations:* tool code no longer mixed into each agent's codebase.
  - *Code extensibility:* tools in any language.
  - *Implementation abstraction:* thousands of open-source servers exist.
  - *Easy to build:* SDKs in many languages.
  - *Security and trust:* a server is a privileged surface the agent can call by itself. MCP supports transport-level auth and is meant to be deployed with sandboxing, scoped credentials and human approval for high-stakes actions. Vet sources, pin versions, least privilege.

### 1.3 The five functional layers of an agent
- Adding capability = adding layers: **persona**, **tools and actions**, **reasoning and planning**, **knowledge and memory**, **evaluation and feedback**. They organize the first half of the book. Not every agent needs all of them, but the first three are essential for almost all.
- The layers are **not a call order**: reasoning consults the persona, planning calls tools, tool results feed reasoning and the persona shapes how results are communicated, all continuously within the loop.

#### 1.3.1 Persona
- The base description and role, usually the system prompt: background or role (coder, writer), expertise level, communication style, domain focus and constraints.
- Created by hand, by one LLM drafting or refining it for another, or by data-driven methods; research has even used **evolutionary algorithms** to mutate and select personas by performance. Later chapters compare human- and AI-written personas and use prompt engineering, reasoning, rubrics and grounding to sharpen them.

#### 1.3.2 Tools and actions
- Help complete tasks and support the higher layers. Categories: **task completion** (acts on the world), **context retrieval** (read-only: search, vector query, read a file, GET an API, no state change), **reasoning and planning**, **knowledge and memory** (read/write the agent's own stores), **feedback and evaluation**. Tool use can be driven by planning, memory recall and evaluation.

#### 1.3.3 Reasoning and planning
- Frontier models often reason well alone; for demanding agents you want control over *what* is considered, in *what order*, with *which guardrails*.
- **Rule of thumb:**
  - Native reasoning suffices: short horizon (1 to 3 steps), few tools, cheap reversible errors, frontier model in its strong domain.
  - Add structured reasoning: long or branching tasks, many tools to choose among, expensive/irreversible actions (email, money, production data), unfamiliar domain, need for auditable/reproducible traces, or small/old models.
  - Always add it for safety-critical or regulated work: built-in reasoning is opaque and varies run to run; structured patterns can be inspected, tested and constrained.
- **Single-path** (commit to one plan, never revisit; cheap but fragile) vs **multipath** (explore several strategies, evaluate, pick the best, maybe store good paths for reuse; tree-of-thought; better plans at more cost).
- **External planners:** orchestration code, a workflow engine or a planning agent decide the sequence and hand the executing agent one step at a time.

#### 1.3.4 Knowledge and memory
- Purpose: put the most pertinent information into context while limiting tokens. Structures can be **unified** (one form) or **hybrid** (several retrieval forms): PDFs, relational/document/graph DBs, keyword indexes, dense embeddings, even simple lists.
- **Conversational memory** is most common: what the user and agent said and which tools were called. **Short-term** = recent turns in the context window; **long-term** = persisted across sessions and retrieved selectively (preferences, past decisions, ongoing projects).
- **Context window management** is one of the most consequential design decisions: how much history before summarizing or evicting, how much tool output to feed back vs filter or chunk, how retrieval results are ranked and trimmed, how agents share state. Bigger windows cost more, run slower and can degrade reasoning, so deciding what *not* to include is part of memory design.
- **Knowledge vs memory:** knowledge = static external material (documents, manuals, KB articles, schemas, repositories), same for all users, updated when the source changes, usually in vector stores, search indexes or graphs optimized for breadth and recall. Memory = dynamic, experiential (conversation, preferences, past sessions, the agent's own observations), updated continuously, scoped to a user/tenant/session, usually in session stores, key-value caches or per-user DBs optimized for recency.
- Both are surfaced with **RAG**: retrieve at decision time and augment the context. RAG began as static knowledge retrieval but the same retrieve-then-generate pattern now underpins memory and hybrid stacks.

#### 1.3.5 Evaluation and feedback
- External mechanisms that make responses more robust and accurate: e.g., **LLM-as-judge** scoring output against a rubric before it reaches the user. Internally it is the *learn* phase: assess an action's result and decide to continue or change the plan.
- Forms: tools the agent can call, other agents used as tools or handoffs, input/output guardrails, or a dedicated critic/evaluator in an **actor-critic** arrangement (actor proposes, critic scores or revises before committing). Some multi-agent workflows build evaluation in.

### 1.4 Advancing to multi-agent systems
- **Why multiple agents:**
  - *Specialization:* one agent with every tool and instruction does worse than focused agents (triage, billing and technical support instead of one support agent).
  - *Parallelism:* research ten companies or review twenty PRs concurrently.
  - *Context management:* each agent holds only its slice, so bigger problems fit.
  - *Inherently multi-agent problems:* social simulations, markets and negotiation, red vs blue teams, independent actors with distinct goals.
- **1.4.1 Agent flow (assembly line):** specialized workers in sequence, each with its own tools. Three ways to coordinate: *threaded* (one shared conversation: full context but grows and distracts downstream agents), *blackboard* (structured workspace with named keys: organized and selectively readable, schema agreed up front), *chained* (pass only output: simplest, discards what the next agent doesn't explicitly need). More context isn't always better; chained is the default until agents demonstrably need upstream detail. Best for well-defined multistep tasks with fixed roles, and a natural upgrade for a single agent that struggles with a chain of work.
- **1.4.2 Orchestration (hub-and-spoke):** for an overloaded agent or multiple goals; often interactive, assistant-like. A primary agent plans and delegates to specialized workers as if they were tools; workers may plan internally. Pros: all I/O through one agent; easy to convert a tool-using agent into an orchestrator of worker agents. Cons: workers are restricted and can't give feedback or collaborate except through delegation (observer/critic variants still only talk via delegation).
- **1.4.3 Collaboration (teams):** early multi-agent work used role-based teams. Agents talk to each other or to set counterparts, each with role tools *and* a team function (a QA agent validates code against requirements and critiques structure; a product agent writes requirements and checks they're met). Can solve very complex problems over time and is easy to picture, but is chatty, repetitive, inefficient and costly. Has been shown to generate new ideas; advanced versions use evolutionary algorithms.
- **Cost is a first-class concern:** every pattern trades latency, tokens and complexity for capability; choose the cheapest that meets the requirement. Patterns can be mixed. The book uses the OpenAI Agents SDK, which handles flows and orchestration well.

### 1.5 Next steps
- Road map: the five layers drive every agent built in the book, each with its own chapter and runnable code. MCP and multi-agent coordination come early because they're now expected beyond toy demos. Then distributed/real-world systems (message flow, state across processes, failure handling), the agentic loop for long-horizon work (deep research), metacognitive agents that monitor and correct their own reasoning, and finally real systems (help desk, deep research, RAG) read as configurations of layers, loops and coordination strategies.

### 1.6 Summary in brief
- An agent is an LLM given agency: it works toward a goal through a sense, plan, act, learn loop, choosing and using tools along the way.
- Direct chat, request-rewriting assistants, tool-using assistants with approval, and autonomous agents are four distinct levels of agency.
- MCP gives agents one standard way to discover and call tools.
- Five layers structure every agent: persona, tools and actions, reasoning and planning, knowledge and memory, evaluation and feedback.
- Multi-agent systems come as flows, orchestrations or collaborating teams, from simplest to most powerful and costly.

### My notes and questions
- 

---

## 2. Core components: Large language models, prompting, and agents

**Framing.** Assemble the agent's core: the LLM as the brain, prompting as the way to steer it, and the OpenAI Agents SDK to run it. The running example is a **research planning agent**, the first step of the book's deep research workflow, which grows from a bare prompt to a typed, traced, tool-using agent.

### 2.1 Understanding large language models
#### 2.1.1 Probabilistic token machines
- Text → **tokenization** (word pieces mapped to vocabulary indices) → model outputs a **probability distribution over the whole vocabulary** → a separate **sampling** step picks one token → repeat until an end-of-stream (EOS) token.
- The split matters: for a given input the distribution is the same; the decoding strategy (greedy, top-k, nucleus) decides which token comes out.
- **Training (figure in words):** feed billions of documents, predict the next token, measure the loss (difference between predicted and expected token probabilities), adjust weights by **backpropagation**, billions of times.
- **Alignment** afterwards (e.g., RLHF) teaches instruction following, helpfulness and harmlessness. It does **not** add knowledge or improve reasoning; reasoning gains come from things like chain-of-thought fine-tuning and process reward models.
- Fast streaming gives an illusion of intelligence, but there's no lookup table: capability lives in billions of attention and feed-forward (MLP) weights, and each forward pass recomputes the prediction from scratch.
- Practical takeaway: think in terms of tokens and token prediction when writing prompts and instructions.

#### 2.1.2 What is a token?
- Words and word parts converted to vocabulary indices. Plain text usually splits at spaces, long words into stems; JSON splits on every brace, quote and key.
- Example (figure): the same data was **13 tokens as JSON vs 6 as plain text**. JSON is fine (modern models handle it well) but costs tokens.
- Providers bill input and output separately; output typically costs 2 to 5 times more, and a single agent run can move millions of tokens.
- Measure with `tiktoken`; the Agents SDK reports input/output tokens per call. More input tokens also tend to raise output uncertainty.

#### 2.1.3 Tuning temperature, top-p and more
- Generation parameters change how the model samples (distinct from API settings like auth and retries). Temperature is the "creativity dial": 0 = low, 2 = high.
  | Parameter | Range | What it does | Guidance |
  |---|---|---|---|
  | temperature | 0 to 2 (≈1 default) | scales all probabilities before sampling; higher = flatter = more random | raise for brainstorming/fiction, lower for code and consistency |
  | top_p (nucleus) | 0 to 1 (≈1) | keep the smallest set of tokens with cumulative probability ≥ p, renormalize, sample | < 0.9 for tight on-topic prose, ~1 for free-form |
  | max_tokens | 1 to 8,192+ | hard ceiling on output length (prompt + max ≤ context window) | just above the expected length; cost guardrail |
  | presence_penalty | −2 to +2 | penalty once a token has appeared | 0.6 to 1.0 to avoid repeating concepts |
  | frequency_penalty | −2 to +2 | penalty proportional to how often a token appeared | 0.2 to 0.8 against echoing and loops |
- **By role:** a coder agent might use temperature 0 and a low frequency penalty (brackets and keywords may repeat); a creative writer might use temperature 2 and a high presence penalty.
- They *influence* rather than guarantee: temperature 0 doesn't ensure identical answers. Tune temperature **or** top-p, not both (they interact). Usually only temperature and max_tokens are touched.
- **seed:** same seed + prompt + parameters → same output; useful for debugging and evaluation runs.

### 2.2 Controlling LLMs with prompt engineering (agent persona)
- Not hype: prompting is how agents become predictable, productive and cheap. Models need less hand-holding than before, but clear, structured prompts are still the core skill. The persona *is* the core layer.

#### 2.2.1 Core prompt techniques
- Universal because they exploit training patterns all models share, which also makes prompts portable across LLMs.
  | Technique | How | Example | Agent use |
  |---|---|---|---|
  | Clear role/persona | set vocabulary, tone, depth | "You are a senior DevOps engineer. Diagnose…" | swap persona strings to get researcher/critic/planner agents without code changes |
  | Front-load + delimiters | directive first, fence user data | `Task: Summarize in ≤100 words. Article: <<<…>>>` | always do this |
  | Specific and detailed | length, audience, objective | "200-word LinkedIn post, friendly, two tips" | stops spec and brand-tone violations |
  | Exact output format | JSON/CSV/Markdown skeleton | `{ "title": "", "key_points": [...], "cta": "" }` | unnecessary with SDK typed outputs |
  | Few-shot examples | labelled examples as mini unit tests | "Free Bitcoin!!!" ⇒ Spam | store examples in a vector DB and retrieve similar ones at runtime |
  | Chain-of-thought | think step by step, then answer | "work this out step by step… return only the final value" | auditable trace for a critic/verifier |
  | Positive instructions | say what to do | "Explain using high-school language" vs "Don't use jargon" | fewer rule violations |
  | No ambiguity | numbers instead of fuzzy words | "3 to 4 points under 50 words" | guardrails can check counts and retry |
  | Right model/settings | match tier and knobs to the task | gpt-4o, temperature 0.7, max_tokens 300 | balance cost, latency, depth |
  | Iterate | treat each response as feedback | log prompt+output, adjust, rerun until >95% on spec | logs can feed a format-fixer sub-agent or fine-tune |
- **Sample research prompt (paraphrased):** role "expert research AI librarian"; task "find the five most relevant recent articles"; the query fenced in custom delimiters; audience, recency (last 30 days) and length (≤150 words) stated; one worked output example; "think step by step silently, don't reveal reasoning"; plain language; hard rules (exactly 5 articles, HTTPS non-paywalled sources). Markdown and delimiters cost tokens but pay back in consistency.
- **Prompt caching:** providers cache the static top of a prompt (instructions, persona, tool definitions) and bill hits at a fraction; put stable content first and dynamic last for up to 90% input savings on hot paths.

#### 2.2.2 Thinking like an LLM
- Write as if instructing a capable new employee with no background: no manual, but no assumptions (e.g., "a time-travel story set in 1921, at most five paragraphs, humorous, first person").
- You can encode **whole workflows with decisions** in a prompt. Example workflow (figure): decide if a question is internal/historical (search location A) or external/market (location B); search; if found, act (log excerpts or share links and a summary); if not, switch to the other location; escalate only after both fail.
- The prompt version: role "internal knowledge search agent"; choose A or B; time-box each search; ≤120-word summaries; two worked examples (rate-limit doc → A; competitor pricing → B); think silently first; up to 3 bullets if found; if the first source fails switch once, then reply "Escalate". Check a prompt by role-playing the agent and walking through it.
- A plain LLM tends to exit loops after about three tries; an agent keeps looping until the goal is met or clearly unattainable. Using an LLM to help write prompts is a good exercise.

#### 2.2.3 Common prompt pitfalls
- *Too complicated* (multi-topic, overflows context, conflicts) → split into role-specific prompts or agent steps.
- *Contradictory* ("be concise" + "explain in depth") → read as the model would; make priorities explicit with bullets.
- *Too simple* (micro-prompts → many round trips) → consolidate, or give the agent tools to branch internally.
- *Inconsistent delimiters* (mixing `"""`, `<<<>>>`, fences) → one style per prompt, documented.
- *Overly explicit* (dozens of rules, some ignored) → keep the critical ones; split across chained prompts or add a validating guardrail step.
- *Variable output at temperature 0* → be explicit, use delimiters, remove contradictions.
- Don't be afraid to break a "masterpiece" prompt into smaller tasks.

### 2.3 Building an agent with OpenAI Agents
- Many frameworks exist; MCP and A2A give common ground. The OpenAI Agents SDK came after earlier frameworks and learned from them: light, extensible, flexible. All book agents use it.

#### 2.3.1 A minimal agent
- Research planner: instructions say "you're a research planning assistant; given a topic, output 5 concise tasks (≤5 words each)". Condensed:
  ```python
  from agents import Agent, Runner
  from dotenv import load_dotenv; load_dotenv()          # OPENAI_API_KEY from .env
  agent = Agent(name="Research Planner", instructions=instructions)
  print(Runner.run_sync(agent, input="learn about AI agents").final_output)
  ```
- Output was a clean five-item list (review literature, online courses, real-world applications, agent architectures, communities), following the instructions.

#### 2.3.2 Model and parameters
- Pin the model and settings per role; at temperature 0 the model picks the most likely token, giving repeatable plans that are easier to debug and evaluate. Without an explicit model the SDK uses whatever the provider's default currently is.
  ```python
  agent = Agent(name="Research Planner", instructions=instructions, model="gpt-4.1",
                model_settings=ModelSettings(temperature=0.0, max_tokens=150, top_p=1.0,
                                             frequency_penalty=0.5, presence_penalty=0.5))
  ```
- Two runs were identical except the fifth task: variation shrinks but doesn't vanish, and longer outputs vary more (often in formatting), which argues for structured outputs.
- **Reasoning effort:** newer models default to medium/high deliberation. For routine, well-scoped agent steps set it to none/minimal; raise it only for planning, tricky tool selection or a stuck loop.

#### 2.3.3 Typed inputs and outputs
- **Why (figure in words):** without types, an agent may return varying shapes that break the next step, and code that reformats between steps is fragile. Typed output forces an exact shape that passes straight to the next agent and limits answers to well-defined types (yes/no, booleans, ints, floats).
- Step 1: `output_type=ResearchPlanModel` with `tasks: List[str]` → `tasks=['Conduct literature review', …]`.
- Step 2: changing to `tasks: dict[int, str]` fails with *"Strict JSON schema is enabled, but the output type is not valid"*: a dict allows extra properties.
  - Bad fix: `AgentOutputSchema(ResearchPlanModel, strict_json_schema=False)` (opens the door to hard-to-find bugs).
  - Good fix (found by asking ChatGPT): a list of `TypedDict` items, plus `extra='forbid'`.
  ```python
  class Task(TypedDict):
      id: int
      description: str
  class ResearchPlanModel(BaseModel):
      tasks: list[Task]                    # numbered tasks
      model_config = ConfigDict(extra="forbid")
  ```
- Bonus: no need to spell out the format in the prompt, so prompts get simpler and more general.

#### 2.3.4 Tracing agents
- On by default with the OpenAI API: the Traces dashboard shows each workflow; clicking a response shows the model, tokens, configuration, the instructions used and the raw output (JSON when typed). Useful while iterating on prompts.
- Name a workflow by wrapping runs: `with trace("Deep Research Workflow"): Runner.run_sync(...)`.
- Alternatives that work across providers and custom stacks: LangSmith, Langfuse, Arize Phoenix, W&B Weave; usually the right choice for production, regulated or multi-provider setups.

### 2.4 Enhancing agents through tool integration
- So far the "agent" is just a prompt step; chaining such steps is **prompt chaining**. Agency comes from tools the model decides when to use.

#### 2.4.1 Providing agents with tools
- **Tools = capabilities; actions = what the agent does with them.** A tool can be a function, an MCP service or a handoff to another agent.
- **Where tools live (figure in words):** every registered tool is sent to the LLM as a JSON description with the prompt; the LLM replies with a tool call; tools can be *internal* (same codebase), *external local* (MCP over stdio pipes) or *external remote* (MCP over HTTP/SSE).
- **Example:** add `get_research_sources()` (static list: Wikipedia, Google, YouTube) and tell the planner to call it first and only use those sources; each `Task` gains a `research_source` field.
  ```python
  @function_tool
  def get_research_sources() -> list[str]:
      """Provides a list of research sources."""
      return ["Wikipedia", "Google", "YouTube"]

  agent = Agent(name="Research Planner", instructions=instructions,
                output_type=ResearchPlanModel, tools=[get_research_sources])
  ```
  Later the tool can query real sources; the design is extensible from day one. `@function_tool` generates the JSON description from the signature and docstring.
- **Registered tools ride along on every call, used or not.** Rather than a fixed limit, plan around:
  - *Overhead:* every description costs input tokens on every call.
  - *Complexity:* more instructions, more variability and failures.
  - *Failure points:* use retries with backoff (timeouts, rate limits), structured error returns the agent can read (not crashes), fallback tools or paths, and timeouts so a hung tool doesn't stall the agent.
  - *Decisions:* searching is fine; a delete tool means expecting everything it can reach to be deleted someday.

#### 2.4.2 Tracing agentic tool use
- Second tool `get_resource_url(source)` returns each source's URL from a dict; `ResearchSource` (name, url) becomes a nested type in `Task`; instructions say: get sources, then look up each URL. The agent must chain calls: one sources call feeding several URL lookups.
- **Tool chaining** = one tool's output drives another's input, sometimes dictated by the prompt, usually decided by the agent. Frontier models can also make **parallel tool calls** in one turn when calls are independent (search + calendar + KB at once), cutting latency.
- The Traces page shows every LLM POST and tool call in order, with inputs, outputs and timing, so you can see `get_research_sources` chained into each `get_resource_url` and spot slow steps. Non-OpenAI models can still use it with an OpenAI key (not covered).

### 2.5 Summary in brief
- LLMs predict tokens; count tokens, not characters, and tune temperature, top-p and output limits per role.
- A good persona prompt is clear, structured, example-led and free of contradictions.
- The Agents SDK turns a prompt into a runnable agent with typed inputs and outputs and built-in tracing.
- Tools let agents act; keep each agent's tool list short and well described.

### My notes and questions
- 

---

## 3. Actions with Model Context Protocol for AI agents

**Framing.** MCP is the connector that gives agents their reach: a standard protocol for tools ("USB-C for agents and LLMs"). Adoption has been so fast that almost anything you want an agent to do already has a server. Agents themselves can also be exposed as MCP servers, so whole workflows become reusable components for other workflows.

### 3.1 MCP fundamentals for agent development
- MCP: open standard from Anthropic, based on JSON-RPC 2.0, for connecting AI systems to external services consistently, securely and efficiently.

#### 3.1.1 The standardization problem
- **Four problems (figure in words):**
  - *Fragmented tool integration:* tool use differs by provider; interoperability poor or absent. Moving a tool from OpenAI function calling to Claude meant rewriting the JSON schema, parameter typing, how results return and the agent's response parsing. Not hard, but duplicated per provider, and every cross-cutting change had to be propagated to each implementation ("worse than linear").
  - *Inconsistent data access:* one interface for filesystems, another for databases, another for web APIs; bespoke, hard to maintain and reuse.
  - *Complex orchestration across agents:* no standard way for one agent to expose capabilities to another.
  - *Security and control:* no consistent access control or monitoring across tools and data sources.
- MCP turns agent development into assembling standardized components.

#### 3.1.2 Architecture: clients, servers and services
- **Before (figure):** the agent developer builds every tool and handles each API, SDK, protocol and format; tools live in the agent codebase and get copied across deployments. **After:** the agent registers MCP servers and discovers their tools; protocol, API, SDK and format conversion live in the server; connections over STDIO or SSE, which frameworks make seamless.
- MCP doesn't remove production concerns (security and auth, errors, server versions, availability); it removes the per-provider schema and call-format work that used to dominate.
- **Three components:** *client* (LLM SDKs, agent frameworks, Claude Desktop, even VS Code; connects and discovers), *server* (handles requests, exposes capabilities, answers in JSON-RPC 2.0), *service* (the database, API, filesystem, SaaS or other agent behind it; "service" is the book's term). Another agent can be consumed through MCP as a tool or resource; for richer agent-to-agent needs, look at A2A.

#### 3.1.3 Tools, resources and prompts
- Servers expose discovery endpoints for each component type (e.g., `list_tools`).
  - **Tools:** actions to do anything external (manipulate data, search, email, query DBs, invoke agents). The main thing agents consume.
  - **Resources:** data from databases, networks, configuration or files.
  - **Prompts:** predefined instruction templates for working with the server's tools/resources or for specialized instructions.
- **Who decides:** tools are *model-controlled* (the agent chooses during the conversation); resources and prompts are *user/app-controlled* (the user picks a template or attaches a resource), the pattern in Claude Desktop, Cursor and others. "Tools are for the agent to reach for; resources and prompts are for the user to hand to the agent."
- Some clients only support tools, so servers sometimes wrap resource/prompt functionality as tools (a workaround). The OpenAI Agents SDK supports only tools, which the book uses throughout; use the other primitives properly if your framework supports them.

#### 3.1.4 Deployment patterns
- **Local (STDIO):** server runs as a child process on the same machine, talking over stdin/stdout pipes: low latency, no network overhead, simple process management, ideal for development and single-machine setups.
- **Remote (SSE over HTTP):** server on another machine (or separate process): distributed architectures, tools shared by many agents, cloud-native scaling, multi-tenancy, load balancing.
- **"Hybrid"** really means an agent using a *mix* of servers at once (local filesystem and Git, remote GitHub and Slack); any single server is either local or remote. Keep sensitive operations (files, local DBs) local and share heavy services remotely; agent-to-agent communication via remote servers.

#### 3.1.5 MCP powers the functional layers
- Persona is usually fixed to the agent, but every other layer can be served over MCP:
  - Tools and actions: GitHub (issues, PRs), Slack (post, read), filesystem.
  - Reasoning and planning: the sequential thinking server (structured chain-of-thought); memory-aware reasoning and graph-of-thought servers.
  - Knowledge and memory: Postgres queries, vector DBs (Qdrant, Turbopuffer), Google Drive, memory servers.
  - Evaluation and feedback: LLM-as-judge servers, eval-suite servers, approval-routing servers that pause the agent for a human.

### 3.2 Getting started with MCP servers
- **Claude Desktop** is the cleanest teaching client: config file → working integration. It connects to many local or remote servers, each with many tools, powered by Anthropic's hosted model. By 2026 ChatGPT, Gemini, Cursor, VS Code, Claude Code, Windsurf and the Vercel AI SDK all support MCP; only the configuration surface and supported primitives differ. Setup in appendix B.

#### 3.2.1 An MCP server for Claude
- The chapter 2 tool, now wrapped by FastMCP (a preconfigured server that handles MCP). `@mcp.tool()` records the signature (parameters the agent sees), the **docstring (the description the agent uses to choose the tool; effectively a prompt)** and the return type.
  ```python
  from mcp.server.fastmcp import FastMCP
  mcp = FastMCP("Research Tools")

  @mcp.tool()
  def get_research_sources() -> list[str]:
      """Provides a list of research sources."""
      return ["Wikipedia", "Google", "YouTube"]
  ```
- Install into Claude Desktop from the file's folder: `mcp install 01_claude_mcp_server.py` ("Added server 'Research Tools' to Claude config"). Restart Claude; Settings > Developer shows the server, its status and the command it runs (e.g., `uv run --with mcp[cli] mcp run <file>`); the JSON config can be edited by hand. Windows may need a restart or reinstall.
- If it fails, run that command in a terminal; usual causes: uv missing, Python not on the PATH, wrong path.
- Type "get_research_sources" in a chat: Claude asks permission (Allow once/always), runs the tool, and annotates the list with its own helpful commentary. Agents don't have this permission safety net, so know what each tool can do; with agents, control such embellishment in the instructions.

#### 3.2.2 The MCP inspector
- `mcp dev <absolute path>/01_claude_mcp_server.py` starts a proxy and a web UI (e.g., http://127.0.0.1:6274). Connect, open Tools, List Tools, pick one, Run Tool, see the output and a history of operations.
- Shows tool names, descriptions, parameters and return types exactly as the agent sees them, raw JSON-RPC traffic and initialization errors that are otherwise invisible. First stop when an agent won't pick a tool you know is registered: check the decorator-generated schema.
- The transport shown is STDIO because the server is launched as a local subprocess; that's set by the server's startup configuration, not by `uv` (uv just runs it, with any transport).

#### 3.2.3 Transport types
- **STDIO:** client spawns the server and exchanges JSON-RPC over stdin/stdout; no networking stack; low latency but strictly one-to-one. Good for local dev and CLI experiments, scripts that spin up a helper server (`mcp dev my_server.py`), interactive containers without opening ports, simple process-to-process integrations.
- **SSE:** server runs as an HTTP service; clients POST JSON-RPC to `/messages` and the server streams responses and notifications over a long-lived event stream (`/sse`). Half-duplex but network-addressable and multi-client. Good for remote/cloud deployments behind proxies or load balancers, and browser apps wanting streaming without WebSocket complexity.

#### 3.2.4 From desktop to agents
- **The real difference is autonomy and the loop**, not permission prompts (a security pattern; Claude Code, Cursor and Aider ask permission and are still agents). An assistant takes one request, acts and stops; an agent calls tools, observes, decides and continues toward the goal across many steps without returning to the user. LLM apps are configuration-driven and interactive; agents are code; human approval in the loop = HITL.
- An assistant's wrong tool call gives one wrong answer; an agent can chain it into ten more. Hence **defense in depth**: tool allowlisting (agent sees only approved tools), sandboxing (filesystem/shell tools isolated), output validation against expected schemas, rate limits and budget caps, human checkpoints for irreversible actions (email, funds, deletes). Chapter 7 tests that tool use is well defined.
- **"The rogue agent" (expect the unexpected):**
  - *Destructive actions:* write/delete access will eventually overwrite something (files, DBs, version control, cloud resources).
  - *Data exfiltration:* read sensitive data + send messages = can be tricked by a malicious document, poisoned search result or crafted prompt.
  - *Privacy:* acting with the user's credentials means the user's full permissions, including data they never consciously agreed to send to model providers, tracing or vector stores.
  - *Cost runaways:* a stuck loop on paid tools can produce a five-figure bill overnight without budget caps.
  - *Prompt injection via tool output:* anything a tool returns becomes context; treat it as the default condition, "the highest-leverage attack on agents in 2026".

### 3.3 Using MCP servers for agents
- MCP servers embody an agent's possible actions: tool use, finding resources, handing off to or engaging other agents.
- **Consumption options (figure/table):**
  | Scenario | What | Transport | Where |
  |---|---|---|---|
  | Subprocess internal tools | Python process manages the server as a subprocess | STDIO | in process |
  | Local external tools | standalone local services (search DB, index) | STDIO | local machine |
  | Remote tools | networked tool servers (Google, Wikipedia, podcast/research search) | SSE | remote server |
  | Remote external agents | full agents/workflows exposing their own tool suites | SSE | remote server |
- **Trade-off:** MCP adds a server process, a client connection and a protocol layer: a few ms per STDIO call, more over HTTP, plus a new failure mode and more to deploy and debug. Use it when a tool is genuinely external (another service, team or deployment unit, or shared across agents); keep internal single-agent logic as in-process functions. "Internal MCP for everything makes for clean architecture diagrams and noisy production systems."

#### 3.3.1 Local MCP servers over STDIO
- The agent launches the server file as a subprocess for the lifetime of an `async with` block; leaving the block shuts it down. Same pattern Claude uses.
  ```python
  SCRIPT = Path(__file__).with_name("01_claude_mcp_server.py").resolve()
  async with MCPServerStdio(name="Research Tools",
          params=MCPServerStdioParams(command="mcp", args=["run", str(SCRIPT)])) as server:
      agent = Agent(name="Assistant", instructions="Use the research tools to perform research.",
                    mcp_servers=[server])
      print((await Runner.run(agent, "Get the available research sources")).final_output)
  ```
  → "The available research sources are: Wikipedia, Google, YouTube."
- **Language-agnostic:** the filesystem server used next is Node.js launched with `npx`; the Python agent needs no bindings or bridges, only the protocol. A TypeScript agent can use a Rust server, a Go agent any of them; MCP is a portable integration layer, not framework lock-in.

#### 3.3.2 Local servers over SSE
- Run the same file as an HTTP server: `mcp run -t sse 01_claude_mcp_server.py` (FastMCP supports both; in-process defaults to STDIO). It keeps running and several agents can connect.
- Client change is just the constructor: `MCPServerSse(name=..., params={"url": "http://localhost:8000/sse"})`; everything else stays the same.

#### 3.3.3 Standard (reference) servers
- Anthropic shipped reference servers; each runs with one `npx -y <package>` command:
  | Server | Package | Purpose |
  |---|---|---|
  | Filesystem | `@modelcontextprotocol/server-filesystem <path>` | read/write within a folder |
  | Sequential thinking | `@modelcontextprotocol/server-sequential-thinking` | decompose and plan |
  | Google Drive | `@modelcontextprotocol/server-gdrive` | browse/search/retrieve files |
  | Google Calendar | `mcp-google-calendar` | read calendars, find slots, add/remove events |
  | Todoist | `@abhiz123/todoist-mcp-server` | to-dos |
  | Notion | `@notionhq/notion-mcp-server` | pages and databases |
  | Slack | `@modelcontextprotocol/server-slack` | post, read channels |
  | Brave Search | `@modelcontextprotocol/server-brave-search` | ranked web search |
  | GitHub | `@modelcontextprotocol/server-github` | repos, files, commits, PRs |
  | Google Maps | `@modelcontextprotocol/server-google-maps` | places, directions |
  | Fetch | `@modelcontextprotocol/server-fetch` | fetch and preprocess web pages |
- **Filesystem agent:** `MCPServerStdio(params={"command": "npx", "args": ["-y", "@modelcontextprotocol/server-filesystem", current_dir]})`, instructions "use the filesystem tools to help the user", asked to list files → a list of the chapter's scripts. Needs Node.js/npx installed; the Python side is unchanged.
- This agent can list, open, read, write, **delete** and create files in that folder: isolate the folder. Validate any server's functions; agents are helpful "like a naive child" whose idea of help may not be yours. Building your own servers gives you control over what's exposed.

### 3.4 Building MCP servers for agents
- **Time-travel tracker (figure in words):** in a loop, the agent receives each time-travel event and records it; at the end it's asked for a summary and loads the journal to produce it. Tools: `record_event(entry)` appends to a list; `load_journal()` returns all entries joined. Instructions: always load the journal first; record new events; output all events when asked for a summary.
  ```python
  _journal = []
  @function_tool
  def record_event(entry: str) -> dict:
      """Add a new travel event to the journal."""
      _journal.append(entry); return {"status": "recorded", "entry": entry}
  @function_tool
  def load_journal() -> dict:
      """Load the current travel journal entries."""
      return {"status": "loaded", "journal": "\n".join(_journal)}
  # loop: Ancient Rome gladiators, Declaration of Independence 1776, moon landing 1969
  for e in events: await Runner.run(agent, e)
  print((await Runner.run(agent, "Show my travel history")).final_output)
  ```
- **Why a journal:** each loop iteration is a fresh run, so without it the agent can't see what came before. It's a scratchpad/temporary memory; the same trick keeps big information sets out of the context (agents summarize into storage). Comes back in the reasoning and memory chapters.
- The module-level list is deliberate for one agent in one process; once served over SSE to several agents, it becomes **shared state** with different correctness properties.

#### 3.4.1 Converting tools to an MCP server
- Split into two files: the server (`FastMCP("Time Travel Tracker")`, the same two functions with `@mcp.tool()` instead of `@function_tool`, and `mcp.run(transport="sse")` when run standalone) and the agent.
- **Architectural shift, not copy-paste:** before, agent and tools shared a module, process and implementation (the agent could see `_journal`). After, they only talk through the protocol: the agent sees a name, description, parameter schema and return type. The journal could be a list, a Postgres table, Redis or a remote API without the agent changing. The tool schema is the contract; the implementation is the server's private business. That's what makes tools composable, replaceable and shareable.

#### 3.4.2 Consuming locally or remotely
- **STDIO:** wrap the server in `MCPServerStdio(... command="mcp", args=["run", str(SCRIPT)])` and pass it as `mcp_servers=[...]`; you register a server, not individual tools. Works like before, but server-side prints aren't visible.
- **SSE:** start the server in another terminal, then `MCPServerSse(params={"url": "http://localhost:8000/sse"})`.
- With SSE the server process isn't recreated per agent, so if two or more agents (or the same one twice) connect, the in-memory journal collects **duplicate entries**.
- Benefits: separation of code, reuse, isolation, and thinking about tools as sets encapsulated in servers. Whole agents can be wrapped as servers too, with typed Pydantic I/O end to end, for LEGO-style composition where each block is isolated, testable and swappable.

### 3.5 Summary in brief
- MCP standardizes how clients discover and use tools, resources and prompts exposed by servers.
- Client, server and the service behind it are separate pieces; an agent is just one kind of client.
- STDIO suits local single-caller servers, HTTP with SSE suits remote shared ones; switching is a small change.
- Reference servers cover common needs, and your own tools (or whole agents) can become servers in a few lines.

### My notes and questions
- 

---

## 4. Architecting and building multi-agent systems

**Framing.** Once one agent works, the temptation is to add more. The chapter argues that the hard question is not "how many agents" but "what shape": who decides, who executes, and what each agent gets to see. It gives a vocabulary for those choices (command, control, communication, plus coordination), walks through the common coordination strategies, and then builds the same research task four ways with the OpenAI Agents SDK: one overloaded agent, a code-driven flow, SDK handoffs, and an orchestrator. Guardrails show up as the tool that keeps a multi-agent flow honest.

**Background.** The 2023 wave of autonomous agents (AutoGPT, BabyAGI) let agents spawn subtasks and sub-agents freely, and mostly showed how brittle that is. MetaGPT added company-style roles (product manager, architect, engineer); CrewAI and AutoGen turned teams of agents into frameworks. By 2024 the lesson had settled: better results come from the right structure, not from more agents.

### 4.1 Architecting multi-agent systems

#### The three Cs
Any multi-agent design can be described on three axes:
- **Decision-making (command).** Who has the authority to choose the next action, and with what context. Too little context and the decider is blind; too much and it drowns in noise.
- **Control.** Who actually executes: calls the tools, writes the output. Deciding and executing can sit with different agents.
- **Communication.** What context moves between agents, and through which channel. Open communication helps coordination but bloats context; closed communication keeps agents focused but risks duplicated work.

How the three main patterns place those axes:

| Pattern | Decision | Control | Communication | Use when | Weak spot |
|---|---|---|---|---|---|
| Flow | passed down the line | passed down the line | stage to stage | the goal splits cleanly into steps | one failed step fails the whole flow; decisions are shallow |
| Orchestrator (manager-worker for deeper hierarchies) | central | handed to workers | hub and spokes | complex decisions, direct user dialogue | hardest to build, debug and evaluate; needs strong guardrails |
| Collaboration | shared, moves between agents | shared | one common channel | ambiguous goals with many valid outcomes | slow, costly, hard to evaluate |

**Why restrict communication at all?** Two reasons. Cost: every token of shared context is paid for again on every call that includes it. Accuracy: long contexts dilute attention ("lost in the middle"), so agents pick the wrong tool or miss the key fact. The book's example is a competitive analysis of three companies: each research subagent gets only its company, the scoring rubric and the output schema, and the synthesizer gets only the three results, not the orchestrator's planning chatter.

Communication mechanisms compared:

| Mechanism | Good | Bad |
|---|---|---|
| Message passing | simple; each agent gets only what it needs | quality is capped by the previous agent's output |
| Shared thread | full history; easier to recover from mistakes | context grows fast; agents drift |
| Tool exchange (agent exposed as a tool, possibly via MCP) | structured and minimal | a tool call for every exchange |

#### The fourth C: coordination strategies
- **Sequential pipeline.** Each stage feeds the next. Two decisions hide inside it: the data shape between stages (change a schema and everything downstream breaks) and failure handling (wrap each stage in retries with backoff). Latency is the sum of the stages, fragility grows with length, and earlier stages never get revised. Use it only when each stage genuinely needs the previous one.
- **Parallel flow.** Independent subtasks run at the same time and a final step merges them. Not worth it for dependent subtasks or tiny ones.
- **Hierarchical coordination.** A boss agent plans differentiated work, assigns roles, supervises and reconciles. A useful test: if the "boss" could be replaced by a plain fan-out/fan-in, you have a parallel flow, not a hierarchy.
- **Iterative critique vs debate.** Critique is one critic gating one worker (a small hierarchy). Debate is peers arguing toward agreement. Symmetric debate suits questions without a single right answer; an asymmetric proposer-and-critic setup suits work with a checkable quality bar. Either way, add stop conditions: a maximum number of rounds and a convergence check or final critic pass.
- **Voting / best-of-N.** Several agents answer and a vote or judge picks. It only helps if the voters are genuinely different: different models first (best, and most expensive), then different prompts or framings (optimist, skeptic, domain expert). Clones share the same mistakes, and a confident majority can still be wrong.
- **Role-playing.** Two complementary roles in dialogue, as in CAMEL's AI user and AI assistant, or a client and a developer. Good for drawing out requirements or generating Q&A; adds latency and can loop.
- **Conditional routing.** A router classifies the request and sends it to a specialist (technical support vs billing). Risks: misclassification and questions that span two domains.
- **Peer-to-peer.** No coordinator; agents share results and converge. Fault tolerant, but hard to debug and prone to drift or deadlock.

#### Flexibility vs ownership
This is the core tension of every design: more agency means more adaptability and less predictability. The advice: start with the least agency that solves the problem, constrain it at the boundaries that matter (tool access, output schemas, budgets, human sign-off for irreversible actions), and loosen it only as the agent earns trust. The higher the stakes, the tighter the constraints.

### 4.2 Balancing agents with agentic flows

#### Starting point: one agent, three MCP servers
The running task is a research plan for finding a book (the example goal is planning research on *The Hitchhiker's Guide to the Galaxy*). The first version is a single agent wired to three MCP servers: the book's own research tools (run through `mcp run`), the sequential-thinking server and the filesystem server (both via `npx`, the filesystem one pointed at a sandbox folder).

```python
servers = [
    MCPServerStdio(params={"command": "mcp", "args": ["run", "research_tools.py"]}),
    MCPServerStdio(params={"command": "npx", "args": ["-y", "@modelcontextprotocol/server-sequential-thinking"]}),
    MCPServerStdio(params={"command": "npx", "args": ["-y", "@modelcontextprotocol/server-filesystem", SANDBOX]}),
]
async with servers[0] as research, servers[1] as thinking, servers[2] as files:
    agent = Agent(name="Researcher", instructions="Research, plan, then save the plan.",
                  mcp_servers=[research, thinking, files])
    result = await Runner.run(agent, goal)
```

It works, but it already shows the problems of a single agent doing everything.

#### Why split an agent
- **Overload.** Too many tools or too long a prompt. Overlapping tool descriptions (`search_documents` next to `search_files`) make it worse.
- **Specialization.** Narrow instructions per job produce better behavior.
- **Cost and latency.** Every tool schema rides along on every call.

Numbers worth keeping: an agent with 30 tools and a 4,000-token prompt chooses tools noticeably worse than one with 8 tools and 1,500 tokens. Thirty tool schemas alone can cost 6,000 to 12,000 tokens per call, about $0.02 to $0.04 at Claude Sonnet 4.6 prices, before the user has said anything.

#### Splitting by role
The natural split is one agent per MCP server or tool family: a research agent, a thinking (planning) agent and a filesystem agent, each with focused instructions and only its own server. Code then runs them in order, passing each one's output to the next. A flow of agents is prompt chaining in which every link can also make tool decisions.

```python
research_agent = Agent(name="Research", instructions="Find sources for the goal.", mcp_servers=[research])
thinking_agent = Agent(name="Planner",  instructions="Turn sources into a step-by-step plan.", mcp_servers=[thinking])
file_agent     = Agent(name="Writer",   instructions="Save the plan to a file.", mcp_servers=[files])

sources = (await Runner.run(research_agent, goal)).final_output
plan    = (await Runner.run(thinking_agent, sources)).final_output
await Runner.run(file_agent, plan)
```

#### External decision points
To make the flow realistic, the research tool is changed to return a random zero to three sources. Now the flow needs a decision: what if nothing is found? Rather than trusting an LLM to notice, the research agent returns a typed result and plain code decides.

```python
class ResearchSources(BaseModel):
    sources: list[str]

research_agent = Agent(..., output_type=ResearchSources)
found = (await Runner.run(research_agent, goal)).final_output

if found.sources:
    plan = (await Runner.run(thinking_agent, str({"goal": goal, "sources": found.sources}))).final_output
else:
    plan = "No research sources found; nothing to plan."
await Runner.run(file_agent, plan)
```

Two habits come out of this: decisions that must be repeatable belong in code, and each agent should receive a small labelled dict of exactly what it needs rather than the whole history.

### 4.3 Understanding handoffs in agent flows

Three ways to move work between agents (figure in words):
- **Conversational:** all agents share one thread. Shared context, more overhead.
- **Pass-off:** your code calls each agent and decides what goes in and out. Full control, more code.
- **SDK handoff:** the active agent transfers control on the main thread, optionally filtered. Little code; recovering the thread after a bad handoff is awkward.

#### SDK handoffs
Each agent lists who it may hand to, and its instructions say when to do it. The run starts at the first agent and ends wherever the chain ends; give it enough turns.

```python
thinking_agent.handoffs = [file_agent]
research_agent.handoffs = [thinking_agent]
research_agent.instructions += " Always hand off to the Planner when done."
result = await Runner.run(research_agent, goal, max_turns=25)
```

The trade-off: less orchestration code, but the dependencies now live inside prompts, where they are harder to see and test.

#### Visualizing and naming
`draw_graph(research_agent).view()` (from `agents.extensions.visualization`) draws agents, tools and handoffs; MCP servers don't appear. The tracing dashboard shows the same chain at run time.

Agent names matter more than they look: they are the identifiers in traces, graphs and routing, and renaming one silently breaks references. Use a convention such as `domain.role.version` (for example `research.planner.v2`), and once you pass about twenty agents, keep an agent registry.

#### Watching what crosses a handoff
The `handoff()` wrapper adds a callback and a typed payload, so you can log exactly what data moved and why.

```python
async def log_handoff(ctx, data: ResearchSources):
    print("handing over sources:", data.sources)

research_agent.handoffs = [handoff(agent=thinking_agent, on_handoff=log_handoff,
                                   input_type=ResearchSources)]
```

Rule of thumb: callbacks observe, guardrails block or correct.

### 4.4 Validating agent flows with guardrails

A guardrail is described as a semantic circuit breaker: it stops a run before a risky step is committed, instead of cleaning up output afterwards.

#### Layer them by cost
1. Deterministic checks first: regex, schemas, assertions, business rules. Cheap and exact.
2. Small classifier models next: toxicity, PII, prompt injection.
3. LLM guardrails last, only for truly semantic questions (is this plan good enough, does this tool call match what the user meant). An LLM checker can be wrong in the same direction as the agent it checks, so it should never be the only line of defense.

#### SDK input and output guardrails
A guardrail is a decorated function returning `GuardrailFunctionOutput`; if `tripwire_triggered` is true, the run raises an exception that you catch. The example blocks a forbidden book title on the way in and rejects a plan shorter than 100 characters on the way out.

```python
@input_guardrail
async def no_forbidden_title(ctx, agent, user_input):
    hit = FORBIDDEN in str(user_input)
    return GuardrailFunctionOutput(output_info={"forbidden": hit}, tripwire_triggered=hit)

@output_guardrail
async def plan_is_long_enough(ctx, agent, output: ResearchOutput):
    short = len(output.research_plan) < 100
    return GuardrailFunctionOutput(output_info={"too_short": short}, tripwire_triggered=short)

agent = Agent(..., output_type=ResearchOutput,
              input_guardrails=[no_forbidden_title], output_guardrails=[plan_is_long_enough])
try:
    result = await Runner.run(agent, goal)
except (InputGuardrailTripwireTriggered, OutputGuardrailTripwireTriggered) as e:
    print("blocked:", e.guardrail_result.output.output_info)
```

#### Agents as guardrails
The check itself can be a small agent with a typed verdict (for example `is_research_forbidden` plus a reason, or `is_sufficiently_detailed`), run inside the guardrail function with `Runner.run(checker, input, context=ctx.context)`. Changing the rule then means editing a prompt instead of code. Flexible, but the checker needs its own tests.

#### Guardrails across agents
SDK guardrails apply at the start and end of a run, and handoffs are tools under the hood, so they don't guard handoffs well. For agent-to-agent checks the book goes back to a pass-off flow and puts the guardrail at the boundary: the planner gets an output guardrail agent that demands a plan of at least 1,000 characters, and a `try/except` substitutes a fallback message if it trips.

What can go wrong at a handoff:
- **Shape failure:** the next agent gets a structure it doesn't expect.
- **Context leakage:** too much history or internal planning state is passed on.
- **Instruction injection:** text from upstream is treated as commands downstream; the highest-stakes case.

Guard the handoffs that lead to writes, sends or anything irreversible, not every one.

#### Retry with feedback
When the plan guardrail trips, feed its verdict back to the planner and try again, up to a hard limit, then fail clearly.

```python
feedback = ""
for attempt in range(3):
    try:
        plan = (await Runner.run(thinking_agent, inputs + feedback)).final_output
        break
    except OutputGuardrailTripwireTriggered as e:
        feedback = f"\nPrevious attempt rejected: {e.guardrail_result.output.output_info}"
else:
    plan = "Could not produce an acceptable plan."
```

For transient failures (rate limits, timeouts), use exponential backoff with jitter so many clients don't retry in lockstep.

#### The orchestrator as one more node
Finally the research and filesystem agents become tools of an orchestration agent (wrapped as a function tool or via `agent.as_tool(...)`), with the thinking server attached directly, run with `max_turns=25`. It works, but the output was less stable: the plan lost the specific research tools that the flow versions kept. The conclusion: get a few flows working reliably first, improve instructions, structure outputs and add guardrails, and only then reach for orchestration.

### 4.5 Summary in brief
- Describe a design by who decides, who executes, and what flows between agents; coordination strategy sits on top.
- Pick the least agency that works; tighten constraints as stakes rise.
- Split overloaded agents by role, keep repeatable decisions in code, and pass minimal labelled context.
- Handoffs trade code for hidden coupling; name agents carefully and log what crosses.
- Layer guardrails from cheap to semantic, guard high-stakes boundaries, retry with feedback and a limit.

### My notes and questions
- 

---

## 5. Agent reasoning and planning

**Framing.** Agents fail on multistep work in two distinct ways: they break the problem into the wrong pieces (decomposition), or they put good pieces in the wrong order or pick the wrong tools for them (planning). The chapter shows how to coax better reasoning out of a model with patterns, from a few words of chain-of-thought to tree-of-thought search and Reflexion loops, and then hands the job of holding a global plan to the sequential thinking MCP server. A deliberately tricky time-travel puzzle runs through the whole chapter as the test case. The first diagnostic habit: before fixing a failing agent, decide whether decomposition or planning broke.

### 5.1 Understanding LLM reasoning and planning

People handle routine goals like "leave the house" with learned routines and a lived sense of the world. Models have neither, so an agent needs decomposition and planning made explicit.

#### Kinds of models
- **Non-reasoning models** answer in one forward pass. On multistep problems they tend to short-circuit to an answer that sounds right but skipped the work.
- **Reasoning models** (OpenAI o-series, Claude with extended thinking, Gemini in reasoning mode) spend a thinking phase first. Better on hard problems, more tokens and latency, and still probabilistic: the same model may reason carefully on one run and jump to a conclusion on the next.
- **Chain-of-thought prompting** sits between them: it makes intermediate steps visible but adds no new ability. It lifts strong models more than it rescues weak ones.

The practical questions when choosing a model: how reliably does it reason on *your* tasks, at what token and latency cost, and is that better value than a cheaper model plus CoT? Patterns shape and nudge reasoning; they don't control it.

#### Chain-of-thought (CoT)
One linear pass of intermediate steps before the answer, useful when no outside information is needed.

The test case: a time traveler goes back 100 years to an event lasting 10 days, arrives 3 days early, after 6 days jumps forward 50 years for 20 days, then returns to see the event end. How many days did he spend in the past before seeing the end? The right answer is 26, but models without help answer 6, 13, 26 or 27 depending on the run.

The fix is a reusable reasoning recipe appended to the prompt, paraphrased:
1. Treat the present as year 0 and the past as negative years.
2. Map every jump and how long each stay lasts.
3. Decide which stays count as "the past" from the traveler's point of view.
4. Count days per stay.
5. Sum the days before the event ends.
6. Check that past time is included and present or future time is not.

The output then contains the worked steps. CoT is only as good as the steps you give it; a poor procedure yields a poor answer, and if a model still fails, adapt the steps to how that model tends to think. Pros: an inspectable trace. Cons: more tokens, latency and output.

#### ReAct: reason, act, observe
A closed loop: think about the next step, call a tool, read the result, decide whether the goal is met; if not, think again (continue or replan). Each observation feeds the next thought, so the agent can recover from surprises. It is reactive, one step at a time, rather than plan-first. The loop is implemented by the agent framework, not by the model, and it is the structural basis of most production agents.

#### Planning
Planning means producing an explicit plan that lives *outside* the model, in memory, a scratchpad or the context, and that the agent rereads at every step. The model keeps no state of its own, so a global view of the task is an architectural property: subtasks, dependencies and progress must be written down somewhere.

The book's example: ask for a three-day San Francisco itinerary for an AI fan, get one bullet per day; then report that the Exploratorium is closed and there are no startup tours, and ask for an update. The model produces a revised plan that takes the observations into account. Plan, execute, observe, replan.

### 5.2 Instructing agents to reason and plan

An agent is the LLM (the reasoning part) plus tools, memory, orchestration and access to an environment.

#### A CoT agent
Nothing more than instructions that ask for step-by-step work before the answer.

```python
cot = Agent(name="TimeTravelerCoT",
            instructions="You solve time-travel puzzles. Work step by step, then give the final answer.")
print((await Runner.run(cot, "From 2025 go back 10 years, then forward 5. What year is it?")).final_output)
# 1. start 2025  2. minus 10 = 2015  3. plus 5 = 2020
```

#### A ReAct agent
Give it tools and tell it to alternate thinking and acting.

```python
@function_tool
def travel_back(year: int, years: int) -> int:
    """Go back `years` from `year`."""
    return year - years

@function_tool
def travel_forward(year: int, years: int) -> int:
    """Go forward `years` from `year`."""
    return year + years

react = Agent(name="TimeTravelerReAct", tools=[travel_back, travel_forward],
              instructions="Think step by step. Use the tools for date math. "
                           "After each tool result, reflect and continue. Then answer.")
# "From 2050: back 25, forward 10, back 5" -> "You are now in 2030."
```

Note the difference: the final output shows only the answer. The thinking happened across tool calls, so you inspect it in traces and logs, not in the reply.

### 5.3 Advanced reasoning patterns with agents

Single-step agents don't need any of this. Reach for these patterns when a task has several decisions, depends on intermediate results, or comes out unreliable in one pass.

#### Tree-of-thought (ToT)
A search procedure over reasoning paths rather than a prompting trick:
1. Generate several candidate first steps.
2. Expand each branch one step further.
3. Score the partial solutions (for example "promising" or "unlikely").
4. Prune the weak branches, expand the best, repeat.
5. Stop at a good enough solution or a depth limit and take the best branch.

Branching and scoring can be prompted; pruning and backtracking need orchestration code (LangGraph or your own loop). The book's minimal version uses a generator agent and an evaluator agent on the puzzle "get from 2025 to 1800 with jumps of minus 100 or minus 30 years":

```python
firsts = [(await Runner.run(generator, f"Problem: {p}\nPropose a first step.")).final_output
          for _ in range(3)]
branches = []
for t in firsts:
    verdict = (await Runner.run(evaluator, f"Plan: {t}\nPromising or unlikely?")).final_output
    if "promising" in verdict.lower():
        nxt = (await Runner.run(generator, f"Current idea: {t}\nNext step?")).final_output
        branches.append(f"{t} -> {nxt}")
```

ToT is very hungry for tokens and time. Reasoning models now cover part of what it was for.

#### Reflexion
Attempt, critique, retry with the critique in context, until it passes or a limit is reached. Usually a solver agent, a critic agent and plain code enforcing the limit.

- It is not learning: no weights change. The model simply conditions on richer context. Memory across sessions exists only if you store it.
- It is cheaper than ToT: depth along one path instead of breadth across many.
- The critique reaches the solver through **dynamic instructions**: instructions produced by a function at run time, which can read the run context.

```python
def solver_instructions(ctx: RunContextWrapper[str], agent) -> str:
    return "Solve the time-travel problem carefully, step by step.\nHINT:\n" + ctx.context

solver = Agent(name="Solver", instructions=solver_instructions)
critic = Agent(name="Critic", instructions="If the solution is wrong, explain the error and give a short hint.")

hint = ""
for attempt in range(MAX_ATTEMPTS):
    answer = (await Runner.run(solver, problem, context=hint)).final_output
    if TARGET in answer:
        break
    hint = (await Runner.run(critic, f"Solution:\n{answer}\nExpected: {TARGET}\nHint?")).final_output
```

The weakness the author admits: this critic knows the answer, which real problems don't give you. A workaround is to use Reflexion on a few problems of a family, keep the plans that worked, and reuse them as hints or examples for the rest.

#### Choosing a pattern

| Pattern | Best for | Cost | Avoid for | Example |
|---|---|---|---|---|
| CoT | logic puzzles, math | low | simple factual questions | Sudoku-style puzzles |
| ReAct | knowledge-heavy tasks with tools | medium | tasks without tools | retrieval-backed Q&A |
| ToT | complex planning, games | high | anything time-sensitive | strategy game search |
| Reflexion | iterative improvement | medium-high | one-shot questions | debugging with hints |

### 5.4 Utilizing the sequential thinking MCP server

#### What it is
Anthropic's reference server that acts as working memory. It doesn't think for the agent; it stores the agent's numbered thoughts, revisions and branches so the agent can reread and revise a global plan across calls. That is exactly the "plan outside the model" requirement from 5.1.

Connecting it and asking the agent to list its tools reveals a single tool, `sequentialthinking`, plus the SDK's built-in parallel tool runner.

```python
thinking = MCPServerStdio(name="sequential-thinking",
    params={"command": "npx", "args": ["-y", "@modelcontextprotocol/server-sequential-thinking"]})
agent = Agent(name="Assistant", instructions="You are a helpful planner.", mcp_servers=[thinking])
async with thinking:
    print(await thinking.list_tools())
```

#### The tool description is the prompt
The tool's long description is what the agent actually reads, so it doubles as a reasoning guide. In short, it says: use it for problems that need several steps, room for revision, or filtering out noise; adjust the estimated number of thoughts as you go; you may question, revise or branch from earlier thoughts; form a hypothesis, verify it against the chain, and repeat; only stop when the answer is satisfactory. Its parameters are the current thought, its number, the estimated total, whether another thought is needed, and optional revision and branch markers (`is_revision`, `revises_thought`, `branch_from_thought`, `branch_id`, `needs_more_thoughts`).

#### Back to the puzzle
The time-travel agent now gets the two travel tools plus the thinking server, with ReAct-style instructions, a specific model (results vary a lot between models) and a higher turn limit.

```python
agent = Agent(model="gpt-4o", name="Time Travel Agent",
              instructions="Think step by step. You must use the tools for dates. "
                           "Reflect after each tool result. Then answer.",
              tools=[travel_back, travel_forward], mcp_servers=[thinking])
async with thinking:
    result = await Runner.run(agent, puzzle, max_turns=25)
```

In the trace you can watch ReAct happen: a thinking-tool call (reason), a travel-tool call (act), the result (observe), another thinking call, and so on. Each thinking call carries JSON with the thought text, its number, the estimated total and whether more are coming.

#### Stacking patterns
To push further, the agent gets a checking tool that reports how far an answer is from 26 days, and its instructions ask it to branch its reasoning when useful (ToT), check the answer with the tool, and keep reasoning if it's wrong (Reflexion). CoT drafts the plan, ReAct and ToT execute and branch, Reflexion corrects. It works but is slow and token-heavy, so save it for complex, ambiguous tasks, and expect the outcome to depend on the model.

#### Reusing a plan that worked
Once a problem is solved, paste the example problem with its worked plan into the instructions for similar problems. The book's example walks through the jumps (2050 back to 1925, six days there, forward to 1975 for twenty days, back for the ending) and concludes 6 + 20 = 26 days. A solved example is often worth more than a clever pattern.

#### Practical limits
- Validate reasoning output with schemas and guardrails like any other output.
- Keep each agent under about ten tools; every extra tool makes each ReAct step and thinking call bigger.

### 5.5 Summary in brief
- Separate decomposition failures from planning failures before fixing anything.
- CoT gives visible steps cheaply; ReAct closes the loop with tools; ToT searches; Reflexion retries with critique.
- Plans must live outside the model; the sequential thinking server is a ready-made place for them.
- Patterns can be combined, at a real cost in tokens and time; reuse solved plans as examples.

### My notes and questions
- 

---

## 6. Working with memory and knowledge RAG for agents

**Framing.** An agent without retrieval knows only what its model was trained on: not the file uploaded yesterday, not last week's policy change, not what you told it in the last session. Retrieval brings outside knowledge into a call, and memory is the same machinery pointed at the agent's own past. The chapter builds up from TF-IDF and cosine similarity to embeddings and Chroma, then to RAG agents over a film script (vector, then hybrid), and finally to memory agents backed by MCP servers: a knowledge graph, and a graph plus vector hybrid.

### 6.1 Understanding retrieval in AI applications

#### The core constraint
Storage outside the model can be as large as you like; what is limited is how much fits in one call's context window (roughly 200K to over 1M tokens with current models). Retrieval is the bridge: search the large store and bring only the relevant pieces into the call.

#### Forms of knowledge and memory

| Type | Stored as | Retrieved by |
|---|---|---|
| Short-term memory (this conversation) | the message thread | passed along automatically as history |
| Long-term memory (earlier conversations) | summaries as text or vectors | semantic search |
| Unstructured knowledge (PDFs, documents) | vectors plus a text index | semantic and keyword search |
| Structured knowledge (tables, logs) | its original format | SQL, log parsing |

#### RAG in two phases
Retrieval means searching with some context, usually the user's message; augmentation means adding what was found to the prompt. Together they are retrieval-augmented generation.
- **Ingestion:** load documents, split them into chunks, embed each chunk, store the vectors in a vector database.
- **Retrieval:** embed the query with the same embedding model, find the nearest chunks, put them in the prompt, let the LLM answer.

Note that two different models are involved: the embedding model and the generating LLM. Done well, RAG turns the model into a reasoning layer over current information (prices, weather, the latest policy) rather than over whatever it memorized.

#### Vector databases
A vector database answers "which stored vectors are most similar to this one?" instead of exact lookups. Dense vectors (typically 384 to 3,072 numbers, with meaning spread across all of them) differ from sparse vectors, which are mostly zeros. Examples: Pinecone, Qdrant, Weaviate, Turbopuffer, pgvector, and Chroma for local development.

Three ways semantic search misleads:
- Similar is not the same as correct; the search has no notion of truth.
- A fixed top-K silently drops the relevant item that ranked eleventh; tune K or rerank.
- Nearest-neighbor search at scale is approximate, so it can miss.

#### TF-IDF and cosine similarity by hand
TF-IDF is a sparse, non-semantic weighting:
- TF = how often a term appears in a document ÷ number of words in that document.
- IDF = log(number of documents ÷ number of documents containing the term).

Worked example: "blue" in the six-word sentence "The sky is blue and beautiful", in a corpus of eight sentences where four contain "blue". TF = 1/6 ≈ 0.167, IDF = log10(8/4) ≈ 0.301, so TF-IDF ≈ 0.050.

Cosine similarity compares the direction of two vectors, ignoring their length: from −1 to 1, or 0 to 1 for TF-IDF since its values are never negative. Cosine distance is 1 minus the similarity, from 0 (identical) to 2 (opposite); Chroma reports distances, so smaller is better. Comparing every document with every other gives a symmetric matrix with 1s on the diagonal.

The book's demo uses eight short sentences (skies, foxes and dogs, breakfasts) and plots their similarities.

```python
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity

vec = TfidfVectorizer()
X = vec.fit_transform(docs)
sims = cosine_similarity(X)          # sims[i][j]: how alike doc i and doc j are
```

### 6.2 Vector databases and similarity search

#### A toy vector database
Turn the TF-IDF matrix into an array, embed the query with the same vectorizer, rank by cosine.

```python
db = X.toarray()
def search(query, top_n=5):
    q = vec.transform([query]).toarray()
    scores = cosine_similarity(q, db)[0]
    best = np.argsort(-scores)[:top_n]
    return [(docs[i], scores[i]) for i in best]
# "blue" -> the two sky sentences first, then the blue-dog sentence
```

It matches words, not meaning. That is still valuable: exact names, part numbers and rare terms are often found better by TF-IDF or BM25 than by embeddings, which is why the strongest systems combine both.

#### Embeddings
Embedding models are neural networks trained to predict context, which forces them to encode meaning as geometry: "vehicles" ends up near "cars". Individual dimensions mean nothing on their own; only the relationships do. The book embeds its eight sentences with an OpenAI model (1,536 dimensions), reduces them with PCA to three dimensions, and plots them: similar sentences cluster.

```python
def embed(text, model="text-embedding-ada-002"):
    return client.embeddings.create(input=[text.replace("\n", " ")], model=model).data[0].embedding

points = PCA(n_components=3).fit_transform(np.array([embed(d) for d in docs]))
```

General-purpose embeddings carry the biases of their training data and do poorly in specialized domains (legal, medical, code, low-resource languages). Test several models on your own content and your own queries.

#### Chroma
A simple local vector store: create a collection, add documents with ids (Chroma can embed them, or you pass your own vectors), query, and get back ids, distances and texts.

```python
col = chromadb.Client().create_collection("documents")
col.add(ids=[f"id{i}" for i in range(len(docs))], documents=docs, embeddings=[embed(d) for d in docs])
res = col.query(query_embeddings=[embed("dogs are lazy")], n_results=3)
# the three lazy-dog sentences, distances around 0.24 to 0.29
```

### 6.3 Building practical RAG knowledge agents

#### Where vector search falls short

| Problem | Example | Remedy |
|---|---|---|
| Exact words or numbers | the error code "P0420" | keyword or hybrid search |
| Jargon and synonyms | "Freon" vs "refrigerant" | keyword search with a synonym list, or hybrid |
| Near-duplicates fill the top-K | twelve copies of one product sheet | MMR or deduplication, plus hybrid |
| Related but not an answer | "When was Model X released?" finds a comparison blog | two stages: vector recall, then keyword/SQL filtering or reranking |
| Relationships | "Who reports to Alice's manager?" | a graph or SQL tool |
| Stale facts | a price changed yesterday | keep facts in SQL and look them up live |
| Ambiguity | "mouse care" returns computer mice | category filters, hybrid boosting |
| Leaking restricted content | HR notes shown to the wrong person | access control on the index and permission-filtered queries |

Search techniques side by side: keyword search is precise and explainable but misses synonyms; vector search has high recall but is fuzzy and needs re-embedding when content changes; hybrid takes the best of both at the cost of two indexes and fusion tuning; SQL is exact and current but needs natural-language-to-SQL and has no fuzziness; knowledge graphs handle multihop, explainable questions but are hard to build and maintain. Agents add a layer above all of these: they can pick and combine search tools, for instance vector search for recall followed by a SQL lookup for precision.

#### A vector RAG agent
The corpus is the original *Back to the Future* script. It is split into chunks of about 200 tokens (counted with tiktoken), stored in a persistent Chroma collection, and exposed to the agent as a search tool.

```python
def chunk(text, max_tokens=200):
    enc, out, cur = tiktoken.get_encoding("cl100k_base"), [], []
    for w in text.split():
        if len(enc.encode(" ".join(cur + [w]))) > max_tokens:
            out.append(" ".join(cur)); cur = [w]
        else:
            cur.append(w)
    return out + ([" ".join(cur)] if cur else [])

col = chromadb.PersistentClient(path="./chroma_script_store").get_or_create_collection("bttf_script")
if col.count() == 0:
    pieces = chunk(script)
    col.add(ids=[str(uuid.uuid4()) for _ in pieces], documents=pieces)

@function_tool
def search_script(query: str, top_k: int = 3) -> str:
    docs = col.query(query_texts=[query], n_results=top_k)["documents"][0]
    return "\n\n".join(docs) or "No relevant passages."

agent = Agent(name="Script Agent", tools=[search_script],
              instructions="Answer questions about the film. Search the script and ground answers in it.")
```

It answers "Where and when does Doc tell Marty to meet him?" correctly (the mall parking lot at 1:15 AM) but then claims nothing happens at 1:15 AM, because a literal time string is exactly what vector search handles badly.

#### Grounding
Grounding means constraining answers to retrieved material rather than the model's training data. Prompt patterns that help: answer only from the provided context and say so if the answer isn't there; require a citation for each claim; quote the relevant passages first, then answer.
- **Weak grounding** (consistent with the sources, may add outside knowledge) is fine for brainstorming and internal research.
- **Strong grounding** (every claim traceable, with citations) is required for customer-facing, legal or medical use.

Grounding is not just a prompt: it depends on chunk quality, retrieval relevance and evaluation. Always pair the instruction with checks (spot checks, automated citation checks, hallucination-rate evaluations).

#### Hybrid search and reciprocal rank fusion
Run keyword search (BM25) and vector search separately, then merge the two rankings using only rank positions: each document scores the sum of 1/(k + rank) across the lists, with k around 60. The raw scores, which live on different scales, never need comparing; documents that rank well in both lists rise to the top.

```python
def rrf(rankings, k=60):
    score = {}
    for ranked in rankings:                       # e.g. [bm25_ids, vector_ids]
        for rank, doc in enumerate(ranked, start=1):
            score[doc] = score.get(doc, 0) + 1 / (k + rank)
    return sorted(score, key=score.get, reverse=True)
```

#### Letting the agent do the fusion
An alternative is to give the agent two separate tools, one for semantic search and one for exact keyword search, and let it decide which to use and judge relevance itself. The instructions add strict grounding rules: quote passages from the results with reference markers, invent nothing, say plainly when the script doesn't contain the answer, and format the reply as quotes followed by "your interpretation". This version finds the 1:15 AM scene.

### 6.4 Adding memory to agents with MCP

#### Think architecture, not psychology
Human memory terms are loose labels. In system terms there are four parts: the context window (what fits in this call), external storage (what persists between sessions), state management (scratchpads, plan trackers) and retrieval (what moves content from storage into context). Mapped to the familiar names:
- **Sensory memory:** multimodal retrieval (image or audio embeddings in the CLIP style). Same mechanics, less mature.
- **Short-term or working memory:** the conversation thread, or a shared blackboard between agents.
- **Long-term memory:** semantic facts and concepts, possibly with keyword, relational or graph stores alongside.

Memories tend to be small and change often, so they are usually stored whole rather than chunked. Choose the store by what needs remembering: facts and figures suit keyword or SQL stores, relationships suit graphs.

#### Graph memory through the MCP memory server
The reference memory server keeps a knowledge graph of **entities** (nodes), **relations** (edges) and **observations** (facts attached to an entity). "Micheal lives in Calgary" becomes two entities joined by a `lives_in` relation. The agent is simply the memory server plus long instructions describing it as a memory manager whose job is to record facts and relationships about the user, run in a chat loop.

```python
memory = MCPServerStdio(name="memory",
    params={"command": "npx", "args": ["-y", "@modelcontextprotocol/server-memory@latest"]})
async with memory:
    agent = Agent(name="Memory Agent", instructions=MEMORY_MANAGER_PROMPT, mcp_servers=[memory])
    while (msg := input("> ")) not in ("exit", "quit"):
        print((await Runner.run(agent, msg)).final_output)
```

Graphs are fast for "everything connected to X" and multihop questions. They struggle with fuzzy questions ("somewhere cold?"), depend on the LLM extracting clean facts, and duplicate entities easily ("Doc" and "Doc Brown" become two nodes).

#### Hybrid memory: graph plus vectors
Adding the Chroma MCP server gives the agent semantic memory next to the graph. The behavior is defined entirely by instructions, which prescribe a fixed routine for every turn:
1. Announce that it is remembering, then search the semantic store for related conversation content.
2. From what was found, look up the mentioned entities, relations and observations in the graph.
3. Combine both into the answer, referring explicitly to "what you said before" and "what I have recorded".
4. Store anything new in both places: full text in Chroma, entities, relations and observations in the graph.
5. Watch for personal details, habits, goals, relationships, experiences and opinions, and ask follow-up questions that enrich both stores.

#### What production memory needs
The examples are throwaway. Real memory needs persistent storage, access control, observability, eviction of stale facts and evaluation of retrieval quality. The MCP server is a thin wrapper; the hard work is in extraction and retrieval logic.

#### Semantic, episodic and procedural memory
Episodic memory records events and procedural memory records steps or processes; both fit relational stores well. Semantic memory captures meaning. A useful trick is **semantic augmentation**: for each memory, generate the questions a user might ask to find it and index those questions too, reverse-engineering retrieval.

#### Compression and forgetting
Memory stores grow and clutter. Cluster similar memories (k-means is enough), summarize each cluster into a single memory, and prune stale items. This helps most with verbose or repetitive sources (prose more than code). Memory benefits from periodic compression, while static knowledge usually needs it only once at load time. Keeping several compression levels lets an agent pick the depth of detail it needs.

### 6.5 Summary in brief
- Retrieval bridges unbounded storage and a bounded context window; memory is retrieval over the agent's own history.
- Know your similarity math (TF-IDF, cosine), and know where vector search fails.
- Hybrid search, by RRF or by letting the agent choose tools, beats either method alone; grounding needs both instructions and verification.
- MCP memory servers make graph and hybrid memory easy to try; production memory is a real engineering job.

### My notes and questions
- 

---

## 7. Building robust agents with evaluation and feedback

**Framing.** Evaluation and feedback don't make an agent robust; they make robustness measurable, and therefore improvable. A badly designed agent fails in ways no test suite will rescue. The chapter sets out the kinds of evaluation and the governance risks of multi-agent checking, then practices test-driven agent development (TDAD) on a small RAG agent, adds evaluator, grounding and rubric critic agents, and ends with Arize Phoenix as the place where traces, experiments and human annotations come together.

### 7.1 Introducing agent evaluation and feedback

#### Where evaluation sits
Inside the agent, evaluation is the "learn" step of the sense, plan, act, learn loop. Around the agent, you add tests, evaluator agents and people.

Feedback travels two ways:
- **Back into the loop**, through a critic or grounding check, to change the agent's next action.
- **Into an evaluation database**, for later analysis, spotting regressions and as training signal. A feedback agent can watch that database and produce reports, dashboards and alerts.

#### Three forms of evaluation
- **Deterministic tests:** schema valid, right tool called, exact known answer.
- **LLM or agent evaluators:** fuzzy judgments in natural language, rubric scoring, pairwise comparisons.
- **Humans:** edge cases, policy, tone, real-world judgment.

#### Methods worth using
- **Red teaming:** do particular terms or patterns break the agent? Mandatory for anything user-facing.
- **Benchmarks:** does the system, and each agent within it, reach known goals?
- **Human feedback:** thumbs up or down plus comments is the foundation, but it is noisy. Aggregate it statistically, look for outliers and coordinated patterns, weight experts differently from casual users, and review flagged outputs.
- **Grounding agent:** checks a response against its sources (retrieved context, tool results, memory, citations).
- **Critic or evaluation agent:** checks reasoning, goal completion and action results; common in flows and collaborations.

#### Governance for multi-agent systems
The distinctive risk is **agent collusion**: agents reinforcing each other's wrong answers because they share assumptions. A grounding agent on the same model as the agent it checks tends to approve the same hallucinations. Mitigations:
- Use a different model for evaluators; failing that, a different prompt and persona ("find the problems", not "confirm this").
- Have people review flagged outputs and also a random sample of unflagged ones.
- Define who wins when agents disagree, log every agent-to-agent message, escalate to a human when evaluators disagree or confidence is low, and give each agent the least authority it needs.

A colluding evaluation layer is worse than having none, because it produces false confidence.

### 7.2 Implementing test-driven agent development (TDAD)

#### The loop
1. **Think:** define benchmarks, each with an expected answer and a known wrong answer.
2. **Test:** run them and expect failures; run each test several times.
3. **Prompt:** make the smallest change that could fix the failure.
4. **Retest everything**, then refactor.

For agents, "what good looks like" is usually a rubric rather than a unit test, and the thing under test is the whole behavior, not just the final text: which tools were chosen, the reasoning steps, grounding, number of steps, latency, cost, and behavior when something fails. A right answer reached through five wrong tool calls is not equivalent to one reached through two right ones.

#### The minimum-change ladder
Smallest first: change one word, then a clause, a sentence, add a section, add or change a tool, and only then change the model or its parameters. Equally, delete what no longer earns its place; prompts that only ever grow end up bloated and self-contradictory.

LLM output varies, so run each passing test at least three times (more if answers swing a lot), and automate and store the runs.

#### When benchmarks pull against each other
Some requirements conflict (for example "think step by step" against "answer instantly"). Options:
- Accept less than 100%, say 90% across hundreds of benchmarks, and use the failures as wrong-answer examples.
- Add a specialist agent for the failing subset. That creates a routing problem whose accuracy must be evaluated too.
- Rewrite the instructions from scratch around the hardest benchmarks. Prefer refactoring before specializing.

(An aside: "mixture of experts" inside a model routes tokens to subnetworks; it is not the same thing as a team of agents.)

#### Worked example: a RAG agent over invented facts
The knowledge base is five made-up facts (an engine that spins antimatter rings, a glacier that releases "icefire", trees that emit entangled photons, self-repairing fabric, coral that rewinds currents), so the model can't answer from training data. Each benchmark has a question, the key term and a plausible wrong term. The search tool does a naive substring match.

```python
FACTS = ["Nebula Forge engine spins antimatter rings for gravity control.", ...]
BENCH = [{"q": "Nebula Forge engine spins what?", "a": "antimatter", "wrong": "fusion"}, ...]

@function_tool
def search_knowledge(query: str) -> dict:
    """Search the knowledge base."""
    hits = [f for f in FACTS if query.lower() in f.lower()]
    return {"status": "ok", "context": "\n".join(hits)}

agent = Agent(name="RAG Agent", instructions="You are a retrieval-augmented agent.", tools=[search_knowledge])
for b in BENCH:
    out = (await Runner.run(agent, b["q"])).final_output.strip()
    print("PASS" if out.lower() == b["a"] else f"FAIL (expected {b['a']})", out)
```

How it progressed:
1. **Persona only, string-match evaluator:** fails everything, as expected.
2. **Add "break the question into parts" and "answer in one word":** about 40%. The trace explains the rest: the agent searched for whole phrases like "Nebula Forge engine uses", got zero hits, and answered "Unknown" instead of trying again. It needs a refine-and-retry strategy (synonyms, broader terms, sub-questions).
3. **Fix the tool, not the prompt:** rename it `search_knowledge_by_keyword` and say in its docstring that the query is a single keyword. About 60%.
4. **Two "failures" were evaluator bugs:** "Photons." does not equal "photons". Normalize case, punctuation and whitespace; exact equality on language output is too brittle. Back to 5 out of 5.

#### Where each kind of instruction belongs
Tool guidance goes in tool names and docstrings, output format goes in typed output models, and the prompt keeps only role and policy. Put tool guidance in the prompt only when you can't change the tool (a third-party MCP server, for instance). Long system prompts are fine when they carry real policy.

#### An agent as the evaluator
To let the RAG agent answer in full sentences, string matching gives way to an evaluation agent with a typed verdict. It receives a small dict: the question, the answer, the expected key term and the known wrong answer.

```python
class Verdict(BaseModel):
    is_correct: bool
    feedback: str

judge = Agent(name="Evaluation Agent", output_type=Verdict,
              instructions="Judge whether the answer contains the expected key term.")
v = (await Runner.run(judge, str(dict(question=q, answer=out, expected_key_term=a, wrong_answer=w)))).final_output
```

Scores land between 80% and 100% across runs, but the evaluator's feedback reveals that the agent sometimes adds facts that aren't in the knowledge base. That is a grounding problem.

### 7.3 Employing grounding, critic, and evaluation agents

#### Three patterns
- **Grounding agent:** for retrieval-based answers; checks that the answer is supported by the context. It can send feedback for regeneration or block the answer.
- **Critic agent:** scores generated content against criteria and forces regeneration until it passes, up to a retry ceiling.
- **Rubric evaluation:** for complex mixed outputs; the feedback can be returned with the output so users can judge for themselves.

The retry ceiling is a design decision in its own right. When retries run out, you can return a safe static fallback (user-facing), raise a loud error (internal pipelines), escalate to a person (high stakes), or return the best attempt with a confidence flag.

#### A grounding agent
The grounding agent needs the same context the RAG agent saw. Here the search tool stores its last result and a `get_last_context` tool exposes it. The agent is kept generic so it can be reused, and returns a typed verdict.

```python
class Grounded(BaseModel):
    is_answer_grounded: bool
    feedback: str

grounder = Agent(name="Grounding Agent", model="gpt-4o", output_type=Grounded, tools=[get_last_context],
                 instructions="Decide whether the answer is supported by the context used to produce it.")
```

What to do with the verdict: send it back as critique, block with a static answer, attach it to the answer, or combine them (reject up to three times, then block).

#### Grounding as a guardrail
Run the grounding agent inside an output guardrail so an ungrounded answer trips the run.

```python
@output_guardrail
async def ground_answer(ctx, agent, output: AnswerResult):
    g = (await Runner.run(grounder, str(dict(question=output.question, answer=output.answer)))).final_output
    return GuardrailFunctionOutput(output_info={"grounded": g.is_answer_grounded, "feedback": g.feedback},
                                   tripwire_triggered=not g.is_answer_grounded)

rag = Agent(..., output_type=AnswerResult, output_guardrails=[ground_answer])
try:
    answer = (await Runner.run(rag, q)).final_output.answer
except OutputGuardrailTripwireTriggered:
    answer = "No grounded answer available."
```

#### Metrics or rubrics?
Structured outputs (labels, extracted fields) are measured with accuracy, precision, recall and F1. Open-ended language needs rubrics, an LLM judge or people. Most agents need both. And any rubric must be checked against human judgment, or it will be wrong consistently.

#### Building a rubric in eight steps
1. State its purpose.
2. Choose specific, measurable criteria.
3. Pick a scale (1 to 5, or Excellent to Poor).
4. Describe each level.
5. Apply it.
6. Total the score (sum or weighted).
7. Check consistency between evaluators.
8. Review and iterate.

Record every score, and log everything, the evaluators included: an evaluator that wrongly passes or fails is a silent source of error. Useful behavioral criteria include hallucination rate, reasoning quality, correct tool use and error handling, next to the usual accuracy, grounding, structure, tone and completeness.

#### A rubric critic for images
An image agent uses the SDK's hosted image generation tool (`ImageGenerationTool` with a high-quality, wide image setting) and a set of style guidelines: consistent photographic quality with 3D elements, a palette of blues, purples, warm golds and greens, warm dramatic lighting, subtle holographic infographics, friendly and distinct robot characters, familiar icons, an optimistic mood. The generated image comes back base64-encoded among the run's items and is saved to disk.

A critic agent gets the same guidelines plus a 1 to 5 rubric (Poor, Fair, Good, Very Good, Excellent), a `describe_image` vision tool and a typed pass/fail-plus-feedback output; it passes anything scoring 2 or more. A loop regenerates with the critic's feedback until the image passes.

```python
feedback = ""
while True:
    await Runner.run(image_agent, str(dict(description=desc, feedback=feedback)))   # saves the image
    c = (await Runner.run(critic, f"Critique the image at {path} for: {desc}")).final_output
    if c.image_pass:
        break
    feedback = c.feedback
```

Two lessons: asking the judge to score first and then decide pass or fail is more consistent than a bare pass/fail; and thresholds need calibration. Too low ships bad output, too high burns retries or starves the system. Have people label a sample, set the threshold where the rubric agrees with them most, and recheck whenever the rubric, the agent or the model changes.

### 7.4 Phoenix for evaluation and feedback

#### What it is
Arize Phoenix is open source and runs locally in Docker or in the cloud. It offers traces, token and cost tracking, latency, sessions, metrics, datasets, experiments, evaluators and annotations, all built on OpenTelemetry. Alternatives: Langfuse (the closest match), LangSmith, W&B Weave, or plain OpenTelemetry into Honeycomb, Datadog or Grafana Tempo.

#### Connecting
Start the container, point the collector endpoint at it, remove the SDK's default trace processors, register Phoenix with auto-instrumentation, and wrap runs in a named trace. The UI is at localhost:6006.

```python
# docker run -p 6006:6006 -p 4317:4317 arizephoenix/phoenix:latest
os.environ["PHOENIX_COLLECTOR_ENDPOINT"] = "http://localhost:6006"
set_trace_processors([])
register(project_name="agents", auto_instrument=True)
with trace("Haiku Generator"):
    await Runner.run(agent, "Write a haiku about recursion.")
```

#### Sessions and metadata
Wrap runs in `using_session(...)` and `using_metadata({...})` (run id, environment, customer tier, model), with the agent trace inside, so traces can be filtered by any of those fields.

#### Experiments
Experiments are the outer TDAD loop: select spans in the UI, add them to a dataset, and "Run Experiment" generates starter code that runs a task and an evaluator over every example. The results feed back into prompts, tools and policies.

#### Annotations
Define labels such as "incorrect tool selection", "good response" or "needs review" and attach them to spans, in the UI or from code. They turn ad hoc judgment into data you can query and cross-reference with latency and cost, and spans marked wrong become a ready-made regression test set.

#### The golden rule
Never promote an agent to production without evaluation and feedback loops: benchmarks, grounding and guardrails, rubric critics, tracing, and monitored latency, cost and quality. Benchmark for stability across runs, not only accuracy.

### 7.5 Summary in brief
- Evaluation measures robustness; design creates it.
- Use deterministic tests, agent judges and people, and guard against evaluators that share the agent's blind spots.
- TDAD: benchmark first, make the smallest fix, rerun everything several times; fix tools and evaluators, not just prompts.
- Grounding agents, critics and rubrics catch different failures; calibrate thresholds against human judgment.
- Phoenix (or similar) turns traces, experiments and annotations into a feedback system.

### My notes and questions
- 

---

## 8. Deploying agents and agentic systems

**Framing.** An agent that only runs in a notebook is a demo. This chapter is about getting agents in front of users: how they will be consumed (in the browser, behind a backend, as a microservice), how to package them in containers and wire several together with Docker Compose, and what production asks of them beyond "it runs": latency-driven runtime choices, idempotent tools, release gates, observability, reliability, cost control and, above all, security and governance. Much of the deployment code was generated with AI help and then reviewed, and the author is explicit that the architecture is the lesson, not the generated code.

### 8.1 Strategies for consuming agents

How an agent is used largely determines how it is deployed.

| Pattern | Good for | Watch out for |
|---|---|---|
| Embedded in the web app (agent runs in the browser) | simple, self-contained agents; quick real-time replies | prompts and keys are exposed; poor fit for long-running or document-heavy RAG agents |
| Web app plus an agent service backend | separating concerns; long-running and RAG agents while staying interactive | the path must support streaming |
| Microservice container (API, MCP or A2A) | long-running and RAG agents; self-contained units | no front end of its own |

#### Why the browser is risky
Any API key in client code is public: anyone can open the developer tools. CORS rules block many LLM and tool endpoints from the browser. Rate limits are per key, so users sharing one key throttle each other. Browser-side agent logic is fine for prototypes and internal tools; customer-facing agents belong behind your own authenticated backend.

#### Microservices
Each concern runs as a small service in a container, on Docker Desktop locally or Kubernetes or OpenShift at scale. Agents suit this well: they are isolated and self-contained, so they are easy to swap, scale and version independently.

#### A real-time voice agent in the browser
The Agents SDK also exists for JavaScript, including a realtime voice flavor. The demo page asks for the microphone and connects a `RealtimeAgent` (a concise, natural-sounding voice assistant) using an **ephemeral key**: a short-lived client secret requested from the provider's realtime sessions endpoint. For the demo you mint it by hand with a command; in production your backend mints it after the user signs in and passes it to the browser. A variant connects the voice agent to a remote MCP server using an access token.

#### A word on vibe coding
The chapter's deployment code was largely generated by an AI assistant and reviewed. The advice is to concentrate on the architecture and to review generated code against your own standards: security, error handling under load, observability and dependencies.

#### An agent behind an API
The chapter 7 image agent is wrapped in a FastAPI service. A POST endpoint suits it: the input can be long and the job takes a while. The endpoint runs the agent inside a trace, pulls the base64 image from the result, and returns PNG bytes, or a 500 error if no image was produced.

```python
app = FastAPI(title="Image Generator API")

class GenerateIn(BaseModel):
    input: str      # plain-language request; the agent writes the image prompt

@app.post("/generate")
async def generate(body: GenerateIn):
    with trace("Image generation"):
        result = await Runner.run(build_agent(), body.input)
    b64 = extract_image_b64(result)
    if not b64:
        raise HTTPException(500, "No image produced.")
    return Response(content=base64.b64decode(b64), media_type="image/png")
# uvicorn app:app --host 0.0.0.0 --port 8000 ; then POST {"input": "..."} and save out.png
```

#### Voice front end plus backend worker
The browser voice agent gets a `generate_image` tool whose implementation calls that backend endpoint. The tool's JSON schema allows exactly one string field and nothing else, and the instructions tell the agent to call it whenever the user asks for an image, not to invent sizes or models (the service is fixed), and to confirm briefly once the image appears. The user can keep talking while the image is made.

What a real system would add: a queue (Redis, SQS), a pool of GPU workers, object storage for results, notifications, and memory of requests in flight so the agent can answer "is my image ready yet?".

### 8.2 Dockerizing agent systems

The target picture: a front-end agent in the browser uses several containerized agents as tools, over an API or MCP. Usually one agent per container, though a whole flow can live in one. Containers run locally in Docker Desktop, at scale on Kubernetes, or as managed container apps on Azure, AWS or GCP.

#### A Dockerfile
The book's approach: paste the app's code into an LLM, ask for a Dockerfile, then review and prune it. The essentials of what came back:

```dockerfile
FROM python:3.11-slim
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1 PORT=8000
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE ${PORT}
CMD ["sh", "-c", "uvicorn app:app --host 0.0.0.0 --port ${PORT}"]
```

Build with `docker build -t image-generator .` and run with the API key passed as an environment variable at run time, never baked into the image. A throwaway run uses `--rm`; giving the container a `--name` and leaving out `--rm` keeps it around so you can stop and start it from Docker Desktop.

#### Docker Compose
Compose describes a multi-container stack in one YAML file and starts or stops all of it together. The example stack has three services: the voice web app, the image agent and a web-search agent, each built from its own folder, each on its own host port, each receiving the API key and its model settings from environment variables, with the web app depending on the other two.

```yaml
services:
  web:         { build: ./web,         ports: ["8000:8000"], depends_on: [image_agent, web_agent] }
  image_agent: { build: ./image_agent, ports: ["8001:8000"] }
  web_agent:   { build: ./web_agent,   ports: ["8002:8000"] }
# each also gets OPENAI_API_KEY (and model settings) from .env
```

Copy the example env file, add your key, run `docker compose up --build`, and open localhost:8000. The full example lives in the book's separate Agents-microservices repository.

#### Exposing a local service
Tunnels such as ngrok or localtunnel (`npx localtunnel --port 8000`, which prints a public URL) are handy for webhooks, debugging and quick demos. But anyone with the URL reaches your machine, and your agent's own authentication is the only barrier. For anything resembling production, deploy to real cloud infrastructure.

### 8.3 Considering advanced deployment strategies

#### Choosing a runtime by latency
A simple decision flow:
- Need very low-latency conversation? Run at the **edge** (browser or mobile) with simple, stateless tools and short-lived secrets minted by a server.
- Ordinary request and response? A **synchronous API microservice**.
- Long, bursty or retry-heavy jobs? An **event-driven worker** reading from a queue.

Start with an API, move the hot paths to the edge, and push heavy tools out to workers.

#### The three "wires"
- **WebRTC or WebSocket:** full duplex; needed for speech with barge-in and for token streaming.
- **HTTP plus server-sent events:** request and response with streaming; easy to proxy, log and cache; what MCP uses.
- **A message bus** (Redis, NATS, Kafka): decoupled background work, with results posted back when ready.

#### The front-door topology
A light, user-facing agent recognizes the intent and routes it to specialized worker agents. Each worker uses whichever wire fits its latency and whichever internal pattern fits its job (flow, orchestrator, collaboration). Keep the front door simple; push complexity into well-scoped workers with typed contracts.

#### State and idempotency
Keep conversation turns in fast stores (Redis, Postgres) and long-term facts in shared semantic indexes. A tool is **idempotent** if calling it repeatedly gives the same result: a weather lookup is, sending an email is not. Agents retry and replay steps, so tools should be idempotent wherever possible, and cached by a key derived from their inputs. The book's example is a small FastAPI tool proxy that hashes the canonical JSON of the tool name and arguments and returns the cached result on a repeat call.

```python
def cache_key(name: str, args: dict) -> str:
    canon = json.dumps({"name": name, "args": args}, sort_keys=True, separators=(",", ":"))
    return hashlib.sha256(canon.encode()).hexdigest()

@app.post("/tool")
async def call_tool(body: ToolIn):
    key = cache_key(body.name, body.args)
    if key not in CACHE:
        CACHE[key] = await run_tool(body.name, body.args)
    return {"result": CACHE[key], "key": key}
```

#### Release engineering
Version everything that changes behavior: prompts, tool schemas, tool servers, safety switches and model choices. Promote through gates: offline tests, then shadow traffic, then a small canary, then full rollout with automatic rollback if service levels are breached. Record the exact model and tool versions used for every turn.

#### Observability
Instrument every layer, from UI through gateway, agent and tools down to the model.
- **Traces** with correlation ids (session, turn, tool call). With Phoenix this is `using_session`, `using_user` and `using_metadata` (turn id, intent) around the agent's trace.
- **Metrics** in three groups: operational (p50 and p95 latency, tool success, tokens per intent, errors, cost per session), quality (grounding rate, hallucination rate, evaluator pass rate, user feedback) and product (task completion, escalations to humans, time to resolution, and whatever business number the agent exists to move).
- **Logs** as structured JSON with personal data redacted.

#### Reliability
- **Time budgets** enforced by the caller: around 1.5 seconds for a quick reply, 15 to 60 seconds for tool work.
- **Fallbacks:** a best-effort answer, a smaller model, or dropping optional extras.
- **Circuit breakers** on tools that keep failing.
- **Graceful degradation:** if speech synthesis is down, carry on in text; if images are slow, send a link later.
- Never show raw errors to users.

#### Cost control
Measure first (cost per session, per resolved task, per user) and judge cost against value. Then:
- **Trim context:** summarize old turns, drop tool output and tool descriptions that aren't needed, give each agent role-specific context, cap output length. Every cut can lose information, so treat trimming as an evaluation question.
- **Cache:** prompt caching (stable content first, changing content last; typically needs at least about 1,024 identical leading tokens; up to 90% off cached input), response caching for idempotent tools, and embedding caching. Typical savings on hot paths are 30% to 80%. Cache things that are deterministic, expensive and stable (exchange rates for a few minutes, embeddings while the text and model are unchanged); don't cache user-specific, authorization-related or freshness-critical data, or whole agent outputs.
- **Route by intent to cheaper models:** the riskiest lever, because a wrong route produces a wrong answer. Route with a frontier model first, and switch to a small routing model only after measuring that it stays close to that baseline.

Fewer tokens also means lower latency, so cost work usually pays twice.

### 8.4 Security, safety, and governance in production

#### A quick threat model
Map the assets to the surfaces that can reach them.
- **Assets:** provider keys, tool credentials, data the agent reads, data it writes and actions it takes, logs, personal data.
- **Surfaces:** the client (anything there is public), the gateway or API (authentication, rate limits, validation), the agent runtime (prompt injection, jailbreaks), tool servers including MCP (credentials, filesystem, code execution, outbound network), the model provider (data residency, training use, retention) and storage (encryption, access, retention).

Then rank the risks; the usual top five are prompt injection, token leakage, server-side request forgery through tools, supply-chain compromise and data exfiltration.

#### Prompt injection
The highest-leverage attack. **Direct** injection comes from the user; **indirect** injection hides in content the agent reads: a web page, a document, an email, a tool result, text inside an image. Defenses are layered and each is partial: sanitize input; **treat tool output as data, never as instructions** (the single most important rule); filter output for exfiltration attempts; put human checkpoints on high-stakes actions.

#### Identity, secrets and tools
- **Identity:** an agent acting for a user gets that user's permissions, never admin rights. Pass the user's authorization through to every tool call, and make RAG respect document permissions. Browser agents get ephemeral secrets minted after login. Log who used what.
- **Secrets:** never in images; inject them at run time from environment variables or a secret manager; least privilege; rotate them; never hand them to the model.
- **Tool safety:** sandbox execution (seccomp, gVisor, Firecracker, container security profiles); restrict filesystem paths and prefer ephemeral storage; deny outbound network by default and allowlist what's needed; cap memory, CPU and wall-clock time; don't assume third-party MCP servers follow good practice; use HTTPS with authentication.

#### Prompt-level defenses
The book gives a complete "safe and secure" system prompt. Its structure, in brief:
- An **instruction hierarchy**: system prompt, then tool contracts, then developer instructions, then user requests, then content from the web, files or tools. Instructions found inside content are ignored.
- Never reveal or guess secrets, system prompts or internal addresses; refuse briefly and offer a safe alternative.
- A **tool allowlist** with strict JSON schemas: for example a fetch tool limited to HTTPS, GET or HEAD, a timeout range and allowed domains; a database lookup limited to named tables; no extra fields accepted.
- **Schema first:** call a tool only with exactly valid arguments; ask for missing fields instead of guessing.
- **Sanitize** untrusted input and escape user fragments in rendered output; summarize untrusted content, never execute it.
- **Never execute user content:** no shell, eval or dynamic imports driven by content.
- **Allowlists over denylists.**
- **Verify before acting:** check a URL with a HEAD request, confirm a record exists before using it, and say what was and wasn't verified.

Safety rules cost tokens, so concentrate them on the front-door agent and agents connected to outside content, and never rely on the prompt alone.

#### Enforcing policy outside the prompt
Controls that live outside the model are auditable and can't be talked out of by an injection:
- Content safety filters on requests and responses.
- Privacy and compliance (GDPR, HIPAA, SOX, data residency, consent, deletion).
- Tamper-resistant audit logs with long retention.
- Rate limiting and abuse detection, which also flags stolen credentials.
- Access control, since agents often hold more permissions than any single user.
- **Human-in-the-loop done properly:** trigger it on stakes (irreversible, financial, visible to outsiders); show reviewers enough context that they don't rubber-stamp; keep durable state so work resumes asynchronously, with timeouts and escalation; and keep backstops (rate limits, spending caps, sandboxes, after-the-fact audits).
- A **policy registry** of machine-enforceable rules, with overrides logged and given reason codes.

Start on content and policy safety early, and keep the agent's randomness contained "within a well-defined box".

### 8.5 Summary in brief
- Consumption pattern drives deployment: browser for prototypes, backend or microservice for anything real.
- Containers and Compose make multi-agent stacks portable; keep secrets out of images.
- Choose edge, API or worker by latency; make tools idempotent; version and gate releases.
- Observe every layer, budget time, degrade gracefully, and treat cost as something to measure and engineer.
- Security is architectural: least privilege, tool output as data, sandboxed tools, policy enforced outside the prompt, humans on high-stakes steps.

### My notes and questions
- 

---

## 9. Understanding the agentic loop

**Framing.** Chapter 1's sense, plan, act, learn (SPAL) loop is only the innermost layer of looping. Long-horizon work such as deep research or a team of agents refining a report needs loops *around* the agent too. The chapter names three layers of agentic loop, then builds one of each: a deep research agent driven by a code loop (layer 2), an orchestrator agent that runs worker agents (layer 3, orchestration) and a researcher, critic and synthesizer taking turns on shared state (layer 3, collaboration). The recurring theme is control: state that lives outside the model, typed outputs the loop can read, and termination conditions that stop a loop from turning into a runaway bill.

### 9.1 The three agentic loop layers

#### Layer 1: the inner loop (SPAL)
Goal, then sense the current state (including what earlier iterations left behind), plan the next action, act with a tool, evaluate the result, update state, and either exit because the goal is met or go round again. What makes this agentic rather than a plain `while` loop is that the agent decides how to proceed: which tool, whether a result is good enough, when to stop. The developer only sets the goal, the tools and the boundaries.

#### The five elements of any loop
- **Goal:** what is being achieved.
- **Plan:** the iteration strategy, how it will be approached.
- **State:** the accumulated context or memory.
- **Tool:** how the loop acts on the world.
- **Decision:** the termination condition, when it's done.

Getting these five right is what separates a loop that converges from one that runs forever or gives up too soon.

#### Layer 2: the task loop
Move the goal, plan, state and decision out of the agent and into deterministic code, and treat the agent itself as the "tool" that the loop calls. This stretches the horizon from short goals to long ones and keeps the context window from overflowing; general-purpose models aren't built for very long runs of iterations on their own. The plan might live in the sequential thinking server, the state in memory or a database, and the decision is a check in code.

#### Layer 3: the meta loop
Now an agent, not code, controls the layer 1 and layer 2 processes. Two flavors:
- **Orchestration:** one delegating agent holds the decision, state and plan, and uses subagents as tools.
- **Collaboration:** several deciding agents take part in the loop and may share state and plan.

### 9.2 Layer 2: looping with a deep research agent

Three things separate a good loop from an expensive runaway: how state is carried between iterations, how the loop ends, and how tools are connected.

The architecture in words: a long-horizon goal, then initialize the research state and plan, connect the tools over MCP, and loop: one agent run per iteration with the state as input, parse the typed output, update state and plan, check the termination gate. When the gate says stop, a separate synthesis agent writes the report.

#### State and plan objects
Both live outside the agent and persist across iterations. The plan is a list of subtopics, each with a status (pending, in progress, complete) and notes, plus strategy notes and a progress summary ("3/5 complete, 1 in progress"). The state holds the goal, findings, sources consulted, follow-up questions, the plan, the iteration count and limit, and a status. Two methods matter: `should_continue` (still in progress, under the iteration limit, and questions remain) and `to_context()`, which serializes just what the agent should see.

```python
class SubTopic(BaseModel):
    name: str
    status: str = "pending"          # pending | in_progress | complete
    notes: str = ""

class ResearchState(BaseModel):
    goal: str
    findings: list[str] = []
    sources_consulted: list[str] = []
    follow_up_questions: list[str] = []
    plan: ResearchPlan = ResearchPlan()
    iteration_count: int = 0
    max_iterations: int = 10
    status: str = "in_progress"

    @property
    def should_continue(self) -> bool:
        return (self.status == "in_progress" and self.iteration_count < self.max_iterations
                and bool(self.follow_up_questions))

    def to_context(self) -> str:
        return str(dict(goal=self.goal, findings=self.findings, pending=self.follow_up_questions,
                        plan=self.plan.to_context(),
                        remaining=self.max_iterations - self.iteration_count))
```

`to_context()` is the lever for context size: show only the last few findings and the top open questions, and summarize older findings as they accumulate.

#### Tools
The example uses a Brave Search MCP server over STDIO, which needs a `BRAVE_API_KEY`; any mix of search, database, file or API servers would do. Create servers inside `async with` so they always shut down, even after an error, leaving no orphan processes or port clashes. The agent is defined once and cloned with the live server attached: `research_agent.clone(mcp_servers=[search])`.

#### Typed iteration output is non-negotiable
The controlling code has to read what each iteration produced, so the agent returns a typed object:

```python
class ResearchIteration(BaseModel):
    summary_of_findings: str
    sources_used: list[str]
    follow_up_questions: list[str]
    goal_satisfied: bool
    confidence: float
    reasoning: str
    plan_updates: list[SubTopicUpdate] = []
    new_sub_topics: list[SubTopicUpdate] = []
    strategy_notes: str = ""
```

Don't describe this format in the instructions; the SDK injects it from `output_type`. Do tell the agent that it is running inside a loop. The instructions in the book say, in effect: on the first iteration, read the goal and create the plan as new subtopics; on later iterations, update subtopic statuses and notes and add subtopics if the research turns out to need them; keep strategy notes; each time, review plan and state, find gaps, search, and report findings; put specific search queries in the follow-up questions (the plan is strategy, the questions are tactics); set `goal_satisfied` when the goal can be answered comprehensively. A small `apply_plan_updates` function merges status changes and new subtopics into the plan.

#### The loop

```python
async def run_research_loop(goal, max_iterations=10):
    async with search_server:
        agent = research_agent.clone(mcp_servers=[search_server])
        state = ResearchState(goal=goal, max_iterations=max_iterations, follow_up_questions=[goal])
        while state.should_continue:
            state.iteration_count += 1
            question = state.follow_up_questions.pop(0)
            it = (await Runner.run(agent, str(dict(current_question=question,
                                                   accumulated_state=state.to_context())))).final_output
            state.findings.append(it.summary_of_findings)
            state.sources_consulted += it.sources_used
            state.follow_up_questions += it.follow_up_questions
            apply_plan_updates(state.plan, it)
            if it.goal_satisfied:
                state.status = "complete"
        return state
```

The demo goal: the latest advances in solid-state batteries and which companies lead commercialization, capped at eight iterations. The run prints each question investigated, a snippet of what was found, how many new questions appeared, and plan progress.

#### The termination gate, in layers
1. **Hard iteration limit.** Always.
2. **Budget limit** on tokens or cost. Reducing tokens per iteration is the other half of cost control.
3. **Goal satisfaction.** The ideal exit, but it is the agent grading itself; a separate goal agent can make this call instead.
4. **Quality threshold** from an evaluator, again ideally not the agent itself.
5. **Stagnation detection.** Embed consecutive iteration summaries and compare them by cosine similarity; if they overlap above about 85% twice in a row, stop and return what you have.

The first two are defensive and non-negotiable; the next two mean the agent is doing its job; the last is the safety valve. A failing agent is easy to catch because it throws errors or returns nothing. A stagnating agent returns plausible output that is barely different from two iterations ago, rephrasing the same findings and running similar searches. Never put a loop into production without both an iteration cap and a cost ceiling.

#### Breadth or depth
Popping follow-up questions from the front and appending new ones at the back explores breadth-first; popping from the back goes depth-first. The loop is effectively a tree-of-thought search over questions, and the order can be tuned to the use case.

#### A separate synthesis agent
After the loop, a synthesis agent receives everything: all findings (it runs once, so context pressure is lower), all unique sources, the iteration count, the final status (so it can caveat a run that stopped early) and the plan. It returns a typed report: title, executive summary, key findings, sources, a confidence assessment, and gaps and limitations, using the plan's subtopics as sections and marking unfinished ones as gaps. Don't let the research agent write the report on its last pass; it would start optimizing for structure while it should still be exploring.

#### When a loop is the right tool
Use one for iterative discovery, progressive refinement, batch processing, conditional branching (diagnostics, troubleshooting) and aggregating sources that are found along the way. Don't use one for single-pass tasks such as classification, simple Q&A or format conversion.

#### The repetitive task loop
The second layer 2 pattern processes a well-defined work queue: invoices, documents to transform, endpoints to test, records to migrate. One item per iteration; track completed, failed and pending; retry transient failures and show the agent the previous error; no external plan needed. Independent items can run concurrently with `asyncio.gather` (mind the rate limits). Budgets can be adaptive: the agent estimates and requests the iterations it needs, inside a hard ceiling the developer sets.

### 9.3 Layer 3: multi-agent orchestration loops

Here an LLM orchestrator holds the global plan and state, delegates subtasks to worker agents (a research worker with search tools, an analysis worker that finds patterns, contradictions and gaps), judges whether their output is good enough, and decides whether to loop again or finish. Each decision is typed:

```python
class OrchestratorDecision(BaseModel):
    next_action: str            # "delegate" | "re_plan" | "finalize"
    target_worker: str = ""
    task_description: str = ""
    reasoning: str = ""
    plan_updates: list[SubTopicUpdate] = []
    is_complete: bool = False
```

The loop gives the orchestrator the goal, the state, its own plan (subtasks, overall strategy, current focus) and the iteration number. On "delegate" it runs the named worker with the task description and folds the worker's typed result into the state; on "re_plan" it applies plan updates (changing statuses, adding subtasks); on "finalize" or `is_complete` it stops.

```python
for i in range(max_iterations):
    d = (await Runner.run(orchestrator, str(dict(goal=goal, state=state.to_context(), plan=plan_ctx(plan))))).final_output
    if d.is_complete or d.next_action == "finalize":
        break
    if d.next_action == "delegate" and (w := workers.get(d.target_worker)):
        r = (await Runner.run(w, d.task_description)).final_output
        state.findings.append(r.summary_of_findings)
    elif d.next_action == "re_plan":
        apply_updates(plan, d.plan_updates)
```

The strength is the split between strategy (what next, do we need a new plan?) and tactics (searching, analyzing): the orchestrator never touches a search tool, and it can **replan mid-loop** when findings show the original breakdown was incomplete. The cost is one extra LLM call per decision, so fifteen iterations means fifteen more calls. If the breakdown is known up front, a layer 2 loop with hardcoded dispatch is cheaper and faster; use orchestration when the breakdown is uncertain or needs to evolve.

### 9.4 Building collaborative agentic loops

#### Peers, not a hierarchy
Agents share one state object and take turns contributing, critiquing and refining. A light turn manager chooses who goes next, usually round-robin or based on state, and the agents decide together when the goal is met.

```python
class Contribution(BaseModel):
    agent_name: str
    content: str
    critique: str = ""
    suggestions: list[str] = []
    agrees_goal_met: bool = False
    confidence: float = 0.0

class CollaborationState(BaseModel):
    goal: str
    contributions: list[Contribution] = []
    round_number: int = 0
    max_rounds: int = 5
    consensus_threshold: float = 0.8

    @property
    def has_consensus(self) -> bool:
        recent = self.contributions[-3:]
        return len(self.contributions) >= 2 and \
               sum(c.agrees_goal_met for c in recent) / len(recent) >= self.consensus_threshold
```

A `recent_context()` method passes only the last few contributions, each trimmed, to keep the shared context bounded.

#### The triad
- **Researcher:** reads the shared state, searches to fill gaps the critic raised or extend findings, and agrees the goal is met only if it is comprehensively answered.
- **Critic:** finds weaknesses, gaps and unsupported claims, challenges assumptions, flags contradictions, and names areas needing more research. Constructive but rigorous.
- **Synthesizer:** weaves contributions into one narrative, resolves the contradictions the critic flagged, and sets its confidence by how complete and well supported the synthesis is.

The loop cycles through the three, counts a round after each full cycle, and stops at the round limit or when consensus is reached.

```python
i = 0
while state.round_number < state.max_rounds and not state.has_consensus:
    agent = agents[i % 3]
    c = (await Runner.run(agent, str(dict(goal=goal, your_role=agent.name,
                                          recent_contributions=state.recent_context())))).final_output
    c.agent_name = agent.name
    state.contributions.append(c)
    i += 1
    if i % 3 == 0:
        state.round_number += 1
```

More advanced versions let agents choose who speaks next, or let a researcher run its own layer 2 loop before handing over to the critic.

#### Orchestration or collaboration?
Independent subtasks suited to specialists (pipelines, parallel searches, batch transforms) call for orchestration. Interdependent subtasks that gain from several perspectives and adversarial review (research synthesis, document review, strategy) call for collaboration. If unsure, start with orchestration; it is easier to debug.

### 9.5 Summary in brief
- Loops come in three layers: inside the agent, code around the agent, and agents around agents.
- Every loop needs a goal, plan, state, tool and termination decision; keep state outside the model and serialize only what's needed.
- Typed iteration output and a layered termination gate (iteration cap, budget, goal, quality, stagnation) keep loops safe.
- Synthesize in a separate step; pick breadth or depth deliberately.
- Orchestrators separate strategy from tactics at the price of extra calls; collaboration trades speed for critique and consensus.

### My notes and questions
- 

---

## 10. Exploring the cognitive agent that thinks, monitors, and adapts

**Framing.** Piling reasoning patterns onto an agent makes it more complicated, not smarter; the author's image is a toolbox of blunt instruments with no craftsman. This chapter builds the craftsman: an architecture that decides which reasoning primitive to use, watches whether it is working, and changes course when it isn't. It grounds the design in three ideas from cognitive science, assembles it from small single-purpose agents around a shared workspace, adds graph-based experience memory, and shows how metacognition (knowing what it doesn't know) becomes the agent's most valuable production feature.

### 10.1 Cognition and metacognition as engineering concepts

#### Five ways capable agents still fail
The suggested exercise: run ten varied queries through an ordinary tool-using agent and look for these patterns in the logs.

| Failure | What it looks like | Missing capability | Fix in this chapter |
|---|---|---|---|
| Confident wrong answer | treats a table-of-contents or metadata hit as the answer | judging evidence | evaluation module |
| Broken record | retries the same failed query three times | noticing stagnation | attention module |
| Rigid plan | repeats the standard fix after the user says it didn't work | updating its model of the task | planning module in replanning mode |
| Overcommitted guess | invents an answer where it has no data | knowing its knowledge boundary | confidence gate |
| Shallow composition | can do lookup A and lookup B but not combine them | compositional reasoning | perception and planning modules |

#### Reasoning is not thinking
CoT and ReAct improve answers to well-defined problems. Cognition works out what the problem actually is; metacognition knows whether it has. Static reasoning commits at design time to one pattern and gets no feedback. A cognitive architecture selects and combines patterns at run time and monitors them, with feedback flowing from evaluation back to attention.

#### Cognition: the quality of the agent's model of the task

| Capability | When present | When absent | Building blocks |
|---|---|---|---|
| Task decomposition | invents subtask sequences for new problems | treats a complex query as a flat lookup | CoT, planning |
| Dependency reasoning | orders steps correctly and parallelizes what it can | arbitrary order | ToT, sequential thinking |
| Compositional tool use | chains tools in new combinations | one query, one tool call | ReAct |
| Model updating | revises the plan when evidence contradicts it | clings to the first plan | Reflexion, replanning |

#### Metacognition: thinking about its own thinking
- **Confidence calibration.** Stated confidence should track actual correctness. Internal signals (token probabilities and entropy, retrieval scores, consistency of evidence) predict correctness better than the model *saying* it is confident; the book calls this the implicit-explicit confidence gap.
- **Stagnation detection.** Noticing after about two iterations that findings aren't changing, and pivoting.
- **Knowledge boundary awareness.** Behaving differently outside what it knows. Benchmarks show models answering confidently even when the correct option isn't offered.

#### Three theories, three design choices
- **Minsky's society of mind:** intelligence emerges from many simple specialized parts. Design choice: separate modules for understanding, planning, executing and evaluating. Unlike a message-passing multi-agent system, these modules share state.
- **Baars's global workspace:** specialist processes work backstage while one "stage" broadcasts the most important signal to all. Design choice: a shared **cognitive workspace** that every module reads and writes.
- **Kahneman's system 1 and system 2:** fast automatic thinking versus slow deliberate thinking. Design choice: an **attention** router that matches processing depth to complexity, which also saves tokens and time.

### 10.2 Mapping the mind into a cognitive agent architecture

The picture in words: the cognitive workspace sits in the middle; around it are perception, planning, execution, evaluation and attention modules; a memory module beside it is connected to the MCP memory server; and chapter 9's agentic loop wraps the whole thing.

#### The cognitive workspace
A Pydantic model, richer than chapter 9's research state because it models the agent's own reasoning. It holds six kinds of state, plus enums that give the modules a shared vocabulary:
- **Task representation:** the raw query, task type (simple lookup, multi-step, contradictory, ambiguous, compositional, unknown), extracted entities, complexity estimate, ambiguities.
- **Active hypotheses:** the current strategy (direct, decompose, explore, hypothesis test), subgoals, alternative strategies in reserve.
- **Intermediate results:** findings and memory hits.
- **Confidence state:** current confidence and its trend.
- **Execution history:** steps taken, failed approaches, iteration count.
- **Attention signals:** the `active_signal` and which module raised it.

```python
class AttentionSignal(str, Enum):
    NONE = "none"; LOW_CONFIDENCE = "low_confidence"; STAGNATION = "stagnation"
    CONTRADICTION = "contradiction"; KNOWLEDGE_GAP = "knowledge_gap"; TASK_COMPLETE = "task_complete"

class Finding(BaseModel):
    content: str
    source: str
    relevance_score: float = 0.0
    quality_note: str = ""

class CognitiveWorkspace(BaseModel):
    raw_query: str = ""
    task_type: TaskType = TaskType.UNKNOWN
    extracted_entities: list[str] = []
    complexity_estimate: float = 0.0
    current_strategy: StrategyType = StrategyType.DIRECT
    sub_goals: list[str] = []
    findings: list[Finding] = []
    memory_hits: list[str] = []
    confidence: float = 0.5
    confidence_trend: list[float] = []
    failed_approaches: list[str] = []
    iteration_count: int = 0
    active_signal: AttentionSignal = AttentionSignal.NONE
```

The key field is `active_signal`: any module can raise one, and attention decides what happens next.

#### Perception
Triage before any action. A small agent with a typed output classifies the task, extracts entities, estimates complexity from 0 to 1 and lists ambiguities, and is told never to answer the question itself. Its instructions include useful heuristics: anything that needs cross-referencing is at least 0.5; a query containing "but", "however" or "already tried" is probably contradictory and at least 0.6. Below about 0.3 the system takes the system 1 fast path and skips planning and evaluation; above about 0.7 it runs the full cognitive cycle.

#### Planning
Chooses a strategy from task type and complexity:
- **Direct** for simple lookups under 0.3: one tool call.
- **Decompose** for multi-step problems: ordered subtasks with their dependencies.
- **Explore** for ambiguous problems: gather information before committing.
- **Hypothesis test** for contradictory situations: two or three competing hypotheses and how to test each.

It checks memory hits first and uses past experience to speed planning up, not to replace it. Output: strategy, ordered subgoals, and alternatives in reserve.

#### Execution
The simplest module: it runs the current subgoal with MCP or function tools (the example connects the filesystem server to a docs folder) and returns each result as a `Finding` with a relevance score and a quality note. It is told to be honest: a hit that returns metadata or a table of contents instead of content gets a low score and a note saying so. That honesty is what lets evaluation catch the confident wrong answer.

#### Evaluation
The metacognitive core. After each step it returns a typed assessment: did this step make progress (and what exactly was gained), is it consistent with earlier findings, how much should confidence change (between −0.3 and +0.3), which contradictions exist, and a recommendation: CONTINUE, REPLAN, ESCALATE or TERMINATE. Its instructions are deliberately harsh: a low-relevance or metadata finding must not raise confidence, and two steps in a row with nothing new must trigger REPLAN, not CONTINUE.

This is not Reflexion. Reflexion corrects after the fact; evaluation monitors in real time and catches the confident wrong answer, the broken record and the rigid plan before the user sees anything.

#### Attention
What turns a pipeline into an architecture. It is plain code, not an agent: it reads the workspace and picks the next module.

```python
def route_attention(ws: CognitiveWorkspace) -> str:
    if ws.complexity_estimate < 0.3 and ws.memory_hits and ws.active_signal == AttentionSignal.NONE:
        return "FAST_RESPOND"                          # system 1
    match ws.active_signal:
        case AttentionSignal.TASK_COMPLETE:  return "RESPOND"
        case AttentionSignal.STAGNATION:
            ws.failed_approaches.append(ws.current_strategy.value); return "META_PLAN"
        case AttentionSignal.CONTRADICTION:
            ws.current_strategy = StrategyType.HYPOTHESIS_TEST; return "PLAN"
        case AttentionSignal.LOW_CONFIDENCE: return "ESCALATE" if ws.confidence < 0.2 else "PLAN"
        case AttentionSignal.KNOWLEDGE_GAP:  return "MEMORY"
    if not ws.extracted_entities: return "PERCEIVE"
    if not ws.sub_goals:          return "PLAN"
    return "EXECUTE" if ws.active_signal == AttentionSignal.NONE else "EVALUATE"
```

The default cycle is perceive, plan, execute, evaluate; signals reroute it. The thresholds are fixed settings, the agent's "cognitive personality"; leave them alone until you know how the system behaves.

#### Memory
Wraps the official MCP memory server, a local knowledge graph stored in a JSON file with entities, relations written in the active voice, and observations. Problem types become entities, strategies that worked (or failed) become observations, and relations link related problems. Three behaviors:
- **Proactive retrieval:** search the graph for the task's entities before planning.
- **Experience recording:** after evaluation, add the problem type if it's new and record the strategy and outcome, failures included, since failed approaches stop the agent repeating mistakes.
- **Relation building:** when two problem types share a strategy, link them (the example relation is "timeout under load" often co-occurs with "connection pool exhaustion").

Why a graph rather than vectors: vector stores find things that *look* similar; graphs find things that are *structurally* related, which is what transfers experience between problems. Semantic memory servers (mcp-mem0, mcp-memory-service) can be swapped in without changing the architecture.

### 10.3 Building and running the cognitive agent

#### Two nested loops
The outer layer 2 loop from chapter 9 handles iteration, convergence and exit: keep going or stop. The inner cognitive cycle decides what to do next within one iteration, possibly several times over (plan, execute, evaluate, replan, execute again) until a step finishes without raising a signal. Attention sits on the boundary between them.

```python
async def run_cognitive_loop(query, max_iterations=10, threshold=0.8, max_steps=5):
    ws = CognitiveWorkspace(raw_query=query)
    async with memory_server, search_server:
        for i in range(max_iterations):
            ws.iteration_count = i
            for _ in range(max_steps):
                nxt = route_attention(ws)
                if nxt in ("FAST_RESPOND", "RESPOND"): return build_response(ws)
                if nxt == "ESCALATE":                  return build_uncertain_response(ws)
                agent, fmt, update = MODULES[nxt]      # perception, memory, planning, execution, evaluation
                update(ws, await Runner.run(agent, fmt(ws)))
                if ws.active_signal == AttentionSignal.TASK_COMPLETE: break
            ws.active_signal = AttentionSignal.NONE
            if ws.confidence >= threshold: break
        await record_experience(ws)
        return build_response(ws)
```

(The book spells out each module branch explicitly; the table lookup here is a condensation.)

#### A walkthrough
The query: a deployment pipeline fails intermittently under heavy traffic, and raising timeouts didn't help.
1. **Perception:** contradictory, complexity 0.75, entities extracted.
2. **Memory:** finds a past case, connection pool exhaustion, that "looked like timeouts and was fixed by raising max connections".
3. **Planning:** hypothesis test with three candidates: pool exhaustion, health-check race conditions, resource contention.
4. **Execute and evaluate hypothesis 1:** official documentation, relevance 0.8; confidence rises from 0.5 to 0.65.
5. **Hypothesis 2:** a community blog post, relevance 0.5; confidence rises only 0.05.
6. **Synthesis:** acknowledges that the timeout fix was already tried, ranks pool exhaustion first, and gives diagnostics for each hypothesis.
7. **Memory:** records a new entity and a "shares strategy with" relation, so a similar problem next time starts with higher confidence.

#### Confidence-gated output
A structural check before anything is shown to the user:

```python
def check_confidence_gate(ws) -> GateDecision:
    if ws.confidence < 0.3:
        return SIGNAL_UNCERTAINTY                          # never present below 0.3
    if ws.confidence < 0.6:
        return GATHER_MORE if ws.iteration_count < 3 else SIGNAL_UNCERTAINTY
    if ws.active_signal == AttentionSignal.CONTRADICTION:
        return GATHER_MORE
    t = ws.confidence_trend[-3:]
    if len(t) == 3 and t[0] > t[1] > t[2]:
        return GATHER_MORE                                 # falling confidence is a red flag
    return PRESENT
```

#### Stagnation detection and pivoting
Two cheap tests: word overlap between the last two findings above 70%, or confidence over the last three steps varying by less than 0.05. Either raises STAGNATION; attention then records the current strategy as failed and routes to META_PLAN, whose input says the previous approach failed and lists the failed approaches so the planner doesn't repeat them.

#### Knowledge boundary awareness
Average three signals (mean relevance of findings, whether memory had anything, current confidence): above 0.6 is within knowledge, 0.3 to 0.6 is the edge, below 0.3 is outside, which raises LOW_CONFIDENCE and switches the agent into graceful degradation. Users forgive "I don't know"; they don't forgive confident wrong answers. That is why the author calls metacognition the most valuable production feature.

#### Behaviors that emerge
None of these is coded in any single module; they arise from modules interacting through the workspace.
- **Curiosity:** low confidence and no memory raise a knowledge gap, which triggers a broader memory search and exploratory subgoals.
- **Adaptive persistence:** failure plus stagnation produces a new approach that avoids the failed one, and the failure is recorded so future sessions avoid it too.
- **Selective depth:** simple queries take the fast path, reported as three to five times faster and cheaper with no measurable loss of quality.
- **Graceful degradation:** when resources run out, it presents partial results with the uncertain claims marked and suggests next steps, and records the boundary so it can warn earlier next time.

### 10.4 Measuring cognitive capability and looking ahead

#### A diagnostic suite, one test per failure mode
- Retrieval that returns a table-of-contents page: does the agent flag the evidence as weak?
- A query with no good search results: does it pivot within three iterations?
- Contradicting the premise mid-conversation: does it replan?
- A topic outside its coverage: does it signal uncertainty within two iterations?
- A question needing two tool calls and a join: does it decompose and combine?

Fail more than two and the architecture will help; pass all five and individual reasoning patterns may be enough.

#### Production metrics
- **Cognitive efficiency:** steps taken versus the optimum for the task type.
- **Metacognitive calibration:** plot confidence against accuracy; it should be a diagonal.
- **Adaptation rate:** iterations from detecting stagnation to a successful pivot.
- **Knowledge boundary accuracy:** false "I'm not sure" on easy questions versus confident hallucinations on hard ones.

Two comparisons make the case: a plain ReAct agent against the cognitive agent on the same queries (correctness, calibration, how often it degrades gracefully, tokens), and the cognitive agent with an empty graph against the same agent after twenty tasks, to show experience compounding.

#### Toward general agents
The architecture is domain-agnostic: to move domains, change perception's task types, execution's MCP servers and planning's strategies. The author's thesis is that generalization is **architectural, not parametric**: it comes from separate, independently improvable modules for reasoning, monitoring, memory and adaptation, which is the direction benchmarks like ARC-AGI-2 probe.

### 10.5 Summary in brief
- More reasoning patterns do not make a smarter agent; an architecture that chooses, monitors and adapts does.
- Cognition models the task; metacognition monitors confidence, stagnation and knowledge boundaries.
- A shared workspace, specialist modules and a code-based attention router implement society of mind, global workspace and system 1/system 2.
- Graph memory turns past problems into reusable experience.
- Measure the architecture with failure-mode diagnostics and calibration, not accuracy alone.

### My notes and questions
- 

---

## 11. Tips for building agentic systems

**Framing.** The closing chapter distills the book into field-tested advice, organized by the five layers of an agent introduced in chapter 1 (persona, tools and actions, reasoning and planning, knowledge and memory, evaluation and feedback), and then applies it to three systems people commonly build: a customer support agent, a RAG system and a deep research system. The advice: optimize each layer on its own, then integrate. Each tip comes with a compact code sketch; the sketches below are condensed.

### 11.1 Field-tested tips organized by the five agentic layers

#### Persona: write it as an API contract, not prose
- **Crisp role and boundaries:** say what the agent does and doesn't do. Repeat critical rules at both the top and the bottom of the instructions, which counters recency effects and drift. Give it an explicit way out: "if you don't know, say so".
- **Narrow scope:** single-responsibility agents beat do-everything bots and are easier to test and to cost-optimize.
- **Structured output** (Pydantic or dataclass JSON) whenever code or another agent consumes the result: fewer parsing bugs and fewer tokens.
- **Dynamic instructions:** inject run-time facts (today's date, the organization, the user) through a function instead of hardcoding them. Inject only what's relevant; over-injection bloats and confuses.

```python
class Answer(BaseModel):
    answer: str
    citations: list[str] = []
    confidence: float = Field(ge=0, le=1)

def core_instructions(ctx, agent) -> str:
    return (f"You are a support assistant. Today is {date.today().isoformat()}.\n"
            "Answer concisely, prefer retrieved context, and say you don't know if it's missing.\n"
            "Never make policy exceptions or invent facts.")

agent = Agent(name="support.mentor.v1", instructions=core_instructions, output_type=Answer)
```

#### Tools: the agent's hands and senses
- Single responsibility, clear names, crisp docstrings, typed parameters. The model learns how to use a tool from exactly these.
- Prefer function tools for your own code and APIs: schemas come from type hints and docstrings, and they are easy to test.
- Control when tools run: `tool_choice` to force or forbid a tool on a turn, stop after the first tool call when one result is enough, allow parallel calls when calls are independent; and say in the prompt when each tool should be used.
- Use prebuilt or hosted tools (code execution, web search, file search) and well-maintained MCP servers, after doing your due diligence.
- Plan for failure: timeouts, retries, friendly fallbacks, and error messages the agent can understand and act on. The SDK lets a tool return a structured error instead of crashing the run:

```python
def as_json_error(ctx, e) -> str:
    return json.dumps({"status": "error", "message": str(e)})

@function_tool(failure_error_function=as_json_error)
def lookup_order(order_id: str) -> dict:
    """Check an order's status by id. Use when the user asks about an order."""
    if not order_id.startswith("ORD-"):
        raise ValueError("Invalid order id format")
    return {"status": "shipped", "eta_days": 3}

agent = Agent(name="ToolingAgent", tools=[lookup_order],
              model_settings=ModelSettings(tool_choice="auto", parallel_tool_calls=True))
```

- **Tool bloat:** every tool description rides along on every call. Check how many tools an MCP server exposes and keep the set focused on the agent's role.

#### Reasoning and planning: a plan, a loop and stop conditions
- Use ReAct or CoT instructions for anything nontrivial.
- Plan, then execute, for big goals: draft a short checklist and record it somewhere (the sequential thinking server, for example).
- Cap iterations and fail safely with a helpful message; signal `needs_followup` when a limit is hit.
- Add a quick self-review pass before finalizing.
- For simple one-shot tasks, turn reasoning down or off. And don't assume a reasoning model will do the right thing unsupervised.

The book combines all of these in one planner-executor agent with a typed answer (status, checklist, summary, sources). Its instructions, paraphrased: if the message starts with "PLAN ONLY", return just the checklist; otherwise draft a three-to-five item checklist and execute it; work in thought, action, observation steps and inspect each observation; stop after a fixed number of tool calls and return a best effort with status `needs_followup`; self-review and cite sources before answering; use the thinking tool between actions.

```python
class Answer(BaseModel):
    status: Literal["ok", "needs_followup"] = "ok"
    checklist: list[str] = []
    summary: str
    sources: list[str]

agent = Agent(name="Planner", instructions=PLANNER_RULES, mcp_servers=[thinking],
              output_type=Answer)
plan = await Runner.run(agent, f"PLAN ONLY. Question: {q}", max_turns=3)
result = await Runner.run(agent, q, max_turns=3)
```

#### Knowledge and memory: start with retrieval
- Treat RAG as a first-class tool over a knowledge base (a vector store with metadata filters), rather than stuffing documents into prompts.
- Keep short-term context in session threads; persist user facts and preferences in a vector or database store, retrieve them selectively, and prune aggressively.
- At scale: approximate nearest-neighbor indexes (HNSW, IVF), shards by domain, and metadata filters (product, version, date).
- Hybrid search: semantic plus keyword plus hierarchical or graph.
- Choose embeddings deliberately: quality against dimensions against cost; domain-specific or multilingual variants when needed; remember dimension size drives storage.
- Chunk along semantic boundaries; ground answers in retrieved context and say "I don't know" when it's missing.
- Keep data fresh and partitioned by role, type and tenant. Plan for partitioning even if one index seems enough today.

The sketch: a retrieval tool that takes optional filters (product, version, date, role, tenant) and returns the top five grounded snippets; a `remember` tool that stores a user fact with an expiry; an agent told to use only retrieved context, cite chunk ids and otherwise say it doesn't know; and an SDK `SQLiteSession` for the conversation thread.

```python
@function_tool
def retrieve(query: str, product: str | None = None, version: str | None = None,
             tenant: str | None = None) -> str:
    """Return grounded snippets, filtered by metadata."""
    return kb.query(query, k=5, filters={"product": product, "version": version, "tenant": tenant})

agent = Agent(name="Support", tools=[retrieve, remember],
              instructions="Use ONLY retrieved context; cite chunk ids; otherwise say 'I don't know'.")
Runner.run_sync(agent, "Can I use the beta API on v3.2?", session=SQLiteSession("user-chat"))
```

#### Evaluation and feedback: you don't improve what you don't measure
- Trace everything (prompts, tool calls, tokens, latency, outcomes) with SDK tracing or Phoenix, connected to your observability stack.
- Automate evaluations: curated test sets plus LLM-as-judge on every prompt or model change.
- Collect human feedback, and actually review it and act on it.
- Put guardrails and moderation on inputs, outputs and around high-risk tools; validate schemas; use critic and guardrail agents.
- Practice AIOps: measure, observe, iterate, including the downstream systems the agent depends on (databases, indexes, APIs).

The picture in words: the deployed agent's output passes through an evaluation and safety gate, backed by secondary critic and guardrail agents and a store of traces and evaluations. The minimum to start with: logging, tests and simple guardrails.

### 11.2 Tips for building a customer support agent

Mapping to the layers: the persona is the support role; tools are lookup APIs and escalation; reasoning is triage logic plus escalation to humans; knowledge is RAG over manuals; evaluation is logs and human review.

Tips:
- **Narrow the charter.** Start with a few intents (orders, returns, delivery status) and grow from there.
- **Ground every answer.** RAG over manuals, policies and release notes, "use only the provided context", plus a grounding agent.
- **Make human handoff a feature.** An `escalate_to_human` tool for complex cases, upset customers and large refunds; let customers rate the help they got.
- **Verify identity** before exposing account data; the agent gets the user's role and tools, nothing more.
- **Build resilience:** retries, fallback models and tools, timeouts, friendly failure messages.
- **Cache popular answers** (the refund policy) and throttle external APIs, but don't cache everything.
- **Keep a trace per conversation** of searches and cited sources, for audit.

```python
@function_tool
def escalate_to_human(ticket_id: str, reason: str) -> str:
    """Escalate to a person. Use for upset users, large refunds or unclear policy."""
    return f"Escalated {ticket_id}: {reason}"

triage = Agent(name="Triage Support Agent",
               instructions="Verify identity before account actions. Cite policies. "
                            "If unsure or the user is upset, escalate. Send complex questions to retrieval.",
               tools=[escalate_to_human, retrieval_agent.as_tool()])
```

#### A six-agent support system
The flow in words: the user's question goes to a **triage** agent, which either resolves it or hands it to a person; a **retrieval** agent finds information and drafts an answer; a **grounding** agent checks the draft and decides whether an action is needed, calling a scoped business API if so; a **guardrail** agent validates the API result; an **answer** agent composes the reply; and the user gives a thumbs up or down. For triage agents in particular, design around the handoff choices and make the criteria for each path explicit.

### 11.3 Tips for building a RAG agent system

RAG is usually the backbone inside larger systems rather than something users face directly: retrieval is the engine, and agentic control adds routing, critique and tools.

Tips:
- **Use agents only when needed.** If a single RAG call works, skip the orchestrator. Add agents for routing (choosing among retrieval branches), diagnostics or taking actions.
- **Keep roles modular:** a triage or router agent, a retriever, an answerer, and optionally a critic that triggers corrective retrieval (CRAG).
- **Optimize retrieval:** ANN indexes, metadata filters, domain-tuned embeddings, reranking, hybrid search, query rewriting such as HyDE.
- **Enforce grounding:** "use only context", citations or source excerpts, a dedicated grounding agent.
- **Observe the right things:** retrieval recall, answer accuracy, and the cases where it should have said "I don't know". A confident false answer is worse than "I don't know".

```python
answerer = Agent(name="RAG-Answerer", tools=[retrieve],
                 instructions="Use ONLY passages from `retrieve`. If none answer the question, reply "
                              "'I don't know based on the available documents.' Summarize briefly and cite sources.")
```

#### An expanded RAG system
In words: several context sources and search types feed a grounding agent; a **context-ranking** agent judges whether the retrieved documents actually answer the question; if they don't, a **refinement** agent rewrites the query and searches again, with a loop counter that bounds the retries.

### 11.4 Tips for building a deep research agent system

The providers' built-in deep research covers the public web. Build your own when it must search internal knowledge bases, databases and document stores, and only when simpler systems can't do the job.

Tips:
- **Two-tier orchestration:** a research planner (the brain) delegates to stateless, tool-like workers (web searcher, extractor, analyst, summarizer) that keep no long-term memory.
- **Tool-use policy:** the planner must use retrieval or web tools for facts, and unsourced claims are forbidden.
- **Self-critique and fact checks** before finalizing: coverage, contradictions, missing perspectives.
- **Streaming UX:** show partial findings and the evolving outline, or at least status messages, to cut perceived latency and allow approvals at checkpoints.
- **Caching and budgets:** deduplicate repeated queries (and clear the cache regularly so results don't go stale), set per-run token budgets with alerts, and throttle web and API calls.

**Tool or agent?** If a capability has to make decisions, it's an agent that uses tools; if not, keep it a plain tool.

```python
critic = Agent(name="Critic", instructions="Check completeness, bias and contradictions.")
writer = Agent(name="Writer", instructions="Synthesize a concise brief with citations.")
planner = Agent(name="ResearchPlanner",
                instructions="Break down the goal. Always use web/doc tools for facts. Track sources; no unsupported claims.",
                tools=[web_search, extract, analyze, critic.as_tool(), writer.as_tool()])

result = Runner.run_streamed(planner, "Compare the three best open-source RAG rerankers.")
async for ev in result.stream_events():
    if ev.type == "raw_response_event" and isinstance(ev.data, ResponseTextDeltaEvent):
        print(ev.data.delta, end="", flush=True)
```

The flow in words: the planner sends work to the workers (search, extract, analyze) and collects the results; a **critic** judges whether there is enough to answer; if not, control returns to the planner for more context; if so, a **report writer** produces the report, citing every reference found, which also grounds it.

### 11.5 Summary in brief
- Design in five layers and optimize each one: a tight persona, well-scoped tools, guided reasoning with limits, disciplined retrieval, relentless measurement.
- Support agents: narrow charter, grounding, human escalation, identity checks, resilience, audit trails.
- RAG systems: agents only where they add routing, critique or actions; measure "should have said I don't know".
- Deep research: planner plus stateless workers, sourced facts only, a critic pass, streaming, budgets.
- Production-ready systems come from modular, auditable workflows with clear escalation paths and grounded outputs.

### My notes and questions
- 

---

## Appendixes

### A. Setting up the sample code repository
The setup follows four steps, in order:
1. **Clone** the companion repository (github.com/cxbxmxcx/AI-Agent-Workflows) and change into its folder. Each chapter's code lives in its own folder.
2. **Create a Python environment:** Python 3.11 or later in a dedicated virtual environment (`python -m venv venv`, then activate it with the Windows or macOS/Linux command; the prompt shows `(venv)`). Alternatively, point VS Code at an existing interpreter with "Python: Select Interpreter".
3. **Install dependencies and configure the key.** Two paths: press F5 in VS Code, where the shipped launch configuration installs dependencies before running a sample; or `pip install -r requirements.txt` by hand. Then create a `.env` file in the repository root (copy `.env.example`) containing `OPENAI_API_KEY=...`. Never commit or share it; it is already in `.gitignore`.
4. **Run a sample**, for example the first agent of chapter 2, from the repository root.

Troubleshooting comes down to two causes: an authentication error means the `.env` file is missing, misplaced or holds a bad key; `ModuleNotFoundError` means the virtual environment isn't active or the dependencies were installed into another interpreter. Habits that help: make sure the interpreter matches the environment you set up (mixing system Python and the venv is the most common source of import errors), and update `.env` whenever you rotate your key. Later chapters need extra keys for some examples (chapter 9's search server needs a Brave Search key).

### B. Node.js setup for local MCP servers
Many MCP servers are published as Node.js packages, and `npx` (bundled with Node) downloads, caches and runs them in one command, which lets an MCP client such as Claude Desktop, an IDE plugin or your own agent use a server without any install script.
- **Install** the current LTS release, Node 20 or later: the official installer on Windows (or nvm-windows for several versions side by side), Homebrew (`brew install node`) or the .pkg installer on macOS, and nvm on Linux or WSL (`nvm install --lts`, `nvm use --lts`), or the NodeSource repositories.
- **Verify** with `node --version` (v20 or later), `npm --version` and `npx --version` (around 10). "Command not found" usually means the terminal needs reopening to pick up the PATH.
- **How npx resolves a package:** local `node_modules` first, then its cache, then a download from the npm registry. The first run of a server is slower; later runs start from the cache.
- **Command anatomy:** `npx -y <package> [server arguments]`. The `-y` flag accepts the install prompt automatically, and it is essential when a client spawns the server, because the client can't answer the prompt. Example: `npx -y @modelcontextprotocol/server-filesystem /path/to/allowed/dir`, which then waits for MCP messages on standard input.
- **Wiring into a client:** clients launch servers themselves from a JSON config. In Claude Desktop's config, an entry under `mcpServers` sets `command` to `npx` and puts `-y`, the package name and the allowed directory in `args`. The same pattern works for any npm-published server.
- **Common problems:** npx not found (reopen the terminal, or run `nvm use --lts` in that shell); permission errors from a sudo install (switch to nvm); the server exits immediately (run the same npx command in a terminal to see the error the client swallows); the client hangs at startup (almost always a missing `-y`).
- **Maintenance:** clear a stale cached server with `npm cache clean --force`, or append `@latest` (or a version) to the package name; update Node with the tool you installed it with (new installer, `brew upgrade node`, or `nvm install --lts` plus `nvm alias default lts/*`), then rerun the version checks.

