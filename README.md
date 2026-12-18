# Hi, I'm Anrui Wang 👋

I study **Computer Science and Technology (AI Honors Program)** at **ShanghaiTech University**. My research applies machine learning to biology, with a focus on protein interaction networks, virtual cell models, context-specific synthetic lethality, and scientific agents.

🔗 **Homepage:** https://ENNCELADUS.github.io · **CV:** [View online](https://ENNCELADUS.github.io/cv/)

## Education

- **ShanghaiTech University**, Shanghai, China · Sep 2023 – Jul 2027 (expected)
- B.S. in Computer Science and Technology (AI Honors Program)

## Research

### Deep Learning Framework for Inductive Protein–Protein Interaction (PPI) Prediction

**Advisor:** Prof. Xuming He (SIST, ShanghaiTech) · Dec 2025 – Sep 2026

- Proposed GraSPPI, a motif graph prompt-tuning framework for inductive PPI prediction, to mitigate topological distortion in predicted PPI networks and incorporate network context for unseen proteins.
- Designed a pair-level motif template based on triadic closure to infer shared interaction partners from proteins' intrinsic features and encode them as prompts for PPI prediction.
- Incorporated network-level structural losses to jointly regularize predictions on sampled training subgraphs, preserving the structural properties of the underlying PPI network.
- Evaluated GraSPPI on two leakage-free human PPI benchmarks (PRING across BFS/DFS/RW splits and Bernett): achieved the #1 average rank (1.87 vs. 3.00 for runner-up baseline) across 5 topology metrics over all 3 PRING splits against 7 baselines, the highest AUPRC (0.71) against 9 baselines on Bernett, and the highest complex-pathway recall (0.743) and GO consistency ratio (0.875) on PRING function tasks.

### Context-Specific Synthetic-Lethality (SL) Prediction with Pretrained Virtual Cell Foundation Models

**Advisors:** Prof. Jie Zheng (SIST, ShanghaiTech) and Prof. Lichun Jiang (SIAIS, ShanghaiTech) · Nov 2025 – present

- Develop a deep learning framework based on pretrained AI Virtual Cell foundation models to predict how gene essentiality varies across different cancer cell lines, using multi-omics data.
- Extend the framework toward synthetic lethality (SL) discovery by using the predicted essentiality representations to predict context-specific SL partners in held-out cell lines.
- Orchestrated a staged multi-agent pipeline (Claude Code with up to 4 parallel subagents per stage plus cross-model Codex review) to screen 2,261 candidate studies, retrieve supplements, and extract executable label rules; ran a deterministic Python builder to construct a patient-disjoint benchmark spanning 58 studies, 310 screens, and 77 single-cell-profiled cancer cell lines (44/17/16 train/val/test, 34,690 SL pairs).
- Developed a two-stage deep learning model for context-specific SL prediction by integrating gene knowledge (text descriptions, protein embeddings, and PPI networks) with single-cell transcriptome representations from pretrained AI virtual-cell foundation models, pretraining Stage 1 on DepMap GeneEffect and training Stage 2 with a pairwise SL scoring head on SL labels.
- Evaluated on 16 held-out test cell lines across five metrics (top-10% recall, recall at 10% FPR, AUROC, chance-corrected AUPRC, and cross-line ordering) against multiple published SL baselines: outperformed all baselines on the four ranking metrics (top-10% recall 0.514 vs. 0.395, recall@10% FPR 0.541 vs. 0.383, AUROC 0.789 vs. 0.665, chance-corrected AUPRC 0.314 vs. 0.240).

### Deep Learning and Scientific Agent Framework for Membrane PPI Prediction

**Advisors:** Prof. Xuming He (SIST, ShanghaiTech) and Prof. Wenqing Shui (iHuman Institute, ShanghaiTech) · Jun 2025 – present

- Developed a deep learning model for endogenous transmembrane PPI prediction, contributing to training algorithm design, model architecture optimization, and performance benchmarking.
- Built and Docker-deployed TMPNet, a dedicated interactive web resource that makes our tissue-wide transmembrane protein PPI atlas (4,271 proteins, 182,147 interactions) directly accessible to researchers via UniProt/gene-symbol subgraph search, evidence filtering, and linked 3D AlphaFold3 structures.
- Designing a closed-loop LLM scientific agent framework that pairs a deep learning PPI model with biological evidence under sparse experimental feedback: across recursive self-improvement (RSI) rounds, the agent both upgrades the DL predictor (retraining weights and refining training recipes/architectures) and evolves its own harness (case memory, prompts, tools, and workflows, etc.) while guiding subsequent wet-lab batch selection.

## Publications & Manuscripts

