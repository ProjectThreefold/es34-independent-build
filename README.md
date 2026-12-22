# Independent build: Trybushnyi's Lean proof of the exponent 3/4 (Erdős–Straus)

This repository contains no third-party code. Its workflow (`.github/workflows/build.yml`) reproduces, on a fresh
GitHub-hosted runner, the author's own checks of

> D. Trybushnyi, *Lean 4 formalization: the exponent 3/4 for the exceptional sets of the equations
> K/n = 1/x + 1/y + 1/z*, version 3, Zenodo, [doi:10.5281/zenodo.24976623](https://doi.org/10.5281/zenodo.24976623)
> (8 Dec 2026), which formalizes arXiv:2611.14167v2.

The workflow:

1. downloads `erdos-straus-34-lean-v3.zip` from the Zenodo record and checks its SHA-256 against the value printed in
   the paper and on the record (`ec3256cece86cc96043a8475be24cc712e0617750377d78c4db3d50ee1df38ef`);
2. prints `ImprovedStatementAudit.lean`, the file that restates the headline results from Mathlib definitions only;
3. runs the author's `compile.sh --lean4checker`: installs Lean 4.22.0, fetches Mathlib v4.22.0, builds every module,
   scans the sources for `sorry`, `admit`, `native_decide`, `axiom`, `implemented_by`, `unsafe` and `extern`, checks the
   axioms of every declaration, and replays every module in Lean's kernel with lean4checker.

## Result

[Run #1](https://github.com/ProjectThreefold/es34-independent-build/actions/runs/51194613346), 22 Dec 2026, Ubuntu
26.04 runner: the SHA-256 matched, and `compile.sh` ended with

```
  ok  build: 105 modules
  ok  source scan: clean
  ok  statement audit: 11 headline statements, axioms within {propext, Classical.choice, Quot.sound}
  ok  axiom audit: 2537 declarations in 105 modules
  ok  lean4checker: 105 modules replayed

ALL CHECKS PASSED in 28m21s  (Lean (version 4.22.0, x86_64-unknown-linux-gnu, commit ba2cbbf09d4978f416e0ebd1fceeebc2c4138c05, Release), Linux x86_64)
```

The counts match the author's recorded run. The optional `--fresh` replay of the whole environment (Mathlib
included) was not run here.

## Statement audit

We read `ImprovedStatementAudit.lean` (printed in the run log) against the paper and found no mismatch.

- `MyEK K N` is `#{2 ≤ n ≤ N : no positive integers x, y, z with K/n = 1/x + 1/y + 1/z in ℚ}`, written with
  Mathlib definitions only and identified with the development's count by `rfl`. This is the paper's `E_K(N)`;
  as in the paper, `x, y, z` need not be distinct.
- `main_bound` is Theorem 1.1 with `c = 1/220`, `B = 2^72`, `N₀ = 2^(2^77)`: for `N ≥ N₀` and
  `4 ≤ K ≤ (log N)³/B`, `E_K(N) ≤ N exp(−c ((log N)³/K)^(1/4))`, with the natural logarithm. The threshold is
  written `2^77 ≤ ⌊log₂ N⌋`, which is equivalent.
- `main_bound_ES_59`, `main_bound_ES_68`, `main_bound_ES_77` give, for Erdős–Straus (`K = 4`),
  `E_4(N) ≤ N exp(−(log N)^(3/4)/C)` with `C = 7024, 1477, 311` for `N ≥ 2^(2^59), 2^(2^68), 2^(2^77)`.
- `main_bound_M`, `main_bound_gen`, `main_bound_59`, `main_bound_39` and `main_bound_ES` are Theorem E.1,
  Remark E.8 and Corollary E.2.
- `barrier_bound` is Proposition 9.1: in a model with independent events for the Type II classes, square-sieve
  weights cannot pass the exponent 3/4.

The thresholds are astronomically large (`N ≥ 2^(2^39)` at best), as is usual for fully explicit versions of such
bounds.

## What this establishes

This is an independent reproduction of the author's machine checks plus a reading of the formal statements. It is
not a review of the paper's exposition. Trust in the result rests on Lean's kernel, Mathlib's definitions, and the
formal statements matching the paper.

Run by Leon DeNardo (Project Threefold), with an AI assistant (Claude).
