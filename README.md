# Awesome Brazilian AI 🇧🇷

Uma lista curada de iniciativas de Inteligência Artificial brasileiras, incluindo modelos, datasets, benchmarks, organizações, ferramentas e comunidades.

[English Version](README.en.md) <!-- Link de alternância de idioma -->

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0--1.0-lightgrey.svg)](LICENSE)

---

## 📖 Sumário

- [🤖 Modelos](#-modelos)
  - [Modelos de Fundação (LLMs)](#modelos-de-fundação-llms)
  - [Modelos de Representação (Embeddings / BERT)](#modelos-de-representação-embeddings--bert)
  - [Modelos Clínicos / Médicos](#modelos-clínicos--médicos)
- [📊 Benchmarks](#-benchmarks)
- [📚 Datasets](#-datasets)
- [🔬 Laboratórios e Centros de Pesquisa](#-laboratórios-e-centros-de-pesquisa)
- [🏢 Empresas e Iniciativas](#-empresas-e-iniciativas)
- [👥 Comunidades](#-comunidades)
- [🤝 Contribuição](#-contribuição)

---

## 🤖 Modelos

### Modelos de Fundação (LLMs)
*Modelos de linguagem generativos pré-treinados ou ajustados para português por equipes brasileiras.*

*   **[Sabiá (Maritaca AI)](https://github.com/maritaca-ai)** - Uma família de LLMs (incluindo Sabiá-2 e Sabiá-4) desenvolvidos pela Maritaca AI, altamente otimizados para o contexto acadêmico, jurídico e linguístico brasileiro.
*   **[Tucano / Tucano 2](https://github.com/Nkluge-correa/Tucano)** [![GitHub stars](https://img.shields.io/github/stars/Nkluge-correa/Tucano?style=flat-square)](https://github.com/Nkluge-correa/Tucano) - Modelos de linguagem pré-treinados nativamente em português (variando de 0.5B a 3.7B de parâmetros), com variantes Instruct e de raciocínio lógico (Think) sob a organização Polygl0t.
*   **[Cabrita (22-hours)](https://github.com/22-hours/cabrita)** [![GitHub stars](https://img.shields.io/github/stars/22-hours/cabrita?style=flat-square)](https://github.com/22-hours/cabrita) - Um dos primeiros esforços pioneiros de fine-tuning de instrução em português brasileiro baseados no LLaMA, utilizando adaptação de baixo posto (LoRA).
*   **[Bode (Recogna NLP)](https://huggingface.co/recogna-nlp)** - Série de LLMs baseados em LLaMA-2 finetunados em português brasileiro para responder a instruções de forma natural.

### Modelos de Representação (Embeddings / BERT)
*Modelos de processamento de linguagem natural focados em representação vetorial e classificação.*

*   **[BERTimbau (NeuralMind)](https://github.com/neuralmind-ai/portuguese-bert)** [![GitHub stars](https://img.shields.io/github/stars/neuralmind-ai/portuguese-bert?style=flat-square)](https://github.com/neuralmind-ai/portuguese-bert) - Modelos BERT (Base e Large) pré-treinados em português do Brasil usando o corpus BrWaC. O principal modelo de representação em PT-BR para tarefas como NER e classificação.

### Modelos Clínicos / Médicos
*Modelos ajustados com foco em medicina e prontuários médicos brasileiros.*

*   **[BioBERTpt (HAILab-PUCPR)](https://github.com/HAILab-PUCPR/BioBERTpt)** [![GitHub stars](https://img.shields.io/github/stars/HAILab-PUCPR/BioBERTpt?style=flat-square)](https://github.com/HAILab-PUCPR/BioBERTpt) - Modelo de representação clínica pré-treinado sobre notas e prontuários em português brasileiro.
*   **[MED-LLM-BR (HAILab-PUCPR)](https://github.com/HAILab-PUCPR/MED-LLM-BR)** [![GitHub stars](https://img.shields.io/github/stars/HAILab-PUCPR/MED-LLM-BR?style=flat-square)](https://github.com/HAILab-PUCPR/MED-LLM-BR) - Projeto colaborativo para desenvolvimento de LLMs especializados em medicina para o ecossistema brasileiro.

---

## 📊 Benchmarks
*Conjuntos de testes e avaliações voltados para aferir a capacidade de modelos em português.*

*   **[ASSIN 2](https://github.com/tarsilamarinho/ASSIN2)** - Benchmark de Avaliação de Similaridade Semântica e Inferência Textual em português.
*   **[FaQuAD](https://github.com/hugo-oliveira/faquad)** [![GitHub stars](https://img.shields.io/github/stars/hugo-oliveira/faquad?style=flat-square)](https://github.com/hugo-oliveira/faquad) - Dataset brasileiro de resposta a perguntas de leitura compreensiva (estilo SQuAD).

---

## 📚 Datasets
*Corpora e bases de dados abertas para treinamento e avaliação.*

*   **[Corpus Carolina (C4AI/USP)](https://huggingface.co/datasets/carolina-c4ai/corpus-carolina)** - Um corpus aberto e de grande escala de português brasileiro contemporâneo, ricamente anotado com metadados de tipologia e proveniência textual.
*   **[BrWaC (Brazilian Web as Corpus)](https://www.linguateca.pt/acesso/corpus.php?corpus=BRWAC)** - Um dos maiores corpora da web em português brasileiro, amplamente utilizado no pré-treinamento de modelos como o BERTimbau.

---

## 🔬 Laboratórios e Centros de Pesquisa
*Centros e grupos acadêmicos de destaque na pesquisa de IA no Brasil.*

*   **[C4AI - Centro de Inteligência Artificial](https://c4ai.inova.usp.br/)** - Centro de pesquisa sediado na USP, financiado pela IBM, FAPESP e USP, focado no desenvolvimento de IA aplicada a desafios sociais e econômicos no Brasil.
*   **[Recogna NLP](https://recogna-nlp.github.io/)** - Grupo de pesquisa focado em PLN, biometria e reconhecimento de padrões em português brasileiro.

---

## 🏢 Empresas e Iniciativas
*Startups e empresas brasileiras focadas em inovação em Inteligência Artificial.*

*   **[NeuralMind](https://neuralmind.ai/)** - Empresa brasileira pioneira que desenvolve soluções corporativas inteligentes utilizando modelos avançados de PLN (criadores do BERTimbau).
*   **[Maritaca AI](https://maritaca.ai/)** - Startup brasileira voltada para a criação de LLMs de alta performance sob medida para o idioma português e a realidade nacional (criadores da família Sabiá).

---

## 👥 Comunidades
*Comunidades ativas e redes de compartilhamento de conhecimento sobre IA no Brasil.*

*   **[Data Hackers](https://datahackers.com.br/)** - A maior comunidade de Data Science, Machine Learning e IA do Brasil, com fóruns, newsletters, podcasts e meetups ativos.

---

## 🤝 Contribuição

Contribuições são muito bem-vindas! Por favor, leia [CONTRIBUTING.md](CONTRIBUTING.md) para aprender a como propor novos recursos.
