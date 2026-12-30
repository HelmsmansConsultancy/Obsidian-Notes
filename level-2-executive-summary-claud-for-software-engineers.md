# Claude for Software Engineers: Level 2 extract (executive summary)

*Elton Stoneman, Mark Winteringham, Tomasz Lelek and Artur Skowroński, Manning, 2027. Personal study notes: a short summary and 5 to 8 takeaways per chapter (a little more than for longer books, since there are only four), written in my own words.*

**The book in one paragraph:** A 120-page sampler that combines four chapters from three Manning books. It starts with one developer directing Claude Code, adds staged planning with behavior-driven development (BDD), steps back to AI-assisted unit testing, and ends with agents working across a team's whole delivery process. The shared message is that producing code is getting cheap while confidence in it is not. The engineer's work therefore moves to specifying behavior, choosing quality gates, and deciding where automation is safe and where a person must check.

*The chapters keep their original numbers in the PDF (5, 6, 4, 5) and refer to parts of their source books that are not included. They are numbered 1 to 4 here.*

---

### 1. Getting started with Claude Code
*From Claude at Work, chapter 5, by Elton Stoneman*

Claude Code is a terminal tool that works inside your repository and uses the same build, test and run commands you would. The chapter takes a sample team chat app from design documents to its first finished service: initialize the repository, choose a permission mode, scaffold every component, build a minimum version of the login service, then complete it. The harder question it addresses is how to trust thousands of lines you did not write.

**Takeaways**
- `/init` creates CLAUDE.md, which is loaded at the start of every session. Let Claude write and maintain it, and add your own working rules, such as never committing on your behalf.
- There is no sandbox by default, so permission modes are your protection. Manual mode interrupts constantly; auto mode has a second model judge each tool call and is the author's usual recommendation.
- Bypassing permissions is risky even in a test environment: the author once had Claude delete a whole Azure resource group to get around a naming clash.
- Start a new project with a skeleton that runs but does nothing, then a minimum viable version of one service. Small steps keep the review manageable.
- The Superpowers plugin adds skills for brainstorming, debugging, test-driven development and code review. `/goal` keeps Claude working until a condition is met; add a turn limit, because vague goals can use a lot of tokens.
- Review from the outside: skim the important code, run the tests, run the app and explore it. Decide what would convince you before the work starts.

### 2. Planning and building in stages with BDD
*From Claude at Work, chapter 6, by Elton Stoneman*

Letting Claude run free suits clearly specified work, but other features need your decisions along the way. This chapter builds the app's messaging feature through three levels of plan (strategy, delivery, implementation) and uses Gherkin scenarios, plain given/when/then descriptions of behavior, as the main thing you review. The plans are mostly for Claude; the structure is what keeps you in control.

**Takeaways**
- In plan mode Claude can read and ask questions but not change the project. Clear the context between planning levels and pass the previous plan along as a file.
- Cut delivery into thin vertical slices, each ending in something you can demonstrate, so that each one is quick to accept.
- Write a hard stop into the plan: Claude produces the scenarios, then waits for explicit approval. Changing a scenario is far cheaper than changing finished code, and scenarios must never be edited to fit the implementation.
- Subagents work in separate contexts and report back a summary. They keep the main session clean and allow parallel work, but they only know what their prompt tells them.
- Dependent slices must be built in order, but their plans can be written in parallel. Settle shared decisions first, and use fresh subagents to review the results.
- Ask Claude to write complicated prompts for you, including the one that coordinates the subagents.
- The author's own result: the remaining slices were built in 81 minutes, with 7,400 lines of new code and tests. The saving over both chapters is put at about 30 working days for one day of directing, which is an estimate, not a measurement.

### 3. AI-assisted testing for developers
*From Software Testing with Generative AI, chapter 4, by Mark Winteringham*

Testers are usually outnumbered by developers, so this chapter shows how developers can use AI to build quality in themselves. It uses ChatGPT as a simulated pairing partner and GitHub Copilot as a code generator, in a small Java timesheet example built with test-driven development (TDD). It does not use Claude, and its examples date from around 2023, but the working method carries over.

**Takeaways**
- An LLM only simulates a tester's thinking, but that is still useful when nobody is available to pair with. Expect a mix of good and irrelevant questions and choose between them yourself.
- A reusable prompt pattern: give a role, mark the input with delimiters, name the quality characteristics you care about, fix the output format and include an example. It works for questioning user stories and for finding risks in code.
- In TDD, each unit check doubles as a prompt that tells Copilot what to build. Suggestions improve as the project gains code and checks to learn from.
- Check what you are given: Copilot proposed an outdated library version and a first draft that overwrote hours instead of adding them up, which the failing check exposed.
- Asking for more and more risks gives weaker answers and eventually invented ones. Stop and take over when the conversation starts going in circles.
- LLMs can draft code comments and release notes well enough to edit.
- Keep TDD focused on design rather than on the number of checks, and balance speed from the tool against control by you.

### 4. From autocomplete to agent fleets: the road to Continuous AI
*From Vibe Engineering, chapter 5, by Tomasz Lelek and Artur Skowroński*

The longest and broadest chapter follows a fictional developer, Alice, and her team through each form of AI assistance: autocomplete, agents in the editor, unattended agents in scripts and CI, shared team standards, and finally groups of agents. Each form solves one problem and creates another. They are options to pick by task, not a ladder, but the operational skills behind them do build on each other, so skipping ahead is expensive.

**Takeaways**
- **Autocomplete** is fast but cannot see your project's conventions. The hidden cost is accepting code you do not really understand.
- **Agents in the editor** can see the project, but constant permission prompts turn approval into a reflex. Pre-approve low-risk actions, limit the available tools, approve whole plans, and always pause before risky steps.
- **Unattended agents** suit log triage, documentation and pull request review, but they fail silently. Check what they produced, not just that they ran, and sample the output by hand.
- **Deterministic checks block, models advise.** Let tools such as secret scanners stop a commit and let AI reviewers only comment. An AI judging AI-written code is not an independent second opinion.
- **Invented package names** are an attack route: attackers can register names that models tend to make up. Verify every dependency an agent adds.
- **Team standards** belong in one shared instruction file. AGENTS.md is the cross-tool convention; the book says Claude Code reads only CLAUDE.md, so import one into the other and confirm that each tool loads it. The file guides agents but enforces nothing, so real limits need hooks, CI gates and sandboxes, plus a record of what agents did.
- **Several agents at once** cut waiting time but multiply coordination and debugging work. Build monitoring first, keep to well-understood tasks, and pass work on through short documents rather than chat logs. Since those documents lose reasoning, also keep a running log of decisions as they are made.
- **Sandbox autonomous agents.** The chapter recounts an agent wiping a user's entire drive through a path error. A sandbox limits the damage but does not protect the project files inside it.

---

### Across the chapters
- **Specify before building.** Gherkin scenarios, unit checks and handoff documents all state the intent before the code exists.
- **Trust comes from outside the code:** tests, running software, deterministic gates and audit records, rather than the model's own confidence.
- **Match the freedom to the risk.** Give agents more room where work is well specified and mistakes are easy to spot and undo.
- **The authors differ in emphasis.** Stoneman is comfortable accepting code he has not read if the outside evidence is strong. Lelek and Skowroński warn more about losing understanding, and note that directing agents takes the judgment people used to gain by doing that work themselves.
