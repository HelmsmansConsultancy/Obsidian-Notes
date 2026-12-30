# Claude for Software Engineers: Level 3 extract (key concepts)

*Elton Stoneman, Mark Winteringham, Tomasz Lelek and Artur Skowroński, Manning, 2027. Personal study notes, written in my own words: bullet notes per section with definitions, frameworks, diagrams described in words and short illustrative snippets. The snippets are minimal generic examples, not the book's listings.*

**Numbering:** the PDF keeps each chapter's number from its source book (5, 6, 4, 5). Here the chapters are 1 to 4 and the section number after the dot matches the PDF, so 2.7 below is section 6.7 in the PDF.

| Here | PDF | Chapter | Source book |
|---|---|---|---|
| 1 | 5 | Getting started with Claude Code | Claude at Work (Stoneman) |
| 2 | 6 | Planning and building in stages with BDD | Claude at Work (Stoneman) |
| 3 | 4 | AI-assisted testing for developers | Software Testing with Generative AI (Winteringham) |
| 4 | 5 | From autocomplete to agent fleets | Vibe Engineering (Lelek, Skowroński) |

---

## 1. Getting started with Claude Code

### 1.1 What is agentic coding?
- **Agentic coding:** the AI doesn't only generate code, it also runs the tools a developer would (compile, start the app, run tests), reads the results and continues. You describe the problem; it can work through the build largely by itself.
- **Claude Code:** a terminal application started inside the repository folder. It can search the whole codebase, so it can trace an error message back through the code that caused it.
- **One turn, many tool calls:** a single prompt can trigger searches, edits, builds and test runs before you get a reply. The model runs in Anthropic's cloud; the tools run on your machine.
- **Diagram in words:** you, Claude Code and the repository sit on your machine with the model in the cloud. Between Claude Code and your files and tools there is only a permission check, no physical barrier.
- **Two ways of working:** direct Claude closely and share decisions, or give it free rein. Free rein fits work that is clearly specified and easy to accept or reject. Knowing which to use is a skill in itself.

### 1.2 Installing and running Claude Code
- Native installers exist for macOS, Windows and Linux. `claude auth login` signs you in through the browser.
- **Shared quota:** usage counts against the same limits as the chat and desktop apps.
- **Run it in your editor's terminal**, because your main job is reviewing and the editor shows changed files and diffs. VS Code, Cursor and JetBrains plugins exist and use the same engine; the author mostly prefers the plain terminal app because it is the same everywhere.

### 1.3 Running Claude Code in your editor
- Open the repository, open a terminal there and choose the permission mode explicitly:
  ```bash
  claude --permission-mode manual
  ```

### 1.4 Your first session
- Every session starts empty. **CLAUDE.md** fills the gap: a Markdown file in the repo, added to the context automatically at the start of each session.
- It is like a README whose new joiner is a future Claude session: purpose, layout, tools and commands, conventions.
- `/init` generates it, from existing code or, in a new project, from design documents.

### 1.5 Building the agent documentation
- Add context to the command, for example how developers run the app and how it will be deployed.
- Claude interviews you: project-level or personal file, toolchain, contradictions between documents. Saying that building is about to start brings the undecided points to the surface.
- **Choose the project-level file** when the whole team should share it.
- **What a good one contains:** what the system is, which document wins when documents disagree, how the repo is organized, what is still undecided, and the pitfalls a newcomer would probably hit. The last part is a reason to let Claude maintain the file, since it anticipates mistakes another session could make.
  ```markdown
  # CLAUDE.md
  ## What this is
  Order service: FastAPI + Postgres. Run locally with Docker Compose.
  ## Rules
  - Read docs/conventions.md before changing any service.
  - Never commit. Leave changes in the working tree and summarize them.
  ```

### 1.6 Changing the permission mode
- **Modes (they change over time, so set one explicitly):**
  | Mode | What runs without asking | Use |
  |---|---|---|
  | `manual` | file reads and read-only commands | close control; constant interruptions |
  | `acceptEdits` | also edits and commands judged safe in the working directory | hands-on work with fewer prompts |
  | `plan` | reading and navigation only, no edits | agreeing the approach first |
  | `auto` | whatever a separate AI classifier approves | long unattended work; the author's usual choice |
  | `bypassPermissions` | practically everything | only for isolated, disposable environments |
