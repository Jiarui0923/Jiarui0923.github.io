---
layout: paper
has_breadcrumb: true
has_is_mono: true
pageicon: "fa-solid fa-file-lines"
desc: "The Fifteenth International Conference on Learning Representations"
tags: ["XAI", "Immunology", "TCR-pMHC", "Explainability", "Computational Biology", "Machine Learning"]
paper:
  title: "Explainability from Training with Applications to TCR-Epitope Prediction"
  publication: "The Fifteenth International Conference on Learning Representations"
  date:
    month: April
    year: 2027
  abbr: "ICLR"
  pubicon: "./images/iclr-navbar-logo.svg"
authors:
  - name: "Jiarui Li"
    affiliation: "Department of Computer Science, Tulane University"
    link: "https://www.jiarui-li.com/"
  - name: "Zixiang Yin"
    affiliation: "Department of Computer Science, Tulane University"
    link: "https://zachyin.com/"
  - name: "Samuel J. Landry"
    affiliation: "Department of Biochemistry and Molecular Biology, Tulane University School of Medicine"
    link: "https://medicine.tulane.edu/departments/biochemistry-molecular-biology-tulane-cancer-center-debakey/faculty/samuel-j-landry-phd"
  - name: "Zhengming Ding"
    affiliation: "Department of Computer Science, Tulane University"
    link: "https://www.cs.tulane.edu/~zding1/"
  - name: "Ramgopal R. Mettu"
    affiliation: "Department of Computer Science, Tulane University"
    link: "https://ramgopalmettu.org/"
    corresponding: true
links:
  - name: "Paper"
    link: "https://openreview.net/forum?id=PTf4tPbIbN"
    icon: "fa-regular fa-file"
    expand: true
  - name: "arXiv"
    link: "https://arxiv.org/abs/2609.36354"
    icon: "ai ai-arxiv"
  - name: "GitHub"
    link: "https://github.com/Jiarui0923/TCREFT"
    icon: "fa-brands fa-github"
  - name: "PDF"
    link: "li2027explainability.pdf"
    icon: "fa-solid fa-file-pdf"
citations:
  Bibtex: |
    @inproceedings{li2027explainability,
      title={Explainability from Training with Applications to {TCR}-Epitope Prediction},
      author={Li, Jiarui and Yin, Zixiang and Landry, Samuel J and Ding, Zhengming and Mettu, Ramgopal R},
      booktitle={The Fifteenth International Conference on Learning Representations},
      year={2027},
      url={https://openreview.net/forum?id=PTf4tPbIbN}
    }
  APA: "Li, J., Yin, Z., Landry, S. J., Ding, Z., & Mettu, R. R. (2027). Explainability from Training with Applications to TCR-Epitope Prediction. In The Fifteenth International Conference on Learning Representations."
document:
  centered: false
  footer: "CC BY 4.0"
nav:
  Home: "/"
  Papers: "/papers/"
  ICLR 2027: null
---

Deep learning models have achieved strong performance in artificial intelligence for science, yet their black-box nature limits our understanding of how they learn scientific tasks. Existing methods for interpretability provide limited insight into how models organize evidence and evolve during learning. We introduce explainability from training (EFT), a model-agnostic paradigm that traces model interpretation during training to explain why models rely on specific features and how they organize these features as predictive evidence. We apply EFT to four state-of-the-art T cell receptor (TCR)-epitope prediction models, TCR-SRIM, TULIP, MixTCRpred, and NetTCR-2.2, spanning post-hoc and interpret-by-design approaches as well as transformers and CNNs. To investigate how structural information affects model explanations, we introduce a benchmark, TCR-XAI2, containing 388 unique experimentally resolved TCR-epitope structures, complemented by structures predicted using AlphaFold3, Boltz-2, TCRModel2, tFold-TCR, and OpenFold3. Using EFT with TCR-XAI2, we demonstrate that (1) CNN and transformer models exhibit distinct learning trajectories; (2) TCR α and β evidence can conflict during learning, limiting the benefits of jointly modeling both chains, while MHC information mitigates this; and (3) real versus predicted structural data for TCR-epitope prediction exhibits distinct TCR and peptide feature preferences as well as differing trajectories of model certainty.

![intro](./images/intro.png)
_The **Explainability from Training (EFT)** paradigm tracks model interpretations during training to obtain importance trajectories, clusters them into interpretation trajectories, and organizes them into learning trajectories that provide explanations. The diagram of TCR-epitope binding is from SwiftTCR (Parizi et al., 2026)._
