---
id: "RH-03"
level: 4
type: "note"
---

# 3 · Primes and zeros — why RH is a statement about prime numbers

<!-- explainer:start -->
> How zeros control prime counting via the explicit formula, and why real part 1/2 means square-root error.
<!-- explainer:end -->

## 3.1 Counting primes
$\pi(x)$ = number of primes $\le x$. It is a staircase that jumps by 1 at each prime.

Gauss (age ~15, 1792–93, from tables) and Legendre guessed $\pi(x)\approx x/\ln x$. A better guess is the **logarithmic integral**
$$\operatorname{li}(x)=\int_2^x\frac{dt}{\ln t}.$$
Intuition: near $t$, a random number is prime with "probability" $1/\ln t$; add those up.

| x | π(x) | x/ln x | li(x) |
|---|---|---|---|
| 10³ | 168 | 145 | 176.6 |
| 10⁶ | 78,498 | 72,382 | 78,626 |
| 10⁹ | 50,847,534 | 48,254,942 | 50,849,234 |

(li here is the integral from 2, which is ≈1.05 smaller than the "principal-value" li found in many tables.)

![prime counting](<img/04_prime_counting.png>)

**Prime Number Theorem (1896, Hadamard & de la Vallée Poussin, independently):** $\pi(x)\sim x/\ln x$.
The proof needs exactly one fact about ζ: **no zeros on the line σ = 1.** Zeros ↔ primes is therefore not a metaphor; it is how PNT is proved.

## 3.2 A smoother way to count: Chebyshev's ψ
Count each prime power $p^k\le x$ with weight $\ln p$:
$$\psi(x)=\sum_{n\le x}\Lambda(n)\quad(\text{Λ from note 2}).$$
PNT ⇔ $\psi(x)\sim x$. ψ is easier because it matches the Dirichlet series $-\zeta'/\zeta$ **exactly**.

