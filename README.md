# Quantum Borrowed Ancilla Cost

**How much unknown, reusable quantum workspace can replace one initialized helper qubit under excitation-conserving elementary gates, and how does that cost depend on the target?**

Start with CCZ on three data qubits. The controlled sign extension allows any fixed number of data qubits to control the phase. Every elementary gate acts on at most two qubits and conserves their total excitation number. There are $`m`$ borrowed qubits in arbitrary unknown states. The target acts as the identity on those qubits, including their correlations with the data and any untouched reference.

The error is half the diamond distance on the complete data-plus-borrowed register. For CCZ and every integer $`m\geq0`$, the exact optima are

```math
\boxed{\displaystyle
\delta_{\mathrm{det}}^*(m)
=\sin\!\left(\frac{\pi}{4(m+2)}\right),
\qquad
\delta_{\mathrm{rand}}^*(m)
=\sin^2\!\left(\frac{\pi}{4(m+2)}\right).}
```

Both are attained by finite circuits. The randomized optimum allows every input-independent classical mixture of permitted circuits, with the choice record discarded. An equal mixture of one attaining circuit and its inverse suffices.

| Auxiliary resource | Precision consequence |
|---|---|
| One initialized charge-eigenstate helper | Exact CCZ is possible by [established synthesis](references/RELATED_WORK.md#bai2024). |
| Arbitrary borrowed qubits, deterministic circuit | Required number grows as $`\Theta(\epsilon^{-1})`$. |
| Arbitrary borrowed qubits, averaged randomized channel | Required number grows as $`\Theta(\epsilon^{-1/2})`$. |
| Borrowed qubits with the classical choice record retained and scored | The optimum is the deterministic value. |

No finite borrowed register attains zero error. At positive error, the identity return of borrowed information is approximated jointly with the data operation. The result permits arbitrarily long circuits and does not assert efficient compilation.

## How the law changes with the target

Adding one control to CCZ changes the borrowed-width exponent. At fixed target size, the optimal full-channel errors decay as follows.

| Number of data qubits | One circuit | Discarded circuit choice |
|---|---:|---:|
| Odd | Inverse width | Inverse width squared |
| Even | Inverse width squared | Inverse width to the fourth power |

For a four-data sign gate and $`N`$ total qubits, the exact errors are $`\sin[\pi/(2N(N-2))]`$ and its square, except when $`N=6`$. At that width the deterministic optimum is $`\sin(\pi/36)`$. A four-circuit mixture has error about 0.006512, strictly below the square of that optimum, and all mixtures have error at least about 0.004278. [Parity law](science/controlled_signs.md) · [Six-qubit proof](science/six_qubit_exception.md)

## Why the bound holds

Excitation conservation decomposes the register into charge sectors. A specific combination of their determinants equals one for every allowed local circuit and minus one for CCZ tensored with the borrowed identity. Its phase constraint gives the coherent error lower bound.

An allowed quadratic function of total charge, together with established determinant-one synthesis within sectors, attains that bound. A fixed reference-assisted input witnesses the corresponding squared error for every random mixture. This common witness supplies the all-mixture converse; cancellation of coherent errors by randomization is itself [established prior work](references/RELATED_WORK.md#campbell2017).

## Read the science

Start with the [scientific overview](science/README.md) or go directly to the [model and exact theorem](science/model.md).

| Question | Authoritative page |
|---|---|
| What is borrowed, what is allowed, and how is error scored? | [Model and precision law](science/model.md) |
| Why must every coherent circuit have nonzero error? | [Determinant obstruction](science/deterministic_bound.md) |
| How is the optimal error attained? | [Matching construction](science/construction.md) |
| Why can no random mixture improve the squared law? | [Randomized optimum](science/randomized_optimum.md) |
| What happens when the coin record is retained? | [Recorded-coin proposition](science/randomized_optimum.md#7-the-optimum-when-the-coin-record-is-scored) |
| What are the actual qubit counts and simplest circuit? | [Finite examples](science/examples.md) |
| How do initialization, unknown memory, and charge promises differ? | [Resource interpretation](science/interpretation.md) |
| Why do target parity and the six-qubit width change the answer? | [Controlled signs](science/controlled_signs.md) and [six-qubit exception](science/six_qubit_exception.md) |
| Which ingredients are inherited? | [Related work](references/RELATED_WORK.md) and [bibliography](references/references.bib) |
| What do the computations verify? | [Verification](verification/README.md) |

At one-percent error, CCZ needs 77 borrowed qubits with one circuit or six with a discarded circuit choice. The four-data sign gate needs ten or two, respectively, in the same native-gate model.

## Learn the project

The single educational anchor is **John Watrous, *The Theory of Quantum Information* (2018)**. The [Watrous bridge](learning/WATROUS_BRIDGE.md) points to the relevant sections of the author's available manuscript, translates its notation, and connects channel discrimination to the conserving-gate problem. A complete three-qubit example shows how discarding a classical choice record changes the error.

The [30-milestone map](learning/MILESTONES.md) has **12 background/preliminaries milestones** and **18 narrative/innovation milestones**. It follows the argument from registers, charge sectors, and borrowed information through the determinant obstruction, attaining construction, common-probe converse, and exact randomized law. Each milestone gives an understanding target, earlier dependencies, conceptual connections, and scientific sources.

Start with the [learning route](learning/README.md), use the bridge alongside the map, or follow the direct scientific route above. The [LLM reading guide](llms.txt) maps questions to the authoritative pages.

## Reproduce the finite checks

With Python 3.11 or later, run from the repository root:

```bash
python -m pip install -r verification/requirements.txt
python verification/run_all.py
```

The checks use exact rational arithmetic for the sector phases, full matrices for finite conserving circuits, and numerical error matrices for the randomized construction. The [recorded outputs](verification/results.json) and [verification scope](verification/README.md) distinguish these finite checks from the analytical universal proofs.

## Scope

All qubits carry the same charge representation, every elementary gate conserves charge exactly, and no additional initialized quantum workspace, measurements, or resets are supplied. The averaged randomized result discards its independent classical choice record.

The full-channel input domain is essential. If the acted-on register is promised to occupy one fixed charge sector, the residual phase is global and the constructed channel is exact on that sector. The full-channel lower bound nevertheless has a [globally charge-invariant witness](science/randomized_optimum.md#8-a-charge-invariant-realization-of-the-lower-bound-probe), using an untouched reference with complementary charge.

The exact CCZ and controlled sign formulas optimize borrowed-qubit width. They leave circuit length and control time unrestricted.

## Purpose and contact

This repository serves as a record of the work and a guide for the author’s self-directed learning. For discussion or potential collaboration, please contact Ruge Lin at [gogoko699@gmail.com](mailto:gogoko699@gmail.com).

## License

See [LICENSE](LICENSE).
