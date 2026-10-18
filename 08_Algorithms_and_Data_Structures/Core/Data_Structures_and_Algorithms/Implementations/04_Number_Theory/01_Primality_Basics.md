---
id: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/04_Number_Theory/01_Primality_Basics"
level: 4
type: "concept"
topic: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/04_Number_Theory"
---

# 1 · Primality Basics

**L4** · [↑ Number Theory](<_index.md>) · Next: [Trial Division and 6k ± 1](<02_Trial_Division_and_6k_Plus_Minus_1.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** a prime is an integer greater than 1 whose only positive divisors are 1 and itself; every composite number has a divisor no larger than its square root, which is what makes checking cheap.

### 1. Definitions

| Term | Meaning |
|---|---|
| **Prime** | integer *n* > 1 with exactly two positive divisors: 1 and *n* |
| **Composite** | integer *n* > 1 that is not prime |
| Neither | 0 and 1; negative numbers are conventionally not prime |
| **Only even prime** | 2 — every other even number is divisible by 2 |
| **Fundamental theorem** | every integer > 1 factors into primes, uniquely up to order |

First primes: 2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37 …

### 2. The fact that makes testing fast

> If *n* = *a* × *b* with 1 < *a* ≤ *b*, then *a* ≤ √*n*.

Proof: if *a* > √*n* then *b* ≥ *a* > √*n* and *a* × *b* > *n*, a contradiction. So it is enough to look for divisors up to √*n*; if none exist, *n* is prime.

For *n* = 97, √97 ≈ 9.8 — only 2, 3, 5, 7, 9 need testing, not 95 numbers.

### 3. Four facts you'll reuse

1. **Smallest divisor is prime.** The smallest divisor > 1 of any *n* is itself prime — so you only ever need to test prime divisors (in practice you test all of a pattern, such as odd numbers or 6k ± 1, because generating primes costs more).
2. **Every prime > 3 is 6k ± 1.** Every integer is 6k, 6k+1, … 6k+5; 6k, 6k+2, 6k+4 are even, 6k+3 is divisible by 3. See the next note.
3. **Density.** About *n* / ln *n* of the numbers up to *n* are prime (prime number theorem): ≈ 78,498 primes below one million (1 in 13.8), 664,579 below ten million.
4. **Gaps are irregular** but the average gap near *n* is about ln *n*.

### 4. Why primes matter in computing

| Use | Where the prime helps |
|---|---|
| Hash tables | prime-sized buckets spread keys that share factors with the table size |
| RSA and Diffie–Hellman | security rests on factoring a product of two large primes being hard, while *finding* the primes is easy ([Miller–Rabin](<05_Miller_Rabin.md>)) |
| Modular arithmetic | arithmetic mod a prime is a field: every non-zero element has an inverse |
| Pseudo-random generators, checksums | prime moduli avoid short cycles |

### 5. Methods, in order of this series

| Method | Answers | Time | Exact? | Note |
|---|---|---|---|---|
| Brute force (2 … n−1) | is *n* prime? | O(n) | yes | 2 |
| Trial division (≤ √n, odds) | is *n* prime? | O(√n) | yes | 2 |
| 6k ± 1 | is *n* prime? | O(√n), ⅓ of the work | yes | 2 |
| Sieve of Eratosthenes | all primes ≤ *N* | O(N log log N) | yes | 3 |
| Fermat | probably prime? | O(k log² n) | **no** (Carmichael numbers) | 4 |
| Miller–Rabin | probably prime? | O(k log² n) | deterministic below 3.18 × 10²³ with 12 fixed bases | 5 |

### 6. Edge cases every implementation must handle

| Input | Correct answer | Common bug |
|---|---|---|
| ≤ 1, negatives | not prime | treating 1 as prime |
| 2, 3 | prime | the "even → not prime" shortcut wrongly rejects 2 |
| 4 | composite (2 × 2) | loop bound `d < √n` instead of `d ≤ √n` misses perfect squares like 9, 25, 49 |
| large *n* near `int.MaxValue` | depends | `d * d` overflowing a 32-bit `int` |

### 7. Check yourself

- [ ] Prove that a composite *n* has a divisor ≤ √*n*.
- [ ] Why does the bound need `≤` rather than `<`? Give a counter-example.
- [ ] List the primes below 50 and verify the count (15).
- [ ] Why is 1 not prime? (Think about unique factorisation.)

**Where this connects:** [Bit Manipulation](<../../Bit_Manipulation.md>) · Next → [Trial Division and 6k ± 1](<02_Trial_Division_and_6k_Plus_Minus_1.md>)
<!-- explainer:end -->
