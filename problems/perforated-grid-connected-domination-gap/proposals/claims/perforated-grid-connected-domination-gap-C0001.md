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

For every nonnegative integer $K$, there exists a connected finite coarse mask containing the entire boundary of a rectangle of coarse width $11$ such that its perforated Manhattan graph $G$ satisfies $i(G)-\gamma(G)\ge K$. Here $\gamma$ and $i$ denote ordinary and independent domination numbers.

# Dependencies

Replace each occupied coarse cell $(a,b)$ by the eight points $(3a+u,3b+v)$ with $u,v\in\{0,1,2\}$ and $(u,v)\ne(1,1)$. Edges join vertices at Manhattan distance one. A dominating set meets every closed neighborhood; an independent dominating set also contains no edge. Each eight-cell ring is connected, and adjacent occupied coarse cells are joined by fine-grid edges.

The original finite carpet problem is a known solved baseline (OEIS A291775), not the theorem asserted here.

# Derivation

## Step C1 — Construction

Let $M$ be the complete coarse $7\times8$ perimeter together with the nine cells

$$
\{(1,2),(2,2),(2,4),(3,2),(3,3),(3,4),(3,5),(4,3),(4,4)\}.
$$

It has 35 coarse cells. For $n\ge1$, take the complete perimeter of $[0,10]\times[0,10n+1]$; insert $M+(2,2+10j)$ and the connector $(1,3+10j)$ for each $0\le j<n$. The resulting mask $H_n$ contains $56n+22$ cells: $20n+22$ perimeter cells, $35n$ module cells, and $n$ connectors. Every module attaches to the left frame through its connector. Thus $H_n$ is connected, and so is its fine graph.

The module touches its exterior only across the west face of its coarse cell $(0,1)$ (before translation).

## Step C2 — Finite interface lemma

The verified finite lemma gives an ordinary dominating set of 74 vertices in the fine graph of $M$ containing $(0,5)$. Every independent subset of the fine graph of $M$ dominating all vertices outside the relaxed interface $R=\{(0,3),(0,4),(0,5)\}$ has at least 75 vertices. Thus arbitrary external domination along that interface cannot evade this lower bound. The formal certificate and explicit witness are linked below.

## Step C3 — Ordinary upper bound

Select two diagonal corners in each frame cell and two additional extreme corners for the rectangle. Select the 74-vertex witness in every module and two diagonal corners in each connector; the remaining connector corners are dominated by the frame and module. This yields

$$
\gamma(G(H_n))\le 2(20n+22)+2+76n=116n+46.
$$

## Step C4 — Independent lower bound

Any independent dominating set selects at least $75n$ vertices in the modules, by Step C2. The remainder has $21n+22$ coarse cells. Each cell has four side-midpoint ports, at most two of which can be dominated by one selected remainder vertex when counted over all remainder ports. At most $n$ remainder ports are dominated from modules (one per interface). Consequently,

$$
i(G(H_n))\ge75n+2(21n+22)-\lfloor n/2\rfloor
=117n+44-\lfloor n/2\rfloor.
$$

Subtracting the ordinary upper bound gives

$$
i(G(H_n))-\gamma(G(H_n))\ge\lceil n/2\rceil-2.
$$

Choose $n=2K+4$. The stated gap follows. Neither inequality claims the exact minimum for the entire family.

# Evidence and reproducibility

- [Research article](https://github.com/TimurAutomation/domination-in-perforated-grids/releases/download/v1.0.0/structural-paper.pdf) and [detailed mathematical construction](https://github.com/TimurAutomation/domination-in-perforated-grids/blob/77a728125d2816c929018b99f188ec740039b09d/publication/arbitrary-masks-and-separation.md).
- [Finite interface lemma and construction proof](https://github.com/TimurAutomation/domination-in-perforated-grids/blob/77a728125d2816c929018b99f188ec740039b09d/verification/CONNECTED-FRAME-GAP.md).
- [Independent formal statement](https://github.com/TimurAutomation/domination-in-perforated-grids/blob/77a728125d2816c929018b99f188ec740039b09d/ChallengeConnectedFrame.lean) and [formal proof](https://github.com/TimurAutomation/domination-in-perforated-grids/blob/77a728125d2816c929018b99f188ec740039b09d/SolutionConnectedFrame.lean).
- [Comparison configuration](https://github.com/TimurAutomation/domination-in-perforated-grids/blob/77a728125d2816c929018b99f188ec740039b09d/verification/comparator-connected-frame.json) and [successful verification record](https://github.com/TimurAutomation/domination-in-perforated-grids/blob/77a728125d2816c929018b99f188ec740039b09d/verification/connected-frame-check.log).

The independent formal statement and solution agree; both NanoDa and the default exported Lean kernel accepted the exact target. The permitted axioms are propext, Classical.choice, and Quot.sound. The current research repository preserves the original checked Lean source bytes.

# Branch Point

None; this is a distinct extension of the known original carpet result.

# Gap

The minimum possible coarse width for an unbounded gap remains undetermined by this theorem. The supplied proof evidence has not yet been independently reviewed by LemmaTrail; no priority or human peer-review claim is made.

# Next Step

Review the finite relaxed-interface lemma and the port-counting lower bound against the pinned formal statement. Further work may investigate smaller widths after establishing the relevant literature status.
