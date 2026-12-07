---
name: personas
description: Identify and confirm the user and operator personas before scoping a roadmap or feature spec. Use after discovery for multi-role products to produce PERSONAS.md at the repository root.
---

# Personas

Read and apply `.agents/skills/communicate/SKILL.md` throughout this session.

Personas anchor roadmap and spec decisions around real users and operators rather than abstract "users." Skip this skill for single-user scripts or small internal tools where one obvious user exists.

## Process

1. **Read existing context first.** Read `VISION.md`, `GLOSSARY.md`, and `PERSONAS.md` (if present) at the repository root. Never ask what those files already answer.
2. **Draft candidate personas.** Identify every distinct role implied by `VISION.md` (for example, paying customer, contributor, recipient, or administrator) using [template.md](references/template.md). Include demographics only when relevant to product decisions.
3. **Run one short confirmation round.** Show the draft personas and ask a focused set of numbered questions (`Q1`, `Q2`, ...) with recommended answers worded so `"yes"` accepts them:
   - Confirm whether any persona is missing, merged, or misclassified across **Primary**, **Secondary**, and **Later**.
   - Challenge unclear motivations, adoption blockers, or drop-off points.
4. **Write `PERSONAS.md` at the repository root** using [template.md](references/template.md) and `.agents/skills/communicate/SKILL.md`. Update `GLOSSARY.md` if new role terms were settled.
5. **Suggest the next step.** Tell the user the next step is the `roadmap` skill to break `VISION.md` into prioritized MVP features (or go straight to `spec` for a single-feature task).
