---
name: uneven-u
description: Use when prose feels dense or choppy; rewrite to uneven U.
version: 1.0.0
author: Hermes (hardcoder profile)
license: MIT
metadata:
  hermes:
    tags: [writing, editing, structure, prose]
    related_skills: [writing-shape, writing-beats, writing-for-agents]
---

# Uneven U

Shape for prose that flows, after Eric Hayot's *The Elements of Academic Style*: every unit of
text — paragraph, section, chapter, whole document — moves **wide → close → wide**. It stages the
concepts, descends to verifiable detail, then pulls back out to a claim wider than where it
started. The shape is fractal: the same motion at every level of resolution.

Diagnosis it encodes: choppy prose is prose stuck at one altitude, or prose that stopped at the
floor. Dense prose that "has good points but readers get lost" is almost always a hit-and-run:
evidence dropped without a pullback.

## When to Use

Trigger on any of these:

- A draft exists and the author says it feels dense, choppy, flat, or "readers get lost even though
the points are good".
- The author asks to restructure, tighten, or reflow prose at paragraph, section, or document scale.
- The author hands over raw notes and wants an article out of them (mode C).
- The author asks "does this flow?" — answer by labelling levels, not by taste.

Do **not** use it for line-editing word choice, for fiction, or for copy whose job is persuasion by
rhythm rather than by argument.

## The five levels

Labels are relative *within* a unit, not absolute. Sentence counts vary.

- **L5 — widest frame.** The largest claim the unit's evidence could support: the world the whole
document lives in. Legitimate in exactly two places (see *The seam*): the opening of a large unit
that must first establish *where we are*, and the outermost pullback. As a paragraph opener it is
the failure mode this framework warns about — so abstract it gives the reader no purchase, “vague,
plausibly deep, actually empty”.
- **L4 — staging (1–3 sentences).** Hands the reader instructions for interpreting everything that
  follows: which concepts are in play, what slot the details will drop into. Not a topic label, not
  the full thesis — a hint that promises a payoff. Test: read only the L4 and ask *what point does
  this ask me to anticipate?*
- **L3 — push in (down) / consolidation (up).** Going down: opens the L4 statement, defines its
  terms, sets up the example, brings the background that makes the descent legible. Coming back up:
  says what the evidence *adds up to*, and is the natural place to meet a counter-reading.
- **L2 — establishing shot.** Prepares the reader for specific evidence: what the coming example is
  an example *of*, a quick gloss of what it will show, the signal that detail is imminent (“for
  example”, “in one case”). Without it the reader is jerked from concept to datum.
- **L1 — close-up.** The raw evidence: data, quote, code, measurement, incident. No evaluation, no
  meta-commentary, no “strikingly”. This is the only part the reader can verify for themselves, so
  keep the author out of it.

## The shape

Down: `L4 → L3 → L2 → L1`. Up: `L1 → L2/L3 (pullback) → L4'`.

Two rules carry most of the effect:

1. **Never end at L1.** A statistic dropped and abandoned is a *hit-and-run quotation* (Graff &
   Birkenstein): the reader has no idea what to do with it.
2. **Exit wider than entry.** The closing claim sits at the opening's altitude but carries more
   weight — usually an implication or consequence. If the last sentence is narrower than the first,
   the unit is a list, not an argument.

## The seam: where L5 belongs

A well-built exit **is** the enclosing unit's L4. That double duty is the fractal mechanism: the
section's closing claim becomes the frame the next section opens with, and a paragraph's exit
becomes its section's staging sentence.

So do not hunt for an L5 inside a paragraph. Write the exit at the altitude the evidence earns —
usually L4′ — and let L5 appear only where units meet:

- **Document or chapter opening** — establish the world before narrowing into it. Rare, and only
  when the reader needs orientation this broad; most documents still open at L4.
- **Outermost pullback** — the end of the largest unit, where the claim projects beyond what this
text proved: an implication, a cost, a decision it forces on the reader.

