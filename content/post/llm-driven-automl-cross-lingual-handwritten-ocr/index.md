---
title: "Agentic OCR and LLM-Driven AutoML for Multilingual Handwritten Text Recognition"
date: 2026-07-02
lastmod: 2026-12-10
draft: false

summary: "A research summary of our agentic OCR paper: LLM agents run closed-loop neural architecture search with GPT-5, GPT-4o, and Claude Sonnet 4 for Arabic, Persian, and English handwritten OCR."

authors:
  - admin

tags:
  - Agentic OCR
  - Agentic AI
  - Agentic AutoML
  - OCR Agents
  - LLM Agents
  - AI Agents
  - Autonomous OCR
  - Handwritten OCR
  - Handwritten Text Recognition
  - HTR
  - Optical Character Recognition
  - OCR
  - Cross-Lingual OCR
  - Multilingual OCR
  - Multilingual Handwriting Recognition
  - Arabic OCR
  - Persian OCR
  - Farsi OCR
  - English Handwriting Recognition
  - Arabic Handwriting Recognition
  - Persian Handwriting Recognition
  - Document AI
  - Document Intelligence
  - Intelligent Document Processing
  - Document Understanding
  - Historical Document Recognition
  - Archive Digitization
  - Computer Vision
  - Offline Handwriting Recognition
  - AutoML
  - Automated Machine Learning
  - LLM-Driven AutoML
  - LLM-Based AutoML
  - Neural Architecture Search
  - NAS
  - Closed-Loop NAS
  - Automated Model Design
  - Automated Neural Architecture Design
  - Large Language Models
  - GPT-5
  - GPT-4o
  - Claude Sonnet 4
  - Multi-Agent AI
  - Autonomous AI Agents
  - Low-Resource Languages
  - Low-Resource NLP
  - Cross-Lingual Learning
  - Multilingual AI
  - ICCKE 2025
  - arXiv:2607.15509

categories:
  - Artificial Intelligence
  - Computer Vision
  - Document AI
  - Automated Machine Learning
  - Research Summary
---

## Agentic OCR for Handwritten Text Recognition

Handwritten text recognition (HTR), or handwritten OCR, is still hard in computer vision and document AI — especially when languages and writing systems differ. Arabic, Persian (Farsi), and English handwriting vary in character structure, stroke patterns, connectivity, and visual appearance, so multilingual and cross-lingual OCR is difficult to solve with one hand-designed network.

In our paper, **“LLM-Driven AutoML for Cross-Lingual Handwritten OCR: Closed-Loop Neural Architecture Search with GPT-5, GPT-4o, and Claude Sonnet 4,”** we study whether large language models can act as **OCR agents**: autonomous designers of handwritten recognition systems rather than one-shot text generators.

## Large Language Models as AutoML Agents

Instead of manually choosing architectures, preprocessing, and training setups, the framework uses LLMs to propose, evaluate, and refine OCR models. **GPT-5**, **GPT-4o**, and **Claude Sonnet 4** each join a closed-loop neural architecture search (NAS) process and improve candidates from training feedback with limited human intervention.

This sits at the intersection of agentic OCR, agentic AutoML, LLM agents, automated machine learning, neural architecture search, document intelligence, and multilingual handwriting recognition.

## Multilingual and Cross-Lingual Evaluation

We evaluate on **Arabic**, **Persian**, and **English** handwritten text recognition. Arabic and Persian OCR matter especially because many public systems and datasets still focus on English and other high-resource languages. The experiments ask whether LLM-driven automated model design can transfer across scripts that look and behave very differently.

## Closed-Loop Neural Architecture Search

Classical NAS can demand large search spaces or heavy manual engineering. Here, each LLM agent follows a simple loop:

**architecture generation → training → evaluation → performance feedback → architecture refinement**

That closed loop is the core of the agentic OCR workflow: the model does not only suggest a network once; it iterates like an AutoML agent.

## Applications in Document AI

Beyond handwritten OCR, the same idea is relevant to document understanding, historical document recognition, archive digitization, multilingual document processing, low-resource language technologies, and intelligent document processing — anywhere people want automated computer-vision model design with less expert tuning.

## Paper

**LLM-Driven AutoML for Cross-Lingual Handwritten OCR: Closed-Loop Neural Architecture Search with GPT-5, GPT-4o, and Claude Sonnet 4**  
Mobina Kashaniyan, Amirhossein Ghassemi, Nasser Mozayani  
Published in *2025 15th International Conference on Computer and Knowledge Engineering (ICCKE)*, IEEE.

- [DOI](https://doi.org/10.1109/ICCKE68588.2025.11273810)
- [IEEE Xplore](https://ieeexplore.ieee.org/abstract/document/11273810)
- [arXiv:2607.15509](https://arxiv.org/abs/2607.15509)
- [PDF](https://mobinakashaniyan.github.io/papers/llm-driven-automl-cross-lingual-handwritten-ocr.pdf)
- [Publication page](https://mobinakashaniyan.github.io/publication/llm-driven-automl-ocr/)

## Citation

```bibtex
@inproceedings{kashaniyan2025ocr,
  title     = {LLM-Driven AutoML for Cross-Lingual Handwritten OCR: Closed-Loop Neural Architecture Search with GPT-5, GPT-4o, and Claude Sonnet 4},
  author    = {Kashaniyan, Mobina and Ghassemi, Amirhossein and Mozayani, Nasser},
  booktitle = {2025 15th International Conference on Computer and Knowledge Engineering (ICCKE)},
  pages     = {1--6},
  year      = {2025},
  publisher = {IEEE},
  doi       = {10.1109/ICCKE68588.2025.11273810},
  note      = {arXiv:2607.15509},
  url       = {https://arxiv.org/abs/2607.15509}
}
```

Kashaniyan, M., Ghassemi, A., & Mozayani, N. (2025). LLM-driven AutoML for cross-lingual handwritten OCR: Closed-loop neural architecture search with GPT-5, GPT-4o, and Claude Sonnet 4. In *2025 15th International Conference on Computer and Knowledge Engineering (ICCKE)*, IEEE, pp. 1–6. https://doi.org/10.1109/ICCKE68588.2025.11273810
