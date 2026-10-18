---
id: "RH-01"
level: 3
type: "note"
---

# 1 · Prerequisites roadmap — what maths you need, in order

<!-- explainer:start -->
> The 12 maths building blocks needed for RH, in order, with layman meaning and a 12-week plan.
<!-- explainer:end -->

You know differentiation and integration. RH lives in **complex analysis + analytic number theory**.
Below: 12 building blocks, each with (a) a layman meaning, (b) the formula to remember, (c) *where it is used in RH*.
Study them in this order; you do **not** need to master them before reading note 2 — read note 2 first for motivation, then come back.

```mermaid
flowchart TD
  A[1 Primes and factorisation] --> E[5 Dirichlet series]
  B[2 Infinite series and convergence] --> E
  C[3 Complex numbers + Euler formula] --> D[4 Complex functions]
  D --> F[6 Analytic continuation]
  E --> F
  G[7 Gamma function] --> H[8 Functional equation]
  F --> H
  H --> I[9 Zeros, critical strip]
  A --> J[10 Prime counting + asymptotics]
  J --> K[11 Explicit formula]
  I --> K
  K --> L[12 Random matrices / operators]
```

## 1 · Primes and unique factorisation
*Layman:* every whole number is built from primes, in exactly one way (60 = 2·2·3·5).
*Use:* the Euler product $\prod_p$ exists *because* of this uniqueness.
*Learn:* sieve of Eratosthenes; infinitely many primes (Euclid); $\pi(x)$ = number of primes ≤ x ($\pi(10)=4,\ \pi(100)=25$).

## 2 · Infinite series, convergence, comparison with an integral
*Layman:* adding infinitely many numbers can still give a finite answer — if terms shrink fast enough.
*Key facts:*
- $\sum 1/n$ diverges (harmonic). $\sum 1/n^2$ converges (= $\pi^2/6$). The **p-series** $\sum n^{-p}$ converges iff $p>1$. Proof idea: compare to $\int_1^\infty x^{-p}dx$ — this is the *only* place your integration skill is needed immediately.
- Absolute convergence: $\sum |a_n|<\infty$ ⇒ you may reorder terms.
*Use:* ζ(s) is first *defined* only where the series converges: $\operatorname{Re}s>1$.

## 3 · Complex numbers and Euler's formula
*Layman:* a complex number $z=a+bi$ is a point $(a,b)$ in the plane; multiplication = rotate + scale.
*Formula:* $e^{i\theta}=\cos\theta+i\sin\theta$. Hence $n^{-s}=e^{-s\ln n}$, and for $s=\sigma+it$:
$$ n^{-s}=n^{-\sigma}\,\big(\cos(t\ln n)-i\sin(t\ln n)\big). $$
So $|n^{-s}|=n^{-\sigma}$: **the real part σ controls size, the imaginary part t controls rotation.** This is the whole reason the line σ = ½ is special.
*Practice:* write $2^{-(1/2+3i)}$ in the form $a+bi$.

## 4 · Complex functions, differentiability, "analytic"
*Layman:* a function of a complex variable that has a complex derivative at every point is incredibly rigid — it is determined by its values on any small patch.
*Facts:* analytic ⇔ locally a power series. Zeros of a non-zero analytic function are isolated (never bunched in a continuum).
*Learn:* Cauchy–Riemann equations (idea only), contour integral, Cauchy's theorem, **residue** (what a pole "weighs").

## 5 · Dirichlet series
*Layman:* a "power series in $n^{-s}$": $\sum a_n n^{-s}$. Multiplying two such series multiplies the underlying *arithmetic* (convolution over divisors).
*Examples:* $\zeta(s)=\sum 1$, $\ 1/\zeta(s)=\sum\mu(n)n^{-s}$, $\ -\zeta'/\zeta(s)=\sum\Lambda(n)n^{-s}$ where Λ(n)=ln p if $n=p^k$, else 0.
*Use:* these three identities are how primes enter the zeta function.

## 6 · Analytic continuation
*Layman:* if a function is analytic, there is **at most one** way to keep extending it beyond where your formula works. Like finishing a jigsaw: the picture is already forced.
*Worked example (you can do it):* the geometric series $1+z+z^2+\dots=\frac1{1-z}$ only converges for $|z|<1$, but $\frac1{1-z}$ makes sense everywhere except $z=1$. That "everywhere" version *is* the continuation.
*Use:* ζ(s) is only a series for Re s>1. Everything about the zeros — including all of RH — is about the **continued** function. (This is why "1+2+3+…=−1/12" appears in popular videos: it is ζ(−1), a value of the *continuation*, not a sum.)

