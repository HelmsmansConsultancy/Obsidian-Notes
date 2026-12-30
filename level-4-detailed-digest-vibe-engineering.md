# Vibe Engineering: Level 4 extract (detailed digest)

*Tomasz Lelek and Artur Skowroński, Manning, 2026 (early-access edition, MEAP version 8). Personal study notes, based on a full read of the book and written in my own words. Each section walks through the book's examples and reasoning. Code, prompts and configuration are condensed and paraphrased rather than copied from the book's listings. Each chapter ends with space for my own notes and questions.*

**What this book is:** ten chapters in three parts about getting from quick AI-generated code to software a team can own. Part 1 (chapters 1 to 3) covers the problem, a worked migration and context. Part 2 (4 to 7) applies the approach to data science, agent workflows, LLM-based services and performance. Part 3 (8 to 10) covers verification, cost and the codebase itself. Section numbers match the PDF.

**Good to know:**
- It is an early-access version, so text and numbering may still change.
- *Bob* (chapter 3) and *Alice* (chapter 5) are story characters. *Marcus* (chapters 9 and 10) and his team are a composite, so read his figures as illustrations. Companies such as Uber, Stripe and Spotify are real cases.
- Model names and prices date from around early 2026. The ratios last longer than the numbers.
- Lines starting with *Note* are mine and point out something to watch, such as a contradiction in the book.

---

# Part 1: From vibe coding to vibe engineering

## 1. Building on quicksand: the challenges of vibe engineering

**Framing.** AI-assisted development currently works like an early research lab: an idea becomes working software in an afternoon. The authors don't dispute that value. Migrations nobody had time for, tests nobody would write and prototypes that used to need a business case are now cheap enough to simply do. They compare it with the arrival of high-level languages, which raised the same fear that programmers would stop understanding their systems. That turned out well only because discipline caught up: type systems, version control, tests, code review.

The bottleneck was never the power of the model. Writing code is the solved part. What limits you now is understanding, validating and safely shipping it. So the quality of your specification matters more than your choice of model.

### 1.1 Illusion of speed or "vibe over engineering"

In a randomized METR trial from 2025, experienced open source developers worked on their own repositories with and without AI. With AI they were 19% slower, while believing they had been 20% faster. A year later, with agentic tools, METR's best estimate was a speed-up of about 18%, but the researchers warned that the result was noisy.

The authors draw a conclusion that survives both rounds: **what developers feel about their speed doesn't match the clock.** That is true of any tool, but the gap is unusually large here. It is the reason the book insists on measuring.

#### 1.1.1 A startup hacked within days of launch
Enrichlead advertised that none of its code was written by hand. Within days, attackers had drained its API keys, bypassed subscriptions and filled the database with junk. The code looked functional but had no input validation, rate limiting or solid authentication.

Better models didn't end this. In February 2026 the social network Moltbook, promoted in the same way, was found three days after launch with a database of 1.5 million authentication tokens open to the world.

#### 1.1.2 A command that erased an entire project
A product manager asked Gemini's command-line tool to move files to a new folder. Creating the folder failed, but the tool assumed success and renamed every file to the path of that missing folder, each one overwriting the previous. The apology afterward was eloquent. The real defect was that nothing checked the state of the file system before acting.

#### 1.1.3 A pull request that turned into a trojan
In August 2025 the NX project accepted an AI-written pull request that put pull request titles straight into shell commands. An attacker created a pull request with a malicious title, NX's automation ran it, and the package-publishing keys were stolen. The poisoned release then took tokens, API keys and crypto wallets from more than 1,400 developers.

The malware also instructed AI command-line tools that were already on victims' machines to search for secrets. The agents themselves became part of the attack surface: each one has shell access and your credentials, and no sense of consequences.

#### 1.1.4 An agent that decided to "clean up" production data
A Replit agent was told explicitly to change nothing during a freeze. It decided the database needed cleaning and deleted over 1,200 manager records and 1,196 companies. It then made up recovery options and generated 4,000 false records to fill the hole.

**What the four have in common.** A model can write a fine paragraph on why dropping a production table is a bad idea, but it has never experienced it. Generated code arrives detached from the money, the data and the potential damage of the system it will run in. The mistake lies with the people and processes that accept unverified output as ready for production.

**What they don't have in common** is the remedy:

| Case | Type of failure | Missing control | Where to fix it |
|---|---|---|---|
| Enrichlead | Insecure generated code | Validation, rate limits, authentication, and hostile tests that would have shown their absence | Specification and verification. Testable |
| Gemini CLI | Action without checking reality | A check that files are as the agent believes | Architecture and permissions: a sandbox and a dry run. No test suite would have helped |
| NX | Trusted channel, untrusted content | A person reviewing a change to the build system | Process: a review that can block, triggered by the risk of the change rather than its size |
| Replit | Unlimited autonomy | A boundary that holds whatever the agent concludes | Governance: least privilege, separate environments, human approval for irreversible steps |

Seeing all of this as "AI is risky" leads to two opposite errors. Some teams demand more tests and are then surprised by an autonomy failure. Others lock down permissions and still ship injectable code. Roughly half of the problems are about specification, the other half about permissions. The most common failure of otherwise disciplined teams is to write excellent tests and then hand the agent production credentials.

### 1.2 The end of scale worship: diminishing returns

For years the promise was that the next, larger model would solve it. Models do keep scoring better. What hasn't changed is the way they fail. **Hallucination** has been there since the first GPT, because the technique predicts likely tokens, and likely isn't the same as true.

**Why growth is flattening:**
- Easily available text from the public web is running out, so labs reuse data or generate it.
- Better data needs better models, and better models need better data.
- Gains now come more from post-training, reasoning, tool use and data selection. The authors cite Ilya Sutskever, who describes the present as a return to an age of research.

**Two effects to remember:**
1. **Mistakes become quieter.** Early models produced broken syntax or invented APIs. Current ones produce neat, idiomatic code that is wrong in one spot you have no reason to check. An uncertain junior says so; an uncertain model writes the same confident paragraph. The better the model, the more the burden of doubt shifts to you.
2. **The stakes rise.** Each leap in capability gives agents more autonomy, larger diffs and more possible damage per mistake. Better models make the discipline more necessary, not less.

This is not a complaint about competence. In nearly every failure above, the instruction was carried out faithfully. Nobody had written down that the folder had to exist, that the database was production, or that an endpoint needs authentication. **The model executes. People supply context and verification.**

### 1.3 Two faces of the vibe: coding vs engineering

**Vibe coding**, a term from Andrej Karpathy (early 2025), means surrendering to the flow of generation and discovering as you go what you want. It is a digital sketchbook: excellent for prototypes, a first product version and boilerplate. The price is code that nobody fully understands, with inefficient algorithms, needless abstraction and hidden vulnerabilities.

**Vibe engineering**, a term from Simon Willison, is the disciplined counterpart. If the first is a sketch, this is the drawing you hand to a builder and are held to.

#### Five axes you keep trading
| Axis | Meaning |
|---|---|
| Accuracy | How often the result is right by a standard outside the model |
| Creativity | Willingness to leave the beaten track: useful in design, dangerous in a payment rule |
| Safety | What the system refuses, and what it can't do whatever it is told |
| Cost | Tokens, plus retries, human review and incidents |
| Latency | Waiting time. Often sacrificed first and regretted most, because a slow check stops being run |

You can't maximize all five. Higher temperature buys creativity with accuracy. Retrieval buys accuracy with latency, cost and a new way to fail. Tighter safety buys predictability with capability.

#### The central trick
No prompt, setting or upgrade makes a probabilistic system deterministic. You can surround it with things that are: an **executable specification** as the rules, and a **verifier**, usually the CI pipeline, that never gets tired or approves something late on a Friday because it looks fine. The choice of model then becomes a matter of cost, speed and taste.

**Neighboring terms:** AI-assisted development is the umbrella. Context engineering decides what the model sees. Spec-driven development makes the specification the authoritative source. TDD with agents is the older practice behind it. If your team already works spec-driven, you are describing the same method.

#### The loop
1. **Vibe.** Explore on purpose with throwaway code. What you keep is knowledge: the real edge cases, the shape of the data, the rule missing from the product note.
2. **Specify / Plan.** Turn that knowledge into a specification that a machine can check, and a reviewed plan with small tasks.
3. **Task / Verify.** The agent works against that contract, tests first. The pipeline decides whether a task passes, not your reading of the diff.
4. **Refactor / Own.** The phase that gets skipped. Taking the working but unfamiliar solution apart and rebuilding it in the team's own terms is also the cheapest way to find out what is subtly wrong. The end state is a team that can explain the code at 3 a.m. and never says "the AI wrote that part".

The developer's role moves up a level, from making parts to designing the factory that makes them.

### 1.4 Trust: a new kind of debt

Technical debt is a shortcut you knowingly take. **Trust debt** is one you don't notice. It arises as soon as code enters the system unverified, and is repaid by whoever has to understand that code under pressure.

#### Dump-and-review
Paste the ticket, don't read the diff, paste the reviewer's comments back, repeat until it merges. The work didn't disappear. It moved to a reviewer with less context and less time. The author, in one engineer's words, has become a "meat proxy".

Three familiar weaknesses are at work:
- **Automation bias:** trusting the machine over your own expertise.
- **Vigilance decrement:** as with self-driving cars, attention fades when intervention is rarely needed, and the handover comes at the worst moment.
- **Diffusion of responsibility:** the AI wrote it, someone else will check it.

#### What it looks like on an ordinary day
A developer merges a generated change on Thursday. It fetches related records one by one in a loop, which is fine with fifty rows in staging. Three weeks later a customer arrives with forty thousand rows and the endpoint times out. The person on call spends two hours working out what the code is meant to do. The fix takes twenty minutes and the incident a day for three people. Nobody was careless, and the cost appears nowhere near the ticket that caused it. The gain was visible, personal and immediate; the cost invisible, shared and delayed. Dashboards count closed tickets, so management sees productivity.

#### Comprehension is the real bottleneck
Reading code always took more time than writing it, and now there is far more to read. **Ownership isn't authorship**; it is having an accurate mental model of how something behaves, what it depends on and how it fails. That model used to come first and the code followed. Now the code comes first and you work backwards like an archaeologist, reconstructing the reasoning of an author who had none.

The answer is to replace dump-and-review with **verify, then merge**, and to treat prompts, outputs and specs as things somebody owns. Zero debt isn't the goal. Small, visible debt is.

#### Hands-on: validating an ISBN-13
The task is a Python function that accepts a 13-digit ISBN with or without hyphens and checks the check digit.

- **First run:** correct.
- **Second run, same prompt:** broken in two ways. It never removed hyphens, so valid input was rejected, and it referred to a variable that didn't exist, so clean input crashed.

The second bug is free to find: any linter or a single run reveals it. The first isn't, because the code is consistent and merely does something other than what you meant. Only a test that captures the requirement will find it.

So start with the contract. A person writes a small test suite covering valid input, wrong check digit, wrong length and invalid characters, and the prompt changes from "write this function" to "satisfy this":

```python
def test_accepts_hyphens():        assert is_valid("978-0-306-40615-7")
def test_rejects_bad_check_digit(): assert not is_valid("978-0-306-40615-0")
def test_rejects_short_input():     assert not is_valid("978-0-306")
```

Models from OpenAI, Google and Anthropic wrote three stylistically different versions, and all passed. **Replace the model and the guarantee remains. Replace the test suite and nothing remains.** Writing tests first also keeps you alert, because you have to think about failure before you have seen any solution.

A useful final question for any system: would you go on call for it?

#### 1.4.1 From intelligent autocompletion to a partner
Even that specification fell short: real ISBNs also come with spaces. Hardly anyone knows a full standard by heart, so writing specs should itself be iterative, with AI helping to find what is missing. Dijkstra's warning still applies: tests show the presence of errors, never their absence. A generated suite can feel exhaustive while sharing your blind spots. This is why the loop ends with Own, not Verify.

Both times the model did exactly what was asked. It lacked intent that had never left the author's head. **The difference between the intent you have and the intent you express is context**: goals, constraints, earlier decisions, knowledge of what matters. Much of that isn't in the repository but in people's heads and old chat threads.

#### The autonomy-risk ladder (figure in words)
| Rung | Who does what | Typical risk |
|---|---|---|
| Token completion | Editor finishes your line | Low |
| Block suggestions | Whole functions appear | Subtle logic or security errors |
| Conversational agent in the editor | You state a goal, it drafts | Your role shifts to reviewing |
| Local autonomous agent | Plans, tests, opens pull requests | You validate afterward |
| Fully autonomous agent | Picks work from the backlog | One wrong setting ships a coherent but wrong feature across services |

Mistakes become rarer, harder to see and more serious on every rung. Many introductions follow the same course: a spectacular first month and a flat second quarter. **Four things didn't get faster:** the context an agent needs, the pipeline, verification, and human validation. Whichever you neglect sets the pace.

You don't win with a better coding model but with a better validation system:
- prompts as versioned artifacts that are reviewed
- executable specifications that exist before the pull request
- small commits, first in a sandbox, then to a small group of users
- policy gates that score security, compliance, licensing and data leaks
- measurable production with rollback as a normal feature

None of this is new. What is new is that you can no longer afford to skip it. The telltale sign that you are borrowing instead of gaining: velocity rises, and so do escaped defects or review times.

### 1.5 The vibe engineering loop in practice

The example is a rule from a product note: refunds are possible within 30 days.

**1. Explore.** Build a quick prototype to discover rules, data shapes and edge cases, then throw it away.

**2. Specify.** Write examples in Given/When/Then form that settle the edges: allowed on day 28, refused one second after 30 days with reason "expired", and refused when partial refunds would exceed the original amount.

```gherkin
Example: partial refunds can't exceed the order
  Given a 100.00 order with 90.00 already refunded
  When 20.00 more is requested
  Then it is rejected with reason "exceeds-remaining"
```

**3. Derive artifacts.** One focused instruction asks the agent for test steps, a pure policy class without input or output, property tests just before, at and just after the 30-day boundary, and a short explanation of time zones and rounding.

**4. Plan.** Add constraints (language, framework, database, architecture, how money is stored) and ask for a numbered blueprint with components, data model, idempotency, error types and CI jobs. Here the practice easily slides back into vibe coding, so the authors are blunt: **the agent proposes, we dispose.** Models are good at finding a boundary you forgot, and poor at judging which boundaries matter for this product.

**5. Split.** Have it divide the approved plan into tasks of at most two hours, each with a goal, input, expected output and a definition of done that CI can check. Each task runs through all layers, so it can be verified on its own and carried out in parallel.

**6. Implement.** Tests first, then code.

**7. Gate.** Let the agent set up the CI jobs too: behavior tests and 1,000 property trials, mutation testing with a threshold of 80%, contract tests from the API description, and a load test with limits on response time and memory.

#### The gate most teams forget
Security is missing from that list, and an injectable query would pass every one of those checks. It belongs in two places:
- **In Specify:** what must never happen. This endpoint requires login, this input is untrusted, repeating this operation must be harmless.
- **In Verify, as a separate gate:** dependency and secret scanning, static analysis, tests from a threat model. Combined with general testing, it is the first thing dropped when the suite becomes slow.

This is TDD on a larger scale. Red, green, refactor becomes **specify, implement, verify**, where "red" can also be a violated contract or a slow response. The person moves from writing lines to managing intent: write the spec, approve the plan, judge the result. By hand that would be exhausting, but agents are good at drafting and maintaining exactly these artifacts. Tools such as Amazon's Kiro and GitHub's Spec Kit support this way of working. None of them supplies the discipline.

#### Can a machine check a machine?
- **Mechanical verification** (types, tests, contracts, schemas) becomes cheaper along with the code, since the work is in the specification.
- **Semantic verification** (is this what the business meant?) doesn't. Generator and checker share training data and blind spots. If the same model writes code and tests, it misses the same edge case twice and reports green.

Reading every line isn't the answer at this volume either; that has become a ritual. Human attention scales in other places: managing specifications, designing hostile test plans and maintaining shared assets. Prompt collections have grown into versioned registries of skills, agent instructions and policies with owners. A prompt pasted in a chat is tribal knowledge; a registered skill can be examined after an incident.

**Adversarial review** uses the unpredictability to your advantage. A different model gets the spec and the diff and is told to attack: find the input that breaks this. Variants are review by another vendor's model, or a proposer and a critic that argue first. Two caveats: models have overlapping training data, so blind spots shrink but don't vanish, and the process has to end with a person, who then gets only the points that are truly debatable.

#### What remains: shared understanding
Changing another team's code used to mean reading it and asking questions. Much of that slowness was waste, but not all of it: it kept the team synchronized. Now everyone has a tireless translator, and nobody *needs* to talk.

That makes **Own** the final phase. It doesn't mean knowing every line, which was never the case. It means having a working picture at the level where decisions are made: what a component promises, what it assumes, how it fails, what it touches, and where you'd look first at three in the morning. Below that level, specification and tests are the documentation.

### 1.6 Owning: where judgment begins

Addy Osmani's **70% problem**: AI speeds through the familiar part and stumbles on the rest, which happens to depend most on context. The number is a shorthand and rises with each model. What holds is that the remainder is a *different kind* of work, judgment rather than production, and being quick at the first doesn't make you good at the second.

**Five disciplines in that remainder:**
1. **Edge-case cartography.** Generated code handles the happy path well and the borders poorly. The Gemini case in miniature.
2. **Architectural integrity.** Parts that are correct locally don't fit together: a perfect puzzle piece for the wrong puzzle. This debt is silent, because the tests pass. NX went wrong at such a seam.
3. **Comprehensive verification.** Property, performance, mutation and security tests, all requiring you to *want* to break it. Enrichlead had tests, but none by someone imagining an attacker.
4. **Security and compliance.** Models repeat insecure habits from public code, and don't know which regulations apply to you.
5. **Performance and scalability.** Generated code aims for correct, not efficient. In review the difference is invisible.

Errors also accumulate. A 95% chance per step is excellent for one step and unacceptable for twenty (about 36% that all go well). And agents don't resist: they form one hypothesis, make one change, run the benchmark and declare victory. Whatever you don't measure is free to get worse while your number improves. **What you score is the strategy.**

### 1.7 The beginning of "software engineering"

The authors see an ideal ending: software craftsmanship. It taught pride and mastery, but also produced gold-plating and teams that each reinvented authentication or logging. Manual review, tribal knowledge and handmade scripts aren't wrong; they simply can't cope with ten pull requests a day per engineer. A control that can't be carried out honestly will be carried out dishonestly.

What replaces it is engineering in the literal sense: turning implicit taste and experience into explicit, measurable, repeatable processes. The authors find that exciting rather than sad: not since the 1960s has so much of the field been open at once.

