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

It has 35 coarse cells. For $n\ge1$, take the complete perimeter of $[0,10]\times[0,10n+1]$; insert $M+(2,2+10j)$ and the connector $(1,3+10j)$ for each $0\le j<n$. The resulting mask $H_n$ contains $56n+22$ cells: $20n+22$ perimeter cells, $35n$ module cells, and $n$ connectors. The perimeter is connected. The nine added cells in each module form a connected set attached to its perimeter through $(1,2)$ and $(0,2)$. Distinct modules occupy disjoint row intervals of length eight separated by two vacant rows, and they do not touch the outer frame. Each connector joins its module to the left perimeter. Thus $H_n$ is connected, and so is its fine graph.

The module touches its exterior only across the west face of its coarse cell $(0,1)$ (before translation).

## Step C2 — Finite interface lemma

The verified finite lemma gives an ordinary dominating set of 74 vertices in the fine graph of $M$ containing $(0,5)$. Every independent subset of the fine graph of $M$ dominating all vertices outside the relaxed interface $R=\{(0,3),(0,4),(0,5)\}$ has at least 75 vertices. Thus arbitrary external domination along that interface cannot evade this lower bound. For the ordinary witness, encode the selected fine columns in row $y$ by $\sum_{x\ \mathrm{selected}}2^x$. The 24 row masks, from $y=0$ to $23$, are:

    1198370, 8, 299601, 1048580, 0, 262145
    1050916, 0, 262729, 1067012, 0, 266753
    1065540, 2112, 270593, 1049604, 2048, 262657
    1048580, 262144, 524289, 149796, 1048576, 299593

Their popcounts sum to 74, all selected vertices belong to the graph, and every closed neighborhood meets the selected set. Row 5 includes column 0.

For the relaxed lower bound, let $P$ be the 140 side-midpoint ports of the module. For a selected subset $D$, put $a(D)=|\{v\in D:|N[v]\cap P|=1\}|$ and $e_R(D)=\sum_{p\in P}(|N[p]\cap D|-b_p)$, where $b_p=0$ for $p\in R$ and $b_p=1$ otherwise. Every vertex covers one or two ports, and exactly one port belongs to $R$. Double counting gives

$$
2|D|=139+a(D)+e_R(D).
$$

For a feasible relaxed cover both terms are nonnegative. If $|D|\le74$, their sum is at most 9. Encode required domination by one positive clause per closed neighborhood outside $R$, independence by a negative pair clause per edge, and port excess by unary threshold indicators. Each selected vertex covering one port contributes its selection bit to the counter; each port contributes its forced excess indicators. A genuine feasible subset with at most 74 vertices extends to a satisfying assignment of this CNF, by choosing the actual threshold values. The archived case-2 RUP refutation proves this CNF unsatisfiable, hence no such subset exists. An alternative proof uses exact min-sum elimination over Boolean factors (penalty 281 for a violated required domination or independence constraint); the relaxed minimum is 75. The finite computations are the only non-analytic premise of the following assembly argument.

## Step C3 — Ordinary upper bound

Use the northeast and southwest corners in every perimeter block and connector, plus the northwest and southeast corners of the entire rectangle. The perimeter supplies a predecessor and successor for each non-extreme unselected corner. Select the translated 74-vertex witness in every module. The two unselected corners of a connector are its northwest and southeast corners: the former is dominated by the northeast corner of the frame block immediately west, the latter by the translated module vertex $(0,5)$. All connector ports are dominated by its diagonal corners. This yields

$$
\gamma(G(H_n))\le 2(20n+22)+2+76n=116n+46.
$$

## Step C4 — Independent lower bound

Any independent dominating set selects at least $75n$ vertices in the modules, by Step C2. The remainder has $21n+22$ coarse cells. Each cell has four side-midpoint ports, at most two of which can be dominated by one selected remainder vertex when counted over all remainder ports. Each interface consists of three fine edges, two joining corners and one joining side midpoints. Only the latter reaches a remainder port. Thus at most $n$ remainder ports can be dominated from modules. Consequently,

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

- [Structural article](https://github.com/TimurAutomation/domination-in-perforated-grids/releases/download/v1.1.0/structural-paper.pdf), Theorem 6 and the preceding finite frame example.
- [Unified independent statement](https://github.com/TimurAutomation/domination-in-perforated-grids/blob/cabdbc328e46c900f06a00e36a57b3af6643fc3f/ChallengeAll.lean) (M11ConnectedFrame.main); [solution root](https://github.com/TimurAutomation/domination-in-perforated-grids/blob/cabdbc328e46c900f06a00e36a57b3af6643fc3f/SolutionAll.lean); [connected-family proof](https://github.com/TimurAutomation/domination-in-perforated-grids/blob/cabdbc328e46c900f06a00e36a57b3af6643fc3f/SolutionConnectedFrame.lean); [upper](https://github.com/TimurAutomation/domination-in-perforated-grids/blob/cabdbc328e46c900f06a00e36a57b3af6643fc3f/ConnectedFrameUpper.lean) and [lower](https://github.com/TimurAutomation/domination-in-perforated-grids/blob/cabdbc328e46c900f06a00e36a57b3af6643fc3f/ConnectedFrameLower.lean) assembly bounds.
- [Exact finite reader program](https://github.com/TimurAutomation/domination-in-perforated-grids/blob/cabdbc328e46c900f06a00e36a57b3af6643fc3f/publication/reader-replay.py), [RUP checker](https://github.com/TimurAutomation/domination-in-perforated-grids/blob/cabdbc328e46c900f06a00e36a57b3af6643fc3f/publication/reader-rup.py) and [certificate data](https://github.com/TimurAutomation/domination-in-perforated-grids/blob/cabdbc328e46c900f06a00e36a57b3af6643fc3f/publication/reader-rup-certificates.json).
- [Comparison configuration](https://github.com/TimurAutomation/domination-in-perforated-grids/blob/cabdbc328e46c900f06a00e36a57b3af6643fc3f/comparator.json), [verification supplement](https://github.com/TimurAutomation/domination-in-perforated-grids/blob/cabdbc328e46c900f06a00e36a57b3af6643fc3f/publication/VERIFICATION-SUPPLEMENT.md) and [unified checked proof exports](https://github.com/TimurAutomation/domination-in-perforated-grids/releases/download/v1.1.0/unified-proof-exports-v1.1.0-candidate.zip).

From the pinned research repository root, run python publication/reader-replay.py for the explicit witnesses and finite row-transfer checks. Run python publication/reader-rup.py --case 2 --manifest to verify the relaxed-interface CNF and refutation identity, then python publication/reader-rup.py --case 2 for the full solver-free refutation (without -O).

The unified Comparator accepted all 17 targets, including the connected-family statement; the same frozen solution export passed Con-Leche, Con-Ron and Lean4Lean. Permitted axioms: propext, Quot.sound, Classical.choice. The external mathematical claim remains a LemmaTrail proposal.

# Branch Point

None; this is a distinct extension of the known original carpet result.

# Gap

The minimum possible coarse width for an unbounded gap remains undetermined by this theorem. The finite interface certificate and its connection to the assembly argument are the main review points.

# Next Step

Review the finite relaxed-interface lemma and the port-counting lower bound against the pinned formal statement. Further work may investigate smaller widths after establishing the relevant literature status.
