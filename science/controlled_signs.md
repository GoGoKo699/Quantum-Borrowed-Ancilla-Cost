# Controlled sign gates and borrowed-width parity

Adding one control to [CCZ](model.md) changes the optimal deterministic approximation error from inverse width to inverse **square** width. With an even number of data qubits, the target satisfies the determinant relation on the four outermost charge sectors. A relation involving the next sector supplies an obstruction at a different scale.

## Model and result

Let $`r\geq3`$ be the data width, $`m\geq0`$ the number of arbitrary borrowed qubits, and $`N=r+m`$. The target is

```math
T_r=\big(I-2|1^r\rangle\langle1^r|\big)\otimes I_B .
```

Every native one- or two-qubit gate conserves excitation number on its support. Circuit length is unrestricted. The [half diamond error](model.md#target-and-return-condition) scores the complete data-and-borrowed register with any untouched reference. Any classical circuit choice is independent of the input.

| Data qubits $`r`$ | Deterministic error | Discarded-coin error |
|---|---:|---:|
| Odd, $`N\geq\max\{r,8\}`$ | $`\sin[\pi/(4(N-1))]`$ | Square of the deterministic value |
| Divisible by four, $`N\geq\max\{r,13\}`$ | $`\sin[\pi/(2N(N-2))]`$ | Square of the deterministic value |
| Two modulo four | $`\Theta(N^{-2})`$ | $`\Theta(N^{-4})`$ |

For four data qubits the second row holds for every $`N\geq4`$ except $`N=6`$. At that width the deterministic error is $`\sin(\pi/36)`$ and the optimal discarded-coin error is strictly less than its square. See the [six-qubit bounds](six_qubit_exception.md). In either exact row, retaining and scoring the circuit choice gives the deterministic value. At fixed target size, deterministic and discarded-coin **borrowed widths** scale as $`\epsilon^{-1}`$ and $`\epsilon^{-1/2}`$ for odd $`r`$, and as $`\epsilon^{-1/2}`$ and $`\epsilon^{-1/4}`$ for even $`r`$.

## Sector determinants and a fixed probe

Let $`\Pi_k`$ be the total-charge-$`k`$ projector with dimension $`D_k=\binom Nk`$. Use zero for out-of-range binomial coefficients. The negative multiplicity of the target in sector $`k`$ is $`b_k=\binom{N-r}{k-r}`$, since all $`r`$ data bits must be occupied.

A two-qubit gate with local charge determinant phases $`(x,y,z)`$ has embedded determinant phase vector $`A(x,y,z)^{\mathsf T}`$ modulo $`2\pi`$, with

```math
A_{kj}=\binom{N-2}{k-j},\qquad j=0,1,2 .
```

Multiplicativity puts every native circuit's phase vector in the same image. A single diagonal two-qubit gate supplies any chosen local phase triple. With those determinants matched, [sectorwise special-unitary synthesis](construction.md#1-exact-reachability-inside-the-charge-sectors) implements the determinant-one correction without further qubits.

For an integer vector $`c`$ with $`c^{\mathsf T}A=0`$ and $`c^{\mathsf T}b`$ odd, the character $`\prod_k(\det E_k)^{c_k}`$ equals $`-1`$ for every relative native circuit $`E=T_r^\dagger W`$. Set

```math
S_c=\sum_k |c_k|D_k,\qquad \tau_c=\frac{1}{S_c}\sum_k|c_k|\Pi_k .
```

Since $`D=A(1,2,1)^{\mathsf T}`$, rephase $`E`$ to make its expectation in $`\tau_c`$ real and nonnegative while keeping the character invariant. Form an auxiliary direct sum of $`|c_k|`$ copies of each rephased block, taking its adjoint when $`c_k\lt 0`$. The sum has determinant $`-1`$ and real trace $`S_c|\mathrm{Tr}(\tau_c E)|`$. The [trace lemma](randomized_optimum.md#2-a-determinant-constrained-trace-bound) gives

```math
|\mathrm{Tr}(\tau_c E)|\leq\cos(\pi/S_c).
```

A fixed purification of $`\tau_c`$ certifies error at least $`\sin(\pi/S_c)`$ for every circuit. With the coin discarded, the same target-output projector rejects with probability at least $`\sin^2(\pi/S_c)`$ against any mixture by linearity. With a scored record and the same independent distribution in the ideal output, classical blocks average the pure-state distances. Complementary charges on the purifying reference give a [globally invariant probe](randomized_optimum.md#8-a-charge-invariant-realization-of-the-lower-bound-probe).

### Outer sectors for odd targets

The [CCZ character](deterministic_bound.md#1-a-determinant-character-on-four-charge-sectors) has weights $`(-(N-2),1,-1,N-2)`$ on $`(0,1,N-1,N)`$. Its target exponent is $`-(N-r)+(N-2)=r-2`$ and its weighted dimension is $`S_c=4(N-1)`$. For odd $`r`$, its target value is $`-1`$. The target determinants on these sectors match the CCZ determinants since the difference at charge $`N-1`$ is the even integer $`r-3`$.

### A second-shell relation for even targets

The nonzero weights are supported on the following sectors.

```math
\begin{array}{c|ccccc}
k &0&1&2&N-1&N\\ \hline
c_k &\binom{N-2}{2}&-(N-3)&1&-1&N-3 .
\end{array}
```

Each of the three column sums $`\sum_k c_kA_{kj}`$ vanishes. The target exponent is $`-(N-r)+(N-3)=r-3`$, odd for even $`r`$, and the weighted dimension is $`S_c=2N(N-2)`$. Replacing the sign by $`e^{i\phi}`$ would give outer character phase $`e^{i(r-2)\phi}`$. The cancellation here uses $`\phi=\pi`$.

## Attaining circuits and exact norms

For chosen local determinant phases set

```math
e_k=\frac{\mathrm{wrap}\big(A_k(x,y,z)^{\mathsf T}-\pi b_k\big)}{D_k},
\qquad \mathrm{wrap}(s)\in[-\pi,\pi) .
```

Then $`W=T_r\exp(i\sum_k e_k\Pi_k)`$ has the chosen reachable determinants. If $`|e_k|\leq a\lt\pi/2`$, its deterministic error is at most $`\sin a`$ by the [spectral-arc formula](deterministic_bound.md#2-diamond-error-controls-the-spectral-arc). The inverse has opposite relative angles since $`T_r=T_r^\dagger`$ and the correction is sector scalar. Fair mixing with the inverse gives error at most $`\sin^2 a`$ by the [full-diamond symmetric mixture lemma](randomized_optimum.md#5-exact-diamond-error-of-a-symmetric-two-branch-mixture). If both endpoints are present, the endpoint test attains both bounds.

### Odd targets

Use the [CCZ construction's quadratic charge phase](construction.md#2-an-allowed-quadratic-phase) with $`a=\pi/[4(N-1)]`$. Its four outer residuals agree with those for CCZ. In the other sectors, $`|e_k|\leq\pi/\binom N2\leq a`$ for $`N\geq8`$ by wrapping. The original construction proves the smaller CCZ cases separately.

### Even targets

Choosing $`(x,y,z)=(0,0,\pi)`$ sets the four outer residuals to zero because $`r-2`$ is even. The others obey $`|e_k|\leq\pi/\binom N2`$, matching the order of the second-shell lower bound.

For $`r`$ divisible by four, choose

```math
a=\frac{\pi}{2N(N-2)},\qquad (x,y,z)=\big(a,-2(N-1)a,\pi+a\big).
```

The residuals are $`(a,-a,a,a,-a,a)`$ on $`(0,1,2,N-2,N-1,N)`$. For $`k=N-2`$ the integer term $`\pi[\binom{N-2}{2}-\binom{N-r}{2}]`$ is an odd multiple of $`\pi`$. The coefficient of $`a`$ matches that at $`k=2`$ by binomial symmetry. In sectors $`3\leq k\leq N-3`$ wrapping suffices when $`\binom N3\geq2N(N-2)`$, which holds for every $`N\geq13`$. For $`r=4`$, the [rational checks](../verification/README.md) bound every remaining central angle by $`a`$ at $`N=7,8,\ldots,12`$. At $`N=4,5`$ the outer assignments cover every sector. At $`N=6`$ the same construction gives $`|e_3|=11a/5`$ and a [different argument](six_qubit_exception.md) is required.

## Resource interpretation

These laws optimize borrowed qubit count with unrestricted circuit length. One initialized helper supplies a specified input state. A promise of fixed total charge on the acted-on register changes the task because the sector correction is then scalar. The full-channel converse admits cross-sector correlations with a reference and works with fixed total charge on register plus reference. The different width laws arise from the determinant phase within that full return contract.