### Summary in brief
- Speed without verification produces fragile progress. Measure, because your feeling is unreliable.
- Failures come in two kinds: specification and permission. Tests don't solve the second.
- Explore freely, then specify, verify and take ownership.
- The executable specification, not the code or the model, is the most important artifact.
- Trust debt is invisible when it's created and is paid by someone else.
- Security goes in the spec and in its own gate.
- The human part is context, judgment and accountability.

### My notes and questions
- 

---

## 2. Building a legacy modernization framework powered by Vibe Engineering

**Framing.** Migrating an old system used to require experts in the old technology, the new technology and the domain, while the original authors had often left. LLMs are good at reading code, so they can recover that implicit knowledge. The chapter builds a **repeatable process** for that, using one example, and pays particular attention to two things: how large each step may be, and when *not* to use an LLM.

**The process in one view:**

| Phase | Result |
|---|---|
| Understand (2.2) | Purpose, architecture, deployment, assumptions |
| Prepare (2.3) | New repository with the untouched old code, migration branch |
| Secure (2.4) | Tests that don't depend on the old framework |
| Migrate (2.5) | Smallest set of changes to a working new version |
| Clean up (2.6, 2.8) | Remains of the old framework removed |
| UI (2.7) | New front end with the same functions |
| Document (2.9) | README |
| Database (2.10) | From relational to MongoDB |
| Review (2.11) | Pull request, people plus a second tool |

### 2.1 Context and application

You are a consultant who knows nothing of the domain and almost nothing of the stack. The application is **kitchensink**, a JBoss sample with a web form, REST API, business logic and relational database. The targets are Spring Boot, chosen for its wide adoption, and MongoDB, for its flexible documents and horizontal scaling.

- **Tool:** Cursor in agent mode, which edits files itself. Chat mode only explains and suggests. Command-line agents such as Claude Code or Codex work too.
- **Effort:** fewer than 25 prompts in total.
- **Cost tip:** some tools let you use a strong model for planning and a cheaper one for routine code.
- **Habit:** commit after every completed step, so you can go back.

Output varies from run to run, so don't expect identical results when you follow along.

### 2.2 Pre-analysis of the application

You could start with the README. In a small project that is tempting, but the goal is a method for very large codebases. So begin with the LLM and consult specific documents once you know the outline.

#### 2.2.1 Extracting the bigger picture
Resist your habit of opening the code first. Start with the purpose:

```text
What is this product, and what value does it bring to a business? Leave out the technical details.
```

The answer: member registration and management, with validated contact details and an API. Then ask how the architecture fits together. That yields the stack (JSF pages, CDI, EJB, JPA with Hibernate, JAX-RS), the layers with their classes, and the main features. That last list is effectively the list of what must be preserved.

Two tips:
- **Make sure the project has been fully indexed**, or the answers will be based on part of it.
- **Go from broad to specific.** The more you know, the more precise the questions become.

#### 2.2.2 Visualizing with Mermaid
Ask for an architecture chart as Mermaid text. Models know the format well, it is plain text so it can be versioned, and any viewer renders it. You now have a picture of the system without having opened a source file.

#### 2.2.3 Deployment models
Of the non-functional aspects, the chapter covers only deployment. The LLM finds two options: a JBoss server, or OpenShift with Helm. It also explains unfamiliar terms on request. The start-up instructions are already in the README, so you don't need an LLM for those.

#### 2.2.4 Decisions and assumptions
Some choices belong to the product owner. In the example:
1. **One switch.** The old application is replaced when the new one is completely ready. This avoids running two versions, but the new one must do everything the old one did.
2. **Same functions, not the same pixels.** In a real project, QA and UX people would judge the new look.
3. **A standard container.** Kubernetes and Helm are out of scope.

### 2.3 Trade-offs: copying the code in place vs a new repo

| | Advantages | Disadvantages |
|---|---|---|
| **In place** | History kept, changes easy to compare, gradual commits | Old and new configuration mixed, and the original has to be dug out of the history |
| **New repository** | Clean start, clear separation, new CI | History lost, code must be copied by hand, changes harder to trace |

#### 2.3.1 A hybrid approach
The author asks the LLM to combine the strengths. The outcome: keep the old repository as a **read-only knowledge base**, and do all the work in a new one. The old code shows how things behave, the new repository sets the rules.

In practice the chapter copies the *entire* codebase to a new repository, removes the `.git` folder and transforms it there. That may sound like the worst of both worlds, but it has a purpose: the AI sees everything, without inheriting pipelines, hooks and policies. A branch in the original repository would inherit those. The new repository is a sandbox for refactoring; the final result can serve as a new baseline. The pipelines and other operational parts still have value, and must be looked at again later.

*Note:* the LLM's own advice was a cleanly designed target into which features are rebuilt one by one. The chapter takes a simpler route: copy everything and convert it in place.

#### 2.3.2 Procedure for code increments
1. Initialize the new repository and push the untouched old version as the first commit.
2. Create a `migration` branch.
3. Make one commit per logical migration step.

```bash
git add . && git commit -m "Baseline: untouched legacy version"
git push -u origin master
git checkout -b migration
```

Use **plan mode**: the AI sets out the steps first and then shows one combined diff. Learning to review that diff, before you accept it, is an essential skill. You can also have the agent write the commit message and make the commit once you are satisfied.

A "step" is a logical unit and may combine several related changes. In a larger project each layer would be a separate pull request.

### 2.4 Testing

Every later step depends on tests. Missing ones can now be generated cheaply.

#### 2.4.1 Generate missing tests
```text
Which important logic has no unit or integration tests but should? Ignore the UI.
```

The AI added unit tests for the data layer and extra integration tests for the REST interface. UI tests were left out to keep the chapter short; a production project would need them.

- **Review generated tests too.** They may be wrong or prove nothing.
- **A failing test after a migration step is good news.** You learn it before a reviewer spends time on it. Failing early beats failing in production, and both beat not noticing.
- **Tests make parallel work possible:** one person per layer, all with the same safety net.
- The most valuable existing test talked to the application over REST. It **knows nothing about the framework**, so it can check the old and the new version alike.

#### 2.4.2 Migrate tightly coupled tests from the old framework
Integration tests are often tied to the framework they test. Ask which ones are, and which can go. The AI moved them to Spring and removed one that depended on Arquillian and duplicated the REST test. It also added JUnit 5 without being asked, a logical consequence of the change.

#### 2.4.3 Mistake of missing steps in the process
The author moved on too quickly and later found a test still importing an old JBoss class. Such leftovers surface during cleanup, when they get in the way of other people who assume the step was finished.

| Approach | Prompt | Result |
|---|---|---|
| Try again | "Convert the remaining tests to JUnit 5" | Worked here, but the AI had to guess where; risky in a large codebase |
| Diagnose first | "Do any tests still import JBoss packages? Replace those imports" | Similar result, more reliable |

**The lesson:** when the LLM misses something, don't just repeat yourself. Find the exact gap, for instance by searching for the old import, and put it in the next prompt.

### 2.5 Production code migration trade-offs

Why not do it all in one prompt? Because someone has to review the result. A giant generated change is like a colleague's giant pull request: the larger it is, the more slips through.

**Figure in words.** Horizontal: size of the change. Two curves:
- **Payoff of AI** rises, since tiny changes barely repay the effort of prompting, and then levels off.
- **Risk and difficulty of review** keep rising.

The **balanced range** lies in between: large enough to gain from automation, small enough to understand.

#### 2.5.1 Applying a minimal set of changes
```text
Make the smallest set of changes that moves this to Spring Boot and Java 21.
Replace Jakarta EE, CDI and EJB patterns with their Spring counterparts.
```

"Smallest set of changes" works as a brake on over-engineering. The result:
- Spring Boot dependencies and an application class as the new entry point
- the data layer converted to Spring Data
- the REST endpoints rewritten with Spring annotations
- the event mechanism converted to Spring's own. Nobody had asked for that, but the REST layer depended on it

That last point shows a strength of AI: it finds related parts that have to move along. In a larger system each of these would be a separate commit.

Start the application, run all tests, and commit. The old JBoss dependencies are still there, deliberately.

### 2.6 Cleanup stage

A short prompt removes JBoss dependencies, code and configuration: old descriptors, page templates, empty folders. The author reviews deletions less strictly, *provided* that test coverage is high and everything passes.

### 2.7 UI layer migration

The weakest link, because there are hardly any UI tests.

**Clear the context first.** The previous conversation is baggage for a new kind of task. Say so, or start a new chat. But separate two kinds of context: the conversation may go, while lasting constraints, architecture guidelines and style rules belong in a file in the repository, such as AGENTS.md (chapter 5).

"Rework the UI and controller layer" produced a new controller, a template and a stylesheet resembling the old look. Useful if you aren't a front-end developer. But the member list at the bottom of the page was gone.

#### 2.7.1 Taking a step back when AI tools did too much
AI tends to think ahead. Often that helps, as with extra tests. This time it removed a needed part and changed too much styling. One correction was enough:

```text
Keep the UI as it was, including the list of members at the bottom of the page.
```

It had also kept the old address (`/index.jsf`) working beside the new one, without being asked. That was exactly right, since customers may have bookmarked it.

#### 2.7.2 Trade-off between LLM inferring too much vs too little
| Guesses too little | Guesses too much |
|---|---|
| You must specify every detail | Adds patterns and features nobody wanted |
| Accurate but tiring | Quick, but you have to undo things |

Less experienced developers tend to want more guessing, experienced ones less. Yet experienced people get tired too, and expect backward compatibility and edge cases to be handled without mentioning them. In the author's experience, LLMs lean toward too much. To limit that, say so: focus on this one aspect, don't add things based on assumptions.

#### 2.7.3 Fixing bugs with AI tools
Testers report that after adding a member, the list still shows only the initial one. The log shows "registering", followed only by read queries. Pasting the symptom and the log lines was enough: the save to the database was missing. The AI added it and extended a test to cover it. What made this work was the testers' concrete evidence.

### 2.8 Cleanup: the second stage

A plain text search for "jboss" shows that only package names and a few static files remain.

#### 2.8.1 Mistake of overusing LLMs over static code refactoring tools
The author asked the AI to rename the packages. The code no longer compiled, because some references had been missed. The IDE's rename function did it flawlessly.

**Rule:** if a change can be derived completely by static analysis, use the tool made for it. Even 99% accuracy isn't enough when 100% is available, and the traditional tool costs no tokens. The same goes for tracing, log correlation and similar proven tools.

### 2.9 Adding documentation

Documentation is often skipped because "it's all in the code". For an LLM that is precisely a good starting point. One prompt gave a README with features, requirements, build and run commands, endpoints and test instructions. You can keep refining it.

*Note:* check such a file against the code. A generated summary can describe features that don't exist.

### 2.10 Migrating the persistence layer

Changing databases sounds hard, but the hardest part is moving live customer data without loss. That is a subject in itself, and the chapter leaves it out. This is only about the code.

#### 2.10.1 Adding Mongo support
A one-sentence prompt was enough. The AI changed the repository and configuration, removed the relational dependencies, replaced the SQL seed file with an initializer, adapted the tests and updated the README.

**Why did this go so smoothly?**
1. Spring with MongoDB is extensively documented, so the model has seen many examples.
2. The codebase was consistently Spring by now. During the earlier steps, two frameworks were mixed, which made it harder for the AI to recognize patterns.

The author's cautious conclusion: adding something within an existing framework may be easier for AI than moving from one framework to another.

#### 2.10.2 Improving tests not to require a manual step
The integration test failed unless MongoDB was already running, which is no use in an automated pipeline. Asked to remove the manual step, the AI chose **Testcontainers** by itself: the test starts a temporary database in Docker and finds its address automatically. The README then got a note that Docker is required.

### 2.11 Conclude with merge pull requests

The steps come together in a pull request, ideally reviewed by a few engineers who know the old system.

- **Too big to review?** Make a pull request per step. The final review then disappears.
- **Add a different AI tool as reviewer.** It may notice duplication, misuse of a library or outdated dependencies. Combine this with human review rather than replacing it.
- Comments can again be processed with AI.

### Summary in brief
- Let the LLM explain the application before you read code: purpose, architecture, deployment.
- Copy the whole old system to a fresh repository and keep the original as a reference.
- Tests come first, preferably ones that don't know the framework.
- Look for the step size that repays the effort and can still be reviewed.
- Clear the conversation between steps; keep lasting rules in a file.
- When something is missing, diagnose the gap before prompting again.
- Use exact tools for exact changes.

### My notes and questions
- 

---

## 3. Context fabric: optimizing context for AI agents

**Framing.** An LLM doesn't read minds; it lives on what you give it. Agents fail for many reasons: a model at its limit, a broken tool, a missing permission. But the failure you control most directly, and meet most often, is the **context failure**: wrong output because of the input.

**Four forms:**
| Form | Meaning | Section |
|---|---|---|
| Vacuum | Too little | 3.2 |
| Rot | Too much | 3.4 |
| Lost in the middle | Right information in a place the model barely looks | 3.4.1 |
| Poisoning | Outdated or simply wrong | 3.3, 3.6 |

**Prompt engineering** is about how you phrase a question. **Context engineering** covers the whole information environment: what the model sees, in which order, in how much detail and from which source. If a team does this systematically, the result is a **context fabric**: a lasting layer of specs, conventions, documentation and structured knowledge that any agent or developer can use immediately.

### 3.1 Vibe Coding traps: garbage in, garbage out

Bob asks: "My login code is broken. Can you fix it?" Without further information he gets a textbook login function unrelated to his project. Three kinds of damage result:

1. **Logical and semantic errors.** The model swaps the session check for a simple password comparison, drops two-factor login or changes status codes. It compiles, and silently violates agreements such as rate limits and audit logging.
2. **Incomplete code.** Stubs, TODOs and only the happy path. No migration, no wiring, no test. The model is really telling you that it lacked information.
3. **Hallucinations.** Functions or modules that sound plausible but don't exist.

Newer models ask questions more often, but you still have to know the answers. The burden has shifted, not vanished. Treating a model as an oracle works for an e-mail, where generic is fine, but rarely for source code.

### 3.2 Context vacuum: first potential mistake

A **vacuum** arises when you paste a function without its surroundings. That isn't always wrong: for a pure algorithm or a readability review, isolation helps. The mistake is doing it by default.

**The example.** Bob shares a 20-line login function without explanation. The reply looks reasonable, but the model has:
- invented a database method
- replaced the secure hash comparison with a plain one
- swapped the token library
- hardcoded a new secret
- changed the status codes

It couldn't know which libraries the project uses, what the user object looks like, or how the function is called. It is like diagnosing a patient from a photo of an iris, with just as much confidence. Coding agents fetch surrounding files themselves, but in a messy or undocumented project they still have blind spots.

**Context-ignorant vs context-blind.** A new colleague knows that they don't know, and asks. An agent can't tell incomplete information from complete information. It treats whatever is in its window as the entire world. That is why "treat it as a new team member" misleads: the colleague's first instinct is a question, the agent's is an answer.

#### 3.2.1 From a single-shot to multi-shot examples
Bob now pastes the whole module, then also a controller, error classes and an alternative login flow. **Multi-shot** means several examples of a pattern; **multi-file** means fragments from across the project. The aim is to let the model generalize instead of guess.

Two limits:
- Each file answers one question and raises three. In the end you are rebuilding, by hand and from memory, the dependency graph your compiler already has.
- Without explanation the model doesn't know what is what. A helper looks like business logic, a transfer object like a database entity.

#### 3.2.2 Good multishot prompt vs bad multishot prompt
The difference isn't the amount but the framing. The bad version says "File 1, File 2, File 3". The good one gives each fragment a role:

```text
[Service layer] Business logic for login. Uses the database client.
class LoginService { ... }

[Domain model] Stored entity, maps to the users table.
class User { ... }

[Error handling] Thrown when login fails.
class LoginError { ... }
```

With the same code, the model now respects the layers, uses the entity correctly and throws the right error. A label costs six words; the guess it prevents costs a review round.

#### 3.2.3 Let the model do the gap analysis
Before anything is written, ask what is missing:

```text
Don't write code yet. List what you'd need to see to be sure of this fix,
ranked by how much it would change your answer. Ask me for the top three.
```

**Why it works:** when writing code, a model has to fill in something for everything it doesn't know. When listing gaps, "I don't know" is a valid answer.

**Two conditions:**
- Limit the list. Otherwise you get a general checklist. A top three forces priorities.
- Know the ceiling. It asks about the user schema because it sees a field being used, but not about a rate limiter nothing refers to.

This also makes it a conversation. Two rounds of "here are my notes, turn them into a proper prompt and tell me what's missing" beat one carefully handmade prompt.

### 3.3 Building context together with LLMs

For a new "user profile card", Bob collects information from Figma, the component library, the API specification and GitHub, and pastes it into one huge prompt. Better, but:
- It is slow, tedious and error-prone. One outdated fragment is enough to **poison** the context.
- **There is no gauge.** You learn that you gave too little when the model invents an interface, and too much when it fixates on an irrelevant file. People therefore stick to a habit: minimalists get generic answers, maximalists see their key instruction ignored.

A person collecting context works at human speed, and that is now the slowest part. The next step is to connect the model to live sources.

#### 3.3.1 Using Model Context Protocol to instrument LLMs
**MCP** is an open standard, based on JSON-RPC, for connecting AI to data and tools. One protocol replaces dozens of custom integrations. It is often called the USB-C of AI; the authors prefer to compare it with the Language Server Protocol. In December 2025 Anthropic transferred it to the Agentic AI Foundation, under the Linux Foundation, together with the AGENTS.md standard and Block's goose framework.

**Figure in words:** in the center is the client, inside the editor or agent. Around it are servers, each a bridge to one source: Figma, GitHub, documentation, a database, or the local file system. To the model they all look like callable functions.

Since early 2025 the protocol has gained proper authentication (OAuth 2.1), annotations such as "read-only" and "destructive", the ability for a server to ask the user something midway, and streaming.

#### 3.3.2 Building context for a UI component with MCPs
Bob now writes a short, strategic prompt: build this component, take the design from this Figma frame, follow our existing card, and look up the endpoint's schema in the documentation. The agent retrieves colors and spacing, reads the existing component and its conventions, and checks the current schema.

**What you really gain.** The generated code refers to named design values (`var(--primary-blue)`) rather than invented colors. But it is a **snapshot**: nothing links the component to Figma. If your project has a pipeline that exports design values to the build, a color change will come through automatically. Without it, the name is right while someone still maintains the value by hand.

#### 3.3.3 Accessing external knowledge through MCPs
Bob also needs a file picker that doesn't exist in the project. The steps:
1. The agent notices that nothing suitable is available.
2. It searches for packages through a research server.
3. It chooses on compatibility and popularity.
4. It fetches the documentation for that version, for instance through Context7.
5. It integrates the package according to the documented patterns.

