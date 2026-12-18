# Hi, I'm Anrui Wang 👋

I study **Computer Science and Technology** at **ShanghaiTech University**. My research interests include machine learning, computational biology and bioinformatics, and LLM-based scientific agents. I am currently seeking a Fall 2027 PhD position in Computer Science, Bioinformatics, or Biomedical Engineering.

🔗 **Homepage:** https://ENNCELADUS.github.io · **CV:** [View online](https://ENNCELADUS.github.io/cv/)

## Research

### From Pairs to Networks: Motif Graph Prompt Tuning for Inductive Protein–Protein Interaction Prediction (ICLR 2027)

**Advisor:** Prof. Xuming He (SIST, ShanghaiTech) · Dec 2025 – Sep 2026

PPI predictors trained on individual pairs often assemble topologically distorted networks for unseen proteins. We introduce **GraSPPI**, a graph prompt-tuning framework that incorporates both local and global network topology into inductive protein–protein interaction (PPI) prediction. Specifically, it infers triadic-closure motifs in the PPI network from protein sequences as graph prompts and applies subgraph-level structural losses to preserve degree distributions, edge density, and local clustering. Across two leakage-free human PPI benchmarks (PRING and Bernett), GraSPPI achieves top network-topology fidelity and strong downstream functional performance.

### Predicting Synthetic Lethality Across Unseen Cancer Cell Lines

**Advisors:** Prof. Jie Zheng (SIST, ShanghaiTech) and Prof. Lichun Jiang (SIAIS, ShanghaiTech) · Nov 2025 – present

Generalizing synthetic lethality (SL) prediction to unseen cancer cell lines is challenging because gene dependencies vary across cellular contexts and screening negatives are noisy. We constructed a cell-line-disjoint SL benchmark spanning 52 studies, 504 genetic screens, and 113 human cell lines, and developed a two-stage model integrating gene, protein, PPI network, and virtual-cell representations pretrained on DepMap gene essentiality. Trained with an evidence-weighted loss to downweight uncertain negatives, our model outperforms 10 published baselines on held-out cell lines.

### Deep Learning and Scientific Agent Framework for Membrane PPI Prediction

**Advisors:** Prof. Xuming He (SIST, ShanghaiTech) and Prof. Wenqing Shui (iHuman Institute, ShanghaiTech) · Jun 2025 – present

Transmembrane proteins mediate central cellular signaling yet remain underrepresented in experimental interaction maps. We co-developed a deep learning model to predict tissue-wide endogenous transmembrane PPIs and built **TMPNet**, a Docker-deployed web platform providing searchable access to 182,147 interactions across 4,271 proteins with AlphaFold 3 structures. Building on this predictor, we are developing a closed-loop LLM scientific agent that integrates predictions with biological evidence to prioritize wet-lab validation and iteratively refine the model under sparse experimental feedback.

## Publications & Manuscripts

- **Wang, A.**, He, X. **[“From Pairs to Networks: Motif Graph Prompt Tuning for Inductive Protein–Protein Interaction Prediction.”](https://openreview.net/pdf?id=xwouX5l8pI)** Accepted at the *International Conference on Learning Representations* **(ICLR 2027)**.
- Yang, L., Dang, T., Luo, H., Tan, Q., Li, A., Lang, X., Yang, X., Shi, S., Liu, X., **Wang, A.**, et al. **“Proteomics-Informed Prediction of a Tissue-Wide Endogenous Transmembrane Protein Interaction Network.”** Manuscript under review at *Nature Biotechnology*.
- **Wang, A.**, Qi, Y., Feng, Y., Yang, J., Dai, J., Zheng, J., Jiang, L. **“Generalizable Synthetic Lethality Prediction Across Unseen Contexts.”** Manuscript in preparation for *ISMB/ECCB 2027*.
- **Wang, A.**, Wang, C., Li, A., He, X. **“Closed-Loop LLM Scientific Agents for Protein–Protein Interaction Discovery under Sparse Experimental Feedback.”** Manuscript in preparation.

## Internship Experience

### Huida (Shanghai) Biotechnology Co., Ltd.

AI Drug Data Retrieval Assistant R&D Intern · Shanghai, China · Jul 2025 – Sep 2025

Built a data ingestion and traceable retrieval pipeline for heterogeneous animal-study reports, combining schema normalization, hybrid retrieval with reranking, query decomposition, and section-level citation constraints. Packaged the workflow into ToxiRAG, a bilingual research assistant with interactive and automated evaluation tools validated on benchmark reports.

## Awards & Competitions

### Creating a Moon Colony Using a Space Elevator System

**Mathematical Contest in Modeling (MCM, COMAP) · Honorable Mention · Top 31% of 32,213 teams worldwide · Feb 2026**

### NIPT Timing Optimization & Fetal Abnormality Determination

**Contemporary Undergraduate Mathematical Contest in Modeling (CUMCM) · Second Prize · Top ~25%, Shanghai Division · Sep 2025**

## Teaching Experience

### SI100B: Introduction to Information Science and Technology (Python Section)

Teaching Assistant · ShanghaiTech University · Mar – Jun 2026, Sep 2026 – present

Designed programming assignments, assisted with instruction in introductory Python programming and debugging, and held office hours to provide individualized academic support and environment troubleshooting. Guided students through a text classification project, including PyTorch implementation and Jupyter Notebook usage.

## Skills

- **Programming & Tools:** Python, PyTorch, Git, Linux.
- **Machine Learning & Agentic Systems:** Machine learning, deep learning, multi-agent orchestration, custom agent skill design, and agent-assisted software engineering (Claude Code, Codex, Antigravity).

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
