[../PROFESSORS.md](../PROFESSORS.md)  

# Martin Odersky

<img src="https://people.epfl.ch/martin.odersky/photo" alt="Martin Odersky" width="150" align="right">

**Lab:** Programming Methods Laboratory (LAMP)  
**EPFL profile:** [people.epfl.ch](https://people.epfl.ch/martin.odersky)  
**Web:** [lamp.epfl.ch](https://lamp.epfl.ch/)  
**Code:** [github.com/lampepfl](https://github.com/lampepfl)  
**ORCID:** [0009-0005-3923-8993](https://orcid.org/0009-0005-3923-8993)  
**OpenAlex:** [A5085410724](https://openalex.org/A5085410724)  

Martin Odersky leads EPFL's LAMP group, designing Scala 3 with advanced type systems — especially capability/capture checking, substructural types, and first-class refinements — and applying them to AI agent safety and safe concurrency.

## Key research

- [LAMP Lab website](https://lamp.epfl.ch/)
- [Martin Odersky's EPFL profile](https://people.epfl.ch/martin.odersky)
- [TACIT — Tracked Agent Capabilities In Types (GitHub)](https://github.com/lampepfl/tacit)
- [ATC — A Safe Agent With Tracked Capabilities (GitHub)](https://github.com/lampepfl/atc)
- [System Capybara: Tracking Capabilities for Separation and Freshness (arXiv)](https://arxiv.org/abs/2607.09383)
- [LACUNA: Safe Agents as Recursive Program Holes (arXiv)](https://arxiv.org/abs/2605.28617)

## Changelog

### 2026-12-22

- **TACIT** now at **160 stars** (up from 114 in Oct 2026), a significant jump indicating continued community momentum around capability-tracked agent safety.
- **atc** ("A Safe Agent With Tracked Capabilities") now at **60 stars** (up from 23 in Oct 2026) and actively pushed Dec 2026 — strong growth for a newer repo.
- **gears** at 306 stars (marginal increase from 305); actively pushed Dec 2026.
- **scala3-benchmarks-data** and **scala3-benchmarks** continue active development (pushed Dec 2026).
- No new papers or preprints detected beyond those already tracked in the Oct 2026 changelog entry.
- Publication citation counts are rising: "Securing Agents With Tracked Capabilities" (CAIS 2026) now has **39 citations**, "Capturing Types" (TOPLAS 2023) has **40 citations**, confirming sustained impact of the capture-checking research strand.

### 2026-10-16

- **New paper published — "First-Class Refinement Types for Scala"** (PACMPL, Oct 2026, OOPSLA): The full paper (doi:10.1145/3839541) is now formally published in PACMPL — previously only the artifact was tracked.
- **New paper published — "Classifying Capabilities"** (PACMPL, Oct 2026, OOPSLA): Formal publication confirmed (doi:10.1145/3839474); artifact already tracked.
- **New preprint — "System Capybara: Tracking Capabilities for Separation and Freshness"** (arXiv, Jul 2026): Extended version presenting System Capybara, which retrofits substructural aliasing control (separation, freshness, read-only access) onto Scala's capture checking. Includes a Lean 4 soundness proof and implementation of Scala 3's new separation checker enabling fearless concurrency. Co-authored with Yichen Xu, Oliver Bračevac, Cao Nguyen Pham, Yaoyu Zhao.
- **New preprint — "LACUNA: Safe Agents as Recursive Program Holes"** (arXiv, May 2026): A new programming model where LLM agent actions are typed `agent[T](task)` calls filled at runtime with type-checked code, bounding tool/data access. Evaluated on BrowseComp-Plus and τ²-bench.
- **New repo — `atc`** ("A Safe Agent With Tracked Capabilities"): 23 stars, actively pushed Oct 2026 — a new project distinct from TACIT, complementing the agent-safety research strand.
- **TACIT** now at 114 stars (up from 69 in Aug 2026), indicating significant community interest growth.
- **scala3-benchmarks-data** continues active development (last pushed Oct 2026).
- **gears** at 305 stars (marginal increase).

### 2026-08-14

- **New paper — "Classifying Capabilities" (OOPSLA 2026)**: Extends Scala 3 capture checking with *capability classifiers* — a user-extensible, tree-structured hierarchy of tags with `.only`/`.except` projections on capture sets. Artifact published 2026-08-10 (Zenodo). This is a significant advance over the flat capture-set model.
- **New paper — "First-Class Refinement Types in Scala"**: Co-authored with Matthieu Bovel and Viktor Kunčak; artifact published 2026-08-01 on Zenodo (multiple versions). Adds first-class refinement types to Scala 3, integrating with the existing type system.
- **New course — "Agentic-Systems Security" (CS-620)**: Odersky is now teaching a graduate seminar at EPFL covering AI agent security research, directly complementing the TACIT/capybaraclaw research strand.
- **TACIT repo** now at 69 stars (up from 58 in July 2026); **gears** at 304 stars (up from 302).
- **scala3-benchmarks-data** is a new repo (Python, pushed 2026-08-14), supporting Scala 3 benchmarking infrastructure.
- No other materially new developments since the 2026-07-10 profile update.

### 2026-07-10

- **TACIT (Tracked Agent Capabilities In Types)**: New actively developed project applying Scala 3 capture checking to AI agent safety; the associated paper "Securing Agents With Tracked Capabilities" (CAIS 2026) won **Best Paper Award**. The repo has 58 stars and received active commits through late June 2026.
- **New publication — "Modular Substructural Constraints for Embedded DSLs"** (GPCE 2026, June 2026): presents a technique for expressing modular substructural constraints in embedded DSLs via Scala 3 type-level programming, illustrated with a Linear Datalog case study.
- **New publication — "What's in the Box: Ergonomic and Expressive Capture Tracking over Generic Data Structures"** (PACMPL, Oct 2025): advances Scala 3's capture-checking type system for generic data structures.
- **Language-integrated recursive queries** strand: two related papers appeared — "Language-Integrated Recursive Queries" (ECOOP 2026, preprint Apr 2025) and "Static Typing Meets Adaptive Optimization: A Unified Approach to Recursive Queries" (DBPL 2025, June 2025), bridging PL type systems with database query optimization.
- Active GitHub repos: **scala3-benchmarks** (updated Jul 2026), **steps** (LAMP library collection, Jul 2026), **gears** (async Scala 3 library, 302 stars, Jun 2026), **capybaraclaw** (trustworthy secure agent, Jun 2026).
- Scala 3 / capture-checking remains the central research and engineering thread, with multiple 2024–2026 papers formalizing and extending the system.
