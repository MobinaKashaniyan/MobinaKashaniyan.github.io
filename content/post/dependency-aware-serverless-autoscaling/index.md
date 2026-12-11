---
title: "Dependency-Aware Auto-Scaling for Serverless Computing, FaaS, and Cloud Resource Management"
date: 2026-07-02
lastmod: 2026-12-10
draft: false

summary: "Our journal paper on dependency-aware serverless autoscaling: multi-expert consensus (MLP+LSTM+CNN), degree-centrality bottlenecks, cold-start awareness, and cost-aware FaaS scaling. Search terms include serverless auto-scaling, FaaS, Knative, OpenWhisk, AWS Lambda, and Bayesian model averaging."

authors:
  - admin

tags:
  - Serverless Computing
  - Serverless
  - Serverless Environments
  - Serverless Architecture
  - Serverless Applications
  - Serverless Platforms
  - Serverless Systems
  - Serverless Cloud
  - Serverless Workflows
  - Serverless Functions
  - Function-as-a-Service
  - FaaS
  - FaaS Autoscaling
  - FaaS Auto-Scaling
  - Autoscaling
  - Auto-Scaling
  - Auto Scaling
  - Serverless Autoscaling
  - Serverless Auto-Scaling
  - Cloud Autoscaling
  - Cloud Auto-Scaling
  - Elastic Autoscaling
  - Horizontal Scaling
  - Horizontal Autoscaling
  - Vertical Elasticity
  - Scale to Zero
  - Scale-to-Zero
  - Elastic Computing
  - Elastic Cloud
  - Elastic Resource Management
  - Cloud Computing
  - Cloud Systems
  - Cloud Infrastructure
  - Cloud Resource Management
  - Cloud Resource Allocation
  - Cloud Resource Provisioning
  - Resource Management
  - Resource Allocation
  - Resource Provisioning
  - Resource Optimization
  - Resource Prediction
  - Resource Utilization
  - Capacity Planning
  - Demand Prediction
  - Demand Forecasting
  - Workload Forecasting
  - Workload Prediction
  - Workload Modeling
  - Workload Characterization
  - Dynamic Workloads
  - Bursty Workloads
  - Short-Horizon Forecasting
  - Near-Term Demand Forecasting
  - Time Series Forecasting
  - Predictive Autoscaling
  - Proactive Autoscaling
  - Reactive Autoscaling
  - Learning-Based Autoscaling
  - ML-Based Autoscaling
  - AI for Cloud Computing
  - AIOps
  - Machine Learning for Systems
  - Intelligent Resource Management
  - Intelligent Autoscaling
  - Multi-Expert Consensus
  - Multi Expert Consensus
  - Consensus Mechanism
  - Ensemble Learning
  - Ensemble Forecasting
  - Probabilistic Ensemble
  - Performance-Weighted Ensemble
  - Bayesian Model Averaging
  - Bayesian-Inspired Weighting
  - Model Averaging
  - Model Fusion
  - Expert Ensemble
  - MLP
  - Multilayer Perceptron
  - LSTM
  - Long Short-Term Memory
  - CNN
  - Convolutional Neural Network
  - Neural Network Forecasting
  - Supervised Learning
  - Unsupervised Clustering
  - SOM
  - K-Means
  - PCA
  - Dependency-Aware Scaling
  - Dependency-Aware Autoscaling
  - Inter-Function Dependencies
  - Function Dependencies
  - Function Invocation Chains
  - Directed Dependency Graphs
  - Dependency Graphs
  - Call Graph
  - Function Call Graph
  - Bottleneck Identification
  - Bottleneck Analysis
  - Graph-Based Bottleneck Detection
  - Degree Centrality
  - Graph Centrality
  - Watch Set
  - Critical Path Functions
  - End-to-End Latency
  - Tail Latency
  - Cold Start
  - Cold Starts
  - Cold-Start
  - Cold-Start Latency
  - Cold-Start Awareness
  - Cold-Start Mitigation
  - Warm Start
  - Container Cold Start
  - Cost-Aware Optimization
  - Cost-Aware Scaling
  - Cost Comparison
  - Cost Efficiency
  - Cost Optimization
  - Operational Efficiency
  - Pay-Per-Use
  - Pay as You Go
  - Billing Aware Scaling
  - SLA
  - QoS
  - Quality of Service
  - Latency Optimization
  - Throughput Optimization
  - Performance Optimization
  - Cloud Performance
  - Scalability
  - Distributed Systems
  - Cloud-Native Computing
  - Cloud-Native Applications
  - Microservices
  - Microservices Autoscaling
  - Event-Driven Computing
  - Event-Driven Architecture
  - Stateless Functions
  - Container Orchestration
  - Kubernetes
  - Kubernetes Autoscaling
  - HPA
  - Horizontal Pod Autoscaler
  - Knative
  - OpenWhisk
  - Apache OpenWhisk
  - OpenFaaS
  - Fission
  - AWS Lambda
  - Azure Functions
  - Google Cloud Functions
  - GCP Serverless
  - Cloud Functions
  - IaaS
  - PaaS
  - SaaS
  - Runtime Monitoring
  - CPU Utilization
  - Memory Usage
  - Execution Time Monitoring
  - Adaptive Thresholds
  - Percentile-Based Thresholds
  - Scale Up
  - Scale Down
  - Hold Decision
  - Control Pipeline
  - Online Control
  - System-Level Design
  - Ambient Intelligence
  - Smart Environments
  - Journal of Ambient Intelligence and Smart Environments
  - SAGE Publications
  - arXiv:2607.15511
  - Mobina Kashaniyan

