---
id: "RH-10"
level: 2
type: "note"
---

# 10 · Videos, books, papers (kept short on purpose)

<!-- explainer:start -->
> Curated further study: three videos, books by difficulty, papers, tools.
<!-- explainer:end -->

> I did not open these links while writing; titles are from memory/search. If one is dead, search the title.

## Videos (only 3 — visuals first)
| Video | Why |
|---|---|
| 3Blue1Brown — *"But what is the Riemann zeta function? (Visualizing analytic continuation)"* (YouTube) | Best animation of continuation and ζ(−1) = −1/12; shows the complex-plane mapping. |
| Numberphile — Riemann Hypothesis episodes | Gentle, human interviews. |
| A Quanta Magazine piece or talk on the Guth–Maynard (2024) result | Why the new density result matters. |

Search for: "3Blue1Brown zeta function", "Numberphile Riemann hypothesis", "Quanta Guth Maynard zero density". Titles are from memory; I did not verify any URL.

## Books (increasing difficulty)
1. **Marcus du Sautoy**, *The Music of the Primes* — story, no maths.
2. **John Derbyshire**, *Prime Obsession* — alternating history and real maths; calculus-level; best for you.
3. **Barry Mazur & William Stein**, *Prime Numbers and the Riemann Hypothesis* — free PDF online; undergraduate; exactly the Fourier/waves picture.
4. **H. M. Edwards**, *Riemann's Zeta Function* — the classic; includes Riemann's paper translated. 
5. **Karl Sabbagh**, *Dr Riemann's Zeros*; **Dan Rockmore**, *Stalking the Riemann Hypothesis*.
6. **Titchmarsh**, *The Theory of the Riemann Zeta-Function* (graduate).
7. **Borwein, Choi, Rooney, Weirathmayrr**, *The Riemann Hypothesis: A Resource for the Afficionado and Virtuoso Alike* (collection of papers).
8. **Ivić**, *The Riemann Zeta-Function* (graduate).

## Papers worth a look
- Riemann (1859) *Über die Anzahl der Primzahlen…* (English translation in Edwards' book).
- Bombieri, *Problems of the Millennium: The Riemann Hypothesis* (Clay official description).
- Conrey, *The Riemann Hypothesis*, Notices of the AMS (2003). 
- Sarnak, *Problems of the Millennium: The Riemann Hypothesis* (2004).
- Brent, *Some instructive mathematical errors* (arXiv 2106.07269) – for note 8.
- Platt & Trudgian, *The Riemann hypothesis is true up to $3\cdot10^{12}$* (arXiv 2004.09765).
- Rodgers & Tao, *The de Bruijn–Newman constant is non-negative* (2018).
- Guth & Maynard, *New large value estimates for Dirichlet polynomials* (2024).

## Websites
- Wikipedia: *Riemann hypothesis*; *Riemann zeta function*.
- Mark Watkins: *Proposed (dis)proofs of the Riemann Hypothesis* (Exeter).
- Andrew Odlyzko: tables of zeros (UMN).
- LMFDB: database of L-functions and zeros.
- Clay Mathematics Institute: Millennium Problems page.

## Tools you can run
```python
import mpmath as mp
mp.mp.dps = 20
print(mp.zeta(0.5+14.134725141734693j))   # ≈ 0
print([mp.zetazero(k).imag for k in range(1,6)])
print(mp.zeta(-1), mp.zeta(2), mp.pi**2/6)
```
(`pip install mpmath`). Plot `mp.siegelz(t)` to see sign changes.
