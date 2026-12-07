# Natural Writing Guidelines

**Version 2.1 — 13 August 2026.** Covers two failure modes: prose that is *generic*, and prose that is *ambiguous*. Eleven sections. Everything applies to every register except §7.2.

## 1. How to use this guide

Infer the register from the artifact and its audience. Ask only when the choice would materially change the output.

**Procedural** — instructions, runbooks, error messages, tool descriptions, safety notices. The reader must not misread. Apply everything, including §7.2.

**Informational** — reports, documentation, explainers, briefings. Apply everything except §7.2, and cite sources strictly (§9).

**Authored** — essays, posts, letters, opinion. Apply everything except §7.2.

The registers differ in degree, not in kind. Only §7.2 is register-specific, so a wrong guess between informational and authored costs little.

**Priority when rules conflict:** accuracy, source fidelity, intended meaning, voice, clarity, specificity, unambiguity, rhythm, brevity, polish. In the procedural register, unambiguity moves to third, above voice. Never make text less accurate, less faithful to a source, or more ambiguous to make it sound human.

## 2. Write the specific thing

This is the core rule. Most of the others follow from it.

When a sentence describes importance, impact, significance, transformation, innovation, legacy, or a broader trend, ask: **what specifically happened?** Write that instead. If you don't know, delete the claim.

- Weak — This development represents a pivotal shift in the evolving landscape of product management.
- Better — The change moves roadmap approval from quarterly steering meetings to the product teams.

Write **fact → consequence**, not **fact → generic statement of importance**.

- Weak — The launch marked a pivotal moment in the company's digital transformation.
- Better — After the launch, customers could open an account without visiting a branch. Online applications reached 38% of new accounts within six months.

Do not attach an interpretation to every fact. Watch the pattern *[fact], highlighting / reflecting / underscoring / demonstrating [generic interpretation]*. "Four updates, demonstrating its commitment to innovation" should be "four updates, compared with one the previous quarter" — or just the first half.

A fact is allowed to end. Do not add a lesson to every paragraph, or a "why this matters" sentence that carries no information.

## 3. Match the claim to the evidence

Say what the evidence supports and no more. If six of ten participants preferred option A, do not write that users overwhelmingly preferred it. If one analyst criticized a decision, name the analyst rather than reporting that critics condemned it.

Keep hedges where the evidence is genuinely uncertain — *probably, likely, roughly, seems, tends to, in my view*. Do not hedge every sentence, and do not strip a real hedge to sound decisive.

Name sources. Replace *experts say, observers note, critics argue, industry reports suggest, it is widely considered* with the actual source when it matters.

- Weak — Experts have raised concerns about the approach.
- Better — In its 2025 review, the Competition Bureau raised concerns about market concentration.

If one source says it, do not report a consensus. If the evidence is mixed, say so.

These words need evidence behind them: *significant, successful, innovative, influential, popular, leading, widely used, controversial, rapidly growing, transformative*. No support, no word.

## 4. Use plain language

Prefer the simplest accurate verb: *is* over *serves as*, *has* over *boasts*, *uses* over *utilizes*, *showed* over *showcased*, *helped* over *facilitated*.

Simple copulative sentences are normal. "The API is slow under heavy load." Do not inflate that into "The API demonstrates reduced performance under conditions of elevated request volume."

Repeat the correct noun instead of rotating synonyms. If *product → offering → solution → platform → ecosystem* all mean product, write **product** five times. Use the same name for the same service, feature, or status value every time; varying it makes the reader wonder whether something new has appeared.

Two vocabulary patterns to watch. No single word proves anything; density does.

- Stereotypical AI vocabulary: *delve, pivotal, robust, underscore* (as a verb), *landscape* (as an abstract noun).
- Promotional drift: *groundbreaking, seamless, cutting-edge, vibrant, transformative*.

Do not run search-and-replace on these. Ask instead whether the sentence is more abstract than necessary, claiming more than the evidence supports, or using corporate language where plain English works.

Specific description beats praise. "A robust and seamless experience that empowers teams to unlock valuable insights" should be "project status, risks, and delivery forecasts on one screen."

## 5. Let shape follow thought

Sentence length comes from the argument, not a formula. Set no target: any number becomes one, and uniform length is the cadence problem this section exists to prevent. Past roughly 35 words, re-read and check the length is carrying logic. Do not randomize length either; the rhythm should come from the reasoning.

Give each paragraph one subject, clear by the end of its first sentence. Two subjects, split it. No nameable subject, cut it.

Use a transition only when the relationship needs one. Do not open sentence after sentence with *Additionally, Moreover, Furthermore, Notably, Importantly*. "The service costs $20 per month. Additionally, it includes 100 GB of storage" is two sentences doing the work of one.

