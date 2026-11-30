---
id: rhombitrihexagonal-identifying-code-density
title: Minimum identifying-code density of the rhombitrihexagonal grid
status: proposed
area: graph theory and combinatorics
source_ids: [sampaio-2026, timur-2026-lean]
authors:
  - name: Rudini Sampaio
    github: null
    role: source-author
contributors: []
reviewers: []
curators: []
ai_assistance:
  used: true
  model: OpenAI ChatGPT (exact version not recorded)
  role: research reasoning, verification and drafting
review:
  llm_reviewed: false
  human_reviewed: false
  formal_reviewed: false
---

# Problem

Let G be the infinite rhombitrihexagonal grid (3.4.6.4), with ordinary graph adjacency and closed radius-one neighborhoods N[v]. An identifying code C satisfies N[v] intersect C nonempty for each v, and these intersections differ for distinct vertices. Determine its minimum asymptotic density, using the graph-ball limsup density as in Sampaio's preprint.

# Scope

The bounds reported by Sampaio are 1/3 and 11/30. The accompanying proposal gives a reproducible lower-bound candidate of 11/30, matching the published upper bound. It concerns this grid alone, not finite tori or other identifying-code variants.

# Sources

- Rudini Sampaio, Identifying codes in Archimedean grids, arXiv:2610.32192v4, https://arxiv.org/abs/2610.32192v4
- Candidate manuscript and certificates: https://github.com/TimurAutomation/identifying-codes-archimedean/tree/2f358e09c24d79ef5107532e25eb300a4276f45a

- Lean lower-bound supplement: https://github.com/TimurAutomation/identifying-codes-archimedean/tree/f97a85610b780c3f69b3759f91c6baf2e9e4d61a/formalization

# Known Equivalent Forms

None asserted.

# Initial Routes

- [Matching lower-bound candidate](proposals/claims/rhombitrihexagonal-identifying-code-density-c0001.md)

# Notes

The proposal is computationally assisted and not independently reviewed. The unrestricted graph-ball lower bound for the coordinate graph is now formalized in Lean 4.36 without `sorry`, subject to five explicitly disclosed `native_decide` computational axioms. This is not a complete kernel-only formalization; formal upper-density and geometric statement-equivalence checks remain pending. All text here is a new concise summary; source documents retain their original licenses.
