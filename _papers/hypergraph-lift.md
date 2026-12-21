---
order: 50
title: "Does a Hypergraph Lift Add Information? Task-Relative Identifiability and a Matched GNN Audit"
authors: ["Xiaoyu Li", "Zheng Gao", "Jiangxuan Long", "Chiwun Yang", "Jiaojiao Jiang"]
venue: "Findings of WSDM 2027"
accepted: true
publication: "2027"
conference: "Findings of the 20th ACM International Conference on Web Search and Data Mining"
external: "https://zhenggao-30.github.io/publications/does-a-hypergraph-lift-add-information.html"
abstract: >-
  Hypergraph neural networks (HNNs) are often credited with exploiting higher-order information,
  but benchmark comparisons can simultaneously change the observed relation, propagation
  operator, and architecture. We give a task-relative account of what information a hypergraph
  representation adds. A target is identifiable from a projection exactly when it is constant on
  every projection fiber. For linear observations and tasks, this yields a kernel/row-space
  criterion, an exact Gaussian Bayes-risk formula, and a sharp two-point lower bound. A
  deterministic graph-to-hypergraph lift has zero conditional information and cannot improve
  unrestricted Bayes risk. Standard HGNN propagation and the target implicit variant are exactly
  graph computations on a weighted projection; a four-node collision marks the boundary. We test
  these claims with twelve graph, feature, and reference-incidence baselines plus a
  size/weight-aware witness on five real hypergraphs and the collision, using validation-only
  tuning and ten paired replicates. The witness reaches 100% on the collision while all
  projected methods and four generic incidence ports remain at 50%, separating incidence access
  from usable capacity. There is no uniform winner on real tasks: the selected graph family
  leads on Cora-Cite and Cora coauthorship by 5.29 and 2.55 accuracy points, while the selected
  incidence family leads on Walmart by 3.73. On Walmart, a wider projection control attains
  66.64% versus AllSetFormer's 70.37%, with both often reaching the fixed horizon; singleton
  completion changes the same graph configuration by −4.93 points. Thus this restricted-model
  gap cannot be assigned to residual incidence information: capacity, architecture, operator,
  and optimization remain live explanations. We provide an actionable standard for attributing
  HNN gains to information, operators, or inductive bias.
---