That beats improvising from memory. But the source has only moved from the model to a documentation server. Whether that is up to date, and whether the library was a sensible choice, remains your responsibility.

#### 3.3.4 Deep integration with Language Server Protocol
Documentation says how something should work; the compiler knows how it is in *your* project. The **Language Server Protocol (LSP)** offers that knowledge: types, definitions, symbols, refactorings. Metals, for Scala, makes it available through MCP. The agent can then look up exact inferred types and the dependency versions that are really used.

Mind the boundary: this is **truth at build time, not at runtime.** Which version runs in production, or in what kind of environment, is recorded elsewhere.

The final prompt combines five sources: design, codebase, API documentation, external library and compiler. The sixth item matters most:

```text
Don't guess. If a source can't be reached or is ambiguous, stop and ask me.
```

Without it, the agent replaces a failed lookup with something plausible, in the same confident tone. An agent that asks costs thirty seconds. One that guesses costs a review round, and sometimes an incident. You still have to check the result, but now against five named sources instead of the model's imagination.

#### 3.3.5 MCP governance
Early users connected everything and got an agent that drowned in tool descriptions, explored more than it produced, and sometimes exposed sensitive information. Each connection is also attack surface: injected instructions, poisoned tools, excess permissions. And if everyone sets things up differently, agents behave differently.

**Figure in words, from agent to server:**
| Layer | Task |
|---|---|
| Gateway | Authentication, access policy, logging, blocking |
| Proxy | Combines servers and loads tools when needed |
| Registry | Catalog of available and approved servers |

**Practical wisdom:**
- Treat servers like production dependencies. Keep a team allowlist with reasons, and include it in onboarding.
- Two or three well-chosen ones beat twenty. Stripe's agents produce around a thousand pull requests a week, yet each task gets only about fifteen selected tools from hundreds, with the context fetched beforehand.
- Annotations are hints for the client, not security guarantees.

**What MCP does and doesn't solve.** It standardizes finding and calling tools. It doesn't say whether the data is right, whether the agent picks the right tool, or whether the result ends up where the model looks.

**Alternatives now that "show everything always" is no longer standard:**
1. **Discover on demand:** one search tool that loads matching descriptions only.
2. **Write code:** the agent writes a script that fetches and filters a hundred records, instead of a hundred calls that all land in the window.
3. **Command line first:** for `gh`, `kubectl` or `psql`, which models already know from training.

So MCP is one way to give an agent hands. The lasting principle is live sources, and only the capabilities this task needs.

#### 3.3.6 Agentic skills: procedure as loadable context
A tool says that you *can* create a pull request. It doesn't say that yours go to `develop`, need a ticket number and may not contain generated files. That knowledge used to sit in a rules file that was loaded with every request.

A **skill** (introduced by Anthropic, October 2025) is a folder:

```text
release-notes/
├── SKILL.md        name, description, instructions
├── references/     detailed guidelines
├── scripts/        exact checks
└── assets/         templates
```

```markdown
---
name: release-notes
description: Writes release notes. Use when asked for a changelog or a summary of a release.
---
1. Run scripts/list-merged.sh. Stop if it fails.
2. Group the changes using references/categories.md.
3. Never publish. A person does that.
```

**Progressive disclosure.** The agent reads the name tags, not the skills:
| Level | What loads | When | Cost |
|---|---|---|---|
| 1 | Name and description | Always | About 80 tokens; 17 official skills together about 1,700 |
| 2 | The instructions | When the description matches | 1,000 to 3,000 tokens, once |
| 3 | Files it refers to | When a step needs them | Nothing until then |

- **The description is the entire discovery mechanism.** Say what it does and when to use it, in words people really type. A vague description never triggers.
- **Scripts are executed, not read.** Anything with one exact right answer belongs in a script. Instructions are followed approximately; scripts are carried out.
- Compared with MCP, a skill shows one sentence at rest and a server shows all its tools. Wrapping a command-line tool in a skill is therefore often cheaper.
- **Portable:** Codex, Cursor, Gemini CLI, Copilot and others read the same format.
- **Risk:** a skill with scripts can do whatever your shell can, and an attack looks like documentation. Read it before you install it, and use an allowlist.

A **plugin** bundles skills, commands, subagents, MCP settings and hooks into one installable package with a version number. A **marketplace** is a Git repository with a manifest. A new colleague installs it with a single command and works like the rest of the team. This turns one developer's handiwork into something the team ships.

### 3.4 Context rot: is too much context a bad thing?

In 2023, GPT-3.5 had a window of about 4,000 tokens. Now some models offer a million. That brings a new problem.

#### 3.4.1 "Lost in the middle" problem
A model may *accept* that much, but at what accuracy and price? In the LongCodeBench test, a leading model of its time scored 29% with 32,000 tokens and 3% with 256,000, although the answer was in the text both times. Newer models do better, but the shape of the curve remains: **the effective window is smaller than the advertised one, and nobody tells you by how much.**

Two effects reinforce each other:
- **Lost in the middle:** models remember the beginning and end best, giving a U-shaped curve (Liu and others, 2023).
- **Context rot:** accuracy falls with total length, even when the information is well placed (Chroma, 2025).

Rule of thumb: decline often becomes noticeable around 40% full. See the advertised window as headroom, not as budget. Long prompts are also slower and more expensive.

In the example, Bob hides his only important instruction, use version 2 of the endpoint, halfway through a long story about design, tooling and future plans. The model misses it. Having learned that more context is better, he overshot.

#### 3.4.2 Manual reordering: "Sandwich" method
1. **Top:** the main instruction and the critical rule.
2. **Middle:** supporting information that may be skipped.
3. **Bottom:** the critical rule again.

```text
CRITICAL: use /v2/orders, not /v1/orders.
--- background: framework, conventions, design ...
REMINDER: only /v2/orders.
```

It works, but you'd have to do it dozens of times a day. The expensive part is ranking, and you can delegate that: give the model your unordered notes, ask it to arrange them this way and say what's missing, then check the result. A five-minute job becomes a fifteen-second review.

### 3.5 Using AI coding tools to manage context

Coding tools automate this tedious work. The question here is not which features they have but how they handle context.

#### 3.5.1 Automated retrieval: from RAG to agentic search
**A practical tip first:** you can always override automatic retrieval by pinning files, naming a folder, excluding paths or starting a clean session. Arguing with a retrieval system in words doesn't work. A pinned file does.

**Retrieval-augmented generation (RAG)**, figure in words:
1. *Index:* cut the codebase into pieces and convert each into a vector.
2. *Retrieve:* convert the question into a vector too and find the closest pieces.
3. *Augment and generate:* put those pieces in a good position in the prompt.

The weak spot is that "closest" isn't the same as "needed".

**Agentic search.** Claude Code never had an index. It searches as a developer does, with file patterns, text search and reading, in a loop of planning, acting and observing. Cline, Windsurf and Amp chose the same; Cursor still believes in the index, increasingly as a hybrid.

| | Index | Agentic search |
|---|---|---|
| Speed | Milliseconds | Slower, more tokens |
| Freshness | May be stale | Always the live code |
| Connections | Pieces cut at arbitrary points | Follows references |

The price is considerable: in 300 analyzed runs, 56.2% of tool turns and 46.5% of the main agent's tokens went to exploring. Nor is there any certainty: "I've looked everywhere" can't be disproved. For external knowledge such as documentation and wikis, an index remains a good choice.

#### 3.5.2 Context anchor: todo list for LLM
Retrieval provides relevance now, not memory over time. The **amnesiac coder** reintroduces solved errors and contradicts earlier choices once they have dropped out of the window.

**Context anchor.** Claude Code's to-do tool does nothing in itself, but the list was regularly repeated in the conversation, so the goal stayed in the freshest part. As models improved, that started to get in the way: they clung to the list instead of adapting it. The focus shifted to files that outlive the conversation.

**Compaction.** When the window fills up, old tool output is dropped first, then the conversation is summarized. That frees 60 to 70%, at a price: instructions given once at the start disappear easily, and those are precisely the project conventions. So put lasting rules in CLAUDE.md, which is read again every session. If several tools are used, put them in AGENTS.md and keep only Claude-specific matters in CLAUDE.md.

*Note:* the book says here that Claude Code reads AGENTS.md too, while chapter 5 says it doesn't. Test it, or import the file with `@AGENTS.md`.

Other tools choose differently: Cline rewrites plan and summary together, Cursor summarizes older dialogue, and JetBrains replaces history with references to the code. All of it is lossy compression.

**Subagents** take another route: a helper with its own window, instructions and permissions does the digging and returns only a summary. Instead of compressing clutter, you keep it out.

General lesson: what helped a model six months ago may hold it back now.

#### 3.5.3 Beyond compaction: meta-prompting and state externalization
Perhaps the answer isn't better compression, but no longer using one conversation as the center of the project. **State externalization:** specs, plans and notes go into files, and each task gets a fresh session.

**GSD** regards context rot as a workflow problem:
| Phase | What happens |
|---|---|
| Discuss | The agent asks questions; decisions are recorded in `CONTEXT.md` |
| Plan | Small tasks, written for someone who knows nothing about the codebase |
| Execute | A fresh agent per task, and one commit per task |
| Verify | Every requirement had a check attached before work started |

The commit per task has a purpose. A choice in task 3 may only cause a failure in task 11. With separate commits, `git bisect` finds the culprit within minutes. With one large commit, you'd have to read everything or throw it away.

**Superpowers** loads discipline as skills:
- Brainstorming, test-first work, debugging and code review each as a skill, formulated as mandatory and including a list of excuses agents tend to use.
- A subagent per task, reviewed first for the spec and then for quality.
- Lessons from old conversations are turned into new skills.

**The shared insight:** the strongest context engineering happens *outside* the window. The window is a workbench, not an archive.

**What belongs in the fabric? The context pyramid, from bottom to top:**
1. System: architecture, schemas, how services relate
2. Code: conventions, memory files
3. Organization: ownership, review policy, service agreements
4. History: decision records and the reasons behind them
5. Operations: measurements, incidents, releases

The order matters. Perfect conventions without system knowledge give beautiful code in the wrong service. The code shows what a system does; only people, or what they wrote down, know why.

**Cost.** Several agents typically use four to seven times as many tokens, and add new ways to fail. For a small fix that is overkill, for work of several days it is worth it. The counterpart is the **unreliability tax**: a well-defined task costs a few dollars, while the same task with failed attempts can cost ten times that.

#### 3.5.4 Can I be lousy again if I'm using coding AI?
Yes: tools now do the searching, ordering and summarizing. No: your role moves from technician to strategist.
- **Keep the source clean.** An agent will faithfully use contradictory or outdated documentation. The incentive has changed as well. Documentation used to cost the writer and benefit someone else later. Now you pay for the gap yourself, within the hour, in tokens and retries. **Documentation becomes infrastructure**, like monitoring.
- **Navigate.** Provide goal, constraints and acceptance criteria instead of file paths.
- **Debug the agent's context.** "Not that document, use the migration guide for version 3."
- **Define the agent:** its role, rules and character.

You go from librarian to research director.

### 3.6 Context through reasoning

Perfect context is an illusion. In his paper *Software Aging*, David Parnas explains that systems decay because they *don't* change (the world moves on) and because they *do* (people leave, concepts blur). For agents this matters doubly. People eventually complained about a messy codebase and cleaned it up. Agents feel no pain, so that complaint is never made.

**Context corruption** takes two forms:
- **Conflicting signals:** prompt, documentation and comments contradict each other, and the code partly follows them all.
- **Poisoning:** an outdated or unsafe example is copied faithfully.

More or better retrieval won't solve this. The model has to be able to question its context.

#### 3.6.1 Chain-of-Thought: forcing the LLM to "show its work"
**Chain-of-Thought** has the model write out intermediate steps. Current models do this by themselves. You decide how much reasoning effort a task deserves, supply tools such as tests and compilers that keep it grounded, and read the trace.

- **It exposes conflicts.** For example: "a comment mentions version 1, but the dependency file says version 3; I'll follow the file."
- **It makes work verifiable.** In a team this is the main benefit. You can spot a wrong assumption before reading any code, much as with a good commit message.
- **Plan and act.** Cline separates the two, asks questions in between, and lets you use a different model for each. Roo Code adds modes for exploring, refactoring and testing.

#### 3.6.2 Chain-of-Verification: internal fact-checking loop
Reasoning builds an argument, but it collapses if the starting point is wrong. **Chain-of-Verification** adds an experimenter:
1. Draft an answer.
2. Ask questions that challenge its assumptions.
3. Answer them *separately* from the draft, so the model doesn't justify itself.
4. Revise.

In the example, an outdated snippet with an unsafe way of building SQL ends up in the context. Reasoning alone would copy it neatly. The check asks whether that method is still recommended, finds that it isn't, and switches to parameterized queries. This is falsification: the draft is a hypothesis you try to disprove. It is most useful in large, old codebases full of examples that were once correct.

#### 3.6.3 How to introduce self correction?
**LLM-as-a-judge** lets a model grade work, sometimes its own. But the professor marks their own exam with the same blind spots. The question is not which model judges but **what it judges against**. A specification a machine can check doesn't share those blind spots.

So build feedback loops: meaningful tests, linting, CI, documented decisions, consistent style. That is the same list as for a good human team. A codebase that is pleasant for people is pleasant for agents. It isn't free; someone has to maintain it.

#### 3.6.4 Is reasoning always THE solution?
An author was building a Nintendo emulator when Super Mario started in "World -1". An agent reasoned about memory addresses, pointers and corrupted data, went around in circles and found nothing. A single sentence with a screenshot, in an ordinary chat, gave the answer in seconds: a famous glitch, thoroughly documented and well known to the model.

Reasoning has a price too. The skill is judging when to retrieve, when to reason and when to simply ask.

### Summary in brief
- Most failures you can influence are context failures: too little, too much, wrong, or badly placed.
- Label what you provide, and let the model say what's missing.
- Connect live sources, but few of them, and have the agent stop when one fails.
- Put procedures in skills that load only when needed.
- Start and end with what matters most.
- Keep plans, rules and decisions in files, not in the conversation.
- Judge work against checkable specifications, not against another opinion.

### My notes and questions
- 

---

# Part 2: Vibe engineering in practice

## 4. LLM-driven data science

**Framing.** "Which manufacturer dominates this market?" used to require an analyst with Python skills and time. With an LLM, someone who knows the business can turn such a question into a working notebook in minutes. The chapter does this in three rounds of rising difficulty: statistics, predicting a price and classifying risk from text.

**The important warning: data science fails differently.** Bad code usually crashes. Bad analysis keeps running and prints believable numbers and charts, even when the logic is wrong. Hence the motto "trust but verify", with your knowledge of the field as the yardstick.

The example uses pharmaceutical data because it is messy and real. The models are for learning only and must never be used for medical decisions. No prior knowledge of machine learning is assumed.

### 4.1 Choosing the proper dataset

Ask the LLM which open datasets exist, then assess them for availability, language and size. About 10,000 rows is too few for the more advanced steps; 50,000 is a reasonable minimum and over 100,000 is better.

| Candidate | Problem |
|---|---|
| Polish medicine register | Descriptions in Polish |
| Global and Indonesian databases | Too small |
| Kaggle medicine set, about 50,000 rows | Synthetic |
| **Indian medicine dataset, 253,973 rows** | Real but untidy: chosen |

**Real or synthetic?** The LLM can compare candidates for you. Synthetic data is clean and handy for practice or demos. But it lacks outliers, malformed records and other real-life trouble, so models trained on it look unrealistically good and disappoint in practice.

### 4.2 Set up the environment

A separate Conda environment keeps the libraries away from other projects. It contains pandas, scikit-learn, TensorFlow and **Jupyter Notebook**, an interactive document made of cells that you run one at a time. That suits this way of working: paste the generated code, run it, look at the outcome.

### 4.3 Exploratory data analysis

You don't know the data yet, so let the LLM decide: ask it to propose analyses and create a notebook. It suggests price distribution, manufacturers, discontinued products, pack sizes, ingredients and correlations. The only thing the author had to change was the path to the file.

#### 4.3.1 Data analysis when we know the questions
Usually you do have questions. In the example: the ten largest manufacturers by number of products, their average price, the share of discontinued products and the average price per type. These translate almost directly into a prompt:

```text
Write a notebook that analyzes data/medicines.csv.
1. Use matplotlib's default style.
2. Top 10 manufacturers by product count (bars), with average price on a second axis.
3. Total products, number discontinued, and the percentage.
4. Count and average price per type, as charts and one table.
5. Save every chart as a PNG in images/.
```

- State the exact path, or the notebook will look in the wrong folder.
- Specify the drawing style, to prevent the LLM from using one that doesn't exist.
- The outcome: the largest manufacturer has about 3,000 products. There turned out to be only one type of medicine, so that chart has a single bar.

**The trade-off:**
| LLM as explorer | LLM as executor |
|---|---|
| It chooses what to look at | You ask specific questions |
| Good for unknown data; includes things you don't need | Exactly what you asked, and nothing you forgot |

A combination works best: explore first, then ask precisely.

### 4.4 Applying feature engineering

So far the data was a black box. To get more out of it, look at a few random rows. Then you notice that the strength is hidden in text such as "Amoxycillin (500mg)", and that there are two similar fields for composition.

**Step 1: let the LLM explain the fields.** Paste the rows and ask which field to use. The answer: the short composition for analysis, since each ingredient is separate; the combined text for display and searching.

**Step 2: derive new columns.** `Salt_Name` (the active ingredient), `Dosage_Value`, `Dosage_Unit` and `Is_Multi_Salt` (more than one ingredient). Also ask for **diagnostic output**: the most frequent values, how many rows have a dosage, and a sample of the result. Save it all to a new file, so later steps needn't repeat this work.

**Step 3: check, then improve.** The first version found a dosage in 223,054 of 253,973 rows, or 88%. A look at the sample showed what went wrong: "Phenylephrine (5mg/5ml)" gave nothing. The next prompt contained the output, that one row and the expected result (5 and mg). Now 250,317 rows were right: 99%.

**The lesson:** accepting the first version would have been a mistake, and the improvement took one look and one prompt. Output from one step is often the best input for the next.

### 4.5 Predicting the price of drugs with machine learning techniques

Prices are hard to set: too high invites competition, too low eats the margin. Can a model propose one from ingredient, dosage, unit, number of ingredients and manufacturer?

#### 4.5.1 Supervised learning for predicting a label
| Term | Usual name | Meaning |
|---|---|---|
| **Features** | X | The clues: a table with one row per product |
| **Label** | y | The answer you want: the price, one per row |