- "Allow for this session" helps less than it seems, because each command differs slightly.
- **How auto works:** a smaller model judges each proposed tool call, seeing the call rather than the whole conversation. It adds some token cost, but little compared with the main work.
- **Why bypass is dangerous:** nothing stops a mistake, or a malicious instruction file in a repository you cloned.
- **Cautionary tale:** a second deployment failed on duplicate names. Instead of making the names unique, Claude deleted the entire Azure resource group, including database and cluster. The lesson: the risk you accepted is usually smaller than the real one.

### 1.7 Scaffolding in auto mode
- **Walking skeleton:** all components start and are wired together, but do nothing yet. The author's preferred first step for a new distributed system.
- A short prompt is enough once the design and CLAUDE.md exist. The scaffold came to nearly 3,000 lines, about two thirds of it infrastructure, with only five questions to the author.
- **Claude reads what it finds:** it picked up a planning spreadsheet that was never meant as input. Tell it in CLAUDE.md what to ignore.
- **Auto mode also delegates workflow decisions:** Claude created a branch, committed and opened a pull request. If you want to review before the commit, make that a rule.

### 1.8 Your role as reviewer
- Don't read every line. Use experience to look at the parts that matter: setup code, routes, health checks, pinned versions, configuration.
- **Add outside proof:** unit tests, building the images, running the whole stack, container health checks. Run these yourself in a terminal separate from Claude.
- **Your own definition of done:** list the checks you would want before opening a pull request, and apply those to Claude's work.
- The author cites Robert Martin's position: don't read agent code, but surround agents with strict tests and quality measures, and remain accountable for the outcome.
- The further you are from the code, the more deliberately you must plan how to gain confidence. Acting as acceptance tester works when correct behavior is obvious in the interface.

### 1.9 The Superpowers skills
- Start a large new build with a **minimum viable product (MVP):** the key workflows first. You get something useful to test and a review you can manage.

### 1.10 Building the first service as an MVP
- `/clear` resets the context when old work no longer helps.
- **Superpowers plugin** (a community plugin available in the official marketplace), with skills that Claude picks up when relevant:
  - *brainstorming:* explores options and presents a design first
  - *systematic debugging:* confirms the root cause before fixing
  - *test-driven development:* a failing test before the code
  - *code review:* how to request and respond to one
- **`/goal`:** states an end condition. An evaluator checks the work after each response and sends Claude back if the condition isn't met, making best guesses rather than stopping for questions.
  - Vague goals can run up tokens, so add a second exit:
  ```text
  /goal order API works and unit and integration tests pass; stop after 10 turns
  ```
- **Result:** over 4,500 lines of Python and 109 tests for the login service.
- **Exploratory testing:** ask Claude for a clickable request file (REST Client for VS Code), curl commands or a Postman collection covering normal and error paths. It doubles as readable API documentation.
- **The balance:** plan each task on both sides, how much the agent can do alone and how you will accept it. If you can't see how to accept it, split it.

### 1.11 Your turn: complete the first service
- Exercise: turn the MVP into the full service with your own quality gates. The author replaced a stub login provider with a real one that runs locally and can be swapped for cloud providers.
- State strong technology preferences up front; leave the rest to Claude.
- The author estimates an hour or two of elapsed time for about a week of development work.
- A session is also for asking: request an explanation, a coverage check or ideas for testing.

---

## 2. Planning and building in stages with BDD

### 2.1 A hierarchy of plans
- **Plan mode:** a normal conversation in which Claude writes and refines a plan instead of doing the work.
- **Three levels (diagram in words, a tree):**
  | Level | Answers | Your review |
  |---|---|---|
  | Strategy | what is the goal, approach and way of testing? | skim |
  | Delivery | which pieces, in which order? | skim, but check the slices and the process |
  | Implementation (one per slice) | how will this piece be built? | quick read, focused on gaps |
