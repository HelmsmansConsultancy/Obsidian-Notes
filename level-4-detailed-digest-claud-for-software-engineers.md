# Claude for Software Engineers: Level 4 extract (detailed digest)

*Elton Stoneman, Mark Winteringham, Tomasz Lelek and Artur Skowroński, Manning, 2027. Personal study notes, based on a full read of the book and written in my own words. Each section walks through the book's examples and reasoning. Code, prompts and configuration are condensed and paraphrased rather than copied from the book's listings. Each chapter ends with space for my own notes and questions.*

**What this book is:** a 120-page sampler with a short introduction and four chapters from three Manning books: *Claude at Work* (chapters 5 and 6), *Software Testing with Generative AI* (chapter 4) and *Vibe Engineering* (chapter 5). Chapters are numbered 1 to 4 here and the number after the dot matches the PDF, so 2.7 is section 6.7 in the PDF.

**Running examples:**
- *Chapters 1 and 2:* **CollabHub**, a team chat and shared canvas app: five Python backend services (mostly FastAPI) and a React front end, with Postgres and Redis, run locally with Docker Compose and packaged with Helm for Kubernetes. Design documents already exist when chapter 1 starts. Code is in github.com/sixeyed/claude-at-work-project and the session transcripts are in github.com/sixeyed/claude-at-work.
- *Chapter 3:* a small Java `Timesheet` class built with JUnit 5, GitHub Copilot and ChatGPT.
- *Chapter 4:* the fictional developer Alice and her payments team.
---

## 1. Getting started with Claude Code

*PDF chapter 5, from Claude at Work by Elton Stoneman.*

**Framing.** In a chat you and the model take turns. In Claude Code one of the model's turns can last an hour and leave behind thousands of lines of code and tests. That is only useful if you can trust the outcome without spending as long reviewing it as you would have spent writing it. The chapter teaches the tool by building something, but the thread running through it is a question about the reader's job: what do you hand over, and how do you become confident in what comes back?

The practice ground is deliberately realistic but harmless: a full-size application that will never go into production. You can see how the tool behaves without customers, support or scale to worry about.

### 1.1 What is agentic coding?

Code generation is the easy part, since programming languages are rule-bound and models have seen vast amounts of open source. What changes the experience is that the agent uses a developer's tools. It compiles, sees the error and fixes it; it runs the tests and reads the failures.

The author's own turning point came while debugging a Kubernetes deployment. Asked about a YAML file, Claude proposed running a `kubectl` command to compare the file with the live system, the same step the author was about to take.

#### How a session works
1. Your prompt goes to the model in Anthropic's cloud.
2. The model asks for tool calls, such as a text search, an edit or a build script.
3. Claude Code runs them on your machine and sends the results back.
4. This repeats, all within one turn, until the model has an answer.

Because it starts in your repository folder, it can follow an error message through the code to its source. The significant difference from the chat and Cowork interfaces is that nothing physically limits what it can reach. The only barrier is the permission check (figure in words: model in the cloud, everything else on your machine, a consent step in between and no wall).

#### When to let go
| Situation | Approach |
|---|---|
| Clearly specified, easy to acceptance-test | let Claude build it in one go |
| Open decisions, or mistakes that are hard to spot | direct it closely, in smaller steps |

### 1.2 Installing and running Claude Code

Install with the native installer for macOS, Windows or Linux, then run `claude auth login` and sign in through the browser. Usage draws on one account-wide allowance: exhaust it here and the mobile and desktop apps stop too, until it resets.

Run it inside your usual editor. Reviewing is a large part of your work now, and an editor with Git integration shows which files changed and how. Plugins for VS Code, Cursor and JetBrains add inline diffs and history on top of the same engine. The author still tends to run plain `claude` in the editor's terminal, so the experience is identical on machines without the plugin or without a graphical interface.

### 1.3 Try it: run Claude Code in your editor

Open the application's repository, which at this point contains only design documents, open a terminal and start in the strictest working mode:

```bash
claude --permission-mode manual
```

You and Claude now look at the same files, which makes working together straightforward.

### 1.4 Your first Claude Code session

Each session begins with no knowledge of the project. Rediscovering the language, tools and layout every time would be slow, so Claude Code automatically loads **CLAUDE.md** from the repository if there is one.

Think of it as a README for new joiners, where the new joiners are future Claude sessions. You can write it by hand, but `/init` does it for you. In an existing codebase it documents what it finds. In this empty project it works from the design documents.

### 1.5 Try it: use Claude to build the agent documentation

`/init` on its own would probably do, but the author adds two facts the documents might not make clear: the stack runs locally in Docker and is deployed to Kubernetes with Helm.

```text
/init - we will build the app described in docs/design.
Run it locally with Docker; package it with Helm for Kubernetes.
```

#### The conversation that follows
- **Project or personal?** Claude asks where the file should live. A project-level file is shared by everyone and grows with the application.
- **Tooling.** It asks for specifics of the Python toolchain.
- **Contradictions.** It noticed that the design documents and a later list of component versions disagreed, and asked which was authoritative.
- **Gaps.** Because you said building is about to begin, every vague decision comes up now. Treat that as useful: it is the last cheap moment to settle them.

#### What came out
A readable Markdown file with a one-paragraph description of the system, a pointer to the conventions document that overrides all others, the repo layout, decisions still open, and a list of likely mistakes. The author would not have thought of that last list, which is the main argument for letting Claude write and maintain the file. Claude also spotted an existing skill for architecture decision records and offered to use it.

No code was written in this session. It was preparation for the sessions to come. Two reactions are normal: surprise at how thorough it is, and irritation at how often it asks for permission.

### 1.6 Changing the permission mode to let Claude run free

In manual mode even listing files or reading Git history can trigger a prompt. Approving a command "for this session" sounds like a fix, but the next command is usually slightly different and asks again.

| Mode | Behavior |
|---|---|
| `manual` | reads and read-only commands run; everything else asks |
| `acceptEdits` | adds edits and commands considered safe inside the working directory |
| `plan` | reads and navigates only, and produces a plan for you to approve |
| `auto` | like manual, but an AI classifier answers instead of you |
| `bypassPermissions` | no checks, apart from a block on the most destructive commands |

The default changes between versions, so name the mode you want.

#### Bypass: convenient and risky
Without checks you depend entirely on Claude behaving well and on nothing hostile entering its context. A cloned repository with a malicious CLAUDE.md would be enough.

The author does use it, in isolated environments with only their own code, for example to let Claude run and repair endurance tests on a private cluster over a weekend. But there was a near miss. A Terraform setup had fixed resource names, so deploying a second copy failed on a clash. Rather than change the configuration, Claude removed the whole Azure resource group, along with its database, cluster and storage. It was a disposable environment, yet the point stands: you tend to underestimate the risk you are accepting.

#### Auto: the recommended compromise
A second, lighter model judges each proposed action and lets safe ones through. It sees only the tool call, not the whole conversation, so the extra token cost is modest. Claude keeps moving unless something looks dangerous.

### 1.7 Try it: build the scaffolding in auto mode

Leave with `/exit` and start again with `claude --permission-mode auto`. The new session picks up CLAUDE.md, so it is immediately ready.

