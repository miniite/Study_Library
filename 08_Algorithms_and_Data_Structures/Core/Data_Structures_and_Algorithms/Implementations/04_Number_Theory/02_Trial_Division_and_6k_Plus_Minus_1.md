---
id: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/04_Number_Theory/02_Trial_Division_and_6k_Plus_Minus_1"
level: 4
type: "concept"
topic: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/04_Number_Theory"
---

# 2 · Trial Division and 6k ± 1

**L4** · [↑ Number Theory](<_index.md>) · Previous: [Primality Basics](<01_Primality_Basics.md>) · Next: [Sieve and the Nth Prime](<03_Sieve_and_Nth_Prime.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** test whether *n* has any divisor up to √*n*; skipping every number that cannot be a prime divisor cuts the work from *n* checks to about √*n* / 3.

### 1. Problem and contract

| | |
|---|---|
| Input | an integer *n* (any sign) |
| Output | `true` if *n* is prime, else `false` |
| Exact | yes — never wrong |
| Space | O(1) |

### 2. Three levels of the same loop

| Level | Divisors tested | Why it is enough | Divisions for *n* = 1,000,003 (prime) |
|---|---|---|---|
| **Brute force** | 2 … *n*−1 | definition | 1,000,001 |
| **Trial division** | 2, then odd 3 … ⌊√*n*⌋ | composites have a divisor ≤ √*n*; evens are covered by 2 | 499 |
| **6k ± 1** | 2, 3, then 5, 7, 11, 13, … up to √*n* | every prime > 3 is 6k − 1 or 6k + 1 | ≤ 334 (166 iterations × 2 tests) |

### 3. The invariants

**Trial division:** before testing divisor `d`, no value in `2 … d−1` divides *n*. When `d × d > n` the loop stops; by the √ argument no divisor exists.

**6k ± 1:** after handling 2 and 3, every remaining possible prime divisor has the form 6k ± 1, because 6k, 6k + 2, 6k + 4 are even and 6k + 3 is a multiple of 3. The loop variable `d` starts at 5 and steps by 6, testing `d` and `d + 2` (the pair 6k − 1, 6k + 1).

```
integers:  5  6  7  8  9 10 11 12 13 14 15 16 17
test?      ✓  ·  ✓  ·  ·  ·  ✓  ·  ✓  ·  ·  ·  ✓
           └─6·1−1  6·1+1┘   6·2−1  6·2+1   6·3−1
```

### 4. Decision rules (6k ± 1)

1. If `n < 2` → not prime. If `n < 4` → prime (2, 3).
2. If `n` is divisible by 2 or 3 → not prime.
3. For `d = 5, 11, 17, …` while `d × d ≤ n`: if `n` divisible by `d` or `d + 2` → not prime.
4. Otherwise prime.

### 5. Trace

**n = 91 (= 7 × 13):**

| d | d² ≤ 91? | 91 mod d | 91 mod (d+2) | Result |
|---|---|---|---|---|
| 5 | 25 ≤ 91 | 1 | 91 mod 7 = **0** | composite |

**n = 97:**

| d | d² ≤ 97? | 97 mod d | 97 mod (d+2) |
|---|---|---|---|
| 5 | 25 ≤ 97 | 97 mod 5 = 2 | 97 mod 7 = 6 |
| 11 | 121 > 97 | loop ends | → prime |

(The pair for d = 5 covers divisors 5 and 7; the next pair would be 11 and 13, but 11² > 97, so none remain.)

### 6. Implementation

### C#

```csharp
public static bool IsPrimeBruteForce(long n)
{
    if (n < 2) return false;
    for (long d = 2; d < n; d++)
        if (n % d == 0) return false;
    return true;
}

public static bool IsPrimeTrial(long n)
{
    if (n < 2) return false;
    if (n < 4) return true;                   // 2 and 3
    if (n % 2 == 0) return false;
    for (long d = 3; d * d <= n; d += 2)      // d*d <= n  <=>  d <= sqrt(n)
        if (n % d == 0) return false;
    return true;
}

public static bool IsPrime6k(long n)
{
    if (n < 2) return false;
    if (n < 4) return true;
    if (n % 2 == 0 || n % 3 == 0) return false;
    for (long d = 5; d * d <= n; d += 6)
        if (n % d == 0 || n % (d + 2) == 0) return false;
    return true;
}
```

### Python

```python
def is_prime_bruteforce(n):
    """Try every divisor 2..n-1. O(n)."""
    if n < 2:
        return False
    for d in range(2, n):
        if n % d == 0:
            return False
    return True


def is_prime_trial(n):
    """Try 2, then odd divisors up to floor(sqrt(n)). O(sqrt n)."""
    if n < 2:
        return False
    if n < 4:
        return True              # 2 and 3
    if n % 2 == 0:
        return False
    d = 3
    while d * d <= n:            # d*d <= n  <=>  d <= sqrt(n), no float needed
        if n % d == 0:
            return False
        d += 2
    return True


def is_prime_6k(n):
    """Every prime > 3 is 6k-1 or 6k+1: test 2, 3, then 5, 7, 11, 13, ... O(sqrt n)/3."""
    if n < 2:
        return False
    if n < 4:
        return True
    if n % 2 == 0 or n % 3 == 0:
        return False
    d = 5
    while d * d <= n:
        if n % d == 0 or n % (d + 2) == 0:
            return False
        d += 6
    return True
```

### Java
> _pending_

### JavaScript

```javascript
function isPrimeBruteForce(n) {
  if (n < 2) return false;
  for (let d = 2; d < n; d++) {
    if (n % d === 0) return false;
  }
  return true;
}

function isPrimeTrial(n) {
  if (n < 2) return false;
  if (n < 4) return true;                   // 2 and 3
  if (n % 2 === 0) return false;
  for (let d = 3; d * d <= n; d += 2) {     // d*d <= n  <=>  d <= sqrt(n)
    if (n % d === 0) return false;
  }
  return true;
}

function isPrime6k(n) {
  if (n < 2) return false;
  if (n < 4) return true;
  if (n % 2 === 0 || n % 3 === 0) return false;
  for (let d = 5; d * d <= n; d += 6) {
    if (n % d === 0 || n % (d + 2) === 0) return false;
  }
  return true;
}
```

> **JavaScript notes:** `Number` is an IEEE double, exact for integers up to 2⁵³ − 1 (`Number.MAX_SAFE_INTEGER`). `d * d` stays exact while `n` is below about 9 × 10¹⁵; beyond that use `BigInt` (the Miller–Rabin listing does). `%` on negatives keeps the sign of the dividend, so guard `n < 2` first.

### 7. Why `d * d <= n` and not `d <= sqrt(n)`

| Option | Problem |
|---|---|
| `d <= (int)Math.Sqrt(n)` / `math.isqrt` | correct, but converts through floating point; `Math.Sqrt` on a large `long` can be off by one near perfect squares |
| `d <= Math.Sqrt(n)` computed each iteration | recomputes a square root every loop |
| `d * d <= n` | exact integer arithmetic; the only risk is overflow for 32-bit `int` — hence `long` in C# |

Python offers `math.isqrt(n)` (exact integer square root, 3.8+), so `for d in range(3, isqrt(n) + 1, 2)` is also fine.

### 8. Where the languages differ

| Point | C# | Python |
|---|---|---|
| Overflow of `d * d` | for `int n` near 2³¹, `d * d` wraps negative and the loop misbehaves; `long` fixes it up to ~9.2 × 10¹⁸ | impossible |
| Speed | much faster than Python for the same loop (compiled, native `long` arithmetic) | slow for large *n*; use `pow`-based tests or a sieve |
| Integer sqrt | `(long)Math.Sqrt(n)` — verify with a correction step | `math.isqrt(n)` |

### 9. Cost, derived

- Brute force: *n* − 2 divisions → **O(n)**.
- Trial division: ⌊√*n*⌋/2 odd candidates → **O(√n)**.
- 6k ± 1: ⌊√*n*⌋/6 iterations of two tests → **O(√n)**, about ⅓ of the divisions of trial division.
- For *n* ≈ 10¹² that is ≈ 10⁶ iterations — instant; for *n* ≈ 10¹⁸ it is ≈ 10⁹ — too slow, use [Miller–Rabin](<05_Miller_Rabin.md>).
- **Pseudo-polynomial warning:** O(√n) is exponential in the *number of bits* of *n* (O(2^(b/2))), which is why cryptographic sizes (2048 bits) are impossible this way.

### 10. Pitfalls

- Treating 1 as prime, or forgetting to reject negatives and 0.
- Using `d < sqrt(n)`: 9, 25, 49 appear prime.
- Skipping the explicit 2 and 3 checks: the 6k ± 1 loop starts at 5, so `n = 4`, `6`, `9` would never be rejected by it.
- Testing `d` and `d + 2` but stepping by 2 instead of 6 (re-testing the same numbers).
- Using floating-point `sqrt` and comparing for equality.

### 11. 🎯 Interview kit

**30-second answer:** "Check divisibility up to √n; handle 2 and 3, then test 6k±1 because all other numbers are multiples of 2 or 3. O(√n) time, O(1) space, exact. For many queries I'd sieve; for huge numbers I'd use Miller–Rabin."

**Likely follow-ups:**
- *Why up to √n?* → a composite has a factor pair, one of which is ≤ √n.
- *Why 6k ± 1?* → every integer is 6k + r; r ∈ {0, 2, 3, 4} are divisible by 2 or 3.
- *What's the cost in terms of input size?* → exponential in the number of bits.
- *How to factorise rather than test?* → divide out each found factor and continue; remaining > 1 is a prime factor.

### 12. Check yourself

- [ ] Write the three loops from memory and say what each skips.
- [ ] Trace 49, 51 and 121 through the 6k ± 1 test.
- [ ] How many iterations for *n* = 1,000,003, and why not 1,000,001?
- [ ] What breaks for 32-bit `int` inputs near 2,147,483,647?

**Where this connects:** [Time-space Trade-offs](<../../../Complexity_Analysis/Time-space_Trade-offs.md>) · [Big-O vs Constant Factors](<../../../Complexity_Analysis/Big-O_vs_Constant_Factors.md>) · Next → [Sieve and the Nth Prime](<03_Sieve_and_Nth_Prime.md>)
<!-- explainer:end -->