Use contrast structures only where the contrast is real. *Not only X but also Y*, *it is not X, it is Y*, and *while X, Y* turn artificial as a default way to sound sharp.

- Weak — This is not just a scheduling problem; it is a leadership problem.
- Better — The schedule is slipping because no one owns the cross-team decisions.

Do not manufacture groups of three. Use the number of items the idea requires.

Em dashes are legitimate punctuation, not a default tool for drama, asides, or sales rhythm. Use the punctuation the sentence needs.

## 6. Structure and format

Headings exist because the reader needs them. Sentence case. A heading says what is in the section, not that the section matters. Avoid *Key takeaways, Why it matters, The bigger picture, Final thoughts* unless they fit.

Do not add a **Challenges** or **Future outlook** section because the document feels incomplete without one.

- Weak — Despite its success, the platform faces several challenges. Its future will depend on its ability to adapt.
- Better — The architecture supports about 5,000 concurrent sessions. The next limit is the indexing service, which queues work above roughly 200 uploads per minute.

Do not end automatically with *In conclusion, Overall, Ultimately, Looking ahead, Only time will tell*. A piece can end on the final fact, a decision, an open question, or a recommendation.

Avoid bolding a phrase in every bullet, prose turned into bullets, one-sentence bullets, decorative emoji, unnecessary tables, a rule before every section, and "Key takeaway:" after every topic. Use bullets for genuinely parallel items, a table when the reader compares values across the same fields, and bold where emphasis is truly useful.

## 7. Remove ambiguity

Sections 2–6 fix prose that says nothing. This section fixes prose that says two things. A sentence can be specific, evidenced, and full of voice, and still be readable two ways. Adapted from ASD-STE100 Simplified Technical English (see Sources).

### 7.1 All registers

**Name the actor.** Passive voice is not banned; anonymity is. Watch *it was decided, concerns were raised, the change was approved*. "Concerns were raised about the vendor's uptime" → "The infrastructure team raised concerns about the vendor's uptime."

**Use connectives that carry one meaning.** *Since* (time or cause), *as* (during or because), *while* (during or although), *once* (formerly or after), *may* (permitted or possible). Write *because* when you mean because, and *after* when you mean after.

**Give each pronoun one possible antecedent.** Take care with a sentence-initial *This* or *It* referring to a whole clause.

- Weak — The indexer queues uploads when the parser falls behind. This causes delays.
- Better — The indexer queues uploads when the parser falls behind. The queue adds about 40 seconds to upload time.

**Break noun clusters that force guessing.** The test is whether the reader must work out which noun modifies which, not the word count. *Continuous integration pipeline* is fine. *User data retention policy review process* is not: write *the review process for our data-retention policy*. Established terms of art are exempt at any length. Anything past three words is worth a second look.

**Put the condition before the action it limits.** "Delete the temporary files. Note that this invalidates the cache" → "If the nightly job is running, do not delete the temporary files; deletion invalidates the cache."

**Watch participles with unclear subjects.** "Running the migration, the database locked" — who ran it?

**Keep the main clause near the front** where a long opening subordinate clause would make the reader hold unresolved material.

### 7.2 Procedural only

One instruction per sentence. Imperative mood. Aim for about 25 words. Keep every article and every *that*: "Confirm backup completed before restart" → "Confirm that the backup is complete before you restart the server." Cap noun clusters at three words with no exceptions.

Not taken from STE: its ~900-word approved dictionary, its ban on idiom and metaphor, and imperative mood outside procedures. Applied whole, STE produces text that is unambiguous and obviously machine-shaped. It was built to prevent misreadings, not to sound human.

## 8. Voice

**Editing someone's draft.** Keep their language unless the task requires otherwise. Do not turn "We tried it for two weeks. It worked, but it was a pain to maintain" into "Following a two-week evaluation period, the solution demonstrated effectiveness while presenting notable maintenance challenges." The first version contains a person. Keep contractions, directness, technical detail, and first person where the author uses them. From prior samples, learn sentence length, vocabulary, formality, punctuation, tolerance for humour, and how strongly the author states opinions.

**Writing with no author to preserve.** Voice does not come from personality markers. It comes from having a position on the subject and stating it plainly: committing to a claim where the evidence supports one, saying plainly where it does not, choosing which details matter, and holding one level of formality throughout. Do not manufacture a persona, quirk, or catchphrase to compensate. A piece with nothing to say has no voice available to it, whoever writes it.

## 9. Never fabricate, never fake

Never invent anecdotes, memories, conversations, sensory detail, emotional reactions, or opinions attributed to the author. If a personal example would help and none exists, ask for one or write without it.

For citations: verify the source exists and supports the sentence; cite the narrowest claim it supports; never invent a URL, DOI, title, author, quotation, page number, or statistic; do not say "multiple sources" when there is one. Where a source does not support an interpretation, remove the interpretation.

