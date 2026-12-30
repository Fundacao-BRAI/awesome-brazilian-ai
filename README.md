# Awesome Brazilian AI 🇧🇷

Uma lista curada de iniciativas de Inteligência Artificial brasileiras, incluindo modelos, datasets, benchmarks, organizações, ferramentas e comunidades.

[English Version](README.en.md) <!-- Link de alternância de idioma -->

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0--1.0-lightgrey.svg)](LICENSE)

---

## 📖 Sumário

- [🤖 Modelos](#-modelos)
  - [Modelos de Fundação (LLMs)](#modelos-de-fundação-llms)
  - [Modelos de Representação e Reranqueamento (Embeddings / BERT)](#modelos-de-representação-e-reranqueamento-embeddings--bert)
  - [Modelos Clínicos / Médicos](#modelos-clínicos--médicos)
- [📊 Benchmarks](#-benchmarks)
- [📚 Datasets](#-datasets)
- [🛠 Ferramentas e Bibliotecas](#-ferramentas-e-bibliotecas)
- [🔬 Laboratórios e Centros de Pesquisa](#-laboratórios-e-centros-de-pesquisa)
- [🏢 Empresas e Iniciativas](#-empresas-e-iniciativas)
- [👥 Comunidades](#-comunidades)
- [🤝 Contribuição](#-contribuição)

---

## 🤖 Modelos

### Modelos de Fundação (LLMs)
*Modelos de linguagem generativos pré-treinados ou ajustados para português por equipes brasileiras.*

*   **[Sabiá (Maritaca AI)](https://github.com/maritaca-ai)** | [Hugging Face](https://huggingface.co/maritaca-ai) - Uma família de LLMs (incluindo Sabiá-2 e Sabiá-4) desenvolvidos pela Maritaca AI, altamente otimizados para o contexto acadêmico, jurídico e linguístico brasileiro.
*   **[Tucano / Tucano 2 (Polygl0t)](https://github.com/Polygl0t)** | [Hugging Face](https://huggingface.co/Polygl0t) - Uma série de modelos de linguagem (decoder-only) pré-treinados nativamente em português (de 0.5B a 3.7B de parâmetros), com variantes Instruct e Think (raciocínio lógico). *Nota: O repositório original [Nkluge-correa/Tucano](https://github.com/Nkluge-correa/Tucano) foi arquivado, sendo sucedido pela organização Polygl0t.*
*   **[Cabrita (22-hours)](https://github.com/22-hours/cabrita)** | [Hugging Face](https://huggingface.co/22h) - Um dos primeiros esforços de fine-tuning de instrução em português brasileiro baseado na arquitetura LLaMA, utilizando adaptação de baixo posto (LoRA).
*   **[Bode (Recogna NLP)](https://github.com/recogna-nlp)** | [Hugging Face](https://huggingface.co/recogna-nlp) - Uma série de LLMs baseados em LLaMA-2 finetunados em português brasileiro para responder a instruções de forma natural.

### Modelos de Representação e Reranqueamento (Embeddings / BERT)
*Modelos de processamento de linguagem natural focados em representação vetorial, classificação e ordenação.*

*   **[BERTimbau (NeuralMind)](https://github.com/neuralmind-ai/portuguese-bert)** | [Hugging Face](https://huggingface.co/neuralmind) - Modelos BERT (Base e Large) pré-treinados em português do Brasil usando o corpus BrWaC. O principal modelo de representação em PT-BR para tarefas como NER e classificação gramatical.
*   **[PTT5 (Unicamp-DL)](https://github.com/unicamp-dl/PTT5)** | [Hugging Face](https://huggingface.co/unicamp-dl) - Modelos T5 (Text-to-Text Transfer Transformer) pré-treinados e validados em português do Brasil, utilizando o corpus BrWaC.
*   **[InRanker (Unicamp-DL)](https://github.com/unicamp-dl/InRanker)** | [Hugging Face](https://huggingface.co/unicamp-dl) - Reranqueadores neurais destilados e otimizados para recuperação de informação de disparo zero (zero-shot) em português.
*   **[Albertina PT-BR (PORTULAN CLARIN)](https://huggingface.co/PORTULAN)** - Modelos encoder de alta performance baseados na arquitetura DeBERTa para a compreensão e representação do português brasileiro.

### Modelos Clínicos / Médicos
*Modelos ajustados com foco em medicina e prontuários médicos brasileiros.*

*   **[BioBERTpt (HAILab-PUCPR)](https://github.com/HAILab-PUCPR/BioBERTpt)** | [Hugging Face](https://huggingface.co/pucpr) - Modelos BERT ajustados para o domínio clínico e biomédico em português brasileiro.
*   **[MED-LLM-BR (HAILab-PUCPR)](https://github.com/HAILab-PUCPR/MED-LLM-BR)** | [Hugging Face](https://huggingface.co/pucpr) - Projeto focado no desenvolvimento de modelos de linguagem de grande porte voltados para tarefas clínicas e geração de dados médicos sintéticos no Brasil.

---

## 📊 Benchmarks
*Conjuntos de testes e avaliações voltados para aferir a capacidade de modelos em português.*

*   **[ASSIN 2](https://sites.google.com/view/assin2)** | [Hugging Face Datasets](https://huggingface.co/datasets/assin2) - Benchmark oficial de Avaliação de Similaridade Semântica e Inferência Textual em português.
*   **[FaQuAD](https://github.com/eraldoluis/faquad)** | [Hugging Face Datasets](https://huggingface.co/datasets/faquad) - Dataset brasileiro de resposta a perguntas de leitura compreensiva (estilo SQuAD), com foco no ensino superior brasileiro.

---

## 📚 Datasets
*Corpora e bases de dados abertas para treinamento e avaliação.*

*   **[Corpus Carolina (C4AI/USP)](https://sites.google.com/view/corpuscarolina/)** | [Hugging Face Datasets](https://huggingface.co/datasets/carolina-c4ai/corpus-carolina) - Um corpus aberto e de grande escala de português brasileiro contemporâneo, ricamente anotado com metadados de tipologia e proveniência textual.
*   **[BrWaC (Brazilian Web as Corpus)](https://www.inf.ufrgs.br/pln/wiki/index.php?title=BrWaC)** | [Hugging Face Datasets](https://huggingface.co/datasets/UFRGS/brwac) - Um dos maiores corpora da web em português brasileiro, composto por 2.68 bilhões de tokens, amplamente utilizado no pré-treinamento de modelos como o BERTimbau.

---

## 🛠 Ferramentas e Bibliotecas
*Bibliotecas e frameworks de código aberto criados para tarefas de IA e PLN em português.*

*   **[nlpnet](https://github.com/erickrf/nlpnet)** - Biblioteca Python para tarefas de PLN (POS tagging, dependency parsing e semantic role labeling) baseada em redes neurais focada em português.
*   **[CoGrOO](https://github.com/cogroo/cogroo4)** - Corretor gramatical e ferramenta de PLN de código aberto para português brasileiro, baseado no Apache OpenNLP.
*   **[FalaBrasil](https://github.com/falabrasil)** - Conjunto de ferramentas e recursos de código aberto para processamento de fala em português brasileiro, incluindo alinhamento fonético e reconhecimento de fala (ASR).

---

## 🔬 Laboratórios e Centros de Pesquisa
*Centros e grupos acadêmicos de destaque na pesquisa de IA no Brasil.*

*   **[C4AI - Centro de Inteligência Artificial](https://c4ai.inova.usp.br/)** | [GitHub](https://github.com/c4ai) - Centro de pesquisa sediado na USP, financiado pela IBM, FAPESP e USP, focado no desenvolvimento de IA aplicada a desafios sociais e econômicos no Brasil.
*   **[Recogna NLP](http://recogna.tech/)** | [GitHub](https://github.com/recogna-nlp) | [Hugging Face](https://huggingface.co/recogna-nlp) - Grupo de pesquisa da UNESP focado em PLN, biometria e reconhecimento de padrões em português brasileiro (criadores dos modelos Bode e Phi-Bode).

---

## 🏢 Empresas e Iniciativas
*Startups e empresas brasileiras focadas em inovação em Inteligência Artificial.*

*   **[Longitud](https://longitud.com.br/)** - Projeto brasileiro independente em Beta experimental gratuito, voltado à continuidade do contexto pessoal em conversas com IA.
*   **[NeuralMind](https://neuralmind.ai/)** | [GitHub](https://github.com/neuralmind-ai) - Empresa brasileira pioneira que desenvolve soluções corporativas inteligentes utilizando modelos avançados de PLN (criadores do BERTimbau).
*   **[Maritaca AI](https://maritaca.ai/)** | [GitHub](https://github.com/maritaca-ai) - Startup brasileira voltada para a criação de LLMs de alta performance sob medida para o idioma português e a realidade nacional (criadores da família Sabiá).

---

## 👥 Comunidades
*Comunidades ativas e redes de compartilhamento de conhecimento sobre IA no Brasil.*

*   **[Data Hackers](https://datahackers.com.br/)** - A maior comunidade de Data Science, Machine Learning e IA do Brasil, com fóruns, newsletters, podcasts e meetups ativos.

---

## 🤝 Contribuição

Contribuições são muito bem-vindas! Por favor, leia [CONTRIBUTING.md](CONTRIBUTING.md) para aprender a como propor novos recursos.