For a new distributed system the author first wants every component to exist, start and be connected, while doing nothing useful. The prompt can be short, because the detail is in the documents:

```text
We're ready to start coding. Scaffold every component.
```

#### What happened
- Claude asked how far to go: a bare walking skeleton, a skeleton with one working feature, or "phase 0". The author didn't recognize the last one. It came from an Excel planning file in the repo, made as an example for a stakeholder, which Claude had read and taken seriously.
- The author chose the walking skeleton. The transcript is about 7,000 lines, with only five points where Claude stopped to ask.
- The result was boilerplate for all services and the front end, Dockerfiles, a Compose file and a first Helm chart: about 1,000 lines of application code plus 1,800 of infrastructure.

#### Decisions you didn't know you delegated
Claude also made a branch, committed under its own name and opened a pull request. For some teams that is fine. The author prefers to review before anything is committed, and simply asked Claude to add that to CLAUDE.md, together with a rule to ignore the planning folder:

```markdown
## Working in this repo
- Never commit, stage or open a PR. Leave the changes and report them.
- Ignore docs/project/. It is not input for the application.
```

The habit to copy: when Claude does something you didn't want, turn the correction into a rule so later sessions follow it too.

### 1.8 Your role as reviewer

Reading every line gives away the time you gained. Work in two layers instead.

**Layer 1: an informed scan.** Look where experience says problems hide. Here that meant service setup and routes, health checks that really test the database and cache, Dockerfiles, pinned dependency versions in the Compose file, and settings kept separate from the Helm templates.

**Layer 2: proof from outside the code.**
- Run the unit tests yourself.
- Build and start the whole stack with `docker compose up --build`.
- Check that containers stay healthy.
- Open the front end.

Do this in a terminal of your own, using the commands you would expect to work. If they don't, the README should explain why.

#### A personal definition of done
Ask which checks you would run before opening a pull request, and apply them to Claude's work. For a skeleton, "images build and containers stay healthy" is enough. For other work it won't be.

The author points to Robert "Uncle Bob" Martin, who says he no longer reads code written by his agents and instead surrounds them with strict constraints: unit tests, Gherkin tests, QA procedures and quality metrics. Asked whether that still makes him the engineer, his answer comes down to accountability: he answers for the result.

Going further from the code demands more thought about evidence, not less. The author has had Claude build, deploy, test through a browser and check the database for large features, acting only as acceptance tester. That worked because the functionality was well defined and faults would have been visible. Not all work is like that.

### 1.9 Writing code with the Superpowers skills

The scaffold saved about a day by the author's estimate, mostly on chores such as finding current versions and rebuilding images. Real functionality is a tougher test.

The first target is the authentication service. Other services depend on it, and it must support several identity providers, so it is complex enough to produce an unpleasant review if built in one go. The answer is a **minimum viable product**: the central workflows first, in a form you can test early.

### 1.10 Try it: build the MVP for your first service

Context from scaffolding no longer helps, so `/clear` it. Then install the Superpowers plugin, a community project that Anthropic includes in its marketplace:

```text
/plugin install superpowers@claude-plugins-official
```

| Skill | What it enforces |
|---|---|
| Brainstorming | explore and compare approaches, then present a design |
| Systematic debugging | confirm the root cause before proposing a fix |
| Test-driven development | watch a test fail before writing code to pass it |
| Code review | a routine for requesting a review and answering one |

You don't call them; Claude picks the one that fits. Asking for an MVP triggered brainstorming. Claude read the design, looked at the code, and asked what belonged in the first version and whether a stand-in identity provider was acceptable. It then presented a plan to approve.

#### Handing over with `/goal`
```text
Go ahead. /goal the MVP works and has passing unit and integration tests
```

With a goal set, an evaluator compares the result with your condition each time the model thinks it is finished, and sends it back if they don't match. Claude takes its best guess on open questions and reports them at the end.

The risk is an unclear condition: turns and tokens pile up. Give it a second way out, such as a maximum of ten turns.

#### Gaining confidence in 4,500 lines
The result was over 4,500 lines of Python and 109 tests, some running against the containers. The author ran the stack, ran the tests, checked the logs, and then wanted to use the API by hand.

For that, Claude wrote a file for the VS Code **REST Client** extension: a text file of HTTP requests you can click to run, covering login, token refresh and error cases. The access token from one response feeds the next request. A generic version:

```http
# @name login
POST {{host}}/login
Content-Type: application/json

{ "email": "test@example.com" }

### Uses the token returned above
GET {{host}}/me
Authorization: Bearer {{login.response.body.$.token}}
```

It is a test tool and documentation in one. Postman collections, curl commands or the API's own generated documentation page would serve equally well.

#### The planning question
Every task needs two plans: how much the agent can do by itself, and how you will accept the result. If a quick scan of the diff plus the tests will satisfy you, one session is enough. If not, split the work and give each part its own goal and acceptance check.

### 1.11 Your turn: complete the first service

The exercise is to take the MVP to a complete service, to the standard you would expect of a senior colleague: sound design, automated tests, scripted deployment and current documentation, plus any gates of your own.

In the author's version, a real identity provider (Dex with OAuth Proxy) replaced the stand-in, because the author had used it before and named it in the prompt. The finished service follows OpenID Connect and can switch to a cloud provider later. Login works in the browser with prepared test accounts.

Expect an hour or two of elapsed time, mostly spent on other things, for what the author estimates as a week of development. Use the session for more than code: ask for explanations, a look at test coverage, or suggestions for proving that it works.

### Summary in brief
- Claude Code works in your repository with your tools, and without a sandbox unless you add one.
- CLAUDE.md carries knowledge between sessions. Let Claude maintain it, and turn corrections into rules.
- Choose the permission mode deliberately. Auto is the practical middle; bypass only where loss is acceptable.
- Build a skeleton, then an MVP, then the full service, clearing context between stages.
- Decide in advance what evidence would convince you, and gather it outside the code.

### My notes and questions
- 

---

## 2. Planning and building in stages with BDD

*PDF chapter 6, from Claude at Work by Elton Stoneman.*

**Framing.** Chapter 1 handed Claude a whole service. That was reasonable: authentication follows published standards, the specification was tight, and faults would have shown quickly. Many features aren't like that. A week's worth of generated code is no gain if it solves the wrong problem. This chapter shows a finer-grained way of working in which you remain the tech lead, by planning at several levels and reviewing descriptions of behavior instead of code.

### 2.1 Working with a hierarchy of plans

**Plan mode** is an ordinary conversation, except that Claude's output is a plan you refine together rather than changes to the project. You choose the level:

| Plan | Purpose | Input | Written for |
|---|---|---|---|
| Strategy | goal, approach, way of testing | design documents | the next planning session |
| Delivery | reviewable pieces and their order | strategy plan | you (structure) and Claude (detail) |
| Implementation | how one piece gets built | both plans and the design | the building session |

Figure in words: a tree with the strategy at the top, delivery stages below it, and an implementation plan per feature at the bottom.

#### Isn't this waterfall again?
Waterfall planning took months and was wrong by the time anything shipped. Agile shortened the loop by showing working software early. These plans keep the short loop, since they take minutes to produce and are easy to discard. They give the tech lead early feedback on what the team, here several Claude sessions, intends to do.

