---
title: "An Auto-Scaling Approach for Serverless Environments Based on a Multi-Expert Consensus Mechanism"
date: 2026-06-23
publishDate: 2026-06-23
draft: false
featured: true

authors:
  - "**Mobina Kashaniyan**"
  - Mehrdad Ashtiani
  - Amirhossein Ghassemi

publication_types:
  - "2"

publication: "*Journal of Ambient Intelligence and Smart Environments*, SAGE Publications"
journal: "Journal of Ambient Intelligence and Smart Environments"
publisher: "SAGE Publications"
doi: "10.1177/18761364261459585"
arxiv: "2607.15511"
url_pdf: "https://mobinakashaniyan.github.io/papers/an-auto-scaling-approach-serverless-environments-multi-expert-consensus.pdf"

abstract: "Serverless computing offers automatic resource management and pay-per-use execution, but auto-scaling remains challenging due to cold-start latency, inter-function dependencies, and highly dynamic workloads. This paper presents a dependency-aware auto-scaling framework for Function-as-a-Service environments based on a multi-expert consensus mechanism. The approach combines directed dependency graphs, bottleneck identification using degree centrality, short-horizon workload forecasting, ensemble learning, and cost-aware resource allocation to improve scaling decisions under dynamic serverless workloads."

summary: "A dependency-aware autoscaling framework for serverless / FaaS environments that combines graph-based bottleneck detection, multi-expert forecasting (MLP, LSTM, CNN), cold-start awareness, and cost-aware scaling."

tags:
  - Serverless Computing
  - Function-as-a-Service
  - FaaS
  - Autoscaling
  - Auto-Scaling
  - Serverless Autoscaling
  - Cloud Resource Management
  - Dependency-Aware Scaling
  - Inter-Function Dependencies
  - Directed Dependency Graphs
  - Bottleneck Identification
  - Degree Centrality
  - Workload Forecasting
  - Demand Prediction
  - Multi-Expert Consensus
  - Ensemble Learning
  - Bayesian Model Averaging
  - MLP
  - LSTM
  - CNN
  - Cold-Start Latency
  - Cold-Start Mitigation
  - Cost-Aware Optimization
  - Predictive Autoscaling
  - Proactive Autoscaling
  - Horizontal Scaling
  - Scale-to-Zero
  - Kubernetes
  - Knative
  - OpenWhisk
  - OpenFaaS
  - AWS Lambda
  - Azure Functions
  - Google Cloud Functions
  - Microservices
  - Event-Driven Computing
  - Cloud-Native Computing
  - Distributed Systems
  - AIOps
  - Machine Learning for Systems
  - arXiv:2607.15511

categories:
  - Journal Article
  - Cloud Computing
  - Serverless Computing
  - Distributed Systems

sitemap:
  priority: 1.0
  changefreq: monthly

links:
  - icon_pack: fas
    icon: file-pdf
    name: PDF
    url: "https://mobinakashaniyan.github.io/papers/an-auto-scaling-approach-serverless-environments-multi-expert-consensus.pdf"
  - icon_pack: fas
    icon: link
    name: Official SAGE Page
    url: "https://journals.sagepub.com/doi/10.1177/18761364261459585"
  - icon_pack: fas
    icon: link
    name: arXiv
    url: "https://arxiv.org/abs/2607.15511"
  - icon_pack: ai
    icon: google-scholar
    name: Google Scholar
    url: "https://scholar.google.com/citations?user=WcGHM0sAAAAJ&hl=en"
  - icon_pack: fas
    icon: newspaper
    name: Research Summary
    url: "https://mobinakashaniyan.github.io/post/dependency-aware-serverless-autoscaling/"
---

**Journal article** in *Journal of Ambient Intelligence and Smart Environments* (SAGE): [An Auto-Scaling Approach for Serverless Environments Based on a Multi-Expert Consensus Mechanism](https://doi.org/10.1177/18761364261459585) by **Mobina Kashaniyan**, **Mehrdad Ashtiani**, and **Amirhossein Ghassemi**. Also available as [arXiv:2607.15511](https://arxiv.org/abs/2607.15511).

Serverless platforms and Function-as-a-Service (FaaS) systems promise automatic resource management and pay-per-use billing, but autoscaling is still difficult when workloads are bursty, functions depend on each other, and cold starts inflate latency and cost. Many existing controllers scale each function independently or trust a single predictor, which can miss structural bottlenecks and become unstable under workload drift.

This paper presents a **dependency-aware autoscaling** framework for serverless environments. Applications are modeled as **directed dependency graphs**, and high-impact functions are prioritized with **degree centrality**. Near-term demand for those bottlenecks is forecast with three lightweight models — **MLP**, **LSTM**, and **CNN** — whose outputs are combined through a **multi-expert consensus** mechanism inspired by **Bayesian model averaging**. The controller then applies **cold-start awareness** and a **cost-comparison** step before choosing scale-up, scale-down, or hold.

The result is a practical end-to-end design for **predictive / proactive FaaS autoscaling**: it targets the functions that matter most for end-to-end latency, improves forecast robustness with ensemble learning, and balances responsiveness against operational cost. The ideas are relevant to serverless systems, cloud resource management, microservices elasticity, and learning-based controllers used with platforms such as Kubernetes, Knative, OpenWhisk, OpenFaaS, AWS Lambda, Azure Functions, and Google Cloud Functions.

## Links

- [Official SAGE page](https://journals.sagepub.com/doi/10.1177/18761364261459585)
- [DOI](https://doi.org/10.1177/18761364261459585)
- [arXiv:2607.15511](https://arxiv.org/abs/2607.15511)
- [Local PDF](https://mobinakashaniyan.github.io/papers/an-auto-scaling-approach-serverless-environments-multi-expert-consensus.pdf)
- [Research summary](https://mobinakashaniyan.github.io/post/dependency-aware-serverless-autoscaling/)

## Citation

Kashaniyan, M., Ashtiani, M., & Ghassemi, A. (2026). An auto-scaling approach for serverless environments based on a multi-expert consensus mechanism. *Journal of Ambient Intelligence and Smart Environments*. https://doi.org/10.1177/18761364261459585

```bibtex
@article{kashaniyan2026serverless,
  title   = {An Auto-Scaling Approach for Serverless Environments Based on a Multi-Expert Consensus Mechanism},
  author  = {Kashaniyan, Mobina and Ashtiani, Mehrdad and Ghassemi, Amirhossein},
  journal = {Journal of Ambient Intelligence and Smart Environments},
  year    = {2026},
  publisher = {SAGE Publications},
  doi     = {10.1177/18761364261459585},
  note    = {arXiv:2607.15511},
  url     = {https://arxiv.org/abs/2607.15511}
}
```
