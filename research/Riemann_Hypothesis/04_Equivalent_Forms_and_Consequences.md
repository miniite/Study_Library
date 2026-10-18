---
id: "RH-04"
level: 4
type: "note"
---

# 4 · Equivalent forms and consequences

<!-- explainer:start -->
> Statements equivalent to RH (Mertens, Robin, Li, de Bruijn-Newman) and its consequences and generalisations.
<!-- explainer:end -->

Many statements that look unrelated to complex numbers are **exactly equivalent** to RH. Each is a different "window" onto the same fact.
Equivalent = proving one proves all.

## 4.1 Equivalences you can understand with school-level objects

### (a) Prime counting — the √x error  (von Koch 1901)
$$\text{RH}\iff \pi(x)=\operatorname{li}(x)+O(\sqrt x\ln x).$$
(Derived in note 3.)

### (b) Möbius sums / Mertens function (Littlewood 1912)
$\mu(n)$: 0 if $n$ has a repeated prime factor; otherwise $+1$ for an even number of primes, $-1$ for odd. $M(x)=\sum_{n\le x}\mu(n)$.
$$\text{RH}\iff M(x)=O\big(x^{1/2+\varepsilon}\big)\ \text{for every }\varepsilon>0.$$
Intuition: $\mu(n)$ behaves like a fair coin flip ±1; a random walk of $x$ steps wanders about $\sqrt x$. RH says "the primes' signs are random enough".

![Mertens](<img/08_mertens.png>)

*History trap:* **Mertens (1897)** conjectured the stronger $|M(x)|<\sqrt x$ for all $x>1$ — this would imply RH — but Odlyzko & te Riele **disproved** it in 1985 (counterexamples exist but are astronomically large; no explicit one has ever been found; the failure is known to occur somewhere below a bound of order $10^{40}$ — **figure from memory, verify**). Stieltjes (1885) claimed even $M(x)=O(\sqrt x)$ — see note 8.

### (c) Divisor sums — Robin's theorem (1984)
$\sigma(n)$ = sum of the divisors of $n$ (σ(12)=1+2+3+4+6+12=28).
$$\text{RH}\iff \sigma(n)<e^{\gamma}\,n\ln\ln n\ \text{ for all }n>5040,\qquad\gamma=0.5772\ldots\text{ (Euler's constant)}.$$
Elementary-looking, yet equivalent! 5040 is the largest known exception (it satisfies ≥). Lagarias (2002) found a variant with no exceptions: $\sigma(n)\le H_n+\ln(H_n)e^{H_n}$ for all $n>1$, where $H_n=1+\tfrac12+\dots+\tfrac1n$, ⇔ RH.

### (d) Farey fractions (Franel–Landau 1924)
List all fractions in $[0,1]$ with denominator $\le N$ in order. Compare their positions to equally spaced points; RH ⇔ the total discrepancy is $O(N^{1/2+\varepsilon})$.

### (e) Derivative of ζ (Speiser 1934)
$$\text{RH}\iff\zeta'(s)\text{ has no zeros in }0<\operatorname{Re}s<\tfrac12.$$

## 4.2 Equivalences from analysis

| Name | Statement (informal) |
|---|---|
| **Nyman–Beurling–Báez-Duarte** | RH ⇔ the functions $\{\theta/x\}$ ($\{\cdot\}$ = fractional part) can approximate the constant 1 arbitrarily well in $L^2(0,1)$ using combinations of dilations $\{\theta/x\}$. |
| **Li's criterion (1997)** | Let $\lambda_n=\sum_\rho\big[1-(1-1/\rho)^n\big]$. RH ⇔ $\lambda_n\ge0$ for every $n=1,2,3,\dots$. A countable list of positivity checks! |
| **Weil's positivity** | RH ⇔ a certain bilinear form on test functions is non-negative. |
| **de Bruijn–Newman constant Λ** | Heat-flow deform $\Xi$: $H_t(z)=\int e^{tu^2}\Phi(u)\cos(zu)\,du$. Zeros are all real for $t\ge\Lambda$. **RH ⇔ Λ ≤ 0.** *Rodgers & Tao (2018)* proved **Λ ≥ 0**, so **RH ⇔ Λ = 0** — "if RH is true it is just barely true". Upper bound Λ ≤ 0.2 (Platt–Trudgian 2020). |

## 4.3 Cute consequences if RH is true

| Consequence | Source |
|---|---|
| There is always a prime in $(x-\tfrac4\pi\sqrt x\ln x,\ x]$ for $x\ge2$. | Dudek |
| Gaps between consecutive primes: $p_{n+1}-p_n=O(\sqrt{p_n}\ln p_n)$. (Cramér's heuristic conjecture says $O((\ln p)^2)$ — far stronger.) | Cramér |
| $\psi(x)-x$ explicitly bounded by $\tfrac1{8\pi}\sqrt x\ln^2x$ for $x\ge73.2$. | Schoenfeld |
| The Miller primality test is **deterministic** and polynomial-time (needs only the *Generalised* RH). | Miller 1976 |
| Many explicit class-number, least-primitive-root, least-quadratic-non-residue bounds (GRH). | various |
| Hundreds of published theorems are written "assuming RH" – RH is a load-bearing assumption in number theory. | — |

## 4.4 Generalisations

- **Dirichlet L-functions** $L(s,\chi)=\sum\chi(n)n^{-s}$ with a periodic character χ — **Generalised RH (GRH)**: all non-trivial zeros on Re s = ½. Controls primes in arithmetic progressions (primes ≡ 3 mod 4, etc.).
- **Dedekind zeta functions** of number fields — **Extended RH (ERH)**.
- **Automorphic L-functions** – Grand RH.
- **Selberg zeta function** of hyperbolic surfaces — RH-analogue is *proved* (Selberg 1956).
- **Zeta functions over finite fields** — RH *proved* (Weil 1948, Deligne 1974). See note 5/6.

## 4.5 What RH does **not** say
- It does **not** say primes are "random" — it says their *fluctuations* are square-root small.
- It does **not** tell you where the next prime is.
- It would not by itself break cryptography; RSA security rests on factoring hardness, not RH (but a *proof technique* might shed light).
- Disproving RH would be dramatic: one off-line zero would mean the primes have a *systematic* bias of size $x^\beta$, $\beta>\tfrac12$. Most experts (not all; Ivić, Littlewood-type skeptics) expect RH to be true.

**Next:** [5 · Evidence for RH](<05_Evidence_for_RH.md>)