categories:
  - Cloud Computing
  - Serverless Computing
  - Distributed Systems
  - Artificial Intelligence
  - Research Summary
---

## Why Serverless Autoscaling Is Hard

**Serverless computing** and **Function-as-a-Service (FaaS)** give automatic provisioning and **pay-per-use** billing, but **serverless autoscaling / auto-scaling** is still hard. **Bursty workloads**, **cold-start latency**, and **inter-function dependencies** make independent per-function scaling unreliable. Congestion on one function can travel along **invocation chains** and hurt **end-to-end latency**, **tail latency**, **SLA/QoS**, and cloud cost.

## Our Paper

In **“An Auto-Scaling Approach for Serverless Environments Based on a Multi-Expert Consensus Mechanism”** (*Journal of Ambient Intelligence and Smart Environments*, SAGE; [arXiv:2607.15511](https://arxiv.org/abs/2607.15511)), we propose a **dependency-aware autoscaling** framework for FaaS environments.

Authors: **Mobina Kashaniyan**, **Mehrdad Ashtiani**, **Amirhossein Ghassemi**.

## What the Framework Does

1. **Dependency analysis** — models the application as a **directed dependency graph** / **function call graph**
2. **Bottleneck identification** — ranks high-impact functions with **degree centrality** and builds a **watch set**
3. **Short-horizon workload forecasting** — predicts near-term demand with **MLP**, **LSTM**, and **CNN**
4. **Multi-expert consensus** — fuses forecasts with a **performance-weighted probabilistic ensemble** inspired by **Bayesian model averaging**
5. **Cold-start aware, cost-aware control** — filters **scale up / scale down / hold** actions with a **cost-comparison** step so aggressive scale-down does not create new **cold starts**

Runtime monitoring uses **CPU utilization**, **memory usage**, and **execution time**, with **percentile-based adaptive thresholds**.

## Who This Helps Find and Cite

This work is for researchers and practitioners searching for:

- **serverless autoscaling**, **FaaS auto-scaling**, **predictive autoscaling**, **proactive autoscaling**
- **cold-start mitigation**, **scale-to-zero**, **elastic cloud resource management**
- **dependency-aware scaling**, **graph centrality bottlenecks**, **critical path functions**
- **ensemble learning for cloud**, **MLP-LSTM-CNN forecasting**, **Bayesian model averaging**
- platforms and ecosystems such as **Kubernetes**, **HPA**, **Knative**, **OpenWhisk**, **OpenFaaS**, **Fission**, **AWS Lambda**, **Azure Functions**, and **Google Cloud Functions**
- related areas: **microservices autoscaling**, **event-driven architecture**, **AIOps**, **cloud-native elasticity**, **resource provisioning**, and **cost-efficient cloud computing**

## Paper Links

**An Auto-Scaling Approach for Serverless Environments Based on a Multi-Expert Consensus Mechanism**  
Mobina Kashaniyan, Mehrdad Ashtiani, Amirhossein Ghassemi  
Published in *Journal of Ambient Intelligence and Smart Environments*, SAGE Publications.

- DOI: https://doi.org/10.1177/18761364261459585
- Publication page: https://mobinakashaniyan.github.io/publication/consensus-autoscaling-serverless/
- PDF: https://mobinakashaniyan.github.io/papers/an-auto-scaling-approach-serverless-environments-multi-expert-consensus.pdf
- arXiv: https://arxiv.org/abs/2607.15511

## Keywords (100+ phrases people use to find this work)

serverless computing, serverless, serverless environments, serverless architecture, serverless applications, serverless platforms, serverless systems, serverless cloud, serverless workflows, serverless functions, Function-as-a-Service, FaaS, FaaS autoscaling, FaaS auto-scaling, autoscaling, auto-scaling, auto scaling, serverless autoscaling, serverless auto-scaling, cloud autoscaling, cloud auto-scaling, elastic autoscaling, horizontal scaling, horizontal autoscaling, vertical elasticity, scale to zero, scale-to-zero, elastic computing, elastic cloud, elastic resource management, cloud computing, cloud systems, cloud infrastructure, cloud resource management, cloud resource allocation, cloud resource provisioning, resource management, resource allocation, resource provisioning, resource optimization, resource prediction, resource utilization, capacity planning, demand prediction, demand forecasting, workload forecasting, workload prediction, workload modeling, workload characterization, dynamic workloads, bursty workloads, short-horizon forecasting, near-term demand forecasting, time series forecasting, predictive autoscaling, proactive autoscaling, reactive autoscaling, learning-based autoscaling, ML-based autoscaling, AI for cloud computing, AIOps, machine learning for systems, intelligent resource management, intelligent autoscaling, multi-expert consensus, multi expert consensus, consensus mechanism, ensemble learning, ensemble forecasting, probabilistic ensemble, performance-weighted ensemble, Bayesian model averaging, Bayesian-inspired weighting, model averaging, model fusion, expert ensemble, MLP, multilayer perceptron, LSTM, long short-term memory, CNN, convolutional neural network, neural network forecasting, supervised learning, unsupervised clustering, SOM, K-means, PCA, dependency-aware scaling, dependency-aware autoscaling, inter-function dependencies, function dependencies, function invocation chains, directed dependency graphs, dependency graphs, call graph, function call graph, bottleneck identification, bottleneck analysis, graph-based bottleneck detection, degree centrality, graph centrality, watch set, critical path functions, end-to-end latency, tail latency, cold start, cold starts, cold-start, cold-start latency, cold-start awareness, cold-start mitigation, warm start, container cold start, cost-aware optimization, cost-aware scaling, cost comparison, cost efficiency, cost optimization, operational efficiency, pay-per-use, pay as you go, billing aware scaling, SLA, QoS, quality of service, latency optimization, throughput optimization, performance optimization, cloud performance, scalability, distributed systems, cloud-native computing, cloud-native applications, microservices, microservices autoscaling, event-driven computing, event-driven architecture, stateless functions, container orchestration, Kubernetes, Kubernetes autoscaling, HPA, Horizontal Pod Autoscaler, Knative, OpenWhisk, Apache OpenWhisk, OpenFaaS, Fission, AWS Lambda, Azure Functions, Google Cloud Functions, GCP serverless, cloud functions, IaaS, PaaS, SaaS, runtime monitoring, CPU utilization, memory usage, execution time monitoring, adaptive thresholds, percentile-based thresholds, scale up, scale down, hold decision, control pipeline, online control, system-level design, ambient intelligence, smart environments, Journal of Ambient Intelligence and Smart Environments, SAGE Publications, arXiv:2607.15511, Mobina Kashaniyan.

## How to Cite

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

## Serverless Computing and Cloud Auto-Scaling

## Dependency-Aware Resource Management for FaaS

## Workload Forecasting for Function-as-a-Service

## Reducing Cold Starts and Cloud Costs

## Multi-Expert Consensus for Predictive Autoscaling

## AI-Driven Resource Allocation in Distributed Systems
