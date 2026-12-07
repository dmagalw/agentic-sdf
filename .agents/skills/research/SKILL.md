---
name: research
description: Investigate a market, product, or technical question against current external sources instead of relying on model memory. Use when the user asks to research something, or when another skill needs verified facts to ask better questions.
---

# Research

Read and apply `.agents/skills/communicate/SKILL.md` to all findings. Never rely on model memory alone for current products, pricing, APIs, or market state.

## Execution

- **If another skill invokes this** (for example, `discovery` checking competitors), run in the background when the environment supports subagents; otherwise run inline and return the findings to the calling flow.
- **If the user invokes this directly**, run the research and present the findings concisely.

## Process

1. **Frame the question.** State the 1–3 specific questions to answer and what decision depends on them.
2. **Search current sources.** Use web search or primary documentation to gather facts. Prefer official product pages, pricing pages, docs, and primary sources over secondhand summaries.
3. **Verify before reporting.** Only state facts, features, prices, and limits directly observed in retrieved sources. Cite every claim with its source URL, and state explicitly when something could not be verified.
4. **Deliver actionable output:**
   - **Findings:** Concrete facts per alternative or source (who it serves, what it does, pricing/model, notable limits).
   - **Gaps & Opportunities:** Where existing options fall short relative to the user's problem.
   - **Pushback Questions:** 2–3 sharp questions the user or calling skill can use to test differentiation and assumptions.
