# A positive operator without nontrivial closed invariant subspaces

This Lean 4 project formalizes the construction of a positive contraction $T$ on $L^2([0,1];\mathbb C)$ with Lebesgue measure and its usual lattice order. The operator has spectral radius zero, and every nonzero vector $f$ is cyclic. Thus the vectors $p(T)f$, as $p$ ranges over the complex polynomials, are dense in the space. Any closed invariant subspace containing $f$ must contain all these vectors and hence must be the whole space. The restriction of $T$ to real $L^2[0,1]$ has the same properties. [Complex theorem](PositiveInvariantSubspace.lean#L26) · [Real restriction](PositiveInvariantSubspace.lean#L54) · [Invariant subspace result](PositiveInvariantSubspace.lean#L92)

## Manuscript and reading seminar

We used GPT-6.2 Astra to develop the construction and its Lean formalization. We plan to post the manuscript, *A positive operator on $L^2[0,1]$ without nontrivial closed invariant subspaces*, on Hexagon. We will add the citation and link here when it is available.

We are organizing an online reading seminar to work through the proof together and present its steps. Anyone interested in attending or presenting is welcome. To get in touch, [open a GitHub issue](https://github.com/pedrotradacete/InvariantSubspacePositiveOperators/issues/new).

## Reading the proof

1. The finite-dimensional construction uses a polynomial to distinguish two copies of a nilpotent matrix. [Separating polynomial](PositiveInvariantSubspace/Finite.lean#L293) · [Inductive step](PositiveInvariantSubspace/Step.lean#L985)
2. The finite stages are realized by step functions on $[0,1]$. Their operators extend to $L^2$ and converge in norm to a positive quasinilpotent contraction. [Finite stages](PositiveInvariantSubspace/Levels.lean) · [Limit operator](PositiveInvariantSubspace/Limit.lean)
3. The cyclicity argument shows that the polynomial orbit of each nonzero vector is dense. [Proof of cyclicity](PositiveInvariantSubspace/Cyclicity.lean#L511)

## Checking the formalization

With the Lean toolchain manager installed, run the following commands from the repository root. The first downloads cached Mathlib build files. The last checks the axioms used by every declaration in the project. [Install elan](https://github.com/leanprover/elan#installation) · [Pinned Lean version](lean-toolchain)

```sh
lake exe cache get
lake build
lake env lean scripts/check_axioms.lean
```

## License

The Lean formalization is licensed under the [Apache License, Version 2.0](LICENSE).
