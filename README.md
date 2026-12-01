# Mathar's path recurrences and alternative proofs of Prodinger's enumeration

**Authors:** Haobo Ma, Wenlin Zhang

Using Prodinger's enumeration (arXiv:1912.06930v3, 2020, Theorem 1 and Section 3), we give alternative counting proofs and prove Mathar's eight-term recurrence for floor -2 paths (OEIS A379464, revision 20, second Formula, 29 January 2025, n >= 7) and his six-term recurrence for floor -1 (A379463, revision 16, second Formula, same date, n >= 5). An explicit differential-operator certificate transports the known Raney counts to the exact recurrences. We include every fixed lower floor by a finite polynomial correction, prove the recorded asymptotics, and correct the indexing and tree wording in A127902 and companion formulas in A069271.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.24486647](https://doi.org/10.5281/zenodo.24486647)
- Concept DOI: [https://doi.org/10.5281/zenodo.24486646](https://doi.org/10.5281/zenodo.24486646)
- License: CC-BY-4.0
- Version: 3
- Mathesis record: [mathar379464-bounded-path-recurrences](https://mathesis-omega-research.apps.chrono-ai.fun/papers/mathar379464-bounded-path-recurrences?version=3)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Mathar's path recurrences and alternative proofs of Prodinger's enumeration. Mathesis, version 3. https://doi.org/10.5281/zenodo.24486647

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/03150b25ffad5ced1bebdca2efc8c05b484c1eca/D5/S1/Recurrence/MatharA379464/Result.lean) | No public receipt |
| Lemma (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/03150b25ffad5ced1bebdca2efc8c05b484c1eca/D5/S1/Recurrence/MatharA379464/Result.lean) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/03150b25ffad5ced1bebdca2efc8c05b484c1eca/D5/S1/Recurrence/MatharA379464/Result.lean) | No public receipt |
| Corollary (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/03150b25ffad5ced1bebdca2efc8c05b484c1eca/D5/S1/Recurrence/MatharA379464/Result.lean) | No public receipt |
| Corollary (s5) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/03150b25ffad5ced1bebdca2efc8c05b484c1eca/D5/S1/Recurrence/MatharA379464/Result.lean) | No public receipt |
| Corollary (s6) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/03150b25ffad5ced1bebdca2efc8c05b484c1eca/D5/S1/Recurrence/MatharA379464/Result.lean) | No public receipt |
| Corollary (s7) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/03150b25ffad5ced1bebdca2efc8c05b484c1eca/D5/S1/Recurrence/MatharA379464/Result.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
