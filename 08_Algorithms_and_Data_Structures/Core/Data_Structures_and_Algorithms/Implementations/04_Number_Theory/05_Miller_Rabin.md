---
id: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/04_Number_Theory/05_Miller_Rabin"
level: 4
type: "concept"
topic: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/04_Number_Theory"
---

# 5 · Miller–Rabin

**L4–L5** · [↑ Number Theory](<_index.md>) · Previous: [Fermat Test](<04_Fermat_Test.md>) · Next: [Fibonacci](<06_Fibonacci.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** write *n − 1 = d · 2ˢ* with *d* odd and check the chain *aᵈ, a²ᵈ, a⁴ᵈ, …*; a prime must show either 1 straight away or −1 somewhere along it, and almost every composite fails that, including all Carmichael numbers.

### 1. Why it is stronger than Fermat

For prime *p*, the only square roots of 1 modulo *p* are 1 and −1. In the chain *a^((n−1)/2)*, …, if *n* were prime then the step before reaching 1 must have been −1 (i.e. *n − 1*). A composite *n* usually reaches 1 through some *other* square root of 1 — a **non-trivial** root — and that is a proof of compositeness that Fermat's test cannot see.

### 2. Contract

| | |
|---|---|
| Input | integer *n* (64-bit in this series) |
| Output | `true` = prime, `false` = composite |
| Exact? | **yes** for all *n* < 3.18 × 10²³ with the 12 fixed bases 2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37 (so every 64-bit integer) |
| With random bases | error ≤ 4⁻ᵏ for *k* rounds, for every composite |

### 3. The condition

Let *n − 1 = d · 2ˢ*, *d* odd. Base *a* is **consistent with primality** if

> *a^d ≡ 1 (mod n)*, **or** *a^(d·2ʳ) ≡ −1 (mod n)* for some 0 ≤ *r* < *s*.

If neither holds, *a* is a **witness**: *n* is certainly composite. Otherwise *a* is a *strong liar* and the test continues with the next base.

### 4. Decision rules

1. Reject *n* < 2. For each small prime *p* in the base list: if *n* = *p* accept; if *p* divides *n* reject.
2. Compute *d* and *s* by halving *n − 1* until odd.
3. For each base *a*:
   1. `x = a^d mod n`. If `x` is 1 or *n − 1* → next base.
   2. Repeat *s − 1* times: `x = x² mod n`; if `x == n − 1` → next base.
   3. If the loop ended without hitting *n − 1* → **composite**.
4. All bases passed → **prime**.

### 5. Trace

**n = 561** (Carmichael; Fermat passes it): *n − 1 = 560 = 35 · 2⁴*, so *d* = 35, *s* = 4. Base *a* = 2:

| r | x = 2^(35·2ʳ) mod 561 | Is 1 or 560? |
|---|---|---|
| 0 | 263 | no |
| 1 | 166 | no |
| 2 | 67 | no |
| 3 | 1 | 1, but reached from 67 (not −1) → 67 is a non-trivial root of 1 |

Never −1 → 2 is a witness → **561 is composite**.

**n = 221 (= 13 × 17)** — *n − 1 = 220 = 55 · 2²*:

| Base | x₀ = a⁵⁵ | x₁ = x₀² | Verdict for this base |
|---|---|---|---|
| 2 | 128 | 30 | witness (never 1 or 220) → composite |
| 174 | 47 | **220 = −1** | passes — a *strong liar* |

So one base can be fooled; that is why several bases are always used.

### 6. Implementation

### C#

```csharp
private static readonly ulong[] MrBases = { 2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37 };

/// <summary>Deterministic for every 64-bit n (the first 12 prime bases suffice below 3.18e23).</summary>
public static bool MillerRabin(ulong n)
{
    if (n < 2) return false;
    foreach (ulong p in MrBases)
    {
        if (n == p) return true;
        if (n % p == 0) return false;
    }
    ulong d = n - 1;
    int s = 0;
    while ((d & 1) == 0) { d >>= 1; s++; }    // n - 1 = d * 2^s, d odd
    var bn = new BigInteger(n);               // n up to 2^64: a*a would overflow ulong
    foreach (ulong a in MrBases)
    {
        BigInteger x = BigInteger.ModPow(a, d, bn);
        if (x == 1 || x == bn - 1) continue;
        bool witness = true;
        for (int r = 1; r < s; r++)
        {
            x = x * x % bn;
            if (x == bn - 1) { witness = false; break; }
        }
        if (witness) return false;            // a proves n composite
    }
    return true;
}
```

### Python

```python
_MR_BASES = (2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37)   # deterministic for n < 3.18e23 (all 64-bit n)


def miller_rabin(n):
    """Deterministic for all n < 3.18e23 (so every 64-bit n) with the 12 bases above."""
    if n < 2:
        return False
    for p in _MR_BASES:
        if n == p:
            return True
        if n % p == 0:
            return False
    d, s = n - 1, 0
    while d % 2 == 0:            # n - 1 = d * 2^s with d odd
        d //= 2
        s += 1
    for a in _MR_BASES:
        x = pow(a, d, n)
        if x == 1 or x == n - 1:
            continue
        for _ in range(s - 1):
            x = x * x % n
            if x == n - 1:
                break
        else:
            return False         # a is a witness: n is composite
    return True
```

### Java
> _pending_

### JavaScript

```javascript
const MR_BASES = [2n, 3n, 5n, 7n, 11n, 13n, 17n, 19n, 23n, 29n, 31n, 37n];

/** Deterministic for every n < 3.18e23 (so all 64-bit n). n must be a BigInt. */
function millerRabin(n) {
  if (n < 2n) return false;
  for (const p of MR_BASES) {
    if (n === p) return true;
    if (n % p === 0n) return false;
  }
  let d = n - 1n, s = 0;
  while ((d & 1n) === 0n) { d >>= 1n; s++; }   // n - 1 = d * 2^s, d odd
  for (const a of MR_BASES) {
    let x = modPow(a, d, n);
    if (x === 1n || x === n - 1n) continue;
    let witness = true;
    for (let r = 1; r < s; r++) {
      x = (x * x) % n;
      if (x === n - 1n) { witness = false; break; }
    }
    if (witness) return false;                 // a proves n composite
  }
  return true;
}
```

> **JavaScript notes:** Pass `n` as a `BigInt` (`18446744073709551557n`); a `Number` literal that large is already rounded before the function runs. `modPow` is the same square-and-multiply as in the Fermat note.

### 7. Tested against the hard cases

Both implementations pass all of these:

| Input | Why it is hard | Result |
|---|---|---|
| 561, 1105, 1729, 41041, 825265 | Carmichael numbers (Fermat is fooled) | composite |
| 3,215,031,751 | strong pseudoprime to bases 2, 3, 5 **and** 7 | composite |
| 3,825,123,056,546,413,051 | strong pseudoprime to every base 2 … 31 (the first 11 primes) | composite — only base **37** exposes it, which is why 12 bases are used |
| 2⁶¹ − 1 | Mersenne prime | prime |
| 2⁶¹ + 1 | composite (divisible by 3) | composite |
| 1,000,000,007 × 998,244,353 | product of two large primes | composite |
| 18,446,744,073,709,551,557 | largest prime below 2⁶⁴ | prime |

Why the last one matters: for `ulong` values near 2⁶⁴, `x * x` needs up to 128 bits. In C# that overflows silently; the code above therefore does the arithmetic in `BigInteger`. `UInt128` (.NET 7+) is the faster alternative.

### 8. Where the languages differ

| Point | C# | Python |
|---|---|---|
| Modular power | `BigInteger.ModPow(a, d, n)` | `pow(a, d, n)` |
| Squaring step `x * x % n` | needs 128-bit: `BigInteger`/`UInt128`; plain `ulong` is **wrong** for n > 2³² | exact |
| Trailing-zero count | `BitOperations.TrailingZeroCount(n - 1)` is the fast way | `(n - 1) & -(n - 1)` trick, or the halving loop |
| Early exit on loop | `bool witness` flag | `for … else` runs the `else` branch when no `break` happened |

### 9. Cost, derived

- One base: one modular exponentiation (≈ log₂ *n* squarings) plus up to *s* extra squarings → **O(log² n)** per base with schoolbook multiplication, O(log n) multiplications.
- 12 bases: ≈ 12 × 64 = 768 modular multiplications for 64-bit *n*, i.e. microseconds. Compare 4 × 10⁹ divisions for trial division near 2⁶⁴.
- Error: any composite has **at most ¼** of the bases in 1 … *n*−1 as strong liars (Rabin's bound), so with *k* random bases the error ≤ 4⁻ᵏ. With the fixed 12-base set, there is no error below 3.18 × 10²³.

### 10. Pitfalls

- Using only a few bases and calling the result exact — 3,215,031,751 passes bases 2, 3, 5, 7.
- Computing `a ** d % n` — overflow/time; use modular exponentiation.
- Starting the squaring loop at `r = 0` and checking the same value twice, or running it `s` instead of `s − 1` times.
- Treating `x == 1` after the first squaring as "pass" — reaching 1 *without* passing through −1 is the witness condition.
- Skipping the small-prime pre-check: a base equal to *n* gives `x = 0` and a false "composite" for small primes like 2, 3, 5.

### 11. 🎯 Interview kit

**30-second answer:** "Miller–Rabin factors n−1 as d·2^s and checks that a^d is 1 or that squaring reaches −1 before 1. Composites fail it for at least three quarters of the bases, and with the first twelve primes as bases it is deterministic for all 64-bit numbers. O(log² n) per base."

**Likely follow-ups:**
- *Difference from Fermat?* → it also detects non-trivial square roots of 1, so Carmichael numbers don't fool it.
- *Is it deterministic?* → yes with a fixed base set below a known bound; randomised otherwise (error ≤ 4⁻ᵏ).
- *How would you generate a 2048-bit prime?* → pick a random odd number, sieve by small primes, run Miller–Rabin with ~40 random bases, repeat.
- *Alternatives?* → Baillie–PSW (no known counter-example), AKS (deterministic polynomial, impractically slow).

### 12. Check yourself

- [ ] Factor 560 as *d*·2ˢ and trace base 2 on 561.
- [ ] Explain "non-trivial square root of 1" and why a prime has none.
- [ ] Why does the code test the small primes before the main loop?
- [ ] Why is `x * x % n` wrong for `ulong` and what are two fixes in C#?

**Where this connects:** [Fermat Test](<04_Fermat_Test.md>) · [Bit Manipulation](<../../Bit_Manipulation.md>) · Next → [Fibonacci](<06_Fibonacci.md>)
<!-- explainer:end -->
