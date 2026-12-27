+++
title = "Agent-owned journeys"
date = 2026-12-07
weight = 3
draft = true
description = "Inverting the control loop: what happens when an agent owns moving a journey forward, humans answer only what context cannot, and tickets become the medium inside a deliberation."
[taxonomies]
tags = ["deliberation", "agents"]
+++

Human attention is the scarce resource in agentic engineering. While LLMs have made the cost of generating code nearly zero, they have increased the cognitive load of coordination. The human is no longer just writing; they are managing a state machine of prompts, attachments, and turn-by-turn steering. 

We see this coordination tax in the daily habits of the team. A product manager might spend an hour in a chat, steering a requirements assistant through a specification one detail at a time. A developer might open an IDE only to sit through a dozen synchronous approval prompts before a single line of code is committed. In both cases, the tools got faster, but the human remains the scheduler. 

Therefore, we must invert the loop: once a human states an intent, the agent owns the journey's momentum. The deliberation page now states it in its own terms: [who drives the iteration space](/deliberation/#who-drives-the-iteration-space). What follows is why the inversion holds, and the medium it runs through.

## Context first, humans on demand

Agent-owned momentum requires a wide, reliable context window to avoid constant human hand-feeding. To achieve this, the methodology centers on a "trunk"—a version-controlled repository of the product's total state. The Product Definition expands this trunk into the agent's full context: charter, requirements, architecture, scenarios, past journey records, and pointers to external sources. 

With this comprehensive map, the agent no longer needs to ask the human "where is the file?" or "what is the current goal?" Instead, it independently sequences its own discovery process to resolve what it needs in a specific order:

1. **The Product Definition** and its linked repositories.
2. **Declared context sources** — internal knowledge bases, other products' agents, user or market data.
3. **Targeted human input**, requested asynchronously from the exact role that holds the missing knowledge or objection right.
4. **An explicit assumption**, flagged for review at the next gate, when the gap is not blocking — a broken assumption is one of the few things that reopens a passed gate.

This splits **execution ownership** from **decision accountability**. The agent owns progress: gathering evidence, drafting deltas, climbing the fidelity ladder, keeping the journey moving. Humans own intent, missing judgment, and consensus at the gates. The human shifts from driver to oracle and decider.

## Tickets inside a deliberation, not instead of one

To run this asynchronously, the journey needs a communication medium that prevents the process from collapsing into endless chat threads. Chat is a stream, but deliberation is a structure. To avoid the noise of a stream, the journey requires a way to encapsulate specific asks and answers into discrete, addressable units. 

While the project rejects "tickets" as the primary name for a journey, the *pattern* of ticketing—assigning a unit of work to a role—is the ideal medium for this encapsulation. As Harrison Chase observed in [The unreasonable effectiveness of ticketing systems for agents](https://www.langchain.com/blog/unreasonable-effectiveness-of-ticketing-systems-for-agents), this solves the hardest communication problems across three directions:

| Direction | Role in an agent-owned journey | Where it lives |
|---|---|---|
| **Human → Agent** | Starts the journey by stating an intent and target milestone | Human-facing tracker or entry surface |
| **Agent → Agent** | Breaks long-horizon work across the iteration space into internal tasks for subagents and capabilities | Provenance inside the journey's own workspace — never polluting a human board |
| **Agent → Human** | Surfaces missing information, unresolved conflicts, and gate sign-offs to the right stakeholder role | Human-facing inbox or tracker, answered asynchronously |

By using tickets as the medium inside the deliberation, the journey stays the container of return while humans only jump in to collaborate directly when they choose. They are no longer required just to keep the work alive.

## Two dials, not one

Autonomy is not a binary leap of faith, but a dial tuned by evidence. To manage this, the methodology separates the agent's ability to generate content (regeneration confidence) from its authority to move the journey forward (autonomy). This ensures that a highly confident agent isn't automatically granted high authority.

The limit of this authority is the "blast radius"—a measure of how many surfaces of the product the journey reaches into, from requirements and architecture to behavior and code. This moves the conversation from intuition ("I trust this agent") to evidence ("This change only affects one file"). For instance, a rename can reach three surfaces; an authorization fix may reach one.

Consequently, as trust grows on low-risk lanes, steps move smoothly from *Agent → Human* to *Agent → Agent* tickets without changing the methodology, the invariants, or any role's veto rights.

## What an agent still cannot own

Owning the momentum is not the same as owning the agreement. While an agent can drive the work and gather the evidence, it cannot legally or ethically "agree" to a product's direction. Accountability is a human-only domain that exists entirely outside the autonomy dial.

To prevent this boundary from blurring, the methodology implements three hard constraints on how a journey concludes, ensuring that momentum never substitutes for assent:

- **Objection rights.** Each role holds a veto exactly where its accountability lives, and raising that role's autonomy never removes it. A proxy may decide on a role's behalf, but the veto stays with the role.
- **The customer's assent.** The customer participates through the product, not through the protocol: persona-scoped behavioral evidence or explicit assent, with a veto window in which a negative signal reopens the gate. An agent proxy may stand in only as far as the autonomy dial allows.
- **A gate that cannot pass.** A pending human answer does not stall the journey — unrelated evidence disciplines keep running in parallel — but the gate itself goes `blocked` until the answer arrives. Gates must be able to say "not now" without forcing "no".

Momentum is delegable; accountability is not. That is why the two dials must stay separate.

## What changes for tools

This framing transforms the nature of engineering tools. Traditionally, tools are destinations—apps that a human opens, feeds data into, and babysits. In an agent-owned journey, the tool is no longer the destination; it is a capability.

The journey agent invokes these capabilities as needed, reading the necessary context from the Product Definition and only surfacing the result to the human. Instead of a person manually running a compliance checker, the agent calls it as a capability, reading from the Product Definition and surfacing only genuine gaps and gate decisions to humans. Each becomes a capability invoked by the journey agent.

Code got cheap; human attention did not. By spending machine cycles on gathering context and climbing the fidelity ladder, the system spends human attention only on what requires a human: intent, missing judgment, and consensus.
