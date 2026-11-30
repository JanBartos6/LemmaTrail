---
id: rhombitrihexagonal-identifying-code-density-c0001
type: claim
status: proposed
evidence_type: derivation
route_ids: []
depends_on: [rhombitrihexagonal-identifying-code-density]
source_ids: [sampaio-2026, timur-2026, timur-2026-lean]
authors:
  - name: Timur Bakhodirkhodzhaev
    github: TimurAutomation
    role: proposer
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

# Statement

Candidate: every ordinary radius-one identifying code on the infinite rhombitrihexagonal grid has graph-ball limsup density at least 11/30. Combined with Sampaio's upper bound, this would establish equality.

# Dependencies

The grid and neighborhood definitions in Sampaio's paper and the finite integer discharging certificate in the linked research release.

# Derivation

## Step C1

Encode the local identifying-code constraints and verify the finite charge inequalities. Each elementary region has initial charge 66, and its net outgoing charge is bounded by 60 times its local code count. The paired interface contributions have nonpositive sum in the lower-bound estimate. The exact patches, counts and integer inequalities are available in the pinned manuscript and supplement; the proof does not rely on floating-point LP feasibility.

## Step C2

For a finite collection A of cells, sum the local inequalities and cancel paired interfaces. With c(A) the code count in its six-vertex cells and b(A) the boundary count defined in the manuscript, obtain

132 |A| <= 60 c(A) + 66 b(A).

Thus c(A)/(6 |A|) >= 11/30 - (11/60) b(A)/|A|.

## Step C3

Use the graph-ball boundary subsequence justified by polynomial growth, as detailed in the manuscript, to make the boundary-to-volume term tend to zero. This step is needed for arbitrary infinite codes; a periodic optimum alone would not suffice. The upper bound 11/30 is credited to Sampaio.

# Evidence

- Original problem and upper bound: https://arxiv.org/abs/2610.32192v4
- Pinned manuscript, certificates and verification instructions: https://github.com/TimurAutomation/identifying-codes-archimedean/tree/2f358e09c24d79ef5107532e25eb300a4276f45a
- Release: https://github.com/TimurAutomation/identifying-codes-archimedean/releases/tag/v1.0.0

- Lean 4.36 supplement (pinned): https://github.com/TimurAutomation/identifying-codes-archimedean/tree/f97a85610b780c3f69b3759f91c6baf2e9e4d61a/formalization

The theorem `RhombIntegrated.density_lower_approx` proves the unrestricted graph-ball limsup lower bound on the coordinate graph for every identifying code and valid center: for natural p, q, R with 30p < 11q, there is r ≥ R with p |B_r| < q |C ∩ B_r|. All ten modules compiled locally without `sorry`; the theorem depends on five disclosed `native_decide` computational axioms in addition to standard axioms. The matching upper bound remains the cited mathematical result and periodic witness, not a fully formalized upper-density theorem.

The release reports 23/23 portable checks across the four-grid study. This is not a count of independent proofs. The candidate is computationally assisted; no claim of a complete kernel-only Lean proof is made.

# Branch Point

None; this is a new problem workspace.

# Gap

Independent mathematical review of the local certificate's domain coverage and the boundary argument is pending. The lower-bound globalization now compiles in Lean; removing the five computational axioms, independently checking statement equivalence, and formalizing the upper-density argument remain pending. Global priority is not established. No reviewed flags are asserted.

# Next Step

Reproduce the rhomb-specific checks following the pinned release instructions, then independently audit the local-to-global boundary argument and its density convention. Record any counterexample or missing hypothesis as a separate review object.
