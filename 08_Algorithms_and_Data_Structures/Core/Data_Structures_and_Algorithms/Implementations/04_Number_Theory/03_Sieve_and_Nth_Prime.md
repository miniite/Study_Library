---
id: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/04_Number_Theory/03_Sieve_and_Nth_Prime"
level: 4
type: "concept"
topic: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/04_Number_Theory"
---

# 3 · Sieve and the Nth Prime

**L4** · [↑ Number Theory](<_index.md>) · Previous: [Trial Division and 6k ± 1](<02_Trial_Division_and_6k_Plus_Minus_1.md>) · Next: [Fermat Test](<04_Fermat_Test.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** instead of testing each number, cross out the multiples of each prime; whatever survives is prime — and once you have a table of primes, finding the *n*-th one is a lookup.

### 1. Problem and contract

| Function | Input | Output |
|---|---|---|
| `Sieve(limit)` | integer `limit` | every prime ≤ `limit`, ascending |
| `NthPrime(n)` | `n ≥ 1` | the *n*-th prime (1-based: 2 is the 1st) |

### 2. The invariant

> When the outer loop reaches `p`, every composite with a prime factor `< p` has been crossed out; so if `p` is still unmarked, it has no prime factor smaller than itself and is prime.

Two consequences used by the code:

- **Start crossing at `p²`**: any smaller multiple `p × k` with `k < p` has a smaller prime factor and was already crossed out.
- **Stop the outer loop at √limit**: a composite ≤ `limit` has a prime factor ≤ √`limit`, so everything composite is already marked.

### 3. Decision rules (sieve)

1. Make a table `isPrime[0 … limit]`, all `true`; set `isPrime[0] = isPrime[1] = false`.
2. For `p = 2, 3, …` while `p × p ≤ limit`: if `isPrime[p]`, set `isPrime[m] = false` for `m = p², p² + p, …, ≤ limit`.
3. The indices still `true` are the primes.

### 4. Trace: `limit = 30`

| p | Is `p` unmarked? | Crossed out (starting at p²) |
|---|---|---|
| 2 | yes | 4, 6, 8, 10, 12, 14, 16, 18, 20, 22, 24, 26, 28, 30 |
| 3 | yes | 9, 12, 15, 18, 21, 24, 27, 30 |
| 4 | no (skip) | — |
| 5 | yes | 25, 30 |
| 6 | 36 > 30 → stop | — |

Survivors: **2, 3, 5, 7, 11, 13, 17, 19, 23, 29** (10 primes).

### 5. Implementation

### C#

```csharp
public static List<int> Sieve(int limit)
{
    var primes = new List<int>();
    if (limit < 2) return primes;
    var isPrime = new bool[limit + 1];
    Array.Fill(isPrime, true);
    isPrime[0] = isPrime[1] = false;
    for (long p = 2; p * p <= limit; p++)     // long: p * p can overflow int
    {
        if (!isPrime[p]) continue;
        for (long m = p * p; m <= limit; m += p)
            isPrime[m] = false;
    }
    for (int i = 2; i <= limit; i++)
        if (isPrime[i]) primes.Add(i);
    return primes;
}

public static int NthPrimeSieve(int n)
{
    if (n < 1) throw new ArgumentOutOfRangeException(nameof(n));
    if (n < 6) return new[] { 2, 3, 5, 7, 11 }[n - 1];
    int bound = (int)(n * (Math.Log(n) + Math.Log(Math.Log(n)))) + 1;
    return Sieve(bound)[n - 1];
}

public static long NthPrimeTrial(int n)
{
    if (n < 1) throw new ArgumentOutOfRangeException(nameof(n));
    if (n == 1) return 2;
    if (n == 2) return 3;
    int count = 2;
    for (long k = 1; ; k++)
    {
        foreach (long c in new[] { 6 * k - 1, 6 * k + 1 })
            if (IsPrime6k(c) && ++count == n) return c;
    }
}
```

### Python

```python
def sieve(limit):
    """All primes <= limit (Sieve of Eratosthenes). O(n log log n) time, O(n) space."""
    if limit < 2:
        return []
    is_p = bytearray([1]) * (limit + 1)
    is_p[0] = is_p[1] = 0
    p = 2
    while p * p <= limit:
        if is_p[p]:
            for m in range(p * p, limit + 1, p):   # smaller multiples were already crossed out
                is_p[m] = 0
        p += 1
    return [i for i in range(2, limit + 1) if is_p[i]]


def nth_prime_sieve(n):
    """n-th prime (1-based) using an upper bound n(ln n + ln ln n), valid for n >= 6."""
    if n < 1:
        raise ValueError("n must be >= 1")
    if n < 6:
        return [2, 3, 5, 7, 11][n - 1]
    bound = int(n * (math.log(n) + math.log(math.log(n)))) + 1
    return sieve(bound)[n - 1]


def nth_prime_trial(n):
    """n-th prime (1-based) by testing 6k+/-1 candidates with is_prime_6k."""
    if n < 1:
        raise ValueError("n must be >= 1")
    if n == 1:
        return 2
    if n == 2:
        return 3
    count, k = 2, 1
    while True:
        for c in (6 * k - 1, 6 * k + 1):
            if is_prime_6k(c):
                count += 1
                if count == n:
                    return c
        k += 1
```

### Java
> _pending_

### JavaScript

```javascript
function sieve(limit) {
  const primes = [];
  if (limit < 2) return primes;
  const isPrime = new Uint8Array(limit + 1).fill(1);
  isPrime[0] = isPrime[1] = 0;
  for (let p = 2; p * p <= limit; p++) {
    if (!isPrime[p]) continue;
    for (let m = p * p; m <= limit; m += p) isPrime[m] = 0;
  }
  for (let i = 2; i <= limit; i++) {
    if (isPrime[i]) primes.push(i);
  }
  return primes;
}

function nthPrimeSieve(n) {
  if (n < 1) throw new RangeError('n must be >= 1');
  if (n < 6) return [2, 3, 5, 7, 11][n - 1];
  const bound = Math.floor(n * (Math.log(n) + Math.log(Math.log(n)))) + 1;
  return sieve(bound)[n - 1];
}

function nthPrimeTrial(n) {
  if (n < 1) throw new RangeError('n must be >= 1');
  if (n === 1) return 2;
  if (n === 2) return 3;
  let count = 2;
  for (let k = 1; ; k++) {
    for (const c of [6 * k - 1, 6 * k + 1]) {
      if (isPrime6k(c) && ++count === n) return c;
    }
  }
}
```

> **JavaScript notes:** `Uint8Array` is the compact table (1 byte per entry); a plain array of booleans is larger and slower. `p * p` cannot overflow before 2⁵³.

### 6. Finding the *n*-th prime — three strategies

| Strategy | Idea | Time | When |
|---|---|---|---|
| **Count while testing** | test candidates (`6k ± 1`) with a primality test; stop at the *n*-th success | ≈ n × O(√p) | one query, small *n*, no memory |
| **Sieve to an upper bound** | for *n* ≥ 6 the *n*-th prime is **< n (ln n + ln ln n)**; sieve that far and index the list | O(p log log p) | one or several queries up to the same bound |
| **Incremental sieve / segmented sieve** | keep extending in blocks | O(p log log p) with O(√p + block) memory | very large bounds |

Worked bound: *n* = 1000 → 1000 × (6.908 + 1.933) ≈ 8841; the 1000th prime is **7919** ≤ 8841. For *n* = 10001 the sieve limit is ≈ 114,320 and the answer is **104,743**.

### 7. Where the languages differ

| Point | C# | Python |
|---|---|---|
| Table type | `bool[]` — 1 byte per entry (1 GB for limit 10⁹) | `bytearray` — 1 byte per entry; a plain list of bools would be 8 bytes per entry |
| Memory-saving | `BitArray` — 1 bit per entry, slower | `bytearray` slice assignment: `is_p[p*p::p] = bytes(len(range(p*p, limit+1, p)))` crosses out a whole row in C speed |
| `p * p` overflow | use `long` for `p` when `limit` is near `int.MaxValue` | none |
| `Math.Log` | `Math.Log(n)` natural log | `math.log(n)` natural log |

### 8. Cost, derived

- Crossing out for prime `p` costs ≈ `limit / p` writes. Summed over primes up to √limit: `limit × Σ 1/p` = `limit × (ln ln √limit + c)` → **O(N log log N)** — almost linear; log log of a billion is ≈ 3.
- Space: **O(N)** entries.
- Compare testing each number with 6k ± 1: ≈ N × √N / 3 divisions. For N = 10⁷ the sieve does ~25 million writes versus ~10⁹+ divisions.

### 9. Pitfalls

- Crossing from `2p` instead of `p²` — correct but several times slower.
- Outer loop `p ≤ limit` — correct but wasted passes; the √ bound is the point.
- Forgetting to mark 0 and 1 as non-prime.
- Using the `n(ln n + ln ln n)` bound for `n < 6` — it is not valid there; handle small *n* by table.
- `int bound` overflow when *n* is very large (around 10⁸ → bound ≈ 2 × 10⁹ is at the edge of `int`).
- Allocating `limit + 1` entries for huge limits without checking memory.

### 10. 🎯 Interview kit

**30-second answer:** "Sieve of Eratosthenes: mark multiples of each prime starting at p², stop at √N. O(N log log N) time, O(N) space. For the n-th prime I sieve up to n(ln n + ln ln n) and index into the result."

**Likely follow-ups:**
- *Why start at p²?* → smaller multiples have a smaller prime factor and are already marked.
- *How do you sieve up to 10¹²?* → segmented sieve: sieve primes ≤ √N, then process the range in cache-sized blocks.
- *Count primes without listing them?* → Legendre / Meissel–Lehmer methods are far faster than sieving.
- *Why not just test each number?* → the sieve shares work; each composite is struck by its small primes.

### 11. Check yourself

- [ ] Do the sieve to 50 by hand and verify there are 15 primes.
- [ ] What is the invariant when `p` reaches 7 for limit 100?
- [ ] Why can the outer loop stop at √limit?
- [ ] Give the memory for limit 10⁸ with `bool[]` vs a bit array.

**Where this connects:** [Time-space Trade-offs](<../../../Complexity_Analysis/Time-space_Trade-offs.md>) · [Counting and Radix Sort](<../../Counting_and_Radix_Sort.md>) (another table-driven O(n) idea) · Next → [Fermat Test](<04_Fermat_Test.md>)
<!-- explainer:end -->
