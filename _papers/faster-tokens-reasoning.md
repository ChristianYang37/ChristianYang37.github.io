---
order: 7
title: "When Faster Tokens Slow Down Reasoning: Exact-Decode Early Stopping Beyond Per-Token Approximation"
authors: ["Chiwun Yang", "Xiaoyu Li"]
venue: "Preprint · 2026"
publication: "2026-12-29"
doi: "10.48550/arXiv.2612.46492"
arxiv: "2612.46492"
submitted: "2026-12-29"
pdf_version: "v1"
pdf_date: "2026-12-29"
pdf_license: "by"
arxiv_category: "cs.CL"
abstract: >-
  Approximate inference methods such as sparse attention and quantization accelerate single
  decoding steps, yet often make reasoning models write longer chains until derivations hit token
  limits and lose accuracy. We prove an exact formula linking step-level errors to chain length
  and accuracy: when approximation nudges a model to extend its derivation, extra steps compound
  geometrically, erasing per-token speedups and leaving inference slower and less accurate.
  Real-GPU evaluations confirm longer traces, multiplied truncations, and stagnant or slower time
  per correct answer. This motivates keeping intermediate reasoning exact, deciding only when to
  stop, and reinvesting freed KV memory into larger batches. Because prompting an answer
  mid-thought makes models finish eagerly even on wrong guesses, ContraStop tests whether stopping
  survives swapping in a competing answer, calibrated on online stopping points. Across five
  benchmarks and four models under one fixed setup, ContraStop sharply cuts tokens and truncations
  while preserving accuracy for multi-fold speedup.
---
