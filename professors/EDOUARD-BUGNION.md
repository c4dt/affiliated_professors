[../PROFESSORS.md](../PROFESSORS.md)  

# Edouard Bugnion

<img src="https://people.epfl.ch/edouard.bugnion/photo" alt="Edouard Bugnion" width="150" align="right">

**Lab:** Data Center Systems Laboratory (DCSL)  
**EPFL profile:** [people.epfl.ch](https://people.epfl.ch/edouard.bugnion)  
**Web:** [epfl.ch](https://www.epfl.ch/labs/dcsl/)  
**Code:** [github.com/epfl-dcsl](https://github.com/epfl-dcsl)  
**ORCID:** [0000-0001-7237-6929](https://orcid.org/0000-0001-7237-6929)  
**OpenAlex:** [A5049034675](https://openalex.org/A5049034675)  

Edouard Bugnion leads EPFL's DCSL, researching datacenter efficiency (low-latency networking, in-kernel scheduling) and system security (Trusted Execution Environments, virtual firmware monitors, hardware-software isolation on RISC-V), while serving as EPFL's Vice President for Innovation and Impact.

## Key research

- [DCSL Lab Website](https://www.epfl.ch/labs/dcsl/)
- [EPFL People Page](https://people.epfl.ch/edouard.bugnion)
- [DCSL GitHub Organisation](https://github.com/epfl-dcsl)
- [Flashpoint ASPLOS'27 – Privileged-Software Isolation on RISC-V](https://github.com/epfl-dcsl/flashpoint)
- [Rakaia OSDI'26 Artifact – In-Kernel Message-Oriented Scheduling](https://github.com/epfl-dcsl/rakaia-osdi26-artifact)
- [Tyche: Composable Isolation (EuroS&P 2026)](https://doi.org/10.1109/eurosp68448.2026.00055)

## Changelog

### 2026-12-07

- **Flashpoint confirmed at ASPLOS 2027:** The ORCID/OpenAlex record now shows a formal publication date of 2027-04-10 and a full DOI ([10.1145/3845814.3850073](https://doi.org/10.1145/3845814.3850073)) for "Flashpoint: Privileged-Software Isolation on RISC-V for Dynamic Root of Trust" in the ASPLOS proceedings, confirming it is accepted and in the final proceedings (1 citation already recorded). The title has a minor clarification vs. the previously tracked working title ("…for Dynamic Root of Trust" appended). The [`epfl-dcsl/flashpoint`](https://github.com/epfl-dcsl/flashpoint) repo received a further push on Oct 3, 2026, and `tyche-devel` was updated as recently as Oct 15, 2026.
- **Rakaia title clarified:** The OpenAlex record lists the full paper title as "Rakaia: Scalable In-Kernel Scheduling For TCP-Based RPCs" (publication date Jun 15, 2026 via Infoscience), confirming OSDI'26 submission details.
- **New workshop paper noted:** "Lightweight Hypervisor Verification: Putting the Hardware Burger on a Diet" (HotOS 2025, [doi:10.1145/3713082.3730373](https://doi.org/10.1145/3713082.3730373)) — 6 citations — was not previously in the profile; this appears to be related to the Miralis/hypervisor-verification research thread.
- **New workshop paper noted:** "Shattering the Ephemeral Storage Cost Barrier for Data-Intensive Serverless Workflows" (SESAME workshop, Mar 2025, [doi:10.1145/3721465.3721866](https://doi.org/10.1145/3721465.3721866)) — 12 citations — signals a new research thread on serverless storage efficiency not previously tracked.
- **Board roles concluded:** EPFL people page now lists Logitech (2015–2025) and ICRC (2018–2025) board memberships as ended; Bugnion is no longer on those boards.
- **Active PhD students:** Currently Neelu Shivprakash Kalani, Yuchen Qian, and Rui Yang; Charly Castes (2026) is now listed as a past student.
- **No other materially new repos** beyond those already tracked; `tyche-devel` (Oct 15) and `flashpoint` (Oct 3) remain the most recently active.

### 2026-10-01

- **New ASPLOS'27 paper — "Flashpoint":** A new artifact repo [`epfl-dcsl/flashpoint`](https://github.com/epfl-dcsl/flashpoint) appeared (first commit Aug 11, 2026; actively updated through Sep 30, 2026). The paper, titled "Flashpoint: Privileged-Software Isolation on RISC-V", describes a hardware-software co-design that combines a lightweight ISA extension with **Anchor** (a small Rust mediator) to establish a dynamic root of trust for the Tyche security monitor, isolating it from OpenSBI and recording measurements in a TPM. Two Zenodo DOIs published Sep 10, 2026 ([10.5281/zenodo.22688440](https://doi.org/10.5281/zenodo.22688440), [10.5281/zenodo.22688439](https://doi.org/10.5281/zenodo.22688439)) confirm it is in the ASPLOS'27 artifact pipeline. This is the lab's third major systems-security paper in quick succession (after Miralis/SOSP'25 and Tyche/EuroS&P'26).
- **Tyche published at EuroS&P 2026:** The previously tracked ArXiv preprint "Tyche: Composable Isolation as a Foundation to Manage Trust in the Cloud" has now been formally published at IEEE EuroS&P 2026 ([doi:10.1109/eurosp68448.2026.00055](https://doi.org/10.1109/eurosp68448.2026.00055)).
- **`tyche-devel` and `linux-kvm-tyche` actively updated** through Aug 27, 2026, consistent with ongoing Flashpoint / Tyche integration work.
- **No other materially new repos or papers** beyond the above since the last profile update.

### 2026-07-30

- **OSDI'26 paper renamed:** The previously tracked paper "Koma: Achieving Low Tail Latency with In-Kernel Message-Oriented Scheduling" has been **renamed to "Rakaia"** — the artifact repo [`koma-osdi26-artifact`](https://github.com/epfl-dcsl/koma-osdi26-artifact) is now [`rakaia-osdi26-artifact`](https://github.com/epfl-dcsl/rakaia-osdi26-artifact), with the rename reflected in all source files (commit "koma->rakaia", Jul 13 2026). The system (in-kernel message-oriented TCP scheduling for microsecond tail latency) is otherwise unchanged.
- **Miralis SOSP'25 artifact formally published on Zenodo (Jul 20 2026):** Two Zenodo DOIs issued for "The Design and Implementation of a Virtual Firmware Monitor" artifact ([10.5281/zenodo.21452407](https://doi.org/10.5281/zenodo.21452407), [10.5281/zenodo.21452408](https://doi.org/10.5281/zenodo.21452408)), signalling the paper is in final SOSP'25 proceedings pipeline.
- **No other materially new papers or repos** since the last profile update.

### 2026-07-10

- **New role (Jan 2025):** Bugnion became EPFL Vice President for Innovation and Impact.
- **SOSP'25 paper:** "The Design and Implementation of a Virtual Firmware Monitor" (Miralis) — artifact published at [`miralis-sosp25-artifact`](https://github.com/epfl-dcsl/miralis-sosp25-artifact); the paper removes firmware from the TCB using a RISC-V virtual firmware monitor written in Rust.
- **OSDI'26 paper (accepted):** "Koma: Achieving Low Tail Latency with In-Kernel Message-Oriented Scheduling" — artifact published at [`koma-osdi26-artifact`](https://github.com/epfl-dcsl/koma-osdi26-artifact); Koma introduces kernel-level message-oriented TCP scheduling for microsecond-scale tail latency reduction.
- **Recent ArXiv preprint (Jul 2025):** "Tyche: Composable Isolation as a Foundation to Manage Trust in the Cloud" — full treatment of the Tyche trust-management system; the [`tyche-devel`](https://github.com/epfl-dcsl/tyche-devel) repo remains actively updated (last push Jul 2025).
- **NSDI'25 paper:** "SIRD: A Sender-Informed, Receiver-Driven Datacenter Transport Protocol" — simulator and Caladan implementation repos published.
- **PhD completions:** Konstantinos Prasopoulos (2025) and Charly Castes (2026) graduated or are graduating under Bugnion's supervision.
- **Student award:** PhD student Neelu Kalani won the Qualcomm Innovation Fellowship Europe 2024.
- **Active repos:** `tyche-devel` (Rust, TEE framework), `linux-ktls` (kernel TLS), `fold` (Rust), `schedsim` (Go) all saw recent commits in 2026.