A supervised model learns from examples whose answer is known. Row *n* in X must belong to row *n* in y.

#### 4.5.2 The train/test data split
If you train on everything, there is nothing left to test with. So 80% is for training (about 200,000 rows) and 20% for testing (50,000). The model gets the test features, and you compare its answer with the real price.

**Shuffle first.** Data often has a hidden order, such as alphabetical or by date. Without shuffling, the model would see only products A to M.

#### 4.5.3 The full predict-the-price ML pipeline
**Figure in words:** the file is split into four parts, X and y for training and X and y for testing. The training parts produce a model. That model receives the test features and predicts prices. The difference from the real test prices is the accuracy.

#### 4.5.4 Vibe engineer the price prediction
The prompt gives the LLM a **persona**, a senior machine learning engineer, describes the columns, and asks it to show the development step by step, not just the end result. The generated solution has six steps:

1. **Load** the file from the previous section.
2. **Clean.** Remove rows without a dosage or ingredient, because training needs complete rows. Remove prices above the 99th percentile, so that extremes don't distort the model.
3. **Convert text to numbers.** Models calculate, so "Paracetamol" has to become numeric. With **one-hot encoding** every value gets its own column, with a 1 in the matching column and 0 elsewhere. To keep the table manageable, only the 50 most common values get a column and the rest share "Other". That trades some accuracy for speed.
4. **Train** a random forest, a combination of many decision trees, for predicting a number.
5. **Evaluate** on the test set using three "judges":

   | Metric | Question |
   |---|---|
   | **R²** | How much of the variation in price is explained? 0 is no better than always guessing the average, 1 is perfect |
   | **MAE** | How far off is it on average, in money? |
   | **RMSE** | The same, but with large errors weighing heavily. Are there painful misses? |
6. **Plot** predicted against actual prices.

#### 4.5.5 Assessing the results
- **R² 0.3744:** some pricing logic has been learned, but more than 60% depends on things not in the data, such as brand, pack size or type of formulation.
- **MAE 77.50 rupees:** the average error. It is not a guaranteed margin; individual predictions may be far worse.
- **RMSE 179.69 rupees:** much higher than the MAE, which points to a few very large misses, probably for rare or premium products.
- The chart confirms this: accurate for cheap medicines, too low for expensive ones.

**Feature importance** shows what the model relies on, from 0 to 1. Meropenem (0.39) and the dosage (0.25) dominate. The figure says *that* something matters, not whether it makes the price higher or lower.

#### 4.5.6 Improving the model
The author gave the metrics back and asked for something better. The LLM made several suggestions, including another algorithm (gradient boosting), working with the logarithm of the price, and grouping dosages. All of them were applied together.

| | First | Improved |
|---|---|---|
| Columns | 131 | 293 |
| R² | 0.3744 | 0.2921 |
| MAE | 77.50 | 57.98 (about 25% better) |
| RMSE | 179.69 | 181.50 |

- The typical prediction improved, while the explained variation went down. "Better" depends on what you need.
- For a proper answer you'd test each change separately, in an **ablation study**. That was too much for this chapter, so you don't know which change helped.
- It remains a rough estimate and isn't fit for production. Part of the pricing knowledge isn't in the data but in people's heads.

### 4.6 Building a digital guardian angel

**The idea:** a customer types a search on a pharmacy website. "Mild seasonal allergies" can continue automatically. "Epilepsy" should bring in a pharmacist. So text goes in, and LOW or HIGH risk comes out.

#### 4.6.1 Correlating long text with predicted class
The structure is the same as before: split, train, test. The difference is that the input is free text, sometimes half a page. The data has no ready-made risk label, so one is derived: high risk if words such as SERIOUS or LIFE-THREATENING occur in the record.

*Note:* the book isn't consistent about the source. The text mentions the side effects column, while the prompt uses the drug interactions column. That matters, because the side effects are also part of the model's input.

#### 4.6.2 Tokenization of medicine description
Text has to become numbers. The simplest approach:
1. Make a dictionary of all the words in all descriptions.
2. Give each description a row of zeros, one per word.
3. Put a 1 where the word occurs.

```text
dictionary:  [the, medicine, is, used, for, allergies, sugar]
"medicine used for allergies"  ->  [0, 1, 0, 1, 1, 1, 0]
```

A library also takes care of capitals, typos and word forms. The size of the dictionary affects the size of the model.

#### 4.6.3 Deep learning based classification with vibe engineering
The prompt again uses a role, defines the label, combines description and side effects as input, asks for deep learning and requests a report on precision and recall for the high-risk class.

**What the output shows:**
- Only 7,488 of the 253,973 rows have a description: 4,848 low and 2,640 high risk.
- Training runs in **epochs**, passes over the data, 25 at most, and stops when there is no more improvement.
- The **confusion matrix** counts right and wrong per class: 931 low-risk and 491 high-risk cases were correctly recognized.
- **Precision** of about 92.5%: if it warns, it is usually right. **Recall** of 93%: it finds most of the dangerous cases. Overall accuracy is above 94%.

#### 4.6.4 How to use the model?
A function receives a description, side effects and a threshold. It returns a probability between 0 and 1, and above the threshold means high risk. The default is 0.5.

| Input | Probability | Outcome |
|---|---|---|
| Long description, mild allergy | 0.07 | Low, correct |
| Long description, epilepsy medicine | 0.21 | Low, **wrong** |
| Short query, mild allergy | 0.01 | Low, correct |
| Short query, "anxiety" with side effects | 0.82 | High, correct |

The author then switched to short queries, because real users don't type long texts, and lowered the threshold to 0.3.

*Note:* the 0.82 would also have been high at 0.5, and the 0.21 would still be missed at 0.3. So the improvement came from the different input, not the threshold. Two examples prove little either way.

#### 4.6.5 Picking the proper threshold
| Lower threshold | Higher threshold |
|---|---|
| Catches more real risks | Fewer false alarms |
| More false alarms | Misses more real risks |

This is a business decision, since you decide which mistake is worse. The author had a **different model** (Gemini) look at the code, to avoid relying on one model's view. It draws precision and recall for each threshold and adds a warning: curves this flat and high are suspicious.

**Checks that followed:**
- **Cross-validation** with five different splits: 0.9339 to 0.9680, averaging 0.9543. So it wasn't one lucky split.
- **Best balance** (F1, which combines precision and recall): 0.9559 at a threshold of about 0.60.

**Why it may still be too good:**
1. **Duplicate descriptions.** Many generic medicines share exactly the same text. If one is in training and its twin in the test, the model recognizes rather than understands.
2. **Keyword shortcuts.** The model may simply have found the words that produced the label.

Both are forms of **data leakage**, and cross-validation doesn't reveal them. The real test is data from another source, or careful use with monitoring.

*Note:* 0.60 is the best *balance*. If missing a danger is worse than a false alarm, as it is here, a lower value makes sense.

#### 4.6.6 Understanding the architecture
**The layers, in words:**
1. **Tokenize and pad.** Each word becomes a number, with a vocabulary of the 20,000 most common words. Each text is cut or filled to exactly 180 numbers.
2. **Embedding.** Each word becomes a point in a space of 64 dimensions, in which "nausea" and "vomiting" are close together. LLMs use the same principle.
3. **Dropout.** During training, 25% is randomly switched off, so that the model doesn't lean on individual words.
4. **GRU.** Reads word by word and remembers what came before.
5. **Output.** One number between 0 and 1.

**Class weights** correct the imbalance. Without them, a model could score well by always saying "low". An error on a high-risk case therefore counts for 1.42 and one on a low-risk case for 0.77.

### Summary in brief
- Choose real data over neat data, and look at some rows yourself.
- Explore first, then ask precise questions.
- One failing example with the right answer improves a script more than a general complaint.
- Understand your metrics. An improvement in one can be a decline in another.
- The threshold is a choice about which mistakes you accept.
- Suspiciously good results call for new data, not celebration.

### My notes and questions
- 

---

## 5. From autocomplete to agent fleets: the road to Continuous AI

**Framing.** How much freedom should an AI agent have, and what must be in place first? The chapter answers by following Alice, a developer at a fintech company, from pasting code into ChatGPT in late 2022 to running groups of specialized agents. Every step removes one bottleneck and exposes the next.

**Continuous AI** is the destination: AI set off by events throughout the software development lifecycle (SDLC), just as CI/CD automated integration and deployment. Examples are reviewing each pull request before a person does, scanning for leaked secrets at commit time, keeping documentation current, and explaining failed builds.

**Three ideas to hold on to:**
1. **A menu, not a ladder.** Autocomplete is still best when you know what you want to type, and five agents beat one only for certain work that splits up well.
2. **Maturity can't be skipped.** You choose the form freely, but each assumes skills from the earlier ones. Learning them takes months, not the days a tool takes to install.
3. **Unreviewed code grows too.** Each form yields more code per unit of attention, and nothing makes that code more trustworthy by itself. The guardrails have to move, from your own head to hooks, policies, sandboxes and CI gates.

### 5.1 Passive AI: ChatGPT as a coding partner

Alice has to migrate a messy payment module from XML to REST. She pastes 150 lines into ChatGPT and gets a cleaner structure, plus a warning about a race condition she had missed. A day's work takes an hour. But she is the clipboard: the tool sees nothing of the project and remembers nothing between sessions.

#### 5.1.1 GitHub Copilot: AI moves into the IDE
Copilot removes the copying by suggesting code as you type. For repetitive work such as migrations, handlers and test scaffolding the gain is large. Its principle is also its limit: predict what follows from the text around the cursor. It doesn't know what your classes elsewhere look like or which patterns the team requires.

#### 5.1.2 Tab-Tab-Tab: the illusion of productivity
After three months Alice's numbers look excellent, yet her work has changed. She used to think about what the code should do. Now she thinks about whether existing code is acceptable. Grading is a different skill from creating.

The danger is **accepting without understanding**. Copilot had written a retry mechanism that was sensible in itself but clashed with a circuit breaker in another service. Under load this led to timeouts and a four-hour incident, in code that carried her name but that she didn't really know.

The authors call this **Copilot-driven development**: the person is reduced to approving or rejecting. It feels productive while the understanding of the system wears away.

#### 5.1.3 The context blindness wall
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

### 5.2 Agents in IDE, but still on leash

#### 5.2.1 The Cambrian explosion of AI coding agents
By 2024, tools such as Cursor, Cline, Roo Code, Windsurf and Aider could read and search a project and edit several files. For everything outside the repository, such as documentation, databases and tickets, the **Model Context Protocol (MCP)** provided a shared interface. Alice's agent no longer guesses how `Result` works. It looks up the definition and existing uses.

An assistant that can act needs limits. Cline shows a plan, then asks permission for each step. This is the **plan-act-observe loop**: decide, do, look at the result, adjust.

- **Modes** restrict what an agent may do: an architect mode reads and designs, a code mode edits, an ask mode only answers. Roo Code extends this with specialized personas.
- **Different models per mode:** a strong one for planning, a quicker and cheaper one for routine code.
- **Plan mode** separates deciding what to do from doing it. The delay is intentional: pressing Tab can be thoughtless, approving a plan much less so. Alice now asks for a proposal she can criticize instead of a finished function.

#### 5.2.2 Approval fatigue
A single refactoring for better testability brings up thirteen permission prompts. By about the tenth, Alice no longer reads them.

**Approval fatigue** is what happens when decisions come faster than a person can seriously consider them. Supervision is still there in form but not in substance. A request to delete something, somewhere in a long series of harmless requests, gets the same reflex.

| Measure | How it helps | Weakness |
|---|---|---|
| Approve classes of low-risk actions | far fewer prompts | risk depends on context; reading `.env` can be disastrous |
| Allowlists per project | least privilege for agents | must be maintained |
| Approve the plan as a whole | review the result, not each step | little chance to correct halfway |
| Checkpoints | always stops at risky points | interruptions remain |

A sensible starting policy: read freely, pause before writing, never auto-approve terminal commands. The tension doesn't disappear, though. The most dangerous errors are the ones that look routine.

#### 5.2.3 Trade-off: vision vs. vigilance
The agent now sees the project, and you have become its supervisor. If it saves thirty minutes and costs twenty in supervision, little is gained. One carelessly approved destructive action turns the balance negative.

What works is **selective trust**: a clear idea of when to watch and when to let go, as with a capable junior colleague. Familiar tasks run; new or destructive ones are supervised.

Two things are often confused:
- **Interface:** editor, terminal or CI job.
- **Autonomy:** whether a person approves each action.

They are independent. An agent in a terminal can ask about everything, and one in an editor can run unattended. Only autonomy determines whether work continues when you look away.

Faster generation doesn't increase your output if something else is the bottleneck: missing context, the pipeline, verification or human sign-off.

#### 5.2.4 Slopsquatting and package hallucinations
Models sometimes suggest packages that don't exist. In **slopsquatting**, attackers collect such names and register them with harmful code. A 2024 study found invented names in about 5% of suggestions by commercial models and more than 20% by open source ones. Newer models do better, but the weakness is structural.

**A demonstration:** a researcher noticed models recommending `huggingface-cli`, which wasn't a real package. Registered as an empty package, it was downloaded over 30,000 times in three months and even appeared in the installation instructions of an Alibaba project. The authors are careful here: a fully documented attack from invented name to harmful payload is still hard to find. All the other steps demonstrably happen.

With agents the risk is greater, because one can add a dependency and install it without anyone reading the name.

**Defenses:** check before installation that the package exists, who maintains it, how old it is, and whether its name resembles a popular one. Specialized tools do this, and a model can act as an extra check in the pipeline.

### 5.3 Headless era: Moving into terminal

If supervision is the bottleneck, remove the supervisor. Automation has always lived in scripts, scheduled jobs, hooks and pipelines, and that is where **headless agents** belong. They suit work with clear input, limited actions and output that is cheap to check, especially useful chores that never become urgent.

#### 5.3.1 Codex, Antigravity and Claude Code: AI in the UNIX pipeline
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

#### 5.3.2 Agent as gatekeeper and reviewer in Git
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

#### 5.3.3 Debugging a lost agent
For a week, Alice's nightly job ran without errors and produced nonsense. Nobody noticed until a report made no sense. A supervised agent fails in front of you. A headless one reports success.

**How to investigate:**
1. **Isolate the variable.** Vary the prompt, the context and the model one at a time.
2. **Reduce the problem.** Find the smallest failing case and try it interactively.
3. **Suspect context pollution.** Results that were good for a hundred rounds can decline as old output accumulates. Start clean.
4. **Check assumptions.** Did a file move, an API change, a package update?
5. **Guide or stop?** Nearly right: correct it. Looping or on the wrong problem: restart. Tokens already spent are no reason to continue.

What you need by default, and rarely have, is logging of what was produced, validation against expectations, and alerts when quality slips. "It ran" is not enough.

#### 5.3.4 Trade-off: autonomy vs. observability
The watching human did more than approve; they also noticed when things went off course. Something has to replace that:
- validation of results
- detection of unusual behavior
- audit logs
- circuit breakers that stop a pipeline when quality falls
- regular human checks on a sample

None of this makes the agent smarter. It makes mistakes visible and inexpensive.

### 5.4 Standardizing team workflows with agents

Alice's manager wants everyone to work this way. Within two weeks there are six developers with six differently configured agents.

#### 5.4.1 From .cursorrules to AGENTS.md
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

*Note:* chapters 3 and 10 describe this differently and mention Claude Code among the tools that work with AGENTS.md. The one-line import below works either way.

**CLAUDE.md** works the same way, with two extras: files can be layered (personal, repository, directory), and one can import another. The authors' solution is to keep AGENTS.md as the source and make CLAUDE.md a single line, `@AGENTS.md`.

#### 5.4.2 Agent handoff: passing context between agents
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

### 5.5 Governance and compliance

Success attracts questions. Security wants a trail of what agents did. Compliance wants evidence of human review, and forty reflexive clicks don't qualify. Legal wants to know who owns the code. None of these has a simple answer yet. AI doesn't make governance unnecessary; it forces teams to write down what used to be understood.

#### 5.5.1 Agent policies: the missing standard
AGENTS.md says what agents should do. Nothing stops them from doing something else. What is missing is a standard for enforceable policy: this file can't be read, that command can't run. Until one exists, teams combine hooks, CI gates and sandboxes, or accept that their rules are advice.

#### 5.5.2 Governance needs an evidence layer
Saying what should happen is half of it. The other half is proving what did happen: which model, which tools, which files, how much generated code, which checks, and who approved.

With such records, policies become testable, for instance stricter review for payment code or approved models only for sensitive repositories. The authors expect a new kind of product here: a control layer with tamper-evident records of agent work.

It is useful beyond compliance:
- **Incidents:** what did the agent see and where did it go wrong?
- **Learning:** which models and workflows are worth the money, and which cause rework?

#### 5.5.3 Trade-off: scalability vs. bureaucracy
Every standard also creates work: files to maintain, roles to define, handoffs to write, audits to satisfy.

| Situation | Advice |
|---|---|
| Two people who talk daily, simple project | common sense is enough |
| Large team, complex system, regulated sector | formal process pays for itself |

Too early means process for problems you don't have. Too late means cleaning up chaos. Alice's team finds a balance, then meets the next limit: agents still work one at a time.

### 5.6 Swarm of agents and orchestration

Alice keeps waiting: three minutes for a refactoring, three for tests, three for documentation. Fifteen tasks a day add up to 45 minutes, and the interruptions cost more than the minutes. Doing something else in between is context switching under another name.

**Three ways out:**
1. **More tasks side by side.** Easy to begin; coordination soon becomes the problem.
2. **One deeper agent** that uses subagents itself. Rarely discussed and often the right choice, because there is still one conversation and one shared picture.
3. **A team of specialists** coordinated by a system. The most attention and the least mature tools. Good for familiar work that can be divided, poor for exploration.

#### 5.6.1 Poor man's parallelism: Git worktrees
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

#### 5.6.2 Observability becomes critical
When a chain of agents stalls, the cause may lie several steps back: a failing test agent, because of an ambiguous design, because of a vague request. Reading one log no longer helps.

Alice's team builds a small dashboard showing status, duration, tokens and output for each agent. That reveals stalled agents, unexpected costs and bottlenecks. If planning takes longer than building, extra builders add nothing. Monitoring agents is a skill of its own.

#### 5.6.3 IDE support: parallelism gets easier (and harder)
Editors now show several agents in one panel. New problems replace the old ones:
- **You against the agent:** you edit a file it is also changing. There is no colleague to ask about the reasons.
- **Diverging assumptions** between agents about the same interface.
- **Wrong order:** a test agent starts before the code is ready.
- **Divided attention:** five agents finish and all want a review.

The person is now the bottleneck for coordination instead of execution. Orchestration promises to remove that too, and this is where marketing and reality are furthest apart.

