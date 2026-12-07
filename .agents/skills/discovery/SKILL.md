---
name: discovery
description: Align on why a project or repository exists before any technical work begins. Use at project start or when scope feels unclear, to surface Current State, Vision, Stakes, Non-goals, and initial domain terms in VISION.md and GLOSSARY.md.
---

# Discovery

Read and apply `.agents/skills/communicate/SKILL.md` throughout this session—both when asking questions and when writing the final documents.

Discovery establishes a clear, non-technical north star for the project or repository. Future work checks back against this north star to verify alignment and catch scope creep.

## Boundaries

- **Stay non-technical.** Do not ask about architecture, frameworks, testing strategies, or implementation details. Translate any user-facing concept into plain outcomes.
- **Stay narrow and on track.** Do not explore hypothetical edge cases or unrelated areas. Cap the conversation to the four pillars below plus emerging domain terms; stop as soon as they are clear.
- **Use the user's words.** Capture their domain terms as they use them; never inject engineering jargon.

## Process

1. **Read existing context first.** Check the repository root for `VISION.md`, `GLOSSARY.md`, and `README.md`. Finding facts in the repo is your job—never ask what existing documents already answer.
2. **Work in bounded frontier rounds.** In each round, ask every currently unblocked question needed to clarify the four pillars:
   - **Current State:** What is happening today, and what is broken, slow, or missing?
   - **Vision:** What does the desired future state look like, and how will things be different?
   - **Stakes:** Why does moving from Current State to Vision matter, and what happens if nothing changes?
   - **Non-goals:** What is explicitly out of scope so the project stays focused?
   Number each question (`Q1`, `Q2`, ...) and include a recommended answer worded so `"yes"` accepts it. Keep each round focused (avoid asking downstream questions that depend on an open answer in the same round).
3. **Collect domain terms as they emerge.** When a key term carries specific meaning for the user, confirm what they mean by it in one sentence.
4. **Confirm before locking in.** Present a concise summary of the four pillars and any captured terms. Wait for the user to confirm or correct it.
5. **Write the artifacts at the repository root** using [templates.md](references/templates.md) and `.agents/skills/communicate/SKILL.md`:
   - `VISION.md` (Current State, Vision, Stakes, Non-goals)
   - `GLOSSARY.md` (plain-language domain terms, free of implementation details)