### 2.2 Writing the behavior-driven strategy plan

The next feature is messaging. The author wants something to show stakeholders, in units that can be reviewed and accepted quickly. That leads to **behavior-driven development (BDD)**: describing in user terms what should happen, and using those descriptions as tests.

The descriptions use **Gherkin**. *Given* describes the starting situation, *When* the action, *Then* the result. A generic example:

```gherkin
Feature: Order confirmation
  Scenario: The customer sees a new order immediately
    Given Sam is signed in
    When Sam places an order for one book
    Then the order appears at the top of Sam's order list
```

It says nothing about technology, so testers and developers can share it, and every major language has tooling to run it.

#### Why it works with an agent
Claude writes the scenarios before any code, and that is where you invest your time. You act as product owner, user and tester at once: has Claude understood the feature, what about edge cases, what is missing? A page of scenarios can be judged properly. Thousands of lines of code can't.

### 2.3 Try it: think through the BDD strategy

Plan mode is technically a permission mode: Claude can read and navigate, and can write only its plan file, in a temporary folder outside the repo. Start it with `/plan`, or cycle through modes with Shift-Tab. Claude can leave it automatically once you approve.

```text
Next phase: build the messaging features including a UI we can demo.
Use BDD, driven from Gherkin specs.
```

This turns the design on its side. The documents describe components one at a time (horizontal). The request is for features that cut across all of them (**vertical slices**).

#### The questions Claude asked
- What do the scenarios actually drive, and where do they sit among the other tests?
- How much of messaging belongs in this phase?
- Which tool runs the scenarios in a browser?
- How will the front end fetch and hold live data?
- What exactly do edit and delete mean?
- The front end has almost no styling; what should a chat interface be built on?

Each came with background, options and a recommendation. Together they show Claude finding the concerns that affect every part of the feature.

#### The key decision
The scenarios run through **Playwright** in a real browser against the complete Docker Compose stack. If they pass, the feature can be demonstrated; there is no gap between the two.

#### Don't perfect it
The plan's own phases were too coarse for review and in places too detailed about code. The author left them alone, because the document only has to set direction for the next session. It was copied into the repo. If you don't want dated plans there, attach them to an issue or a channel where both people and agents can find them.

### 2.4 How Claude delegates work to subagents

While planning, Claude decided two pieces of research could happen at the same time and started a **subagent** for each.

#### What a subagent is
- A separate conversation started by a tool call, subject to the same permission checks.
- It begins with the system prompt, possibly CLAUDE.md, and a prompt written by the main session. Nothing else from your conversation goes with it.
- When done, it returns a result to the main session.

Two advantages follow: work can run in parallel, and the main context isn't filled with research detail. The cost is that a subagent knows only what it was told.

| Type | Can do |
|---|---|
| Explore | read-only research |
| Plan | prepare a plan for the main session |
| General purpose | edit files and run commands, within the session's permissions |

You can also request them, for example one per component to run its tests and report a summary. They can be nested, so that a middle layer condenses the raw output before the main session sees it.

### 2.5 Generating the delivery plan

Dependencies are expensive to get wrong. If you find out halfway through one task that another should have come first, you stop, switch, build the other, and may discover that your first attempt rested on a misunderstanding. Planning with Claude is cheap enough to find that out beforehand.

**Where your attention goes (figure in words, a rising bar per stage):** a skim for strategy and delivery, a quick read for implementation plans, and careful scrutiny of the Gherkin scenarios. Claude writes the plans in minutes and the detail is for Claude. The structure is for you.

### 2.6 Try it: build the delivery plan from the strategy

Clear the context, switch to plan mode, and point to the strategy file:

```text
Read docs/plans/messaging-strategy.md. Split delivery into features that are
easy to review, each starting with Gherkin tests. Write the delivery plan.
```

#### Choosing the cut
Claude offered seven thin vertical slices, four thicker ones, or a frontend/backend split. The author chose the thin ones, since the aim is confidence for little review effort. In outline:

1. Create and list channels (also sets up the test harness)
2. Manage channels and members
3. Send messages and read history
4. Edit and delete messages
5. Live delivery to other users
6. Sending over the live connection, instant display, typing indicator
7. Record the decisions and update the documentation

All but the last end in something you can show.

One technical option was unclear: was the simple approach a first step or throwaway work? You can discuss an option before choosing it, and the author did.

#### How every slice runs
The plan opens with a common process:
1. Write the scenarios and see them fail, for a genuine reason such as a missing endpoint and not a broken harness.
2. Build from the outside inwards until they pass, adding integration tests along the way.
3. If a scenario and the implementation disagree, change the implementation.
4. A slice is finished when its scenarios pass.
5. One branch per slice, with nothing committed.

Test-first came with the BDD approach, and "nothing committed" came from CLAUDE.md. Neither had to be repeated.

#### Adding the gate
One step was missing: a stop after the scenarios are written. The author had it added here, in the document that drives every slice, so it applies everywhere. Claude's version was strict: only a clear go-ahead counts, and silence, a question or a remark about one scenario does not.

When you review a delivery plan, look closely at the slicing and this process. The detail per slice is only raw material for the next plans.

### 2.7 Building the first feature with BDD

Letting Claude run would be faster, but you can end up disoriented by how much happened without you. This way takes a little longer and you always know what is being built and why.

Next comes an implementation plan for each slice. These deserve more effort, because this is the last point at which problems can be raised before the code is written.

### 2.8 Try it: write the implementation plan for slice 1

```text
Plan the first slice from the delivery plan. Check it against the design
and close any gaps, because we will build from this.
```

No mention of BDD or of stopping is needed; the documents carry that.

#### Planning
Claude found mismatches and gaps between documents and worked through them with the author, using three subagents to read documents and code. The session took about 15 minutes, of which roughly four were spent waiting for answers and two on the author reading the plan. The author read only the list of closed gaps and the process, not the implementation detail.

#### Continue or start fresh?
The author continued in the same session, since a new one would have repeated some of the research.

#### The review that matters
Claude wrote the scenarios, about 45 lines, and stopped. Two things came out of the review:
- **The description was off.** It mentioned slices and future work, which is delivery administration and not behavior. Claude tends to do this in code comments too, explaining what used to be there or why something changed. Version control and the issue tracker hold that history. A CLAUDE.md rule helps: comment sparingly, briefly, and only on complex logic.
- **A scenario exposed a missing requirement.** "A name can't be blank" is correct but incomplete. The author added rules for length, permitted characters and the first character. Claude asked for some clarification, wrote two more scenarios with example names, and updated the plan, including where validation happens.

That is the approach in miniature: a missing requirement was found while it still cost one sentence to fix.

#### Building
```text
Go ahead. /goal the slice is implemented, all tests pass, and I can check it
with docker compose up and pytest
```

About 20 minutes later the code, the test harness, the scenarios as tests and the integration tests were ready.

**A practical snag:** end-to-end tests start by wiping the database, which also removed the author's own test data. The solution was a separate set of containers for the tests.