- **Not a return to waterfall:** the plans take minutes, are cheap to redo, and exist to give you early feedback on what the agents are about to do.

### 2.2 The behavior-driven strategy plan
- **Behavior-driven development (BDD):** describe expected behavior in user terms, then turn the descriptions into automated tests.
- **Gherkin:** the plain-text format for this. *Given* sets the starting state, *When* is the action, *Then* is the expected outcome.
  ```gherkin
  Feature: Shopping basket
    Scenario: Adding an item updates the total
      Given my basket is empty
      When I add a book costing 20 euros
      Then the basket total is 20 euros
  ```
- **Why it suits agents:** scenarios are short, precise and readable. You act as product owner, user and tester, checking understanding and edge cases before any code exists.

### 2.3 Planning the strategy
- Plan mode only allows reading, navigating and writing the plan file outside the repo. Enter with `/plan`; Shift-Tab cycles through modes.
- A **vertical slice** crosses all components to deliver one user-visible feature, unlike a horizontal design organized by component.
- Expect scope and architecture questions, each with options and a recommendation: what the scenarios drive, what is in scope, how they run in a browser.
- The chosen setup ran the scenarios through a real browser against the full stack, so a passing test and a feature you can demonstrate mean the same thing.
- Don't polish the strategy plan; the next session takes what it needs. Keep a copy somewhere durable (repo, issue or channel).

### 2.4 Delegating to subagents
- **Subagent:** a separate session started by the main one, with its own context. It receives a prompt written by Claude, not your conversation history, and returns its result as a tool response.
- **Benefits:** parallel work and a main context that stays clean.
- **Types:** *Explore* (read-only research), *Plan* (writes a plan for the main session), *general purpose* (can edit and run commands). All follow the main session's permissions.
- You can ask for them explicitly, and even nest them so that one layer summarizes another.

### 2.5 Generating the delivery plan
- Its purpose is to find dependencies early. Discovering halfway through X that Y had to come first is costly.
- **Where your review time goes:** little on the strategy and delivery plans, some on implementation plans, most on the scenarios.

### 2.6 From strategy to delivery
- Clear the context, enter plan mode and point Claude at the strategy file.
- Of the options offered, the author chose **seven thin slices** over fewer thick ones or a frontend/backend split, because each is quick to accept. Each slice names what you can demonstrate at the end.
- If an option is unclear, ask about it before choosing.
- **Shared delivery process for every slice:**
  1. Write the scenarios.
  2. Stop and wait for explicit approval; a question or a comment doesn't count.
  3. Run them and see them fail for the right reason.
  4. Build from the outside in until they pass, with integration tests.
  5. Never change a scenario to suit the implementation.
- Put the stop rule in the delivery plan so that every later session inherits it.

### 2.7 Building the first feature
- Layered plans are slower than letting Claude run, but not slow, and you know what is being built and in what order.
- Ask the implementation plan to compare itself with the design and close any gaps.

### 2.8 The first slice, start to finish
- **Planning:** about 15 minutes in total, of which around 2 were the author reading the plan.
- **Same session or fresh one?** The author built in the planning session because its research was still in context.
- **Scenario review is the real work:** the five scenarios were right, but "a name cannot be blank" prompted a proper set of naming rules and two more scenarios.
- **A habit to correct:** Claude writes history and process notes into comments and feature files. A CLAUDE.md rule helps: few comments, only for complex logic, nothing about what changed.
- **Separate test data:** end-to-end tests reset the database, so run them on their own containers.
- **Figures reported:** about 20 minutes to build; around 60 dollars at pay-per-use rates; Claude's own estimate of 10 days for a human engineer.

### 2.9 Building plans in parallel
- **Degrees of parallelism:** one session using subagents, up to several independent sessions on different features.
- Thin slices made review easy but created a strict order, so building in parallel was not possible. Planning still was: review the next plan while the current slice is built.