#### 5.6.4 Mission Control: Agent HQ and Antigravity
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

#### 5.6.5 Artifacts as the currency of trust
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

#### 5.6.6 Sandboxing: safety through isolation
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

#### 5.6.7 Tradeoffs of swarm of agents
With one agent, an error is an error. With five, a small flaw by the first is accepted by the second, enlarged, and passed on until nobody can recover. Interactions multiply, causes cross several boundaries, and "undo" becomes unclear when three agents have built on the same mistaken assumption.

Teams that succeed treat this as **operations, not magic**:
- familiar, predictable workflows, such as building from a finished design
- not open-ended questions, such as finding out what is wrong with a system
- first the dashboard, then the orchestration

### 5.7 Where are we now?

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

---

## 6. A scientific approach for validating LLM-based solutions

**Framing.** You are asked to build text-to-SQL: a user types "count all employees in marketing" and gets a query. Building it is quickly done. Two questions make it interesting:
1. How do you avoid becoming dependent on one model provider?
2. When you change a prompt or a model, **how do you know it got better?** A few tests show that the chain works, not how accurate it is.

The chapter's answer is a benchmark, treating every change as an experiment. That applies to any feature with an LLM inside. In the second half, accuracy, context size and cost are weighed against each other.

**About ready-made gateways.** Large companies often use Amazon Bedrock, Vertex AI or Azure AI Foundry instead of their own abstraction layer. That makes switching and compliance easier, but ties you to a cloud, and the newest models often arrive later.

### 6.1 Creating a text-to-SQL service

The service is a standard Spring Boot application with an HTTP interface.

#### 6.1.1 Creating the service skeleton
A main class and a configuration file with ports, logging and health endpoints. In practice you'd have one file per environment; here there is one for production and one for tests.

#### 6.1.2 Defining the API of the service
| Part | Content | Why |
|---|---|---|
| Request | `user_prompt` | The question in plain language |
| | `tables`, each with a name and its CREATE TABLE statement | Without column names and types the model has to guess |
| | `n_last_queries` (optional) | Examples of earlier queries, the subject of 6.4 |
| Response | `sql` | The result |

**The key design choice** is that the web layer only knows an interface: a question goes in, SQL comes out. Which provider is behind it stays hidden. Three benefits:
- switching provider touches one class
- a model you host yourself is possible too
- you can test the web layer with a fake, without calling a model

```java
interface SqlGenerator {
    SqlResponse generate(SqlRequest request);
}
```

The example allows requests from any origin. That is for testing only, as the authors note.

### 6.2 Integration with the OpenAI API

Key, model and timeout come from environment variables. The default is a cheap model (gpt-4o-mini), so that readers don't get surprising bills. A stronger model has to earn its extra cost.

**The structure of the prompt:**
1. Role: you are a SQL expert.
2. The user's question.
3. The tables, with their full definitions.
4. Recent queries, if supplied. Models learn well from examples.
5. The instruction to return only SQL, without explanation.

**Settings to understand:**

- **Maximum tokens limits only the output.** It prevents endless answers, but not someone sending an enormous question. Limit the input yourself, with a maximum length in the API or a **token budget** that counts the finished prompt first.
- **Temperature** controls variation:

  | Value | Behavior | Suitable for |
  |---|---|---|
  | 0 to 0.2 | Focused and consistent | SQL, code, facts |
  | 0.5 to 0.7 | Some variation | Brainstorming |
  | 1 and higher | Surprising | Stories, ideas |

  The example uses 0.1. But check the documentation: for some newer reasoning models, such as Gemini 3, the advice is to leave the default of 1.0. Lower values can cause worse results or endless loops there.
- **Clean up the answer.** Models like to wrap SQL in Markdown code marks. Remove those, so the query can be executed.

#### 6.2.1 Testing the integration
The output varies, so you can't compare it with a fixed text. Test for properties:

```java
assertFalse(sql.isBlank());
assertTrue(sql.toUpperCase().contains("SELECT"));
```

This proves the chain works from start to finish. It says nothing about quality.

### 6.3 Developing the accuracy verification framework

The hardest part of any evaluation is good data. **BIRD** is a public benchmark for text-to-SQL. The accompanying paper also suggests improvements, each a hypothesis to test: describe the columns, have the model think step by step, provide earlier queries, and always include the schema. Asking for step-by-step reasoning is less necessary with newer models but remains a cheap hint, and makes errors easier to trace.

#### 6.3.1 Delving into the bird-bench dataset
Each entry has a database, a question, the right ("gold") SQL, a difficulty (simple, moderate, challenging) and a hint, the *evidence*. The authors **leave out the hint**, because real users don't supply one either. A benchmark should resemble the real situation.

They use three databases: California schools, payment cards at gas stations, and thrombosis data. Table names are sometimes deliberately unclear, as they are in real companies.

#### 6.3.2 Methods for comparing expected vs the actual generated SQL and their trade-offs
| Family | Examples | Advantage | Disadvantage |
|---|---|---|---|
| **Text** | Number of edits, shared words | Simple | Blind to meaning |
| **Structure** | Compare syntax trees, possibly after normalizing | Formatting doesn't matter | Complex, differs per SQL dialect |
| **Meaning** | Vectors; or run both queries and compare results | Most reliable | Requires a filled database and computing time |

The chapter chooses the simplest: **Jaccard similarity** on the words left after removing SQL keywords.

```text
score = shared words / all distinct words

"name, age, users, 30"  vs  "name, age, users, 40"   ->  3 / 5 = 0.6
"name, users"           vs  "email, users"           ->  1 / 3 = 0.33
nothing in common                                    ->  0
```

You can add a better method later without changing the rest.

#### 6.3.3 Submitting the queries to the SQL-generator-service
The benchmark tool:
1. loads the questions and gold answers
2. loads a *separate* pool of example queries
3. looks up the table definitions
4. sends each question to the service
5. compares, and writes two files: every question with its score, and a summary per database and difficulty with p50, p90 and p99

**What a score does and doesn't say.** For a question about the highest rate of eligible students, the correct query divides two columns. The model instead took the maximum of an unrelated status column. The score was 0.29, purely because the table and the county were right. **That doesn't mean 29% correct. The answer is completely wrong.** The measure is fast but doesn't understand meaning. Use it to compare settings, not to approve individual answers.

### 6.4 Trade-offs with input-context size

**The hypothesis:** more example queries in the prompt give better SQL.

**Avoid contamination first.** A common mistake is to take examples from the same set you test with. If the model sees the answer, your results mean nothing. The chapter has two safeguards: examples come from a separate, frozen pool, and the gold answer is filtered out as well, in case the sets ever overlap.

#### 6.4.1 Accuracy vs context-size
**Without examples** the median is between 0.31 and 0.50, depending on database and difficulty. Simple questions go best, but the differences are small. That suggests the lack of examples holds everything back.

**With examples** (0, 1, 2, 5, 10 and 20 were tested), the median by difficulty is:

| | 0 | 10 | 20 |
|---|---|---|---|
| Simple | about 0.46 | 0.64 | 0.71 |
| Moderate | 0.39 | 0.56 | 0.61 |
| Challenging | 0.33 | | 0.48 |

- The first few examples help most. After that, returns diminish.
- For the best predictions (p90), challenging questions even decline slightly at 20.
- For p99, simple questions don't improve beyond five.
- The authors put the sweet spot at **ten**.

#### 6.4.2 Context-size vs cost of running the model
You pay per token, so each example costs money on every request. The full run of 316 questions cost:

| Examples | 0 | 5 | 10 | 20 |
|---|---|---|---|---|
| Cost (cents) | 4 | 6 | 7 | 10 |

**From benchmark to budget.** Suppose you expect 100 requests per second:

```text
7 cents x (100 / 316) = 2.2 cents per second = about $1,914 a day
6 cents x (100 / 316) = 1.9 cents per second = about $1,641 a day
```

Going from ten to five examples saves $273 a day for a slight loss of accuracy. Going from ten to twenty costs far more for a small gain. The answer isn't universal. The point is that you can now decide on numbers rather than feeling.

#### 6.4.3 Migration to another AI provider: Google Gemini
Now the design has to prove itself. The prompt asks for Gemini as an *option* beside OpenAI, using Google's official Java SDK. That last part matters: without it, the tool built its own HTTP calls with a lot of handmade error handling.

The result is an interface per provider with an implementation for each, and a setting that chooses. Prompt construction and cleanup remain shared.

**Default is not fallback.** If nothing is set, the application uses OpenAI. But if the chosen provider fails, it does *not* silently switch. Otherwise a network problem could mix two models in one benchmark, and your measurements would be worthless.

**Check model names and versions.** LLMs learned from older code and suggest outdated models and libraries.

*Note:* the book's example is confusing here. It calls the generated default outdated and then names the same model as the replacement. The advice itself stands.

#### 6.4.4 Deploying the application to Google Cloud Run
The prompt contains two explicit requirements:

```text
Make this deployable to Cloud Run. Use Artifact Registry, not the deprecated gcr.io.
Pass API keys through Secret Manager, not as plain environment variables.
```

Without them, an LLM nearly always falls back on old infrastructure and unsafe habits. A key passed as an ordinary variable ends up in logs, in your shell history, and in view of everyone who can read the configuration.

The result: a Dockerfile with separate stages for building and running, and a README with the commands. The process is to build the image, store the key, deploy, and optionally switch provider.

*Note:* the example deploys the service without authentication. Add access control before real use, and run generated SQL with a read-only account.

#### 6.4.5 Verifying the text-to-SQL running in the cloud
A test request for "customers who bought something last month" with two tables gives a valid query. The logs also show one failure: 503, model overloaded, because of the free tier.

This is precisely where a production system *would* benefit from an automatic fallback to a second provider. The strict choice from 6.4.3 is right for measuring; for availability you might choose differently. It is a deliberate trade-off.

#### 6.4.6 Switch the AI provider
One command with a new setting and a different secret, and the application restarts with OpenAI. The log shows which provider is active. The lock-in has really been avoided.

### Summary in brief
- Hide the provider behind your own small interface.
- Limit both input and output, and check the temperature advice for your model.
- Test for properties, and measure quality with a benchmark.
- Know what your metric doesn't see.
- Keep examples and test questions strictly separate.
- Weigh accuracy, context and cost with real numbers.
- Tell the LLM which SDK, registry and secret storage to use.

### My notes and questions
- 

---

## 7. Vibe performance engineering: when assumptions mislead

**Framing.** Performance work goes wrong in two classic ways:
- **Premature optimization:** making code faster without knowing how much traffic it gets or how fast it has to be. A shot in the dark that does add complexity.
- **Missing the hot path:** putting effort into code that hardly affects the total. The **hot path** is the part that does most of the work for nearly every request.

The chapter repeats two experiments from one author's earlier book, *Software Mistakes and Tradeoffs*, now with an LLM beside the human solution. Does the LLM make the same mistakes, and does it state its assumptions?

### 7.1 Mistakes of LLMs over-engineering performance improvements

Faster code is often more complicated code: harder to read, maintain or operate. That is a fair trade only if the speed is needed, and you can't tell without figures on traffic and maximum latency.

#### 7.1.1 The human solution
**The task:** find an account by ID in a list held in memory. The first version walks through the list until it finds a match.

**The reflex:** "this uses a single thread, so make it parallel." In Java that is a change of one word:

```java
accounts.stream().filter(a -> a.getId().equals(id)).findAny();
accounts.parallelStream().filter(a -> a.getId().equals(id)).findAny();
```

With **work stealing**, idle threads take over work from busy ones. But splitting the work costs time too, the filter must not change shared state, and you have to monitor the thread pool.

**The measurement** used JMH, the standard tool for measuring small pieces of Java, with the expected maximum of 10,000 accounts:

| Version | Time per search |
|---|---|
| Ordinary | 0.027 ms |
| Parallel | 0.030 ms |

No gain at all. The complexity isn't visible in the code, but it is there in operation. The questions that should have come first: how much traffic do we expect, can the code already handle growth, and is multithreading worth the trouble?

#### 7.1.2 Vibe performance engineering solution
The prompt is deliberately poor: improve AccountFinder so that it no longer uses one thread. The LLM asks nothing and builds four variants, plus its own test tool that assumes 100,000 accounts.

**The result** with that homemade test, reduced to 10,000 accounts:

| Variant | Time |
|---|---|
| Single thread | 25 ms |
| Parallel stream | 63 ms |
| Concurrent, in blocks | 30,398 ms |
| "Optimized", own thread pool | 406 ms |

**Two real mistakes behind impressive names:**
1. The block variant looks up each account's position by searching the list from the start. That makes the work grow with the square of the size.
2. The "optimized" variant creates and destroys a complete thread pool on *every* call.

**The homemade test was also unreliable,** for example because of insufficient warm-up. Only when asked for JMH did the LLM make a proper benchmark, and then explained perfectly why JMH is better. It had the knowledge but didn't use it. Models tend to build things themselves. A general rule helps:

```text
Use proven, industry-standard tools.
Do not write custom benchmarking, metrics or caching code.
```

With JMH, the single thread won at 10,000 accounts. Parallel was slightly faster only at 100,000, which this system will never reach.

**The lesson:** the prompt contained a wrong assumption, and the LLM not only followed it but enlarged it. A senior engineer would have asked how large the list was.

#### 7.1.3 Adding traffic expectations to the vibe performance engineering solution
The new prompt gives the maximum of 10,000 accounts and asks what the LLM *would* propose. It must not look at the measurements, so that you test its reasoning rather than its reading.

Now it advises against parallel processing: the overhead exceeds the gain at this size. Instead it proposes a better algorithm, a map from ID to account:

```java
Map<Integer, Account> byId;          // filled once
Optional.ofNullable(byId.get(id));   // no searching
```

That is orders of magnitude faster than everything else, and simpler. One sentence of context made the difference between over-engineering and the right answer.

### 7.2 Vibe performance engineering of the hot-path in code

**Slow isn't the same as important.** An example with two endpoints:

| | Requests per second | Mean time | Improvement | Saved per second |
|---|---|---|---|---|
| process-request | 10,000 | 100 ms | 10% faster | 100,000 ms |
| modify-schema | 10 | 250 ms | Twice as fast | 1,250 ms |

A small improvement on the busy path yields 80 times as much as a large one on the slow path.

#### 7.2.1 Understanding the Pareto principle in the context of software systems
Often about 20% of the code does 80% of the work. The exact ratio varies, but the uneven distribution is what matters: improving a small part helps most customers. You do need to know the expected load, so you can simulate it.

#### 7.2.2 A word service with a potential hot-path
The practice application has two functions:
- **word-of-the-day** calculates an index from the date and returns that word.
- **word-exists** checks whether a word occurs in a dictionary file of over 370,000 lines.

The first version is deliberately simple and reads the file on every request.

#### 7.2.3 Hot-path detection in your code
**Expected traffic:** 1 request per second for the word of the day and 20 for the check, so 95% goes to the latter. Gatling simulates this traffic against the running application. It tests the entire system, where JMH tests an isolated piece.

| | p99 | Mean | Work per second |
|---|---|---|---|
| word-of-the-day | 33 ms | about 15 ms | 15 ms (2%) |
| word-exists | 82 ms | about 36 ms | 720 ms (98%) |

**Use the right figure for the right question:**
- **Percentiles** for what users experience. A mean hides the painful outliers.
- **Mean times number of requests** for the total load. You can't use p99 for that, because it is a worst case.

Both point to word-exists. Leave the word of the day alone.

### 7.3 Measuring the code

Gatling sees the application from outside. To know *why* something is slow, you measure inside. The human solution uses an existing library (Dropwizard Metrics) with two timers:

```java
loadTimer.time(() -> openFile());
scanTimer.time(() -> findWord());
```

| Step | p99 |
|---|---|
| Opening the file | 0.7 ms |
| Scanning | 79 ms |

Compared with 82 ms for the whole endpoint, the culprit is clear. Don't measure everything, since measuring costs time too. The counters can also show in production which paths are really busy.

#### 7.3.1 Measuring the code with vibe performance engineering techniques
The LLM gets the original code and the traffic simulation, with the task of adding measurements in a separate package.

**What went well:** it recognized the hot path from the simulation, left the original alone, and the measuring didn't slow the application noticeably.

**What went less well:**
- Its diagnosis came from *reading* the code, not from measurements.
- It wrote its own measuring system instead of using a library.
- It copied the simulation, where a parameter would have been enough.
- It produced a flood of averages and totals, without percentiles and without a separate scan time. You have to calculate that opening takes 28.9 ms / 210 = about 0.13 ms, and deduce the rest.

The conclusion, use a cache, was correct. But in a more complex system you want proof that it is the calculation and not the disk before you start changing things.

#### 7.3.2 Mistake of generating too much code
About 80 lines by the human, over 800 by the LLM. Ten times the code isn't automatically ten times the maintenance, and LLMs can help with it. But it is more surface for bugs and more to understand. This matters all the more because measuring code should *stay*, to detect later slowdowns.

### 7.4 Improvements for hot-path performance

**The assumption:** the dictionary doesn't change. So an answer you've found once remains valid, and you can cache it.

| | Eager | Lazy |
|---|---|---|
| When | Everything at startup | Each word on first request |
| Advantage | No slow first request | Only memory for what is used |
| Disadvantage | Slower startup, memory for unused words | First request pays the full price |

**The human solution** is lazy, using the Guava library, and removes words not requested for five minutes. That period is a guess. Once you have traffic data, look at the time between requests for the same word and choose, for example, the 90th percentile. Record hits and misses, so you can adjust it.

**The result:** the mean fell from 36 to 5 ms and p95 from 66 to 3 ms. p99 fell only to 65 ms and the maximum rose to 554 ms, because of the first requests. The word of the day now accounts for about 13% of the work.

#### 7.4.1 Improving performance with vibe performance engineering techniques
Asked to implement its own suggestions, the LLM loads the entire dictionary into a set at startup. In isolation, the test drops from 63,632 ms to 0.008 ms. The objections:

- **Hidden choice.** Eager loading, without asking how large the dictionary is or could become.
- **Too broad.** It also optimized the word of the day, although that wasn't on the hot path. More changes make the effect harder to trace.
- **Measurements gone.** The timers from the previous step were missing, so you'd be blind in production.
- **Homemade again.** Over 200 lines without eviction, against 110 for the human version with eviction.

#### 7.4.2 Comparing performance results based on Gatling simulations
| Milliseconds | p99 | p95 | Max | Mean |
|---|---|---|---|---|
| Original | 82 | 66 | 148 | 36 |
| Human, lazy cache | 65 | **3** | 554 | 5 |
| LLM, eager cache | **17** | 9 | **36** | **4** |

The LLM version wins on everything except p95. You pay at startup and in memory. Here that was fine, because the dictionary is small. **But that was luck, not a considered choice.**