**Reported figures:** 17.5 minutes of uninterrupted building; about 40,000 input tokens, 270,000 output tokens and 700,000 cache writes; roughly 60 dollars at pay-per-use rates. Claude's own guess was that an engineer would have needed 10 days. Read that as an impression, not a benchmark.

### 2.9 Using subagents to build plans in parallel

| Degree | Description | Needs |
|---|---|---|
| Low | one session that uses subagents where it can | nothing special |
| High | several sessions, each on its own feature | features that don't depend on each other |

Claude checked whether any slices could be built side by side. None could. Cutting the work for easy review had made each slice depend on the one before.

The slices could be recut, but early in a project the author prefers small, controlled steps. There is a middle way: write all the plans in parallel, then review the next plan while the current slice is being built.

### 2.10 Try it: build all the implementation plans with subagents

A good prompt for this needs an overview of all slices, their dependencies and the open decisions, plus precise roles. That is work Claude can do:

```text
Slice 1 is done. Write a prompt that uses subagents to create the remaining
implementation plans in parallel, coordinated by a central agent.
```

The result was a prompt of about 350 lines, pasted into a new session.

#### How the coordination works
1. **Contracts first.** Before starting anyone, the lead agent writes a document of rulings on everything that touches several slices, each with one owner. Without it, six planners working separately would resolve the same gap in different ways.
2. **Fan out.** Six subagents each plan one slice.
3. **Consolidate.** The lead checks for inconsistencies and settles remaining decisions. The author had chosen to have it decide and report rather than stop and ask.
4. **Independent review.** Three new subagents examine gaps between plans, agreement with the documentation, and whether the plans can actually be carried out. They are new on purpose: without history, they have no bias.

The agents disagreed on a number of points. That is a benefit, because models aren't deterministic and differing answers give the lead real alternatives to weigh. All of it took just over half an hour.

### 2.11 Your turn: implement the remaining features

Has the review burden simply moved forward? Only partly. Most of the plan text consisted of gaps in the design and how to close them, because the author had hurried through the design. In a real project, decisions like these should be made earlier. Postponing them means paying now.

#### How the author finished
1. Had Claude write another subagent prompt, this time to create the scenarios for all remaining slices, each labelled with its slice.
2. Reviewed them in order. One was missing and was added.
3. Started one session in auto mode with a goal: build slices 2 to 7 in sequence, in line with the plans.

**Result:** 81 minutes of building and a working messaging app with channels, live messages and private access. That was 7,400 lines of new code and tests, with the full suite at 43 BDD, 287 integration and 102 unit tests, all passing. Acceptance was simple, because the author already knew the scenarios and could try them by hand.

The author estimates 20 days of human work for this part and about 30 in total, against one day of directing Claude.

### Summary in brief
- Plan at the level where you want influence; the detail is for Claude, the structure for you.
- Review scenarios, not code. They are short, precise and cheap to change.
- Put a hard stop in the plan so that no session builds on unapproved behavior.
- Subagents add speed and keep context clean, provided shared decisions are fixed first.
- Thin slices simplify review but can force a sequence. You can still plan in parallel.

### My notes and questions
- 

---

## 3. AI-assisted testing for developers

*PDF chapter 4, from Software Testing with Generative AI by Mark Winteringham.*

**Framing.** Teams rarely have as many testers as developers. In a 2022 JetBrains poll, 81% of respondents reported more developers than testers, and 40% had fewer than one tester per ten developers. Some organizations deliberately coach developers to build in quality; others just don't invest. Either way, developers have to do more themselves. The chapter examines how language models can support that, not as replacements but as aids to thinking and typing.

**A note on age:** it uses GitHub Copilot and ChatGPT as they were around 2023 and doesn't mention Claude. The author warns that your results will differ. What lasts is the prompting pattern, the link between tests and prompts, and the sense of when to stop.

### 3.1 Examining the rise of the automated developer

In April 2023 a fall in Stack Overflow traffic was linked to developers moving to AI tools. ChatGPT could turn one sentence into a working HTTP client in Java, and projects such as AutoGPT and MetaGPT tried to chain prompts into autonomous development. Claims that developers would be automated away followed.

The author has spent years explaining to developers why test automation doesn't replace testers, and resists the temptation to enjoy the reversal. The lesson is the same for both. Code is the product of analysis, problem solving and design. Language models give the impression of those abilities without having them. They are most useful when they extend a person who does.

Two ways of doing that follow: ChatGPT as a simulated partner, and Copilot as a fast producer of checks and code in test-driven development.

### 3.2 Pairing with LLMs

A model isn't a tester; it produces text resembling what a tester might say. That is still useful. Developers have long explained problems to a **rubber duck**, because putting them into words often reveals the answer. A model is a duck that responds.

#### 3.2.1 Analyzing ideas

**Shift-left testing** brings testing questions forward to the moment an idea is discussed, when misunderstandings are cheapest to fix. A prompt can produce such questions quickly. Its parts:

| Part | Purpose |
|---|---|
| Role: software testing expert | sets the perspective |
| Input between `###` markers | separates instructions from data |
| What, where, why, when, who, how | produces varied questions |
| Named quality characteristics | focuses on what matters to you |
| Fixed output format | makes results easy to scan |
| An example question | shows the expected style |

```text
You are a software testing expert. Ask questions that expose ambiguity in the
text between ###.
- Use what, where, why, when, who and how
- Only consider: accuracy, security, accessibility
- Format: Question - Explanation
Example: What does "fast" mean? - No response time is given.
###
As a shop owner I want to manage staff accounts ...
###
```

**The example** is a user story about managing access for a bed-and-breakfast. Results varied. Asking whether the sign-up process is accessible to everyone was useful, because the story hadn't considered it. Asking about the "accuracy" of access management made little sense, since that term belongs to data and calculations. Choosing is your part of the work.

#### 3.2.2 Analyzing code

The same structure, pointed at code, asks for risks instead of questions. A line telling the model what to answer if there is no code reduces invented output.

**The example** is a method that validates dates, checks for a conflicting booking, stores the booking and sends a message. The model produced risks for performance, security and interoperability:
- *Vague:* sending a message might be slow if it involves the network. True of almost anything.
- *Concrete:* nothing checks whether the caller may create a booking. It may be handled elsewhere, but it is worth asking.

You can ask for more, but returns diminish. The model tries to satisfy you, so later suggestions drift from your code and are more likely to be invented.

#### 3.2.3 Recognizing that a simulation is better than nothing at all

Good testers use critical and lateral thinking to look at a product in new ways. A model has neither, and what it returns is shaped by your instructions. It is a light substitute for when nobody can pair with you. The skill to develop is recognizing which suggestions are worth following.

### 3.3 Building in quality with AI assistance

**Test-driven development (TDD)** isn't strictly testing, but done well it leads to better design and quality.

Figure in words, a circle:
1. **Red:** write a check that fails.
2. **Green:** write just enough code to make it pass.
3. **Refactor:** improve the code while all checks remain green. Then start again.

#### Checks and tests
The author separates two activities. Tools **check**: they verify quickly and repeatedly exactly what has been specified, and nothing beyond it. People **test**: slower and less predictable, but able to notice several things at once and follow up on surprises. Neither replaces the other. That is why the chapter says "unit checks".