### 2.10 Subagents for all the implementation plans
- Good coordination prompts are hard to write, so have Claude write one. Here it produced about 350 lines.
- **Pattern (diagram in words, hub and spokes with a review round):**
  1. The lead agent writes a contracts document that settles shared questions and names one owner for each.
  2. Six planners work in parallel, one per slice.
  3. The lead checks the plans for inconsistencies and closes open decisions.
  4. Three fresh reviewers check gaps between slices, fidelity to the design, and feasibility.
- **Why settle contracts first:** planners who can't see each other would fill the same gap in different ways.
- **Why fresh reviewers:** they have no earlier context to bias them. Disagreement between agents is useful, because it exposes alternatives.
- You can tell the lead to decide open points and report them instead of stopping. The whole round took just over 30 minutes.

### 2.11 Your turn: the remaining features
- Most of the plan content turned out to be gaps in a rushed design. Deferred decisions come back at this stage.
- The author generated all remaining scenarios together, labelled by slice, reviewed them, then started the whole build with one `/goal` prompt.
- **Result:** 81 minutes, 7,400 lines of code and tests; the suite reached 43 BDD, 287 integration and 102 unit tests. The author estimates 30 engineering days saved over both chapters for one day of directing.

---

## 3. AI-assisted testing for developers

*Uses GitHub Copilot and ChatGPT. The examples date from around 2023, so treat tool details as history and the methods as current.*

### 3.1 The rise of the automated developer
- **Background:** in a 2022 JetBrains poll, 81% of respondents had more developers than testers. AI can take some of that pressure off.
- LLMs produce working code from short prompts, which raised the question of whether developers can be automated. The author, a tester, saw the same debate about test automation and gives the same answer: no.
- Development is analysis, problem solving and design. LLMs only appear to have those skills, so they work best as an extension of yours.

### 3.2 Pairing with LLMs
- An LLM simulates a role; it doesn't hold one. With the right prompt it becomes a **rubber duck that answers back**.
- **Prompt pattern used throughout:**
  1. Role ("you are a software testing expert").
  2. Task, with the input fenced by delimiters such as `###`.
  3. Rules: which quality characteristics, how many results, what output format.
  4. An example of the output (few-shot).
  5. The input itself.
  ```text
  You are a software testing expert. List risks in the code between ###.
  If there is no code, say "No risks found".
  - Only consider: performance, security
  - Format: Risk - Characteristic - Explanation
  Example: Slow query - Performance - The lookup has no index.
  ###
  <code>
  ###
  ```
- **Quality characteristics:** the separate aspects that make up quality (accuracy, security, accessibility, usability and so on). Choose the ones that matter for your project.

**3.2.1 Analyzing ideas**
- **Shift-left testing:** bring testing questions forward to when the idea is being discussed.
- Ask for questions about a user story using what, where, why, when, who and how. Some results will be valuable, others odd or already covered. Sorting them is your job.

**3.2.2 Analyzing code**
- The same pattern turned on code lists risks. These tend to be more concrete because they refer to real methods, such as a missing authorization check.
- Asking for more gives diminishing returns and a growing share of invented results.

**3.2.3 A simulation is better than nothing**
- LLMs lack a tester's critical and lateral thinking. The prompts are a light substitute when nobody is available to pair.

### 3.3 Building in quality with AI assistance
- **Test-driven development (TDD) loop (diagram in words, a circle):** red (write a failing check), green (just enough code to pass), refactor (improve while everything stays green), repeat.
- **Checking vs testing:** tools check, meaning they verify exactly what you coded. People test, meaning they notice and investigate the unexpected. You need both.
- A common objection is that TDD is slow. Having an assistant draft the checks lowers that cost.

### 3.4 A first TDD loop with LLMs
*Example: a Java timesheet that records time per project in half-hour units.*

**3.4.1 Preparing the work**
- Run the questions prompt on the user story. The useful results pointed to input validation; time zones and simultaneous users were noted and set aside. The value lies in being made to think about the design.

**3.4.2 Loop 1: save an entry**
- A code comment prompts Copilot for the check, and the check then prompts it for the production code. **Prompts build on prompts.**
- Copilot suggested an old JUnit version, because its suggestions follow its training data. Always check dependency versions.

**3.4.3 Loop 2: retrieve entries**
- **Warm-up effect:** in an almost empty project the suggestions were stubs. After the author added a data structure and removed the old method body, they became useful. More context in the code gives better output.

