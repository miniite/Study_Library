---
id: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/04_Number_Theory"
level: 4
type: "topic"
topic: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations"
---

# Number Theory — C# and Python

**L4–L5 Part** · 6 notes · [↑ Implementations](<../_index.md>)

<!-- explainer:start -->
## 📚 Primes and Fibonacci: how the same question gets faster

> *"Is n prime?" has five reasonable answers whose costs span O(n) to O(log³ n). "What is F(n)?" has four whose costs span O(2ⁿ) to O(log n).*

| # | Note | Question | Cost of the best method here |
|---|---|---|---|
| 1 | [Primality Basics](<01_Primality_Basics.md>) | what is a prime, and why divisors stop at √n | — |
| 2 | [Trial Division and 6k ± 1](<02_Trial_Division_and_6k_Plus_Minus_1.md>) | is *n* prime? exactly | O(√n) |
| 3 | [Sieve and the Nth Prime](<03_Sieve_and_Nth_Prime.md>) | all primes ≤ *N*; the *n*-th prime | O(N log log N) |
| 4 | [Fermat Test](<04_Fermat_Test.md>) | probably prime? fast, but beatable | O(k log² n) |
| 5 | [Miller–Rabin](<05_Miller_Rabin.md>) | prime? fast and (for 64-bit) deterministic | O(k log² n) |
| 6 | [Fibonacci](<06_Fibonacci.md>) | F(n): recursion → memo → loop → doubling | O(log n) steps |

### The language differences that matter here

| Concern | C# | Python |
|---|---|---|
| `d * d` overflow near `int.MaxValue` | use `long` loop variables | cannot overflow |
| Modular exponentiation | `BigInteger.ModPow(a, e, m)` | built-in `pow(a, e, m)` |
| `x * x % n` for 64-bit `n` | overflows `ulong` — needs `BigInteger` or `UInt128` | exact |
| Fibonacci size | `long` exact only to F(92) — use `checked` or `BigInteger` | exact for any *n* |

**30-second answer:** "Trial division up to √n (with 6k±1 to cut work by two thirds) for single exact answers; a sieve for many primes; Miller–Rabin with a fixed base set for large 64-bit numbers; and matrix/fast-doubling or an iterative loop for Fibonacci."

**Where this connects:** [Dynamic Programming](<../../Dynamic_Programming.md>) · [Time-space Trade-offs](<../../../Complexity_Analysis/Time-space_Trade-offs.md>) · [Bit Manipulation](<../../Bit_Manipulation.md>)
<!-- explainer:end -->
