# The six-qubit exception for the four-data sign gate

With four data qubits and two arbitrary borrowed qubits, the exact deterministic half diamond error is $`\sin(\pi/36)`$. For an independent choice of circuit with its record discarded, the optimum obeys

```math
\sin^2(\pi/48)\ \leq\ \delta_{\mathrm{disc}}
\ \leq\ (1-\lambda)\sin^2(\pi/36)
\ \lt\ \sin^2(\pi/36).
```

The upper bound uses four allowed circuits with probabilities given below. The exact discarded-coin optimum at this width remains open.

## Exact deterministic error

Work in units of $`\pi`$. A relative unitary with half diamond error smaller than $`\sin(\pi/36)`$ has, after global rephasing, every eigenangle strictly between $`-1/36`$ and $`1/36`$. Define $`e_k`$ to be the average of these eigenangles in charge sector $`k`$. In particular, $`u=e_0`$, $`v=e_1`$ and $`w=e_6`$ lie in the same interval. The [native determinant image](controlled_signs.md#sector-determinants-and-a-fixed-probe) allows local determinant angle lifts $`(x,y,z)=(u,6v-4u,1+w)`$ modulo 2. Three of the remaining relative determinants obey the following congruences, with integer lifts $`\ell_k`$.

```math
\begin{aligned}
6e_5&=2-4u+6v+4w-2\ell_5,\\
20e_3&=4-20u+36v+4w-2\ell_3,\\
15e_2&=1-10u+24v+w-2\ell_2 .
\end{aligned}
```

The first line gives $`|2-2\ell_5|\lt20/36`$, so $`\ell_5=1`$. Eliminating $`u`$ from the second line using the first gives

```math
|4-2\ell_3|=|20e_3-30e_5-6v+16w|\lt72/36=2,
```

so $`\ell_3=2`$. The second and third lines now imply

```math
|1-2\ell_2|=|15e_2-10e_3-6v+w|\lt32/36\lt1 .
```

The left side is an odd integer in absolute value. This contradiction applies to every native circuit.

For attainment, the local determinant angles $`(1/36,-10/36,37/36)`$ in units of $`\pi`$ give the sector-scalar corrections

```math
(e_0,\ldots,e_6)
=\big(1/36,-1/36,1/180,1/36,1/180,-1/36,1/36\big)
```

in the same units. Determinant matching and independent special-unitary control give a circuit. Its extreme angles are balanced by an equal two-sector test input, giving error $`\sin(\pi/36)`$.

## A four-circuit improvement after discarding the coin

Return to radians and set $`a=\pi/36`$, $`t=\pi/180`$ and $`b=\pi/15`$. The deterministic attaining circuit and its inverse have opposite relative phase vectors. Group the sectors $`\{0,3,6\}`$, $`\{1,5\}`$ and $`\{2,4\}`$ in order. One phase vector is now $`(a,-a,t)`$. A second available inverse pair comes from local determinant angles $`(0,0,\pi)`$. Its relative phases on the same groups are $`(0,0,-b)`$ and its negative. Choose the first and second pair with probabilities $`1-\lambda`$ and $`\lambda`$, then choose either circuit within that pair fairly.

For a mixture of opposite phase pairs indexed by $`j`$, with probabilities $`\lambda_j`$ and one phase vector $`\theta_j`$ per pair, the exact half diamond distance from the identity is

```math
\max_p\left(1-\sum_j\lambda_j\left|\sum_i p_i e^{i\theta_{ji}}\right|^2\right),
```

where $`p`$ ranges over eigenbasis probabilities. This follows by extending the [single-pair argument](randomized_optimum.md#5-exact-diamond-error-of-a-symmetric-two-branch-mixture). For any pure input with reference the output difference is isometric to $`D_p A D_p`$ with $`D_p=\mathrm{diag}(\sqrt p)`$ and

```math
A_{ii'}=1-\sum_j\lambda_j\cos(\theta_{ji}-\theta_{ji'}) .
```

The matrix is entrywise nonnegative. It is a rank-one matrix minus a positive semidefinite matrix and has zero trace. The same is true of $`D_p A D_p`$ apart from a possibly vanishing rank-one term, so its half trace norm equals its largest eigenvalue. A nonnegative maximizing vector and Cauchy–Schwarz bound the Rayleigh quotient by the displayed maximum over distributions for every reference. Conversely, for any chosen $`p`$, the Rayleigh quotient of the unit vector $`\sqrt p`$ in $`D_p A D_p`$ realizes the displayed objective at $`p`$. This proves equality in full diamond error.

Let $`q`$ be total input probability on the third group and set $`C=\cos a`$, $`D=\cos t-\cos a`$ and $`H=1-\cos b`$. The weighted squared overlap is at least

```math
(1-\lambda)(C+qD)^2+\lambda\big(1-2q(1-q)H\big).
```

For the first pair this keeps the real part of the overlap. For the second pair it is exact. With

```math
\lambda=\frac{CD}{CD+H},
```

the lower envelope is convex in $`q`$ and has derivative zero at $`q=0`$. Its minimum occurs there. Equal probability on the first two groups realizes the bound, so this four-circuit mixture has error exactly $`(1-\lambda)\sin^2 a`$, with $`\lambda`$ about 0.143. The [second-shell witness](controlled_signs.md#a-second-shell-relation-for-even-targets) supplies the universal lower bound $`\sin^2(\pi/48)`$. At this width the square of the best deterministic error is strictly above the optimum after a discarded coin.
