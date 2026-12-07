+++
title = "Hello, journey.pm"
date = 2026-08-25
weight = 1
description = "The public site for The Deliberation Journey is up: what the methodology is, why a site, and what's coming."
[taxonomies]
tags = ["announcement"]
+++

Today, journey.pm becomes the public home of The Deliberation Journey — a software-development methodology for the agentic era. The pages here are the maintained statement of the methodology, not a distillation of a document that lives elsewhere. The site is plain by design: no tracking, no external requests, no JavaScript — prose and nothing else.

**What it is.** The pitch in thirty seconds:

> Trunk-based development won for humans, but its trunk only holds code. Everything else a product is — the intent, the decisions, the behavior we promised — lived in developers' heads. Agents don't have heads: whatever they must know has to be materialized.
>
> So we lift trunk-based development by one move. The trunk becomes the **Product Definition** — the whole product under version control. The branch becomes a journey that proposes deltas to any of it, plus the decisions and evidence behind them, passing two gates where the roles that hold accountability sign off. On return, the deltas merge into the definition and the journey freezes into an immutable **Journey Record** — the product's memory of why it is the way it is. Code becomes the disposable projection; consensus binds to intent and observable behavior.

That is the whole claim, and the rest of the site works it out. [The five-minute version](/summary/) is the one page to read first; [The Core Model](/methodology/) states the model in full, [Deliberation](/deliberation/) how a journey earns agreement, [Invariants](/invariants/) the three things any conforming implementation must provide, and the [glossary](/glossary/) fixes the vocabulary — including the words to avoid.

**Why a site.** The methodology developed in conversation and in private notes, and a conversation is not a place you can send a reader. A public home gives it a stable surface: a URL to point a reader at, a feed to follow, and an `llms.txt` for the agents it's about.

Every heading is a linkable anchor, because the site gets pasted into chat mid-conversation and "read this section" has to have a URL; the content is [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), so quoting it costs nothing. The surface is the point; the argument is what it carries.

**What's coming.** Comparison deep-dives — OpenSpec, Spec Kit, Kiro, and the other corners of the landscape — and the metrics model: what a deliberation-driven team measures (human touches per gate, gate stall points, record retrieval, trivial-lane share) and what each signal means. The deep-dives have a test to run: the [three invariants](/invariants/) decide how much of the methodology each tool realizes. The [comparisons page](/comparisons/) carries the condensed map in the meantime — the shape is public now, the depth follows.

Code is cheap now, and consensus is the scarce resource. This site is where that claim gets argued in public.

*Updated on 2026-12-07: the pitch uses the current vocabulary, and the page points at the five-minute version, the deliberation page, and the glossary. The argument is unchanged.*
