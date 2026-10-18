---
id: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/04_Number_Theory/04_Fermat_Test"
level: 4
type: "concept"
topic: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/04_Number_Theory"
---

# 4 · Fermat Test

**L4–L5** · [↑ Number Theory](<_index.md>) · Previous: [Sieve and the Nth Prime](<03_Sieve_and_Nth_Prime.md>) · Next: [Miller–Rabin](<05_Miller_Rabin.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** if *n* is prime then *aⁿ⁻¹ ≡ 1 (mod n)* for every *a* not divisible by *n*; so one failure proves *n* composite, while passing many tests only suggests it is prime.

### 1. The theorem and its use as a test

**Fermat's little theorem:** if *p* is prime and *p* does not divide *a*, then *a^(p−1) ≡ 1 (mod p)*.

The **contrapositive** is the test: if *a^(n−1) mod n ≠ 1* for some *a*, then *n* is **definitely composite**. That result is a certificate (a *witness*).

| Test outcome | Meaning |
|---|---|
| `a^(n−1) mod n ≠ 1` | *n* is composite — certain |
| `a^(n−1) mod n = 1` | *n* is **probably** prime; `a` is a "liar" if *n* is actually composite |

### 2. Contract

| | |
|---|---|
| Input | odd *n* ≥ 5, number of rounds *k* |
| Output | `false` = composite (certain); `true` = probably prime |
| Error | one-sided: a prime is never rejected, a composite may be accepted |
| Cost | *k* modular exponentiations, each O(log n) multiplications |

### 3. Decision rules

1. Reject *n* < 2; accept 2, 3; reject even *n*.
2. Repeat *k* times: pick random *a* in 2 … *n*−2; if `pow(a, n−1, n) ≠ 1` return **composite**.
3. Return **probably prime**.

### 4. Trace

**n = 221 (= 13 × 17), a = 2:** `2²²⁰ mod 221 = 16 ≠ 1` → composite, detected in one round. (A random base finds a witness for most composites.)

**n = 561 (= 3 × 11 × 17), a = 2:** `2⁵⁶⁰ mod 561 = 1` → passes. Bases coprime to 561 all pass:

| a | gcd(a, 561) | a⁵⁶⁰ mod 561 |
|---|---|---|
| 2 | 1 | 1 |
| 3 | 3 | 375 (a not coprime — detected) |
| 4 | 1 | 1 |
| 5 | 1 | 1 |
| 7 | 1 | 1 |

### 5. Carmichael numbers — the weakness

A **Carmichael number** is a composite *n* with *a^(n−1) ≡ 1 (mod n)* for **every** *a* coprime to *n*. The Fermat test is fooled by them no matter how many coprime bases you try. The smallest are:

**561, 1105, 1729, 2465, 2821, 6601, 8911, 41041, 825265**

There are infinitely many, so no fixed number of rounds is safe. The only way to catch them is to pick a base that shares a factor with *n* — unlikely for large *n*. That is why [Miller–Rabin](<05_Miller_Rabin.md>) replaces this test in practice.

### 6. Implementation

### C#

```csharp
public static bool FermatIsProbablePrime(long n, int rounds = 20, Random? rng = null)
{
    rng ??= Random.Shared;
    if (n < 2) return false;
    if (n < 4) return true;
    if (n % 2 == 0) return false;
    for (int i = 0; i < rounds; i++)
    {
        long a = rng.NextInt64(2, n - 1);     // upper bound exclusive
        if (BigInteger.ModPow(a, n - 1, n) != BigInteger.One) return false;
    }
    return true;
}
```

### Python

```python
def fermat_is_probable_prime(n, rounds=20, rng=None):
    """Fermat test: a^(n-1) = 1 (mod n) for random a. Fooled by Carmichael numbers."""
    rng = rng or random
    if n < 2:
        return False
    if n < 4:
        return True
    if n % 2 == 0:
        return False
    for _ in range(rounds):
        a = rng.randrange(2, n - 1)
        if pow(a, n - 1, n) != 1:
            return False         # definitely composite
    return True                  # probably prime
```

### Java
> _pending_

### JavaScript

```javascript
/** (base ** exp) % mod without ever forming base ** exp. All arguments BigInt. */
function modPow(base, exp, mod) {
  let result = 1n;
  base %= mod;
  while (exp > 0n) {
    if (exp & 1n) result = (result * base) % mod;
    base = (base * base) % mod;
    exp >>= 1n;
  }
  return result;
}

/** n: BigInt. Random bases from rng() in [0, 1). */
function fermatIsProbablePrime(n, rounds = 20, rng = Math.random) {
  if (n < 2n) return false;
  if (n < 4n) return true;
  if (n % 2n === 0n) return false;
  for (let i = 0; i < rounds; i++) {
    // random a in [2, n-2]; Number(...) is fine for the sizes tested here
    const a = 2n + BigInt(Math.floor(rng() * Number(n - 3n)));
    if (modPow(a, n - 1n, n) !== 1n) return false;   // definitely composite
  }
  return true;                                       // probably prime
}
```

> **JavaScript notes:** JavaScript has no three-argument `pow`. The `modPow` above uses `BigInt` square-and-multiply; `BigInt` and `Number` cannot be mixed (`1n + 1` throws `TypeError`), so convert explicitly. `Number(n - 3n)` is safe only for the moderate sizes tested here.

### 7. Modular exponentiation — why you never compute `a ** (n-1)`

`a^(n−1)` has about *n* × log₂ *a* bits — astronomically large. **Square-and-multiply** keeps every intermediate below *n*:

1. Write the exponent in binary.
2. Start with `result = 1`; for each bit from the top: `result = result² mod n`, and if the bit is 1, `result = result × a mod n`.

That is O(log n) multiplications of numbers < *n*. Both languages have it built in: Python's three-argument `pow(a, e, n)` and C#'s `BigInteger.ModPow(a, e, n)`.

### 8. Where the languages differ

| Point | C# | Python |
|---|---|---|
| Modular power | `BigInteger.ModPow` — use it; naive `Math.Pow` overflows and loses precision | `pow(a, e, n)` — C-level square-and-multiply |
| Random range | `NextInt64(2, n - 1)` — upper bound **exclusive** | `randrange(2, n - 1)` — upper bound exclusive |
| Hand-written `a * b % n` | overflows `long` when *n* > 2³¹·⁵; needs `UInt128` or `BigInteger` | exact |

### 9. Cost and error, derived

- Each round: ≈ log₂ *n* squarings → **O(k log² n)** bit operations with schoolbook multiplication.
- For a composite that is **not** Carmichael, at least half of the bases coprime to *n* are witnesses, so *k* rounds err with probability ≤ 2⁻ᵏ.
- For a Carmichael number, the error probability does not decrease with *k*.

### 10. Pitfalls

- Trusting "20 rounds" for adversarial input — Carmichael numbers defeat it.
- Picking *a* = 1 or *a* = *n*−1: always passes, no information.
- Using `Math.Pow` / `**` and then `%`: overflows or is slow.
- Forgetting small cases: 2, 3 and even numbers.
- Returning `true` to mean "prime" in an API — name it *probable* prime.

### 11. 🎯 Interview kit

**30-second answer:** "Fermat's test checks a^(n−1) ≡ 1 mod n for random bases; a failure proves composite, passing means probably prime. It is fooled by Carmichael numbers like 561, so production code uses Miller–Rabin."

**Likely follow-ups:**
- *Why not just use it?* → Carmichael numbers.
- *How do you compute a^(n−1) mod n?* → square-and-multiply, O(log n).
- *What is a witness / liar?* → a base that proves / fails to prove compositeness.

### 12. Check yourself

- [ ] State Fermat's little theorem and its contrapositive.
- [ ] Why does 561 pass for every base coprime to it?
- [ ] Compute 2¹⁰ mod 11 by repeated squaring.
- [ ] Which values of *a* are useless as bases?

**Where this connects:** [Bit Manipulation](<../../Bit_Manipulation.md>) (the binary exponent loop) · Next → [Miller–Rabin](<05_Miller_Rabin.md>)
<!-- explainer:end -->
