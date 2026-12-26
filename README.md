# Two-sided barriers and strict comparison for stationary Gaussian fields

**Zhouding Liu** · Research preprint · 7 pages

[Read the paper](Gaussian_Barriers.pdf) · [LaTeX source](Gaussian_Barriers.tex) · [Original conjectures in Remarks 4 and 8](https://u.cs.biu.ac.il/~feldhen/Papers/FFM.pdf#page=3)

## The questions

What is the exponential cost per unit time of keeping a stationary Gaussian process in an asymmetric interval? When does adding independent Gaussian noise strictly increase this cost? [Feldheim, Feldheim and Mukherjee](https://doi.org/10.1002/cpa.22255) posed these questions in their work on persistence and ball exponents.

## Results

**Theorem 1.1** establishes existence for two finite barriers under the spectral hypothesis of Remark 8. It gives the following formula for the rate in a cube, in continuous or discrete time and in any dimension.

$$
\theta_\rho(I)=\inf_{x\in\operatorname{int} I}
\left\{\frac{x^2}{2(2\pi)^d D}+\Phi_f(I-x)\right\}.
$$

Here $D$ is the density of the full spectral measure at zero, defined by the rescaling condition in Section 1, and $f$ is the density of its absolutely continuous part. The term $\Phi_f$ is the limit of rates after removing a shrinking neighborhood of frequency zero. In dimension one the condition on $D$ is simply existence of the symmetric derivative. The formula applies for $0<D\le\infty$ and also for $D=0$ if the interval contains zero in its interior. Continuous fields are assumed to have continuous paths.

**Theorem 1.2** answers the equality question of Remark 4.

- For a centered interval, the rate stays unchanged exactly when the added spectrum is singular. This requires no condition at frequency zero.
- For a half-line, the same criterion holds when the original density at zero is positive and finite and the added density at zero is zero.
- At infinite density, every half-line rate is zero. Adding a nonzero smooth spectral band away from the origin to a random constant gives a counterexample to the unrestricted half-line assertion.

Corollary 5.3 gives a formula for adding singular noise of positive finite density at zero. The main tools are conditional relative entropy, averaging over translations of cubes, and finite range approximation.

This is an AI-assisted, unrefereed proof. Independent checks of Sections 3–5, particularly the treatment of spectral approximations and the entropy estimate, are welcome.

Build with `latexmk -pdf Gaussian_Barriers.tex` using TeX Live.

**Keywords** — stationary Gaussian fields, Gaussian persistence, asymmetric barriers, small deviations, ball exponents, spectral measure, relative entropy.
