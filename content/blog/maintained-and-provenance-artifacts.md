+++
title = "Maintained and provenance artifacts"
date = 2026-12-27
weight = 5
draft = true
description = "One artifact describes what the product is now. Another preserves how a change got there."
[taxonomies]
tags = ["artifacts"]
+++

In 1848, a 23-member Swiss commission [wrote a federal constitution in 51 days](https://www.ejpd.admin.ch/de/die-verfassung-von-1848-ein-meilenstein-der-schweizer-geschichte). It was accepted on 12 September, and Switzerland became a federal state.

That constitution received its first total revision in [1874](https://www.parlament.ch/en/%C3%BCber-das-parlament/how-does-the-swiss-parliament-work/Rules-governing-parliamentary-procedures/federal-constitution). The 1874 text was later [changed more than 130 times](https://www.parlament.ch/de/%C3%BCber-das-parlament/wie-funktioniert-das-parlament/parlamentsrecht/bundesverfassung/bundesverfassung-reform). The push for another total revision went back more than 30 years. Voters and cantons [approved it in 1999](https://www.parlament.ch/en/%C3%BCber-das-parlament/how-does-the-swiss-parliament-work/Rules-governing-parliamentary-procedures/federal-constitution).

In order to evolve the constitution over time, Switzerland publishes this history in two collections.

- The **[AS](https://www.nb.admin.ch/dam/de/sd-web/d8xrxDYrwlsS/10-20_Amtliche_Publikationen_des_Bundes.pdf)** is the official, chronological publication.
- The **[SR](https://www.bk.admin.ch/de/kompetenzzentrum-amtliche-veroeffentlichungen-kav)** is the current, consolidated law, organized by subject.

The AS preserves how the law changed. The SR describes what the law is now.

Journey uses the same distinction.

- The **Product Definition** governs.
- The **Journey Record** explains.

Before a joruney begins, the **Product Definition** describes what the product is now through **Maintained Artifacts**: requirements, architecture, scenarios, and tests. They are kept current in place tough modifications and can be expressed as deltas.

During a journey, the agent records the intent, investigations, reviews, and test results. These are **Provenance Artifacts**. They record one change in progress and can be revised while the journey runs.

At the return, the deltas fold into the Product Definition, and the journey’s provenance freezes into a **Journey Record**.

The definition says what the product is now. The record explains how it got there.

## The distinction is how artifacts change

|               | Maintained                                                        | Provenance                                        |
| ------------- | ----------------------------------------------------------------- | ------------------------------------------------- |
| Question      | What is the product now?                                          | Why does the product look like this?              |
| Change regime | Kept current in place through explicit change                     | Revised during the journey and frozen at the return  |
| Examples      | Charter, requirements, specifications, acceptance criteria, tests | Intents, plans, results, reviews, Journey Records |

Where an artifact lives does not change its type. A git file, a requirements database, or another system of record can be Maintained.

After a Provenance Artifact freezes, a later change replaces it rather than editing it. The **Product Definition** is exactly the sum of the Maintained Artifacts. The [full model](/methodology/#four-regimes-not-one) also defines Derived and Meta artifacts.

## Why the return needs both

The rename changes the product, but it also leaves a trail of decisions behind.

The updated requirements, architecture, scenarios, and tests become part of the current Product Definition. The intent, reviews, and test results remain as provenance.

At the return, both happen together. The definition is updated and governs later journeys. The journey record freezes and explains how it got there.

## Back to Switzerland

The **SR** plays the role of the **Product Definition**, and the **AS** plays the role of the **Journey Record**: one describes what is current, the other preserves how it changed.

The one difference is authority: in Switzerland, the **AS is authoritative** and the [SR is informational](https://www.bk.admin.ch/de/kompetenzzentrum-amtliche-veroeffentlichungen-kav). In Journey, the **Product Definition governs** and the **Journey Record explains**. The precedent shows that the separation works at national scale, not that the roles must match.

At the return, both outputs are produced at once: the deltas fold into Maintained Artifacts, and the journey freezes into a Provenance Journey Record. The [name “journey”](/blog/why-journey/) comes from that round trip.
