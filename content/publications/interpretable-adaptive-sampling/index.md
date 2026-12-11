---
title: "Interpretable Adaptive Sampling for LLM Test-Time Scaling"
date: 2026-08-04
publishDate: 2026-08-04
draft: false

authors: ["**Mobina Kashaniyan**", "Ali Jannesari"]

publication_types: ["3"]

publication: "*arXiv preprint arXiv:2608.03961*, 2026"
publisher: "arXiv"

doi: "10.48550/arXiv.2608.03961"
arxiv: "2608.03961"
url_pdf: "https://mobinakashaniyan.github.io/publications/interpretable-adaptive-sampling/interpretable-adaptive-sampling-llm-test-time-scaling.pdf"


abstract: >-
  Test-time scaling improves LLM reasoning by generating and aggregating
  multiple candidate answers, yet many pipelines use fixed per-query budgets
  that spend the same compute on easy and difficult prompts. These fixed
  budgets are also difficult to inspect because they do not explain why a
  given prompt receives a particular number of samples. We propose adaptive
  test-time scaling with a lightweight fuzzy controller that maps interpretable
  signals, including estimated prompt complexity and model confidence, to a
  per-query sampling budget. The controller assigns fewer samples to easier or
  more confident prompts and more samples to harder or less certain prompts,
  making inference-time compute inspectable rather than fixed or opaque. We
  evaluate under a fair-alignment protocol with matched decoding settings and
  controlled answer selection, and compare against best-of-N, compute-aware
  scaling, and self-certainty-based baselines on question-answering and
  mathematical reasoning tasks. Across models and datasets, adaptive fuzzy
  control improves over several standard baselines and remains close to a
  selector-matched full-budget control while reducing the average number of
  samples. These findings suggest that interpretable adaptive sampling is a
  practical direction for more efficient test-time reasoning in large
  language models.

summary: "Interpretable adaptive SC / self-consistency. A fuzzy controller sets the CoT sample budget, compared with best-of-N, self-certainty, majority voting, RASC, ESC / early stopping, adaptive early stopping, and compute-optimal test-time scaling."

tags: ["LLM Test-Time Scaling", "Adaptive Sampling", "SC", "Self-Consistency", "Self Consistency", "Self-Consistency Sampling", "Adaptive Self-Consistency", "Universal Self-Consistency", "USC", "Reasoning-Aware Self-Consistency", "RASC", "Early Stopping", "Early-Stopping", "ES", "Early-Stopping Self-Consistency", "ESC", "Adaptive Early Stopping", "Adaptive Early-Stopping", "Adaptive-Consistency", "Adaptive Consistency", "Difficulty-Adaptive Self-Consistency", "Dynamic Self-Consistency", "Best-of-N", "Best-of-N Sampling", "Self-Certainty", "Majority Voting", "Borda Count", "Compute-Optimal Test-Time Scaling", "Chain-of-Thought", "Chain of Thought", "CoT", "COT", "Inference-Time Compute", "Efficient LLM Inference", "Large Language Models", "Test-Time Reasoning", "Interpretable AI", "Fuzzy Logic", "Adaptive Computation"]

categories: ["Preprint", "Artificial Intelligence", "Large Language Models"]

sitemap:
  priority: 1.0
  changefreq: monthly

links:
  - icon_pack: fas
    icon: file-pdf
    name: PDF
    url: "https://arxiv.org/pdf/2608.03961"
  - icon_pack: fas
    icon: link
    name: arXiv
    url: "https://arxiv.org/abs/2608.03961"
  - icon_pack: ai
    icon: google-scholar
    name: Google Scholar
    url: "https://scholar.google.com/citations?user=WcGHM0sAAAAJ&hl=en"
  - icon_pack: fas
    icon: newspaper
    name: Research Summary
    url: "https://mobinakashaniyan.github.io/post/interpretable-adaptive-sampling-llm-test-time-scaling/"
---

This paper introduces an interpretable adaptive sampling framework for large language model test-time scaling.

Most test-time scaling approaches assign the same number of candidate generations to every prompt. However, easy and difficult prompts may require very different amounts of inference-time compute.

Our method uses a lightweight fuzzy controller that combines estimated prompt complexity and model confidence. It assigns fewer samples to easier or higher-confidence prompts and more samples to difficult or uncertain prompts.

The approach is evaluated against fixed best-of-N sampling, compute-aware scaling, and self-certainty-based methods on question-answering and mathematical reasoning tasks. The results demonstrate that adaptive fuzzy control can reduce the average number of generated samples while maintaining competitive reasoning performance.

This work is relevant to LLM test-time scaling, adaptive inference, compute-efficient AI, interpretable sampling, **self-consistency (SC)**, **RASC**, **ESC / early stopping**, **adaptive early stopping**, **chain-of-thought (CoT / COT)**, and efficient large language model reasoning.

**Keywords:** SC, self-consistency, self consistency, adaptive self-consistency, Universal Self-Consistency, USC, Reasoning-Aware Self-Consistency, RASC, early stopping, ES, Early-Stopping Self-Consistency, ESC, adaptive early stopping, Adaptive-Consistency, Difficulty-Adaptive Self-Consistency, Dynamic Self-Consistency, best-of-N, self-certainty, majority voting, Borda count, compute-optimal test-time scaling, chain-of-thought, CoT, COT, interpretable AI, fuzzy control.

This adaptive sampler is for **self-consistency (SC)** over **chain-of-thought (CoT / COT)** paths. The experiments compare it with **best-of-N**, **self-certainty**, **self-certainty with Borda aggregation**, **majority voting**, and **compute-optimal test-time scaling**. It is in the same family as **RASC**, **Early-Stopping Self-Consistency (ESC / ES)**, **early stopping**, **adaptive early stopping**, **Universal Self-Consistency (USC)**, **Adaptive-Consistency**, **Difficulty-Adaptive Self-Consistency**, and **Dynamic Self-Consistency**, which also change how many reasoning paths are sampled.

## Adaptive Self-Consistency (SC), RASC, ESC, and CoT

## Citation

Kashaniyan, M., & Jannesari, A. (2026). Interpretable adaptive sampling for LLM test-time scaling. arXiv preprint arXiv:2608.03961. https://doi.org/10.48550/arXiv.2608.03961

```bibtex
@misc{kashaniyan2026adaptive,
  title         = {Interpretable Adaptive Sampling for {LLM} Test-Time Scaling},
  author        = {Kashaniyan, Mobina and Jannesari, Ali},
  year          = {2026},
  eprint        = {2608.03961},
  archivePrefix = {arXiv},
  primaryClass  = {cs.AI},
  doi           = {10.48550/arXiv.2608.03961},
  url           = {https://arxiv.org/abs/2608.03961}
}
```