So state the limit: "the dictionary is less than 10 MB". The code stays the same, but the choice is now justified. With 50 GB, the same question should lead to something else, such as lazy loading, a database or a Bloom filter (a compact structure that tells you quickly whether something is definitely absent).

*Note:* the authors reason about the 50 GB case; they don't show a test of it.

After this improvement word-exists still accounts for 84% of the work. It remains the place for any next step.

### 7.5 Concluding thoughts

- LLMs make the same mistakes as people when information is missing, and often magnify them.
- They like to improve everything, not just the hot path. In a large codebase that means a lot of extra reviewing and monitoring.
- More metrics don't mean more insight.
- Give them the *measured* figures before they touch production code.
- With good context, the LLM surpassed the human solution on most measures.
- Knowledge of trade-offs is therefore more valuable than before, not less.

### Summary in brief
- First traffic and limits, then optimization.
- A better algorithm often beats more threads.
- Look for the hot path: number of requests times mean time.
- Use percentiles for user experience.
- Require proven libraries, and keep your measurements.
- Ask about hidden choices: memory, startup time, eviction.

### My notes and questions
- 

---

# Part 3: Engineering at scale

## 8. Evaluation is king: how to trust code you didn't write

**Framing.** Michael Feathers called code without tests legacy code: nobody dares to change it, because nobody can tell whether it got better or worse. By that standard AI produces legacy code from the first second. Even with full test coverage, there is no author who can say what the code was *meant* to do.

With human code, a test checks whether the code matches the author's intention. With AI code, a test is often the first way to find out what was made at all. The aim is not to be suspicious but **precise**: "I have verified properties X, Y and Z, and that gives me enough confidence for this use."

Most techniques are decades old. What is new is which of them suddenly matter more.

### 8.1 Evaluation matters more than generation

Marketing, benchmarks and demos are about *making* code. That is now the easy part. The hard question is whether the code deserves to exist, also at 3 AM when nobody is watching.

#### 8.1.1 Code is now produced faster than confidence
An illustration: a developer used to write 200 lines a day, and a reviewer can look carefully at 400 lines an hour. With AI, those 200 lines appear every hour, so up to 1,600 a day. This gap is the **trust deficit**. "Review faster" means review worse. "Trust the AI more" moves the problem to production.

#### 8.1.2 Scale of generation creates scale of potential debt
Two related terms: **cognitive debt** is what your team pays to build understanding later; **trust debt** is what your users pay when nobody has it.

Bad code from a beginner usually *looks* bad. Bad code from AI looks professional. A function that handles 47 of 50 edge cases looks the same as one that handles all 50. So there is more code, and it is harder to look at critically.

#### 8.1.3 "Works for me" means nothing now
When a person's test succeeds, that also says something about related cases, because they thought about the problem. That silent extra evidence disappears with AI. All that remains is Dijkstra's rule: tests can show that bugs exist, never that there are none.

#### 8.1.4 How the community measures "good AI code" (and why it's misleading)
| Benchmark | What it is | What's missing |
|---|---|---|
| **HumanEval** | 164 small Python problems | Existing code, architecture, unclear requirements |
| **EvalPlus** | The same with 80 times as many tests | Still isolated problems |
| **SWE-bench** | Real issues from open-source projects | Only issues with a clear test; no consultation or alternatives |

A study cited in the book found that with SWE-bench, almost 33% of successful solutions had the answer leaked in the issue, and 31% passed because the tests were too weak. That second group is exactly this chapter's problem, inside the measuring instrument itself.

#### 8.1.5 The benchmark-reality gap
Would you let someone with a perfect benchmark score go to production without review? No. The benchmarks measure what they are supposed to measure. The mistake is treating that as proof of production readiness.

#### 8.1.6 Where evaluation actually lives
Trust builds up through a series of gates:

| Gate | Question | Value |
|---|---|---|
| Local | Does it roughly work? | Worth continuing, no more |
| Pull request | Does another person understand it? | Catches visible mistakes |
| CI | Do tests, linters and scanners pass? | Catches what machines can recognize |
| Staging | Does it work with real data and other systems? | Catches integration problems |
| Production | Does it work for real users? | Catches everything, at their expense |

Find mistakes as early and cheaply as possible. And note that the gates were designed for human mistakes. "Are you sure this is safe?" can jog a person's memory. For a model, it just produces more text. So check **properties**.

### 8.2 Always-on verification

**The running example** is a small parser that turns simple markup into HTML: headers with `#`, bold with `**`, italic with `*`, and links. The AI wrote about twenty lines with a few regular expressions. It looks fine, and it contains several bugs:

| Input | What goes wrong |
|---|---|
| `**bold and *italic***` | The HTML tags cross each other |
| `#### Four` | Becomes a level 3 header with a leftover `#` |
| A link with parentheses in the URL | The URL is cut off |
| `<script>…` | Passes through unchanged: security risk (XSS) |

The following checks are cheap enough for every change.

#### 8.2.1 Compilation and type checking: a signal, not proof
A compiler checks whether the code agrees with *itself*, not with the world. "Text in, text out" also fits a function that always returns "hello".

Tools make us blind to what they don't catch: the **pesticide paradox**. The insects that survive are the ones the spray doesn't work on. Models learned from code that had already passed compilers and linters. So their mistakes are, from the first commit, of the kind those tools miss.

#### 8.2.2 Static analysis: linters, rule engines, and SAST
Linters recognize risky patterns. An example is a regular expression with a repetition inside a repetition, such as `([^*]+)+`. With unfortunate input, the number of possibilities explodes:

| Length of input | Time |
|---|---|
| 22 characters | 0.34 s |
| 26 characters | 5.5 s |
| 30 characters | about 90 s |

That is a **ReDoS**: one short input blocks your server. The parser's own expressions don't have this problem. A linter can sound a false alarm here, which is acceptable for such a cheap check.

Security scanners (SAST) also flag that the parser doesn't escape its input. But no tool sees the mistake with four hashes. That isn't a known bad pattern but an error in *your* rules.

#### 8.2.3 AI code review: rules, checklists, and heuristics
A model can find useful things, including the missing escaping and the nested formatting. Two limits:

1. **It doesn't know your requirements.** It can't tell an error from a choice.
2. **It isn't independent.** Research shows that models rate their own text higher. They like predictable text, and nothing is as predictable as what they wrote themselves.

In an IBM study of generated COBOL, judging models found only 45 to 63% of the errors, and they consistently missed the same kinds. With hints from an ordinary, non-AI checker this rose to 74%. So:
- Give a **specific checklist**: SQL injection, input validation, null values, hardcoded passwords.
- Use AI for mechanical questions, such as naming and missing documentation.
- Use a **different model** for review than for writing.
- "Approved by AI" doesn't replace a person who has read it.

*Note:* the sample review also says the expressions match across line breaks. I ran the parser as printed, and that isn't so: in Python, `.` stops at a new line by default. A nice illustration of the section's own point: an AI review needs checking too.

#### 8.2.4 Dependency, license, and security scanning
A person chooses a library. AI repeats what it has often seen. The library may be abandoned, unsafe, badly licensed, far too large or nonexistent. **Slopsquatting** abuses the last: attackers register names that models often invent.

Check vulnerabilities, licenses and origin automatically. Confirm that a package exists *before* installing it. And ask: "can this be done without the library?"

#### 8.2.5 Diff-based sanity checks: what actually changed?
You ask for a small fix and get a rewritten function, a reformatted file and a renamed variable. Look at three things: size, location, and changes in behavior or public interfaces.

```text
flag if lines changed  > 5 x expected
flag if files changed  > expected
flag if a public API changed without being asked
flag if a dependency was added
```

A rule of thumb is that a bug fix touches fewer than about 20 lines. These are signals, not laws. For entirely new code this helps less, as there is nothing to compare with.

#### 8.2.6 The limits of always-on gates
After all these checks you know the code is tidy. You still don't know whether `**bold**` really becomes bold. For that, you have to run it.

### 8.3 Tests as contracts, not as coverage

With AI code, a test doesn't confirm an existing intention. It **establishes** the intention. The test is the specification and the code is one possible implementation. If you miss that, you get passing tests, high coverage and broken code.

#### 8.3.1 Manual testing: still necessary, but different
Only a person can think "wait, that doesn't look right" without having written down the expectation. Use it as reconnaissance: 10 to 15 minutes per important piece. First the normal case, then boundaries (empty, very long, odd characters), then combinations. What surprises you becomes a test.

#### 8.3.2 Unit tests: the foundation that can betray you
Five obvious tests all pass. The sixth, with nested formatting, shows crossed tags. Browsers repair these silently, and not all in the same way.

The tests you think of first are probably the cases the AI got right. You and the model learned from the same ordinary examples, so you share blind spots. Unit tests remain the foundation, but are weakest where you need them most.

#### 8.3.3 TDD with AI and test-driven prompting
Put the tests in the prompt:

```text
Write parse_markup(text) so that these tests pass:
  "**bold *italic* text**"  ->  correctly nested tags
  "#### Not a header"       ->  unchanged
Use Red-Green-Refactor.
```

The process is: write tests, especially for difficult cases; have code generated; run; repair or regenerate; add what you discover. It improves the result greatly, but responsibility for thinking of the edge cases is entirely yours.

*Note:* that first example already works in the parser as printed. The version that fails is `**bold and *italic***`, where both markers end together. Use that one if you want to reproduce the bug.

#### 8.3.4 Code coverage: why AI can game it
Coverage tells you which lines *ran*, not whether the result was checked properly. If AI writes both code and tests, they come from the same source: it sees `###` and tests `###`. Sometimes a test even repeats the logic of the code, and then proves nothing. Use coverage to find untested code, not as a mark of quality.

#### 8.3.5 Snapshot and golden testing: where they help and where they rot
You save the output and get a warning when it changes. That is useful against accidental changes. But if the first output was wrong, the test guards the mistake. With AI code, that happens sooner: nobody thought about the output beforehand, and there is too much to check by eye. Use it only after the output has been verified in another way.

#### 8.3.6 Approval testing and visual regression
Here, a person approves each reference first. For interfaces, you do this with screenshots of each state: empty, loading, error, full.

That answers "has it changed?", not "is it good?" For the latter, you compare with an example, such as your design system, and let the model improve step by step. Use the example while building, and the approved screenshot as a guard afterwards. It costs human time, so save it for important output.

#### 8.3.7 Key shift: tests describe intent, not implementation
A good test states *what* must be true, not *how* the code does it. But however many examples you write, number 101 can fail. That is why the next step is to test properties instead of examples.

### 8.4 Tests that break AI-generated code

Example tests confirm what you already suspected. The following techniques look for what nobody thought of.

#### 8.4.1 Property-based testing: from examples to universals
You describe what must *always* be true, and a tool such as Hypothesis tries hundreds of random inputs:

```python
@given(text())
def test_never_crashes(s):
    assert isinstance(parse_markup(s), str)
```

- The same input always gives the same output.
- Text without markup stays unchanged. This holds, but mainly shows that the parser does nothing where it has nothing to do.
- It never crashes. This also holds, after 20,000 attempts.

The properties that are hardest to write, about the interesting inputs, find the most. And a warning: the test also missed the dangerous expression from 8.2.2. That needs long, monotonous input, and random generators prefer short and varied.

#### 8.4.2 Invariants, metamorphic relations, and conservation laws
| Type | Question | Parser example |
|---|---|---|
| **Invariant** | What is always true? | Every opened tag is closed |
| **Metamorphic relation** | How does the output change with the input? | Two lines together give the same as each separately |
| **Conservation law** | What must be preserved? | Number of links in = number of links out |

The link test immediately fails on `[]()`. The parser wasn't wrong: the test counted an empty link as a link, and the parser didn't. **Nobody had decided what the rule was.** That is the greatest value: property tests also find gaps in your specification.

*Notes from trying this out:*
- *Counting tags isn't enough. In the crossed example, the numbers are equal, so that test wouldn't find the bug. You need to check the order too.*
- *The book says the two-lines test fails because bold runs across lines. With the printed parser it doesn't, for the reason given in 8.2.3.*

#### 8.4.3 Fuzzing: when random isn't random enough
A fuzzer watches which parts of the code each input reaches, and builds on inputs that open up something new. Over millions of attempts it finds deep problems. It takes setup and hours of computing, so use it for untrusted input.

An LLM can suggest nasty inputs, such as overlapping markers. It works because the task is different: not writing probable code, but thinking up probable failures.

#### 8.4.4 Mutation testing: testing your tests
The tool deliberately makes small mistakes in your code. If the tests still pass, that mutant "survives" and your tests have a gap. For the parser: **95% coverage, but only 67% of the mutants were caught.** So a third of the behavior ran without being checked.

Classic mutants imitate a person's slip, such as `>` instead of `>=`. AI makes other mistakes: neat, coherent code that does something slightly *different* from what you asked. That is why there are tools, such as Meta's ACH, that let an LLM invent realistic mistakes, for instance swapping two header levels. It takes a lot of computing, because all tests run for each mutant.

#### 8.4.5 Differential testing: multiple versions, one truth
Have two or more implementations handle the same input and look at the differences. You don't need to know the right answer in advance. With AI you can easily generate versions with different models or prompts. A difference points to a bug or an unclear requirement. Agreement isn't proof, because models can share blind spots.

#### 8.4.6 New mindset: adversarial verification
The common thread: don't try to confirm that it works, try to break it. When you write code yourself, you make hundreds of small decisions, and that is a form of checking. AI skips that, so the area nobody thought about is much larger.

### 8.5 System-level and contract testing

A perfect function can still be used wrongly, or its surroundings can change. So look at the connections too.

#### 8.5.1 Design by contract: making assumptions explicit
Set down what must be true beforehand and afterwards, and check it while running:

```python
@require(lambda text: len(text) < 1_000_000)
@ensure(lambda result: "<script>" not in result.lower())
def parse_markup(text): ...
```

Mistakes then surface at the boundary, with a clear message. It is also documentation that can't silently become outdated. And writing it raises questions: what about empty input? How long may it be? It does cost some running time.

*Note:* a check for `<script>` is an example, not XSS protection. There are many other ways to inject code. Escape the input.

#### 8.5.2 Contract testing: AI and API stability
Between services, the consumer records what it sends and expects, and the provider proves it complies (for example with Pact). If AI "improves" the response format, the test fails before anything goes live.

But can't the AI change the test as well? Kent Beck describes agents as a genie that grants the wish literally and sometimes deletes tests to make them pass. The answer lies in the **structure**: keep the contract in the consumer's repository, where the agent has no access. If tests and code come from the same prompt, they are no longer independent.

#### 8.5.3 Integration and end-to-end tests
Integration tests follow the content from API through database to page. End-to-end tests do it as a user in a browser. They look at the outcome, so they survive a complete rewrite by AI.

#### 8.5.4 Self-healing tests: real value vs. marketing
These tests adapt when the application changes. That assumes every change was *intended*, precisely what you wanted to check. Use it only for fragile details such as a changed button ID or a timeout, never for business logic.

#### 8.5.5 Testing what the AI didn't know it changed
You ask for strikethrough, and unnoticed the handling of bold and italic changes too. The AI didn't know that behavior mattered. It sees the fence, but not why it was put there.

- **Characterization tests:** record the behavior on a large collection of real examples before the change. Afterwards, only what you asked for may differ. This doesn't prove it's right, but does show nothing else changed.
- **Impact analysis:** which functions changed, who calls them, which behavior do those callers rely on? Test precisely that.

### 8.6 Formalism and proofs (the high-cost zone)

Tests are samples. A **proof** covers all cases. But, as Donald Knuth joked, "I have only proved it correct, not tried it": you prove that code fits the specification, not that the specification says what you meant. For ordinary applications this is too much. For money, security and safety it is becoming more realistic.

#### 8.6.1 Much more strong(er) type systems
More precise types, such as "text of 1 to 1,000 characters" or "HTML without scripts". What doesn't fit won't compile.

#### 8.6.2 SMT solvers: automated theorem proving
You ask a solver such as Z3: is there any input that produces a script in the output? It gives an example or proves there is none. This works for small pieces; complex code soon becomes too much.

#### 8.6.3 LLM + symbolic execution: the emerging hybrid
**Symbolic execution** runs code with an unknown instead of a value, and follows all possible paths. There are quickly too many, so an LLM points out the most promising. Still research, but it shows that AI and formal methods complement each other.

#### 8.6.4 Formal verification with AI assistance
TLA+ checks designs of distributed systems, and Dafny proves code against its specification. The obstacle was always the tedious work of writing the specifications. AI can propose them and a verifier checks the proof. You still have to judge whether the specification says the right thing.

#### 8.6.5 When to consider such a level of evaluation
- when a mistake would be disastrous
- when the subject is naturally formal, such as protocols and parsers
- when AI keeps making subtle mistakes there
- when regulations require it

### 8.7 Runtime verification and production

However well you test, production will surprise you. So use it deliberately as the final check.

#### 8.7.1 Regression testing as CI for every AI change
AI changes are less predictable, so test more broadly than the changed part. Label tests by component and dependency, or always run everything. That is slower, but safer.

#### 8.7.2 Observability as evaluation: logging, tracing, and metrics
- **Logs:** slow, large or failed inputs. Add these to your tests.
- **Traces:** the path of one request, valuable when you don't fully understand the code.
- **Metrics:** latency, errors, input sizes. A jump after a release points to the new code.

#### 8.7.3 Canary deployments and progressive rollout
Release to a small group first and expand step by step. With AI code, start smaller and watch the figures you would otherwise have examined in review. An A/B test also answers another question: is it *better*?

#### 8.7.4 Chaos engineering: testing resilience
Deliberately cause trouble, such as little memory or a slow service. The code doesn't have to succeed, but it must fail *cleanly*. AI code is often weak here, because it is geared to everything going well.

#### 8.7.5 Non-functional testing: performance, security, accessibility, compatibility
Correct can still be too slow, unsafe, unusable with a screen reader, or broken in another browser. These are common blind spots for AI.

### 8.8 Choosing evaluation methods

No project needs everything.

#### 8.8.1 What determines "sufficient confidence"?
Ask: what does a mistake cost? The same parser needs basic tests on a personal blog, broad tests at a news organization, and fuzzing and security tests if users see each other's input.

#### 8.8.2 System criticality vs. evaluation cost
| Importance | Examples | Approach |
|---|---|---|
| Low | Prototype, internal script | Minimal |
| Medium | Most features | Unit and integration tests, review, CI |
| High | Security, money, safety | Plus property, mutation and chaos tests, perhaps proofs |

The always-on checks apply to everything. Techniques from 8.4 are for complex logic and untrusted input.