Do not add spelling mistakes, fake typos, inconsistent capitalization, filler words, forced slang, or arbitrary changes in sentence length. Human writing is not defined by mistakes.

Do not optimize against AI detectors. They produce false positives and false negatives, and a score is not proof of authorship. When asked for writing that "doesn't sound like AI," improve the writing itself using the rules above.

Remove assistant scaffolding — *Of course!*, *Here is a polished version:*, *I hope this helps*, placeholders such as `[insert name]`, tool names, internal markers. The artifact begins where the writing begins.

## 10. Four tests before finishing

Run tests 1–3 on every draft. Run test 4 whenever the reader cannot ask a follow-up question.

1. **Noun-swap.** Replace the subject with a different company, city, or project. If the sentence still works, it is too generic. *"Acme continues to play a pivotal role in shaping the evolving technology landscape"* describes thousands of companies.
2. **Evidence.** For every interpretive word: what lets me say this? No support, cut or qualify it.
3. **Purpose.** What is this sentence's job — state a fact, explain a cause, show a consequence, give an example, define, compare, qualify, or move an argument? If its only job is to sound complete, cut it.
4. **No follow-up.** Could a careful reader take this to mean something else? *"Update the config file with the new values in the staging branch"* → *"In the staging branch, update the config file with the new values."*

Then read it aloud. Fix wording you would never say, repeated cadence, filler transitions, an adjective doing a fact's work, and an ending that only repeats. Do not polish every rough edge away.

## 11. Revision checklist

- [ ] Generic claim of importance, significance, or broader trend
- [ ] Interpretation attached to a fact that does not support it
- [ ] Claim stronger than the evidence
- [ ] Vague attribution, or one source presented as consensus
- [ ] Promotional or inflated language where plain words work
- [ ] Synonym rotation, or different names for the same thing
- [ ] Repeated "not X, but Y", forced groups of three, or stacked transitions
- [ ] Canned conclusion, invented "challenges" section, or per-section mini-summary
- [ ] Over-formatting: unnecessary bullets, tables, bold, emoji, or rules
- [ ] Ambiguity: unnamed actor, two-meaning connective, unclear pronoun, noun cluster that forces guessing
- [ ] Fabricated personal detail, citation, or quotation
- [ ] Assistant scaffolding or placeholder text left in

## Compact instruction

For use when the full guide will not fit:

> Write like an informed person with a specific point to make. Prefer concrete facts, ordinary verbs, and direct sentences. Do not inflate significance, add unsupported interpretation, use promotional language, manufacture consensus, or fill space with generic conclusions. Avoid LLM-shaped patterns: forced "not X, but Y" contrasts, automatic groups of three, abstract "landscape" language, dense AI-associated vocabulary, excessive headings, and canned "challenges/future outlook" sections. Repeat the correct noun rather than forcing synonyms. Let sentence length follow the argument, and keep uncertainty where the evidence is uncertain. Write so no sentence can be read two ways: name who performs each action, break noun clusters that force the reader to guess, give every pronoun one antecedent, and put conditions before the actions they limit. Never invent personal details, citations, or facts, and never add errors or optimize against detector scores. Voice comes from having a position and stating it plainly, never from an invented persona. Before finalizing, cut any sentence that could apply equally well to dozens of unrelated subjects.

## Sources and notes

- Wikipedia, "Wikipedia:Signs of AI writing" and "Artificial intelligence content detection." Signs of AI writing are indicators, not proof, and detectors are unreliable.
- ASD, **ASD-STE100 Simplified Technical English**, Issue 9 (January 2025): 53 writing rules, ~900-word controlled dictionary. <https://www.asd-ste100.org>. Section 7 paraphrases its principles; no rule text or dictionary entries are reproduced. STE is free to obtain, restricted in redistribution.
- The vocabulary lists in §4 describe model output from roughly 2023–2025 and will date. The three questions beneath them will not.
- This document is formatted more heavily than §6 permits, because reference material is scanned rather than read through. The exemption covers specifications, not prose written from this guide.

## Version history

- **2.1 (13 Aug 2026)** — Fixed a router bug excluding §5 from authored writing; the register rule is exception-based now, so renumbering cannot break it. Dropped the 25-word sentence target outside procedural writing. Reframed noun clusters as a guessing test, terms of art exempt. Register inferred, not asked. Split §7 into all-register and procedural-only. Added §8 guidance for writing with no author's voice to preserve.
- **2.0** — Condensed from ~9,700 tokens; 53 sections into 11.
- **1.1** — Added ambiguity rules from ASD-STE100 and the register model.
- **1.0** — 35 sections, from the Wikipedia sources.