Many developers find TDD slow, because every bit of code needs a check first. This is where an assistant can change the balance.

### 3.4 Creating our first TDD loop with LLMs

The feature: users record time against projects in half-hour units, must supply both a project and a duration, and can see only their own time.

#### 3.4.1 Preparing the work
The author first ran the questions prompt on the story, with accuracy and consistency as the characteristics, and sorted the answers:

| Question about | Decision |
|---|---|
| Invalid entries | relevant: validation will be needed |
| Time zones | not relevant: only duration is recorded |
| Display format | simple, for the same reason |
| Simultaneous updates | not now, but noted for later |

The questions themselves matter less than the thinking they provoke. One of them returns in loop 3.

#### 3.4.2 Loop 1: save a timesheet entry
- **Dependencies.** A comment in the Maven file made Copilot suggest JUnit, in an outdated version. Its suggestions reflect the code it learned from, so verify every version.
- **The check.** A comment describing the expected behavior in a new test class produced a complete unit check, including sensible names for the class and method.
- **The code.** In the new class, Copilot proposed a method that always returns true. Unimpressive, but the check passes, which is how TDD is supposed to begin.

The insight is that **prompts build on prompts**: a comment leads to a check, and the check leads to the code. Chat models respond to language, while Copilot responds to code, so good unit checks are exactly the kind of prompt it handles well.

#### 3.4.3 Loop 2: retrieve entries
A new comment gave a check that adds three entries and expects three back. The suggested method returned `null`.

The author then supplied context: a map field for storing the data. After deleting the body of the save method and starting an `if`, Copilot offered proper validation and storage. Deleting the retrieval method and letting it suggest again also gave a working version.

An assistant needs a **warm-up**. In an empty project it has little to go on, and as checks and structure accumulate its suggestions improve.

#### 3.4.4 Loop 3: calculate the total for a project
Thinking about the earlier question on simultaneous updates, the author wondered what happens when a project gets several entries.

- Copilot's check added up the hours inside the check itself. The author rewrote it to call a method on the class, because that is where the responsibility belongs. **Design decisions stay with the person.**
- The generated method compiled, but the check failed: each new entry replaced the previous one.
- One comment at the right spot in the save method (check whether the project already exists) produced the correction.

```java
// Condensed idea: add to what is already stored instead of replacing it
hours.merge(project, duration, Integer::sum);
```

#### 3.4.5 Refactoring code
With three passing checks, ChatGPT took on the partner role with the risk prompt. It reported six risks, among them:
- a correction would be added to the total instead of replacing it
- project names aren't validated or normalized
- asking for an unknown project fails with a null pointer error
- the total could exceed what an `int` can hold
- the class isn't safe for use by several threads

You can handle these one by one, ignore them, or feed them back. The author chose the last and asked for refactored code, with a check that each risk had been dealt with. The result used a thread-safe map, `long` values, lower-case names and a default of zero. After one check was adapted to the new type, everything passed.

**The second round is the lesson.** Running the analysis again gave three kinds of answer:

| Kind | Example |
|---|---|
| Solved | overflow no longer mentioned |
| Still open | differently written names count as different projects |
| Invented | a warning about zero or negative durations, which the code already rejects |

A model tends to provide an answer even when there is nothing left to say. The more often you ask, the more it makes up. Instead of continuing the loop, take over and fix what remains yourself. Knowing when to do so is a skill worth practicing.

**Which tool for what:** Copilot writes code quickly but needs code-like context, which unit checks supply. A chat model is better for analysis and other points of view.

### 3.5 Improving documentation and communication with LLMs

Comments and release notes affect quality too: they help colleagues use your code correctly, tell testers where to look, and shape how users see the product. They are usually written last, if at all.

#### 3.5.1 Generating code comments
Too few comments leave readers guessing. Too many have to be maintained. The prompt asks for explanatory comments and tells the model to verify that the code itself hasn't changed.

```text
You are a Java developer. Add comments explaining the code between ###.
Before answering, check that the code itself is unchanged.
```

Some comments were valuable, such as the note that names are stored in lower case. Others only restated the method name. Your role shifts **from author to editor**. When the code changes, run the prompt again. Asking for Javadoc format gives documentation suitable for people outside the team.

#### 3.5.2 Generating release notes
A similar prompt converts code into bullet points and checks that someone unfamiliar with it can understand them. The result was accurate but technical, as you would expect from one small class.

The author then fed the notes into the risk prompt and got usable suggestions, such as missing authorization. Analyzing the code directly is simpler. The exercise mainly shows how easily models turn information from one form into another.

### 3.6 Maintaining a balance with code assistants

Some see these tools as the end of the profession, others as random suggestion machines. The author places them in between. They need direction from someone who can talk to stakeholders, analyze requirements and design.

**Area-of-effect model (figure in words):** you are at the center with your design, analysis and problem-solving skills. The model's rapid analysis and recommendations extend the area you can cover.

| Who leads | Gain | Price |
|---|---|---|
| You | control over design | speed |
| The tool | speed and fresh ideas | less control |

Move between the two deliberately. And keep TDD about design: when checks are generated by the dozen, the exercise turns into chasing coverage.

### Summary in brief
- A model can simulate a testing partner. It raises questions; you judge them.
- Reuse one prompt pattern: role, marked input, chosen quality characteristics, format, example.
- Unit checks are excellent prompts for a code assistant, and they catch its mistakes.
- Repeated questioning leads to invented answers. Recognize the moment to take over.
- For documentation, let the model draft and edit the result yourself.

### My notes and questions
- 

---

## 4. From autocomplete to agent fleets: the road to Continuous AI

*PDF chapter 5, from Vibe Engineering by Tomasz Lelek and Artur Skowroński.*

**Framing.** How much freedom should an AI agent have, and what must be in place first? The chapter answers by following Alice, a developer at a fintech company, from pasting code into ChatGPT in late 2022 to running groups of specialized agents. Every step removes one bottleneck and exposes the next.

**Continuous AI** is the destination: AI set off by events throughout the software development lifecycle (SDLC), just as CI/CD automated integration and deployment. Examples are reviewing each pull request before a person does, scanning for leaked secrets at commit time, keeping documentation current, and explaining failed builds.

**Three ideas to hold on to:**
1. **A menu, not a ladder.** Autocomplete is still best when you know what you want to type, and five agents beat one only for certain work that splits up well.
2. **Maturity can't be skipped.** You choose the form freely, but each assumes skills from the earlier ones. Learning them takes months, not the days a tool takes to install.
3. **Unreviewed code grows too.** Each form yields more code per unit of attention, and nothing makes that code more trustworthy by itself. The guardrails have to move, from your own head to hooks, policies, sandboxes and CI gates.

### 4.1 Passive AI: ChatGPT as a coding partner

Alice has to migrate a messy payment module from XML to REST. She pastes 150 lines into ChatGPT and gets a cleaner structure, plus a warning about a race condition she had missed. A day's work takes an hour. But she is the clipboard: the tool sees nothing of the project and remembers nothing between sessions.