## 7 · The Gamma function Γ(s)
*Layman:* the factorial for non-integers. $\Gamma(n)=(n-1)!$.
*Formula (needs integration by parts):* $\Gamma(s)=\int_0^\infty x^{s-1}e^{-x}\,dx$, and $\Gamma(s+1)=s\,\Gamma(s)$.
*Use:* it is the "gear" in the functional equation and the origin of the trivial zeros.

## 8 · Symmetry & the functional equation
*Layman:* ζ at $s$ and at $1-s$ are tied together by a fixed recipe (Γ, π, sin). The picture of ζ is mirror-symmetric about Re s = ½.
*Formula:* $\pi^{-s/2}\Gamma(s/2)\zeta(s)=\pi^{-(1-s)/2}\Gamma(\tfrac{1-s}{2})\zeta(1-s)$.
*Technique used in the proof:* Poisson summation / theta function / Mellin transform (study later).

## 9 · Asymptotics: $\sim$, big-O, $\ln$, $\operatorname{li}(x)$
*Layman:* "$f\sim g$" means ratio → 1; "$f=O(g)$" means f is at most a constant times g.
*Formula:* $\operatorname{li}(x)=\int_2^x \frac{dt}{\ln t}$ (a plain integral you can compute).
*Use:* PNT says $\pi(x)\sim x/\ln x\sim \operatorname{li}(x)$. RH says $\pi(x)-\operatorname{li}(x)=O(\sqrt x\ln x)$.

## 10 · Möbius function and inclusion–exclusion
$\mu(n)=0$ if n has a square factor, else $(-1)^{\text{number of primes}}$. Use: $1/\zeta(s)=\sum\mu(n)n^{-s}$; the Mertens function $M(x)=\sum_{n\le x}\mu(n)$.

## 11 · Fourier ideas
*Layman:* any wiggly curve is a sum of waves. Riemann's explicit formula says: **the wiggles of the prime-counting staircase are a sum of waves, one wave per zeta zero** (frequency = imaginary part of the zero). See note 3, figure 5.
*Learn:* Fourier series; Fourier/Mellin transform (idea).

## 12 · Linear algebra: eigenvalues, Hermitian matrices; basic probability
*Layman:* a symmetric (Hermitian) matrix has **real** eigenvalues. Hilbert–Pólya: find a matrix/operator whose eigenvalues are the zero heights γ. Real eigenvalues ⇒ real γ ⇒ zeros are $\tfrac12+i\gamma$ ⇒ RH.
*Use:* note 5 (random matrices) and note 6.

---

## Suggested 12-week plan (≈6 h/week)

| Week | Topic | Resource idea (free) |
|---|---|---|
| 1 | Series, p-series, integral comparison | any calculus text; Khan Academy "Series" |
| 2 | Complex numbers, Euler's formula, $n^{-s}$ | Khan Academy complex numbers; 3Blue1Brown "Euler's formula" |
| 3 | Primes, Euler product, Dirichlet series | note 2 + exercises |
| 4 | Complex analyticity, Cauchy theorem (idea) | Needham, *Visual Complex Analysis* ch. 1–3 |
| 5 | Analytic continuation, Γ | Needham; note 2 |
| 6 | Functional equation, zeros, critical strip | Edwards, *Riemann's Zeta Function* ch. 1 |
| 7 | PNT, π(x), li(x), asymptotics | Zagier "Newman's short proof of the PNT" |
| 8 | Explicit formula, Fourier picture | Edwards ch. 1; note 3 |
| 9 | Equivalent forms (Mertens, Robin, Li) | note 4 |
| 10 | Evidence, random matrices | Conrey, *The Riemann Hypothesis* (Notices AMS 2003) |
| 11 | Approaches (Hilbert–Pólya, Connes, de Branges) | note 6 |
| 12 | Failed proofs, how to spot them | note 8; Brent, *Some instructive mathematical errors* |

## Self-check: you are "ready for the real papers" when you can

1. Prove $\sum n^{-s}$ converges for Re s>1 and diverges at s=1.
2. Derive $\zeta(s)=\prod_p(1-p^{-s})^{-1}$ from unique factorisation.
3. Show why $\zeta(s)(1-2^{1-s})=\eta(s)=\sum(-1)^{n-1}n^{-s}$ continues ζ to Re s>0.
4. Explain, without a formula, why zeros off the line σ=½ would create bigger prime-count errors than √x.
