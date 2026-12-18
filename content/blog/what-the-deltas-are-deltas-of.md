+++
title = "What the deltas are deltas of"
date = 2026-12-18
weight = 4
draft = true
description = "Spec-driven tools specify a feature and implement it; a Journey reworks the Product Definition and carries the delta, code included. The field is converging on the data model — the protocol half is still open."
[taxonomies]
tags = ["comparisons", "spec-driven"]
+++

Ask the newest spec-driven tool what it edits, and the answer is a feature. A request goes in; a spec comes out — requirements, a plan, tasks — and the coding agent implements it. The product the feature lands in is never the object of the work; it is the place the work lands. [Spec Kit](https://github.com/github/spec-kit), [Kiro](https://kiro.dev) and [OpenSpec](https://github.com/Fission-AI/OpenSpec) all begin at that unit.

A Journey edits the product. Its maintained truth is the [**Product Definition**](/methodology/) — charter, requirements, architecture, scenarios, decisions, tests, code — and a Journey carries the **deltas** that change it, plus the provenance behind them. The definition is reworked through the evidence the journey gathers; the code is part of the delta, not a phase after it. At the return, both outputs appear at once: the deltas fold into the definition, and the journey freezes into its record.

**Spec-driven tools specify a feature and implement it. A Journey reworks the Product Definition and carries the delta — code included.** That is the unit-of-work difference, and it is orthogonal to whether coding agents do the typing.

## The unit of work

| | Feature spec | Journey |
|---|---|---|
| What is edited | a document scoped to one change | the Product Definition |
| The change is relative to | the codebase | the definition — the thing the delta is a delta of |
| Where the change lives | a per-change spec directory, archived when the feature ships | deltas to Maintained artifacts, code included |
| What review binds to | the document's phases | agreement at two gates: intent, then observable behavior |
| What the next change starts from | the code and the last spec | the definition, which is already current |
| What it cannot own | architecture, shared data models, anything belonging to no feature | nothing, by construction — a delta reaches whatever it touches |

## The field keeps arriving at the definition

The mainstream tools stop short of the definition rather than disagreeing with it, and their own users keep pulling them toward it.

[OpenSpec](https://github.com/Fission-AI/OpenSpec) is furthest along. Its [concepts page](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md) puts the split plainly: "**Specs** are the source of truth — they describe how your system currently behaves. **Changes** are proposed modifications — they live in separate folders until you're ready to merge them." A change carries delta specs — `ADDED`, `MODIFIED`, `REMOVED` — and archiving merges them into the living specs. Two limits remain: what is living is behavior only (requirements and scenarios, not architecture, decisions, or the charter), and the merge is mechanical — no agreement at a gate, no frozen record of why.

Spec Kit has no living product spec at all. Its [how-to for evolving specs](https://github.com/github/spec-kit/blob/main/docs/how-to/evolving-specs.md) names three post-delivery conventions — flow-back, flow-forward, and a living spec — per feature, per team. Its community has been asking the question directly: ["Evolving specs", discussion #152](https://github.com/github/spec-kit/discussions/152) proposes change requests against a master spec, and one participant maps the territory sharply — "traditional development gave you 1 PRD + N change requests; Spec Kit gives you N+1 specs". [Spec Kitty](https://github.com/open-kitty/spec-kitty) takes the opposite pole outright: "Specs are change requests describing the delta and code stays the source of truth," as one [review](https://tomrochette.com/agents/spec-driven-development/spec-kitty/) puts it. Same delta, inverted authority.

The existing placement is [Birgitta Böckeler's axis](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html): spec-first, spec-anchored, spec-as-source. The methodology is definition-as-source at whole-product scope — with something none of the three levels says: the protocol over agreement.

The closest sibling is newer and much smaller. [Product Definition as Code](https://pdac.dev/) puts "a canonical, current, validated description of the product" in front of the spec-driven tools, and its [manifesto](https://pdac.dev/manifesto/) names the gap in the same words this post's title borrows: "What is still missing is the thing the deltas are deltas *of*". Its [Product Change](https://pdac.dev/spec/product-changes/) is an explicit delta, validated as an overlay and accepted by a human merge, archived completed, rejected, or superseded. Consumer specs cite the definition by stable ID and content digest, so a changed rule flags every stale citation. That is the methodology's data model and its direction of authority — the definition wins, delivery reports back instead of rewriting it. It stops where the protocol begins: one human merge, no per-role consensus or objection right, no ceremony scaled by risk, no provenance regime beyond the archived change, a single repository, and one implementation ([known limits](https://pdac.dev/known-limits/)).

The idea is older than any of these tools: requirements change control has paired a change request with an impact analysis, a change control board, and bidirectional traceability for decades ([NASA SWE-053](https://swehb.nasa.gov/spaces/7150/pages/16449679/SWE-053+-+Manage+Requirements+Changes)). What the older discipline did not have — and what none of the new tools has added — is a protocol over agreement rather than a board.

## What is still nobody's

Every neighbour on the map stops at a single human deciding in a single repository. None of them has:

- **Two gates over agreement** — intent, then observable behavior — with consensus per gate and per role, [objection rights](/deliberation/#consensus-is-per-gate-per-role-and-not-unanimity) where accountability lives, an autonomy dial that never removes the veto, ceremony scaled by the [risk profile](/glossary/#risk-profile) and blast radius, and `blocked` gates that escalate instead of decaying into "fine".
- **A provenance regime** — a Journey Record frozen at the return, rejected journeys frozen too, decisions promoted out of the record as ADRs; Maintained, Provenance, Derived, and Meta with regeneration confidence deciding the type.
- **A definition that spans repositories** — one product home repo holding the shared definition, pointers to the repositories that hold the rest ([methodology](/methodology/#when-the-product-spans-repositories)).

## A note on the name

"Delta-driven development" is not the label to reach for. Delta already names other things nearby: delta-oriented programming in software product lines ([Schaefer et al., 2010](https://doi.org/10.1007/978-3-642-15579-6_6)), [SmartDelta](https://arxiv.org/abs/2501.19139)'s delta-driven quality assurance, OpenSpec's delta specs and the "delta-driven V&V" built on them, and Zed's [DeltaDB](https://zed.dev/blog/introducing-deltadb) operation log. The methodology's [glossary](/glossary/#delta) already defines Delta; what matters is what the delta is relative to.

## What this does not solve

Everything here is a design stance, not a measured win. Maintaining the whole definition is work; a definition-first method pays off where behavior spans teams or repositories and misinterpretation is expensive, and loses to a README and a short feedback loop for a disposable prototype. [PDaC's own limits](https://pdac.dev/known-limits/) state the general hazard best: a structurally valid definition can describe the wrong product — validation proves form, never truth — and semantic acceptance is a human bottleneck by design. And nothing in the definition model says the code must be derived: if you don't trust the agent and its specification, the code stays a Maintained artifact, and that bet is recorded, not hidden ([regeneration confidence](/glossary/#regeneration-confidence)).

The strongest counter-case is the one already on this site: [Spec Kit is waterfall re-tooled for agent throughput](/comparisons/), and a living definition can become the same waterfall at a larger scale if the gates stop being about agreement. The answer is not that the definition is cheaper to write; it is that agreement over intent and observed behavior is the scarce thing, and a delta to a maintained definition is the only object review can bind to without binding to code.

## Coda

Spec-driven development made the change explicit. It did not make the product the thing being changed. A Journey is what becomes possible once the product is one definition under version control: the change is a delta to it, the code is inside the delta, and what a person still has to give is agreement.