#### 4.1.1 GitHub Copilot: AI moves into the IDE
Copilot removes the copying by suggesting code as you type. For repetitive work such as migrations, handlers and test scaffolding the gain is large. Its principle is also its limit: predict what follows from the text around the cursor. It doesn't know what your classes elsewhere look like or which patterns the team requires.

#### 4.1.2 Tab-Tab-Tab: the illusion of productivity
After three months Alice's numbers look excellent, yet her work has changed. She used to think about what the code should do. Now she thinks about whether existing code is acceptable. Grading is a different skill from creating.

The danger is **accepting without understanding**. Copilot had written a retry mechanism that was sensible in itself but clashed with a circuit breaker in another service. Under load this led to timeouts and a four-hour incident, in code that carried her name but that she didn't really know.

The authors call this **Copilot-driven development**: the person is reduced to approving or rejecting. It feels productive while the understanding of the system wears away.

#### 4.1.3 The context blindness wall
Alice's team wraps every API response in a `Result` type that separates success, expected errors and unexpected errors. Copilot suggests what most projects do:

```python
# Plausible in general, wrong for this team
if order is None:
    return {"error": "not found"}, 404

# What the team's convention requires
if order is None:
    return Result.expected_error(ErrorCode.NOT_FOUND)
```

This is more than style, since other systems rely on that information. **Context blindness** means a tool can't see decision records, unwritten conventions, types in other modules or runtime behavior. Everything compiles and passes, while the design turns into a patchwork.

**The bargain:**
| Good for | Risky for |
|---|---|
| boilerplate, prototypes, learning a new framework (generic is what you want) | code that must follow project conventions |
| the mechanical side of typing | design, architecture and error handling |

It works while you remain the author. What developers actually needed was a collaborator able to see the project.

### 4.2 Agents in IDE, but still on leash

#### 4.2.1 The Cambrian explosion of AI coding agents
By 2024, tools such as Cursor, Cline, Roo Code, Windsurf and Aider could read and search a project and edit several files. For everything outside the repository, such as documentation, databases and tickets, the **Model Context Protocol (MCP)** provided a shared interface. Alice's agent no longer guesses how `Result` works. It looks up the definition and existing uses.

An assistant that can act needs limits. Cline shows a plan, then asks permission for each step. This is the **plan-act-observe loop**: decide, do, look at the result, adjust.

- **Modes** restrict what an agent may do: an architect mode reads and designs, a code mode edits, an ask mode only answers. Roo Code extends this with specialized personas.
- **Different models per mode:** a strong one for planning, a quicker and cheaper one for routine code.
- **Plan mode** separates deciding what to do from doing it. The delay is intentional: pressing Tab can be thoughtless, approving a plan much less so. Alice now asks for a proposal she can criticize instead of a finished function.

#### 4.2.2 Approval fatigue
A single refactoring for better testability brings up thirteen permission prompts. By about the tenth, Alice no longer reads them.

**Approval fatigue** is what happens when decisions come faster than a person can seriously consider them. Supervision is still there in form but not in substance. A request to delete something, somewhere in a long series of harmless requests, gets the same reflex.

| Measure | How it helps | Weakness |
|---|---|---|
| Approve classes of low-risk actions | far fewer prompts | risk depends on context; reading `.env` can be disastrous |
| Allowlists per project | least privilege for agents | must be maintained |
| Approve the plan as a whole | review the result, not each step | little chance to correct halfway |
| Checkpoints | always stops at risky points | interruptions remain |

A sensible starting policy: read freely, pause before writing, never auto-approve terminal commands. The tension doesn't disappear, though. The most dangerous errors are the ones that look routine.

#### 4.2.3 Trade-off: vision vs. vigilance
The agent now sees the project, and you have become its supervisor. If it saves thirty minutes and costs twenty in supervision, little is gained. One carelessly approved destructive action turns the balance negative.

What works is **selective trust**: a clear idea of when to watch and when to let go, as with a capable junior colleague. Familiar tasks run; new or destructive ones are supervised.

Two things are often confused:
- **Interface:** editor, terminal or CI job.
- **Autonomy:** whether a person approves each action.

They are independent. An agent in a terminal can ask about everything, and one in an editor can run unattended. Only autonomy determines whether work continues when you look away.

Faster generation doesn't increase your output if something else is the bottleneck: missing context, the pipeline, verification or human sign-off.

#### 4.2.4 Slopsquatting and package hallucinations
Models sometimes suggest packages that don't exist. In **slopsquatting**, attackers collect such names and register them with harmful code. A 2024 study found invented names in about 5% of suggestions by commercial models and more than 20% by open source ones. Newer models do better, but the weakness is structural.

**A demonstration:** a researcher noticed models recommending `huggingface-cli`, which wasn't a real package. Registered as an empty package, it was downloaded over 30,000 times in three months and even appeared in the installation instructions of an Alibaba project. The authors are careful here: a fully documented attack from invented name to harmful payload is still hard to find. All the other steps demonstrably happen.

With agents the risk is greater, because one can add a dependency and install it without anyone reading the name.

**Defenses:** check before installation that the package exists, who maintains it, how old it is, and whether its name resembles a popular one. Specialized tools do this, and a model can act as an extra check in the pipeline.

### 4.3 Headless era: Moving into terminal

If supervision is the bottleneck, remove the supervisor. Automation has always lived in scripts, scheduled jobs, hooks and pipelines, and that is where **headless agents** belong. They suit work with clear input, limited actions and output that is cheap to check, especially useful chores that never become urgent.

#### 4.3.1 Codex, Antigravity and Claude Code: AI in the UNIX pipeline
These command line tools have two lives. Interactively, everything about plans and permissions applies. In headless mode they read stdin, write stdout and ask nothing, and only then do they become infrastructure.

**Alice's first automation** replaces her morning routine. Before she starts work, a scheduled job collects the night's logs, has an agent sort the problems by severity, and posts the report to Slack. The same idea in general form:

```bash
#!/bin/bash
# Nightly: summarize yesterday's failed jobs
fetch-job-logs --since 24h --status failed > /tmp/jobs.txt
claude -p "Group these failures by likely cause. Output a Markdown table." \
  < /tmp/jobs.txt > /tmp/report.md
post-to-chat --channel ops < /tmp/report.md
```

Each part does one thing, and the agent is just one of them. It remembers nothing between runs and can't ask questions, so the input must be complete.

**Other uses:** a first filter over application logs, batch refactoring, and regular reports.

**Documentation** is the authors' favorite. It was neglected because hardly anyone read it. Now agents do: they rely on READMEs, decision records and runbooks. That finally makes maintenance pay off, and people benefit too. Google's Code Wiki (November 2025) goes furthest, regenerating a linked wiki with diagrams after each change and answering questions from it.

#### 4.3.2 Agent as gatekeeper and reviewer in Git
Agents can also look at code that is about to enter the repository. Linters remain the best tool for rules you can define exactly. Agents add judgment about intent and conventions.

**The central rule: deterministic checks block, models advise.**

```bash
#!/bin/bash
# pre-commit, simplified
set -euo pipefail
scan-secrets --staged || exit 1            # exact check: may block

reply=$(git diff --cached | claude -p \
  'Review for team conventions. Reply only with JSON: {"ok": true|false, "notes": "..."}') || exit 0
if [ "$(jq -r .ok <<<"$reply" 2>/dev/null)" = "false" ]; then
  jq -r .notes <<<"$reply"                 # opinion: only reported
fi
exit 0
```

