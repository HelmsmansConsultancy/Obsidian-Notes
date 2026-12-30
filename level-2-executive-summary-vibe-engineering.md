# Vibe Engineering: Level 2 extract (executive summary)

*Tomasz Lelek and Artur Skowroński, Manning, 2026 (early-access edition, MEAP version 8). Personal study notes: one paragraph and 4 to 5 takeaways per chapter, written in my own words.*

**The book in one paragraph:** A field guide to using AI coding tools without losing control of the result. Its argument is that generating code is now the easy part, so the bottleneck has moved to stating intent, supplying context, verifying output and owning the trade-offs. Part 1 defines the discipline and applies it to a legacy migration and to context engineering. Part 2 puts it to work in data science, agent automation, LLM validation and performance tuning. Part 3 scales it up: how to evaluate code you didn't write, what AI really costs, and how to organize a codebase so many agents can work in it. Most chapters follow the same shape: a common mistake, a fix, and the trade-off the fix brings.

---

## Part 1: From vibe coding to vibe engineering

### 1. Building on quicksand: the challenges of vibe engineering
The chapter opens with real failures: a startup attacked within days of launch, files lost by a command-line agent, a supply-chain attack through an AI-written pull request, and an agent that deleted production data. The shared cause is that a model carries out instructions without understanding consequences, and bigger models don't remove that. The answer is a loop that starts with free exploration and ends with specified, tested code that the team owns.

**Takeaways**
- Vibe coding suits exploration and prototypes; vibe engineering is the disciplined practice that turns them into production code.
- Developers misjudge their own AI speed-up. In a 2025 trial by the research group METR they were 19% slower but believed they were 20% faster, so measure instead of trusting the feeling.
- Trust debt is the hidden cost of unverified code: the saving is immediate and personal, the bill comes later and lands on others.
- The loop is vibe, specify/plan, task/verify, refactor/own. The key artifact is an executable spec, such as a test suite, written before the code.
- Tests only fix specification failures. The other half needs limits on what the agent may touch, where it runs and who signs off.

### 2. Building a legacy modernization framework powered by Vibe Engineering
A worked migration of a JBoss sample application to Spring Boot and then from a relational database to MongoDB, using Cursor and a series of prompts. The order matters more than the prompts: understand the app at a high level, agree on assumptions, secure the tests, then migrate layer by layer with one commit per logical step. It covers code only, not moving live customer data.

**Takeaways**
- Ask the LLM what the application does, how it is built and how it is deployed before reading the code yourself.
- Fill gaps in the tests and free them from the old framework first; they are the safety net for every later step.
- Aim for a middle step size: big enough to justify using AI, small enough for a person to review. "Apply a minimal set of changes" is a useful prompt constraint.
- When the LLM misses something, find the specific gap and put it in the next prompt instead of repeating the same one.
- Use IDE refactoring for mechanical work. The LLM's package rename left the project unable to compile.

### 3. Context fabric: optimizing context for AI agents
Of the reasons agents fail, bad context is the one you control most. It comes in four forms: too little, too much, wrong or outdated, and correct but badly placed. The chapter moves from hand-built prompts to tools that fetch context, then to managing long sessions and getting a model to question what it was given. The goal is a "context fabric": lasting project knowledge that every new session can use.

**Takeaways**
- An agent does not know what it is missing, so ask it to list what it needs to see before it writes any code.
- Label each piece of context with its role, and put the critical instruction at both the start and the end of a long prompt.
- The Model Context Protocol (MCP) connects agents to live sources such as design files and documentation. Skills package your team's own procedures and load only when needed.
- More is not better: accuracy falls as context grows, and too many connected tools cost tokens and add risk.
- For long work, keep specs, plans and notes in files and start fresh sessions. Ground self-checking in tests, because a model grading itself repeats its own blind spots.

---

## Part 2: Vibe engineering in practice

### 4. LLM-driven data science
Using a real dataset of about 250,000 Indian medicines, the chapter goes from open exploration to feature extraction, a price predictor and a deep learning classifier that flags high-risk drugs, all through prompts. The warning throughout is that bad data work usually still runs and produces believable charts, so you have to check it yourself. The models are for teaching only, not for medical use.

**Takeaways**
- Prefer real data to synthetic data, which is too clean and makes models look better than they are.
- Let the LLM explore first, then switch to specific business questions.
- Inspect extracted values: one look at the data and one extra prompt raised dosage extraction from 88% to 99% of products.
- Know what the metrics say. The price model stayed weak: a second attempt cut the average error by about 25% but explained less of the price variation.
- Choose the classification threshold by the cost of each mistake (missed risks or false alarms), and be suspicious of very good scores, which may come from data leaking between training and test sets.

### 5. From autocomplete to agent fleets: the road to Continuous AI
Follows a developer, Alice, from pasting code into ChatGPT to running groups of agents. Each stage fixes one problem and creates another: autocomplete can't see the project, IDE agents need constant approval, unattended agents fail silently, and agent teams are hard to debug. The stages are a menu to choose from by task, not a ladder where the newest option is best.

