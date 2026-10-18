---
id: "RH-05"
level: 4
type: "note"
---

# 5 · Evidence for RH

<!-- explainer:start -->
> Numerical verification, proportion of zeros on the line, random-matrix statistics, the proved finite-field analogue.
<!-- explainer:end -->

Four independent kinds of evidence. None is a proof; together they are why almost everyone believes it.

## 5.1 Computation: checked, not proved
Every zero ever located lies on $\operatorname{Re}s=\tfrac12$.

| Year | Who | Zeros / height |
|---|---|---|
| 1859 | Riemann | first ~3 (method unpublished, found later in his notes) |
| 1903 | Gram | 15 |
| 1914 | Backlund | 79 |
| 1925 | Hutchinson | 138 (first failure of "Gram's law") |
| 1935/36 | Titchmarsh, Comrie | 195 → 1,041 (last by hand-ish; Riemann–Siegel formula) |
| 1953 | Turing | 1,104 — **first computer calculation** (Manchester) |
| 1956 | Lehmer | ~15,000 |
| 1966–69 | Lehman; Rosser–Yohe–Schoenfeld | 250,000 → 3.5 million |
| 1979–86 | Brent; van de Lune–te Riele(–Winter) | 81 M → 200 M → 300 M → 1.5 billion |
| 1987–98 | Odlyzko | zeros near height $10^{20}$ (tens of millions of them) for statistics |
| 2004 | Wedeniwski (ZetaGrid), Gourdon | ~$10^{11}$–$10^{13}$ zeros (distributed project, not fully formally published) |
| 2020/21 | **Platt & Trudgian** (rigorous interval arithmetic) | **all zeros up to height $3\times10^{12}$ — about $1.2363\times10^{13}$ zeros — are on the line** |

![verification](<img/10_verification_history.png>)

*Is that convincing?* Not alone: Pólya/Skewes-type phenomena show patterns can hold for astronomically many cases and then fail (e.g. $\pi(x)<\operatorname{li}(x)$ is true for every $x$ ever computed but eventually false — near $10^{316}$ — Littlewood 1914). The number $\ln\ln T$ grows so slowly that a counter-example could hide beyond any computer's reach. **Rigour (Platt–Trudgian) means it is checked correctly, not that the infinite statement is true.**

**Lehmer's phenomenon.** Zeros at heights 7005.063 and 7005.101 are only 0.04 apart (the average gap at that height is about 0.9). Lehmer worried a closely spaced pair might "pop off" the line. It didn't; and such close pairs occur at the frequency random-matrix theory predicts.

## 5.2 Proportion of zeros on the line (proved)
Let $N_0(T)$ = zeros on the line up to height $T$, $N(T)$ = all zeros up to height $T$.

| Year | Result |
|---|---|
| 1914 | Hardy: **infinitely many** on the line |
| 1914 | Bohr–Landau: *almost all* zeros are within any distance ε of the line |
| 1942 | Selberg: a positive proportion (≈ 0.000…) on the line |
| 1974 | Levinson: ≥ **⅓** |
| 1989 | Conrey: ≥ **⅖ = 40%** |
| 2020 | Pratt–Robles–Zaharescu–Zeindler: ≥ **5/12 ≈ 41.7%** |
| 2026 (reported, see note 9) | claim of > 67.25% simple zeros on the line — *not yet independently confirmed* |

Under RH (Montgomery): at least 2/3 of zeros are simple (not repeated).

## 5.3 Statistics: zeros behave like quantum energy levels
**Montgomery's pair correlation (1973).** At Princeton, Hugh Montgomery computed how often two zeros are a given (normalised) distance apart and found
$$1-\Big(\frac{\sin\pi u}{\pi u}\Big)^2.$$
He mentioned it to physicist **Freeman Dyson** over tea; Dyson recognised it instantly as the pair-correlation of **eigenvalues of large random Hermitian (GUE) matrices**, the model used for heavy-nucleus energy levels. 

**Odlyzko (1987)** computed millions of zeros near height $10^{20}$ and confirmed the match to many digits.

![GUE spacing](<img/07_gue_spacing.png>)

*Reading the picture:* the histogram (real zeta zeros, normalised gaps) follows the red random-matrix curve, not the grey "independent random points" curve. Zeros **repel** — very small gaps are rare — just like eigenvalues.

Later work: **Keating–Snaith (2000)** used random *unitary* matrices to predict moments $\frac1T\int_0^T|\zeta(\tfrac12+it)|^{2k}dt$, including the previously mysterious arithmetic constants; **Katz–Sarnak** found symmetry-type predictions for families of L-functions. 

This is the strongest hint at *why* RH is true: the zeros "are" the eigenvalues of some self-adjoint operator (note 6). Real eigenvalues ⇔ real $\gamma$ ⇔ RH.

## 5.4 The finite-field analogue — proved!
Replace the integers by polynomials over a finite field $\mathbb F_q$ (or by a curve $C$ over $\mathbb F_q$). The zeta function counts points of $C$ over $\mathbb F_{q^n}$, and has a functional equation. The statement "all zeros satisfy $|T|=q^{-1/2}$" is exactly the analogue of RH, and:

- **Hasse (1933–34):** elliptic curves.
- **Weil (1940s):** all curves. (Beautiful idea: intersection theory on $C\times C$ plus a Cauchy–Schwarz-type inequality.)
- **Deligne (1974):** all varieties of any dimension (the Weil conjectures) — Fields Medal-level work.

Weil's programme motivated the search for a "geometry over the integers" ("the field with one element $\mathbb F_1$"), i.e. an arithmetic version of the curve $C\times C$ that would repeat the finite-field proof for ζ. Nobody has built it.

**Selberg zeta functions** (geodesics on hyperbolic surfaces) obey their own RH – proved, because the zeros come from eigenvalues of the **Laplace operator**, a self-adjoint operator. This is the cleanest picture of Hilbert–Pólya in action.

## 5.5 Heuristics that cut the other way (why some doubt it)
- Skewes/Littlewood-style effects: the interesting counterexample may live beyond $10^{316}$.
- Hardy/Littlewood-type "Ω-results" show $\pi(x)-\operatorname{li}(x)$ eventually reaches order $\sqrt x\ln\ln\ln x/\ln x$ — matching RH's size, no more.
- Some number theorists (e.g. Ivić, historically Littlewood) have said they "see no good reason why it must be true". Surveys of experts nonetheless show the great majority expect truth.

**Next:** [6 · Approaches to a proof](<06_Approaches_to_a_Proof.md>)
