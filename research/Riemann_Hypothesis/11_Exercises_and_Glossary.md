---
id: "RH-11"
level: 3
type: "note"
---

# 11 · Exercises with answers, and glossary

<!-- explainer:start -->
> Ten exercises with answers and a glossary.
<!-- explainer:end -->

## Exercises (do on paper first)

**E1.** Show $\sum_{n\ge1}n^{-p}$ converges for $p>1$ by comparison with $\int_1^\infty x^{-p}dx$.
*Answer:* $\sum_{n\ge2}n^{-p}\le\int_1^\infty x^{-p}dx=\frac1{p-1}$, so partial sums are bounded and increasing ⇒ converge.

**E2.** Compute $|2^{-s}|$ for $s=\tfrac12+14.1347i$. 
*Answer:* $2^{-1/2}=0.7071$ (the imaginary part only rotates).

**E3.** Using $\eta(s)=(1-2^{1-s})\zeta(s)$ and $\eta(1)=\ln2$, find the residue of ζ at $s=1$.
*Answer:* near $s=1$: $1-2^{1-s}\approx(s-1)\ln2$, so $\zeta(s)\approx\frac{\ln2}{(s-1)\ln2}=\frac1{s-1}$; residue 1.

**E4.** Expand the Euler factor $1/(1-3^{-s})$ and say which integers' terms it contributes.
*Answer:* $1+3^{-s}+3^{-2s}+\dots$ — the powers of 3.

**E5.** Compute $\mu(n)$ and $M(x)$ for $n=1..12$.
*Answer:* μ = 1, −1, −1, 0, −1, 1, −1, 0, 0, 1, −1, 0 → M(12) = −2.

**E6.** Check Robin's inequality for $n=12$ ($e^\gamma=1.78107$).
*Answer:* σ(12)=28; $12\cdot\ln\ln12\cdot1.78107=12\times0.9102\times1.78107=19.45$ — 28 > 19.45, so inequality fails at 12; fine since it is claimed only for $n>5040$. Check $n=5041$ (=71²): σ=1+71+5041=5113; RHS = 5041·ln(ln 5041)·1.78107 ≈ 19,241 > 5113 ✓.

**E7.** If a zero were at $\rho=0.8+20i$, name the other three zeros forced by symmetry.
*Answer:* $0.8-20i$, $0.2+20i$, $0.2-20i$.

**E8.** In the explicit formula, why does a zero at height γ produce a wave of frequency γ in $\ln x$?
*Answer:* $x^{i\gamma}=e^{i\gamma\ln x}=\cos(\gamma\ln x)+i\sin(\gamma\ln x)$.

**E9.** Using $N(T)\approx\frac T{2\pi}\ln\frac T{2\pi e}$, estimate the number of zeros below $T=100$ (true value: 29).
*Answer:* $\frac{100}{6.283}\ln\frac{100}{17.08}=15.92\times1.7673=28.1$; add 7/8 ⇒ 29.0 ✓.

**E10.** (Thought) Why can't "billions of zeros checked" prove RH, but one zero off the line would disprove it?
*Answer:* One statement ∀ρ; counter-example is enough to refute, but finitely many checks cannot cover infinitely many.

## Glossary

| Term | Plain meaning |
|---|---|
| Analytic continuation | The unique extension of a complex-differentiable function to a bigger domain. |
| Critical line | The vertical line Re s = ½. |
| Critical strip | The band 0 < Re s < 1. |
| Davenport–Heilbronn function | A function with a zeta-like functional equation but no Euler product; has zeros off the line. |
| Dirichlet series | $\sum a_n n^{-s}$. |
| Euler product | $\prod_p(1-p^{-s})^{-1}$. |
| Explicit formula | Exact formula linking primes to zeros. |
| Functional equation | Symmetry relating ζ(s) and ζ(1−s). |
| GUE | Gaussian Unitary Ensemble: random Hermitian matrices. |
| li(x) | $\int_2^x dt/\ln t$. |
| Mertens function | $M(x)=\sum_{n\le x}\mu(n)$. |
| Mollifier | A smoothing multiplier used to prove zeros-on-the-line results. |
| Non-trivial zero | Zero of ζ in the critical strip. |
| π(x) | Number of primes ≤ x. |
| ψ(x) | Chebyshev function $\sum_{n\le x}\Lambda(n)$. |
| Pole | A point where a function blows up like $1/(s-a)$. |
| Residue | The coefficient of $1/(s-a)$ at a pole. |
| Trivial zeros | −2, −4, −6, … |
| Weil conjectures | RH-type theorems for varieties over finite fields; proved by Weil/Deligne. |
