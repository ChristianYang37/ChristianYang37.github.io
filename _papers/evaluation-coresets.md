---
order: 30
title: "Calibrated to the Past, Unstable for the Future: Rethinking Coresets for Transferable NLP Evaluation"
authors: ["Jiangxuan Long", "Chiwun Yang", "Xiaoyu Li"]
venue: "EACL 2027 · Main Conference"
accepted: true
publication: "2027"
conference: "Conference of the European Chapter of the Association for Computational Linguistics"
openreview: "j8HP7kVlxd"
abstract: >-
  Evaluation coresets are constructed from the scores of past systems, yet their purpose is to
  evaluate unseen future systems. A compact weighted subset can reproduce every calibration
  system's benchmark mean to machine precision while performing poorly on a new system. We
  formalize this calibration–transfer divide and characterize the conditions under which a
  coreset transfers. Deterministically, worst-case transfer error decomposes exactly into
  calibration-profile mismatch plus the ℓ₁ discrepancy between the coreset weights and the
  uniform benchmark; sparsity forces this weight discrepancy to remain at least 2(1−k/n),
  leaving even exact-fit coresets exposed to novel item-specific behavior. Under a spectrally
  bounded residual-covariance model, the exact minimax mean-squared transfer error takes a
  convex form trading profile fit against squared ℓ₂ weight stability, unifying exact
  calibration and uniform random sampling along a single continuum. We optimize this objective
  with Stability-FW, a sparse conditional-gradient algorithm in a centered lifted geometry that
  achieves an explicit, asymptotically sharp 1/k convergence rate. Across 200 whole-system
  holdout splits for each of six human-evaluation score views from SummEval and REALSumm, an
  exact nine-item coreset achieves numerical-zero calibration error yet incurs 1.115× the
  six-view mean held-out MAE of random sampling (1.356× MSE). Tuning stability strictly on
  calibration systems, Stability-FW reduces relative MAE to 1.003 and restores Kendall's τ from
  .636 to .677, while controlled crossover experiments and per-view diagnostics (including
  SummEval consistency and aggregate MSE) identify when diffuse weighting outperforms
  calibration fitting. Reliable benchmark compression therefore depends on explicit
  future-system assumptions and whole-system holdout validation alongside past-system
  reconstruction.
---
