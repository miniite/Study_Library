---
id: "RH-08"
level: 4
type: "note"
---

# 8 · People who claimed to prove (or disprove) RH — and why it was rejected

<!-- explainer:start -->
> Famous claimed proofs (Stieltjes, Rademacher, de Branges, Atiyah, Enoch, ...) and the reasons they were rejected; failure patterns and a checklist.
<!-- explainer:end -->

> **Bottom line: not one claimed proof has been accepted by the mathematical community.** The record below is the "track". 
> Sources: Mark Watkins' catalogue *Proposed (dis)proofs of the Riemann Hypothesis* (Exeter; ~70 entries 1987–2021), R. P. Brent *Some instructive mathematical errors* (arXiv 2106.07269), Wikipedia, AMS/Science/Quanta-style press. Where no source gave the exact mistake, I say so rather than invent one.

## 8.1 The famous cases

### Stieltjes, 1885 — the "lost" proof
- **Claim:** in a letter to Hermite, announced a proof that $M(x)=O(\sqrt x)$, which would imply RH (and more).
- **What happened:** the proof was never published and **none was found among his papers**.
- **Verdict:** treated as unsupported. Mertens (1897) conjectured the cleaner $|M(x)|<\sqrt x$; **Odlyzko–te Riele (1985) disproved Mertens by computation**. That does not formally refute Stieltjes's *weaker* $O(\sqrt x)$ claim, but most experts believe it is false.
- **Lesson:** a "numerically obvious" stronger statement can be false for astronomically large $x$.

### Hans Rademacher, 1943–45 — a "disproof" caught at the last moment
- **Claim:** Rademacher (famous analyst) sent *Transactions of the AMS* a **proof that RH is false** (assuming a counter-example structure). It was accepted for the May 1945 issue; *Time* magazine reported "a disproof".
- **What happened:** **Carl Ludwig Siegel found an error**; Rademacher withdrew the paper.
- **The exact error:** the manuscript is unavailable, so the precise flaw is *unknown*. Commentators suggest a proof-by-contradiction that assumed an off-line zero and derived a (false) conclusion.
- **Lesson:** even top experts are fooled; *refereeing by an independent expert* caught it.

### John Nash, 1959 — anecdote
- Presented a purported proof in a Columbia University talk shortly before his mental-health crisis. Accounts are anecdotal ("complete nonsense" per one retelling); no written argument exists. Included only because it is widely repeated — treat as folklore.

### Louis de Branges de Bourcia — 1980s → 2020s (the persistent serious attempt)
- **Background:** proved the **Bieberbach conjecture (1984)** — an enormous result; therefore taken seriously.
- **Claim:** RH follows from a *positivity condition* in a Hilbert space of entire functions. In **June 2004** he published a 124-page "proof" on his website; later revisions through 2014 ("A proof of RH, I") and beyond.
- **Why rejected:**
  1. **Conrey & Li (2000)** gave counter-examples showing the positivity conditions needed by his method **fail** for the spaces tied to ζ and to the Dirichlet L-function $L(s,\chi_4)$ (so the route as originally formulated cannot work).
  2. The 2004 preprints, per MathWorld, "lack an actual proof"; experts could not verify the key step, and no referee-ed publication followed.
- **Status:** not accepted; still circulated.

