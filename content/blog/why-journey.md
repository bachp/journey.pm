+++
title = "Why 'journey'"
date = 2026-08-25
weight = 2
description = "The naming story: why the primitive is called a journey — the round-trip requirement, the etymology, and a Swiss legal precedent running at national scale."
[taxonomies]
tags = ["naming"]
+++

The primitive's name has to carry two of the four artifact regimes at once — and, harder, it has to make the relationship between them obvious. Every artifact belongs to one of four types; the two the name has to carry are the Maintained artifacts that govern — their sum is the Product Definition — and the Provenance artifacts that explain, frozen at the return.

An explorer leaving a village shows what that pairing asks of a word. The village is the permanent, shared home that every return improves. The journey is the trip itself, with its departure, its adventure, and its return carrying goods and knowledge.

So the analogy fixes the *relationship* between the two, not just their names: journeys exist to improve the definition, and records exist to explain how the definition got its shape.

## The round-trip requirement

The name was chosen before the artifact model existed, and it fit well enough. The model turns the fit into a lock. The requirement is simple: **the primitive's name must promise a return that improves the departure point.** Very few candidate names do. Set the obvious candidates against it:

| Candidate | Why it fails |
|---|---|
| Task / ticket / issue | A unit of work to be disposed of. Completion is closure; nothing flows back. |
| Branch / PR | Names the code-half's plumbing, and is disposable by the methodology's own axiom (consensus never binds to code). |
| Epic | A big ticket: hierarchy without home; no return implied. |
| Quest | Strong on departure and adventure, but hero-centric — the world does not improve when the quest completes. |
| Expedition | Centers the outbound leg; an expedition may be one-way, with no implication that the home base is improved by what comes back. |
| Mission | Top-down assignment. Deliberation is not assigned: a mission has a commander, a journey has stakeholders. |
| Sprint | A time-box, not a unit of understanding — and the ceremony the methodology explicitly replaces. |
| **Journey** | Departure from home, adventure, return with gains. The home is part of the word's frame: a journey is defined by its round trip. An everyday word, zero jargon cost. |

Some of those names fail on the return, some on the home; the rest name something else entirely — plumbing, an assignment, a time-box. Journey is the one candidate in which the home is already part of the word — and an everyday word costs nothing to adopt.

## The etymological bonus

The round trip is not only in the word's frame; it is in the word's history — and so is the record a trip leaves behind. "Journey" entered English around 1200 from Old French *jornee*, from Vulgar Latin *diurnum* — "a day's travel or work"; as late as Johnson's dictionary (1755), the primary sense was still "the travel of a day" (see [etymonline](https://www.etymonline.com/word/journey)). A day's travel is the archetypal round trip: you leave in the morning and are home by nightfall. The deep structure of the word is literally *out and back*.

The same root gives **journal** — the daily record of a journey. The methodology inherits the whole family for free: every journey produces a *journey record*, frozen at return, which becomes the product's lore — the provenance the next journey consults at departure. Trip and account-of-trip share a name because they share a root.

## A working precedent at national scale

The split — frozen provenance versus a maintained definition — is not speculative. Switzerland runs the same split across the whole of its federal law, in two compilations.

- The **Amtliche Sammlung (AS)** — the Official Compilation — publishes every federal act chronologically, as enacted, continuously since 1898. Entries never change. That is the Provenance regime: frozen, attributed, append-only.
- The **Systematische Rechtssammlung (SR)** — the Classified Compilation — is the continuously maintained consolidation: organized by subject, amendments incorporated, repealed texts removed. That is the Product Definition: maintained, consolidated, the one everyone actually works from.

Every change in the SR traces back to frozen AS provenance. But the polarity is the instructive difference: in Swiss law it is inverted. There the frozen channel is constitutive — an act becomes binding only through promulgation in the AS, and the SR is "lediglich Informationsmittel und hat keine negative Rechtskraft" (PublG Art. 11). In this methodology the maintained definition is normative: **the definition wins, the record explains.** A product is legitimated by validated consensus and observable behavior, not promulgation, so the record's job is evidentiary.

The precedent proves the split operable at the scale of a country's entire legal corpus — and marks the inversion of authority as a deliberate design decision, not an oversight.

## The vocabulary that follows

A name that carries this much has to be used precisely, and it fixes the words around it:

- In normative text, say **Product Definition**, never village — the analogy is for onboarding and marketing; the methodology and its tooling say product definition.
- A **Journey Record** is the frozen, journey-scoped Provenance artifact — it explains the definition and never governs it; a **Journey registry** is the Meta Artifact that lists journeys in flight and records their state.
- **Return** names the full act — fold the gains into the definition, freeze the journey into its record — while **merge** names the mechanic the return culminates in; the two are never used interchangeably.
- And the lifecycle gets a single frame: `departure → exploration → return`, layered over whatever the implementation calls its states.
- The negative half is fixed as well: the [glossary](/glossary/) lists the words to avoid — *ticket* for a journey, *workflow*, *change journey*, *approval gate* — because each imports a model the methodology does not have.

Each of those conventions protects the decision the name was chosen for: the definition governs, the record explains, the return is the act that does both, and the words that would import a different model stay out.

The word was the cheapest part of the design. It does the most work per syllable: it promises a round trip, and it ships with its record.

*Vocabulary updated on 2026-12-07 to the current [glossary](/glossary/); the argument is unchanged.*
