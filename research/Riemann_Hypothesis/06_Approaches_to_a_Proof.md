---
id: "RH-06"
level: 5
type: "note"
---

# 6 · Approaches to a proof — the serious programmes

<!-- explainer:start -->
> Hilbert-Polya, Weil/Deligne geometry, Connes, de Branges, analytic squeezing, physics ideas, dead ends.
<!-- explainer:end -->

Each is a *research programme*, not a proof. Status as of 2026-10.

```mermaid
flowchart LR
  RH((RH)) --- HP[Hilbert–Pólya<br>operator]
  RH --- WE[Weil / Deligne<br>geometry]
  RH --- CO[Connes<br>noncommutative geometry]
  RH --- DB[de Branges<br>Hilbert spaces]
  RH --- AN[Analytic<br>zero-density, mollifiers]
  RH --- PH[Physics<br>Berry–Keating, Lee–Yang]
  RH --- LG[Logic / other<br>Turán, Li, Nyman-Beurling]
```

## 6.1 Hilbert–Pólya: "find the self-adjoint operator"
**Idea (Hilbert and Pólya, c. 1912–1914, folklore):** if there is a self-adjoint (Hermitian) operator $H$ whose eigenvalues are the numbers $\gamma$ where zeros are $\tfrac12+i\gamma$, then $\gamma$ are real ⇒ RH.

*Layman:* a real symmetric matrix always has real eigenvalues (the finite version of the theorem). Find an infinite matrix with the zeta heights as eigenvalues and you're done.

*Why believed:* GUE statistics (note 5); explicit formula looks like a **trace formula** (Gutzwiller / Selberg) where "primes ↔ periodic orbits of a classical system".

*Candidates:* 
- **Berry–Keating (1999):** $H=xp$ (position × momentum), classically $H=xp$ has no periodic orbits but with a cut-off you get the right *average* density of zeros $\frac{\gamma}{2\pi}\ln\frac{\gamma}{2\pi e}$. Needs a boundary condition that nobody has made rigorous; also would need to break time-reversal symmetry.
- **Connes (1998):** the operator lives on the *adèle class space* (see below).
- **Sierra, Srednicki, others:** modified $xp$ models. 
*Status:* no accepted operator.

## 6.2 Weil / Grothendieck / Deligne: "geometry over the integers"
The finite-field case (note 5.4) has *three* ingredients: (i) a space $X$ with a "Frobenius" map, (ii) a cohomology theory in which zeros are eigenvalues of Frobenius, (iii) a positivity theorem (Hodge-index) forcing eigenvalues to be of size $q^{1/2}$.
Programme: build a space "$\overline{\operatorname{Spec}\mathbb Z}$" and the arithmetic analogue of $C\times C$.
- **Deninger (1990s):** wrote down what cohomology with a flow would have to look like.
- **Arakelov theory** (Faltings, Gillet–Soulé) gives arithmetic intersection numbers but the needed positivity is unproved.
- **$\mathbb F_1$ (field with one element)** (Tits, Manin, Connes–Consani, Borger…): still under construction.
*Status:* a map of what to build; the foundations are missing. Most "structural" mathematicians view this as the likeliest eventual route.

## 6.3 Connes: noncommutative geometry (1996–)
Alain Connes (Fields Medal 1982) realised the zeros as the "absorption spectrum" of a flow on the **adèle class space** $\mathbb A_{\mathbb Q}/\mathbb Q^\times$. RH becomes: a trace formula equals the Weil explicit formula **and** a positivity condition (Weil positivity) holds. The trace-formula part is established; positivity (⇔ RH) is not.
*Status:* beautiful reformulation; proof not completed. 

## 6.4 de Branges: Hilbert spaces of entire functions
Louis de Branges (who in 1984 proved the **Bieberbach conjecture**, a famous problem) developed a theory of spaces of entire functions (1960s–). He showed RH would follow if a certain family of spaces satisfied a *positivity* condition (his 2004 announcement). 
**Conrey & Li (2000)** showed the positivity conditions needed in his argument fail for the relevant functions — so the route as stated is closed. De Branges has continued to circulate revised proofs (e.g. 2003/04 preprints; "A proof of the Riemann hypothesis, I", 2014); **none has been accepted** (details in note 8).

## 6.5 Analytic number theory: squeeze the zeros (what actually makes progress)
This is the "slow and rigorous" approach. Rather than prove all zeros are on the line, prove:
- **Zero-free regions** (de la Vallée Poussin → Vinogradov–Korobov → explicit constants).
- **Zero-density estimates** $N(\sigma,T)\le T^{A(1-\sigma)+o(1)}$: few zeros off the line. Ingham 1940 $A=3/(2-\sigma)$-type; Huxley 1972; **Guth & Maynard (2024)** improved the exponent in the range near $\sigma=3/4$, the first improvement in ~85 years (arXiv 2405.20552 – ID from memory, verify). Consequence: prime-in-short-interval results.
- **Zeros on the line:** the Selberg → Levinson → Conrey → PRZZ lineage using *mollifiers* (smooth multipliers that tame ζ).
- **Lindelöf hypothesis** $\zeta(\tfrac12+it)=O(t^\varepsilon)$ (a consequence of RH); best known exponent ≈ 13/84 (Bourgain 2014).
*Status:* real, steady, but nobody sees how mollifier-type methods could reach 100% (they cap at some fraction < 1).

## 6.6 Physics-flavoured ideas
- **Lee–Yang theorem:** partition-function zeros of the Ising model lie on the unit circle – a proven "RH-like" statement from stat-mech. Suggests a physical system whose partition function is ζ.
- **Quasi-crystals (Dyson 2009):** classify 1-D quasicrystals; the zeros' Fourier transform is a discrete set (primes powers) – a 1-D quasi-crystal. Idea unpursued so far.
- **Quantum chaos:** Berry–Keating; "zeros are the spectrum of a chaotic system with no time-reversal symmetry".

## 6.7 Dead ends that taught something
- **Turán (1948):** if partial sums $\sum_{n\le N}n^{-s}$ never vanish for σ>1, RH follows. Disproved: Haselgrove 1958, Spira found a zero with σ>1 for N=19, and Montgomery 1983 showed they exist for large N. So Turán's route is vacuous.
- **Mertens conjecture** (stronger than RH) – false (1985).
- **Pólya's conjecture** (L(x)≤0) – false (Haselgrove 1958; first failure at x = 906,150,257).
- **Gram's law** (zeros alternate with sign of a simple function) – fails infinitely often, so it is only a heuristic for locating zeros.

## 6.8 Lessons (how to read any new "proof")
1. A proof of RH must use something beyond the functional equation + Euler product + size bounds — those hold for *fake* zeta functions (Davenport–Heilbronn) that **do** have zeros off the line. Any argument that applies unchanged to those is wrong.
2. So the argument must use the **Euler product** (the arithmetic of primes) in an essential way — Davenport–Heilbronn functions have the functional equation but no Euler product.
3. It must explain why the **finite-field case works** and the random-matrix statistics.

**Next:** [7 · History timeline](<07_History_Timeline.md>)
