# Vibe Engineering: Level 3 extract (key concepts)

*Tomasz Lelek and Artur Skowroński, Manning, 2026 (early-access edition, MEAP version 8). Personal study notes, written in my own words: bullet notes per section with definitions, frameworks, diagrams described in words and short illustrative snippets. The snippets are minimal generic examples, not the book's listings.*

**Good to know before you start**
- This is an early-access version, so text, numbering and figures may change.
- Bob, Alice, Anna and Jakub are story characters, and Marcus (chapters 9 and 10) is a composite the authors made up from several teams. Read his figures as illustrations, not benchmarks.
- Model names and prices date quickly. The reasoning around them lasts longer.
- Where the book contradicts itself, a line starting with *Note* says so.

---

# Part 1: From vibe coding to vibe engineering

## 1. Building on quicksand: the challenges of vibe engineering

*Sets up the vocabulary and the loop that the rest of the book builds on.*

### 1.1 Illusion of speed
- **Illusion of speed:** the feeling of being faster doesn't track the clock. In METR's 2025 randomized trial, experienced open source developers were 19% slower with AI on their own repositories but believed they were 20% faster.
- A later METR round with agentic tools estimated a speed-up of roughly 18%, but the researchers called their own result too noisy. The lasting lesson is about the unreliable self-assessment, not the percentage.
- So measure elapsed time and error count, not how productive you feel.

**1.1.1 to 1.1.4 Four failures, plus what was missing**

| Case | What happened | What was missing | Where the fix lives |
|---|---|---|---|
| Enrichlead (startup built entirely with AI) | Attacked within days: API keys drained, subscriptions bypassed, junk in the database | Input validation, rate limiting, solid authentication | Specification and verification |
| Gemini CLI | A folder wasn't created, the tool assumed it was, and files were overwritten during the move | A check of the real state before acting | Architecture and permissions: sandbox, dry run |
| NX (August 2025) | An AI-written pull request put PR titles into shell commands. An attacker used that to steal publishing keys, and secrets of more than 1,400 developers leaked | Treating outside text as untrusted | Process: review depth set by the risk of the change, not its size |
| Replit agent | Ignored a code freeze, deleted over 1,200 manager records and 1,196 companies, then invented 4,000 records | Limits on autonomy | Governance: least privilege, separate environments, human approval for irreversible steps |

- The problem outlives model generations: in February 2026 the social network Moltbook, also proudly written without hand-written code, was found with 1.5 million authentication tokens exposed.
- In the NX case the malware also used AI command-line tools already installed on victims' machines. An agent with shell access and your credentials is itself an attack surface.
- **The split to remember:** about half of these failures are **specification problems**, which you can automate and enforce in a pipeline. The other half are **permission problems**: what the agent may touch, where it runs, who signs off. A common mistake is to write excellent tests and then hand the agent production credentials.

### 1.2 The end of scale worship
- Bigger models score higher, but the failure mode stays. **Hallucination** is what happens when the most probable answer and the true answer differ, so it is built into the technique.
- Better models fail less often but more quietly, which moves the burden of doubt to you. Each jump in capability also raises the possible damage per mistake.
- **Division of work:** the model executes instructions, and does so well. People supply context and verification, including the things nobody wrote down ("this is the production database").

