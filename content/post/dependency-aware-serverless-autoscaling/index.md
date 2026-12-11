---
title: "Dependency-Aware Auto-Scaling for Serverless Computing and Cloud Resource Management"
date: 2026-07-02
lastmod: 2026-12-10
draft: false

summary: "A research summary of our dependency-aware serverless autoscaling paper: graph-based bottlenecks, multi-expert forecasting with MLP/LSTM/CNN, cold-start awareness, and cost-aware FaaS scaling."

authors:
  - admin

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
  - Cloud Computing
  - Serverless Computing
  - Distributed Systems
  - Research Summary
---

Serverless computing and Function-as-a-Service (FaaS) make provisioning and billing easier, but autoscaling is still hard. Dynamic workloads, cold-start latency, and inter-function dependencies can make scaling decisions unreliable when each function is treated on its own.

In our paper, **“An Auto-Scaling Approach for Serverless Environments Based on a Multi-Expert Consensus Mechanism,”** we propose a dependency-aware autoscaling framework for FaaS environments. The application is modeled as a directed dependency graph. High-impact bottleneck functions are identified with degree centrality. Near-term demand for those functions is predicted with lightweight MLP, LSTM, and CNN models, and the forecasts are combined through a multi-expert consensus mechanism inspired by Bayesian model averaging. The controller then accounts for cold starts and filters candidate actions with a cost-comparison step before scaling up, scaling down, or holding.

This work sits at the intersection of serverless systems, cloud resource management, workload forecasting, ensemble learning, and cost-aware elastic control. It is especially relevant for researchers studying predictive or proactive FaaS autoscaling, cold-start mitigation, dependency-aware scheduling, and learning-based controllers for cloud-native platforms.

## Paper

**An Auto-Scaling Approach for Serverless Environments Based on a Multi-Expert Consensus Mechanism**  
Mobina Kashaniyan, Mehrdad Ashtiani, Amirhossein Ghassemi  
Published in *Journal of Ambient Intelligence and Smart Environments*, SAGE Publications.

- [DOI](https://doi.org/10.1177/18761364261459585)
- [Publication page](https://mobinakashaniyan.github.io/publication/consensus-autoscaling-serverless/)
- [PDF](https://mobinakashaniyan.github.io/papers/an-auto-scaling-approach-serverless-environments-multi-expert-consensus.pdf)
- [arXiv:2607.15511](https://arxiv.org/abs/2607.15511)

## Citation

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

Kashaniyan, M., Ashtiani, M., & Ghassemi, A. (2026). An auto-scaling approach for serverless environments based on a multi-expert consensus mechanism. *Journal of Ambient Intelligence and Smart Environments*. https://doi.org/10.1177/18761364261459585
