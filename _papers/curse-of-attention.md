---
order: 100
title: "Curse of Attention: A Kernel-Based Perspective for Why Transformers Fail to Generalize on Time Series Forecasting and Beyond"
authors: ["Yekun Ke", "Yingyu Liang", "Zhenmei Shi", "Zhao Song", "Chiwun Yang"]
equal: true
venue: "CPAL 2025"
publication: "2025/06/15"
conference: "Proceedings of the 2nd Conference on Parsimony and Learning"
volume: 280
firstpage: "675"
lastpage: "738"
arxiv: "2412.06061"
submitted: "2024/12/08"
proceedings: "https://proceedings.mlr.press/v280/ke25a.html"
abstract: >-
  The application of transformer-based models on time series forecasting (TSF) tasks has long
  been popular to study. However, many of these works fail to beat the simple linear residual
  model, and the theoretical understanding of this issue is still limited. In this work, we
  propose the first theoretical explanation of the inefficiency of transformers on TSF tasks. We
  attribute the mechanism behind it to Asymmetric Learning in training attention networks. When
  the sign of the previous step is inconsistent with the sign of the current step in the
  next-step-prediction time series, attention fails to learn the residual features. This makes
  it difficult to generalize on out-of-distribution (OOD) data, especially on the
  sign-inconsistent next-step-prediction data, with the same representation pattern, whereas a
  linear residual network could easily accomplish it. We hope our theoretical insights provide
  important necessary conditions for designing the expressive and efficient transformer-based
  architecture for practitioners.
---