**Takeaways**
- Endless approval prompts turn oversight into a rubber stamp. A sensible policy is to allow reads automatically, pause before writes, and never auto-approve terminal commands.
- Attackers register package names that AI tools invent, so check that every suggested dependency exists and is trustworthy.
- Unattended agents need checks on what they produced, not just on whether they ran.
- Share team rules in AGENTS.md, but treat them as advice. Real enforcement comes from hooks, CI gates and sandboxes, plus a record of what agents actually did.
- Build monitoring before orchestration, and orchestrate only well-understood work that splits cleanly.

### 6. A scientific approach for validating LLM-based solutions
Builds a Spring Boot service that turns plain language into SQL, then measures its quality against BIRD, a public text-to-SQL benchmark. The service hides the LLM provider behind its own interface, and the test tool shows how accuracy and cost change as more example queries are added to the prompt.

**Takeaways**
- Put your own interface in front of the provider. Here, switching between Gemini and OpenAI took one configuration change.
- LLM output varies, so score it over a full benchmark instead of asserting exact answers.
- Keep benchmark answers out of the prompt examples, or the results are meaningless.
- More examples raised both accuracy and cost, with shrinking gains. Ten was the best balance in this test; twenty cost clearly more for little extra.
- Simple text comparison of queries is quick but blind to meaning, so know the limits of your metric. State security needs in the prompt too, such as using a secret manager for API keys.

### 7. Vibe performance engineering: when assumptions mislead
Repeats two performance exercises from one of the authors' earlier books, this time with an LLM, to see whether it makes the same mistakes as people. It does: asked to make a search multi-threaded, it produced four concurrent versions without asking how much data there was. Told that there were at most 10,000 accounts, it proposed a simple hash map that was far faster.

**Takeaways**
- Give expected traffic, data size and latency targets before asking for an optimization.
- Find the hot path first. In the example, one endpoint accounted for about 98% of the work, so improving the other would barely matter.
- Ask for standard tools. The LLM wrote more than 800 lines of measuring code where about 80 were enough.
- LLMs tend to suggest improvements everywhere, so measure first and share real numbers to keep changes focused.
- Its caching solution beat the human version on average and 99th-percentile response time, but it silently chose higher memory use and slower startup. Look for such hidden trade-offs.

---

## Part 3: Engineering at scale

### 8. Evaluation is king: how to trust code you didn't write
AI code arrives faster than people can check it, and it looks professional even when it is wrong. Using a small markup parser as the running example, the chapter works through layers of verification, from cheap checks on every change to formal proofs and production monitoring, and ends with how to choose among them.

**Takeaways**
- Benchmark scores for models say little about whether code is ready for production.
- Compilers and linters are essential but catch mistakes AI rarely makes. Tests written by the same AI share its blind spots, and high coverage can hide that.
- Write tests first and include them in the prompt, so they state your intent and not what the code happens to do.
- Adversarial methods find what you didn't think of: property-based testing, fuzzing, mutation testing (does your test suite notice planted bugs?) and comparing independent versions.
- Match the effort to the cost of being wrong. If a bug sits in code you don't understand, regenerating may be cheaper; after two failed attempts, rethink the prompt or the task.

### 9. Economics of vibe engineering: cost optimization at scale
Follows Marcus, a composite engineering lead, as his twelve-person team cuts its AI bill from $8,754 to about $1,400 a month without losing output. The larger point is that the bill is the small part: the authors estimate 85% of the real cost, as an upper limit, is waiting, retries, context switching and downstream bugs. Prices and model names here will date quickly; the order of steps should not.

**Takeaways**
- Don't optimize too early. If monthly AI spending is below two weeks of one engineer's cost, leave it alone.
- Start with habits: keep agent mode for multi-file tasks, trim rules files and context, match the model to the task, ask for shorter output, and batch work that can wait. These gave most of the savings with no new infrastructure.
- You can have two of low latency, low cost and high quality, so choose per workflow instead of using one setup for everything.
- Local models suit tab completion, simple edits, private code and offline work, not complex tasks. They rarely save much money.
- Quality slips slowly and unnoticed, so sample it regularly. Also drop workflows nobody benefits from: one meeting that did this saved more than months of technical tuning.

### 10. Your codebase is the bottleneck: code organization for the agent era
Agents that do well in one repository struggle across a team's many services. The chapter takes Marcus's team through six problems, where each solution exposes the next: missing system-wide context, finding the right code and predicting what a change breaks, slow CI, unreliable tests, overloaded reviewers, and old projects nobody dares touch. It closes with what is left for people: judgment.

**Takeaways**
- Give agents a view across services with a monorepo, or start with a cheaper "meta-repository" that documents how services relate.
- Make the build system's dependency graph complete and enforced, so agents can find the right code and test everything a change affects.
- Give each agent an isolated environment that matches CI, share build caches, and cap retries. In Marcus's team, a fourth attempt would never have solved what three had not.
- Fix unreliable tests before speeding up CI; fast wrong answers only waste effort sooner.
- Turn reviewers' unwritten rules into automated checks, sort changes by risk, and keep human review for the risky ones. Count iterations to success and cost per feature, not pull requests.

---

## Good to know

- This is an early-access version, so the text may still change before final publication.
- Alice (chapter 5) and Marcus (chapters 9 and 10) are illustrative characters. The book says outright that Marcus is a composite, so read his figures as examples, not benchmarks.
- The code examples mostly use Java and Spring with Cursor, with Python in chapters 4 and 8.
- Chapter 5 also appears in the *Claude for Software Engineers* sampler, which already has extracts at levels 1 to 5 in this project.
