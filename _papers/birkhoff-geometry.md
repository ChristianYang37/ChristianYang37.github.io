---
order: 170
title: "The Birkhoff Geometry of Manifold-Constrained Hyper-Connections: Two Channels, Vertex Viscosity, and Sinkhorn as a Retraction"
authors: ["Xiaoyu Li", "Zhizhou Sha", "Chiwun Yang"]
venue: "Preprint · 2026"
publication: "2026/10/05"
doi: "10.48550/arXiv.2610.06653"
arxiv: "2610.06653"
submitted: "2026/10/05"
abstract: >-
  Hyper-connections widen the residual stream of a Transformer to $n$ parallel streams. Their
  manifold-constrained version (mHC) mixes the streams at each layer with a doubly stochastic
  matrix, which it computes by Sinkhorn normalization of exponentiated logits. We give a
  geometric theory of this design on the Birkhoff polytope. First, a doubly stochastic mixer
  splits the stream into a mean channel, on which mHC is exactly a residual network, and a
  difference channel, which each layer contracts by its second singular value $σ_2 \le 1 - n
  \min_{ij} H_{ij}$. Thus the extra width is a fading memory with a horizon of $1/(1-σ_2)$
  layers, and among nonnegative mixers only the permutations do not collapse. Second, the
  Sinkhorn-logit map is a global chart, and its logit gradient is exactly the Fisher-Rao
  gradient. Thus logit gradient flow follows a squared Fisher-Rao metric, and the
  straight-through update is exactly entropic mirror descent. Third, under logit gradient flow
  the logarithm of each entry moves at a rate of at most $4n^3\|\nabla f\|_\infty \varepsilon$,
  where $\varepsilon$ is the distance to the nearest permutation. Thus gradient flow approaches
  and leaves the vertices only at rate $1/t$, but mirror descent moves at an exponential rate.
  Fourth, the local convergence factor of Sinkhorn is $σ_2^2$, so a fixed iteration budget
  limits the horizon. Experiments confirm the predicted rates.
---
