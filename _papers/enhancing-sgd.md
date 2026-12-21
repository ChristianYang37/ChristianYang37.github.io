---
order: 220
title: "Enhancing Stochastic Gradient Descent: A Unified Framework and Novel Acceleration Methods for Faster Convergence"
authors: ["Yichuan Deng", "Zhao Song", "Chiwun Yang"]
venue: "Preprint · 2024"
publication: "2024/02/02"
doi: "10.48550/arXiv.2402.01515"
arxiv: "2402.01515"
submitted: "2024/02/02"
abstract: >-
  Based on SGD, previous works have proposed many algorithms that have improved convergence
  speed and generalization in stochastic optimization, such as SGDm, AdaGrad, Adam, etc.
  However, their convergence analysis under non-convex conditions is challenging. In this work,
  we propose a unified framework to address this issue. For any first-order methods, we
  interpret the updated direction $g_t$ as the sum of the stochastic subgradient $\nabla
  f_t(x_t)$ and an additional acceleration term $\frac{2|\langle v_t, \nabla f_t(x_t)
  \rangle|}{\|v_t\|_2^2} v_t$, thus we can discuss the convergence by analyzing $\langle v_t,
  \nabla f_t(x_t) \rangle$. Through our framework, we have discovered two plug-and-play
  acceleration methods: Reject Accelerating and Random Vector Accelerating, we theoretically
  demonstrate that these two methods can directly lead to an improvement in convergence rate.
---
