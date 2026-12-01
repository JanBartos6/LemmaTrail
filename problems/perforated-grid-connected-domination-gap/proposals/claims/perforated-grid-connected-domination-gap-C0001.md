---
id: perforated-grid-connected-domination-gap-C0001
type: claim
status: needs-review
evidence_type: formal-proof
route_ids: []
depends_on: []
source_ids: [BICKLE-A291775, PERFORATED-2026]
authors:
  - name: Timur Bakhodirkhodzhaev
    github: TimurAutomation
    role: proposer
contributors: []
reviewers: []
curators: []
ai_assistance:
  used: true
  model: GPT-6.2
  role: mathematical-research-and-formalization
review:
  llm_reviewed: false
  human_reviewed: false
  formal_reviewed: false
---

# Statement

For every nonnegative integer M there is a connected coarse mask containing the entire boundary of a rectangle of coarse width 11 whose perforated Manhattan graph has independent domination number at least M larger than its ordinary domination number.

# Dependencies

The exact graph, frame and domination definitions are in the pinned source. The original OEIS A291775 problem is an acknowledged solved baseline, not the result claimed here.

# Derivation

## Step C1

The published formal target gives, for every integer n >= 1, a connected coarse mask H_n of width 11, height 10n+2 and cardinality 56n+22, containing the complete rectangular boundary. The theorem includes a coarse walk from (0,0) to every occupied point. The eight-cell rings are connected, and adjacent coarse cells have fine-grid edges between rings, so the fine graph is connected.

## Step C2

The same target constructs an ordinary dominating set of cardinality at most 116n+46 and proves every independent dominating set has cardinality at least 117n+44-floor(n/2). Thus i(G)-gamma(G) >= ceil(n/2)-2. Choosing n=2M+4 proves the statement.

# Evidence and reproducibility

- [Detailed proof and graph model](https://github.com/TimurAutomation/perforated-grid-domination/blob/062c2ab08b7403a717ee6cf2401b9478ecb0086a/publication/M11-F.md).
- [Exact Challenge](https://github.com/TimurAutomation/perforated-grid-domination/blob/062c2ab08b7403a717ee6cf2401b9478ecb0086a/ChallengeConnectedFrame.lean) and [Solution, M11ConnectedFrame.main](https://github.com/TimurAutomation/perforated-grid-domination/blob/062c2ab08b7403a717ee6cf2401b9478ecb0086a/SolutionConnectedFrame.lean).
- [Comparator configuration](https://github.com/TimurAutomation/perforated-grid-domination/blob/062c2ab08b7403a717ee6cf2401b9478ecb0086a/verification/comparator-connected-frame.json) and [successful check](https://github.com/TimurAutomation/perforated-grid-domination/blob/062c2ab08b7403a717ee6cf2401b9478ecb0086a/verification/connected-frame-check.log).
- [Clean-build and verification record](https://github.com/TimurAutomation/perforated-grid-domination/blob/062c2ab08b7403a717ee6cf2401b9478ecb0086a/verification/CLEAN-BUILD.md). Lean 4.36.0, mathlib fc4f59e577feb1a4956671bc04ac18aaaf8cd842. The original source reports both kernels accepted the exact connected-frame target and its complete Comparator run exited zero; wrong and admitted target controls were rejected. Use the pinned repository replay instructions to reproduce.

# Branch Point

None. This is a distinct extension of the known original carpet result.

# Gap

No claim of a world-first result or external human review is made. The author-supplied formal evidence needs independent review by this project. The minimum possible width is not determined by the theorem. The separate module-system port is not part of this verified snapshot.

# Next Step

Check the exact Challenge/Solution correspondence and the two inequalities against the published construction. For further research, compare the structural criterion for narrower frames before attempting an optimal-width result; establish the literature status before labeling any new question open.