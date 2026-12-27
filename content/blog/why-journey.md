+++
title = "What's a journey?"
date = 2026-08-31
weight = 2
description = "The naming story: why it is called a journey — the round-trip requirement, the etymology, and a Swiss legal precedent running at national scale."
[taxonomies]
tags = ["naming"]
+++

In a new methodology, a name is not a label; it is the primary interface for the user's mental model. It must make the relationship between different artifact regimes—the governing and the explanatory—immediately obvious. Consider the analogy of an explorer leaving a village: the village is the permanent, shared home that every return improves, while the journey is the trip that brings back the gains. In this frame, journeys exist to improve the definition, and records exist to explain how the definition got its shape. The name "journey" was chosen because it encodes this specific round-trip requirement.

## The round-trip requirement

To be effective, the name must promise a return that improves the departure point. Most common industry terms for units of work fail this test because they imply closure or disposable status rather than improvement of the home base. When a task is "closed," it is simply removed from the queue; the knowledge it produced is often lost or buried in a chat thread.

Comparing candidates like "Ticket", "Epic", or "Sprint" reveals that most center the outbound leg or the time-box, rather than the return. "Journey" is the only candidate in which the "home" is already part of the word's frame:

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

By making the round-trip implicit, the name eliminates the need to explain the return requirement as a separate rule. The return is not an extra step; it is the point of the word.
"Journey" is the only candidate in which the home is already part of the word. By making the round-trip implicit, the name eliminates the need to explain the return requirement as a separate rule.

## The etymological bonus

The round trip is in the word's frame, and in its history. So is the record a trip leaves behind. "Journey" came into English around 1200, from Old French *jornee*, from Vulgar Latin *diurnum*: "a day's travel or work". As late as Johnson's dictionary (1755), the primary sense was still "the travel of a day" (see [etymonline](https://www.etymonline.com/word/journey)). A day's travel is the archetypal round trip. You leave in the morning, you are home by nightfall. The word's deep structure is literally *out and back*.

The same root gives **journal**: the daily record of a journey. The methodology inherits the whole family for free. Every journey produces a *journey record*, frozen at return. That record becomes the product's lore, the provenance the next journey consults at departure. Trip and account-of-trip share a name because they share a root.

## A working precedent at national scale

The split — frozen provenance against a maintained definition — is not speculative. Switzerland runs it across the whole of its federal law, in two compilations.

- The **Amtliche Sammlung (AS)** — the Official Compilation — publishes every federal act chronologically, as enacted, continuously since 1898. Entries never change. That is the Provenance regime: frozen, attributed, append-only.
- The **Systematische Rechtssammlung (SR)** — the Classified Compilation — is the continuously maintained consolidation: organized by subject, amendments incorporated, repealed texts removed. That is the Product Definition: maintained, consolidated, the one everyone actually works from.

Every change in the SR traces back to frozen AS provenance. But the polarity is the instructive difference, and in Swiss law it is inverted. There the frozen channel is constitutive: an act becomes binding only through promulgation in the AS, and the SR is "lediglich Informationsmittel und hat keine negative Rechtskraft" (PublG Art. 11). In this methodology the maintained definition is normative. **The definition wins, the record explains.** A product is legitimated by validated consensus and observable behavior, not by promulgation, so the record's job is evidentiary.

The precedent proves the split operable at the scale of a country's whole legal corpus. It also marks the inversion of authority as a deliberate design decision, not an oversight.

## The vocabulary that follows

A name that carries this much has to be used precisely, and it fixes the words around it:

- In normative text, say **Product Definition**, never village — the analogy is for onboarding and marketing; the methodology and its tooling say product definition.
- A **Journey Record** is the frozen, journey-scoped Provenance artifact — it explains the definition and never governs it; a **Journey registry** is the Meta Artifact that lists journeys in flight and records their state.
- **Return** names the full act — fold the gains into the definition, freeze the journey into its record — while **merge** names the mechanic the return culminates in; the two are never used interchangeably.
- And the lifecycle gets a single frame: `departure → exploration → return`, layered over whatever the implementation calls its states.
- The negative half is fixed as well: the [glossary](/glossary/) lists the words to avoid — *ticket* for a journey, *workflow*, *change journey*, *approval gate* — because each imports a model the methodology does not have.

Each convention protects the decision the name was chosen for. The definition governs. The record explains. The return is the act that does both. And the words that would import a different model stay out.

The word was the cheapest part of the design. It does the most work per syllable: it promises a round trip, and it ships with its record.

*Vocabulary updated on 2026-12-07 to the current [glossary](/glossary/); the argument is unchanged.*
