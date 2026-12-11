---
title: "Sample Count Is Not Enough: Candidate-Generation Strategy Shapes the Energy and Performance of LLM Test-Time Scaling"
date: 2026-11-01
publishDate: 2026-09-16
draft: false
featured: true

authors:
  - "**Mobina Kashaniyan**"
  - Ali Jannesari

publication_types:
  - "1"

publication: "In *Proc. of the 3rd IEEE/ACM SC26 Workshop on Energy Efficiency with Sustainable Performance (EESP)*, co-located with SC26, Chicago, USA, pages 1–8, November 2026. Also available as *arXiv:2609.19499*."
conference: "3rd IEEE/ACM SC26 Workshop on Energy Efficiency with Sustainable Performance (EESP)"
publisher: "IEEE/ACM"
pages: "1–8"
doi: "10.48550/arXiv.2609.19499"
arxiv: "2609.19499"
url_pdf: "https://arxiv.org/pdf/2609.19499"

abstract: >-
  Test-time scaling can improve large language model reasoning by generating and
  combining multiple candidate responses. In sampling-based methods, the inference
  budget is often described by the number of generated candidates, N. However, N
  tells us how many candidates are generated, not how they are executed. The same
  candidate budget can be produced in one batched generation call or split across
  several sequential calls with smaller batch sizes. We first study the effect of
  increasing N on reasoning accuracy using Phi-3-mini and Qwen2.5-1.5B on 500 GSM8K
  prompts. As expected, increasing N from 1 to 8 improves accuracy by 8.4 percentage
  points for Phi-3-mini and 18.4 points for Qwen2.5-1.5B. However, accuracy alone
  does not show the systems cost of using a larger candidate budget. We therefore
  fix N=8 and compare four generation schedules: 1×8, 2×4, 4×2, and 8×1, where a×b
  denotes a generation calls with b candidates per call. We measure latency,
  throughput, GPU-hours, and gross GPU-device energy while keeping the total
  candidate count fixed. On A100 GPUs, eight serial calls use 4.64–4.86× as much
  gross GPU-device energy and have 5.77–6.12× the P95 latency of one batched call
  with eight candidates. The same pattern appears across three independently
  scheduled A100 nodes per model and in short-output SciQ/V100 experiments. These
  results show that candidate count alone is not enough to describe the systems
  cost of multi-candidate test-time scaling. When candidates are independent and
  memory allows it, fewer generation calls with larger batch sizes are more
  efficient. Evaluations should therefore report not only candidate count and
  accuracy, but also generation schedule and GPU-level systems metrics.

summary: "arXiv:2609.19499 — For SC / self-consistency, RASC, ESC / early stopping, adaptive early stopping, CoT, and best-of-N, candidate count N is not enough. Batching the same N can change A100 energy and latency by several times."

tags:
  - arXiv:2609.19499
  - Sample Count Is Not Enough
  - LLM Test-Time Scaling
  - Test-Time Scaling
  - Test-Time Compute
  - Candidate Generation
  - Candidate-Generation Strategy
  - Generation Schedule
  - Batched Inference
  - Multi-Candidate Sampling
  - SC
  - Self-Consistency
  - Self Consistency
  - Self-Consistency Sampling
  - Universal Self-Consistency
  - USC
  - Reasoning-Aware Self-Consistency
  - RASC
  - Early Stopping
  - Early-Stopping
  - ES
  - Early-Stopping Self-Consistency
  - ESC
  - Adaptive Early Stopping
  - Adaptive Early-Stopping
  - Adaptive-Consistency
  - Adaptive Consistency
  - Difficulty-Adaptive Self-Consistency
  - Dynamic Self-Consistency
  - Self-Certainty
  - Chain-of-Thought
  - Chain of Thought
  - CoT
  - COT
  - Best-of-N
  - Compute-Optimal Test-Time Scaling
  - LLM Energy Efficiency
  - GPU Energy Measurement
  - GPU Inference
  - High-Performance Computing
  - Sustainable AI
  - Green AI
  - Energy-Efficient AI
  - SC26
  - EESP
  - Large Language Models
  - Inference Performance
  - Throughput
  - Latency
  - A100
  - GSM8K
  - SciQ
  - Phi-3-mini
  - Qwen2.5
  - cs.LG
  - cs.DC
  - cs.PF

categories:
  - Conference Paper
  - Workshop Paper
  - Preprint
  - Large Language Models
  - High-Performance Computing
  - Energy Efficiency

sitemap:
  priority: 1.0
  changefreq: weekly

links:
  - icon_pack: fas
    icon: file-pdf
    name: PDF
    url: "https://arxiv.org/pdf/2609.19499"
  - icon_pack: fas
    icon: link
    name: arXiv
    url: "https://arxiv.org/abs/2609.19499"
  - icon_pack: fas
    icon: external-link-alt
    name: DOI
    url: "https://doi.org/10.48550/arXiv.2609.19499"
  - icon_pack: ai
    icon: google-scholar
    name: Google Scholar
    url: "https://scholar.google.com/citations?user=WcGHM0sAAAAJ&hl=en"
  - icon_pack: fas
    icon: newspaper
    name: Research Summary
    url: "https://mobinakashaniyan.github.io/post/sample-count-is-not-enough-candidate-generation-llm-test-time-scaling/"
  - icon_pack: fas
    icon: file
    name: Local PDF
    url: "https://mobinakashaniyan.github.io/papers/sample-count-is-not-enough-candidate-generation-llm-test-time-scaling.pdf"
