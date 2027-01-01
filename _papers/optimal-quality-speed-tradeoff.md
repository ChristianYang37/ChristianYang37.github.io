---
order: 6
title: "Towards Optimal Quality-Speed Trade-off: The Spectral Geometry of Parallel Decoding in Masked Diffusion Language Models"
authors: ["Chiwun Yang", "Xiaoyu Li"]
venue: "Preprint · 2026"
publication: "2026-12-25"
doi: "10.48550/arXiv.2612.41789"
arxiv: "2612.41789"
submitted: "2026-12-25"
pdf_version: "v1"
pdf_date: "2026-12-25"
pdf_license: "by"
arxiv_category: "cs.CL"
abstract: >-
  Masked diffusion language models unmask multiple tokens per forward pass, yet parallel decoding
  breaks reasoning and code whenever coupled tokens commit simultaneously. Using the Efron-Stein
  interaction decomposition, we prove that parallel distortion equals to second order the energy
  of token groups whose latest-revealed members tie in the same round, and that merging rounds in
  time creates those exact spatial ties. On a switching-edge family with state-dependent
  conditioning, every static schedule suffers a linear round gap against adaptive last-touch
  reservation, while unguarded early self-fills cross a sharp Brier reliability threshold even as
  raw predictive KL stays strictly positive. Counterfactual probing on Dream-7B and LLaDA-8B
  uncovers a matching raw-KL versus Brier inversion across split policies, showing why dependency
  signals must pair with reliability gating. Guided by these principles, we introduce LastTouch, a
  training-free decoder combining reliability-gated value-sensitive influence with last-touch
  reservation that advances the quality-latency frontier across mathematical reasoning and code
  generation.
---
