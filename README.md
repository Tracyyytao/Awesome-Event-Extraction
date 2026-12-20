<h1 align="center">Awesome Event Extraction</h1>

<div align="center">

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)
![GitHub stars](https://img.shields.io/github/stars/Tracyyytao/Awesome-Event-Extraction)
![GitHub forks](https://img.shields.io/github/forks/Tracyyytao/Awesome-Event-Extraction)
![GitHub last commit](https://img.shields.io/github/last-commit/Tracyyytao/Awesome-Event-Extraction)

</div>

A curated and continuously updated collection of papers, datasets, benchmarks, open-source implementations, and other resources for **Event Extraction (EE)**.

If you find this repository helpful, please consider giving it a ⭐!

## 📖 Introduction

Event Extraction (EE) aims to identify and extract structured event
information from unstructured data, including event triggers,
event types, event arguments, and argument roles.

Over the past decades, EE has evolved from rule-based and statistical
methods to neural methods and, more recently, large language model
(LLM)-based approaches. The following figure illustrates the key
milestones in the evolution of event extraction.

<p align="center">
  <img src="./assets/timeline.png" width="95%" alt="Milestones in the Evolution of Event Extraction">
</p>

<p align="center">
  <em>Milestones in the Evolution of Event Extraction</em>
</p>

This repository provides a systematic organization of research
on event extraction from the perspectives of modeling paradigms,
complex extraction scenarios, and future research directions.

## 📑 Table of Contents

- [Datasets](#-datasets)
- [Neural Methods](#-neural-methods)
- [LLM-based Approaches](#-llm-based-approaches)
- [Challenges](#-challenges)
- [Future Directions](#-future-directions)
- [Benchmarks](#-benchmarks)
- [Contributing](#-contributing)
- [Citation](#-citation)

## 📊 Datasets

This section summarizes representative datasets for Event Extraction (EE), covering both text-based and multimodal scenarios.

### Text-based EE Datasets

| Corpus Name | Year | Modality | Event Types | Event Subtypes | Size | Domain | Granularity | Language |
|---|:---:|---|:---:|:---:|---|---|---|---|
| MUC-4 | 1992 | Text | 6 | – | 1,700 docs | Terrorism | Document | EN |
| ACE 2005 | 2006 | Text | 8 | 33 | ≈ 1,800 docs | General | Sentence | EN / ZH / AR |
| Rich ERE | 2015 | Text | 9 | 38 | 591 docs | General | Document | EN / ZH / ES |
| TAC-KBP | 2017 | Text | 8 | 18 | 500 docs | General | Document | EN / ZH / ES |
| ChFinAnn | 2019 | Text | 5 | – | 32,040 docs | Finance | Document | ZH |
| RAMS | 2020 | Text | – | 139 | 3,993 docs | General | Document | EN |
| MAVEN | 2020 | Text | 5 | 168 | 4,480 docs | General | Sentence | EN |
| WikiEvents | 2021 | Text | – | 50 | 246 docs | General | Document | EN |
| CFinDEE | 2024 | Text | 6 | 22 | 16,372 docs | Finance | Document | ZH |
| CMNEE | 2024 | Text | 8 | – | 17,000 docs | Military | Document | ZH |
| DEIE | 2024 | Text | 12 | 64 | 20,000 docs | General | Document | ZH |
| DocFEE | 2025 | Text | 9 | – | 19,044 docs | Finance | Document | ZH |

### Multimodal EE Datasets

| Corpus Name | Year | Modality | Event Types | Event Subtypes | Size | Domain | Granularity | Language |
|---|:---:|---|:---:|:---:|---|---|---|---|
| imSitu | 2016 | Image | 504 | – | 126,102 images | General | – | EN |
| M2E2 | 2020 | Text+Image | 8 | – | 245 docs | General | – | EN |
| VM2E2 | 2021 | Text+Video | 16 | – | 860 video-article pairs | General | – | EN |
| VOA News | 2022 | Text+Image | 187 | – | 106,875 image-caption pairs | General | – | EN |
| SpeechEE | 2024 | Audio | – | – | 54,825 samples | Multi-domain | – | EN / ZH |
| MUIE | 2024 | Text+Image+Audio+Video | – | – | 3,000 samples | General | – | EN |
| CMMEvent | 2025 | Text+Image | 13 | 34 | 5,184 docs | General | – | ZH |
| imSitu-MEE | 2026 | Text+Image | 8 | – | – | General | – | EN |

**Abbreviations:** EN = English; ZH = Chinese; AR = Arabic; ES = Spanish.

### Text-based EE Datasets

- **MUC** — [Message Understanding Conference-6: A Brief History](https://aclanthology.org/C96-1079/) (COLING 1996).

- **ACE** — [The Automatic Content Extraction (ACE) Program: Tasks, Data, and Evaluation](https://aclanthology.org/L04-1011/) (LREC 2004).

- **ChFinAnn** — [Doc2EDAG: An End-to-End Document-level Framework for Chinese Financial Event Extraction](https://aclanthology.org/D19-1032/) (EMNLP-IJCNLP 2019). [[Code & Data](https://github.com/dolphin-zs/Doc2EDAG)]

- **RAMS** — [Multi-Sentence Argument Linking](https://aclanthology.org/2020.acl-main.718/) (ACL 2020). [[Dataset](http://nlp.jhu.edu/rams/)]

- **MAVEN** — [MAVEN: A Massive General Domain Event Detection Dataset](https://aclanthology.org/2020.emnlp-main.129/) (EMNLP 2020). [[Code & Data](https://github.com/THU-KEG/MAVEN-dataset)]

- **WikiEvents** — [Document-Level Event Argument Extraction by Conditional Generation](https://aclanthology.org/2021.naacl-main.69/) (NAACL 2021). [[Code & Data](https://github.com/raspberryice/gen-arg)]

- **Chinese Financial EE Dataset** — [A Chinese Fine-grained Financial Event Extraction Dataset](https://doi.org/10.1145/3543873.3587578) (WWW 2023).

- **CFinDEE** — [CFinDEE: A Chinese Fine-Grained Financial Dataset for Document-Level Event Extraction](https://doi.org/10.1145/3589335.3651921) (WWW 2024).

- **CMNEE** — [CMNEE: A Large-Scale Document-Level Event Extraction Dataset Based on Open-Source Chinese Military News](https://github.com/Mzzzhu/CMNEE) (LREC-COLING 2024). [[Code & Data](https://github.com/Mzzzhu/CMNEE)]

- **DEIE** — [DEIE: Benchmarking Document-level Event Information Extraction with a Large-scale Chinese News Dataset](https://github.com/Lilice-r/DEIE) (LREC-COLING 2024). [[Code & Data](https://github.com/Lilice-r/DEIE)]

- **DocFEE** — [A Dataset for Document Level Chinese Financial Event Extraction](https://doi.org/10.1038/s41597-025-05083-9) (Scientific Data 2025).


### Multimodal EE Datasets

- **imSitu** — [Situation Recognition: Visual Semantic Role Labeling for Image Understanding](https://arxiv.org/abs/1603.06918) (CVPR 2016). [[Dataset](https://imsitu.org/)]

- **M2E2** — [Cross-media Structured Common Space for Multimedia Event Extraction](https://aclanthology.org/2020.acl-main.230/) (ACL 2020). [[Code & Data](http://blender.cs.illinois.edu/software/m2e2)]

- **VM2E2** — [Joint Multimedia Event Extraction from Video and Article](https://aclanthology.org/2021.findings-emnlp.8/) (Findings of EMNLP 2021).

- **VOA News** — [CLIP-Event: Connecting Text and Images with Event Structures](https://arxiv.org/abs/2201.05078) (CVPR 2022). [[Code & Data](https://github.com/limanling/clip-event)]

- **SpeechEE** — [SpeechEE: A Novel Benchmark for Speech Event Extraction](https://doi.org/10.1145/3664647.3680669) (ACM MM 2024). [[Project](https://SpeechEE.github.io/)]

- **MUIE** — [Recognizing Everything from All Modalities at Once: Grounded Multimodal Universal Information Extraction](https://aclanthology.org/2024.findings-acl.863/) (Findings of ACL 2024). [[Project](https://haofei.vip/MUIE)]

- **CMMEvent** — [Cross-modal Event Extraction via Visual Event Grounding and Semantic Relation Filling](https://doi.org/10.1016/j.ipm.2024.104027) (Information Processing & Management 2025).

- **imSitu-MEE** — [LLaVA-MS-PIT: Multi-Modal Schema-Guided Progressive Instruction Tuning for Multi-Modal Event Extraction](https://ojs.aaai.org/index.php/AAAI/article/download/40770/44731) (AAAI 2026). [[Code & Data](https://github.com/zhanghuiecho/LLaVA-MS-PIT)]


## 🧠 Neural Methods

### Classification-based Methods

- **2015** — [Event Extraction via Dynamic Multi-Pooling Convolutional Neural Networks](https://aclanthology.org/P15-1017/). *ACL-IJCNLP 2015*. [[PDF](https://aclanthology.org/P15-1017.pdf)]

- **2015** — [Event Detection and Domain Adaptation with Convolutional Neural Networks](https://aclanthology.org/P15-2060/). *ACL-IJCNLP 2015*. [[PDF](https://aclanthology.org/P15-2060.pdf)]

- **2016** — [Joint Event Extraction via Recurrent Neural Networks](https://aclanthology.org/N16-1034/). *NAACL-HLT 2016*. [[PDF](https://aclanthology.org/N16-1034.pdf)]

- **2019** — [Distilling Discrimination and Generalization Knowledge for Event Detection via Δ-Representation Learning](https://aclanthology.org/P19-1429/). *ACL 2019*. [[PDF](https://aclanthology.org/P19-1429.pdf)]

- **2020** — [Exploring Disorder-Aware Attention for Clinical Event Extraction](https://doi.org/10.1145/3372328). *ACM TOMM 2020*. [[PDF](https://doi.org/10.1145/3372328)]

- **2020** — [Semi-supervised New Event Type Induction and Event Detection](https://aclanthology.org/2020.emnlp-main.53/). *EMNLP 2020*. [[PDF](https://aclanthology.org/2020.emnlp-main.53.pdf)] [[Code](https://github.com/wilburOne/SSVQVAE)]
- **2020** — [LSTM-Based End-to-End Framework for Biomedical Event Extraction](https://doi.org/10.1109/TCBB.2019.2916346). *IEEE/ACM Transactions on Computational Biology and Bioinformatics, 17(6), 2020*. [[PDF](https://doi.org/10.1109/TCBB.2019.2916346)] [[Code](https://github.com/deardelia/LSTM-based-end-to-end-for-biomedical-event-extraction)]


### Sequence Labeling-based Methods

- **2020** — [Biomedical Event Extraction as Sequence Labeling](https://aclanthology.org/2020.emnlp-main.431/). *EMNLP 2020*. [[PDF](https://aclanthology.org/2020.emnlp-main.431.pdf)]

- **2021** — [Modeling Document-Level Context for Event Detection via Important Context Selection](https://aclanthology.org/2021.emnlp-main.439/). *EMNLP 2021*. [[PDF](https://aclanthology.org/2021.emnlp-main.439.pdf)]

- **2022** — [Explicit Role Interaction Network for Event Argument Extraction](https://aclanthology.org/2022.findings-emnlp.254/). *Findings of EMNLP 2022*. [[PDF](https://aclanthology.org/2022.findings-emnlp.254.pdf)]

- **2022** — [Chinese Event Extraction via Graph Attention Network](https://doi.org/10.1145/3494533). *ACM Transactions on Asian and Low-Resource Language Information Processing, 21(4), 2022*.

- **2022** — [Balancing Precision and Recall for Neural Biomedical Event Extraction](https://doi.org/10.1109/TASLP.2022.3161146). *IEEE/ACM Transactions on Audio, Speech, and Language Processing, 30, 2022*. [[Code](https://github.com/appleml/event_extraction)]

- **2024** — [Enhancing Chinese Event Extraction with Event Trigger Structures](https://doi.org/10.1145/3663567). *ACM Transactions on Asian and Low-Resource Language Information Processing, 23(7), 2024*.

### Span-based Methods

- **2020** — [A Two-Step Approach for Implicit Event Argument Detection](https://aclanthology.org/2020.acl-main.667/). *ACL 2020*. [[PDF](https://aclanthology.org/2020.acl-main.667.pdf)]

- **2022** — [A Two-Stream AMR-enhanced Model for Document-level Event Argument Extraction](https://aclanthology.org/2022.naacl-main.370/). *NAACL 2022*. [[PDF](https://aclanthology.org/2022.naacl-main.370.pdf)] [[Code](https://github.com/PKUnlp-icler/TSAR)]

- **2023** — [Enhancing Document-level Event Argument Extraction with Contextual Clues and Role Relevance](https://aclanthology.org/2023.findings-acl.817/). *Findings of ACL 2023*. [[PDF](https://aclanthology.org/2023.findings-acl.817.pdf)]

- **2024** — [Span-based Few-shot Event Detection via Aligning External Knowledge](https://doi.org/10.1016/j.neunet.2024.106327). *Neural Networks, 176, 106327 (2024)*. [[Code & Data](https://github.com/rickltt/FewShot_ED)]

- **2025** — [Event Pattern-Instance Graph: A Multi-Round Role Representation Learning Strategy for Document-Level Event Argument Extraction](https://aclanthology.org/2025.findings-acl.94/). *Findings of ACL 2025*. [[PDF](https://aclanthology.org/2025.findings-acl.94.pdf)]

- **2026** — [Document-level Event Argument Extraction by Leveraging Span Boundaries and Argument Dependencies](https://doi.org/10.1016/j.neucom.2025.132127). *Neurocomputing, 664, 132127 (2026)*.

### MRC-based Methods

- **2020** — [Event Extraction as Machine Reading Comprehension](https://aclanthology.org/2020.emnlp-main.128/). *EMNLP 2020*. [[PDF](https://aclanthology.org/2020.emnlp-main.128.pdf)] [[Code](https://github.com/jianliu-ml/EEasMRC)]

- **2020** — [Event Extraction by Answering (Almost) Natural Questions](https://aclanthology.org/2020.emnlp-main.49/). *EMNLP 2020*. [[PDF](https://aclanthology.org/2020.emnlp-main.49.pdf)] [[Code](https://github.com/xinyadu/eeqa)]

- **2021** — [Trigger is Not Sufficient: Exploiting Frame-aware Knowledge for Implicit Event Argument Extraction](https://aclanthology.org/2021.acl-long.360/). *ACL-IJCNLP 2021*.

- **2022** — [Reinforcement Learning-Based Dialogue Guided Event Extraction to Exploit Argument Relations](https://doi.org/10.1109/TASLP.2021.3138670). *IEEE/ACM TASLP 2022*.

- **2023** — [Event Extraction as Question Generation and Answering](https://aclanthology.org/2023.acl-short.143/). *ACL 2023*. [[PDF](https://aclanthology.org/2023.acl-short.143.pdf)] [[Code](https://github.com/dataminr-ai/Event-Extraction-as-Question-Generation-and-Answering)]

- **2024** — [Event Extraction as Machine Reading Comprehension with Question-Context Bridging](https://doi.org/10.1016/j.knosys.2024.112041). *Knowledge-Based Systems, 299, 112041 (2024)*. [[Paper](https://www.sciencedirect.com/science/article/pii/S0950705124006750)]

### Generation-based Methods

- **2021** — [Text2Event: Controllable Sequence-to-Structure Generation for End-to-end Event Extraction](https://aclanthology.org/2021.acl-long.217/). *ACL-IJCNLP 2021*. [[PDF](https://aclanthology.org/2021.acl-long.217.pdf)] [[Code](https://github.com/luyaojie/text2event)]

- **2022** — [DEGREE: A Data-Efficient Generation-Based Event Extraction Model](https://aclanthology.org/2022.naacl-main.138/). *NAACL 2022*. [[PDF](https://aclanthology.org/2022.naacl-main.138.pdf)]

- **2022** — [Dynamic Prefix-Tuning for Generative Template-based Event Extraction](https://aclanthology.org/2022.acl-long.358/). *ACL 2022*. [[PDF](https://aclanthology.org/2022.acl-long.358.pdf)]

- **2023** — [KC-GEE: Knowledge-Based Conditioning for Generative Event Extraction](https://doi.org/10.1007/s11280-023-01216-5). *World Wide Web, 26, 3983–3999 (2023)*. [[Paper](https://link.springer.com/article/10.1007/s11280-023-01216-5)]

- **2023** — [AMPERE: AMR-Aware Prefix for Generation-Based Event Argument Extraction Model](https://aclanthology.org/2023.acl-long.615/). *ACL 2023*. [[PDF](https://aclanthology.org/2023.acl-long.615.pdf)]

- **2023** — [DICE: Data-Efficient Clinical Event Extraction with Generative Models](https://aclanthology.org/2023.acl-long.886/). *ACL 2023*. [[PDF](https://aclanthology.org/2023.acl-long.886.pdf)]

- **2024** — [Generative Biomedical Event Extraction With Constrained Decoding Strategy](https://doi.org/10.1109/TCBB.2024.3480088). *IEEE/ACM Transactions on Computational Biology and Bioinformatics, 21(6), 2471–2484 (2024)*. [[Paper](https://ieeexplore.ieee.org/document/10716286)]

- **2025** — [Multi-hierarchical Error-aware Contrastive Learning for Event Argument Extraction](https://doi.org/10.1016/j.knosys.2024.112889). *Knowledge-Based Systems, 309, 112889 (2025)*. [[Paper](https://www.sciencedirect.com/science/article/pii/S0950705124015235)]

## 🤖 LLM-based Approaches

### Prompt-based Approaches

- **2023** — [ChatIE: Zero-Shot Information Extraction via Chatting with ChatGPT](https://arxiv.org/abs/2302.10205). *arXiv 2023*. [[Code](https://github.com/cocacola-lab/ChatIE)]

- **2023** — [Code4Struct: Code Generation for Few-Shot Event Structure Prediction](https://aclanthology.org/2023.acl-long.202/). *ACL 2023*. [[PDF](https://aclanthology.org/2023.acl-long.202.pdf)]

- **2024** — [TISE: A Tripartite In-context Selection Method for Event Argument Extraction](https://aclanthology.org/2024.naacl-long.101/). *NAACL 2024*. [[PDF](https://aclanthology.org/2024.naacl-long.101.pdf)]

- **2024** — [LLMs Learn Task Heuristics from Demonstrations: A Heuristic-Driven Prompting Strategy for Document-Level Event Argument Extraction](https://aclanthology.org/2024.acl-long.647/). *ACL 2024*. [[PDF](https://aclanthology.org/2024.acl-long.647.pdf)] [[Code](https://github.com/hzzhou01/HD-LoA-Prompting)]

- **2024** — [ULTRA: Unleash LLMs' Potential for Event Argument Extraction through Hierarchical Modeling and Pair-wise Self-Refinement](https://aclanthology.org/2024.findings-acl.487/). *Findings of ACL 2024*. [[PDF](https://aclanthology.org/2024.findings-acl.487.pdf)]

- **2025** — [Automatic Prompt Design via Particle Swarm Optimization Driven LLM for Efficient Medical Information Extraction](https://doi.org/10.1016/j.swevo.2025.101922). *Swarm and Evolutionary Computation, 95, 101922 (2025)*. [[Paper](https://www.sciencedirect.com/science/article/pii/S221065022500080X)]

- **2025** — [A Large Language Model-enhanced Argument Extraction and Clustering Model for Urban Hotspot Event Detection Using Crowdsourced Data](https://doi.org/10.1016/j.eswa.2025.128760). *Expert Systems with Applications, 293, 128760 (2025)*.

- **2025** — [Document-level Event Extraction from Italian Crime News Using Minimal Data](https://doi.org/10.1016/j.knosys.2025.113386). *Knowledge-Based Systems, 317, 113386 (2025)*. [[Dataset](https://github.com/federicarollo/Italian-Crime-News)] [[Code & Prompts](https://github.com/federicarollo/Document-Level-Event-Extraction)]

### Fine-tuning-based Approaches

- **2024** — [Improving Event Definition Following For Zero-Shot Event Detection](https://aclanthology.org/2024.acl-long.157/). *ACL 2024*. [[PDF](https://aclanthology.org/2024.acl-long.157.pdf)] [[Code & Data](https://zefan-cai.github.io/research/zeroed/)]

- **2024** — [Towards Better Question Generation in QA-based Event Extraction](https://aclanthology.org/2024.findings-acl.535/). *Findings of ACL 2024*. [[PDF](https://aclanthology.org/2024.findings-acl.535.pdf)] [[Code](https://github.com/Rcrossmeister/RLQG)]

- **2025** — [Event Extraction Based on Self-Data Augmentation with Large Language Models](https://doi.org/10.1007/s12293-025-00436-8). *Memetic Computing, 17, 2025*.

- **2025** — [Instruction-Tuning LLMs for Event Extraction with Annotation Guidelines](https://aclanthology.org/2025.findings-acl.677/). *Findings of ACL 2025*. [[PDF](https://aclanthology.org/2025.findings-acl.677.pdf)]

- **2026** — [HTMR: Hybrid Token Masking Reinforcement Learning with Verifiable Rewards for Event Argument Extraction with Multi-Perspective Reasoning](https://aclanthology.org/2026.acl-long.910/). *ACL 2026*. [[PDF](https://aclanthology.org/2026.acl-long.910.pdf)] [[Code](https://github.com/York-Gold/HTMR-EAE)]

- **2026** — [EAGER: Enhancing Generative Event Extraction via Reinforcement Learning with Verifiable Rewards](https://aclanthology.org/2026.findings-emnlp.1302/). *Findings of EMNLP 2026*. [[PDF](https://aclanthology.org/2026.findings-emnlp.1302.pdf)]

### Knowledge-augmented Approaches

- **2024** — [Is a Large Language Model a Good Annotator for Event Extraction?](https://ojs.aaai.org/index.php/AAAI/article/download/29730/31254). *AAAI 2024*. [[PDF](https://ojs.aaai.org/index.php/AAAI/article/download/29730/31254)]

- **2024** — [STAR: Boosting Low-Resource Information Extraction by Structure-to-Text Data Generation with Large Language Models](https://arxiv.org/abs/2305.15090). *AAAI 2024*. [[PDF](https://arxiv.org/pdf/2305.15090)]

- **2024** — [CEAN: Contrastive Event Aggregation Network with LLM-based Augmentation for Event Extraction](https://aclanthology.org/2024.eacl-long.19/). *EACL 2024*. [[PDF](https://aclanthology.org/2024.eacl-long.19.pdf)]

- **2024** — [Collaborate SLM and LLM with Latent Answers for Event Detection](https://www.sciencedirect.com/science/article/pii/S0950705124013182). *Knowledge-Based Systems, 305, 112684 (2024)*.

- **2024** — [EE-LCE: An Event Extraction Framework Based on LLM-Generated CoT Explanation](https://scholar.google.com/scholar?q=EE-LCE+An+Event+Extraction+Framework+Based+on+LLM-Generated+CoT+Explanation).

- **2024** — [LC4EE: LLMs as Good Corrector for Event Extraction](https://aclanthology.org/2024.findings-acl.715/). *Findings of ACL 2024*. [[PDF](https://aclanthology.org/2024.findings-acl.715.pdf)]

- **2024** — [Thinking about How to Extract: Energizing LLMs' Emergence Capabilities for Document-level Event Argument Extraction](https://aclanthology.org/2024.findings-acl.328/). *Findings of ACL 2024*. [[PDF](https://aclanthology.org/2024.findings-acl.328.pdf)]

- **2024** — [Decompose, Enrich, and Extract! Schema-aware Event Extraction using LLMs](https://arxiv.org/abs/2406.01045). *Information Fusion 2024*. [[IEEE Paper](https://ieeexplore.ieee.org/document/10706385)]

- **2025** — [Adaptive Schema-aware Event Extraction with Retrieval-Augmented Generation](https://aclanthology.org/2025.findings-emnlp.419/). *Findings of EMNLP 2025*. [[PDF](https://aclanthology.org/2025.findings-emnlp.419.pdf)]

- **2025** — [Towards Event Extraction with Massive Types: LLM-based Collaborative Annotation and Partitioning Extraction](https://aclanthology.org/2025.emnlp-main.1743/). *EMNLP 2025*. [[PDF](https://aclanthology.org/2025.emnlp-main.1743.pdf)]

- **2026** — [LAMPEAE: LLM-Augmented Manifold Probing for Adaptive Event Argument Extraction](https://aclanthology.org/2026.emnlp-main.105/). *EMNLP 2026*. [[PDF](https://aclanthology.org/2026.emnlp-main.105.pdf)]

- **2026** — [Bring Order to the Jumbled Input: Layered Attention for Large Language Model Based Event Argument Extraction](https://www.sciencedirect.com/science/article/pii/S095219762503430X). *Engineering Applications of Artificial Intelligence, 165, 113399 (2026)*.

### Reasoning & Agent-based Approaches

- **2024** — [Debate as Optimization: Adaptive Conformal Prediction and Diverse Retrieval for Event Extraction](https://aclanthology.org/2024.findings-emnlp.958/). *Findings of EMNLP 2024*. [[PDF](https://aclanthology.org/2024.findings-emnlp.958.pdf)] [[Code](https://github.com/VT-NLP/DAO-EE)]

- **2025** — [ToP: a Structured Pathway for Document-level Information Extraction with Large Language Models](https://doi.org/10.1109/IJCNN64981.2025.11227926). *IJCNN 2025*.

- **2025** — [DiCoRe: Enhancing Zero-shot Event Detection via Divergent-Convergent LLM Reasoning](https://aclanthology.org/2025.emnlp-main.1038/). *EMNLP 2025*. [[PDF](https://aclanthology.org/2025.emnlp-main.1038.pdf)]

- **2025** — [REAR: Reinforced Reasoning Optimization for Event Argument Extraction with Relation-Aware Support](https://aclanthology.org/2025.findings-emnlp.421/). *Findings of EMNLP 2025*. [[PDF](https://aclanthology.org/2025.findings-emnlp.421.pdf)] [[Code](https://github.com/jwluo-ai/REAR)]

- **2025** — [Reflective Agreement: Combining Self-Mixture of Agents with a Sequence Tagger for Robust Event Extraction](https://aclanthology.org/2025.emnlp-main.1550/). *EMNLP 2025*. [[PDF](https://aclanthology.org/2025.emnlp-main.1550.pdf)]

- **2026** — [Extracting Events Like Code: A Multi-Agent Programming Framework for Zero-Shot Event Extraction](https://ojs.aaai.org/index.php/AAAI/article/view/40346). *AAAI 2026*. [[PDF](https://ojs.aaai.org/index.php/AAAI/article/download/40346/44307)] [[Code](https://github.com/UESTC-GQJ/AEC)]

## 🎯 Challenges

### Document-Level Event Extraction

- **2021** — [Document-level Event Extraction via Heterogeneous Graph-based Interaction Model with a Tracker](https://aclanthology.org/2021.acl-long.207/). *ACL-IJCNLP 2021*. [[PDF](https://aclanthology.org/2021.acl-long.207.pdf)] [[Code](https://github.com/RunxinXu/GIT)]

- **2022** — [Document-Level Event Argument Extraction via Optimal Transport](https://aclanthology.org/2022.findings-acl.130/). *Findings of ACL 2022*. [[PDF](https://aclanthology.org/2022.findings-acl.130.pdf)]

- **2023** — [Document-Level Event Argument Extraction With A Chain Reasoning Paradigm](https://aclanthology.org/2023.acl-long.534/). *ACL 2023*. [[PDF](https://aclanthology.org/2023.acl-long.534.pdf)]

- **2024** — [Document-Level Event Extraction via Information Interaction Based on Event Relation and Argument Correlation](https://aclanthology.org/2024.lrec-main.459/). *LREC-COLING 2024*. [[PDF](https://aclanthology.org/2024.lrec-main.459.pdf)]

- **2024** — [Token-Event-Role Structure-Based Multi-Channel Document-Level Event Extraction](https://doi.org/10.1145/3643885). *ACM Transactions on Information Systems, 42(4), 2024*.

- **2024** — [Separation and Fusion: A Novel Multiple Token Linking Model for Event Argument Extraction](https://aclanthology.org/2024.naacl-long.361/). *NAACL 2024*. [[PDF](https://aclanthology.org/2024.naacl-long.361.pdf)]

- **2024** — [Harvesting Events from Multiple Sources: Towards a Cross-Document Event Extraction Paradigm](https://aclanthology.org/2024.findings-acl.108/). *Findings of ACL 2024*. [[PDF](https://aclanthology.org/2024.findings-acl.108.pdf)] [[Code & Data](https://github.com/cooper12121/CLES)]

- **2025** — [Soft Syntactic Reinforcement for Neural Event Extraction](https://aclanthology.org/2025.naacl-long.482/). *NAACL 2025*. [[PDF](https://aclanthology.org/2025.naacl-long.482.pdf)] [[Code](https://github.com/Anran971/sre-naacl25)]

- **2025** — [A Two-Stage Model for Unified Sentence- and Document-Level Biomedical Event Extraction](https://doi.org/10.1016/j.engappai.2025.112001). *Engineering Applications of Artificial Intelligence, 161, 112001 (2025)*.

- **2025** — [Multi-Document Event Extraction Using Large and Small Language Models](https://aclanthology.org/2025.emnlp-main.963/). *EMNLP 2025*. [[PDF](https://aclanthology.org/2025.emnlp-main.963.pdf)]

- **2026** — [A Joint Learning Framework for Document-Level Event Extraction](https://doi.org/10.1109/TNNLS.2026.3678139). *IEEE Transactions on Neural Networks and Learning Systems, 37(10), 5559–5568 (2026)*.

### Open-Domain Event Extraction

- **2018** — [Open-Domain Event Detection using Distant Supervision](https://aclanthology.org/C18-1074/). *COLING 2018*. [[PDF](https://aclanthology.org/C18-1074.pdf)]

- **2019** — [Open Domain Event Extraction Using Neural Latent Variable Models](https://aclanthology.org/P19-1276/). *ACL 2019*. [[PDF](https://aclanthology.org/P19-1276.pdf)]

- **2020** — [Towards Open Domain Event Trigger Identification using Adversarial Domain Adaptation](https://aclanthology.org/2020.acl-main.677/). *ACL 2020*. [[PDF](https://aclanthology.org/2020.acl-main.677.pdf)] [[Code](https://github.com/aakanksha19/ODETTE)]

- **2022** — [Title2Event: Benchmarking Open Event Extraction with a Large-scale Chinese Title Dataset](https://aclanthology.org/2022.emnlp-main.437/). *EMNLP 2022*. [[PDF](https://aclanthology.org/2022.emnlp-main.437.pdf)] [[Dataset & Code](https://open-event-hub.github.io/title2event/)]

- **2023** — [A Multi-channel Hierarchical Graph Attention Network for Open Event Extraction](https://doi.org/10.1145/3528668). *ACM Transactions on Information Systems, 41(1), Article 20 (2023)*.

### Low-Resource Event Extraction

- **2018** — [Zero-Shot Transfer Learning for Event Extraction](https://aclanthology.org/P18-1201/). *ACL 2018*. [[PDF](https://aclanthology.org/P18-1201.pdf)] [[Code](https://github.com/wilburOne/ZeroShotEvent)]

- **2020** — [Exploiting the Matching Information in the Support Set for Few Shot Event Classification](https://doi.org/10.1007/978-3-030-47436-2_18). *PAKDD 2020*.

- **2022** — [Learning Event Extraction From a Few Guideline Examples](https://doi.org/10.1109/TASLP.2022.3202123). *IEEE/ACM Transactions on Audio, Speech, and Language Processing, 30, 2955–2967 (2022)*. [[Code](https://github.com/Raising-hrx/Few-Example-Event-Extraction)]

- **2023** — [Knowledge-Aware Few Shot Learning for Event Detection from Short Texts](https://doi.org/10.1109/ICASSP49357.2023.10095891). *ICASSP 2023*.

- **2023** — [Zero- and Few-Shot Event Detection via Prompt-Based Meta Learning](https://aclanthology.org/2023.acl-long.440/). *ACL 2023*. [[PDF](https://aclanthology.org/2023.acl-long.440.pdf)]

- **2024** — [KeyEE: Enhancing Low-Resource Generative Event Extraction with Auxiliary Keyword Sub-Prompt](https://doi.org/10.26599/BDMA.2023.9020036). *Big Data Mining and Analytics, 7(2), 547–560 (2024)*.

- **2024** — [Targeted Augmentation for Low-Resource Event Extraction](https://aclanthology.org/2024.findings-naacl.275/). *Findings of NAACL 2024*. [[PDF](https://aclanthology.org/2024.findings-naacl.275.pdf)] [[Code](https://github.com/VT-NLP/TALOR-EE)]

- **2025** — [SNaRe: Domain-aware Data Generation for Low-Resource Event Detection](https://aclanthology.org/2025.emnlp-main.1039/). *EMNLP 2025*. [[PDF](https://aclanthology.org/2025.emnlp-main.1039.pdf)] [[Code](https://github.com/PlusLabNLP/SNaRe)]

- **2026** — [Zero- and Few-Shot Chinese Cybersecurity Event Detection via Meta-Distillation Learning](https://doi.org/10.1016/j.ipm.2025.104344). *Information Processing & Management, 63, 104344 (2026)*. [[Code & Data](https://github.com/vegetable-edu/CCED)]

### Cross-Lingual Event Extraction

- **2018** — [Event Detection via Gated Multilingual Attention Mechanism](https://ojs.aaai.org/index.php/AAAI/article/view/11919). *AAAI 2018*. [[PDF](https://ojs.aaai.org/index.php/AAAI/article/download/11919/11778)]

- **2019** — [Neural Cross-Lingual Event Detection with Minimal Parallel Resources](https://aclanthology.org/D19-1068/). *EMNLP-IJCNLP 2019*. [[PDF](https://aclanthology.org/D19-1068.pdf)]

- **2022** — [Multilingual Generative Language Models for Zero-Shot Cross-Lingual Event Argument Extraction](https://aclanthology.org/2022.acl-long.318/). *ACL 2022*. [[PDF](https://aclanthology.org/2022.acl-long.318.pdf)]

- **2022** — [Translation-Based Implicit Annotation Projection for Zero-Shot Cross-Lingual Event Argument Extraction](https://doi.org/10.1145/3477495.3531808). *SIGIR 2022*. [[Paper](https://dl.acm.org/doi/10.1145/3477495.3531808)]

- **2023** — [Zero-Shot Cross-Lingual Event Argument Extraction with Language-Oriented Prefix-Tuning](https://ojs.aaai.org/index.php/AAAI/article/view/26482). *AAAI 2023*. [[PDF](https://ojs.aaai.org/index.php/AAAI/article/download/26482/26254)]

- **2023** — [Bridging the Gap between Native Text and Translated Text through Adversarial Learning: A Case Study on Cross-Lingual Event Extraction](https://aclanthology.org/2023.findings-eacl.57/). *Findings of EACL 2023*. [[PDF](https://aclanthology.org/2023.findings-eacl.57.pdf)] [[Code](https://github.com/Perfec-Yu/CrossIE)]

- **2024** — [SPEED++: A Multilingual Event Extraction Framework for Epidemic Prediction and Preparedness](https://aclanthology.org/2024.emnlp-main.720/). *EMNLP 2024*. [[PDF](https://aclanthology.org/2024.emnlp-main.720.pdf)]

- **2024** — [Event Extraction in Basque: Typologically Motivated Cross-Lingual Transfer-Learning Analysis](https://aclanthology.org/2024.lrec-main.568/). *LREC-COLING 2024*. [[PDF](https://aclanthology.org/2024.lrec-main.568.pdf)] [[Code & Data](https://github.com/ixa-ehu/EusIE)]

- **2024** — [A Syntax-enhanced Parameter Generation Network for Multi-source Cross-lingual Event Extraction](https://doi.org/10.1016/j.knosys.2024.111585). *Knowledge-Based Systems, 292, 111585 (2024)*.

### Multimodal EE Papers

#### 1. Text-dominant Methods

- **2017** — [Improving Event Extraction via Multimodal Integration](https://doi.org/10.1145/3123266.3123294). *ACM Multimedia 2017*.

#### 2. Cross-modal Joint Modeling

- **2022** — [Multimedia Event Extraction From News With a Unified Contrastive Learning Framework](https://doi.org/10.1145/3503161.3548132). *ACM Multimedia 2022*. [[Code](https://github.com/jianliu-ml/Multimedia-EE)]

- **2023** — [Cross-Modal Contrastive Learning for Event Extraction](https://doi.org/10.1007/978-3-031-30675-4_51). *DASFAA 2023*.

- **2023** — [Training Multimedia Event Extraction With Generated Images and Captions](https://doi.org/10.1145/3581783.3612526). *ACM Multimedia 2023*.

- **2025** — [Cross-modal Multi-task Learning for Multimedia Event Extraction](https://doi.org/10.1609/AAAI.V39I11.33246). *AAAI 2025*.

- **2025** — [MGFSG-EE: A Method based on Multi-grained Fusion and Scene Graph Enhancement for Event Extraction](https://doi.org/10.1145/3746252.3761235). *CIKM 2025*.

- **2026** — [RMPT: Retrieval-based Multimodal Prompt Tuning for Event Detection](https://doi.org/10.1016/j.patcog.2025.112538). *Pattern Recognition 2026*.

#### 3. Structure and Template-driven Methods

- **2024** — [MMUTF: Multimodal Multimedia Event Argument Extraction with Unified Template Filling](https://aclanthology.org/2024.findings-emnlp.381/). *Findings of EMNLP 2024*. [[Code](https://github.com/seebergerph/MMUTF)]

- **2025** — [Cross-modal Event Extraction via Visual Event Grounding and Semantic Relation Filling](https://doi.org/10.1016/j.ipm.2024.104027). *Information Processing & Management 2025*.

#### 4. Other Approaches

- **2025** — [Multimedia Event Extraction with LLM Knowledge Editing](https://aclanthology.org/2025.emnlp-main.205/). *EMNLP 2025*.

## 🔭 Future Directions

### Event Extraction and Situation Forecasting

### Event Extraction from a World Model Perspective

### Evaluation Frameworks for Event Extraction

## 📈 Benchmarks

Performance comparisons of representative event extraction methods.

## 🤝 Contributing

Contributions are welcome! If you would like to recommend
a relevant paper, dataset, or resource, please feel free to
open an issue or submit a pull request.

## 📝 Citation

Citation information will be added when available.