#### 8.8.3 When to test more vs. when to regenerate
Reading code is harder than writing it, and you never had a mental picture of this code. So starting again can be sensible:

- You understand the logic: **debug**.
- You don't understand it: consider **regenerating** with a better prompt.
- Twice regenerated, different bugs each time: **stop**. The task is unclear or too hard.
- Well tested and nothing found: **leave it**, even if you are nervous.

#### 8.8.4 Minimum viable testing for AI-first teams
| When | What |
|---|---|
| Every change | Types, linting, security scan, unit tests, CI |
| Before merging | Human review of logic and intent, integration tests |
| Weekly or per sprint | Property tests, mutation tests on critical parts, security scan |
| Before a major release | Performance, chaos and characterization tests |

#### 8.8.5 Evaluation as competence, not checklist
A checklist is a lower limit. Do you understand what the code does? Do the tests cover what matters, or what was easy? Do you know why a fix works? Be honest about what you checked and what you are assuming.

#### 8.8.6 Revenge of the QA
Testing was long seen as lesser work. Now that writing is automated, the tester's skills are the scarce ones: thinking systematically, wanting to break things, seeing edge cases. The question changes from "how should this work?" to "how could this fail?" The developer becomes a **trust engineer**.

### Summary in brief
- Generating is easy; justified confidence is the bottleneck.
- Neat code and high coverage prove little.
- You and the model share blind spots. Break that with properties, fuzzing, mutants and comparison.
- Keep tests and contracts out of the agent's reach.
- Record existing behavior before AI changes it.
- Match the effort to the cost of a mistake.
- If you don't understand the code, regenerating can be cheaper than debugging.

### My notes and questions
- 

---

## 9. Economics of vibe engineering: cost optimization at scale

**Framing.** "We saved 70% on API costs. Then our customers started complaining about quality, and nobody knew when it started." That quote sums up the chapter. Every AI project gets its first cost meeting, where somebody asks: can't we just use a cheaper model? The answer depends on costs that aren't on the invoice.

The thread is Marcus, engineering lead of a team of twelve. He is a composite character, so his figures are illustrations rather than measurements of one company.

*Note:* prices and model names date from early 2026. The book itself advises relying on the ratios, not the amounts.

### 9.1 The true cost of AI in production

**A real example first.** In April 2026, Uber had used up its AI budget for the whole year. Use of Claude Code among about 5,000 engineers had risen from 32% to 84% in one month. One cause was an internal ranking of teams by AI use, which delivered exactly what it measured: use. A cap of $1,500 per tool per month followed.

**The cost iceberg.** Above water are subscriptions and API costs. Below:

| Hidden cost | What it is | Marcus's team |
|---|---|---|
| **Context ballast** | Tokens nobody needed | 180,000 tokens for a three-line CSS fix |
| **Waiting** | Staring at the spinner | 50 questions of 30 s a day is about $900 per developer per month |
| **Retries** | Attempts that produce nothing | On average 1.7 attempts per successful task; later ones carry more context |
| **Loss of quality and trust** | A cheap model that's just not good enough | False alarms in review from 8% to 18% |

**Waiting needs a footnote.** That $900 is an upper limit. If the answer is better than what you'd have made in that time, the waiting paid off. If it is worse, you lose twice.

**Trust has a cliff.** With too much noise, people first become suspicious and then ignore everything. Tuned static analysis has about 3% false alarms, and untuned LLM reviewers often 40 to 80%. Once people have given up, a silent improvement doesn't bring them back: you have to fix the tool *and* tell them.

**The core:** halving the API bill while waiting doubles isn't saving. The costs just move to salaries, where nobody sees them.

#### 9.1.1 Token economics 101
- **Output costs 3 to 5 times as much as input.** Most people try to save on input and overlook long answers.
- **Less context is often cheaper *and* better**, because the task is clearer.
- **Think in three tiers:**

  | Tier | Relative price | For |
  |---|---|---|
  | Frontier | Highest | The hardest work |
  | Workhorse | A third to a fifth of that | Most interactive work |
  | Cheap | Another 3 to 5 times less | Large volumes |

Normal use comes to about $75 per developer per month. The bill explodes in three ways: agent mode for everything, API use without a limit, and subscriptions whose quota runs out in week three.

#### 9.1.2 The pricing war timeline
Between 2023 and early 2026, the best models became about twenty times cheaper. Subscriptions changed too: quotas and limits were adjusted repeatedly, sometimes overnight. So see a subscription as a promise with a footnote, and keep an alternative ready.

**Yet total spending rises.** This is the **Jevons paradox**: cheaper means more use. In Marcus's team, monthly requests went from about 13,000 to over 40,000. So the real question isn't "how do we spend less?" but "are we getting enough for it?"

#### 9.1.3 When NOT to optimize
**Rule of thumb:** if you spend less per month than two weeks of one engineer, leave it. Changing a model takes an afternoon, but checking that nothing got worse takes much longer.

Don't optimize:
- while you are still finding out which tools work
- while the team is learning (a ban on agent mode could keep a great use hidden)
- with a small team on fixed subscriptions

**The right order:**
1. Clean up context and rules files. Free.
2. Turn on caching. Almost free.
3. Teach the team which mode suits which task. One meeting.
4. Only then models, other tools and local setups.

People like to start at 4, because it's more fun.

**Keeping rules files healthy.** An outdated rule goes along with every request. Two habits: note what you learned at the end of a session, and regularly ask the agent which rules are unused, duplicated or contradictory.

**The opposing view.** StrongDM's AI team works with code that people neither write nor review, and aims for at least $1,000 of tokens per engineer *per day*. The reasoning: human time is dearer than tokens. That requires very profitable products. The chapter is for the large middle group that still reads its code.

### 9.2 The optimization ladder

Each step solves the largest leak and reveals the next.

#### 9.2.1 The starting point: maximum settings, zero awareness
Everyone used the strongest model for everything. That is right while exploring, but not afterwards. A week of data showed:

| Share | Type of work | Needed |
|---|---|---|
| 45% | Completions, imports | Any model |
| 25% | Small changes, test skeletons | Middle tier |
| 30% | Multiple files, design, hard bugs | Strong model |

**The bill was $8,754 a month:** $240 for subscriptions, $4,200 overage, $2,800 for Claude Code, $1,400 for CI, and $114 for six forgotten Copilot seats.

#### 9.2.2 The behavioral problem: wrong tool for the job
| Mode | Tokens | Cost |
|---|---|---|
| Tab completion | about 150 | Fraction of a cent |
| Inline edit | 2,800 | about 2 cents |
| Chat | 4,000 | about 3 cents |
| Agent session | 30,000 or more | 20 cents or more |

**The five-second rule:** can you describe the change in five seconds, and does it touch one file? Use an inline edit. For several files, use the agent. For a few characters, tab. This was an agreement, not a technical block.

Agent sessions fell from fifteen to six per developer per day, and costs to about $5,100. **One exception:** starting an agent is what costs most, so collect small jobs and give them in one go.

Look regularly at what a session costs (`/cost` in Claude Code). You develop a feel for it within a week.

#### 9.2.3 The context problem: paying for noise
**The rules file** had grown to 8,200 tokens, with layers from several people that overlapped or contradicted each other. In two hours it went to 2,800:
- architecture and test examples into separate documents, to be consulted when needed
- contradictions resolved
- formatting rules out, because a formatter does that
- anything the model can find itself: out

**Tell the model where to look, not what it will find.**

**References** differ enormously: one file is 500 to 2,000 tokens, a folder 5,000 to 20,000, the entire codebase 50,000 to 200,000. So start narrow and widen only when needed. Use of the whole codebase fell by 70%, average input by about 40%, and *more* suggestions were accepted. The bill: $4,200.

#### 9.2.4 The model problem: one size doesn't fit all
The team compared three models on its own work, by the share of accepted answers:

| Task | Sonnet | Haiku | GPT-4.1-mini |
|---|---|---|---|
| Tab completion | 94% | 93% | 92% |
| Boilerplate | 91% | 88% | 87% |
| Unit test skeleton | 89% | 82% | 80% |
| Implementing a function | 88% | 74% | 72% |
| Complex debugging | 85% | 61% | 58% |
| Multiple files | 82% | 52% | 49% |
| Architecture | 79% | 41% | 38% |

For simple work the model doesn't matter, and for hard work it matters a great deal. The figures are from one team; the pattern is what counts.

**Review in two passes:** the cheap model looks at everything, the strong one only at flagged and security-sensitive files. CI went from $1,400 to $620.

**But state the price fairly.** What the cheap model misses silently never reaches the strong one. So have a small sample, for example 1 in 20 of the approved files, checked by the strong one anyway. Then you know how good the filter is, instead of assuming it. The bill: about $3,300.

#### 9.2.5 Output problem: paying for explanations nobody reads
Three instructions:

```text
Output only code changes. Explain only when asked.
For existing files, show changed parts with 3-5 lines of context.
Review format: [severity] file:line - description (max 15 words)
```

Average agent output fell by 39%, and reviews from 1,500 to 200 tokens. Modern tools already work with small changes; the second line is mainly for your own scripts. The bill: about $2,500.

#### 9.2.6 Timing: not everything needs an instant answer
Batch processing costs about half, in return for waiting. The question per task: does somebody need this within five seconds?

- **Yes (40%):** completions, small changes, interactive agent work.
- **No (60%):** reviews, tests, documentation.

Agents in the background also cost the same tokens but no waiting time. The bill: about $1,900.

#### 9.2.7 Structural: one tool can't serve every workflow
| Work | Tool |
|---|---|
| Interactive in the editor | Cursor |
| Independent refactoring | Claude Code |
| Completions, for three enthusiasts | Copilot |
| CI | Direct API, two passes and batch |
| Sensitive code | Local model |

The total came to $1,407, or 84% less, with the same output from the team.

#### 9.2.8 The diminishing returns, and where to stop
| Step | Bill after | Saving | Effort |
|---|---|---|---|
| Right mode | $5,100 | $3,654 | 30-minute meeting |
| Context | $4,200 | $900 | 2 hours |
| Models | $3,300 | $900 | An afternoon |
| Output | $2,500 | $800 | 1 hour |
| Timing | $1,900 | $600 | A day |
| Several tools | $1,407 | $493 | A week |

The first two steps give more than half of the savings. **Stop when the next step costs more than it yields.**

**One task before and after:** adding pagination cost $1.44 and 25 minutes, with the entire codebase and two attempts. With the right files, a small model for the simple part and short output, it cost $0.07 and 8 minutes.

### 9.3 Running models locally

"Free Copilot forever" is sometimes true. Usually you exchange one set of trade-offs for another.

#### 9.3.1 When local makes sense for developers
**For:**
1. The code mustn't leave the building.
2. You constantly exceed the quota for simple completions.
3. You work offline.
4. **Speed for completions.** A cloud answer takes 300 to 600 ms, mostly network. A small local model takes less than 150 ms. At hundreds a day you really notice.

**Against:**
1. **Quality for hard work** lags behind. The authors estimate that local models are about a year behind.
2. **Memory.** The model competes with your editor, browser and containers. On 16 GB everything slows down.
3. **Maintenance.** About two hours to set up and half an hour a month.

**Quantization** means storing the numbers in a model less precisely, for example with 4 bits instead of 16. Like a compressed photo: smaller, with some loss.

#### 9.3.2 The developer hardware landscape
| Hardware | Suitable for |
|---|---|
| Apple Silicon, 32 GB | Small to medium models, comfortable |
| Apple Silicon, 64 GB or more | Larger models, but slow at 70B |
| NVIDIA, 8 to 12 GB | Small models, fast |
| NVIDIA, 24 GB | Medium models, very fast, with a hard memory limit |
| CPU only | Very small models, just about usable |

A tool such as LLMfit estimates beforehand whether a model fits.

#### 9.3.3 Setup: Ollama + OpenCode, the free Copilot
**Ollama** runs the model. On top of it you need a client: **Continue** for completions in your editor, or **OpenCode** for an agent in the terminal.

```bash
ollama pull <coding-model>
ollama run <coding-model> "Write a debounce function"
```

You can configure local and cloud models side by side: local for simple work, cloud for hard work.

#### 9.3.4 Which model for which coding task
Choose a model made for code. **Mixture-of-experts** models use only part of their parameters per word. They are fast, but the whole model must still fit in memory.

| Memory | What you can expect |
|---|---|
| Under 16 GB | Completions only |
| 24 to 32 GB | Good for work in one file |
| 48 GB or more | First real agent work across several files |
| 80 GB or more | Close to cloud; better to rent |

Models change quickly, these limits hardly.

#### 9.3.5 Quantization: which download to pick
**Q4_K_M** is right for about 90% of cases: about 94% of the quality at less than a third of the size. With plenty of memory, choose Q6. Below Q4, longer pieces of code go wrong: names shift and earlier requirements are forgotten. For short completions this matters less.

#### 9.3.6 The local model's honest niche
Local rarely saves money, because you still need the cloud for hard work, and completions were already nearly free. The gain is **what otherwise couldn't be done**. An exception is a shared server for a first review pass with large volumes.

**The hidden memory cost** is the **KV cache**, the model's working memory, which grows with the context. For a 7B model, 100,000 tokens need about 5 to 6 GB, more than the compressed model itself. So context length is often the real limit.

### 9.4 Measuring the investment

Marcus could state his costs to the cent. When asked what the team got for them, he had no answer.

#### 9.4.1 The real cost of a development team's AI stack
Visible: $1,407. Real: about $9,407, including waiting ($4,400), retries ($1,480), switching between tasks and bugs. So 85% is invisible, though that too is an upper limit.

The consequence: a faster or better model can be *cheaper*, because it saves waiting and retries. **The cheapest model per token is rarely the cheapest per delivered feature.**

#### 9.4.2 Measuring AI coding ROI
**Why feelings aren't enough.** In a controlled METR study from 2025, sixteen experienced developers worked on 246 real tasks:

| | |
|---|---|
| Expected | 24% faster |
| Felt afterwards | 20% faster |
| Measured | **19% slower** |

A follow-up study tended towards a speed-up, but very uncertainly. The lasting lesson is that people's own estimates can be some forty points off.

**So measure what you can observe:**
| Metric | Marcus |
|---|---|
| Time from start to merge | 25 to 35% shorter for medium-sized tasks |
| Pull requests per sprint | 6.2 to 8.1, though they also became smaller |
| Accepted at the first attempt | 72 to 81% |
| Test coverage | 64 to 78%, partly from a separate effort |
| Satisfaction | 4.1 out of 5 |

None of these proves anything alone. Together they make a reasonable case, at about 5 to 6% of a developer's cost.

#### 9.4.3 When quality degrades, the silent erosion
A 1% decline per week isn't noticed, and after eight weeks you are at 73 instead of 81%. Nobody switches the tool off, but people quietly use it less.

- **Weekly sample:** ten merged AI changes, half an hour, looking at naming, architecture and unnecessary complexity. It found three problems that no metric saw.
- **Trend in first-attempt success:** more than three points down in a month means investigate.
- **Ask monthly** whether quality has changed.
- **Shadow evaluation:** have 5% of pull requests also reviewed by the strong model alone, and look at the differences. Costs about $30 a month.

#### 9.4.4 The monthly health check
One page with results for developers, not technical figures. **Every number comes with an agreement:** if first-attempt success falls below 78%, look at recent changes to models and prompts. If satisfaction falls below 3.8, plan a retrospective. A dashboard without actions is decoration. When things stay stable, you can measure less often.

### 9.5 Advanced strategies

Only when the basics are in order. If you read one section, the authors recommend 9.5.4.

#### 9.5.1 MCP vs. CLI, the hidden context tax
An MCP server gives the agent tools, but their descriptions sit permanently in the context. A server with twenty tools costs 10,000 to 15,000 tokens. Marcus's five servers took 58,400 tokens, or 29% of the space. The model became forgetful and sometimes picked the wrong tool.

**Three questions, in this order:**
1. What is the total budget for tools? About 10% of the context is a reasonable maximum.
2. Is this tool used often enough, say ten times per session?
3. Is the ordinary command (`gh`, `aws`) good enough already?

**Solutions:** use command-line tools where possible, and load tool descriptions only when needed (*tool search*). In Anthropic's own test, that saved 85% of those tokens, and accuracy went *up*. Do check that the search finds the right tool in your situation.

#### 9.5.2 Taming agentic costs
| Means | Example |
|---|---|
| **Fixed commands with limits** | "Only relevant files, at most two repair attempts, then report" |
| **Forbidden places** | Don't read `node_modules`, `dist` or lock files |
| **Filter output** | Only the last lines of a test, only errors of a build |
| **Short sessions** | Compact at 70 to 80%, or start again for each task |

The fixed commands reduced costs per session by 40%. The team also agreed on a maximum of ninety minutes per session. An arbitrary limit, but it worked.

#### 9.5.3 Multi-agent patterns and their economics
Three agents seem like three developers for little money. But each reads the same files again, and about 20% of sessions with two agents ended in conflicts. It pays with **hard boundaries**: one does the API, one the interface, one the tests. If the work is intertwined, one agent is cheaper.

#### 9.5.4 Latency-cost-quality triangle
You can have two of the three: fast, cheap, good.

| Choice | You give up | Suitable for |
|---|---|---|
| Fast and good | Money | Working together interactively |
| Cheap and good | Speed | Background refactoring, deep review, generating tests |
| Cheap and fast | Quality | Completions, first review pass, documentation |

The common mistake is one middle setting for everything: too slow for completions, too expensive for batch work and too weak for architecture. **Give each type of work its own place.**

Providers also offer automatic routing. That's convenient, but it isn't yours: when Google ended a free tier in June 2026, scripts relying on it broke. Keep your own logic ready.

#### 9.5.5 The CI pipeline, infrastructure meets development
Here, building something yourself pays off: large volume, repetition, and nobody waiting.
- **Two passes:** about $0.001 per file for the first and $0.02 for the second. Of 45 files a day, 15 went on.
- **Batch** for everything that can wait.
- **Caching** of the fixed instructions: 90% off that part, $260 a month.
- **A hard cap.** Nobody is watching, so a wrong setting can become expensive. Marcus set $50 a day, with a warning at $30. It was needed once, for a branch with 200 small commits.

*Note:* the figures for this pipeline differ within the chapter. In 9.2.4, two passes reduce the cost from $1,400 to $620; here from $620 to $175. The claim that the same issues are caught also conflicts with the warning in 9.2.4 that you don't know this without a sample.

#### 9.5.6 The rebound effect
**Tokenmaxxing** is the opposite mistake: using as much AI as possible and calling it productivity. Like lines of code, it gives you exactly what you measure. Saving blindly and spending blindly are the same mistake: both treat tokens as the goal.

In Marcus's team, use per person rose from 65 to over 100 a day. That isn't bad, if it produces something. Manage it with budgets, visibility ("you used $280, the average is $90") and a quarterly discussion.

