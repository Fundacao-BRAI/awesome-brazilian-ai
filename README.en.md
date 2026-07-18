# Awesome Brazilian AI 🇧🇷

A curated list of awesome Brazilian Artificial Intelligence initiatives, models, datasets, benchmarks, organizations, and resources.

[Versão em Português](README.md) <!-- Language switcher link -->

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0--1.0-lightgrey.svg)](LICENSE)

---

## 📖 Table of Contents

- [🤖 Models](#-models)
  - [Foundation Models (LLMs)](#foundation-models-llms)
  - [Representation and Reranking Models (Embeddings / BERT)](#representation-and-reranking-models-embeddings--bert)
  - [Clinical / Medical Models](#clinical--medical-models)
- [📊 Benchmarks](#-benchmarks)
- [📚 Datasets](#-datasets)
- [🛠 Tools & Libraries](#-tools--libraries)
- [🔬 Research Labs & Centers](#-research-labs--centers)
- [🏢 Companies & Initiatives](#-companies--initiatives)
- [👥 Communities](#-communities)
- [🤝 Contributing](#-contributing)

---

## 🤖 Models

### Foundation Models (LLMs)
*Generative language models pre-trained or fine-tuned for Portuguese by Brazilian teams.*

*   **[Sabiá (Maritaca AI)](https://github.com/maritaca-ai)** | [Hugging Face](https://huggingface.co/maritaca-ai) - A family of LLMs (including Sabiá-2 and Sabiá-4) developed by Maritaca AI, highly optimized for Brazilian academic, legal, and linguistic contexts.
*   **[Tucano / Tucano 2 (Polygl0t)](https://github.com/Polygl0t)** | [Hugging Face](https://huggingface.co/Polygl0t) - A series of natively pre-trained Portuguese decoder-only language models (ranging from 0.5B to 3.7B parameters), with Instruct and logic reasoning (Think) variants. *Note: The original repository [Nkluge-correa/Tucano](https://github.com/Nkluge-correa/Tucano) has been archived and succeeded by the Polygl0t organization.*
*   **[Cabrita (22-hours)](https://github.com/22-hours/cabrita)** | [Hugging Face](https://huggingface.co/22h) - One of the first pioneering instruction-tuning efforts for Brazilian Portuguese based on the LLaMA architecture, utilizing Low-Rank Adaptation (LoRA).
*   **[Bode (Recogna NLP)](https://github.com/recogna-nlp)** | [Hugging Face](https://huggingface.co/recogna-nlp) - A series of LLaMA-2-based LLMs fine-tuned on Brazilian Portuguese to follow instructions naturally.

### Representation and Reranking Models (Embeddings / BERT)
*Natural Language Processing models focused on vector representations, classification, and ranking.*

*   **[BERTimbau (NeuralMind)](https://github.com/neuralmind-ai/portuguese-bert)** | [Hugging Face](https://huggingface.co/neuralmind) - Pre-trained BERT models (Base and Large) for Brazilian Portuguese trained on the BrWaC corpus. The primary representation model in PT-BR for tasks like NER and classification.
*   **[PTT5 (Unicamp-DL)](https://github.com/unicamp-dl/PTT5)** | [Hugging Face](https://huggingface.co/unicamp-dl) - Pre-trained and validated T5 (Text-to-Text Transfer Transformer) models for Brazilian Portuguese trained on the BrWaC corpus.
*   **[InRanker (Unicamp-DL)](https://github.com/unicamp-dl/InRanker)** | [Hugging Face](https://huggingface.co/unicamp-dl) - Neural rankers distilled and optimized for zero-shot information retrieval in Portuguese.
*   **[Albertina PT-BR (PORTULAN CLARIN)](https://huggingface.co/PORTULAN)** - High-performance encoder models based on the DeBERTa architecture for Brazilian Portuguese comprehension and representation.

### Clinical / Medical Models
*Models fine-tuned with a focus on Brazilian clinical notes and electronic health records.*

*   **[BioBERTpt (HAILab-PUCPR)](https://github.com/HAILab-PUCPR/BioBERTpt)** | [Hugging Face](https://huggingface.co/pucpr) - Clinical representation model pre-trained on Brazilian Portuguese clinical notes and EHRs.
*   **[MED-LLM-BR (HAILab-PUCPR)](https://github.com/HAILab-PUCPR/MED-LLM-BR)** | [Hugging Face](https://huggingface.co/pucpr) - Collaborative project focusing on the development of medical LLMs and the generation of synthetic clinical data for the Brazilian healthcare system.

---

## 📊 Benchmarks
*Test suites and evaluations for assessing model capabilities in Portuguese.*

*   **[ASSIN 2](https://sites.google.com/view/assin2)** | [Hugging Face Datasets](https://huggingface.co/datasets/assin2) - Official evaluation benchmark for Semantic Textual Similarity and Textual Inference in Portuguese.
*   **[FaQuAD](https://github.com/eraldoluis/faquad)** | [Hugging Face Datasets](https://huggingface.co/datasets/faquad) - Brazilian Portuguese Reading Comprehension Dataset (SQuAD-style), focusing on Brazilian higher education.

---

## 📚 Datasets
*Open-source corpora and datasets for training and evaluation.*

*   **[Corpus Carolina (C4AI/USP)](https://sites.google.com/view/corpuscarolina/)** | [Hugging Face Datasets](https://huggingface.co/datasets/carolina-c4ai/corpus-carolina) - A large-scale open corpus of contemporary Brazilian Portuguese, richly annotated with metadata regarding text typology and provenance.
*   **[BrWaC (Brazilian Web as Corpus)](https://www.inf.ufrgs.br/pln/wiki/index.php?title=BrWaC)** | [Hugging Face Datasets](https://huggingface.co/datasets/UFRGS/brwac) - One of the largest web corpora for Brazilian Portuguese, comprising 2.68 billion tokens, widely used for pre-training models like BERTimbau.

---

## 🛠 Tools & Libraries
*Open-source libraries and frameworks created for Portuguese NLP and AI tasks.*

*   **[nlpnet](https://github.com/erickrf/nlpnet)** - Python library for neural network-based NLP tasks (POS tagging, dependency parsing, and semantic role labeling) in Portuguese.
*   **[CoGrOO](https://github.com/cogroo/cogroo4)** - Open-source grammar checker and NLP tool for Brazilian Portuguese based on Apache OpenNLP.
*   **[FalaBrasil](https://github.com/falabrasil)** - Open-source tools and resources for speech processing in Brazilian Portuguese, including phonetic alignment and automatic speech recognition (ASR).

---

## 🔬 Research Labs & Centers
*Prominent academic groups and research centers in Brazil dedicated to AI.*

*   **[C4AI - Center for Artificial Intelligence](https://c4ai.inova.usp.br/)** | [GitHub](https://github.com/c4ai) - Sede in USP, funded by IBM, FAPESP, and USP, focusing on AI applied to social and economic challenges in Brazil.
*   **[Recogna NLP](http://recogna.tech/)** | [GitHub](https://github.com/recogna-nlp) | [Hugging Face](https://huggingface.co/recogna-nlp) - UNESP research group focusing on NLP, biometrics, and pattern recognition in Brazilian Portuguese (creators of the Bode and Phi-Bode models).

---

## 🏢 Companies & Initiatives
*Brazilian startups and companies focusing on AI innovation.*

*   **[NeuralMind](https://neuralmind.ai/)** | [GitHub](https://github.com/neuralmind-ai) - A pioneering Brazilian company developing corporate smart solutions using state-of-the-art NLP (creators of BERTimbau).
*   **[Maritaca AI](https://maritaca.ai/)** | [GitHub](https://github.com/maritaca-ai) - Brazilian startup building high-performance LLMs tailored to the Portuguese language and local needs (creators of the Sabiá family).

---

## 👥 Communities
*Active communities and networks sharing knowledge about AI in Brazil.*

*   **[Data Hackers](https://datahackers.com.br/)** - The largest Data Science, Machine Learning, and AI community in Brazil, featuring active forums, newsletters, podcasts, and meetups.

---

## 🤝 Contributing

Contributions are very welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) to learn how to propose new resources.