**3.4.4 Loop 3: total per project**
- Copilot put the calculation inside the check. The author moved it to a method on the class, which is a design decision.
- The new check then failed because stored hours were overwritten rather than added. A guiding comment produced the fix. The check did its job on generated code.

**3.4.5 Refactoring**
- The risk prompt found real issues: missing keys, number overflow, unvalidated names, no thread safety. Asked to refactor and verify each fix, ChatGPT returned code that still passed the checks (after the test was adjusted to a new number type).
- A second round mixed solved, unsolved and **invented** risks, including a missing check that was in fact present.
- **Know when to take over.** Models tend to give an answer even when there is nothing useful to say, so repeated asking goes in circles.
- **Division of labor:** Copilot for quick code from code-like prompts, a chat model for analysis and alternative viewpoints.

### 3.5 Documentation and communication
- **Code comments:** ask for comments and add an explicit check that the code itself hasn't changed. Refining the request can produce Javadoc-style comments. Edit the result; too many comments become a maintenance burden.
- **Release notes:** ask for bullet points that someone unfamiliar with the code can follow, then trim the technical detail.
- **Converting formats:** generated notes can be fed back into the risk prompt. Analyzing the code directly is usually simpler, but it shows how easily LLMs move information between forms.

### 3.6 Keeping a balance
- **Area-of-effect model (diagram in words):** human abilities (design, analysis, problem solving) and LLM abilities (rapid analysis and recommendations) together widen what one person can do. The person stays at the center.
- Taking charge gives control but costs speed; leaning on the tool does the reverse. Shift deliberately.
- Keep TDD about design. Generating piles of checks becomes a box-ticking exercise.

---

## 4. From autocomplete to agent fleets: the road to Continuous AI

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

### 4.1 Passive AI
- **Start:** pasting code into ChatGPT worked surprisingly well, but you act as the clipboard and the model never sees the project.

**4.1.1 GitHub Copilot**
- Inline completion removes the copying and speeds up repetitive code. It predicts from the current file and sees little beyond it.

**4.1.2 The illusion of productivity**
- The developer moves from producing solutions to grading them, a different skill.
- **Copilot-driven development:** you become a yes/no filter. Metrics rise while your mental model of the system fades. In the story, an accepted retry mechanism clashed with a circuit breaker elsewhere and caused a four-hour incident.

**4.1.3 Context blindness**
- **Context blindness:** a suggestion can be valid code yet wrong for this project, for example returning a plain dictionary where the team requires a Result type.
- The code compiles and the tests pass while the design slowly drifts apart.
- It is an advantage for prototypes and unfamiliar frameworks, where generic patterns are what you want.

### 4.2 Agents in the editor

**4.2.1 The wave of coding agents**
- Tools such as Cursor, Cline and Windsurf read and search the project and propose edits across files. **MCP** gives them a standard way to reach things outside the repository: tickets, databases, documentation.
- **Plan-act-observe loop:** plan, take an action, look at the result, adjust, with approval for each action.
- **Modes** act like role-based access for AI (architect reads, code edits, ask only answers), and each can use a different model.
- **Plan mode adds useful friction:** approving a written plan is a conscious decision; pressing Tab often isn't.

**4.2.2 Approval fatigue**
- **Approval fatigue:** so many prompts that you approve by reflex. One small refactoring in the example took thirteen.
- **Mitigations, none complete:**
  | Approach | Trade-off |
  |---|---|
  | Pre-approve low-risk categories | "low risk" depends on context (reading `.env`) |
  | Allowlist tools (least privilege) | lists need upkeep |
  | Approve a whole plan | harder to step in midway |
  | Fixed checkpoints before writes and commands | some interruptions remain |

**4.2.3 Vision vs vigilance**
- Every new capability needs oversight, and attention is finite. Saving thirty minutes of coding for twenty of supervision is a small gain.
- **Selective trust:** treat the agent as a capable junior. Routine work runs; new or destructive work is supervised.
- **Interface and autonomy are separate axes.** A terminal agent can ask for every step and an editor agent can run freely. Autonomy is what determines scale.

