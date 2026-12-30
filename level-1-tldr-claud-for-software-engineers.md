# Claude for Software Engineers — Level 1 extract (TL;DR)

*Elton Stoneman, Mark Winteringham, Tomasz Lelek and Artur Skowroński, Manning, 2027. Personal study notes: a few sentences per chapter, written in my own words.*

**The book in one line:** a 120-page sampler of four chapters from three Manning books, going from a first Claude Code session, through staged planning with behavior-driven development (BDD) and AI-assisted unit testing, to agents running in a team's delivery pipeline, with one thread throughout: as AI writes more of the code, your job moves to specifying the work and checking the result.

## Chapters

1. **Getting started with Claude Code.** *(Claude at Work, ch. 5, Stoneman)* Claude Code works inside your repository with the same build, test and run tools you use, and no sandbox, so permission modes are the main protection; the author favors auto mode over approving everything by hand or bypassing checks. `/init` produces a CLAUDE.md that briefs every later session, then you scaffold the app, build a small first version of one service with the Superpowers skills and `/goal`, and complete it. You review through tests, running the app and exploratory checks rather than by reading every line.
2. **Planning and building in stages with BDD.** *(Claude at Work, ch. 6, Stoneman)* For work where you want more say, use plan mode to layer a strategy plan, a delivery plan of thin vertical slices, and an implementation plan per slice. Claude writes Gherkin scenarios first and stops for your approval, which puts your review time where changes are cheapest. Subagents, each with their own context, can write and cross-check plans in parallel even when the slices themselves must be built in order.
3. **AI-assisted testing for developers.** *(Software Testing with Generative AI, ch. 4, Winteringham)* Uses GitHub Copilot and ChatGPT, not Claude. Structured prompts make an LLM a stand-in pairing partner that questions a user story or lists risks in code, and in a Java test-driven development (TDD) example the unit checks act as the prompts that steer Copilot's production code. LLMs can also draft code comments and release notes, but repeated asking brings hallucinated risks, so you need to know when to take over.
4. **From autocomplete to agent fleets: the road to Continuous AI.** *(Vibe Engineering, ch. 5, Lelek and Skowroński)* Follows AI from autocomplete (blind to project context), to IDE agents (approval fatigue), to unattended agents in Git hooks and CI (silent failures), to orchestrated groups of agents (hard to debug and roll back). These are options to choose by task, but the operational maturity they need builds up step by step. Key controls: deterministic checks block while models only advise, shared AGENTS.md rules, handoff documents between agents, audit evidence, observability before orchestration, sandboxing, and vetting of AI-suggested packages.

## Good to know

- The chapters come from separate books, so they keep their original numbering (5, 6, 4, 5) and refer to earlier chapters and appendixes that are not included here.
- Chapter 3 shows its age: its tools and examples date from around 2023. The prompting and TDD ideas carry over better than the tool details.
