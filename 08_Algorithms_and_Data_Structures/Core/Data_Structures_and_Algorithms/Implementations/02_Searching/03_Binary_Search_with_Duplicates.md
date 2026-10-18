---
id: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/02_Searching/03_Binary_Search_with_Duplicates"
level: 4
type: "concept"
topic: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/02_Searching"
---

# 3 · Binary Search with Duplicates

**L4–L5** · [↑ Searching](<_index.md>) · Previous: [Binary Search](<02_Binary_Search.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** stop searching for "the value" and search for a *boundary* — the first position that is ≥ target (lower bound) or > target (upper bound); first, last, count and all indices follow from those two numbers.

### 1. The problem

In `[1, 2, 2, 2, 2, 3, 5]` the plain search for `2` may return index 1, 2, 3 or 4 depending on where the midpoints land. Real tasks want something definite:

| Wanted | Example result for target 2 |
|---|---|
| First occurrence | 1 |
| Last occurrence | 4 |
| Count | 4 |
| All indices | `[1, 2, 3, 4]` |
| Insertion point that keeps the array sorted (and stable) | 1 for "before the equals", 5 for "after the equals" |

### 2. Two boundaries define everything

For a sorted array `a` and a target `x`:

```
index:        0  1  2  3  4  5  6
a:           [1, 2, 2, 2, 2, 3, 5]
                 ^              ^
        lower_bound(2)=1   upper_bound(2)=5
```

- **lower_bound(x)** = first index `i` with `a[i] >= x` (`n` if none)
- **upper_bound(x)** = first index `i` with `a[i] >  x` (`n` if none)

Then:

| Result | Formula |
|---|---|
| count | `upper − lower` |
| first index | `lower` if `lower < n` and `a[lower] == x`, else −1 |
| last index | `upper − 1` if `upper > 0` and `a[upper − 1] == x`, else −1 |
| all indices | `lower … upper − 1` |

### 3. The invariant (half-open form)

For `lower_bound`, with the range `[lo, hi)`:

> Every index **< lo** holds a value `< x`; every index **≥ hi** holds a value `>= x`.

- *Initialisation*: `lo = 0`, `hi = n` — both claims are vacuous.
- *Maintenance*: if `a[mid] < x`, all indices ≤ mid are `< x`, so `lo = mid + 1`. Otherwise `a[mid] >= x` and (sorted) everything after is too, so `hi = mid`.
- *Termination*: `lo == hi` — the two claims meet at a single boundary, and that is the answer.

`upper_bound` is the same loop with the test `a[mid] <= x` instead of `a[mid] < x`. That one character is the *entire* difference.

### 4. Trace on `[1, 2, 2, 2, 2, 3, 5]`, target 2

**lower_bound:**

| lo | hi | mid | a[mid] | test `a[mid] < 2` | Next |
|---|---|---|---|---|---|
| 0 | 7 | 3 | 2 | false | `hi = 3` |
| 0 | 3 | 1 | 2 | false | `hi = 1` |
| 0 | 1 | 0 | 1 | true | `lo = 1` |
| 1 | 1 | — | — | — | stop → **1** |

**upper_bound:**

| lo | hi | mid | a[mid] | test `a[mid] <= 2` | Next |
|---|---|---|---|---|---|
| 0 | 7 | 3 | 2 | true | `lo = 4` |
| 4 | 7 | 5 | 3 | false | `hi = 5` |
| 4 | 5 | 4 | 2 | true | `lo = 5` |
| 5 | 5 | — | — | — | stop → **5** |

So count = 5 − 1 = **4**, first = 1, last = 4.

### 5. Implementation

### C#

```csharp
/// <summary>First index i with a[i] >= target (a.Length if none).</summary>
public static int LowerBound(int[] a, int target)
{
    int lo = 0, hi = a.Length;             // half-open [lo, hi)
    while (lo < hi)
    {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] < target) lo = mid + 1;
        else hi = mid;
    }
    return lo;
}

/// <summary>First index i with a[i] > target (a.Length if none).</summary>
public static int UpperBound(int[] a, int target)
{
    int lo = 0, hi = a.Length;
    while (lo < hi)
    {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] <= target) lo = mid + 1;
        else hi = mid;
    }
    return lo;
}

public static int FirstIndex(int[] a, int target)
{
    int i = LowerBound(a, target);
    return i < a.Length && a[i] == target ? i : -1;
}

public static int LastIndex(int[] a, int target)
{
    int i = UpperBound(a, target) - 1;
    return i >= 0 && a[i] == target ? i : -1;
}

public static int Count(int[] a, int target) => UpperBound(a, target) - LowerBound(a, target);
```

### Python

```python
def lower_bound(a, target):
    """First index i with a[i] >= target (len(a) if none)."""
    lo, hi = 0, len(a)               # half-open [lo, hi)
    while lo < hi:
        mid = lo + (hi - lo) // 2
        if a[mid] < target:
            lo = mid + 1
        else:
            hi = mid
    return lo


def upper_bound(a, target):
    """First index i with a[i] > target (len(a) if none)."""
    lo, hi = 0, len(a)
    while lo < hi:
        mid = lo + (hi - lo) // 2
        if a[mid] <= target:
            lo = mid + 1
        else:
            hi = mid
    return lo


def first_index(a, target):
    i = lower_bound(a, target)
    return i if i < len(a) and a[i] == target else -1


def last_index(a, target):
    i = upper_bound(a, target) - 1
    return i if i >= 0 and a[i] == target else -1


def count(a, target):
    return upper_bound(a, target) - lower_bound(a, target)


def all_indices(a, target):
    return list(range(lower_bound(a, target), upper_bound(a, target)))
```

### Java
> _pending_

### JavaScript

```javascript
/** First index i with a[i] >= target (a.length if none). */
function lowerBound(a, target) {
  let lo = 0, hi = a.length;               // half-open [lo, hi)
  while (lo < hi) {
    const mid = lo + Math.floor((hi - lo) / 2);
    if (a[mid] < target) lo = mid + 1;
    else hi = mid;
  }
  return lo;
}

/** First index i with a[i] > target (a.length if none). */
function upperBound(a, target) {
  let lo = 0, hi = a.length;
  while (lo < hi) {
    const mid = lo + Math.floor((hi - lo) / 2);
    if (a[mid] <= target) lo = mid + 1;
    else hi = mid;
  }
  return lo;
}

function firstIndex(a, target) {
  const i = lowerBound(a, target);
  return i < a.length && a[i] === target ? i : -1;
}

function lastIndex(a, target) {
  const i = upperBound(a, target) - 1;
  return i >= 0 && a[i] === target ? i : -1;
}

function count(a, target) {
  return upperBound(a, target) - lowerBound(a, target);
}
```

> **JavaScript notes:** No built-in `lowerBound`/`upperBound` or `bisect`; write these two functions once and reuse them. Return `-1` rather than `undefined` for "absent" so callers can test with `=== -1`.

### 6. The "continue after a match" style, and why boundaries are better

A common first attempt keeps the closed-range loop but, on a match, records the index and keeps searching one side:

```python
def first_occurrence(a, x):
    lo, hi, ans = 0, len(a) - 1, -1
    while lo <= hi:
        mid = lo + (hi - lo) // 2
        if a[mid] == x:
            ans = mid; hi = mid - 1      # remember, then look further left
        elif a[mid] < x:
            lo = mid + 1
        else:
            hi = mid - 1
    return ans
```

It works (and `last_occurrence` flips `hi = mid - 1` to `lo = mid + 1`). The boundary form is preferred because **one** correct loop gives first, last, count, insertion point and range queries, and the miss case needs no special value: the boundary is still a meaningful insertion index.

Collecting every index by scanning outward from one hit is O(n) in the worst case (all elements equal). The boundary form returns the *range* in O(log n); producing the explicit list is then O(k) for k matches, which is unavoidable.

### 7. Where the languages differ

| Task | C# | Python |
|---|---|---|
| lower_bound | no direct built-in for `T[]`; `List<T>.BinarySearch` returns *an* index — not a boundary | `bisect.bisect_left(a, x)` |
| upper_bound | none | `bisect.bisect_right(a, x)` (alias `bisect.bisect`) |
| Insert keeping order | `list.Insert(i, x)` after computing `i` | `bisect.insort_right(a, x)` / `insort_left` |
| Key-based search | custom comparer | `bisect_left(a, x, key=f)` (3.10+) |
| Count of a value | LINQ `Count()` is O(n) — use bounds | `a.count(x)` is O(n) — use `bisect_right - bisect_left` |

Both languages' built-ins rely on the same invariant; the .NET one just returns a different thing (see [Binary Search](<02_Binary_Search.md>)).

### 8. Cost, derived

Each of `lower_bound` and `upper_bound` halves the range once per iteration: **⌈log₂(n + 1)⌉ iterations**. Count, first and last therefore cost two searches → **O(log n)**. Compare with `list.count` / a scan: O(n).

### 9. Pitfalls

- Mixing the closed-range loop (`lo <= hi`) with the half-open updates (`hi = mid`) → infinite loop.
- Using `<=` where `<` is needed (or vice versa) → upper and lower bound swapped; verify with an input of all-equal elements.
- Treating `lower_bound == n` as found — you must check `a[i] == target` (it may mean "greater than all").
- Forgetting that the array must be sorted by the **same** comparer used in the search.
- Using `hi = n − 1` with half-open updates → never considers the last element.

### 10. 🎯 Interview kit

**30-second answer:** "I search for boundaries: lower_bound is the first index with a ≥ x, upper_bound the first with a > x. Then first = lower, last = upper−1, count = upper−lower, all in O(log n). They differ by `<` vs `<=` in one comparison."

**Likely follow-ups:**
- *How do you find where to insert 2.5?* → lower_bound(2.5) (equals upper_bound since absent).
- *Count elements in the range [a, b]?* → `upper_bound(b) − lower_bound(a)`.
- *Find the smallest value ≥ x? the largest value ≤ x?* → `a[lower_bound(x)]` and `a[upper_bound(x) − 1]` with bounds checks.
- *Generalise?* → binary search on a **monotone predicate**: find the first index where it turns true (also works on answer spaces, e.g. "minimum capacity such that …").

### 11. Check yourself

- [ ] State the half-open invariant for `lower_bound`.
- [ ] Derive `upper_bound` from `lower_bound` by changing one comparison.
- [ ] For `[3, 3, 3]` give `lower_bound`, `upper_bound` for targets 2, 3 and 4.
- [ ] Write count-of-values-in-range `[lo, hi]` using the two bounds.

**Where this connects:** [Binary Search](<../../Binary_Search.md>) · [Sorting](<../01_Sorting/_index.md>) (searching assumes the sorted order sorting produces) · [Time-space Trade-offs](<../../../Complexity_Analysis/Time-space_Trade-offs.md>)
<!-- explainer:end -->