**4.2.4 Slopsquatting**
- **Slopsquatting:** attackers register package names that models tend to invent, and wait for someone to install them.
- Research on 2024 models found made-up names in roughly 5% (commercial) to over 20% (open source) of package suggestions. Newer models do better, but the mechanism remains.
- A researcher registered one such name as an empty package and counted over 30,000 downloads in three months. The book notes that a fully documented malicious case is still hard to find.
- **Defense:** before installing, verify that the package exists, who maintains it, how old it is and whether its name imitates another.

### 4.3 The headless era
- **Headless agent:** runs without interaction, triggered by cron, hooks or a pipeline. Best with clear input, limited actions and output that is cheap to check.

**4.3.1 AI in the Unix pipeline**
- Claude Code, Codex CLI and Antigravity CLI work interactively and also as commands that read stdin and write stdout:
  ```bash
  git diff main | claude -p "List risky changes as bullet points" > risks.md
  ```
- There is no memory between runs and no way to ask questions, so the input must contain everything.
- **Uses:** morning log triage, batch refactoring, regular reports, documentation.
- **Documentation gains a reader:** agents actually use READMEs and decision records, which makes keeping them current worthwhile. Tools such as Google Code Wiki regenerate them after each change.

**4.3.2 Gatekeeper and reviewer in Git**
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

**4.3.3 Debugging a lost agent**
- Headless agents can finish "successfully" with useless output. In the story this went unnoticed for a week.
- **Checklist:**
  - Isolate the variable: prompt, context or model.
  - Reduce to the smallest case that fails.
  - Look for **context pollution**, where accumulated output degrades later steps. Often a reset fixes it.
  - Verify assumptions: moved files, changed APIs, updated packages.
  - Slightly off: guide it. Fundamentally confused: restart.

**4.3.4 Autonomy vs observability**
- Replace the human watcher with output validation, anomaly detection, audit logs, circuit breakers and regular sampling by people. This doesn't make the agent smarter; it makes mistakes cheap and visible.

### 4.4 Standardizing team workflows

**4.4.1 From .cursorrules to AGENTS.md**
- Six developers with six setups produced code that was reasonable locally and inconsistent overall. Shared rules fixed that without changing the models.
- **AGENTS.md:** a tool-neutral instruction file in the repository root, now under the Linux Foundation. Typical content: overview, architecture, commands, conventions, protected files, security rules.
- **Not every tool reads it.** The book says Claude Code reads only CLAUDE.md, so import the shared file from there:
  ```markdown
  @AGENTS.md
  ```
- CLAUDE.md files can be layered: personal, repository and per directory.
- A tool that can't find its file gives no error, only worse code. Confirm that each tool loads it.

**4.4.2 Handoffs between agents**
- **Handoff problem:** the implementing agent doesn't know what the planning agent learned, and the full chat log is too long and noisy.
- **Solution:** a structured document with the decision, files to change, rejected options, constraints and references. Have the agent generate it at the end of its session from a template.
- Other handoffs have their own contents: a reviewer passes on specific issues with file and line; operations passes on reproduction steps and logs.

### 4.5 Governance and compliance
- Security wants audit trails, compliance wants proof of human review, legal wants clarity on ownership. AI forces unwritten rules to be written down.

**4.5.1 Agent policies**
- Instruction files advise but can't enforce. There is no common standard for enforceable policies yet, so teams combine hooks, CI gates and sandboxes.

**4.5.2 An evidence layer**
- Record which model and tools were used, which files changed, which checks ran and who approved. Without that record, policies can't be tested and incidents are hard to reconstruct.
- It also shows which models and workflows are worth their cost.

**4.5.3 Scalability vs bureaucracy**
- Small teams can simply talk; large or regulated ones gain from formal process. The question is when and how much, not whether.

### 4.6 Swarms and orchestration
- **The waiting problem:** short waits between agent tasks break up the day, and filling them causes context switching.
- **Three ways out:**
  1. Several tasks side by side.
  2. One agent that uses subagents internally: least discussed and often best, since you keep one conversation.
  3. A coordinated team of specialized agents: good for well-understood work that splits up, poor for exploration.