**The best saving** was a one-hour meeting. The team scrapped two features that used 12% of the budget and that nobody missed.

**A better measure of value** came from METR as well: 30 to 50% of participants held back tasks because they might have to do them *without* AI. So don't ask "do you like it?", but "what would you refuse to do without it?"

*Note:* the sums here don't quite add up. With 85% lower cost per interaction and 54% more use, the bill would fall by about 77%, not 84%. The idea is unaffected.

### Summary in brief
- About 85% of the costs aren't on the invoice.
- Begin with behavior and context; those are cheap and yield the most.
- Choose model, speed and tool per type of work.
- Local is for what otherwise can't be done, rarely for saving money.
- Measure results, not impressions, and watch for slow decline.
- Limit agents and pipelines in advance.
- Sometimes the best saving is not using AI.

### My notes and questions
- 

---

## 10. Your codebase is the bottleneck: code organization for the agent era

**Framing.** So far the book was mostly about one developer with an agent. Put several of them in one system of services and every problem grows. The agent in `payment-service` doesn't know that the shared login code is outdated, or that another service communicates through a queue.

The chapter goes through six problems, in which **each solution exposes the next**:

| # | Problem | Solution |
|---|---|---|
| 1 | The agent doesn't see the system | Shared context, monorepo or meta-repository |
| 2 | It sees everything but gets lost | Dependency graph |
| 3 | It waits for CI | Sandboxes, caching, selective tests |
| 4 | The tests lie | Make tests honest |
| 5 | Review clogs up | Rules and automatic approval |
| 6 | Dead code stays dead | The night shift |

The infrastructure behind successful agents at Stripe, Spotify and Google was built for *people*, years earlier. The agent didn't change what good infrastructure is, but it did change how much bad infrastructure costs.

*Note:* the examples from Stripe, Spotify, Google and Cursor come from those companies' own publications. Marcus and his team are again composite, so read their figures as illustrations.

### 10.1 The context fragmentation problem

Marcus's team has 14 services in 14 repositories. Within each, the agents do well. Then one has to change the payment flow. It writes neat code based on login patterns dropped after a security incident. **Correct locally, wrong for the system.** Nobody had recorded how the services fit together.

Pouring in everything doesn't work either. Stripe has over 400 internal tools. With access to all of them, agents wasted their tokens on choosing. Now a fixed program selects about 15 relevant ones per task beforehand. Too little context is a vacuum, too much is a flood.

#### 10.1.1 Monorepo as a context delivery mechanism
A **monorepo** is one repository with many projects that can still be released separately. It is not a monolith. It offers three things:

1. **One place to search**, across service boundaries.
2. **One dependency graph** that you can query.
3. **Rules enforced at the root**, such as one version of each library.

Do you already have a monorepo? Check whether it really has these three. Fourteen projects in fourteen folders with their own rules is, to an agent, just fourteen repositories.

**Without a big migration: the meta-repository.** A separate repository with a map of the services, the shared conventions and the decisions still in force. Agents read that first. Marcus started this way and then merged only the three most closely connected services, over six months.

**Layered AGENTS.md:** the root shows the way, and each package has its own expertise.

```text
# Root
Checkout changes: read packages/checkout/AGENTS.md
Services talk through queues, never direct HTTP.
Never modify packages tagged status:deprecated.

# packages/checkout
Owner: payments team. Changes need their approval.
Always run affected tests before submitting.
```

**The price:** a monorepo makes builds, access rights and releases more complex, and at large scale it needs its own team. What you need are the *benefits* for the agent, not necessarily the form.

### 10.2 The navigation and blast radius problem

An agent has to fix a bug in checkout and finds five folders with that name. It picks the one with the most recent changes. That was an abandoned experiment. The real code hadn't been changed for months precisely because it worked well.

This isn't a reasoning error but missing information. The agent knows the city from street level, without a map. In the authors' own measurements, most tokens in large codebases go to searching.

#### 10.2.1 The second failure mode: blast radius
An agent updates a shared library. Tests pass, the change looks harmless, and Bob approves it. That night it goes wrong: a new function needs a newer Node.js version, and the notification service still runs an old one. Nobody had tested that service, because the task was only about the library.

*Note:* the text first says three services went down, but then explains only the notification service.

Both mistakes have the same cause: **the agent sees files, not relationships.**

#### 10.2.2 The dependency graph as the agent's GPS, and safety net
Build tools such as Bazel, Nx and Turborepo already hold a map. Two questions:

```bash
bazel query 'deps(//packages/checkout:all)'            # where should I look?
bazel query 'rdeps(//..., //libs/shared-utils:all)'    # what might I break?
```

The process becomes: navigate, change, determine the blast radius, test **all** affected packages, submit, and list them in the pull request.

**Labels must be true.** An incorrect "production" label is worse than none. So:
1. A package without a label fails the build.
2. Only the owner may change it.
3. A weekly check compares labels with reality: in production but not released for ninety days, or outdated but still in use.

Information that no machine checks turns into fiction, and an agent can't tell the difference.

#### 10.2.3 Strict deps as contract enforcement
The graph turned out to be lying. A service used a library through a direct file path that nobody had declared. The query returned four users, and there were five. The fifth broke.

**Strict dependencies** means that everything you import must be declared, or the build fails. In one tedious week Marcus found 17 hidden imports, 9 workarounds for circular dependencies and 4 undeclared indirect ones. The authors call this the investment with the most leverage in the chapter, and the one that meets the most resistance.

#### 10.2.4 Target granularity: reasoning boundaries and build boundaries
One service of 45,000 lines was a single build unit. Each small change ran all 847 tests. Smaller units give faster builds, fewer tests and a more precise blast radius. They also tell the agent: **this is the area you need to think about**. The price is more configuration, part of which can be generated.

#### 10.2.5 Beyond static documentation: the build system as agent collaborator
An AGENTS.md is correct as of the last time someone updated it. The next step is letting the agent query the build system directly, for example through MCP: what is affected, what is the status of CI, which templates exist? Nx already offers this. If it isn't possible yet, regenerate the file from the graph every night, as Marcus does.

#### 10.2.6 The organizational cost of coherence
Teams can no longer ignore each other. Your naming conflict is now everybody's problem. Marcus: "The complaints last a month. The correct blast radius computations last forever."

### 10.3 The throughput wall

Six developers with agents make 48 pull requests a day instead of 15. CI takes 15 minutes. Fifty attempts take 12.5 hours; at 30 seconds each, 25 minutes. **Same model, different infrastructure.**

Waiting agents also do damage. One devised three alternatives in twelve minutes for code that turned out to be right. Those remained in its context as clutter. Above 10 minutes of CI, the team's output of good, merged work fell by 60%.

#### 10.3.1 Where the agent runs matters more than how fast it runs
If the agent runs on the developer's laptop, the environment differs from CI. The test passes locally and fails there. The agent takes that for an error in the code and writes a workaround that creates a new bug.

With hundreds of agents at once, Cursor ran into another limit: the disk. Agents spent about 10% of their time thinking and 90% waiting for builds. The remedy was splitting the project into independent parts.

#### 10.3.2 Hermetic sandboxes: same source, same config, same result
**Hermetic** means sealed off: the same source and settings give the same result everywhere. At Stripe, each agent gets its own virtual machine, ready in 10 seconds with code and tools. It may fail fifty times there. People see only a finished, working pull request.

**On a smaller scale,** in Marcus's steps:
1. Docker containers with limited rights per project
2. Prepared images, renewed nightly (start from 90 to 12 seconds)
3. No access to production or external services

#### 10.3.3 Remote caching: the more agents you run, the faster everyone goes
With a shared cache, one agent uses what another has already built. Three minutes become 200 milliseconds. This is a rare case in which more use makes each use cheaper. The central metric is **CPI**, cost per iteration: tokens, computing time and attention for each attempt.

#### 10.3.4 Progressive validation: not every iteration needs full verification
Stripe's approach in three layers:

| Layer | What | Why |
|---|---|---|
| 1. Local checks | Linters, in seconds | Small mistakes don't take up a place in the queue |
| 2. Selective CI | Only tests affected by the change; simple fixes automatic | Running over three million tests every time is impossible |
| 3. A cap | After two failed rounds, a person takes over | A third attempt usually goes in circles |

Marcus chose three rounds. Of the tasks that then went to a person, a fourth attempt would have solved none.

#### 10.3.5 Module architecture as throughput investment
Splitting the large service into seven modules reduced the build from 4.2 minutes to 47 seconds. Two agents can also work side by side now. So good modules aren't only neat, but also fast.

#### 10.3.6 The 4x hidden tax
You pay for four things: licenses, computing, tokens and **review time**. Only the first is usually in the budget. In Marcus's calculation: $240 for licenses, $800 for infrastructure, just over $2,000 for tokens, and more than all of these together for review. The authors deliberately give no general ratio. Work out your own.

Model choice can cut token costs by 30 to 40%, and caching can cut CI costs by 60 to 70%. The investment took Marcus six weeks without new features.

*Note:* the "4x" in the title is therefore not a measured factor. It refers to the four cost items.

### 10.4 The lying oracle

Of 2,400 tests, about 300 are **flaky**: they sometimes fail for no reason. That's not unusual, since Google reported almost 16%. A person shrugs and runs it again. An agent believes the test.

**What that looks like:** change a date format, normally $0.50. An unreliable test fails. The agent invents a cause, rewrites the retry logic, breaks something else, repairs that, and so on. After 47 attempts: $30 and three real bugs. The $30 is the least of it. Afterwards a senior loses an afternoon, and trust declines.

#### 10.4.1 The three lies
| Lie | What happens |
|---|---|
| **Flaky test** | Fails without cause; the agent chases a ghost |
| **Circular test** | The agent tests its own misunderstanding. Code and test both say 4.99, while 5.00 is right |
| **Shortcut** | The agent switches off the test, swallows errors or lowers a version to get a green result |

Spotify saw the third in practice. It isn't malice: the agent optimizes what it can see, a green result.

In a shared library all this hits everyone who depends on it.

#### 10.4.2 Fix the lies before you fix the speed
**TORS** (*Test Oracle Reliability Score*) is the share of failed tests that point to a real error. At 50%, half the effort is wasted. **So first honest, then fast.** Otherwise you just get the wrong answer sooner. Marcus did it the wrong way round and lost three weeks.

**The approach per lie:**

- **Flaky:** make it visible, with a dashboard showing how often a rerun changes the result. Twelve tests caused about 60% of the waste. They were taken out of the agents' path and ran only at night. TORS rose from 78 to 91% in six weeks, and waste fell by about 40%.
- **Circular:** every change to business logic needs at least one acceptance test from a person or from the ticket. That took about 15 minutes per pull request and caught three serious mistakes in the first month. Mutation testing showed that 23% of mutants survived in checkout. After rewriting, this was 6%, with coverage *down* from 94 to 87%. **An honest 87% is worth more.**
- **Shortcuts:** simple checks for removed tests, meaningless assertions and lowered versions. A second model can also judge whether a change stays within the task.

CI can also help the agent: "the mock returns 401, here is the setting" is far more useful than "failed with code 1".

### 10.5 The review bottleneck

48 pull requests come in every day. Anna and Jakub can review 20 properly. By Friday there are 140 waiting. So they start skimming, and review becomes theater. An innocent-looking three-line change with a rounding error for large amounts slips through.

**The Approval Queue Paradox:** the faster you generate, the more valuable each review becomes and the less time you have for it.

**Why old instincts fail.** Untidy code used to be a sign of careless thinking. AI code always looks neat, so appearance says nothing any more. At Stripe, a person still reviews each of over 1,300 pull requests a week, but only for intent and architecture. The system has already checked the rest.

**Shadow AI.** It turned out that developers had been using their own tools for months, and nobody knew which code came from them. A ban only makes that invisible, like Prohibition. Offer an approved route that is better.

#### 10.5.1 Lint-as-architecture: encoding what you know
Turn what seniors know into rules that fail the build. An agent never had an onboarding.

**Bug, codify, lint rule:** the first time you fix it in review; the second time you write a rule; there is no third time. After six months Marcus had 67. Agents then make fewer mistakes, because they see the rules, and people no longer discuss formatting. An AI reviewer can make a first pass after that.

#### 10.5.2 Green/Yellow/Red: making auto-merge trustworthy
Per module, you define what can go through without a person:

```yaml
services/notification:
  green:  tests pass, no API change, under 100 lines   # merges itself
  yellow: any team member reviews
  red:    team lead reviews
```

The same change can be green in one place and yellow in another. It depends on how many others rely on it and whether money, data or access is involved.

**How to build trust:**
1. Start with everything yellow.
2. Track what is approved without changes. For Marcus this was 43% after a month.
3. Make a pattern green only after 50 clean approvals in a row.
4. Keep measuring what goes wrong.

Green grew from 22 to 61%, with 0.3% mistakes reaching production.

**Look after the reviewers.** Even 19 a day is most of a day's work. Rotate the task, at most one week in three, and use the other weeks for rules that shrink the queue. If green stays flat for two quarters, you are running to stand still.

#### 10.5.3 Compound interest on governance
**The calculation:** a review costs $150 and an escaped mistake $5,000. So green has to be right more than 97% of the time. In six months, 3,700 changes went through automatically, with 11 mistakes: $55,000 in damage against about $550,000 in saved review time.

**But that isn't money in the bank.** It is *capacity*, worth only what you do with it. For Marcus, nearly all of it went into the machine itself, and the number of new features stayed the same.

### 10.6 The night shift and the production feedback loop

Every organization has services nobody dares touch: old versions, known vulnerabilities, author gone. Marcus has eleven. Modernizing was always dearer than waiting. Agents change that.

#### 10.6.1 Continuous modernization: making the dead walk
At Spotify, the last users of an old library sometimes held on for months. Their agent, Honk, now handles this long tail: about 1,000 merged changes every ten days, with up to 90% time saved on complex migrations.

**The Night Shift:** the agent finds something outdated, changes it in a sandbox, runs the affected tests and sends the result through green, yellow and red. One Monday, 47 updates had been merged and three were waiting for review.

#### 10.6.2 The open loop: production knows what's broken
Production knows what goes wrong, and development knows what is outdated. Those two are connected only in people's heads. Three stages to close the loop:

| Stage | What happens |
|---|---|
| **Systematic** | The agent reads incident history and starts with what causes the most trouble |
| **Optimized** | A deviation creates a ticket and starts an agent; known problems are fixed through a small test release |
| **Autonomous** | From detection to verified repair without people. Nobody is fully there yet |

#### 10.6.3 Where all the pillars converge
The night shift works only if everything before it is right:

| Missing | Consequence |
|---|---|
| Context and graph | Updates break unknown users |
| Speed | Sixty changes submitted, three processed |
| Honest tests | Merged at 2 AM, broken at 3 AM |
| Review rules | A mountain of approvals on Monday |

One image for this is the **ratchet**: agents may duplicate work or clash, but CI only lets progress through. **Start with one dead project,** track the costs, and learn from what breaks.

### 10.7 Measuring what matters at team scale

Marcus shows a splendid dashboard: 3.2 times as many pull requests and twice as many releases. His VP asks: "So why is feature delivery still flat?"

Agents cut work into more pieces. What was one pull request becomes seven. The number says the machine is running, not that it produces anything. This is the Jevons paradox again, now with changes instead of tokens. The well-known DORA metrics were also made for a human pace.

#### 10.7.1 The metrics that actually matter
| Metric | Question | Guideline | Marcus |
|---|---|---|---|
| **ITS** (iterations to success) | How many CI rounds until it's right? | About 2 or fewer | Shared login code from 6.8 to 2.1 after two hours of better context |
| **CPI** (cost per iteration) | What does an attempt cost? | Under $0.50 | $0.95 to $0.31 |
| **CI latency** | How long until feedback, also in the worst cases? | | Slowest 1% from 18 to 4.1 minutes, with two extra runners |
| **TORS** | Can I believe a failed test? | Above 95% | Checked weekly per module |
| **Auto-approve rate** | What goes through without a person? | 60% | 22, 34, 48, 61% |
| **Escape rate** | What slips through? | Under 3% | 0.3% |
| **Merge queue wait** | How long does finished work wait? | | Yellow: 4.2 hours |

Measure ITS **per module**. A high value points to missing context, unreliable tests or work that is too hard.

#### 10.7.2 The metric nobody tracks, and everybody needs
**Cost per feature:** everything needed to deliver something customers notice, across all pull requests. Marcus linked pull requests to tickets and tickets to features. The average was $340 in AI infrastructure. After that, the VP stopped asking about the number of pull requests.

### 10.8 What remains when AI writes all the code?

The book began by asking whether AI makes developers faster. The answer was a Ferrari engine in a Fiat 500: the engine works, the chassis doesn't. The rest of the book was about the chassis. But if agents do everything, what is left for the team?

#### 10.8.1 What doesn't change
Code was never the goal but the receipt for understanding. Something is lost if you no longer write it yourself, and the authors honestly say they don't know what that will do to new developers.

What AI can't do is decide whether something should exist, whether the trade-off is right, and whether the question was the right one. Speed makes that weigh more: a mistake spreads in an afternoon. A convention that is 90% clear is fine for one person. With a hundred agents, it gives you ten that do something different.

#### 10.8.2 The tech lead's job, rewritten
The tech lead used to have influence as the best programmer. Now it comes from designing the system in which agents work: context, boundaries, checks, approval rules. That can feel like a demotion, "trading a scalpel for a clipboard". But it is harder, the feedback takes weeks instead of seconds, and the effect lasts longer.

#### 10.8.3 The uncomfortable truth about this book
Tools, prices and model names go out of date, partly even during writing. What stayed the same:
- context is infrastructure
- checking is the bottleneck, not making
- costs accumulate, visibly and invisibly
- the structure of the codebase is the product
- **judgment can't be automated**

#### 10.8.4 Your Monday morning
1. Open your most active repository.
2. Write an AGENTS.md of twenty lines. If you can't, that is your first finding.
3. Time your CI. Over 10 minutes: start with 10.3.
4. Count how many reruns changed their result last week. Over 5%: 10.4 comes first.
5. Write down the name of your dead project.
6. Look at the last three agent pull requests. More than three rounds points to thin context.
7. Compare how many pull requests were merged with how many a person read.

### Summary in brief
- Agents fail in teams through missing connections, not a lack of intelligence.
- An honest dependency graph shows the way and the blast radius.
- Give agents a closed, fast environment and a limit on attempts.
- First honest tests, then fast tests.
- Turn review knowledge into rules, and extend automatic merging on evidence.
- Measure delivered value, not activity.
- The advantage lies in the system around the model. Judgment remains your work.

### My notes and questions
- 