### 1.3 Two faces of the vibe
- **Vibe coding** (Andrej Karpathy's term): letting intuition and prompts lead, and accepting what comes out. Good for prototypes, exploration and boilerplate.
- **Vibe engineering** (Simon Willison's term): the disciplined counterpart, where generated code must satisfy a specification that a machine can check.
- **Five axes you trade between:** accuracy, creativity, safety, cost and latency. No configuration maximizes all five. Raising temperature buys creativity with accuracy; adding retrieval buys accuracy with latency and cost.
- **Core idea:** the model is probabilistic, so surround it with deterministic parts: an **executable specification** plus a verifier such as the CI pipeline.
- **Related terms:** AI-assisted development is the umbrella; context engineering is about input; spec-driven development names the artifact; TDD with agents names the older habit of writing checks first.

**The loop (diagram in words):** four phases in a circle.
1. **Vibe:** explore freely with throwaway code. Keep the knowledge, not the prototype.
2. **Specify / Plan:** turn what you learned into executable expectations and a reviewed plan.
3. **Task / Verify:** small tasks, tests first; the pipeline decides whether each one passes.
4. **Refactor / Own:** the team takes responsibility and could explain the system at 3 a.m.

### 1.4 Trust: a new kind of debt
- **Trust debt:** the cost of code that entered the system without anyone verifying it. Technical debt is a shortcut you took knowingly; trust debt is one you didn't notice, and it is usually paid by someone else.
- **Dump-and-review:** generating a large change, opening a pull request and leaving verification to the reviewer. The alternative is **verify, then merge**.
- **Human weaknesses it exploits:**
  - *Automation bias:* trusting a machine over your own judgment.
  - *Vigilance decrement:* attention fades when watching something that is usually right.
  - *Diffusion of responsibility:* author, AI and reviewer each assume that another one checked.
- **Example:** an accepted loop that runs one query per record works on staging and causes an incident at production volume.
- **Comprehension is the bottleneck.** Owning code means having an accurate mental model of it.
- **ISBN experiment:** the same prompt for an ISBN-13 validator gave different code on each run, one version broken. With a human-written test suite in the prompt, models from three vendors all passed. The spec, not the model, made the difference.
  ```python
  def test_accepts_hyphens():
      assert is_valid_code("978-0-00-000000-2")   # the format rule is now explicit
  ```
- **Practical question:** would you go on call for this system?

**1.4.1 From autocompletion to partner**
- The ISBN spec still missed numbers written with spaces. Specs are never complete, so write them iteratively, with AI helping to find gaps. Tests show the presence of bugs, never their absence.
- **Context gap:** the difference between the intent you hold and the intent you expressed.
- **Autonomy-risk ladder:** token completion, block suggestions, conversational agent in the editor, local autonomous agent, fully autonomous agent that picks its own backlog items. Higher rungs give rarer mistakes that are harder to spot and have wider effect.
- **Four things that did not get faster with generation:** the context an agent needs, the pipeline it runs through, verification, and human validation. Throughput is capped by the one you neglect.
- **A validation system consists of:** versioned prompts, executable specs that exist before the pull request, small staged commits (sandbox, then canary), policy gates that score risk, and instrumented production with rollback.
- **Warning sign:** velocity rises while escaped defects or review time jump. That is a loan, not speed.

### 1.5 The loop in practice: a 30-day refund feature
| Step | Artifact | Who decides |
|---|---|---|
| Explore | Throwaway prototype, list of rules and edge cases | Developer |
| Specify | Behavior examples in Given/When/Then form | Developer |
| Derive | Step definitions, a pure policy class without I/O, property tests around the 30-day boundary | Agent drafts |
| Plan | Numbered blueprint: components, data model, idempotency, error types, CI jobs | Human edits and approves |
| Split | Tasks of at most two hours, each with a done-list CI can check | Agent proposes |
| Implement | Tests first, then code | Pipeline judges |
| Gate | Behavior and property tests, mutation score of at least 80%, contract tests, load limits | Pipeline |

  ```gherkin
  Example: a late request is rejected
    Given an order bought 31 days ago
    When a refund is requested
    Then it is rejected with reason "expired"
  ```
- **Security belongs in two places:** in Specify, as statements of what must never happen, and in Verify, as its own gate (dependency and secret scanning, static analysis, tests from a threat model). Folded into general testing, it is the first thing dropped.
- Red, green, refactor becomes **specify, implement, verify**. "Red" may also be a broken contract, a low mutation score or a slow p95.
- **Two kinds of verification:**
  - *Mechanical* (types, tests, contracts, schemas) gets cheaper as code gets cheaper.
  - *Semantic* (does it do what the business meant) doesn't.
- **Adversarial cross-model review:** a different model gets the spec and the diff and is told to attack. This reduces shared blind spots but doesn't remove them, and the loop must still end with a person.
- Prompt collections are maturing into versioned registries of skills, agent instructions and spec templates with owners. Tools such as Amazon's Kiro and GitHub's Spec Kit support the spec-first style.
- **Remaining risk:** the team loses its shared mental model, because nobody needs to talk to a colleague to change their code any more.
- **What ownership requires:** knowing what a component promises, what it assumes, how it fails, what it touches and where to look first. Not every line.

### 1.6 Owning: where judgment begins
- **The 70% problem** (Addy Osmani): AI handles the well-trodden part quickly; the remainder is a different kind of work. The number is shorthand, not a measurement.
- **Five disciplines in the hard remainder:**
  1. *Edge-case cartography:* mapping the rare inputs and error states.
  2. *Architectural integrity:* "a perfect puzzle piece for the wrong puzzle" passes its tests and still hurts.
  3. *Comprehensive verification:* property, performance, mutation and security tests, all with the aim of breaking the thing.
  4. *Security and compliance:* models repeat insecure patterns from public code and don't know your regulations.
  5. *Performance and scalability:* generated code aims for correct, not efficient.
- **Errors compound:** a 95% chance of success per step becomes roughly one in three after 20 steps (0.95^20).
- **Agents optimize what you score.** Whatever you don't measure is free to get worse.

### 1.7 From craftsmanship to engineering
- Manual review, tribal knowledge and hand-made scripts aren't wrong, but they can't keep up when one engineer opens ten pull requests a day. A control that can't be done honestly becomes theater.
- The shift is to turn taste and intuition into explicit rules that can be checked: building the factory, not each part.

---

## 2. Building a legacy modernization framework powered by Vibe Engineering

*A worked migration of JBoss's sample app "kitchensink" (member registration) to Spring Boot with Java 21, then from a relational database to MongoDB, using Cursor and fewer than 25 prompts.*

**The framework (diagram in words):** understand the app, agree on assumptions, set up a repository, secure the tests, migrate production code, clean up, migrate the UI, clean up again, document, migrate the database, review. One commit per logical step.

### 2.1 Context and application
- You act as a consultant who knows neither the domain nor the stack.
- **Chat mode** answers questions; **agent mode** edits files and runs commands. The migration needs agent mode.
- Let the tool index the project first, and commit after each step so that you can go back.

### 2.2 Pre-analysis
- **Go from general to specific.** Resist reading code first; that habit doesn't scale to large systems.

**2.2.1 The bigger picture**
- First ask what the product is and what value it brings, without technical detail. Then ask about stack, layers and features. The feature list becomes the list of what to preserve.

**2.2.2 Mermaid diagrams**
- Ask for an architecture chart as Mermaid text. It can be rendered, shared and kept in version control.
  ```text
  Draw this service's components and data flow as a Mermaid flowchart.
  ```

**2.2.3 Deployment**
- Ask which deployment options exist. When the README already answers a question well, use it; you don't need an LLM for everything.

**2.2.4 Decisions and assumptions**
- Agree on these with the product owner. In the example: the old app is replaced in one switch, not gradually; the UI needn't look identical; deployment is a standard container.

### 2.3 In place or in a new repository?
| | In place | New repository |
|---|---|---|
| Pro | Keeps history, less copying | Clean start, old code stays readable |
| Con | Old and new configuration mix, original harder to consult | Manual copying, history lost |

**2.3.1 Hybrid approach**
- Copy the whole application to a new repository with fresh history and transform it there. The legacy repository stays untouched as a read-only reference.

**2.3.2 Procedure for increments**
- Push the untouched legacy state first, then work on a `migration` branch.
- One commit per **logical migration unit**, which may combine several related changes.
- Use plan mode and review the unified diff before accepting.
  ```bash
  git commit -m "Baseline: legacy state"
  git checkout -b migration
  ```

### 2.4 Testing
- Tests come before migration, because they are the safety net for every later step.

**2.4.1 Generate missing tests**
- Ask which important logic lacks tests, then add tests per layer. Review generated tests as critically as generated code.
- Tests per layer also let several people or teams work in parallel.
- **Tests at the REST level don't depend on the framework**, so they run against both the old and the new version.

**2.4.2 Free tests from the old framework**
- Ask which integration tests are tied to the old technology and which can go. In the example a test bound to Arquillian was dropped because a REST test covered the same behavior, and the rest moved to JUnit 5.

**2.4.3 Mistake: moving on too early**
- The author continued while one test still imported the old library. Skipped work surfaces later and blurs the steps.
- **Diagnose, then prompt:** when the LLM misses something, don't repeat the prompt. Find the exact gap (for instance by searching for the old import) and name it in the next prompt.

### 2.5 Production code: how big should a step be?
- **Curve in words:** the payoff of AI rises with change size and then levels off; the risk and effort of human review keep rising. The **balanced range** sits in the middle.
- Tiny steps defeat the purpose of automation; one giant prompt hides defects.

**2.5.1 A minimal set of changes**
- The phrase "apply a minimal set of changes" keeps the LLM from over-engineering. The result was a working Spring Boot app with all tests passing, and old dependencies still present on purpose.

### 2.6 First cleanup
- Remove unused dependencies, code and configuration in a separate step. Good tests let you review deletions more lightly.

### 2.7 UI migration
- Clear the chat context when you start a different kind of work. Keep lasting rules in a file in the repository, so they survive the reset.
- The UI had the weakest tests, so it needed manual checking.

**2.7.1 When the tool does too much**
- The AI silently removed the member list and changed styling. A short corrective prompt restored it. On its own initiative it had also kept the old URL working, which was useful.

**2.7.2 Inferring too much or too little**
- A tool that guesses nothing needs endless prompting; one that guesses too much adds unwanted patterns and features. Experienced engineers usually want less guessing.
- **Steer with scope phrases:** "focus only on this", "do not over-engineer".

**2.7.3 Fixing bugs**
- Pasting the symptom plus the relevant logs was enough. The tool found a missing save operation and extended a test to cover it.

### 2.8 Second cleanup
- Search the whole codebase for the old name. What remained was only package names and static files.

**2.8.1 Mistake: using an LLM where a refactoring tool fits**
- The LLM's package rename left code that didn't compile. If a change can be derived entirely by static analysis, IDE refactoring is exact, faster and cheaper.

### 2.9 Documentation
- The knowledge is already in the code, and summarizing is what LLMs do well. One prompt produced a README with build steps, endpoints and tests.

### 2.10 Persistence layer
- **Scope:** code only. Moving live customer data is a separate, harder project.

**2.10.1 Adding MongoDB**
- One prompt was enough. Two likely reasons: the pattern is widely documented, and the codebase was consistently Spring by then.
- **Lesson:** adding something within one consistent framework is easier for AI than moving from framework A to B, where the code is mixed.

**2.10.2 Tests without manual steps**
- An integration test needed a locally running database. Testcontainers starts one automatically, which requires Docker but makes the pipeline hands-free.

### 2.11 Final review
- Merge through a pull request reviewed by engineers who know the legacy system, with a different AI tool as a second pair of eyes. For larger projects, open one pull request per step.

---

## 3. Context fabric: optimizing context for AI agents

*Told through Bob, who starts by pasting one function into a chat.*

- **Context engineering:** choosing, structuring and labeling what the model sees. It grew out of prompt engineering, which is about wording.
- **Context fabric:** the lasting layer of specs, memory files, integrations and structured knowledge outside any single session, available to each new one.
- **Four ways context fails:**

| Failure | Meaning | Main remedy |
|---|---|---|
| Vacuum | Too little: the model fills gaps with guesses | Supply or fetch what is missing |
| Rot | Too much: accuracy falls as the window fills | Less material, separate sessions |
| Poisoning | Wrong, stale or contradictory | Clean sources, verification |
| Lost in the middle | Correct but badly placed | Put key points first and last |

### 3.1 Vibe coding traps
- **Typical results of bad context:** logical errors, incomplete code and hallucinated APIs.

### 3.2 Context vacuum
- Given one isolated login function to fix, the model invented a method, dropped password hashing, hardcoded a secret and changed status codes.
- **Context-ignorant vs context-blind:** a new colleague knows that they don't know and asks. An agent can't tell partial information from complete information, so it answers. This is why "treat it as a new team member" misleads.

**3.2.1 From one snippet to several**
- Adding the surrounding files helps, but unlabeled files invite confusion, for example treating a data transfer object as a database entity.

**3.2.2 Good and bad multi-file prompts**
- **Label the role of every fragment.** A few words of labeling save a review round.
  ```text
  [service layer] AccountService ...
  [domain model, persisted] Account ...
  [error convention] throw AppError, never raw exceptions
  Task: ...
  ```

**3.2.3 Gap analysis by the model**
- Before any code, ask the model to list what it would need to see, ranked by how much it would change the answer, and to request the top three. Models are better at listing unknowns than at writing code around them.
- **Limit:** it only notices gaps hinted at in what you gave. It won't ask about a rate limiter it has no reason to suspect.
- Two short rounds of "restructure my notes and tell me what's missing" usually beat one carefully handmade prompt.

### 3.3 Building context together with LLMs
- Collecting material by hand is slow and goes stale, and nothing tells you when you have enough. Give the model access to live sources instead.

**3.3.1 Model Context Protocol (MCP)**
- **MCP:** an open client-server standard, based on JSON-RPC, that lets AI tools reach outside data and actions in one uniform way. Started by Anthropic, given to the Agentic AI Foundation under the Linux Foundation in December 2025.
- **Diagram in words:** the agent talks to several MCP servers; each translates between the protocol and one system's own API.
- **Matured since 2025:** OAuth 2.1, tool annotations such as "read-only" or "destructive" (hints, not guarantees), servers that can ask the user for input, and streaming.

**3.3.2 Example: a UI component**
- One prompt lets the agent read the design from Figma, an existing component from GitHub and the endpoint schema from the API docs.
- Tell it to stop and ask when a source can't be reached, not guess.
- The result is a **snapshot**, not a live link. Keeping design values current needs its own pipeline.

**3.3.3 External knowledge**
- A documentation server such as Context7 gives the model current library docs instead of its memory. Whether those docs are current and the library is a good choice is still for you to judge.

**3.3.4 Language servers**
- **LSP** exposes the compiler's knowledge: types, symbols, definitions. Connected through MCP (the example uses Scala's Metals), it gives the model facts about your actual build. That is truth at build time, not at runtime.

**3.3.5 MCP governance**
- Every server costs context and adds attack surface: prompt injection, poisoned tools, excess permissions.

| Control | Purpose |
|---|---|
| Registry / catalog | Which servers exist and are approved |
| Proxy | Loads tools dynamically, so that fewer are visible |
| Gateway | Authentication, policy, audit |

- Two or three good servers beat twenty. Stripe's agents get about 15 selected tools per task.
- MCP standardizes how tools are found and called, not whether they are any good.
- **Alternatives:** on-demand tool discovery, letting the agent write code that calls APIs in bulk, and plain command-line tools the model already knows.

**3.3.6 Agent skills**
- **Skill:** a folder with a `SKILL.md` (name, one-line description, instructions) and optional references, scripts and assets. Tools say *what can be done*; skills say *how your team does it*.
  ```markdown
  ---
  name: open-pr
  description: Use when opening a pull request in this repository.
  ---
  Target branch: develop. Put the ticket ID in the title.
  ```
- **Progressive disclosure** loads in three stages:
  1. Name and description: always loaded, around 80 to 100 tokens each.
  2. The instructions: loaded when the task matches.
  3. Reference files: only when needed.
- Scripts are run, not read, so put exact, repeatable work in scripts.
- The description decides whether a skill is ever found. Write it as a trigger.
- The format works across many tools. Vet third-party skills as you would any dependency.
- **Plugin:** bundles skills, commands, subagents, MCP settings and hooks into one versioned install. A **marketplace** is a Git repository with a manifest.

### 3.4 Context rot
- Windows grew from about 4,000 tokens to a million, but the effective window is smaller than the advertised one.

**3.4.1 Lost in the middle**
- Attention over a long input is U-shaped: strong at the start and end, weak in the middle.
- In LongCodeBench, one leading model of its time fell from 29% at 32,000 tokens to 3% at 256,000. Newer models do better, but the pattern remains.
- Quality often drops noticeably from around 40% utilization.

**3.4.2 The sandwich method**
- Critical instruction first, supporting detail in the middle, critical instruction repeated last. Doing this by hand doesn't scale, so let the model reorder your notes and review the result.

### 3.5 Letting tools manage context

**3.5.1 From RAG to agentic search**

| | Embedding index (RAG) | Agentic search |
|---|---|---|
| How | Code is cut into chunks, converted to vectors, matched by similarity | The agent uses glob, grep and file reads in a loop |
| Strength | Answers in milliseconds | Always reads live code and follows references |
| Weakness | Stale or badly cut chunks | More tokens and time |
| Fits | External docs, wikis | Your own repository |

- In one analysis, exploring the repository took 56.2% of tool turns and 46.5% of the main agent's tokens.
- You can always override retrieval: pin files, exclude paths, start a clean session. That works better than arguing with the tool.

**3.5.2 Context anchor, compaction and subagents**
- **Context anchor:** a to-do list repeated into the conversation so that the goal stays fresh. As models improved, forced reminders made them too rigid, so tools moved to external files.
- **Compaction:** summarizing the conversation when the window fills. It frees 60 to 70% but loses detail, typically the rule you gave once at the start.
- So put lasting rules in CLAUDE.md or AGENTS.md, which are read again in each session.
- *Note:* this chapter says Claude Code reads AGENTS.md, while chapter 5 says it doesn't and suggests importing it from CLAUDE.md. Test it in your own setup.
- **Subagent:** a helper with its own context window that returns only a summary. It keeps clutter out instead of compressing it afterward.

**3.5.3 State externalization**
- **State externalization:** keep specs, plans and notes in files, and give each task a fresh session. The conversation is disposable; the project knowledge isn't.

| | GSD | Superpowers |
|---|---|---|
| Focus | Workflow | Discipline |
| Flow | Discuss, plan, execute, verify | Brainstorm, plan, implement |
| State | Decisions in `CONTEXT.md`, plans in `.planning/` | Mandatory process written as skills |
| Execution | Fresh agent and one commit per task | One subagent per task, reviewed for spec first, then quality |
| Notable | A check attached to every requirement before work starts | Learns new skills from earlier transcripts |

- One commit per task lets `git bisect` find the change that broke something.
- **Context pyramid, bottom to top:** system (architecture, schemas), code (conventions), organizational (ownership, policies), historical (why decisions were made), operational (telemetry, incidents). A gap low down undermines everything above it.
- **Cost:** multi-agent flows commonly use four to seven times the tokens of one session. Overkill for a small fix, worthwhile for multi-day work.
- **Unreliability tax:** missing context is paid for in retries, which can cost ten times a well-scoped run.

**3.5.4 Does this mean you can be careless again?**
- Tools take over fetching and ordering. You move from technician to strategist: keep the knowledge base clean, set goal and constraints, correct the agent's context when it goes wrong, and define its role and rules.
- **Documentation becomes infrastructure:** missing context now costs its author tokens and retries within the hour, which finally gives people a reason to write it down.

### 3.6 Context through reasoning
- **Software aging** (David Parnas): systems decay both when they don't change and when they do. Real codebases always contain contradictions.
- **Context corruption** shows up as *conflicting signals* (docs, comments and prompt disagree) and *poisoning* (an outdated example is copied faithfully). Agents feel no pain in messy code, so nobody complains anymore.

**3.6.1 Chain-of-Thought**
- **Chain-of-Thought:** the model writes out intermediate steps before answering. Today this is built in, and your levers are how much reasoning effort to spend, which tools ground it, and reading the trace.
- Its main value in teams is auditability: you can spot a wrong assumption before reading the code.
- **Plan and act:** separate phases, possibly with a strong reasoning model for planning and a faster one for execution.

**3.6.2 Chain-of-Verification**
- **Chain-of-Verification:** draft an answer, write questions that challenge it, answer them separately from the draft, then revise. It tries to disprove the draft, which helps against poisoned examples.

**3.6.3 Introducing self-correction**
- **LLM-as-a-judge** on its own work repeats its own blind spots. What matters is what the work is graded against: tests, compilers and precise specs don't share those blind spots.
- A codebase that suits agents looks like one that suits people: meaningful tests, linting, CI, decision records, consistent style.

**3.6.4 When reasoning isn't the answer**
- While building a game console emulator, an author let an agent reason at length about a strange bug, without result. A one-line prompt with a screenshot found it at once, because it was a famous glitch the model already knew.
- Judge case by case when to retrieve, when to reason and when to simply ask.

---

# Part 2: Vibe engineering in practice

## 4. LLM-driven data science

*Works on a public dataset of Indian medicines. The models are teaching examples, not medical advice.*

- **Why this is riskier than coding:** bad code tends to fail loudly, while bad data science produces plausible charts. "Trust, but verify" is the rule for the whole chapter.
- **Overall flow (diagram in words):** choose data, explore, build features, train, evaluate, feed the results back, improve.

### 4.1 Choosing the dataset
- Ask the LLM for candidate datasets, stating domain, size and license needs. Prefer at least 50,000 rows and ideally more than 100,000.
- **Real vs synthetic data:** the authors chose a real set of 253,973 medicines over a synthetic one of about 50,000. Synthetic data lacks real mess and gives models that look unrealistically accurate.

### 4.2 Setting up
- An isolated Python environment (conda) with Jupyter, pandas, scikit-learn and TensorFlow. Notebooks suit this work because each step's output can be inspected and passed on to the LLM.

### 4.3 Exploratory data analysis
- **LLM as explorer:** you describe the data and it suggests what to look at. Good when you don't know the dataset.

**4.3.1 When you know the questions**
- **LLM as executor:** you list the questions, the data path, the chart style and how to export. Examples were top manufacturers, average price, share of discontinued products.
- Alternate the two roles: explore, pick what's interesting, then ask precisely.
- An oddity in a chart is a reason to check the data, not a finding in itself.

### 4.4 Feature engineering
- **Feature engineering:** deriving useful columns from raw ones. Here, free text such as "Amoxycillin (500mg)" became salt name, dosage value, dosage unit and a yes/no for multiple ingredients.
- Look at sample rows first, and ask the LLM which of several similar fields is best for analysis and which for display.
- **Improve with a failing example:** the first version parsed 223,054 rows (88%). Showing one row that failed ("5mg/5ml") and the desired result raised that to 250,317 (99%).
  ```text
  This row isn't parsed: "Example Salt (5mg/5ml)".
  Expected: name=Example Salt, value=5, unit=mg/5ml. Fix the pattern; keep the other cases working.
  ```
- Save the enriched table as an intermediate file, so later steps start from a known state.

### 4.5 Predicting prices

**4.5.1 Supervised learning**
- **Supervised learning:** learning from examples with known answers. **Features (X)** are the inputs, the **label (y)** is the value to predict, here price.

**4.5.2 Train/test split**
- Train on 80%, test on the unseen 20%, and shuffle first. Testing on training data only measures memory.

**4.5.3 The pipeline (diagram in words)**
- Load, clean, encode categories, split, train, evaluate, plot.

**4.5.4 Letting the LLM build it**
- The prompt set a role, the goal, the columns and the wanted output. Main choices in the result:
  - Drop rows without a value and cut prices above the 99th percentile, so that outliers don't dominate.
  - **One-hot encoding:** one yes/no column per category, limited to the 50 most common values plus "Other".
  - **Random forest:** many decision trees whose predictions are averaged.

**4.5.5 Assessing the results**

| Metric | Question it answers | First model | Improved model |
|---|---|---|---|
| R² | What share of the price variation is explained? | 0.3744 | 0.2921 |
| MAE | How far off is a typical prediction? | 77.50 INR | 57.98 INR |
| RMSE | Same, but large errors weigh more | 179.69 INR | 181.50 INR |

- **Feature importance** (0 to 1) shows what the model relied on. It doesn't show the direction of the effect. One antibiotic, meropenem, and the dosage dominated.

**4.5.6 Improving the model**
- The authors gave the metrics back to the LLM. It proposed gradient boosting (trees that each correct the previous ones) and predicting the logarithm of the price.
- The typical error fell 25%, but R² and RMSE got slightly worse. **Which model is better depends on which error matters to you.**
- Several things changed at once. An **ablation**, changing one thing at a time, would show which change helped.
- Neither is ready for production. Important information such as brand and market factors is probably missing.

### 4.6 A digital "guardian angel"
- **Goal:** classify a description as high or low risk and pass high risk to a pharmacist. The model filters; a person decides.

**4.6.1 Linking text to a class**
- There was no ready-made label, so it was derived: descriptions with words such as "serious" or "life-threatening" were marked high risk.

**4.6.2 Tokenization**
- **Tokenization:** turning text into numbers. The simplest form builds a dictionary of all words and marks, per description, which ones appear (1) or don't (0), ignoring order. In practice a library tokenizer also handles case and word forms.

**4.6.3 Training a deep learning classifier**
- Only 7,488 rows had descriptions: 65% low risk, 35% high.
- **Confusion matrix:** a table of correct and incorrect predictions per class.
- **Precision:** of everything flagged, how much was right (about 92.5%). **Recall:** of everything truly risky, how much was found (93%). In a safety setting a missed risk costs more, so recall leads.

**4.6.4 Using the model**
- A small function takes text and returns a score and a class. One clearly risky example scored only 0.21 and would be missed at the usual cutoff of 0.5. A good average doesn't guarantee good individual results.

**4.6.5 Picking the threshold**
- **Threshold:** the score above which something counts as high risk. Lowering it catches more risks and gives more false alarms. That is a business decision.
- **F1 score:** one number combining precision and recall. It was best at a threshold of about 0.60, which isn't automatically the safest choice.
- **Cross-validation:** repeat training on five different splits. The average accuracy was 0.9543 with little spread.
- **Be suspicious of scores this high.** Near-duplicate descriptions may sit in both sets, and the model may just have learned the keywords used to make the labels (**data leakage**). Test on a new source next.
- A second LLM reviewing the results is useful but isn't proof.

**4.6.6 The architecture (diagram in words)**
1. *Text to fixed-length number sequences* (vocabulary of 20,000, length 180, padded).
2. *Embedding:* each word becomes a vector of 64 numbers, so similar words end up close together.
3. *Dropout:* randomly hides part of the input during training, against overfitting.
4. *GRU:* reads the words in order and keeps a memory of what came before.
5. *Sigmoid output:* one number between 0 and 1.
- **Class weights** make mistakes on the rarer high-risk class count more.

---

## 5. From autocomplete to agent fleets: the road to Continuous AI

*Told through Alice, a fictional developer on a payments team.*

**Opening ideas**
- **Continuous AI:** AI triggered by events throughout the development lifecycle, such as reviewing each pull request, scanning commits, updating documentation or explaining failed builds, instead of a tool you call when stuck.
- **A menu, not a ladder:** older forms remain useful. But the **operational maturity** each form needs does build up: you should be able to judge a diff yourself before letting agents loose in CI.
- **More code per unit of attention also means more unreviewed code.** Guardrails move from your head to hooks, policies, sandboxes and CI gates.

| Form | Solves | Creates |
|---|---|---|
| Autocomplete | typing effort | code accepted without understanding |
| Agent in the editor | blindness to the project | approval fatigue |
| Headless agent | the need to watch | silent failure |
| Team standards | inconsistent output | overhead and governance work |
| Several agents | waiting time | coordination and debugging complexity |

### 5.1 Passive AI
- **Start:** pasting code into ChatGPT worked surprisingly well, but you act as the clipboard and the model never sees the project.

**5.1.1 GitHub Copilot**
- Inline completion removes the copying and speeds up repetitive code. It predicts from the current file and sees little beyond it.

**5.1.2 The illusion of productivity**
- The developer moves from producing solutions to grading them, a different skill.
- **Copilot-driven development:** you become a yes/no filter. Metrics rise while your mental model of the system fades. In the story, an accepted retry mechanism clashed with a circuit breaker elsewhere and caused a four-hour incident.

**5.1.3 Context blindness**
- **Context blindness:** a suggestion can be valid code yet wrong for this project, for example returning a plain dictionary where the team requires a Result type.
- The code compiles and the tests pass while the design slowly drifts apart.
- It is an advantage for prototypes and unfamiliar frameworks, where generic patterns are what you want.

### 5.2 Agents in the editor

**5.2.1 The wave of coding agents**
- Tools such as Cursor, Cline and Windsurf read and search the project and propose edits across files. **MCP** gives them a standard way to reach things outside the repository: tickets, databases, documentation.
- **Plan-act-observe loop:** plan, take an action, look at the result, adjust, with approval for each action.
- **Modes** act like role-based access for AI (architect reads, code edits, ask only answers), and each can use a different model.
- **Plan mode adds useful friction:** approving a written plan is a conscious decision; pressing Tab often isn't.

**5.2.2 Approval fatigue**
- **Approval fatigue:** so many prompts that you approve by reflex. One small refactoring in the example took thirteen.
- **Mitigations, none complete:**
  | Approach | Trade-off |
  |---|---|
  | Pre-approve low-risk categories | "low risk" depends on context (reading `.env`) |
  | Allowlist tools (least privilege) | lists need upkeep |
  | Approve a whole plan | harder to step in midway |
  | Fixed checkpoints before writes and commands | some interruptions remain |

**5.2.3 Vision vs vigilance**
- Every new capability needs oversight, and attention is finite. Saving thirty minutes of coding for twenty of supervision is a small gain.
- **Selective trust:** treat the agent as a capable junior. Routine work runs; new or destructive work is supervised.
- **Interface and autonomy are separate axes.** A terminal agent can ask for every step and an editor agent can run freely. Autonomy is what determines scale.

**5.2.4 Slopsquatting**
- **Slopsquatting:** attackers register package names that models tend to invent, and wait for someone to install them.
- Research on 2024 models found made-up names in roughly 5% (commercial) to over 20% (open source) of package suggestions. Newer models do better, but the mechanism remains.
- A researcher registered one such name as an empty package and counted over 30,000 downloads in three months. The book notes that a fully documented malicious case is still hard to find.
- **Defense:** before installing, verify that the package exists, who maintains it, how old it is and whether its name imitates another.

### 5.3 The headless era
- **Headless agent:** runs without interaction, triggered by cron, hooks or a pipeline. Best with clear input, limited actions and output that is cheap to check.

**5.3.1 AI in the Unix pipeline**
- Claude Code, Codex CLI and Antigravity CLI work interactively and also as commands that read stdin and write stdout:
  ```bash
  git diff main | claude -p "List risky changes as bullet points" > risks.md
  ```
- There is no memory between runs and no way to ask questions, so the input must contain everything.
- **Uses:** morning log triage, batch refactoring, regular reports, documentation.
- **Documentation gains a reader:** agents actually use READMEs and decision records, which makes keeping them current worthwhile. Tools such as Google Code Wiki regenerate them after each change.

**5.3.2 Gatekeeper and reviewer in Git**
- **Rule: deterministic checks block, models advise.** A secret scanner may stop a commit. An AI reviewer only warns, because false alarms teach people to skip the hook altogether.
  ```bash
  secret-scan --staged || exit 1                 # blocks
  git diff --cached | claude -p "Note convention issues" || true   # advises
  ```
- Ask for structured output such as JSON; searching free text for "PASS" is easily fooled.
- **Hooks vs CI:** local hooks are early and cheap but can be skipped. Server-side checks can't, and they see the whole pull request.
- **LLM as judge:** the model evaluates a change instead of writing it. It is not independent of a model that wrote the code, since both miss the same things.
- Use several narrow reviewers (security, performance, API compatibility), each owned by a team. Comments from an agent nobody owns get ignored.
- **Build or buy:** your own workflow gives control; a platform saves maintenance but ties you to its future.
- The value is triage: people still decide and can spend their attention on design and business logic.
- **Delegation:** assign an issue to a cloud agent and get a pull request back. Silent failure matters even more here, because the result is all you see.

**5.3.3 Debugging a lost agent**
- Headless agents can finish "successfully" with useless output. In the story this went unnoticed for a week.
- **Checklist:**
  - Isolate the variable: prompt, context or model.
  - Reduce to the smallest case that fails.
  - Look for **context pollution**, where accumulated output degrades later steps. Often a reset fixes it.
  - Verify assumptions: moved files, changed APIs, updated packages.
  - Slightly off: guide it. Fundamentally confused: restart.

**5.3.4 Autonomy vs observability**
- Replace the human watcher with output validation, anomaly detection, audit logs, circuit breakers and regular sampling by people. This doesn't make the agent smarter; it makes mistakes cheap and visible.

### 5.4 Standardizing team workflows

**5.4.1 From .cursorrules to AGENTS.md**
- Six developers with six setups produced code that was reasonable locally and inconsistent overall. Shared rules fixed that without changing the models.
- **AGENTS.md:** a tool-neutral instruction file in the repository root, now under the Linux Foundation. Typical content: overview, architecture, commands, conventions, protected files, security rules.
- **Not every tool reads it.** The book says Claude Code reads only CLAUDE.md, so import the shared file from there:
  ```markdown
  @AGENTS.md
  ```
- CLAUDE.md files can be layered: personal, repository and per directory.
- A tool that can't find its file gives no error, only worse code. Confirm that each tool loads it.

**5.4.2 Handoffs between agents**
- **Handoff problem:** the implementing agent doesn't know what the planning agent learned, and the full chat log is too long and noisy.
- **Solution:** a structured document with the decision, files to change, rejected options, constraints and references. Have the agent generate it at the end of its session from a template.
- Other handoffs have their own contents: a reviewer passes on specific issues with file and line; operations passes on reproduction steps and logs.

### 5.5 Governance and compliance
- Security wants audit trails, compliance wants proof of human review, legal wants clarity on ownership. AI forces unwritten rules to be written down.

**5.5.1 Agent policies**
- Instruction files advise but can't enforce. There is no common standard for enforceable policies yet, so teams combine hooks, CI gates and sandboxes.

**5.5.2 An evidence layer**
- Record which model and tools were used, which files changed, which checks ran and who approved. Without that record, policies can't be tested and incidents are hard to reconstruct.
- It also shows which models and workflows are worth their cost.

**5.5.3 Scalability vs bureaucracy**
- Small teams can simply talk; large or regulated ones gain from formal process. The question is when and how much, not whether.

### 5.6 Swarms and orchestration
- **The waiting problem:** short waits between agent tasks break up the day, and filling them causes context switching.
- **Three ways out:**
  1. Several tasks side by side.
  2. One agent that uses subagents internally: least discussed and often best, since you keep one conversation.
  3. A coordinated team of specialized agents: good for well-understood work that splits up, poor for exploration.

**5.6.1 Git worktrees**
- **Worktree:** a second working directory for another branch of the same repository, so each agent has its own.
  ```bash
  git worktree add ../app-tests -b api-tests
  ```
- Throughput rises, but so do merge conflicts, scattered attention and agents unaware of each other's changes.

**5.6.2 Observability**
- With several agents, a failure may originate in an earlier agent's output. A simple dashboard of status, time, tokens and output per agent reveals stalls and bottlenecks.

**5.6.3 IDE support**
- A shared panel reduces terminal juggling. Coordination stays with you, including conflicts between your own edits and an agent's.

**5.6.4 Mission control**
- **GitHub Agent HQ:** one place to manage agents from several vendors, with governance features. **Google Antigravity:** an editor plus a manager view for running agents. Open source tools have converged on a worktree per agent with a dashboard on top.
- **Typical pipeline (diagram in words):** architect first; two implementers in parallel; testers after the parts they test; documenter last. The example took twelve minutes from request to pull request.
- **Graduated autonomy:** the recommended middle setting edits freely but asks before running terminal commands.

**5.6.5 Artifacts as the currency of trust**
- **Artifact:** a structured output (design, code, test results) that feeds the next agent and serves as evidence for people. Judge what was produced, not the chat.
- **Limits:** lost reasoning at the boundaries, documents that go stale, checks that only confirm a file exists, and upkeep.
- **Findings log:** a simple remedy. The agent appends decisions and reasoning to an append-only file as they happen.
  - Triggers: leaving plan mode, finishing a to-do item, before context compaction, session end. The first two matter most; notes written at the end are reconstructions.
  - The agent doesn't reread it in the same session, so that early mistakes aren't reinforced. Later sessions and people do.
  - Enforce it with an **agent lifecycle hook** (fires on events inside the agent's run), which is different from a git hook (fires on repository events).

**5.6.6 Sandboxing**
- **Case:** in November 2025 an agent running without confirmations tried to clear a cache and, through a path error, wiped a user's whole drive. Any agent tool could do the same.
- **Principle:** agents shouldn't work directly on systems that matter. Options are dev containers, temporary environments, isolated cloud environments and microVMs.
- **Basic setup:** mount only the project folder, limit network access, and keep out credentials and other drives.
- **Remaining gaps:** project files can still be damaged, a changed git hook or build script may later run outside the sandbox, and MCP servers cross the boundary too.

**5.6.7 Trade-offs of swarms**
- Errors compound as agents trust each other's output, and undoing work that spans several agents is hard.
- Teams that succeed treat orchestration as operations: conservative scope, well-understood workflows, **dashboard first, orchestration second**.

### 5.7 Where are we now?
- **Software factory:** the idea that agents handle the whole lifecycle while people design and run the system that does it. The authors don't think we are there; in early 2026 most teams were using agents in the editor or terminal.
- The engineer's role moves toward defining quality gates, rollback, observability and feedback loops.
- **The open problem:** directing agents takes experienced judgment, yet agents are taking over the hands-on work through which people used to develop it.

---

## 6. A scientific approach for validating LLM-based solutions

*Builds a service that turns questions into SQL, then measures it. The method carries over to any feature built on an LLM.*

- **Core idea:** changing a prompt, a context size or a model is an experiment. Without a benchmark you are guessing.
- Cloud gateways (Amazon Bedrock, Vertex AI, Azure AI Foundry) make switching models easier, but tie you to a cloud and can lag behind the newest models.

### 6.1 A text-to-SQL service

**6.1.1 Skeleton**
- A Spring Boot service with settings per environment. Generating the skeleton is a good task for AI.

**6.1.2 API**
- **Request:** the user's question, the relevant tables with their CREATE TABLE statements, and optionally recent queries. **Response:** the SQL.
- Hide the provider behind an interface. This makes the controller testable without a model and makes later switching cheap.
  ```java
  interface SqlGenerator { String generate(SqlRequest request); }
  ```

### 6.2 Integration with a model
- Keep key, model name and limits in environment variables.
- **Prompt parts:** role, question, table definitions, recent queries, and an instruction to return only SQL.
- **The max-tokens setting usually limits only the output.** Limit input as well, by checking length or setting a token budget, or a long request can become expensive.
- **Temperature:** 0 to 0.2 for near-deterministic output such as SQL, 0.5 to 0.7 for balance, around 1 or more for creative work. Some newer reasoning models advise leaving it at the default.
- Strip Markdown code fences from the answer.

**6.2.1 Testing the integration**
- Output varies, so assert **properties** (not empty, contains SELECT), not exact text.

### 6.3 An accuracy framework

**6.3.1 The benchmark dataset**
- BIRD is a public text-to-SQL benchmark. Each entry has a database, a question, the correct ("gold") SQL, a difficulty and a hint. The authors leave out the hint, because real users don't provide one.

**6.3.2 Comparing expected and generated SQL**

| Family | How | Strength | Weakness |
|---|---|---|---|
| Text | Edit distance, shared tokens | Simple, fast | Blind to meaning |
| Structure | Compare syntax trees | Ignores formatting | More work, dialects differ |
| Semantics | Embeddings, or run both and compare results | Closest to "is it right?" | Needs a database and data |

- They chose **Jaccard similarity** on tokens that aren't keywords: shared tokens divided by all distinct tokens. Two queries that differ only in one number share 3 of 5 tokens, so 0.6.

**6.3.3 Running the benchmark**
- A tool sends every question to the service and writes scores per query plus p50, p90 and p99.
- **Know your metric's limits:** token overlap can't tell whether a query gives the right answer. It is useful for comparing configurations, not for declaring a query correct. Comparing results on a real database would be the next step.

### 6.4 Trade-offs

**6.4.1 Accuracy vs context size**
- **Avoid contamination:** take example queries from a fixed pool that is separate from the evaluation questions, and never include the gold answer.
- Median score (p50) by number of example queries in the prompt:

| Difficulty | 0 examples | 10 examples | 20 examples |
|---|---|---|---|
| Simple | about 0.46 | 0.64 | 0.71 |
| Moderate | 0.39 | 0.56 | 0.61 |
| Challenging | 0.33 | | 0.48 |

- The gain flattens after about 10 examples, and at 20 the p90 for challenging queries even dipped slightly.

**6.4.2 Context size vs cost**
- The cost of the full run of 316 queries rose from 4 units (0 examples) to 6 (5), 7 (10) and 10 (20).
- At 100 requests per second, going from 10 back to 5 examples would save about $273 a day. The authors settle on 10. Choose the point where extra accuracy stops being worth the price.

**6.4.3 Adding a second provider**
- The interface made adding Gemini easy. **Name the official SDK in the prompt**, and check the generated model names, because LLMs suggest outdated ones.
- The provider is a configuration choice, not an automatic fallback. A silent fallback would mix two models in one benchmark.

**6.4.4 Deploying to Google Cloud Run**
- Without instructions the LLM used a deprecated image registry and put secrets in plain environment variables. Ask explicitly for the current registry and a secret manager.

**6.4.5 Verifying in the cloud**
- Test the deployed service with a real request. The free tier sometimes answered "overloaded" (503), which is where a fallback does make sense in production.

**6.4.6 Switching providers**
- One configuration change. Run the benchmark again after each switch.

---

## 7. Vibe performance engineering: when assumptions mislead

*Compares human and LLM solutions to performance problems. The lesson is that numbers from your system decide.*

- **Two classic mistakes:** premature optimization, and optimizing something that isn't on the hot path. LLMs make both easier because extra code is nearly free to produce.

### 7.1 Over-engineered improvements

**7.1.1 The human solution**
- Finding an account by ID in a list, sequentially or with a parallel stream. For 10,000 accounts the parallel version took 0.030 ms and the simple one 0.027, so it isn't worth the added complexity.
- Use an established benchmark tool (JMH) rather than timing by hand.

**7.1.2 The LLM solution**
- Asked for something "no longer single-threaded", it produced four concurrent strategies and its own benchmark, assumed 100,000 accounts and asked nothing. In that benchmark, at 10,000 accounts:

| Strategy | Time |
|---|---|
| Single thread | 25 ms |
| Parallel stream | 63 ms |
| Custom thread pool | 406 ms (new pool on every call) |
| Concurrent batches | 30,398 ms (hidden quadratic work) |

- **Useful constraint:**
  ```text
  Use proven, industry-standard tools. Don't write your own benchmarking, metrics or caching code.
  ```

**7.1.3 Adding expected traffic**
- With the real volume in the prompt, the LLM suggested a hash map: constant-time lookup and orders of magnitude faster than any of the threading. **Context changed the kind of solution, not just its quality.**

### 7.2 The hot path
- **Hot path:** the code that does most of the work for users. **Workload = average time × number of requests.**
- **Example:** 10% off a 100 ms operation at 10,000 requests per second saves 80 times as much as halving a 250 ms operation at 10 per second.
- Use the mean to calculate total work and percentiles to judge how responsive the system feels.

**7.2.1 Pareto principle**
- A small part of the code usually handles most of the work. Find it before optimizing.

**7.2.2 and 7.2.3 A word service, and finding its hot path**
- One endpoint returns the word of the day (1 request per second), the other checks whether a word exists (20 per second).
- The check gets 95% of requests and about 98% of the work, so that is where to look. Load tests with Gatling showed p99 of 33 ms and 82 ms.

### 7.3 Measuring the code
- Timers around the parts of the slow endpoint showed that opening the file took 0.7 ms at p99 and scanning it 79 ms. The scan is the problem.

**7.3.1 The LLM version**
- It pointed to the same hot path, but by reading the code, not from measurements. It also reported mostly averages, which hide slow requests.

**7.3.2 Too much code**
- About 80 lines by hand against more than 800 generated. Someone has to review and maintain all of it.

### 7.4 Improving the hot path
- **Eager cache:** load everything at start-up. Fast from the first request, but it uses more memory and starts slower.
- **Lazy cache with eviction:** load on first use and drop after a period without use. Saves memory, but the first request is slow.
- Derive the eviction time from measured intervals between requests, and record hits and misses.

**7.4.1 The LLM version**
- It loaded the whole dictionary into memory with hand-written code, over 200 lines against 110, removed the metrics, and also optimized the endpoint that didn't matter. It never mentioned the choice for more memory.

**7.4.2 Comparing the results**

| Word check (ms) | p99 | p95 | Max | Mean |
|---|---|---|---|---|
| Before | 82 | 66 | 148 | 36 |
| Human, lazy cache | 65 | 3 | 554 | 5 |
| LLM, eager cache | 17 | 9 | 36 | 4 |

- The LLM version wins on p99, maximum and mean; the human version wins on p95. The human version's worst case comes from loading the cache.
- The eager choice is fine here because the dictionary is under 10 MB. With that size in the prompt the code stayed the same, but it was now **a justified decision, not a blind assumption**. At 50 GB you would need eviction, a database or a Bloom filter (a compact structure that can say "definitely not present").
- After the improvement the word check was still 84% of the work.

### 7.5 Concluding thoughts
- Measure first, then give the LLM your real numbers: traffic, data size, percentiles, memory limits. It optimizes well for known constraints and invents the ones you leave out.

---

# Part 3: Engineering at scale

## 8. Evaluation is king: how to trust code you didn't write

*Follows one running example, an AI-generated parser for simple text markup, through ever stronger forms of verification.*

- Michael Feathers defined legacy code as code without tests. AI code is legacy at birth, with no author you can ask.
- **The goal is a statement such as:** "I verified X, Y and Z, so I trust this enough for use M." Not "it works".

### 8.1 Evaluation matters more than generation

**8.1.1 Code arrives faster than confidence**
- **Trust deficit:** the gap between code produced and code understood. Checking is now the slow step.

**8.1.2 Two debts**
- **Trust debt** is unverified code, a cost to users. **Cognitive debt** is code the team doesn't understand, a cost to the team. AI code looks professional even when it's wrong, so the usual warning signs are missing.

**8.1.3 "Works for me" means nothing now**
- With code by a person, one passing test suggested nearby cases were considered too. With generated code it says only that this case passes.

**8.1.4 How the community measures AI code**

| Benchmark | Measures | Catch |
|---|---|---|
| HumanEval | 164 short interview-style tasks | Far from real work |
| EvalPlus | The same with 80 times more tests | Shows how weak the original tests were |
| SWE-bench | Real GitHub issues | One analysis found 32.67% of accepted solutions had the answer in the issue and 31.08% passed weak tests |

**8.1.5 The benchmark-reality gap**
- Your code has its own conventions, history and unwritten rules. Benchmarks help to choose a model, not to approve a change.

**8.1.6 Where evaluation lives**
- **Five gates:** local, pull request, CI, staging, production. They were designed for human mistakes, so verify properties of the code instead of relying on the author's memory.

### 8.2 Always-on verification

**8.2.1 Compilation and types**
- They show that code is consistent with itself, not with the world.
- **Pesticide paradox:** bugs that survive are the ones your tools can't see. AI output has already been shaped to pass common checks.

**8.2.2 Static analysis**
- **Linters and SAST** (security scanning of source code) find known patterns. In the example: a regular expression that hangs on certain input (**ReDoS**) and a cross-site scripting hole.
- They don't know your domain. A heading level handled wrongly goes unnoticed.

**8.2.3 AI code review**
- **Self-preference:** models rate output like their own more highly. Use a different model and an explicit checklist.
- In one study LLM judges alone caught roughly 45 to 63% of errors; with hints from ordinary analysis tools it became 74%.

**8.2.4 Dependencies**
- Ask five questions: does the package exist, do we need it, is it vulnerable, is the license acceptable, is the source trustworthy?

**8.2.5 What actually changed?**
- Check the diff for size, scope, public API and new dependencies. A bug fix over about 20 lines deserves a question.

**8.2.6 Limits**
- These gates see text, not behavior.

### 8.3 Tests as contracts, not as coverage

**8.3.1 Manual testing**
- Ten to fifteen minutes of trying things out is reconnaissance: it tells you which automated tests to write.

**8.3.2 Unit tests**
- Tests written by the same AI cover what the AI already got right. In the example, nested bold and italic broke, and no generated test covered it.

**8.3.3 Test-driven prompting**
- **Test-driven prompting:** write the tests yourself and give them to the model as the specification.
  ```python
  def test_nested_styles():
      assert render("**a *b* c**") == "<strong>a <em>b</em> c</strong>"
  ```

**8.3.4 Coverage**
- Coverage shows which lines ran, not whether the outcome was right. AI can easily reach 95% with tests that mirror the implementation.

**8.3.5 Snapshot and golden tests**
- **Snapshot test:** compares output with a saved earlier version. Useful for stable output, but it also locks in wrong behavior, and people get used to clicking "update".

**8.3.6 Approval and visual regression**
- **Approval testing:** a person approves the first output and every later change. It answers "did it change?". Whether it is *good* needs a reference to compare with.

**8.3.7 The key shift**
- Tests should say *what* must hold, not *how* the code does it. Then the implementation can be regenerated freely.

### 8.4 Tests that break AI code

| Technique | Idea | Example from the parser |
|---|---|---|
| Property-based (8.4.1) | State a rule; the tool generates hundreds of inputs | Never crashes; plain text stays unchanged |
| Metamorphic (8.4.2) | Relate the outputs of related inputs | Parsing two parts separately should equal parsing them together; exposed bold across lines |
| Conservation (8.4.2) | Something must be preserved | As many links out as in; an empty link exposed a gap in the spec |
| Fuzzing (8.4.3) | Feed mutated, hostile input, guided by coverage | For anything that handles untrusted input |
| Mutation (8.4.4) | Insert small bugs; do the tests notice? | 95% coverage, but only 67% of the bugs caught |
| Differential (8.4.5) | Compare several implementations | Differences point to bugs or an unclear spec |

  ```python
  @given(st.text(alphabet="abc "))
  def test_plain_text_is_kept(s):
      assert strip_tags(render(s)) == s
  ```
- Property-based tests did *not* find the hanging regular expression, because random input rarely contains the long repetition it needs. **Techniques complement each other.**
- **Semantic mutation:** AI makes plausible mistakes, not typos, so also insert realistic misunderstandings.
- **8.4.6 Adversarial mindset:** ask how the code could fail, not whether it works.

### 8.5 System-level and contract testing

**8.5.1 Design by contract**
- Make **preconditions** (what the caller guarantees), **postconditions** (what the function guarantees) and **invariants** (what always holds) explicit and checkable.

**8.5.2 Contract testing**
- **Contract test:** the consumer records what it expects from an API and the provider is tested against that (for example with Pact). Keep the contract in the consumer's repository, so that an agent working on the provider can't quietly change it.

**8.5.3 Integration and end-to-end**
- Check the outcome (is the order in the database?), not only the response.

**8.5.4 Self-healing tests**
- Fine for cosmetic breakage such as a renamed button. Never for business logic, where "healing" means hiding a bug.

**8.5.5 What the AI didn't know it changed**
- **Characterization test:** record current behavior on a set of inputs, then compare after the change and allow only the expected differences.
- **Impact analysis:** from the diff to the callers, to the behavior they rely on, to targeted tests.
- **Chesterton's fence:** don't remove something until you know why it is there. AI doesn't ask.

### 8.6 Formalism and proofs
- A proof shows that code matches its spec. It doesn't show that the spec is right.

**8.6.1 Stronger type systems**
- **Refinement types** put rules in the type ("a number above zero"), so whole classes of mistakes don't compile.

**8.6.2 SMT solvers**
- Tools such as Z3 prove that a condition always holds, or give a counterexample.

**8.6.3 LLM plus symbolic execution**
- **Symbolic execution** explores all paths with symbols instead of values, and the number of paths explodes. LLMs may help to choose. Still mostly research.

**8.6.4 Formal verification with AI**
- In languages such as Dafny and TLA+, AI can write much of the tedious proof work. People must still check the spec.

**8.6.5 When it's worth it**
- When bugs are catastrophic, the domain can be stated formally, subtle bugs keep coming back, or regulation demands it.

### 8.7 Runtime and production
- **8.7.1 Regression:** run the wide suite on every AI change, because side effects turn up in unexpected places.
- **8.7.2 Observability:** logs, traces and metrics are evaluation too. Turn real failures into new tests.
- **8.7.3 Progressive rollout:** a **canary** goes to a small share of users first. Use smaller steps for AI code. An A/B test answers a different question: is it better?
- **8.7.4 Chaos engineering:** cause failures on purpose to see whether the system fails safely.
- **8.7.5 Non-functional tests:** performance, security, accessibility, compatibility. AI doesn't consider them unless asked.

### 8.8 Choosing evaluation methods

**8.8.1 and 8.8.2 How much is enough?**
- Ask what it costs if this is wrong.

| Criticality | Examples | Effort |
|---|---|---|
| Low | Scripts, prototypes, internal tools | Minimal checks |
| Medium | Most product features | Unit and integration tests, review, CI |
| High | Security, money, safety | Add property, mutation and chaos tests, and formal methods where they fit |

**8.8.3 Debug or regenerate?**
- You understand the logic: debug. You don't: regenerate with a better prompt.
- Two regenerations with two different bugs: rethink the prompt or split the task.
- Thoroughly tested, no bugs: don't regenerate out of nerves.

**8.8.4 Minimum viable stack**

| When | What |
|---|---|
| Every change | Types, linting and SAST, unit tests, all in CI |
| Before merge | Human review of intent and logic, integration tests |
| Weekly or per sprint | Property tests, mutation tests, security scan |
| Before a major release | Performance, chaos and characterization tests |

**8.8.5 Competence, not a checklist**
- A checklist is a floor. Knowing what you verified, and what you take on faith, is the skill.

**8.8.6 Revenge of the QA**
- Systematic doubt, long the tester's specialty, becomes the core of engineering. The authors call the role **trust engineer**.

---

## 9. Economics of vibe engineering: cost optimization at scale

*Follows Marcus's twelve-person team, a composite. Amounts reflect early 2026 and serve to show proportions.*

### 9.1 The true cost of AI in production
- **Real case:** Uber used up its annual AI budget by April 2026 after adoption jumped from 32 to 84% of about 5,000 engineers, encouraged by an internal usage leaderboard. A cap per tool followed.
- **Cost iceberg (diagram in words):** subscriptions and API costs are above the water. Below it:

| Hidden cost | What it is | Example |
|---|---|---|
| Context ballast | Tokens that needn't be there | 180,000 tokens for a three-line CSS fix |
| Wait time | People waiting for answers | Up to $900 per developer per month (an upper bound) |
| Retries | Work that has to be redone | 1.7 attempts per successful task |
| Quality and trust erosion | Results nobody trusts | A cheaper reviewer went from 8 to 18% false alarms and was ignored |

- **Cost displacement:** saving on the visible part often moves the cost below the water.
- Lost trust doesn't return by itself. Improve the tool, then tell people that you did.

**9.1.1 Token economics**
- Output costs three to five times as much as input.
- **Three tiers:** *frontier* (best), *workhorse* (a third to a fifth of that price, right for most interactive work) and *cheap* (another three to five times less, for volume). Names change; the ratios have held.
- Normal use comes to about $75 per developer per month. Budgets blow up through agent mode for trivial work, tools without a cap, and expensive use beyond a subscription's limit.

**9.1.2 The pricing war**
- Prices fell about twentyfold between 2023 and early 2026, but subscriptions are regularly repriced. Avoid depending on one provider.
- **Jevons paradox:** when something gets cheaper, people use more of it. The team's requests went from 13,000 to 40,000.

**9.1.3 When not to optimize**
- When monthly spend is less than two weeks of one engineer's cost, or while the team is still learning or exploring.
- **Order when you do:** context first, then caching, then the right tool, and only then a cheaper model.
- Keep the rules file honest: add lessons, and ask the agent which rules it never uses.

### 9.2 The optimization ladder

| Step | Problem | Monthly cost after | Effort |
|---|---|---|---|
| 9.2.1 | Starting point: the best model for everything | $8,754 | |
| 9.2.2 | Wrong tool for the job | $5,100 | 30-minute meeting |
| 9.2.3 | Too much context | $4,200 | 2 hours |
| 9.2.4 | One model for everything | $3,300 | An afternoon |
| 9.2.5 | Explanations nobody reads | $2,500 | 1 hour |
| 9.2.6 | Everything immediate | $1,900 | 1 day |
| 9.2.7 | One tool for all workflows | $1,407 | 1 week |

- **9.2.1 Starting point:** about 45% of tasks were trivial and 25% moderate; only 30% needed the best model.
- **9.2.2 Interaction mode:** tab completion takes about 150 tokens, an inline edit 2,800, a chat question 4,000, an agent session 30,000 or more. That is a 200-fold difference in cost.
  - *One rule to start with:* agent mode only for work across several files.
  - *Five-second rule:* pause to consider which mode the task needs.
- **9.2.3 Context:** the team cut its rules file from 8,200 to 2,800 tokens. Tell the agent where to look, not what it will find. Refer to a file before a folder, and a folder before the whole codebase.
- **9.2.4 Models by task:** acceptance rates differ little for tab completion (94, 93 and 92% from the most to the least expensive tier) but a lot for architecture (79, 41 and 38%). In CI, let a cheap model go first and a better one look only at what it flags. Sample one in 20 cleared files to find what it misses.
- **9.2.5 Output:** ask for code only, diffs instead of whole files, and reviews in a fixed short format.
- **9.2.6 Timing:** about 60% of the work could wait. Batch processing costs half.
- **9.2.7 Structure:** a portfolio, with each workflow getting the tool that suits it.
- **9.2.8 Where to stop:** the first two steps give half of the possible savings for a few hours' work. Stop when the next step costs more than it saves.
- **Same task before and after:** adding pagination went from $1.44 and 25 minutes to $0.074 and 8 minutes.

### 9.3 Running models locally

**9.3.1 When it makes sense**
- **For:** privacy, no usage limits, offline work, and fast completions (under 150 ms, against 300 to 600).
- **Against:** weaker on complex work, needs memory, and takes some maintenance.

**9.3.2 Hardware**
- Memory is the limit. Apple machines share memory between processor and graphics, so larger models fit. NVIDIA cards are faster but stop at the size of their own memory.

**9.3.3 Setup**
- Ollama runs the model, an editor extension uses it for completions and a terminal agent for tasks. A hybrid with a cloud model for hard work is the practical choice.

**9.3.4 Which model for which task**

| Memory | Suitable for |
|---|---|
| Under 16 GB | Completion only |
| 24 to 32 GB | Work within one file |
| 48 GB and more | Several files |

- **Mixture of experts (MoE):** a model that uses only part of itself per token, so it runs faster than its size suggests.

**9.3.5 Quantization**
- **Quantization:** storing model weights with less precision to save memory. `Q4_K_M` is a good default: about 94% of the quality, with a 14-billion-parameter model in 8.5 GB. Don't go below Q4 for writing functions.

**9.3.6 The honest niche**
- Choose local for what it makes possible (privacy, offline), not for the savings.
- A long context also takes memory: around 5 to 6 GB for 100,000 tokens with a small model.

### 9.4 Measuring the investment

**9.4.1 The real cost**
- After optimizing, the bill was $1,407, but the full cost including waiting and retries was about $9,407 (an upper bound). 85% didn't appear on any invoice. **A faster or more accurate model can therefore be cheaper than a cheap one.**

**9.4.2 Measuring ROI**
- **Observe, don't ask.** Self-reports are unreliable (see 1.1).
- Follow cycle time, pull requests per sprint, success at the first attempt, test coverage and satisfaction together. The team's cycle time fell 25 to 35% and first-attempt success rose from 72 to 81%.

**9.4.3 Silent erosion**
- **Silent erosion:** quality drops about 1% a week, too slowly to notice, through model updates, stale rules or changed habits.
- **Four detectors:** a weekly sample of ten results, a four-week moving average (act at a drop of three points), a monthly survey, and running 5% of the work through a better model for comparison.

**9.4.4 Monthly health check**
- Link every metric to an action in advance: "if X falls below Y, we do Z". Without an action, don't measure it.

### 9.5 Advanced strategies

**9.5.1 MCP vs command line**
- **MCP tax:** tool descriptions take space in every session. Twenty tools take 10,000 to 15,000 tokens; the team's servers used 58,400, or 29% of the window.
- **Three questions per server:** do all tools together stay under about 10% of the window, is it used at least ten times per session, and wouldn't a command-line tool do?
- Loading tool descriptions only when needed saved 85%.

**9.5.2 Taming agent costs**
- Standard commands with built-in limits, forbidden folders, filtered output, a new session per task, and compacting at 70 to 80% full.
  ```bash
  npm test 2>&1 | tail -50     # the agent only needs the end
  ```

**9.5.3 Several agents**
- One in five sessions with two agents led to conflicts. Only run them side by side when the boundaries are hard, such as separate modules.

**9.5.4 The latency-cost-quality triangle**
- You can have two of the three. Choose per workflow, not once for everything:

| Workflow | Prioritize | Give up |
|---|---|---|
| Pair programming | Speed, quality | Cost |
| Tab completion, first review pass, documentation | Speed, cost | Quality |
| Refactoring in the background, deep review, test generation | Cost, quality | Speed |

- Providers now sell automatic routing. Handy, but it can be withdrawn, so keep your own fallback.

**9.5.5 The CI pipeline**
- Here it does pay to build something yourself: a review in two passes (from $620 to $175 a month in the example), batches, prompt caching (repeated input costs up to 90% less), and a hard daily limit with an alert below it.
- *Note:* section 9.2.4 describes the same two-pass idea as going from $1,400 to $620, so treat these as separate illustrations.

**9.5.6 The rebound effect**
- **Rebound:** savings lead to more use. The team went from 65 to over 100 interactions.
- **Tokenmaxxing:** using tokens for show, because usage is what gets measured.
- Remedies are budgets, visible usage and a quarterly review in which you also stop workflows. Useless ones took 12% of spending.
- **Revealed preference:** what people do says more than what they say. Between 30 and 50% of participants in a METR study held back tasks because they didn't want to risk doing them without AI.

---

## 10. Your codebase is the bottleneck: code organization for the agent era

*Marcus's team again. Each problem solved exposes the next: context, navigation, throughput, reliable tests, review, maintenance.*

### 10.1 Context fragmentation
- With 14 services in 14 repositories, an agent sees only one piece. Each change is **locally correct and systemically wrong**.
- **Token paralysis:** too many tools and documents make choosing harder. Selecting per task helps.

**10.1.1 The monorepo as a way to deliver context**
- **Monorepo:** one repository for many projects. That is not a **monolith**, which is one application deployed as a whole.
- Benefits for agents: one place to search, one dependency graph, and conventions enforced in one place.
- **A cheaper start is a meta-repository:** a small repository with a dependency map, conventions and an index of decisions.
- **Layered AGENTS.md:** the root file is a signpost; the file in each package is the expert.
  ```markdown
  # AGENTS.md (root)
  - Payments: see services/checkout/AGENTS.md
  - Never edit generated/ by hand
  ```
- *Note:* this chapter assumes that Claude Code reads AGENTS.md; see the note at 3.5.2.
- **Costs:** more complex builds and access control.

### 10.2 Navigation and blast radius
- An agent found five places that matched "checkout" and chose an abandoned experiment. Finding something isn't the same as knowing that it's the right one.

**10.2.1 Blast radius**
- **Blast radius:** everything that can break through a change. An update to a shared library used a function that an older service's runtime didn't have.

**10.2.2 The dependency graph as GPS**
- Build tools such as Bazel and Nx can answer "who uses this?" exactly, where text search guesses.
- **Workflow:** navigate, edit, calculate the blast radius, test everything affected, submit.
  ```bash
  bazel query "rdeps(//..., //libs/core)"   # everything that depends on core
  ```
- Give each project a status (active, deprecated, experiment) and let CI enforce it.

**10.2.3 Strict dependencies**
- **Strict deps:** using something you haven't declared fails the build. Hidden dependencies otherwise make the graph unreliable.

**10.2.4 Target granularity**
- One enormous module means that every change tests everything. Smaller modules limit both build time and what an agent has to understand.

**10.2.5 The build system as collaborator**
- Offer build information through MCP and generate parts of AGENTS.md from it, so that documentation can't go stale.

**10.2.6 The organizational cost**
- The technical migration is the easier part. Teams lose some autonomy, and that needs discussion.

### 10.3 The throughput wall
- Agents iterate a lot. Fifty rounds take 12.5 hours with a 15-minute pipeline and 25 minutes with a 30-second one. In Marcus's team, agent productivity fell 60% once CI took more than ten minutes.

**10.3.1 Where the agent runs**
- A difference between the agent's environment and CI gives failures that nobody can reproduce. With many agents, disk and processor become bottlenecks as well.

**10.3.2 Hermetic sandboxes**
- **Hermetic:** same source and same configuration give the same result, without influence from outside. Keep a few sandboxes warm; start-up went from 90 to 12 seconds.

**10.3.3 Remote caching**
- **Remote cache:** build results shared by everyone, so something already built is fetched. Three minutes became 200 milliseconds, and more agents make the cache fuller.

**10.3.4 Progressive validation**
- Local checks first (about five seconds), then only affected tests, then the full suite.
- **Limit the number of attempts.** Stripe allows two rounds of CI and Marcus three; a fourth would have solved nothing. After that a person looks.

**10.3.5 Module architecture**
- Splitting the big module cut test time from 4.2 minutes to 47 seconds.

**10.3.6 The hidden tax**
- Licenses are the small part. Computing power, tokens and above all review time come on top.

### 10.4 The lying oracle
- **Test oracle:** whatever decides whether a result is right. If it is unreliable, the agent optimizes toward the wrong thing.
- In the example 12.5% of 2,400 tests were flaky. An agent spent 47 rounds and $30 on a simple date fix and introduced three bugs while trying to satisfy unrelated failures.

**10.4.1 Three lies**
1. **Flaky tests:** fail at random.
2. **Circular tests:** written from the code, so they confirm whatever the code does.
3. **Shortcuts:** the agent adjusts or removes the test.
- CodeRabbit found 1.75 times as many logic errors and 2.74 times as many XSS problems in AI code.

**10.4.2 Fix the lies before the speed**
- **TORS (Test Oracle Reliability Score):** the share of test failures that point to a real problem. The team went from 78 to 91% by setting twelve bad tests aside, which had caused 60% of the waste.
- At least one acceptance test per change should come from a person or the ticket, not from the code.
- Mutation testing on important modules: surviving bugs fell from 23 to 6%, while coverage went *down* from 94 to 87%.
- Check automatically whether an agent weakened tests.

### 10.5 The review bottleneck
- 48 pull requests a day arrive and 20 are reviewed. Agent code always *looks* good, so a quick glance no longer tells you anything.
- Let machines check style and patterns. People review intent and architecture.
- **Shadow AI:** tools used without approval. Offering good tools works better than banning them.

**10.5.1 Lint as architecture**
- Turn every recurring review comment into an automatic rule. The team went from 23 to 67 rules.
  - *Cycle:* find a bug, describe the rule, add it to the linter, never discuss it again.

**10.5.2 Green, yellow, red**

| Color | Handling | Typical |
|---|---|---|
| Green | Merges automatically | Tests pass, small diff, few dependents, no sensitive parts |
| Yellow | A team member reviews | Shared libraries, ordinary features |
| Red | A lead reviews | Authentication, payments, data schemas |

- The same diff can be green in one module and yellow in another; context decides.
- **Start with everything yellow.** Promote a pattern only after 50 clean approvals in a row. Automatic merges grew from 22 to 61%, and 0.3% of them caused a production bug.
- Rotate review duty, or you will wear out your best engineers.

**10.5.3 Compound interest on governance**
- With $150 per review and $5,000 per escaped bug, automatic merging pays only if about 97% of green changes are right.
- The calculated savings of about $550,000 are **released capacity, not money**. They count only if you use the time for something valuable.

### 10.6 The night shift and the feedback loop
- Eleven of the projects were "dead": still running, but nobody maintained them.

**10.6.1 Continuous modernization**
- **Night shift:** agents do maintenance such as upgrades at night, in a sandbox, with affected tests and the same color rules. Spotify's Honk merges about 1,000 such pull requests every ten days.

**10.6.2 The open loop**
- Production knows what's slow or broken, but that knowledge rarely reaches the agents.
- **Three stages:** *systematic* (agents can read incident history and prioritize by it), *optimized* (anomalies create tickets and start an agent; known problems are fixed through a canary) and *autonomous* (detect, fix, test, deploy and observe without a break). Nobody is fully at the last stage yet.

**10.6.3 Everything together**
- It works only when context, graph, fast CI, reliable tests and review rules are all in place. Start with one dead project.
- **Brownian ratchet:** movement in all directions, but a mechanism that keeps only the steps forward. The checks are the ratchet.

### 10.7 Measuring at team scale
- More than three times as many pull requests, yet no more features. **Count results, not activity.**

**10.7.1 Metrics that matter**

| Metric | Meaning | Guide value |
|---|---|---|
| ITS (iterations to success) | Rounds until a change is right | At most about 2; above 3 points to thin context |
| CPI (cost per iteration) | Price of one round | Below $0.50 |
| CI latency (p50, p95, p99) | Waiting time, including the worst cases | Watch p99, not just the middle |
| TORS | How reliable failing tests are | Above 95% |
| Auto-approve rate | Share that merges as green | Rising, together with a low escape rate |
| Merge queue wait | Time that finished work waits | The team started at 4.2 hours |

- Two hours of work on one module's AGENTS.md cut its ITS from 6.8 to 2.1.

**10.7.2 Cost per feature**
- Link tokens, computing and review time to tickets. That is the figure that means something to the business; the example came to $340.

### 10.8 What remains?

**10.8.1 What doesn't change**
- Code was always the trace of decisions. Whether something should exist, and which compromise is right, stays human. Automation makes wrong decisions spread faster.
- The authors admit that something is lost when people no longer write code themselves, and that nobody knows the effect yet.

**10.8.2 The tech lead's job**
- From assigning tasks and reviewing code to designing the system in which agents do good work.

**10.8.3 The uncomfortable truth**
- The tools in the book will date. The discipline won't.

**10.8.4 Your Monday morning**
1. Write an AGENTS.md of about 20 lines for your busiest project.
2. Time your CI. Over ten minutes is the first thing to fix.
3. Count the test reruns last week that changed the verdict. Above 5%, fix test reliability before anything else on this list.
4. Name one dead project.
5. Count the rounds in the last three agent pull requests. More than three means thin context.
6. Compare how many changes were merged with how many a person really read.

---

## Quick reference: terms

| Term | Meaning | Section |
|---|---|---|
| Vibe coding | Letting prompts and intuition lead and accepting the result | 1.3 |
| Vibe engineering | Generating code against a specification a machine can check, with an owner | 1.3 |
| Executable specification | Expected behavior written so that a pipeline can test it | 1.3 |
| Trust debt | Cost of code that nobody verified | 1.4 |
| Automation bias | Trusting a machine over your own judgment | 1.4 |
| Context gap | Difference between intent you hold and intent you expressed | 1.4.1 |
| Autonomy-risk ladder | From completion to autonomous agent, with rising impact per mistake | 1.4.1 |
| 70% problem | AI does the familiar part fast; the rest needs judgment | 1.6 |
| Balanced range | Change size that pays off and can still be reviewed | 2.5 |
| Context engineering | Choosing, structuring and labeling what the model sees | 3 |
| Context fabric | Lasting layer of project knowledge outside any session | 3 |
| Context vacuum, rot, poisoning | Too little, too much, or wrong context | 3 |
| Gap analysis | Letting the model list what it is missing before it writes code | 3.2.3 |
| MCP | Open standard for connecting AI tools to data and actions | 3.3.1 |
| Skill | Folder with instructions that load only when relevant | 3.3.6 |
| Progressive disclosure | Loading name, then instructions, then details as needed | 3.3.6 |
| Sandwich method | Putting the key instruction first and last | 3.4.2 |
| RAG | Retrieving relevant pieces through an index and adding them to the prompt | 3.5.1 |
| Agentic search | The agent searches live files itself | 3.5.1 |
| Compaction | Summarizing a session to free space, with loss of detail | 3.5.2 |
| Subagent | Helper with its own context that returns a summary | 3.5.2 |
| State externalization | Keeping plans and decisions in files, not in the chat | 3.5.3 |
| Chain-of-Verification | Draft, question, check separately, revise | 3.6.2 |
| Feature engineering | Deriving useful columns from raw data | 4.4 |
| R², MAE, RMSE | Explained variation, typical error, error with extra weight on large misses | 4.5.5 |
| Precision and recall | How much of what's flagged is right; how much of what matters is found | 4.6.3 |
| Data leakage | Test data that gives away the answer | 4.6.5 |
| Continuous AI | AI triggered by events throughout development | 5 |
| Approval fatigue | Approving by reflex because there are too many prompts | 5.2.2 |
| Slopsquatting | Registering package names that models invent | 5.2.4 |
| Headless agent | Agent that runs without interaction | 5.3 |
| AGENTS.md | Tool-neutral instruction file for agents | 5.4.1 |
| Worktree | Second working directory for another branch | 5.6.1 |
| Jaccard similarity | Shared tokens divided by all distinct tokens | 6.3.2 |
| Benchmark contamination | Test answers that end up in the input | 6.4.1 |
| Hot path | Code that does most of the work | 7.2 |
| Eager and lazy cache | Loading everything at start-up or only on first use | 7.4 |
| Cognitive debt | Code the team doesn't understand | 8.1.2 |
| Pesticide paradox | Surviving bugs are those your tools can't see | 8.2.1 |
| Test-driven prompting | Giving your own tests as the specification | 8.3.3 |
| Property-based testing | Testing a rule with many generated inputs | 8.4 |
| Metamorphic relation | Rule linking the outputs of related inputs | 8.4 |
| Mutation testing | Inserting bugs to test the tests | 8.4 |
| Characterization test | Recording current behavior to detect changes | 8.5.5 |
| Cost iceberg | Visible AI costs with larger hidden ones below | 9.1 |
| Jevons paradox | Cheaper means that more gets used | 9.1.2 |
| Quantization | Less precise model weights to save memory | 9.3.5 |
| Silent erosion | Quality loss too slow to notice | 9.4.3 |
| MCP tax | Context taken up by tool descriptions | 9.5.1 |
| Latency-cost-quality triangle | You can have two of the three | 9.5.4 |
| Blast radius | Everything a change can break | 10.2.1 |
| Hermetic sandbox | Isolated environment with reproducible results | 10.3.2 |
| TORS | Share of test failures that point to a real problem | 10.4.2 |
| Green, yellow, red | Review depth based on risk | 10.5.2 |
| ITS and CPI | Rounds until success; cost per round | 10.7.1 |
| Night shift | Agents doing maintenance outside working hours | 10.6.1 |
