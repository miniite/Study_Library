---
id: "RH-09"
level: 4
type: "note"
---

# 9 · State of play — October 2026

<!-- explainer:start -->
> Frontier as of October 2026 incl. Guth-Maynard and the reported (unverified) AI-lab preprints.
<!-- explainer:end -->

**RH is open.** What follows is the frontier as I could verify it from web sources on 2026-10-17/18.

## 9.1 Solid, published, refereed progress
| Result | Who / when | Meaning |
|---|---|---|
| RH true for all zeros up to height $3\times10^{12}$ (≈ $1.2\times10^{13}$ zeros) | Platt & Trudgian, 2020–21 (arXiv 2004.09765; rigorous interval arithmetic) | Computation, not proof |
| ≥ 5/12 (≈ 41.7%) of zeros on the line | Pratt, Robles, Zaharescu, Zeindler, 2020 | Beats Conrey's 40% (1989) |
| de Bruijn–Newman constant $\Lambda\ge0$ | Rodgers & Tao, 2018 | RH is "just barely" true if true |
| $\Lambda\le0.2$ | Platt & Trudgian, 2020 | Upper bound |
| Improved zero-density estimate near σ = ¾ | **Guth & Maynard, 2024** | First improvement of Ingham's 1940 exponent there in ~85 years; consequences for primes in short intervals. Not close to RH, but shows the technique is still alive. |
| Best explicit zero-free region $\sigma\ge1-\frac1{5.558691\ln|t|}$ | Mossinghoff–Trudgian–Yang | Still a sliver near σ = 1 |

## 9.2 Very recent claims (AI-lab era) — treat with caution
These were found via search and Wikipedia mirrors on 2026-10-17. I could read only **titles/metadata**, not full papers, so details are second-hand. None solves RH, and none has been through normal peer review.

1. **OpenAI Math release, 30 Sept 2026 — "The Quasi-Riemann Hypothesis: A Zero-Free Half-Plane Re(s) > 7/8".** 
   - Claim (per secondary summaries): no zeros of any Dirichlet L-function, ζ included, with $\operatorname{Re}s>7/8$; a second preprint (5 Oct 2026) reportedly gives 11/12; reportedly formalised in Lean (not confirmed on the page I opened).
   - **Meaning:** RH says no zeros with $\operatorname{Re}s>1/2$. Showing none with $>7/8$ would be a *huge* step compared with the classical region (which only excludes a sliver near σ = 1). Until now, density results (Ingham, Huxley, Guth–Maynard) only showed that *few* zeros can lie right of ½, never that *none* lie beyond 7/8 — so this would be a genuinely new, very strong statement and needs independent verification. **Status: unverified preprint.**
2. **Anthropic, August 2026 — preprint/blog on a research-model result:** at least **67.25%** of non-trivial zeta zeros are **simple and lie on the critical line** (vs 41.7% before), reportedly with Lean-checked derivation. Press: "AI's failed attempt on RH led a mathematician to a breakthrough" (Live Science). The Wikipedia page attributes it to Alpöge & Furman; I could not corroborate those names from search. **Status: reported; independent community review "only beginning".**
3. **Take-away:** these results are *partial* progress, not RH. They illustrate a new pattern: AI-assisted proofs plus **formal verification (Lean)** may shorten the time between claim and acceptance.

> I cannot validate these. If they matter to you, open the originals: `github.com/openai/math` (preprints folder) and the Anthropic blog; and look for expert commentary (Tao, Sarnak, Conrey, Soundararajan, Maynard).

## 9.3 What would count as a solution?
- A complete proof (or disproof) posted publicly with every lemma.
- Verified: by independent experts and ideally **formalised in Lean/Isabelle**.
- Published in a top refereed journal; then Clay's two-year rule.
- Must explain: why the finite-field proof analogue works, GUE statistics, and why the non-arithmetic Davenport–Heilbronn counter-examples fail.

## 9.4 Where might the proof come from?
Honest experts' ranking (opinion, not fact):
1. A new **structural** idea (Connes-type / arithmetic geometry / $\mathbb F_1$) — most conceptual, least concrete.
2. A **spectral** operator (Hilbert–Pólya, quantum chaos).
3. Gradual **analytic** squeezing: more zero-density, more zeros-on-line fractions, until 100%. Unclear whether the methods can reach the endpoint.
4. A **computer/AI-assisted** discovery of an unexpected structure or counter-example (a counter-example would need to lie beyond $3\times10^{12}$ and likely far beyond).
5. Disproof by finding a zero off the line — most mathematicians believe unlikely.

## 9.5 Why you should care even if you never solve it
- Number theory's hardest conditional theorems are "assuming RH".
- Cutting-edge tools (pretentious number theory, sieve methods, random matrices, trace formulae, formalisation) were largely developed to attack it.
- It is the cleanest example of "a question about *discrete* things (primes) answered by *continuous* tools (complex analysis)".

**Next:** [10 · Videos, books and papers](<10_Videos_Books_Papers.md>)
