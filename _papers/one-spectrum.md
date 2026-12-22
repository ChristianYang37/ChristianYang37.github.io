---
order: 190
title: "One Spectrum, Two Resources: Data-Memory Scaling in Autoregressive Prediction"
authors: ["Chiwun Yang", "Xiaoyu Li"]
venue: "Preprint · 2026"
publication: "2026/09/11"
doi: "10.48550/arXiv.2609.13500"
arxiv: "2609.13500"
submitted: "2026/09/11"
pdf_version: "v1"
pdf_date: "2026-09-11"
pdf_license: "by-nc-sa"
abstract: >-
  How much learned memory is needed to benefit from more data? We show that the two resources
  are governed by one predictive-energy spectrum in a positive-entropy autoregressive retrieval
  source. Each coordinate contributes its query probability times the squared radius of its
  unknown logit. Writing $μ$ for the resulting energy spectrum, we prove the minimax law
  $\mathfrak R^*_{\rm value}(n,B)\asymp_R Φ_μ(n^{-1})+Φ_μ(τ_B),
  Φ_μ(t)=\int\min\{x,t\}\,μ(\mathrm dx),$ for $n$ prediction blocks and a learned state with at
  most $2^B$ values. Data set the resolution $1/n$; memory sets the level $τ_B$ reached by
  optimal bit allocation. The complete curve also recovers the positive spectrum.
  Energy-dimension pairing is essential: two causal sources with identical block-energy and
  block-dimension marginals have different data and memory exponents. A masked query-key
  attention head learns the route and values, realizing the law with explicit routing, format,
  and arithmetic errors. Further results give exponent-adaptive allocation, finite-precision
  realization, and compute-precision laws under two-sided arithmetic assumptions. Experiments
  recover the data-memory collapse and coupling exponents, explain the routing and allocation
  mechanisms, and examine weight-only quantization across six pretrained-model scales.
---