### Michael Atiyah, 24 September 2018 — Heidelberg Laureate Forum
- **Who:** Sir Michael Atiyah (Fields 1966, Abel 2004); then 89.
- **Claim:** a "simple proof" using the **Todd function** $T(s)$ (built from Hirzebruch's Todd class idea), which was linked to his earlier paper deriving the **fine-structure constant** $\alpha\approx1/137$. His 5-page argument references an unpublished paper submitted to *Proc. Royal Society A* and his 2018 Abel lecture; the idea was a proof by contradiction.
- **Reception:** immediate scepticism. 
  - Daniel Litt: "incorrect, or at best far from complete".
  - John Baez (blog): reminded readers of Atiyah's 2017 claimed 12-page proof of the **Feit–Thompson theorem** (whose standard proof is ~255 pages) and a 2016 arXiv paper "with big holes"; "I'm not holding my breath".
  - He circulated the manuscript to experts; reaction was silence or doubt. **Never published** in a journal.
- **Atiyah's response:** "Nobody believes any proof of the Riemann hypothesis, let alone a proof by someone who's 90" – he said he was trying to show people they were wrong.
- **Why rejected (in substance — my synthesis of the public criticisms, not a published line-by-line verdict; point 4 is my own inference):** (1) the key step (properties of the Todd function and its use in the contradiction) was not justified in a checkable way; (2) the argument was far too short/soft relative to the known difficulty; (3) no one could extract a lemma-by-lemma verification; (4) it was apparently insensitive to the arithmetic (Euler-product) content that any real proof must use (see note 6.8). I could not locate a single published refutation naming one definitive line-error — the rejection was by expert reading and failure to convince, which is how it is normally handled. Atiyah died 11 January 2019.

### Opeyemi Enoch, November 2015 — Nigeria
- **Claim:** Nigerian lecturer announced at a conference that he had *proved* RH, using a "matrix" whose eigenvalues encode the zeros (a Hilbert–Pólya-style idea); some media reported he had won the US\$1M prize. 
- **Reception:** The Aperiodical and others: **not proved**; the abstract didn't even claim a proof; the Clay Institute had received nothing meeting its rules (publication + two years of acceptance). Watkins' catalogue notes a W. Raab "Proof of the RH" later uploaded and claimed by Enoch; F. Galetto wrote strong denunciations (2017–18).
- **Technical reason:** no technical error was identified in the sources I found; it was simply not a valid proof (insufficient detail, no rigorous operator).

### Xian-Jin Li, 2008 (unverified)
- One low-quality source states Li (author of Li's criterion) announced a proof in July 2008 that was "soon retracted after a crucial flaw was pointed out". **I could not find a reliable account** – treat as unconfirmed.

## 8.2 A sample of other claims (from Watkins' catalogue)

| Year | Author | Idea | Reported issue |
|---|---|---|---|
| 2021 | D. Biswas | analytic expression for ξ(s) proves RH | no verdict recorded |
| 2020 | J. Feliksiak | "elementary" proof via prime-gap bounds | none recorded |
| 2018 | F. Galetto | derives $|M(x)|<x^{1/2+\varepsilon}$ | none recorded |
| 2018 | K. Eswaran | $F(s)=\zeta(2s)/\zeta(s)$ analytic in both half-planes | objection by Herrington; replies |
| 2018 | A. Logan | power-series analysis of Ξ shows real zeros | critiqued by Herrington |
| 2017 | A. Grytczuk | "simple proof" of Robin's inequality | critiqued (Herrington 2017) |
| 2010 | L. Fekih-Ahmed | arXiv 1004.4143 | G. Müller says flawed |
| 2008 | N. Carella | arXiv 0806.3620; Nicolas inequality | a cited proposition (8-i) missing; critiqued |
| 2008 | A. Bergstrom | series expansions in critical strip | critiqued |
| 2007 | A. Madrecki | one-page Wiener-measure proof | C. Picard refutes |
| 2007 | J. Han & Z. Han | L'Hôpital at zeros | invalid repeated L'Hôpital use; errors listed |
| 2005 | Jiang Chun-Xuan | "disproofs" in a journal | errors listed (F. Pahl) |
| 2003 | K. Shi | geometric inner-product proof | errors listed |
| 2002 | J. Perry | submitted proof | errors listed |
| 2001 | H. Berliocchi | "disproof" by contradiction, no counter-example | none produced |
| 1993 | "Archimedes Plutonium" | two proofs | refuted by B. Conrad |
| 2012–16 | various (Pozdnyakov, Braun, etc.) | "RH undecidable / proved by axiom" | none recorded |

*(Entries are claims, not endorsements. "None recorded" = Watkins' page gives no verdict; it does not mean correct.)*

## 8.3 Patterns — how these proofs typically fail

1. **Circularity:** assumes a property equivalent to RH while "proving" it (e.g. a bound on $M(x)$ or $\sigma(n)$ that is itself RH).
2. **Treats ζ like a polynomial or a generic function:** uses only the functional equation / Euler product partially. Davenport–Heilbronn functions satisfy similar properties but *have* off-line zeros, so such arguments "prove" false statements too.
3. **Illegal interchange of limits / sums:** swapping $\sum_\rho$ and integrals, or termwise L'Hôpital, without justifying convergence.
4. **Analytic-continuation slip:** using a series/representation outside its domain of convergence (e.g. using Σ n^{-s} inside the critical strip).
5. **Proof by contradiction that never actually contradicts anything:** assume ρ off line → derive "unreasonable" behaviour that is not rigorously impossible (the suspected Rademacher/Atiyah style).
6. **Unfalsifiable "physical" or "philosophical" arguments** (operators with no domain, no self-adjointness proof).
7. **Appeal to numerical evidence** (billions of zeros checked ≠ proof).
8. **Proves "RH is undecidable/unprovable"** - a logical-metamathematical claim with no support.

## 8.4 The Clay rules (why "winning" requires patience)
The Clay Institute awards after: (a) publication in a **peer-reviewed** journal of worldwide repute, and (b) **at least two years** of general acceptance. A press conference or arXiv post alone gives nothing. No RH claim has passed step (a).

## 8.5 A mini-checklist for evaluating a new claim
- [ ] Author with a track record in analytic number theory? Posted for scrutiny (arXiv + talks)?
- [ ] Does the argument cleanly say where it *differs* from tools that fail for Davenport–Heilbronn?
- [ ] Does it reproduce known partial results (Hardy, Levinson, finite-field case)?
- [ ] Are all key lemmas standalone and checkable? 
- [ ] Does it predict new facts (e.g. de Bruijn–Newman Λ=0)?
- [ ] Has an independent expert (or a formal proof checker such as **Lean**) verified it?

**Next:** [9 · State of play (October 2026)](<09_State_of_Play_2026.md>)
