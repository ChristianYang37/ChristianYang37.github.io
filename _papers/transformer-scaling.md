---
order: 200
title: "Unifying Learning Dynamics and Generalization in Transformers Scaling Law"
authors: ["Chiwun Yang"]
venue: "Preprint · 2025"
publication: "2025/12/26"
doi: "10.48550/arXiv.2512.22088"
arxiv: "2512.22088"
submitted: "2025/12/26"
abstract: >-
  The scaling law, a cornerstone of Large Language Model (LLM) development, predicts
  improvements in model performance with increasing computational resources. Yet, while
  empirically validated, its theoretical underpinnings remain poorly understood. This work
  formalizes the learning dynamics of transformer-based language models as an ordinary
  differential equation (ODE) system, then approximates this process to kernel behaviors.
  Departing from prior toy-model analyses, we rigorously analyze stochastic gradient descent
  (SGD) training for multi-layer transformers on sequence-to-sequence data with arbitrary data
  distribution, closely mirroring real-world conditions. Our analysis characterizes the
  convergence of generalization error to the irreducible risk as computational resources scale
  with data, especially during the optimization process. We establish matching upper and lower
  bounds on the excess risk, characterized by a distinct phase transition. In the initial
  optimization phase, the excess risk decays exponentially relative to the computational cost
  ${\sf C}$. However, once a specific resource allocation threshold is crossed, the system
  enters a statistical phase, where the generalization error follows a power-law decay of
  $Θ(\mathsf{C}^{-1/7})$. These rates are certified by complementary lower bounds – statistical,
  via an information-theoretic two-point reduction, and optimization-side, via a first-order
  oracle argument – rendering the two-stage law tight up to constants, logarithmic factors, and
  a condition-number gap. Beyond this unified framework, our theory derives isolated scaling
  laws for model size, training time, and dataset size, elucidating how each variable
  independently governs the bounds of generalization.
---
