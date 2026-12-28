[../PROFESSORS.md](../PROFESSORS.md)  

# Nicolas Flammarion

<img src="https://people.epfl.ch/nicolas.flammarion/photo" alt="Nicolas Flammarion" width="150" align="right">

**Lab:** Theory of Machine Learning Laboratory (TML)  
**EPFL profile:** [people.epfl.ch](https://people.epfl.ch/nicolas.flammarion)  
**Web:** [epfl.ch](https://www.epfl.ch/labs/tml/)  
**OpenAlex:** [A5061093552](https://openalex.org/A5061093552)  

Nicolas Flammarion leads the TML lab at EPFL, developing theoretical and algorithmic foundations for machine learning with a focus on transformer/in-context learning theory, fine-tuning dynamics, LLM post-training (RL sharpening), and stochastic optimization.

## Key research

- [TML Lab Website](https://www.epfl.ch/labs/tml/)
- [TML Publications](https://www.epfl.ch/labs/tml/publications/)
- [Google Scholar Profile](https://scholar.google.com/citations?user=7nVGYfgAAAAJ&hl)
- [arXiv: Differentiable Exact Learning (NeurIPS 2026)](https://doi.org/10.48550/arxiv.2611.21486)
- [arXiv: Controlling Sharpening in LLM Post-Training (Nov 2026)](https://doi.org/10.48550/arxiv.2611.03146)
- [arXiv: Induction Heads Interpolate N-Grams (Jul 2026)](https://doi.org/10.48550/arxiv.2607.02800)

## Changelog

### 2026-12-28

### 2026-12-xx

- **Two new preprints** since the last update (2026-10-22):
  - *Differentiable Exact Learning* (Nov 16, 2026) — **accepted at NeurIPS 2026**. Introduces Differentiable Finite-State Transducers (DFSTs) that achieve extreme length generalization on arithmetic and universal-simulation tasks from tiny datasets; proves exact equivalence between learned neural controllers and target algorithms. Code is publicly available at [github.com/fanagor/DEL](https://github.com/fanagor/DEL).
  - *Controlling Sharpening in LLM Post-Training* (Nov 2, 2026, with Andreas Krause) — derives optimal policies for KL-regularized pass@k/max@k objectives in closed form; introduces KAPPO (k Adaptive Pressure for Policy Optimization), an optimizer-agnostic method that controls sharpening in RL fine-tuning of LLMs, achieving multi-completion @k performance at single-completion cost.
- **On the Adversarial Robustness of Discrete Image Tokenizers** (arXiv Feb 2026) has now been published in *Transactions on Machine Learning Research* (TMLR, Dec 2026).
- **FuseLIP** (arXiv Jun 2025) also published in *TMLR* (Aug 2026), now with 7 citations.
- **Mikhail Terekhov (2026)** newly listed among past EPFL PhD students (thesis defended 2026), joining Aditya Vardhan Varre (2026) and the three 2024 graduates.
- Notable citation velocity: *Chain-of-Frames* at CVPR 2026 has 46 citations; *HalluHard* at 26; *Jailbreaking Leading Safety-Aligned LLMs* (ICLR 2025) has reached 722 citations.

### 2026-10-22

- **Three new preprints** since the last update (2026-08-20):
  - *Learning Distributions from Samples and Qualities* (Oct 13, 2026) — extends earlier preference-based learning work to distribution learning from sample/quality pairs.
  - *Two-Timescale Fine-tuning Provably Learns New Features for Two-Layer ReLU Networks* (Sep 28, 2026) — theoretical analysis showing two-timescale fine-tuning can acquire genuinely new features beyond the pretrained initialization.
  - *Statistical Benefits of Fine-Tuning from Pretrained Initialization in Diagonal Linear Networks* (Sep 28, 2026) — companion theory paper characterizing statistical gains of fine-tuning vs. training from scratch in diagonal linear networks.
- A new research thread on **fine-tuning theory** is now clearly emerging (two papers in one day), complementing the existing transformer/in-context-learning and adversarial-robustness tracks.
- **OS-Harm** citation count has grown from 2 to 5, indicating steady community uptake of this safety benchmark.
- **Aditya Vardhan Varre** (2026) is newly listed among past EPFL PhD students (thesis defended in 2026), joining the three 2024 graduates previously recorded.
- The EPFL people page now loads correctly; no change to Flammarion's title (still listed as tenure-track assistant professor in the biography, though listed as "Associate Professor" in the administrative header — consistent with prior profile).

### 2026-08-20

- No materially new developments since the last profile update (2026-07-10). The publication list is unchanged, with the same preprints already recorded: *Induction Heads Interpolate N-Grams* (Jul 2026), *Space-Efficient Language Generation in the Limit* (Jun 2026), *Learning What to Forget* (Jun 2026), *Transformers Learn Latent Mixture Models In-Context via Mirror Descent* (Apr 2026), *Gradient Flow Polarizes Softmax Outputs towards Low-Entropy Solutions* (Mar 2026), and earlier 2026 preprints.
- Three additional preprints from 2025 are now visible in OpenAlex that were not explicitly listed previously: *Exact Learning of Arithmetic with Differentiable Agents* (Nov 2025), *Selective Induction Heads: How Transformers Select Causal Structures In Context* (Sep 2025), and *Learning In-context n-grams with Transformers: Sub-n-grams Are Near-stationary Points* (Aug 2025) — all extending the lab's theoretical study of transformer induction heads and in-context learning.
- *Chain-of-Frames: Advancing Video Understanding in Multimodal LLMs via Frame-Aware Reasoning* (May 2025) and *Learning Parametric Distributions from Samples and Preferences* (May 2025) also newly surfaced, indicating broadening interest in video LLMs and preference-based learning.
- EPFL people page returned a 404; no profile-page changes to report.

### 2026-07-10

- **Initial profile created** (no prior profile existed).
- Active preprint stream in 2025–2026 covering: theoretical analysis of transformer induction heads and n-gram interpolation (*Induction Heads Interpolate N-Grams*, July 2026); space-efficient language generation (*Space-Efficient Language Generation in the Limit*, June 2026); LLM unlearning via token-level importance (*Learning What to Forget*, June 2026); transformers learning latent mixture models via mirror descent (April 2026); softmax gradient-flow dynamics (March 2026); adversarial robustness of discrete image tokenizers (Feb 2026); OOD generalization of multimodal LLM reasoning (Feb 2026); multi-turn hallucination benchmark *HalluHard* (Feb 2026).
- **OS-Harm** (June 2025): a benchmark measuring safety of computer-use agents — already has 2 citations.
- **FuseLIP** (June 2025): multimodal embeddings via early fusion of discrete tokens.
- Received a **Trust & Safety Google Research Award** in 2024.
- Three PhD students completed their theses in 2024: Maria-Luiza Vladarean, Maksym Andriushchenko, and Scott Pesme.
- Lab's research has notably expanded into the **theoretical foundations of LLMs** alongside the established tracks of implicit regularization, adversarial ML, meta-learning, stochastic optimization, and MCMC.
