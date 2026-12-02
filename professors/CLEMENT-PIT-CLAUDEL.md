[../PROFESSORS.md](../PROFESSORS.md)  

# Clément Pit-Claudel

<img src="https://people.epfl.ch/clement.pit-claudel/photo" alt="Clément Pit-Claudel" width="150" align="right">

**Lab:** Systems and Formalisms Lab (SYSTEMF)  
**EPFL profile:** [people.epfl.ch](https://people.epfl.ch/clement.pit-claudel)  
**Web:** [pit-claudel.fr](https://pit-claudel.fr/clement/)  
**Code:** [github.com/epfl-systemf](https://github.com/epfl-systemf)  
**ORCID:** [0000-0002-1900-3901](https://orcid.org/0000-0002-1900-3901)  
**OpenAlex:** [A5018186543](https://openalex.org/A5018186543)  

Clément Pit-Claudel leads EPFL's SYSTEMF lab, researching programming languages, formal verification, and extensible compilers to build small, fast, and completely verified critical-system components.

## Key research

- [SYSTEMF Lab](https://systemf.epfl.ch/)
- [Personal website & publications](https://pit-claudel.fr/clement/)
- [camltac — OCaml as a Tactic Language for Rocq](https://github.com/epfl-systemf/camltac)
- [Warblre — Coq mechanization of JS regex spec](https://github.com/epfl-systemf/Warblre)
- [POPL 2026: Formal Verification for JavaScript Regular Expressions (Distinguished Paper)](https://doi.org/10.1145/3776710)
- [SOSP 2024: Practical Verification of System-Software Components in Standard C](https://doi.org/10.1145/3694715.3695980)

## Notes 2026-07-13

Two Distinguished Paper awards arrived in January 2026, both reflecting SYSTEMF's focus on rigorous formal verification of real-world systems.

**[Formal Verification for JavaScript Regular Expressions](https://dl.acm.org/doi/10.1145/3776710)** (POPL 2026) demonstrates that JavaScript's notoriously complex regex semantics can be captured in a single page of mathematical rules — without sacrificing precision. The mechanised semantics is proved to be a faithful model of the original specification, enabling formal verification of regex algorithms and optimisations, and surfacing bugs in widely used libraries.

**[Precise Reasoning about Container-Internal Pointers with Logical Pinning](https://dl.acm.org/doi/10.1145/3779031.3779096)** (CPP 2026) introduces a new verification methodology for programs performing complex pointer manipulations that conservative tools like Rust's borrow-checker would reject outright. The approach uses a fine-grained calculus that selectively tracks which pointers are visible to the environment and which remain private to a data structure, yielding elegant and concise proofs for otherwise difficult programs.

## Changelog

### 2026-12-02

- **New paper published (OOPSLA 2026)**: "A Language Approach to Fine-Grained Microarchitectural Observation" (DOI 10.1145/3839486) — co-authored with Guokai Chen, Sergi Soler, and Thomas Bourgeat. Introduces **HyperTest (HT)**, a framework with a DSL for specifying microarchitectural effects via address layout (using an SMT solver), plus flexible event-tracing constructs that link high-level software patterns to low-level hardware simulation events. Demonstrated on the XiangShan RISC-V processor. This clarifies what the "HyperTest Artifact for OOPSLA 2026" Zenodo deposit was previewing.
- **New preprint (Nov 2026)**: "Composable Rewrites for Layouts of Algebraic Data Types" (arXiv:2611.19113, Nov 14 2026) — co-authored with Christophe Gyurgyik, Alexander Root, Benjamin Driscoll, Gabriel Radanne, and Fredrik Kjolstad. Introduces **Isomer**, a functional language with rewrite rules over ADT layouts that preserve semantics while improving performance; achieves competitive results against established compilers without layout annotations.
- **Two new artifacts (Nov 26 2026)**: "Artifact for Verified Compilation Modulo Custom Type and Function Implementations" (Zenodo, DOI 10.5281/zenodo.24555829) and "Artifact for 'Bootstrapping a Verified Compiler for an Imperative Language in Rocq and HOL4'" (Zenodo, DOI 10.5281/zenodo.24555182) — both point to forthcoming papers on verified compilation; the bootstrapping artifact corresponds to the `verified-bootstrapping` repo (now 3 ★).
- **New UIST 2026 paper**: "SketchMind: Toward Executable Pen-Based Sketching for Constructing Sorting Algorithms" (DOI 10.1145/3830398.3830500, Nov 2026) — a foray into educational/HCI tooling.
- **Automatic Heap-Memory Diagrams paper published**: "Automatic Heap-Memory Diagrams for Separation-Logic Proofs" appeared in LNCS (DOI 10.1007/978-3-032-32526-6_12, Jul 2026) — now a full publication (previously only an artifact/preprint in this profile).
- **GitHub star growth**: `camltac` now at 24 ★ (was 20), `ppx_rocq` at 8 ★ (was 5), `sepviz` at 8 ★ (was 6), `verified-bootstrapping` at 3 ★ (was 1), `lorikeet` at 3 ★ (was 2).
- **New SYSTEMF repo `teavm-javac`**: "Java compiler in the browser" (pushed Nov 20 2026, 0 ★) — not in any prior profile.
- **SYSTEMF now forks `CompCert`**: the formally-verified C compiler (pushed Oct 17 2026, 0 ★) — suggests potential research use/extension of CompCert.
- **Service update**: Now listed as reviewer for EuroSys'27, HATRA'26, LPAR'26, JFLA'26 and co-organizer of PLMW@ICFP'26 and Rocq'n'Share'26 — several new service roles not in prior profile.

### 2026-09-28

- **New preprint (Sep 2026)**: "A Deeper Look at Depth: Stable Generation Accounting for Quantifier Reasoning" (arXiv:2609.26345, Sep 22 2026) — co-authored with Can Cebeci, Nikolaj Bjørner, and George Candea. Addresses SMT solver instability (unsat/unknown outcome fluctuations) in program verification, showing that generation-depth accounting for quantifier instantiation in solvers like Z3 is non-confluent, and proposes a new stable accounting method that reduces instability by 94% on the Mariposa benchmark. Notable collaboration with a Microsoft Research author (Bjørner).
- **New OOPSLA 2026 artifact**: "HyperTest Artifact for OOPSLA 2026" (Zenodo, deposited Aug–Nov 2026) — indicates a forthcoming OOPSLA 2026 paper on "HyperTest" (not yet in the existing profile). Likely a hyperproperties testing or verification tool; details TBD when paper appears.
- **Rocq 9.3.0 released** (Zenodo, Sep 19 2026) — Pit-Claudel is a contributor to the Rocq Prover release train; also listed as contributor to Rocq 9.3+rc1 (Jul 22 2026, previously noted).
- **New repo `verified-bootstrapping`** (Rocq Prover, 1 ★, pushed Sep 18 2026) — "Verified bootstrapping of an imperative compiler"; description suggests a new project in extensible/verified compilation, not in any prior profile.
- **New repo `vsrocq`** (pushed Sep 17 2026) — SYSTEMF fork of the VSRocq VS Code extension for Rocq; no description, 0 stars.
- **New repo `poll`** (Rocq Prover, pushed Aug 20 2026) — "Proof-oriented layout language"; no stars, new since last profile.
- **`camltac` grew to 20 stars** (was 19 in July 2026); `ppx_rocq` now at 5 stars (was 0 in an earlier snapshot); `sepviz` at 6 stars; `logical-pinning` at 10 stars.
- **`lorikeet` now described**: "Flexible code rewriting tool for Scala based on Scalafix" (2 ★, pushed Sep 18 2026) — previously appeared with no description.
- No major new accepted papers beyond what was noted in the previous changelog entry.

### 2026-07-27

- **No materially new developments** since the 2026-07-10 profile. GitHub repos (`camltac`, `sepviz`, `mltac2`, `ppx_rocq`) remain actively pushed (latest: July 26), with `camltac` growing from 14 to 19 stars. A new repo **`lorikeet`** (Scala, 2 ★, pushed 2026-07-05) appeared — no description yet.
- **New publication record**: `rocq-prover/rocq: Rocq 9.3+rc1` (Zenodo, 2026-07-22) — Pit-Claudel is a contributor to the Rocq Prover release train.
- **New artifact**: "Automatic heap memory diagrams for separation logic proofs in Rocq" (multiple Zenodo deposits, Apr 2026) — artifact for a forthcoming paper on `sepviz`-style tooling, not yet in the existing profile.
- **VSTTE 2025 proceedings** published as a Springer LNCS volume ("Verified Software. Theories, Tools and Experiments", DOI 10.1007/978-3-032-27340-6), reflecting Pit-Claudel's role as VSTTE'25 chair.
- All previously noted preprints and repos remain as documented; no new major papers or awards detected.

### 2026-07-10

- **First profile created** for Clément Pit-Claudel (SYSTEMF, EPFL IC).
- **Two Distinguished Paper awards at POPL/CPP 2026**: "Formal Verification for JavaScript Regular Expressions" (POPL 2026) and "Precise Reasoning About Container-Internal Pointers with Logical Pinning" (CPP 2026).
- **ECOOP 2026 paper accepted**: "Automatic Layout of Railroad Diagrams" (Shardul Chiplunkar, Clément Pit-Claudel) — also has a live demo library (`librrd`) on GitHub.
- **New arXiv preprints (2026)**: "Source-to-Source Transformations for GPU Code Generation" (Apr 2026), "Tracers for debugging and program exploration" (Apr 2026), "On the computational complexity of JavaScript regex matching" (Mar 2026), and "Formally Verified Certification of Constraint Programming Proofs" (May 2026 artifact).
- **Active new GitHub repos in SYSTEMF org**: `camltac` (OCaml as a tactic language for Rocq Prover, 14 ★), `ppx_rocq` (syntax extensions for quoting Rocq terms in OCaml), `sepviz` (automatic rendering of separation-logic diagrams in Alectryon/VSRocq), `librrd` (railroad diagram layout library), `mltac2` (Ltac2 APIs for OCaml) — all pushed in June–July 2026.
- **SOSP 2024**: "Practical Verification of System-Software Components Written in Standard C" — a systems-level verification paper co-authored with Can Cebeci et al.
- **Service**: Chairs VSTTE'25, PLDI'24–'25 Workshops, Coq Workshop'24; session chair at POPL'26, CPP'26.