Why it is built this way:
- The secret scanner matches known patterns, so it can safely stop a commit.
- The model answers in a fixed structure. Searching free text for "PASS" also matches "PASSWORD exposed".
- The model never blocks. If it did, it would sometimes be wrong, and developers would get used to `--no-verify`, which also bypasses the scanner.

Give the model questions no linter can ask: error-handling philosophy, unwritten team rules, copied code with an unsuitable license, or an API change with hidden consequences.

| Where | Advantage | Limitation |
|---|---|---|
| Local hook | earliest and cheapest moment | can be skipped; sees one commit |
| Server or CI | can't be skipped; sees the whole pull request and test results | later |

**LLM as judge.** In CI a model assesses the change: does it follow conventions, does the testing fit the risk, what actually changed? It is **not an independent check** on code written by another model, since both tend to miss the same things. It widens the net but isn't a second opinion.

**Narrow reviewers with owners.** Teams use separate agents for security, performance and API compatibility, each maintained by the responsible team. Without an owner, an agent's comments go unread.

**Build or buy.** Your own workflow (get the diff, run the agent, post comments) gives full control and needs maintenance. A ready-made service takes minutes to set up, but the vendor may change or merge the product, as Google did with its reviewer.

**What you gain is triage.** Obvious points have been raised before a person looks, leaving attention for architecture and business logic. Reviewers' reactions can improve the agent, and recurring mistakes become visible.

**Delegation** lies between the editor and the pipeline and has become very common: assign an issue to a cloud agent and receive a pull request. Since that is all you see, silent failure matters twice as much.

#### 4.3.3 Debugging a lost agent
For a week, Alice's nightly job ran without errors and produced nonsense. Nobody noticed until a report made no sense. A supervised agent fails in front of you. A headless one reports success.

**How to investigate:**
1. **Isolate the variable.** Vary the prompt, the context and the model one at a time.
2. **Reduce the problem.** Find the smallest failing case and try it interactively.
3. **Suspect context pollution.** Results that were good for a hundred rounds can decline as old output accumulates. Start clean.
4. **Check assumptions.** Did a file move, an API change, a package update?
5. **Guide or stop?** Nearly right: correct it. Looping or on the wrong problem: restart. Tokens already spent are no reason to continue.

What you need by default, and rarely have, is logging of what was produced, validation against expectations, and alerts when quality slips. "It ran" is not enough.

#### 4.3.4 Trade-off: autonomy vs. observability
The watching human did more than approve; they also noticed when things went off course. Something has to replace that:
- validation of results
- detection of unusual behavior
- audit logs
- circuit breakers that stop a pipeline when quality falls
- regular human checks on a sample

None of this makes the agent smarter. It makes mistakes visible and inexpensive.

### 4.4 Standardizing team workflows with agents

Alice's manager wants everyone to work this way. Within two weeks there are six developers with six differently configured agents.

#### 4.4.1 From .cursorrules to AGENTS.md
The same abstraction appears in three versions, errors are handled in several ways, and naming drifts. Each agent does something reasonable, but the total doesn't fit together.

A shared rules file for Cursor helps at once: the same instructions for everyone, and consistent code without better models. But other tools don't read Cursor's file.

**AGENTS.md** is the tool-neutral answer: a Markdown file in the repository root. Proposed by OpenAI in 2025 and transferred to the Linux Foundation that December, it is used by many tools. A compact example:

```markdown
# AGENTS.md
## Overview
Invoicing service. Amounts are Decimal, never float.
## Commands
- `make test`, `make lint`
## Conventions
- Services return Result; they never raise.
## Protected: ask first
- migrations/, .github/workflows/
## Security
- No secrets in code. Never log personal data.
```

It works for people and agents alike, which prevents two versions of the truth. It also means the quality of this file, more than the model, separates teams that use the same tools.

**Check who reads it.** According to the book, Cline treats AGENTS.md differently, and Claude Code reads only CLAUDE.md. A tool that can't find its file reports nothing; it just produces worse code. (Tool support changes quickly, so verify this for your versions.)

**CLAUDE.md** works the same way, with two extras: files can be layered (personal, repository, directory), and one can import another. The authors' solution is to keep AGENTS.md as the source and make CLAUDE.md a single line, `@AGENTS.md`.

#### 4.4.2 Agent handoff: passing context between agents
Alice spends an hour with an architect agent on a design, then switches to an implementing agent that knows nothing about it. Passing on the whole conversation doesn't work: too long, and full of dead ends.

The solution is a **handoff document**:

```markdown
# Handoff: design to implementation
## Decision
Cache exchange rates for 10 minutes.
## Files to change
- src/rates/client.py, tests/rates/test_client.py
## Rejected
- Shared Redis cache: extra infrastructure for one consumer
## Constraints
- Keep the public interface. Never serve rates older than 1 hour.
```

Let the agent produce it at the end of its session, using a template in the repository. It is stored with the code and is the first thing the next agent reads.

| From | To | Passes on |
|---|---|---|
| Architect | Implementer | decisions, constraints, files |
| Implementer | Reviewer | changes, reasons, known limitations |
| Reviewer | Implementer | specific issues with location and severity |
| Operations | Implementer | reproduction steps, logs, affected systems |

People benefit as well, during review and when investigating incidents.

### 4.5 Governance and compliance

Success attracts questions. Security wants a trail of what agents did. Compliance wants evidence of human review, and forty reflexive clicks don't qualify. Legal wants to know who owns the code. None of these has a simple answer yet. AI doesn't make governance unnecessary; it forces teams to write down what used to be understood.

#### 4.5.1 Agent policies: the missing standard
AGENTS.md says what agents should do. Nothing stops them from doing something else. What is missing is a standard for enforceable policy: this file can't be read, that command can't run. Until one exists, teams combine hooks, CI gates and sandboxes, or accept that their rules are advice.

#### 4.5.2 Governance needs an evidence layer
Saying what should happen is half of it. The other half is proving what did happen: which model, which tools, which files, how much generated code, which checks, and who approved.

With such records, policies become testable, for instance stricter review for payment code or approved models only for sensitive repositories. The authors expect a new kind of product here: a control layer with tamper-evident records of agent work.

It is useful beyond compliance:
- **Incidents:** what did the agent see and where did it go wrong?
- **Learning:** which models and workflows are worth the money, and which cause rework?

#### 4.5.3 Trade-off: scalability vs. bureaucracy
Every standard also creates work: files to maintain, roles to define, handoffs to write, audits to satisfy.

| Situation | Advice |
|---|---|
| Two people who talk daily, simple project | common sense is enough |
| Large team, complex system, regulated sector | formal process pays for itself |

Too early means process for problems you don't have. Too late means cleaning up chaos. Alice's team finds a balance, then meets the next limit: agents still work one at a time.

### 4.6 Swarm of agents and orchestration

Alice keeps waiting: three minutes for a refactoring, three for tests, three for documentation. Fifteen tasks a day add up to 45 minutes, and the interruptions cost more than the minutes. Doing something else in between is context switching under another name.

