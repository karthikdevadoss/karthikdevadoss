# Karthikeyan Devadoss

**Senior AI Platform Engineer** · Berlin, Germany
Python · LLM agents · MCP · evals · AWS, on about 10 years of backend engineering (Java / Spring Boot) since 2016.

I build AI services that other people rely on, and I measure whether they work. Since early 2026 I have been one of a handful of engineers in the initial core AI team at NRG Energy, where I have worked since March 2022.

**[Live platform](https://agentic.karthikdevadoss.com)** · **[Flagship repository](https://github.com/karthikdevadoss/agentic-software-delivery)** · **[How I build with AI agents](https://agentic.karthikdevadoss.com/how-i-build)** · **[Build story](https://agentic.karthikdevadoss.com/build-story)** · **[AI radar](https://agentic.karthikdevadoss.com/ai-radar)** · **[LinkedIn](https://www.linkedin.com/in/karthikeyan-devdoss/)**

---

## Flagship: Agentic Software Delivery

A live AI agent platform that makes real changes to a real Java application. No change lands until a person approves that exact change.

| Try it | What you will see |
| --- | --- |
| [Ask the Codebase](https://agentic.karthikdevadoss.com/ask-codebase) | Answers from permission-filtered retrieval over the real repository, with sources and an OpenTelemetry trace of each answer |
| [Workbench](https://agentic.karthikdevadoss.com/workbench) | The agent investigates and proposes a change, waits for a human approval tied to a content hash, then applies, tests, deploys and verifies it |
| [Evals](https://agentic.karthikdevadoss.com/eval) | Seven labelled suites, including a prompt-injection red team, that fail the build when a score drops below its threshold |
| [AI Usage](https://agentic.karthikdevadoss.com/ai-usage) | AI cost and value: cost per verified result, with metered spend kept apart from subscription usage (visitors see labelled demo data) |

Under the hood:
- one budgeted model gateway with rate limits and a kill switch, failing closed (Postgres, advisory lock);
- a LangGraph workflow that survives a crash;
- an MCP server with scoped bearer auth;
- a GitHub knowledge pipeline;
- a Postgres event ledger with versioned pricing;
- the prompt-injection red team also runs as an Inspect AI task in CI.

Start with the **[code tour](https://github.com/karthikdevadoss/agentic-software-delivery#code-tour-for-reviewers)**: ten files to read in order, and the trade-offs behind each design decision.

### Built in numbers

Counted from git on 28 November 2026, for work since 8 September 2026:

| | |
| --- | --- |
| Commits on the main branch | 789, across 51 different days |
| Merged pull requests | 59, each gated by CI (16 required checks today) |
| Code | about 55,000 lines of Python, 20,000 of Java and 11,000 of JavaScript |
| Tests and evals | 176 test files and 7 evaluation suites |
| Design records | 152 documents: decisions, lessons and incident write-ups |

Most of this code is written by Claude Code, an AI coding agent, working under my direction. The rules it works under are kept in the repository:
- a test counts only after it has been seen failing;
- skipped is not passed;
- a reviewer agent with no write access checks risky changes;
- every session's token cost goes into the same ledger as the platform's own calls.

[What those checks caught →](https://agentic.karthikdevadoss.com/how-i-build)

The full **[build story](https://agentic.karthikdevadoss.com/build-story)** shows the week-by-week history, which AI did what (Claude Code implements, ChatGPT reviews, Grok plans, I approve), what it cost with every figure's source, and the rework that made it better.

---

## How I use AI in engineering

AI does the work where reasoning and generation add value: interpreting requirements, investigating a repository, planning, writing candidate code, diagnosing incidents and summarising evidence.

It is **not** the authority for authorization, test results, deployment truth, business rules or cost arithmetic. Those are decided by deterministic code, runtime evidence and a person's approval where it matters.

---

## Experience

- **NRG Energy** (USA; 5+ million retail customers), Senior Backend Developer, March 2022 – present. Core AI team since early 2026.
- **Blue Cross Blue Shield Association**, Java Developer Consultant, June 2019 – March 2022.
- **Marsh**, Java Backend Developer, December 2016 – June 2019.