## 3.3 The bridge: contour integration (sketch)
Perron's formula: for $x>1$ (not a prime power),
$$\psi(x)=\frac1{2\pi i}\int_{c-i\infty}^{c+i\infty}\left(-\frac{\zeta'(s)}{\zeta(s)}\right)\frac{x^s}{s}\,ds,\quad c>1.$$
Shift the contour to the left. You collect a **residue at every pole** of the integrand:

| Pole of $-\zeta'/\zeta\cdot x^s/s$ | Reason | Contribution |
|---|---|---|
| $s=1$ | pole of ζ | $+x$ (the main term) |
| $s=\rho$ (each non-trivial zero) | zero of ζ ⇒ pole of $\zeta'/\zeta$ | $-\dfrac{x^\rho}{\rho}$ |
| $s=0$ | the $1/s$ | $-\ln 2\pi$ |
| $s=-2,-4,\dots$ (trivial zeros) | zeros of ζ | $-\tfrac12\ln(1-x^{-2})$ |

## 3.4 Riemann–von Mangoldt **explicit formula**
$$\boxed{\ \psi(x)=x-\sum_{\rho}\frac{x^{\rho}}{\rho}-\ln 2\pi-\tfrac12\ln\!\left(1-x^{-2}\right)\ }$$
(sum over non-trivial zeros, paired $\rho,\bar\rho$ so it converges.)

**Reading it in words:** the prime staircase = a smooth line $x$ **plus one oscillating wave per zero.**

Write $\rho=\beta+i\gamma$. Then $x^\rho=x^\beta\,e^{i\gamma\ln x}=x^\beta\big(\cos(\gamma\ln x)+i\sin(\gamma\ln x)\big)$.
- $\gamma$ (height of the zero) sets the wave's **frequency** (in the variable $\ln x$).
- $\beta$ (real part) sets the wave's **amplitude** $x^\beta$.

![explicit formula](<img/05_explicit_formula.png>)

*This is the single most important picture in the topic.* Top-left: only the smooth term. Adding the first 5, 20, 100 zero pairs makes the red curve snap onto the black staircase of prime powers, with sharp steps at 2, 3, 4, 5, 7, 8, 9, 11… 

## 3.5 So why does the real part ½ matter?
Under RH, every $\beta=\tfrac12$, so each wave has amplitude $\sqrt x/|\rho|$ and
$$\psi(x)-x=O\!\left(\sqrt x\,\ln^2x\right),\qquad \pi(x)-\operatorname{li}(x)=O\!\left(\sqrt x\ln x\right).$$
Von Koch (1901) proved this implication, and the **converse** also holds: that error bound ⇔ RH.
- Suppose one zero had $\beta=0.9$. Then there is a wave of amplitude $x^{0.9}$ — much bigger than $\sqrt x$ — and ψ(x)−x would be that large infinitely often.
- By symmetry ($\rho\to1-\rho$) zeros with $\beta>\tfrac12$ come paired with zeros with $\beta<\tfrac12$. **The farthest zero from ½ decides the error term.**
- Without RH, the best proven bound is (Vinogradov–Korobov / Ford) $\pi(x)=\operatorname{li}(x)+O\!\big(x\exp(-c\,(\ln x)^{3/5}(\ln\ln x)^{-1/5})\big)$: much weaker than $\sqrt x$.

![error term](<img/11_error_term.png>)

*(Reading the plot: the true error li(x)−π(x) wanders up and down at a modest scale and stays well below the red dashed curve — Schoenfeld's 1976 bound, which is a theorem only **if RH is true**: $|\pi(x)-\operatorname{li}(x)|<	frac1{8\pi}\sqrt x\ln x$ for $x\ge2657$. The data are consistent with RH; they do not prove it.)*

## 3.6 Riemann's own formula for π(x) (1859)
Define $J(x)=\sum_{p^k\le x}\tfrac1k$ (primes weighted 1, squares ½, cubes ⅓…). Then
$$J(x)=\operatorname{li}(x)-\sum_\rho\operatorname{li}(x^\rho)-\ln2+\int_x^\infty\frac{dt}{t(t^2-1)\ln t},\qquad \pi(x)=\sum_{n\ge1}\frac{\mu(n)}n J(x^{1/n}).$$
The leading correction to $\pi(x)\approx\operatorname{li}(x)$ is the Möbius term $-\tfrac12\operatorname{li}(\sqrt x)$ — which explains why li(x) *over*-counts primes slightly for all computed $x$. (Littlewood 1914: the inequality $\pi(x)<\operatorname{li}(x)$ nonetheless fails infinitely often; the first failure is conjectured near $10^{316}$ and is known to occur below about $1.4\times10^{316}$ — **exact bound from memory, verify**.)

## 3.7 Zero-free regions & density (what *has* been proved)
- **Zero-free region** (de la Vallée Poussin 1899): no zeros with $\sigma>1-C/\ln|t|$. Latest explicit constants: $\sigma\ge1-\frac1{5.558691\ln|t|}$ for $|t|\ge2$ (Mossinghoff–Trudgian–Yang). It narrows toward σ=1 as $t$ grows, so it never reaches the line ½.
- **Zero density** (Ingham 1940; Huxley 1972; **Guth–Maynard 2024** improved the exponent near σ = ¾): few zeros can lie far from ½ (note 9).
- **On the line:** Hardy 1914 (infinitely many), Selberg 1942 (positive proportion), Levinson 1974 (⅓), Conrey 1989 (⅖), Pratt–Robles–Zaharescu–Zeindler 2020 (≈41.7%). See note 5.

## 3.8 One-sentence takeaway
> **RH ⇔ the "noise" in the distribution of primes is as small as square-root cancellation — like flipping a fair coin $x$ times and seeing a surplus of about $\sqrt x$ heads.**

**Next:** [4 · Equivalent forms and consequences](<04_Equivalent_Forms_and_Consequences.md>)