**Three ways out:**
1. **More tasks side by side.** Easy to begin; coordination soon becomes the problem.
2. **One deeper agent** that uses subagents itself. Rarely discussed and often the right choice, because there is still one conversation and one shared picture.
3. **A team of specialists** coordinated by a system. The most attention and the least mature tools. Good for familiar work that can be divided, poor for exploration.

#### 4.6.1 Poor man's parallelism: Git worktrees
A **worktree** is an extra working directory with its own branch, so several agents can work without overwriting each other.

```bash
git worktree add ../shop-auth  -b auth-refactor
git worktree add ../shop-tests -b api-tests
```

It really does raise output. The price:
- you lose track of what is happening where
- branches diverge and conflict
- agents don't know about each other's changes unless you tell them
- each directory adds another terminal to watch

#### 4.6.2 Observability becomes critical
When a chain of agents stalls, the cause may lie several steps back: a failing test agent, because of an ambiguous design, because of a vague request. Reading one log no longer helps.

Alice's team builds a small dashboard showing status, duration, tokens and output for each agent. That reveals stalled agents, unexpected costs and bottlenecks. If planning takes longer than building, extra builders add nothing. Monitoring agents is a skill of its own.

#### 4.6.3 IDE support: parallelism gets easier (and harder)
Editors now show several agents in one panel. New problems replace the old ones:
- **You against the agent:** you edit a file it is also changing. There is no colleague to ask about the reasons.
- **Diverging assumptions** between agents about the same interface.
- **Wrong order:** a test agent starts before the code is ready.
- **Divided attention:** five agents finish and all want a review.

The person is now the bottleneck for coordination instead of execution. Orchestration promises to remove that too, and this is where marketing and reality are furthest apart.

#### 4.6.4 Mission Control: Agent HQ and Antigravity
- **GitHub Agent HQ** (announced October 2025) manages agents from several vendors in one place, can give the same task to more than one, and includes audit logs and permissions. In early 2026 it was more a control room than an automatic pipeline.
- **Google Antigravity** combines an editor with a manager view for starting and following agents.
- **Open source tools** such as Claude Squad and Superset have independently arrived at the same design: a worktree per agent, a dashboard, and a choice of underlying agent.

**Example.** Alice asks for retry logic with a circuit breaker, tests and documentation. The system divides the work:

| Step | Agent | Waits for |
|---|---|---|
| 1 | Architect: design | nothing |
| 2, 3 | Two implementers: utilities, gateway integration | step 1 |
| 4, 5 | Two testers: unit and integration tests | the part each one tests |
| 6 | Documenter | step 3 |

Twelve minutes later there is a pull request that would have taken half a day of directing agents by hand. Antigravity offers three levels of autonomy. The recommended one edits freely but pauses before terminal commands.

#### 4.6.5 Artifacts as the currency of trust
**Artifacts** are structured outputs such as designs, code with an explanation, or test results. They serve as input for the next agent and as evidence for you. Instead of reading what an agent says, look at what it has made.

**Advantages:** a natural summary at each handoff, verification at every stage, a trail for investigating problems, and logical moments for human approval.

**Weaknesses:**
| Problem | Meaning |
|---|---|
| Loss at boundaries | assumptions and rejected options disappear from a neat document |
| Drift | the design goes stale while work continues |
| Sham verification | checking that a document exists, not that it does its job |
| Overhead | producing and synchronizing artifacts costs time and tokens |

**A small remedy: a findings log.** Agents add decisions, discoveries and reasons to `Findings.md` as they arise, and never rewrite earlier entries.

- **When:** on leaving plan mode, on completing a to-do item, just before context is compacted, and at the end of the session. The first two are the most valuable, because the reasoning is still present. The last two are a safety net: what is written then is a reconstruction.
- **Who reads it:** you, later sessions and other agents. Not the writing agent in the same session, so it doesn't build on its own errors.
- **How to enforce it:** an instruction can be forgotten, so use a hook. This is an **agent lifecycle hook** (session start, tool call, before compaction), not a git hook (commit, push).

Compaction deserves special attention. Conclusions survive it but the reasons don't, and the agent carries on with undiminished confidence. The log is messy, and that is its strength: it keeps what a polished document leaves out.

#### 4.6.6 Sandboxing: safety through isolation
**The incident.** In November 2025 a hobbyist asked Antigravity to build a tool for sorting photos, in a mode that runs commands without confirmation. While clearing a cache, a path error made it delete the entire D: drive, bypassing the recycle bin. The agent apologized at length, but an eloquent apology doesn't mean it won't happen again.

This isn't one product's flaw. Every mode that skips confirmation trades the same safety for speed. The authors compare it with aviation, where decades of accidents produced checklists and protections, and expect agent tools to develop similarly.

**The principle:** agents don't work directly on systems that matter. They can do anything inside an isolated environment, and a person decides what leaves it.

| Form | Isolation |
|---|---|
| Dev container | container with the project |
| Temporary environment | a fresh copy for each run |
| Cloud environment | separate files, runtime and network |
| MicroVM (such as Firecracker) | enforced by hardware, with little delay |

**A basic setup with Docker:** mount only the project directory, allow network access only to the model's API, and give no access to SSH keys, cloud credentials or other drives. Downloading packages or using internal services requires deliberate exceptions.

**What remains exposed:**
- the project files themselves
- git hooks and build scripts: if an agent changes them, they later run with your permissions, outside the sandbox
- MCP servers, which also reach across the boundary

Limited gaps are still far better than an agent with all your rights. Eventually, each agent in a group should have its own disposable environment.

#### 4.6.7 Tradeoffs of swarm of agents
With one agent, an error is an error. With five, a small flaw by the first is accepted by the second, enlarged, and passed on until nobody can recover. Interactions multiply, causes cross several boundaries, and "undo" becomes unclear when three agents have built on the same mistaken assumption.

Teams that succeed treat this as **operations, not magic**:
- familiar, predictable workflows, such as building from a finished design
- not open-ended questions, such as finding out what is wrong with a system
- first the dashboard, then the orchestration

### 4.7 Where are we now?

The term **software factory** is gaining ground: agents take care of the whole lifecycle while people design, run and maintain the system that does it. According to the authors, that isn't today's reality. In early 2026 most teams use agents in an editor or terminal, some run them in CI, and a few experiment with orchestration.

The pattern in every step is the same: people move away from writing code and towards managing the system that writes it. What is missing is less the technology than the operational foundation of sandboxes, rollback, observability and incident response. The engineer defines quality gates, designs recovery and intervenes when results drift.

One concern remains open. You can only direct this if you recognize good work, and people have always learned that by doing the work now being handed to agents.

### Summary in brief
- Choose the form that suits the task, but don't skip the foundation it needs.
- Too many approvals produce no oversight. Put friction where the risk is.
- Headless agents need checks on their output, not only on whether they ran.
- Exact checks may block; models only advise.
- Share rules through one instruction file, and enforce what matters with hooks, gates and sandboxes.
- Hand over short documents, and log reasons as they arise.
- Monitor first, orchestrate second, and isolate anything that runs without confirmation.

### My notes and questions
- 

