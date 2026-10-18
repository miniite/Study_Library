---
id: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/04_Number_Theory/06_Fibonacci"
level: 4
type: "concept"
topic: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/04_Number_Theory"
---

# 6 · Fibonacci

**L4** · [↑ Number Theory](<_index.md>) · Previous: [Miller–Rabin](<05_Miller_Rabin.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** F(0) = 0, F(1) = 1, F(n) = F(n−1) + F(n−2) — and the same definition can cost exponential, linear, or logarithmic time depending only on how you evaluate it.

### 1. Problem and contract

| | |
|---|---|
| Input | integer *n* ≥ 0 |
| Output | F(*n*) |
| Sequence | 0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, … |
| Size | F(*n*) has ≈ 0.209·*n* decimal digits; F(92) = 7,540,113,804,746,346,429 is the last that fits a signed 64-bit integer |

### 2. Four implementations of one recurrence

| Method | Idea | Time | Space |
|---|---|---|---|
| **Naive recursion** | follow the definition | **O(φⁿ)** ≈ O(1.618ⁿ) | O(n) stack |
| **Memoisation** (top-down DP) | cache each F(k) the first time | O(n) | O(n) |
| **Iteration** (bottom-up) | keep only the last two values | O(n) | **O(1)** |
| **Fast doubling** | compute F(2k) and F(2k+1) from F(k), F(k+1) | **O(log n)** multiplications | O(log n) |

### 3. Why naive recursion explodes

`F(n)` calls `F(n−1)` and `F(n−2)`, which both recompute the same sub-values. Counting calls (including the leaves):

| n | Calls to compute F(n) |
|---|---|
| 10 | 177 |
| 20 | 21,891 |
| 30 | 2,692,537 |

Calls ≈ 2·F(n+1) − 1: they grow like F(n) itself — exponentially. Every sub-problem F(k) is solved F(n−k+1) times; memoisation removes exactly that repetition. This is the textbook case of **overlapping subproblems**, the signature of [dynamic programming](<../../Dynamic_Programming.md>).

### 4. The invariants

**Iterative:** at the start of iteration *i* (i = 2 … n), `prev = F(i−2)` and `cur = F(i−1)`; computing `next = prev + cur` gives F(i). After the loop, `cur = F(n)`.

**Fast doubling:** with *a* = F(m) and *b* = F(m+1):

- F(2m) = a · (2b − a)
- F(2m+1) = a² + b²

so from the pair for *m* = ⌊k/2⌋ you get the pair for *k* by one of two cases (even / odd). The recursion depth is the number of bits of *n*.

### 5. Trace

**Iteration, n = 7:**

| i | prev | cur | next = F(i) |
|---|---|---|---|
| start | F(0) = 0 | F(1) = 1 | — |
| 2 | 0 | 1 | 1 |
| 3 | 1 | 1 | 2 |
| 4 | 1 | 2 | 3 |
| 5 | 2 | 3 | 5 |
| 6 | 3 | 5 | 8 |
| 7 | 5 | 8 | **13** |

**Fast doubling, n = 10 (binary 1010):**

| k | pair (F(m), F(m+1)) for m = ⌊k/2⌋ | Result pair (F(k), F(k+1)) |
|---|---|---|
| 0 | — | (0, 1) |
| 1 | m = 0 → (0, 1) | k odd → (1, 1) |
| 2 | m = 1 → (1, 1) | k even → (1, 2) |
| 5 | m = 2 → (1, 2) | k odd → (5, 8) |
| 10 | m = 5 → (5, 8) | k even → (**55**, 89) |

Four doublings for n = 10, instead of nine additions.

### 6. Implementation

### C#

```csharp
public static long FibRecursive(int n) => n < 2 ? n : FibRecursive(n - 1) + FibRecursive(n - 2);

public static long FibMemo(int n, Dictionary<int, long>? memo = null)
{
    memo ??= new Dictionary<int, long>();
    if (n < 2) return n;
    if (!memo.TryGetValue(n, out long v))
        memo[n] = v = checked(FibMemo(n - 1, memo) + FibMemo(n - 2, memo));
    return v;
}

/// <summary>Exact up to F(92); throws OverflowException beyond (long.MaxValue ~ 9.22e18).</summary>
public static long FibIterativeLong(int n)
{
    if (n < 2) return n;
    long prev = 0, cur = 1;                   // F(0), F(1)
    for (int i = 2; i <= n; i++)
    {
        long next = checked(prev + cur);      // F(93) does not fit; checked turns silent wrap into an exception
        prev = cur;
        cur = next;
    }
    return cur;                               // computes F(n) and nothing beyond it
}

public static BigInteger FibIterative(int n)
{
    BigInteger a = 0, b = 1;
    for (int i = 0; i < n; i++) (a, b) = (b, a + b);
    return a;
}

public static BigInteger FibFastDoubling(int n) => Doubling(n).F;

private static (BigInteger F, BigInteger Next) Doubling(int k)
{
    if (k == 0) return (0, 1);                        // (F(0), F(1))
    var (a, b) = Doubling(k >> 1);                    // F(m), F(m+1), m = k / 2
    BigInteger c = a * (2 * b - a);                   // F(2m)
    BigInteger d = a * a + b * b;                     // F(2m+1)
    return (k & 1) == 1 ? (d, c + d) : (c, d);
}
```

### Python

```python
def fib_recursive(n):
    """Exponential time. Only for demonstration."""
    return n if n < 2 else fib_recursive(n - 1) + fib_recursive(n - 2)


def fib_memo(n, memo=None):
    """Top-down DP. O(n) time/space; recursion depth n (Python limit ~1000)."""
    memo = {} if memo is None else memo
    if n < 2:
        return n
    if n not in memo:
        memo[n] = fib_memo(n - 1, memo) + fib_memo(n - 2, memo)
    return memo[n]


def fib_iterative(n):
    """Bottom-up with two variables. O(n) time, O(1) space."""
    a, b = 0, 1
    for _ in range(n):
        a, b = b, a + b
    return a


def fib_fast_doubling(n):
    """F(2k) = F(k) * (2F(k+1) - F(k));  F(2k+1) = F(k)^2 + F(k+1)^2.  O(log n) steps."""
    def go(k):
        if k == 0:
            return (0, 1)                      # (F(0), F(1))
        a, b = go(k >> 1)                      # F(m), F(m+1) with m = k // 2
        c = a * (2 * b - a)                    # F(2m)
        d = a * a + b * b                      # F(2m+1)
        return (d, c + d) if k & 1 else (c, d)
    return go(n)[0]
```

### Java
> _pending_

### JavaScript

```javascript
function fibRecursive(n) {
  return n < 2 ? n : fibRecursive(n - 1) + fibRecursive(n - 2);
}

function fibMemo(n, memo = new Map()) {
  if (n < 2) return BigInt(n);
  if (!memo.has(n)) memo.set(n, fibMemo(n - 1, memo) + fibMemo(n - 2, memo));
  return memo.get(n);
}

/** Number is exact only up to F(78); F(79) > 2^53. Throws instead of returning a rounded value. */
function fibIterativeNumber(n) {
  let prev = 0, cur = 1;                       // F(0), F(1)
  if (n < 2) return n;
  for (let i = 2; i <= n; i++) {
    const next = prev + cur;
    if (!Number.isSafeInteger(next)) throw new RangeError(`F(${n}) exceeds 2^53 - 1`);
    prev = cur;
    cur = next;
  }
  return cur;
}

function fibIterative(n) {
  let a = 0n, b = 1n;
  for (let i = 0; i < n; i++) [a, b] = [b, a + b];
  return a;
}

function fibFastDoubling(n) {
  const go = (k) => {
    if (k === 0) return [0n, 1n];              // [F(0), F(1)]
    const [a, b] = go(k >> 1);                 // F(m), F(m+1), m = floor(k / 2)
    const c = a * (2n * b - a);                // F(2m)
    const d = a * a + b * b;                   // F(2m+1)
    return (k & 1) === 1 ? [d, c + d] : [c, d];
  };
  return go(n)[0];
}
```

> **JavaScript notes:** `Number` is exact only up to F(78) = 8,944,394,323,791,464; F(79) exceeds 2⁵³ and would be silently rounded, so `fibIterativeNumber` throws instead. Use `BigInt` (`0n`, `1n`) for exact results of any size.

### 7. Where the languages differ — the part that bites

| Point | C# | Python |
|---|---|---|
| Overflow | `long` wraps **silently** after F(92): F(93) comes out negative. Use `checked`, or `BigInteger` | none — integers grow as needed (F(1000) has 209 digits) |
| Recursion depth (memo) | stack ~1 MB; a few tens of thousands of frames | **default limit 1000** → `fib_memo(1000)` raises `RecursionError`; use the iterative form or raise the limit |
| Memo decorator | `Dictionary<,>` by hand or `Lazy<T>` | `@functools.lru_cache(maxsize=None)` is the idiom |
| Big values | `System.Numerics.BigInteger` | built in |
| Last Fibonacci that fits a signed 64-bit | F(92) | not applicable |
| `F(93)` with `checked` | throws `OverflowException` | returns 12,200,160,415,121,876,738 |

### 8. Cost, derived

- Naive: T(n) = T(n−1) + T(n−2) + 1 → **Θ(φⁿ)**, φ = (1+√5)/2 ≈ 1.618.
- Memo / iteration: n − 1 additions → **Θ(n)**, but each addition of *b*-bit big integers costs O(b) with b ≈ 0.69·n bits, so true bit-complexity is O(n²).
- Fast doubling: ≈ log₂ *n* levels, each with 3 big multiplications → O(M(n) · log n) bit operations, where M is multiplication cost; for large *n* this beats iteration decisively.
- Closed form (Binet): F(n) = (φⁿ − ψⁿ)/√5 — **unusable** with `double` beyond n ≈ 70 because of rounding.

### 9. Pitfalls

- Computing `F(n+1)` unnecessarily in the loop and overflowing at n = 92 (a bug caught while testing this series' C# code: updating `(a, b) = (b, a + b)` n times computes F(n+1), which overflows `long` one step early; the listing above stops at F(n)).
- Memoising with a shared mutable default argument in Python (`def f(n, memo={})`) — works, but hides state between calls.
- Using Binet's formula with floats.
- Off-by-one in the definition (F(0) = 0 vs F(1) = 1 as the first term).
- Using recursion depth *n* in Python for large *n*.

### 10. 🎯 Interview kit

**30-second answer:** "Naive recursion is exponential because it recomputes subproblems; memoisation or a two-variable loop makes it O(n) with O(1) space for the loop; fast doubling gets O(log n) using F(2k) = F(k)(2F(k+1) − F(k)). In C# I watch overflow past F(92); Python has none."

**Likely follow-ups:**
- *Time complexity of the naive version?* → O(φⁿ).
- *Space of memoisation vs iteration?* → O(n) vs O(1).
- *Matrix form?* → [[1,1],[1,0]]ⁿ gives F(n) in the off-diagonal; exponentiation by squaring is O(log n).
- *Compute F(n) mod m for n = 10¹⁸?* → fast doubling with every operation reduced mod *m* — sizes stay small; period is the Pisano period.
- *Where else does this pattern appear?* → climbing stairs, tilings, counting binary strings without adjacent 1s.

### 11. Check yourself

- [ ] Count the calls for `F(5)` by hand (15) and see why they repeat.
- [ ] Derive F(2m) and F(2m+1) from the matrix [[1,1],[1,0]]ᵐ.
- [ ] At which *n* does `long` overflow? What does C# do with and without `checked`?
- [ ] Why does `fib_memo(5000)` fail in Python although the algorithm is O(n)?

**Where this connects:** [Dynamic Programming](<../../Dynamic_Programming.md>) · [Recursion](<../../Recursion.md>) · [Recursion and DP Judgment](<../../Recursion_and_DP_Judgment.md>) · [Recursive vs Iterative Space](<../../../Complexity_Analysis/Recursive_vs_Iterative_Space.md>)
<!-- explainer:end -->
