---
id: "RH"
level: 2
type: "index"
---

# The Riemann Hypothesis — a course for a calculus-level reader

<!-- explainer:start -->
> Course map for the Riemann Hypothesis: reading order, one-paragraph summary, honesty notes. Status 2026-10-18: RH is open.
<!-- explainer:end -->

**Goal:** after these notes you can state RH precisely, explain *why* it is about prime numbers, understand every
word of the statement, know the evidence for it, the main attacks on it, and the history of people who thought they had solved it.

**Assumed background:** school algebra, basic differentiation and integration. Everything else is built here or listed in
[the prerequisite map](<01_Prerequisites_Roadmap.md>).

## Reading order

| # | Note | You learn | Difficulty |
|---|---|---|---|
| 1 | [Prerequisites roadmap](<01_Prerequisites_Roadmap.md>) | exactly which maths topics to learn, in which order, with layman meaning and a study plan | ★ |
| 2 | [The statement of RH](<02_What_Is_The_Riemann_Hypothesis.md>) | ζ(s), Euler product, continuation, functional equation, zeros, critical line | ★★ |
| 3 | [Primes and zeros](<03_Primes_and_Zeros.md>) | prime counting, the prime number theorem, Riemann's explicit formula, *why* ½ matters | ★★★ |
| 4 | [Equivalent forms and consequences](<04_Equivalent_Forms_and_Consequences.md>) | Mertens, Robin, Li, de Bruijn–Newman, what breaks/gets proved if RH is true | ★★★ |
| 5 | [Evidence](<05_Evidence_for_RH.md>) | computer checks, proportion of zeros on the line, random matrices, the finite-field RH (proved!) | ★★ |
| 6 | [Approaches to a proof](<06_Approaches_to_a_Proof.md>) | Hilbert–Pólya, Connes, de Branges, Weil/Deligne analogy, others | ★★★★ |
| 7 | [History timeline](<07_History_Timeline.md>) | 1737 → 2026 | ★ |
| 8 | [Claimed proofs and why they failed](<08_Claimed_Proofs_and_Failures.md>) | Stieltjes, Rademacher, de Branges, Atiyah, Enoch … the track record | ★★ |
| 9 | [State of play (Oct 2026)](<09_State_of_Play_2026.md>) | recent results incl. Guth–Maynard and the 2026 AI-related claims; what "solved" would look like | ★★ |
| 10 | [Videos, books, papers](<10_Videos_Books_Papers.md>) | curated further study (few videos, as requested) | ★ |
| 11 | [Exercises and self-test](<11_Exercises_and_Glossary.md>) | problems with answers + glossary | ★★ |

## One-paragraph summary

The **zeta function** $\zeta(s)=\sum_{n\ge1} n^{-s}$ secretly encodes the prime numbers (Euler: sum over integers = product over primes).
Extended to complex $s$, it has "trivial" zeros at $-2,-4,-6,\dots$ and infinitely many "non-trivial" zeros inside the strip $0<\operatorname{Re}s<1$.
Riemann (1859) showed the *exact* count of primes is controlled by those zeros, and observed that numerically they all sit on the line $\operatorname{Re}s=\tfrac12$.
**RH says: all of them do.** Equivalently, the primes are distributed as regularly as is possible (error of size about $\sqrt{x}$).
Unproven since 1859; one of the seven Clay Millennium Problems (US\$1,000,000).

![critical strip](<img/01_critical_strip.png>)

## Honesty notes

- Everything labelled "claimed" or "reported" in note 9 is **not** an accepted proof. As of 2026-10-18, RH is **open**.
- Facts were gathered from Wikipedia (Riemann hypothesis, Riemann zeta function), M. Watkins' catalogue of proposed proofs,
  R. Brent's *Some instructive mathematical errors*, the AMS and Science coverage of Atiyah's 2018 claim, Platt–Trudgian (arXiv 2004.09765),
  and arXiv/GitHub material for 2024–26 results. Where I could not confirm a detail, the note says **(unverified)**.
- Link URLs to videos/books in note 10 were not opened during writing; check they still resolve.
