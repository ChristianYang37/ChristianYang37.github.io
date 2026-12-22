---
order: 40
title: "Beyond Sparse Weights: When Is Attention Compressible?"
authors: ["Chiwun Yang", "Xiaoyu Li"]
venue: "Findings of EACL 2027"
accepted: true
publication: "2026/08/21"
doi: "10.48550/arXiv.2608.21541"
arxiv: "2608.21541"
submitted: "2026/08/21"
openreview: "NgEDNMiReg"
pdf_version: "v2"
pdf_date: "2026-11-28"
pdf_license: "by-sa"
abstract: >-
  KV-cache compression is often justified by attention maps with a few large weights. This is
  incomplete: large weights may not contain most of the mass, omitted values can cancel, and
  preserving the attention output may not preserve the task. We separate these questions. Global
  score gaps—not threshold counts—determine how many tokens are needed to retain a target mass.
  For a realized row, the weighted sum of omitted values is the exact missing statistic. A
  controlled retrieval–aggregation model explains when truncation helps and when it hurts. These
  results motivate CertKV, a training-free compressor that reserves one tail-summary slot per
  head and allocates the rest by value dispersion. Under matched budgets, CertKV ranks among the
  top two compressed point estimates in seven of nine LongBench-v2 settings. At 128K it ranks
  alongside Ada-KV on RULER. A packed Llama prototype reduces persistent cache storage from 8.59
  to 0.86 GB at 64K. Compressibility depends on the mass, values, future queries, and task—not
  on a sparse-looking map alone.
---
