---
title: "Where Do Users Go? Handover Target Cell Distribution under Energy-Saving Carrier Shutdown"
short_title: "Where Do Users Go?"
date: 2026-12-01
---

*IEEE INFOCOM 2027, Honolulu, HI (accepted) · with Telefónica Research*
*Orlando E. Martínez-Durive, André F. Zanella, Dena Markudova, Jesús Omaña-Iglesias, Andra Lutu, Marco Fiore*

{{< img class="teaser-image" src="/img/ran-handover-methodology.png" alt="Carrier switch-off timeline and user association before and after the switch-off" >}}

*Power-group PRB utilization over time: the carrier sleeps when utilization crosses the entry threshold and wakes at the exit threshold. (A) Real user association before the switch-off; (B) the designated-fallback model; (C) real association after the switch-off.*

## The question

To save energy, operators switch off capacity carriers when demand is low: a carrier goes to sleep when the PRB utilization of its power group drops below an *entry* threshold, and wakes up when it rises above an *exit* threshold. But when a carrier goes to sleep, **where do its users actually go?**

## The common assumption

Most energy-saving work assumes displaced users simply reattach to **one predefined fallback cell** in the same sector (panel B).

## What we found

We measured **more than 100,000 handovers** triggered by a real energy-saving policy on a large live network, using Mobility Management Entity (MME) records and performance counters, and compared each cell's users just before and just after the switch-off. Reality is much messier: handovers are **highly stochastic**, and users spread over **many neighboring cells**, not one (panel C).

## Why it matters

Assuming everyone lands on a single cell overestimates its load and makes the quality-of-service impact look worse than it is. Operators then choose conservative switch-off policies and leave real energy savings on the table. With a realistic model of where demand goes, policies can switch off more often and **save more energy without hurting users**.

## Simple works

A straightforward **Random Forest** predicts how users are redistributed across neighboring cells as well as more complex Graph Neural Networks.

## Resources

- **Paper:** IEEE INFOCOM 2027 (accepted). <!-- TODO(owner): IMDEA DSpace link before 9 Jan 2027 -->
- **Collaboration:** IMDEA Networks Institute, Net AI, and Telefónica Research
- **Related:** [RAN Energy Saving (INFOCOM 2025)](/projects/ran-energy-saving/) · [RAN Digital Twin](/projects/ran-digital-twin/)
