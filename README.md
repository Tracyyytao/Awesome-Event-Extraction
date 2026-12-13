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
  <img src="./assets/ee-timeline.png" width="95%" alt="Milestones in the Evolution of Event Extraction">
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

## 🧠 Neural Methods

### Classification-based Methods

### Sequence Labeling-based Methods

### Span-based Methods

### MRC-based Methods

### Generation-based Methods

## 🤖 LLM-based Approaches

### Prompt-based Approaches

### Fine-tuning-based Approaches

### Knowledge-augmented Approaches

### Reasoning & Agent-based Approaches

## 🎯 Challenges

### Document-Level Event Extraction

### Open-Domain Event Extraction

### Low-Resource Event Extraction

### Cross-Lingual Event Extraction

### Multimodal Event Extraction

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