- Wang, A., He, X. **“From Pairs to Networks: Motif Graph Prompt Tuning for Inductive Protein–Protein Interaction Prediction.”** Manuscript under review at the International Conference on Learning Representations (ICLR), 2027.
- Yang, L., Dang, T., Luo, H., Tan, Q., Li, A., Lang, X., Yang, X., Shi, S., Liu, X., Wang, A., et al. **“Proteomics-Informed Prediction of a Tissue-Wide Endogenous Transmembrane Protein Interaction Network.”** Manuscript under review at Nature Biotechnology.
- Wang, A., Wang, C., He, X. **“Closed-Loop LLM Scientific Agents for Protein–Protein Interaction Discovery under Sparse Experimental Feedback.”** Manuscript in preparation.
- Wang, A., Qi, Y., Dai, J., Feng, Y., Yang, J., Zheng, J., Jiang, L. **“Context-Specific Synthetic Lethality Prediction by Integrating Gene Knowledge and Virtual-Cell Representations.”** Manuscript in preparation.

## Selected Projects

### CS290S: Official-Source RAG for ShanghaiTech/SIST QA

May 2026 – Jun 2026

- Led a 3-member team by authoring the project roadmap, defining module milestones, and delegating frontend development and benchmark construction to two teammates while owning the core RAG pipeline and coordinating end-to-end ablations and failure analysis.
- Optimized hybrid retrieval through BM25 + dense retrieval, reciprocal-rank fusion, source diversity constraints, and reranking; improved expected-source hit@5 from 0.74 to 0.89 on the controlled benchmark.
- Integrated a self-hosted Qwen generator with evidence-aware context selection, numbered citations, answer validation, and abstention mechanisms; increased correct answers in manual review from 59/100 to 69/100 and reduced abstentions from 18/100 to 14/100.

### CS181: Hybrid Logic-DQN Minesweeper Solver

Apr 2025 – Jun 2025

- Designed a hierarchical solver combining rule-based logical deduction, exact enumeration and probabilistic sampling under uncertainty, and a DQN fallback (multi-channel tensor states, experience replay, target network).
- Evaluated constraint-programming, probabilistic, pure-DQN, and hybrid policies in controlled benchmarks, achieving 80.90% (6×6) and 74.90% (9×9) win rates and outperforming all baselines.

## Internship Experience

### Huida (Shanghai) Biotechnology Co., Ltd.

AI Drug Data Retrieval Assistant R&D Intern · Shanghai, China · Jul 2025 – Sep 2025

- Built a data ingestion and knowledge-base pipeline for heterogeneous animal-study reports, covering schema parsing, section extraction, semantic chunking, deduplication, and canonical normalization of dose, tumor volume, body/organ weight, and timelines.
- Implemented a traceable retrieval and reasoning pipeline combining LanceDB vector search, BM25 scoring, weighted fusion, metadata filtering, reranking, query decomposition, and section-level citation constraints.
- Packaged the pipeline into a bilingual ToxiRAG assistant (Streamlit UI and CLI ingestion/evaluation tools) and validated retrieval/extraction reliability through benchmark evaluation and failure-case testing.

## Awards & Competitions

### Creating a Moon Colony Using a Space Elevator System

**Mathematical Contest in Modeling (MCM, COMAP) · Honorable Mention · Top 31% of 32,213 teams worldwide · Feb 2026**

Formulated a time-dependent multi-commodity network-flow MILP in Pyomo for a 100M-ton, 100,000-person Moon colony and compared space-elevator, rocket, and hybrid architectures via 1,000-run Monte Carlo failure simulations.

### NIPT Timing Optimization & Fetal Abnormality Determination

**Contemporary Undergraduate Mathematical Contest in Modeling (CUMCM) · Second Prize · Top ~25%, Shanghai Division · Sep 2025**

Modeled Y-chromosome concentration with spline mixed-effects and Weibull/log-logistic AFT models to derive BMI-stratified NIPT testing windows, and evaluated calibrated Elastic-Net and XGBoost classifiers via patient-grouped cross-validation.

## Skills

Python, PyTorch, Git, Linux; machine learning, deep learning; agentic development with coding agents (Claude Code, Codex), multi-agent orchestration, custom agent skills.

## GitHub Stats

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=ENNCELADUS&show_icons=true&theme=default" alt="GitHub Stats" />
</div>

## Connect

- Email: [arwang@shanghaitech.edu.cn](mailto:arwang@shanghaitech.edu.cn)
- Homepage: https://ENNCELADUS.github.io
- GitHub: [@ENNCELADUS](https://github.com/ENNCELADUS)

<div align="center">
  <sub>📍 Shanghai · © 2026 Anrui Wang</sub>
</div>
