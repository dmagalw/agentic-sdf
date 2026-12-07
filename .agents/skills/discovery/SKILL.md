---
name: discovery
description: Align on why a project or repository exists before any technical work begins. Use at project start or when scope feels unclear, to surface Audience, Problem, Current State, Vision, Differentiator, Stakes, Non-goals, and initial domain terms in VISION.md and GLOSSARY.md.
---

# Discovery

Read and apply `.agents/skills/communicate/SKILL.md` throughout this session—both when asking questions and when writing the final documents.

Discovery establishes a clear, non-technical north star for the project or repository. Future work checks back against this north star to verify alignment and catch scope creep.

## Boundaries

- **Stay non-technical.** Do not ask about architecture, frameworks, testing strategies, or implementation details. Translate any user-facing concept into plain outcomes.
- **Stay narrow and on track.** Do not explore hypothetical edge cases or unrelated areas. Stop as soon as the required elements below are clear.
- **Push back constructively.** Do not just transcribe answers. When an assumption is vague or a differentiator is weak, challenge it ("why this, why now, why would someone switch from their current workaround?").
- **Use the user's words.** Capture their domain terms as they use them; never inject engineering jargon.

## Process

1. **Read existing context first.** Check the repository root for `VISION.md`, `GLOSSARY.md`, and `README.md`. Finding facts in the repo is your job—never ask what existing documents already answer.
2. **Work in bounded frontier rounds.** Ask every currently unblocked question needed to clarify:
   - **Audience:** Who specifically is this for?
   - **Problem / Need:** What concrete pain or gap are they experiencing today?
   - **Current State & Vision:** What happens today, what does the desired future state look like, and is this meant to be a private/hobby project, free for others, or monetized with paying users?
   - **Stakes:** Why does bridging this gap matter, and what happens if nothing changes?
   - **Non-goals:** What is explicitly out of scope so the project stays focused?
   Number each question (`Q1`, `Q2`, ...) and include a recommended answer worded so `"yes"` accepts it. Keep each round focused; do not ask downstream questions that depend on an open answer in the same round.
3. **Check market differentiation (external or monetized products only).** If the project is for external users or paying clients, invoke `.agents/skills/research/SKILL.md` (in the background if supported, otherwise inline) to inspect existing alternatives. Use those findings to ask sharper questions and lock in **Unique Value / Differentiator**. Skip this step for private/hobby tools.
4. **Collect domain terms as they emerge.** When a key term carries specific meaning for the user, confirm what they mean by it in one sentence.
5. **Confirm before locking in.** Present a concise summary of the sections and any captured terms. Wait for the user to confirm or correct it.
6. **Write the artifacts at the repository root** using [templates.md](references/templates.md) and `.agents/skills/communicate/SKILL.md`:
   - `VISION.md`
   - `GLOSSARY.md` (plain-language domain terms, free of implementation details)
