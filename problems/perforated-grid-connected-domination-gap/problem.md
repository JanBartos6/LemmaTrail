---
id: perforated-grid-connected-domination-gap
title: Ordinary and independent domination in connected framed perforated grids
status: proposed
area: graph-theory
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

# Problem and research scope

For a finite coarse mask H of integer lattice points, replace each point (a,b) with the eight vertices (3a+u,3b+v), where u,v belong to {0,1,2} and the pair (u,v) is not (1,1). Join vertices at Manhattan distance one. Let gamma(G) and i(G) be its domination and independent domination numbers.

Consider masks contained in a rectangle, containing its complete boundary, and connected by coarse Manhattan adjacency. Study the difference i(G)-gamma(G) at fixed coarse width. This is a research workspace for extensions of the original carpet problem, not an assertion that the already-proved width-11 theorem is open.

# Sources

- BICKLE-A291775: https://oeis.org/A291775 ; original finite carpet problem, already solved.
- PERFORATED-2026: Timur Bakhodirkhodzhaev, 2026, [Domination in perforated block grids](https://github.com/TimurAutomation/domination-in-perforated-grids/releases/download/v1.1.0/structural-paper.pdf); [unified statement](https://github.com/TimurAutomation/domination-in-perforated-grids/blob/cabdbc328e46c900f06a00e36a57b3af6643fc3f/ChallengeAll.lean); [finite certificate and reader program](https://github.com/TimurAutomation/domination-in-perforated-grids/blob/cabdbc328e46c900f06a00e36a57b3af6643fc3f/publication/reader-rup.py).

# Known results and continuation

The published width-11 unbounded-gap result is recorded in the accompanying proposed claim, with the exact Lean target M11ConnectedFrame.main, explicit finite witness and a portable certificate of the relaxed-interface lower bound. A narrower-width analysis is a possible continuation; its open/novel status has not been established. Ordinary Manhattan adjacency is used here, not king adjacency.

# Initial route

Review the exact connected-frame theorem and its graph interpretation, then examine width constraints independently of the original solved carpet formula.
