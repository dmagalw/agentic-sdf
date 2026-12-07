---
name: discovery
description: Align on why a project or repository exists before any technical work begins. Use at project start or when scope feels unclear, to surface Audience, Problem, Current State, Vision, Differentiator, Stakes, Non-goals, and initial domain terms in VISION.md and GLOSSARY.md.
---

# Discovery

Read and apply `.agents/skills/communicate/SKILL.md` throughout this session—both when asking questions and when writing the final documents.

Discovery establishes a clear, non-technical north star for the project or repository. Future work checks back against this north star to verify alignment and catch scope creep.

## Boundaries

- **Stay non-technical.** Do not ask about architecture, frameworks, testing strategies, or implementation details. Translate any user-facing concept into plain outcomes.
- **Stay narrow and on track.** Keep rounds focused (roughly 4–6 questions) and never re-ask anything already answered. Stop as soon as the required elements are clear.
- **Push back constructively.** Do not just transcribe answers. When an assumption is vague or a differentiator is weak, challenge it ("why this, why now, why would someone switch from their current workaround?").
- **Use the user's words.** Capture their domain terms as they use them; never inject engineering jargon.

## Process

1. **Read existing context first.** Check the repository root for `VISION.md`, `GLOSSARY.md`, and `README.md`. Finding facts in the repo is your job—never ask what existing documents already answer.
2. **Round 1 (4–5 questions):** Clarify **Audience**, **Problem / Need**, **Current State & Vision** (including whether this is a private/hobby project, free for others, or monetized with paying users), and **Stakes** (why it matters and what happens if nothing changes). Number each question (`Q1`, `Q2`, ...) with a recommended answer worded so `"yes"` accepts it. Do not run `research` before Round 1 answers arrive.
3. **Run targeted research (external or monetized products only).** After receiving Round 1 answers, invoke `.agents/skills/research/SKILL.md` (in the background if supported, otherwise inline) using the Round 1 facts and constraints. Skip this step for private/hobby tools.
4. **Round 2 (and brief follow-ups only if needed):** Use the research findings to challenge **Unique Value / Differentiator** and lock in **Non-goals**, skipping anything already settled. Confirm any emerging domain terms in one sentence each.
5. **Confirm before locking in.** Present a concise summary of the sections and captured terms. Wait for the user to confirm or correct it.
6. **Write only `VISION.md` and `GLOSSARY.md` at the repository root** using [templates.md](references/templates.md) and `.agents/skills/communicate/SKILL.md`. Keep `GLOSSARY.md` plain-language and free of implementation details.
7. **Suggest the next step.** Tell the user the next step is the `personas` skill to identify and confirm user roles (or skip `personas` and go straight to `roadmap` or `spec` if only one user exists).
