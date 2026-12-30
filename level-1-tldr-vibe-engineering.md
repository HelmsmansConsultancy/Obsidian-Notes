# Vibe Engineering — Level 1 extract (TL;DR)

*Tomasz Lelek and Artur Skowroński, Manning, 2026 (early-access edition, MEAP version 8). Personal study notes: a few sentences per chapter, written in my own words.*

**The book in one line:** a field guide to getting dependable software out of AI coding tools, built on the argument that generating code is now the easy part, so the engineer's work moves to specifying intent, supplying context, verifying results and owning the trade-offs.

## Part 1: From vibe coding to vibe engineering

1. **Building on quicksand: the challenges of vibe engineering.** Opens with real failures (hacked startups, wiped files, a deleted production database) to show what unverified AI code costs, including "trust debt": the saving is immediate and personal, while the cost lands later on the whole team. Vibe coding is fine for exploring; vibe engineering turns the result into owned code through a loop of vibe, specify/plan, task/verify, refactor/own, with an executable spec (such as a test suite) as the contract the AI must meet.
2. **Building a legacy modernization framework powered by Vibe Engineering.** Migrates a legacy JBoss sample app to Spring Boot and MongoDB with prompts: understand the app first, fill in missing tests, then move it in small, tested steps. The main trade-off is step size, which must be big enough to be useful but small enough for a person to review. Watch for LLMs building more than you asked for, and use ordinary refactoring tools where they do the job better.
3. **Context fabric: optimizing context for AI agents.** Many agent failures come from context that is missing, excessive, wrong or badly placed. Context engineering fixes this by choosing and structuring what the model sees, using the Model Context Protocol (MCP), skills and plugins, retrieval, to-do lists as anchors, and reasoning or self-checking prompts. The goal is a lasting layer of project knowledge that every new session can draw on.

## Part 2: Vibe engineering in practice

4. **LLM-driven data science.** Uses real medicine data to go from a question to a notebook, a price-prediction model and a deep learning risk classifier without hand-writing code. The danger is that bad data work fails quietly, with plausible charts and wrong numbers, so you check the parsing, understand the metrics, and set the precision/recall threshold to suit the business need.
5. **From autocomplete to agent fleets: the road to Continuous AI.** Follows AI from autocomplete, to IDE agents, to unattended agents in the terminal and CI, to orchestrated groups of agents. Each form has its own weakness (blindness to project context, approval fatigue, silent failures, hard debugging and rollback). Choose by task rather than novelty, and put shared AGENTS.md rules, audit evidence, observability and sandboxing in place as autonomy grows.
6. **A scientific approach for validating LLM-based solutions.** Builds a text-to-SQL service that hides the LLM provider behind its own API, then measures it against a benchmark dataset. Adding example queries to the prompt raises accuracy and cost, with diminishing returns: ten examples was the best balance in the authors' test. The same service is then switched between OpenAI and Gemini and deployed to Google Cloud Run.
7. **Vibe performance engineering: when assumptions mislead.** LLMs fall into premature optimization just as people do, and often add more complexity while doing it. Give them expected traffic, latency targets and data sizes, measure first to find the hot path (the code doing most of the work), and keep changes there. In the chapter's example, the LLM's caching solution beat the human one on average speed, but it chose higher memory use and a slower startup without pointing out the trade-off.

## Part 3: Engineering at scale

8. **Evaluation is king: how to trust code you didn't write.** Code now arrives faster than confidence in it, and AI-written tests tend to share the blind spots of AI-written code. The chapter climbs a ladder of checks: always-on static checks, tests that describe intent, adversarial methods (property-based, fuzz and mutation testing), contract and system tests, formal proofs, and production monitoring. Match the effort to how critical the system is; sometimes regenerating code is cheaper than debugging it.
9. **Economics of vibe engineering: cost optimization at scale.** The authors put the visible AI bill at only about 15% of the real cost; the rest is waiting, retries, context switching and quality problems. Start with habits (agent mode only for complex tasks, leaner context, a model suited to each task) before building infrastructure, and tune each workflow for latency, cost or quality. Local models suit simple edits, privacy and offline work, and quality needs regular checks because it erodes unnoticed.
10. **Your codebase is the bottleneck: code organization for the agent era.** Agents that work well in one repository struggle across a team's many services because none of them sees the whole system. The remedies build on each other: shared context (for example a monorepo), a dependency graph, fast sandboxed CI, trustworthy tests, automated review triage, and finally agents modernizing code overnight. Fix unreliable tests before speeding them up. What remains for people is judgment about what should exist and which trade-offs are right.

## Good to know

- This is an early-access version, so the text may still change before final publication.
- Chapter 5 also appears in the *Claude for Software Engineers* sampler, which already has extracts at levels 1 to 5 in this project.
- The hands-on examples mostly use Java and Spring with the Cursor IDE, plus Python notebooks in chapter 4. The authors stress that the approach is not tied to one tool.