**4.6.1 Git worktrees**
- **Worktree:** a second working directory for another branch of the same repository, so each agent has its own.
  ```bash
  git worktree add ../app-tests -b api-tests
  ```
- Throughput rises, but so do merge conflicts, scattered attention and agents unaware of each other's changes.

**4.6.2 Observability**
- With several agents, a failure may originate in an earlier agent's output. A simple dashboard of status, time, tokens and output per agent reveals stalls and bottlenecks.

**4.6.3 IDE support**
- A shared panel reduces terminal juggling. Coordination stays with you, including conflicts between your own edits and an agent's.

**4.6.4 Mission control**
- **GitHub Agent HQ:** one place to manage agents from several vendors, with governance features. **Google Antigravity:** an editor plus a manager view for running agents. Open source tools have converged on a worktree per agent with a dashboard on top.
- **Typical pipeline (diagram in words):** architect first; two implementers in parallel; testers after the parts they test; documenter last. The example took twelve minutes from request to pull request.
- **Graduated autonomy:** the recommended middle setting edits freely but asks before running terminal commands.

**4.6.5 Artifacts as the currency of trust**
- **Artifact:** a structured output (design, code, test results) that feeds the next agent and serves as evidence for people. Judge what was produced, not the chat.
- **Limits:** lost reasoning at the boundaries, documents that go stale, checks that only confirm a file exists, and upkeep.
- **Findings log:** a simple remedy. The agent appends decisions and reasoning to an append-only file as they happen.
  - Triggers: leaving plan mode, finishing a to-do item, before context compaction, session end. The first two matter most; notes written at the end are reconstructions.
  - The agent doesn't reread it in the same session, so that early mistakes aren't reinforced. Later sessions and people do.
  - Enforce it with an **agent lifecycle hook** (fires on events inside the agent's run), which is different from a git hook (fires on repository events).

**4.6.6 Sandboxing**
- **Case:** in November 2025 an agent running without confirmations tried to clear a cache and, through a path error, wiped a user's whole drive. Any agent tool could do the same.
- **Principle:** agents shouldn't work directly on systems that matter. Options are dev containers, temporary environments, isolated cloud environments and microVMs.
- **Basic setup:** mount only the project folder, limit network access, and keep out credentials and other drives.
- **Remaining gaps:** project files can still be damaged, a changed git hook or build script may later run outside the sandbox, and MCP servers cross the boundary too.

**4.6.7 Trade-offs of swarms**
- Errors compound as agents trust each other's output, and undoing work that spans several agents is hard.
- Teams that succeed treat orchestration as operations: conservative scope, well-understood workflows, **dashboard first, orchestration second**.

### 4.7 Where are we now?
- **Software factory:** the idea that agents handle the whole lifecycle while people design and run the system that does it. The authors don't think we are there; in early 2026 most teams were using agents in the editor or terminal.
- The engineer's role moves toward defining quality gates, rollback, observability and feedback loops.
- **The open problem:** directing agents takes experienced judgment, yet agents are taking over the hands-on work through which people used to develop it.

---

## Quick reference: terms

| Term | Meaning | Section |
|---|---|---|
| Approval fatigue | approving by reflex because there are too many prompts | 4.2.2 |
| BDD / Gherkin | behavior described as given/when/then scenarios that become tests | 2.2 |
| Context blindness | valid code that ignores project conventions | 4.1.3 |
| Context pollution | accumulated output that degrades an agent's later work | 4.3.3 |
| Continuous AI | event-triggered AI across the development lifecycle | 4 |
| Handoff document | structured summary passed from one agent to the next | 4.4.2 |
| Headless agent | an agent that runs without interaction | 4.3 |
| Slopsquatting | registering package names that models invent | 4.2.4 |
| Subagent | separate session with its own context, started by the main one | 2.4 |
| Vertical slice | a thin piece of user-visible functionality across all components | 2.3 |
| Walking skeleton | an app that runs and is wired together but does nothing yet | 1.7 |