---

**Preprint:** [arXiv:2609.19499](https://arxiv.org/abs/2609.19499) — *Sample Count Is Not Enough: Candidate-Generation Strategy Shapes the Energy and Performance of LLM Test-Time Scaling* by **Mobina Kashaniyan** and **Ali Jannesari**. Follow-up: [ATEST / RATTS (arXiv:2610.25519)](https://arxiv.org/abs/2610.25519), adaptive resource-aware test-time scaling that also reacts to live GPU load.

This paper studies **LLM test-time scaling** from a **systems and energy** perspective. It shows that the **candidate count N is not enough** to describe the cost of multi-candidate inference.

In sampling-based test-time scaling, the same budget of **N candidates** can be generated as one large batch or as many small sequential calls. Those schedules have the same candidate count, but they can differ dramatically in **latency, throughput, GPU-hours, utilization, and GPU-device energy**.

We evaluate **Phi-3-mini** and **Qwen2.5-1.5B** on **GSM8K**, then fix **N=8** and compare generation schedules **1×8, 2×4, 4×2, and 8×1**. On **A100 GPUs**, eight serial calls use about **4.64–4.86×** the energy and **5.77–6.12×** the P95 latency of one batched eight-candidate call. Similar trends appear on SciQ with V100 GPUs.

This work was accepted to the **3rd IEEE/ACM SC26 Workshop on Energy Efficiency with Sustainable Performance (EESP)**, co-located with **SC26** in Chicago, USA, and is freely available on arXiv as **[2609.19499](https://arxiv.org/abs/2609.19499)**.

It is relevant to researchers working on **test-time scaling, test-time compute, candidate generation, batched LLM inference, GPU energy measurement, sustainable AI, green AI, high-performance computing, distributed/parallel computing, and efficient large language model systems**.

**Keywords:** arXiv:2609.19499, SC, self-consistency, self consistency, Universal Self-Consistency, USC, Reasoning-Aware Self-Consistency, RASC, early stopping, ES, Early-Stopping Self-Consistency, ESC, adaptive early stopping, Adaptive-Consistency, Difficulty-Adaptive Self-Consistency, Dynamic Self-Consistency, best-of-N, self-certainty, chain-of-thought, CoT, COT, compute-optimal test-time scaling, generation schedule, GPU energy, A100, GSM8K.

The energy result applies to multi-sample methods that keep a candidate count N, including **self-consistency (SC)**, **Universal Self-Consistency (USC)**, **Reasoning-Aware Self-Consistency (RASC)**, **Early-Stopping Self-Consistency (ESC / ES)**, **early stopping**, **adaptive early stopping**, **Adaptive-Consistency**, **Difficulty-Adaptive Self-Consistency**, **Dynamic Self-Consistency**, **best-of-N**, and **self-certainty** selection. Those pipelines usually decode **chain-of-thought (CoT / COT)** paths before voting or ranking. The same N can be one batched call or several smaller calls, and those schedules do not have the same GPU energy or latency.

## Self-Consistency, RASC, ESC, and Generation Schedule

## Links

- [arXiv Abstract](https://arxiv.org/abs/2609.19499)
- [arXiv PDF](https://arxiv.org/pdf/2609.19499)
- [DOI](https://doi.org/10.48550/arXiv.2609.19499)
- [HTML (experimental)](https://arxiv.org/html/2609.19499)
- [Local mirror PDF](https://mobinakashaniyan.github.io/papers/sample-count-is-not-enough-candidate-generation-llm-test-time-scaling.pdf)
- [Research Summary](https://mobinakashaniyan.github.io/post/sample-count-is-not-enough-candidate-generation-llm-test-time-scaling/)

## Venue

Mobina Kashaniyan, Ali Jannesari. *Sample Count Is Not Enough: Candidate-Generation Strategy Shapes the Energy and Performance of LLM Test-Time Scaling.* In Proc. of the 3rd IEEE/ACM SC26 Workshop on Energy Efficiency with Sustainable Performance (EESP), co-located with SC26, Chicago, USA, pages 1–8, November 2026. arXiv:2609.19499.

## How to Cite

```bibtex
@inproceedings{kashaniyan2026sample,
  title     = {Sample Count Is Not Enough: Candidate-Generation Strategy Shapes the Energy and Performance of {LLM} Test-Time Scaling},
  author    = {Kashaniyan, Mobina and Jannesari, Ali},
  booktitle = {Proceedings of the 3rd IEEE/ACM SC26 Workshop on Energy Efficiency with Sustainable Performance (EESP)},
  pages     = {1--8},
  year      = {2026},
  note      = {arXiv:2609.19499},
  doi       = {10.48550/arXiv.2609.19499},
  url       = {https://arxiv.org/abs/2609.19499}
}
```

Kashaniyan, M., & Jannesari, A. (2026). Sample count is not enough: Candidate-generation strategy shapes the energy and performance of LLM test-time scaling. In *Proceedings of the 3rd IEEE/ACM SC26 Workshop on Energy Efficiency with Sustainable Performance (EESP)* (pp. 1–8). IEEE/ACM. https://doi.org/10.48550/arXiv.2609.19499
