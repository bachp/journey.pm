+++
title = "Agent-owned journeys"
date = 2026-12-07
weight = 3
draft = true
description = "Inverting the control loop: what happens when an agent owns moving a journey forward, humans answer only what context cannot, and tickets become the medium inside a deliberation."
[taxonomies]
tags = ["deliberation", "agents"]
+++

Most agentic engineering tools today still assume a human is in the driver's seat. A product manager opens a chat, attaches a specification, and steers a requirements assistant turn by turn. A developer opens an IDE, types a ticket number, and sits through half a dozen synchronous approval prompts. The tools got faster, but the human is still the scheduler — carrying the work from step to step.

When writing code is nearly free, human attention is the scarce resource. Keeping humans as the loop's driver wastes it on coordination.

The inversion is simple: **once a human states an intent, an agent owns the journey's momentum.**

## Context first, humans on demand

Because the [Product Definition](/methodology/) widens the trunk into the agent's full context — charter, requirements, architecture, scenarios, past journey records, and pointers to external sources — a journey agent does not need a human to hand-feed it files or remind it what the product already does.

Given an intent and a target gate, the agent resolves what it needs in order:

1. **The Product Definition** and its linked repositories.
2. **Declared context sources** — internal knowledge bases, other products' agents, user or market data.
3. **Targeted human input**, requested asynchronously from the exact role that holds the missing knowledge or objection right.
4. **An explicit assumption**, flagged for review at the next gate, when the gap is not blocking.

This splits **execution ownership** from **decision accountability**. The agent owns progress — gathering evidence, drafting deltas, climbing the fidelity ladder, keeping the journey moving. Humans own intent, missing judgment, and consensus at the gates. The human shifts from driver to oracle and decider.

## Tickets inside a deliberation, not instead of one

In [Why 'journey'](/blog/why-journey/), we rejected *ticket* as the name for the top-level primitive: a ticket is a unit of work to be disposed of, with no promise of a return that improves the home base. That still holds. A journey is a deliberation with a return, never a disposable task.

Yet as Harrison Chase observed in [The unreasonable effectiveness of ticketing systems for agents](https://www.langchain.com/blog/unreasonable-effectiveness-of-ticketing-systems-for-agents), ticketing patterns solve the three hardest communication problems in agent engineering — depending on who creates the ticket and who executes it. Mapped onto an agent-owned journey, the two ideas reinforce each other cleanly:

| Direction | Role in an agent-owned journey | Where it lives |
|---|---|---|
| **Human → Agent** | Starts the journey by stating an intent and target milestone | Human-facing tracker or entry surface |
| **Agent → Agent** | Breaks long-horizon work across the iteration space into internal tasks for subagents and capabilities | Provenance inside the journey's own workspace — never polluting a human board |
| **Agent → Human** | Surfaces missing information, unresolved conflicts, and gate sign-offs to the right stakeholder role | Human-facing inbox or tracker, answered asynchronously |

The journey stays the container of deliberation and return. Tickets become the *medium* that lets deliberation run asynchronously without collapsing into endless chat threads — and without stalling unrelated evidence disciplines while one stakeholder takes a day to answer a question. Live sessions remain available whenever a person chooses to jump in and collaborate directly; they are no longer required just to keep the work alive.

## Two dials, not one

An agent-owned journey is not a leap of faith into full autonomy. The methodology already separates two distinct dials, and this framing puts both to work:

- The **regeneration confidence dial** ([The Core Model](/methodology/)) decides which artifacts are Maintained and which can be demoted to Derived.
- The **autonomy dial**, capped by the journey's **risk profile** ([Deliberation](/deliberation/)), decides which checks and decisions stay *Agent → Agent* and which must raise an *Agent → Human* ticket.

Low autonomy or high risk means more *Agent → Human* tickets and tighter human sign-off. As trust grows on low-risk lanes, steps move smoothly from *Agent → Human* to *Agent → Agent* — without changing the methodology, the invariants, or any role's veto rights.

## What changes for tools

Under this framing, requirements assistants, compliance checkers, and coding frameworks stop being separate human-facing apps that people have to babysit. They become **capabilities invoked by the journey agent**, reading from the Product Definition and surfacing only genuine gaps and gate decisions to humans.

Code got cheap; human attention did not. An agent-owned journey spends machine cycles on gathering context and climbing the fidelity ladder, and spends human attention only on what actually requires a human — intent, missing judgment, and consensus.