Test: if a sceptic could check the exit sentence using only the evidence in this unit, it is L4. If
it follows from that evidence but cannot be checked with it, it is L5 — and then it must be carried
by the parent unit (or by the document's own warrant), or it is overreach.

## Modes

### A. Rewrite (default — do not ask)

Use when a draft exists and contains both a claim and at least one piece of evidence.

1. Read the whole draft first; find units and their boundaries.
2. Label every sentence with its current level. Note consecutive same-level runs (those are the
   flat stretches) and what is missing at each end.
3. Rewrite in place: keep the author's claims, terminology, voice and language; supply the staging,
   the transitions and the pullback; move existing evidence into L1 position; strip evaluation out
   of L1 sentences and put it in L2/L3 where it belongs.
4. Add no new claims and no new evidence. Do not soften or harden assertions.
5. Output the rewrite, then a changelog: per unit, the L4 it now opens with, what was demoted to
   L1, and the pullback sentence.

### B. Interview (only when components are missing)

Ask *before* writing only if one of these is absent and cannot be inferred from the draft:

- **Frame** — what should the reader believe at the end, and what should they be made to anticipate
  at the start? (*“What are you trying to frame?”*)
- **Context** — what conversation is this entering: what does the reader already know, what are they
  sceptical of, what would make this land as new? (*“What's the context?”*)
- **Unit** — what is being restructured: one paragraph, a section, the whole document; where does it
  start and stop?
- **Evidence** — what can the reader verify for themselves, and where is it?

Ask at most four questions, in one message, in that order, and state what you already inferred so
that the human corrects rather than re-explains. If only the frame is missing, ask only the frame
question and rewrite the rest.

If evidence is missing but the frame is clear: rewrite anyway, inserting explicit placeholders
`[[EVIDENCE: one sentence on what the reader would need to see]]`, and list them at the end.
Placeholders are the honest failure mode; fabricated data is not.

### C. From notes

Cluster raw fragments by the claim each supports; each cluster becomes a unit; apply the shape within
it. Interview only for clusters that have no evidence.

## Self-check before delivering

1. Does the first sentence hand out a puzzle rather than a label?
2. Is there at least one L1 sentence a sceptic could check themselves?
3. Does the last sentence pay off the opening at the same altitude or higher?
4. Any three consecutive sentences at one level with no descent? Fix it.
5. Does any L1 sentence carry evaluative language? Move it up to L2/L3.
6. Fractal check: if this is a section, is the lead-in itself staged, and does the section end on a
   claim at least as wide as its opening?
7. Altitude check: does the closing sentence claim only what this unit's evidence bears — or, if
   wider, is that claim handed up to the parent unit rather than dropped?
8. Spoken pass: if the listener missed the middle, could they still state the claim? If not, the
   frame was not repeated and the pullback was not signalled.

## Worked example

Brian Arthur, *Increasing Returns and the New World of Business* (HBR, 1996; edited by Cormac
McCarthy) — one paragraph, all levels:

- **L4:** “we can say more accurately that service industries are a hybrid.” Primes “hybrid” as the slot.
- **L3:** “From day to day, they act like bulk processing industries. But over the long term,
  increasing returns will dominate, even though their destabilizing effects are not as pronounced as
  in high tech.” Unpacks the hybrid into its two halves.
- **L2:** “The US airline business, for example, processes passengers day to day. So it seemed in
  1981 that deregulation should enhance competition as it normally does under diminishing returns.”
  Establishes what the coming data is evidence *of*.
- **L1:** “a steady decline in large carriers from 15 airlines in 1981 to approximately six at the
  present.” Numbers only.
- **Pullback:** “Some routes have become virtual monopolies with resulting higher fares. None of this
  was intended, but it should have been predicted given increasing returns.” Back to L4, wider than
  entry, paying off the frame.

The paragraph is itself L1 evidence for the section containing it, whose L4 is “service industries
belong to both worlds, but their centre of gravity is crossing over.”

## Relation to story-structure frameworks

Macro-beat frameworks (Save the Cat, problem–agitation–solution, hero's journey, ABT) sequence a
whole piece; the uneven U is the *resolution* shape **inside** each beat. Compose them: pick a macro
structure, then run the U within every beat, and let the outermost L4′ carry the bookend.

Two warnings when borrowing from storytelling/copywriting material:

- **“Establishing shot” is a false friend.** There it means orienting the audience to the world (L4,
  or L5 at a document opening). Here L2 means the sentence that says what the coming *evidence* is an
example of. Different altitudes, different sentences.
- **Hook and L4 pull opposite ways.** A hook wants withheld information; an L4 wants disclosed
  structure. Hook the document, stage the unit — don't try to do both in one sentence.

## Speech and delivery

The shape is temporal, so it survives the move to speech — film editing is this framework's own
metaphor. What changes is that the listener cannot rewind: every level must be more explicit, and
every seam must be audible rather than typographic.

What transfers:

- The same descent and return: frame → set up → **one** concrete instance → pull back (“which is why
  …”).
- **One U at a time.** Working memory holds a single descent. Never nest Us inside one spoken
  paragraph, however natural that is on the page.

What changes:

- **The L4 says itself twice.** Once as the frame, once in the pullback, in nearly the same words.
  Repetition is a defect in prose and a service in speech.
- **Mark the seams aloud.** Going down: “let me give you one example”. Coming up: “and that's the
  reason …”, “so what that means for you is …”. Without the marker the listener files the evidence as
  trivia and moves on.
- **One number per descent, ideally a contrast pair.** “15 carriers in 1981, six today” lands;
  “88 milliseconds and 19 microseconds” does not.
- **Talks split the levels across channels.** Slide title = L4 (a claim, never a label: “Service
  industries are a hybrid”, not “Service industries”); voice = L3/L2; chart or photo = L1; the
  closing sentence must return to the title or the title was a lie. A deck of labels has no L4
  anywhere, which is why such talks feel like a list read aloud.
- **Budget about a minute per U** at normal speaking pace. Longer means two Us, or an L1 that has
  turned into a tour.
- **Q&A:** answer at L4, drop to exactly one L1, return to L4. Never end on the data.

Where it does **not** apply: negotiation, conflict, rapport, humour, consolation. Those run on
frame-and-shared-ground, not claim-and-evidence; forcing the U into them reads as mechanical or
manipulative.

## Pitfalls

- **Opening at L1** — data first, no staging; the reader has nowhere to put it.
- **Staying at L4** — abstraction with no descent; reads as vague, plausibly deep, actually empty.
- **Hit-and-run quotation** — evidence dropped, no pullback.
- **L1 polluted with evaluation** (“clearly”, “strikingly”) — tells the reader what to think instead
  of letting them check.
- **Exit narrower than entry** — the unit shrinks instead of building.
- **Applying it too visibly** — the levels are a diagnostic, not a fill-in-the-blank template. L3 may
  be two sentences, L2 three, L1 a whole paragraph if it is one incident.
- **Interrogating a complete draft** — if claim and evidence are both present, rewrite and report
  inferences instead of asking.

## Sources

- Eric Hayot, *The Elements of Academic Style* (Columbia UP, 2014) — the “uneven U”.
- Graff & Birkenstein, *They Say / I Say* — “hit and run quotation”.
- Camera-shot gloss (wide / establishing / close-up) and the level numbering: William Fitzpatrick,
  “The ONLY Structure You Need to Write Any Paragraph” (2026).
