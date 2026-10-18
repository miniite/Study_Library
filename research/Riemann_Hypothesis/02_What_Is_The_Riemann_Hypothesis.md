---
id: "RH-02"
level: 3
type: "note"
---

# 2 · What exactly is the Riemann Hypothesis?

<!-- explainer:start -->
> Zeta function, Euler product, continuation, functional equation, trivial/non-trivial zeros, the precise statement.
<!-- explainer:end -->

## 2.1 The zeta function as a plain sum

For a real number $s>1$:
$$\zeta(s)=1+\frac1{2^s}+\frac1{3^s}+\frac1{4^s}+\cdots=\sum_{n=1}^\infty\frac1{n^s}.$$
Examples: $\zeta(2)=\pi^2/6\approx1.645$ (Euler, 1734, "Basel problem"), $\zeta(4)=\pi^4/90$, $\zeta(3)\approx1.2020569$ (Apéry's constant).
At $s=1$ the sum is the harmonic series: it diverges — ζ has a **pole** at $s=1$.

For complex $s=\sigma+it$, the same series converges for $\sigma>1$ because $|n^{-s}|=n^{-\sigma}$ (note 1, §3).

## 2.2 The Euler product: why primes are hiding in ζ

Euler (1737): 
$$\sum_{n\ge1}\frac1{n^s}=\prod_{p\ \text{prime}}\frac1{1-p^{-s}}.$$
**Why (the 4-line proof).** Expand each factor as a geometric series: $\frac1{1-p^{-s}}=1+p^{-s}+p^{-2s}+\cdots$.
Multiply them all out. Each term is $\frac1{(2^a3^b5^c\cdots)^s}$. By unique factorisation, every integer $n$ appears **exactly once**. So the product equals $\sum n^{-s}$. ∎

![Euler product](<img/09_euler_product.png>)

*Reading the picture:* the blue dots add integers, the orange squares multiply primes; both walk to $\pi^2/6$. The product uses **only** primes — that is the bridge.

Consequences: no factor is ever 0 for σ>1, so **ζ(s) ≠ 0 for Re s>1**. Taking logs and differentiating:
$$-\frac{\zeta'(s)}{\zeta(s)}=\sum_{n\ge1}\frac{\Lambda(n)}{n^s},\qquad \Lambda(n)=\begin{cases}\ln p& n=p^k\\0&\text{otherwise}\end{cases}$$
This formula is the engine of note 3.

## 2.3 Extending ζ to the whole plane (analytic continuation)

The sum only works for σ>1, but ζ "wants" to exist everywhere. Three standard steps:

**Step A — alternate the signs (works for σ>0).** Define $\eta(s)=1-\frac1{2^s}+\frac1{3^s}-\cdots$. This converges for σ>0 (alternating series). Splitting even/odd terms:
$$\eta(s)=\zeta(s)-2\cdot\frac{1}{2^s}\zeta(s)=(1-2^{1-s})\zeta(s)\ \Rightarrow\ \zeta(s)=\frac{\eta(s)}{1-2^{1-s}}\quad(\sigma>0,\ s\neq1).$$
This already gives ζ inside the critical strip $0<\sigma<1$. (Check: at $s=1$ the denominator is 0 and $\eta(1)=\ln2\ne0$ → pole. ✓)

**Step B — the functional equation (reaches σ ≤ 0).** Riemann proved:
$$\boxed{\ \pi^{-s/2}\,\Gamma\!\left(\tfrac s2\right)\zeta(s)=\pi^{-(1-s)/2}\,\Gamma\!\left(\tfrac{1-s}2\right)\zeta(1-s)\ }$$
Equivalent "sine" form: $\zeta(s)=2^s\pi^{s-1}\sin(\tfrac{\pi s}2)\Gamma(1-s)\zeta(1-s)$.
The left side at $s$ equals the same expression at $1-s$: a mirror in the line $\sigma=\tfrac12$.

**Step C — the proof idea (for the curious).** Use the theta function $\theta(x)=\sum_{n\in\mathbb Z}e^{-\pi n^2x}$, which satisfies $\theta(1/x)=\sqrt x\,\theta(x)$ (Poisson summation). Mellin-transform it: $\int_0^\infty (\theta(x)-1)x^{s/2-1}dx=2\pi^{-s/2}\Gamma(s/2)\zeta(s)$ for σ>1; split the integral at $x=1$, apply the symmetry, and the right side visibly is unchanged under $s\to1-s$.

**Result.** ζ is defined on all of $\mathbb C$ except the single pole $s=1$ (residue 1). Special values of the *continuation*:
$\zeta(0)=-\tfrac12,\ \zeta(-1)=-\tfrac1{12},\ \zeta(-2)=0,\ \zeta(-3)=\tfrac1{120},\ \zeta(\tfrac12)\approx-1.46035$.
(These are not "sums of divergent series"; they are values of the unique analytic extension.)

## 2.4 Zeros: trivial and non-trivial

**Trivial zeros.** In the sine form, $\sin(\pi s/2)=0$ at $s=-2,-4,-6,\dots$, giving zeros there (the Γ(1−s) factor is finite for these). Boring, fully understood.

**Non-trivial zeros.** All others. They satisfy:
1. $0<\sigma<1$ — the **critical strip**. (No zeros for σ>1 by the Euler product; none for σ<0 other than trivial ones by the functional equation; none **on** σ=1 — Hadamard & de la Vallée Poussin 1896, which is exactly what proves the Prime Number Theorem.)
2. They are symmetric: if $\rho$ is a zero then so are $\bar\rho$ (ζ real on the real axis) and $1-\rho$ (functional equation). So zeros come in groups of four $\{\rho,\bar\rho,1-\rho,1-\bar\rho\}$ or in pairs on the line.

![symmetry](<img/12_symmetry.png>)

3. There are infinitely many. The number with $0<\operatorname{Im}\rho\le T$ is
$$N(T)=\frac T{2\pi}\ln\frac T{2\pi e}+\frac78+S(T)+O(1/T),\quad S(T)\text{ tiny (average zero)}.$$
So zeros get denser: about $\frac{\ln T}{2\pi}$ per unit height.

The first few (imaginary parts, to 4 decimals): **14.1347, 21.0220, 25.0109, 30.4249, 32.9351, 37.5862, 40.9187, 43.3271, 48.0052, 49.7738**. All have real part exactly ½.

## 2.5 The statement

> **Riemann Hypothesis.** Every non-trivial zero $\rho$ of $\zeta(s)$ has real part exactly $\tfrac12$:
> $\ \zeta(\rho)=0,\ 0<\operatorname{Re}\rho<1\ \Longrightarrow\ \operatorname{Re}\rho=\tfrac12.$

Riemann's own words (1859, translated): *"it is very probable that all roots are real [in the ξ normalisation]. Certainly one would wish for a stricter proof; I have meanwhile temporarily put aside the search for this after some fleeting futile attempts, as it appears unnecessary for the next objective of my investigation."*

### The ξ-form (why "real")
Define $\xi(s)=\tfrac12s(s-1)\pi^{-s/2}\Gamma(\tfrac s2)\zeta(s)$. It is **entire** (no poles), satisfies $\xi(s)=\xi(1-s)$, and its zeros are exactly the non-trivial zeros of ζ. Writing $s=\tfrac12+iz$ turns it into a function $\Xi(z)$ real for real $z$. Then:

**RH ⇔ every zero $z$ of $\Xi(z)$ is a real number.**

## 2.6 Seeing it

**ζ on the critical line.** Along $s=\tfrac12+it$ the function is complex-valued, but multiplying by the right phase gives the real **Hardy Z-function** $Z(t)$. Each sign change of $Z$ is a zero on the line (Hardy 1914: infinitely many such sign changes).

![zeta on the critical line](<img/02_zeta_on_critical_line.png>)

**The path in the complex plane.** As $t$ increases, $\zeta(\tfrac12+it)$ traces a curve that loops around the origin; every time it passes *exactly through* 0 is a zero. Off the line, curves typically miss the origin — RH says they never pass through it either.

![spiral](<img/03_zeta_spiral.png>)

**A colour map.** Hue = direction of $\zeta(s)$, brightness grows with size. A zero is where all colours meet.

![domain colouring](<img/06_domain_coloring.png>)

## 2.7 Why people care: the 30-second version
Zeros ↔ primes (note 3). A zero at $\tfrac12+i\gamma$ contributes a wave of size $x^{1/2}$ to the prime count. A hypothetical zero at $\beta+i\gamma$ with $\beta>\tfrac12$ would contribute $x^\beta$, a *bigger* error — primes would be provably lumpier. RH = primes are as evenly spread as they can be.

**Next:** [3 · Primes and zeros](<03_Primes_and_Zeros.md>)
