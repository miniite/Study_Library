---
id: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/02_Searching/02_Binary_Search"
level: 4
type: "concept"
topic: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/02_Searching"
---

# 2 · Binary Search

**L4** · [↑ Searching](<_index.md>) · Previous: [Linear Search](<01_Linear_Search.md>) · Next: [Binary Search with Duplicates](<03_Binary_Search_with_Duplicates.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** in a sorted array, compare with the middle element and discard the half that cannot contain the target — repeat until found or empty.

### 1. Problem and contract

| | |
|---|---|
| Input | an array sorted **ascending**, and a target |
| Output | the index of *an* element equal to the target, or **−1** |
| Precondition | sorted, with random access (arrays, not linked lists) |
| Extra space | O(1) iteratively |

If the array contains duplicates, *which* matching index you get is not specified — see the next note.

### 2. The invariant

> If the target is in the array, it is in `a[lo..hi]` (both ends inclusive).

- *Initialisation*: `lo = 0`, `hi = n − 1` covers everything.
- *Maintenance*: if `a[mid] < target`, then because the array is sorted, everything at or before `mid` is also `< target`, so the target can only be in `mid+1..hi`. Symmetrically for `>`.
- *Termination*: the range shrinks every iteration; when `lo > hi` the range is empty, so by the invariant the target is absent.

### 3. Decision rules

1. `lo = 0`, `hi = n − 1`.
2. While `lo ≤ hi`:
   1. `mid = lo + (hi − lo) / 2`.
   2. If `a[mid] == target` → return `mid`.
   3. If `a[mid] < target` → `lo = mid + 1`; else `hi = mid − 1`.
3. Return −1.

### 4. Traces on `[1, 3, 5, 7, 9, 11, 13]`

**Target 9 (found):**

| Step | lo | hi | mid | a[mid] | a[mid] vs 9 | Next |
|---|---|---|---|---|---|---|
| 1 | 0 | 6 | 3 | 7 | `<` | `lo = 4` |
| 2 | 4 | 6 | 5 | 11 | `>` | `hi = 4` |
| 3 | 4 | 4 | 4 | 9 | `==` | return 4 |

**Target 6 (absent):**

| Step | lo | hi | mid | a[mid] | a[mid] vs 6 | Next |
|---|---|---|---|---|---|---|
| 1 | 0 | 6 | 3 | 7 | `>` | `hi = 2` |
| 2 | 0 | 2 | 1 | 3 | `<` | `lo = 2` |
| 3 | 2 | 2 | 2 | 5 | `<` | `lo = 3` → `lo > hi`, stop, return −1 |

Observe that when the search fails, `lo` ends at **3** — exactly where 6 *would be inserted*. That fact is what [lower bound](<03_Binary_Search_with_Duplicates.md>) generalises.

### 5. Implementation

### C#

```csharp
public static int BinarySearch(int[] a, int target)
{
    int lo = 0, hi = a.Length - 1;
    while (lo <= hi)
    {
        int mid = lo + (hi - lo) / 2;      // not (lo + hi) / 2: can overflow
        if (a[mid] == target) return mid;
        if (a[mid] < target) lo = mid + 1;
        else hi = mid - 1;
    }
    return -1;
}
```

### Python

```python
def binary_search(a, target):
    """a must be ascending. Index of SOME element equal to target, or -1."""
    lo, hi = 0, len(a) - 1
    while lo <= hi:
        mid = lo + (hi - lo) // 2
        if a[mid] == target:
            return mid
        if a[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return -1
```

### Java
> _pending_

### JavaScript

```javascript
function binarySearch(a, target) {
  let lo = 0, hi = a.length - 1;
  while (lo <= hi) {
    const mid = lo + Math.floor((hi - lo) / 2);
    if (a[mid] === target) return mid;
    if (a[mid] < target) lo = mid + 1;
    else hi = mid - 1;
  }
  return -1;
}
```

> **JavaScript notes:** `(lo + hi) / 2` is *not* truncated: for `lo = 0, hi = 5` it is `2.5`, and `arr[2.5]` is `undefined` — a silent bug, not an error. Use `lo + Math.floor((hi - lo) / 2)`. The `>>> 1` shortcut is correct only below 2³². There is no built-in binary search.

### 6. The midpoint, and why `lo + (hi − lo) / 2`

`(lo + hi) / 2` is mathematically the same, but in a fixed-width integer language `lo + hi` can exceed `int.MaxValue` (2,147,483,647) when both are large; the sum wraps negative and `mid` becomes a negative index. The form `lo + (hi − lo) / 2` never exceeds `hi`. This is a real, long-lived bug that shipped in the JDK's `Arrays.binarySearch` until it was fixed.

| Language | `(lo + hi) / 2` | Fix needed? |
|---|---|---|
| C# | wraps silently (unless in a `checked` context) | yes |
| Python | exact big-integer arithmetic | no — but keep the safe form for consistency |
| JavaScript | float arithmetic, exact to 2⁵³ | no in practice; remember to `Math.floor` |

### 7. Two loop styles, one rule

| Style | Range | Loop | Update on `<` / `>=` |
|---|---|---|---|
| **Closed** `[lo, hi]` (above) | both ends inclusive | `while lo <= hi` | `lo = mid+1` / `hi = mid-1` |
| **Half-open** `[lo, hi)` | `hi` is one past the end | `while lo < hi` | `lo = mid+1` / `hi = mid` |

Pick one and never mix. The closed form is easiest for exact-match search; the half-open form is easiest for boundary searches (next note) because the answer is simply `lo` at the end.

### 8. Where the languages differ

| Task | C# | Python |
|---|---|---|
| Built-in | `Array.BinarySearch(a, x)` — returns index if found, else the **bitwise complement** (`~`) of the insertion index (always negative) | `bisect.bisect_left(a, x)` — returns the insertion index; you test `a[i] == x` yourself |
| Recover insertion point | `int i = Array.BinarySearch(a, x); if (i < 0) i = ~i;` | `i = bisect_left(a, x)` |
| Checking `-1` | `-1` is itself a valid built-in "not found, insert at 0" result (`~0`) — do not compare to `-1` only | n/a (own function returns `-1`) |
| Key function | pass an `IComparer<T>` | `bisect(a, x, key=...)` since 3.10 |

### 9. Cost, derived

Each step halves the candidate range: n → n/2 → n/4 → … → 1 → 0. That takes at most **⌊log₂ n⌋ + 1** iterations, so **O(log n)** time and O(1) space. For 1,000,000 elements: at most 20 comparisons; for 4 billion: 32.

The recursive version has the same time but O(log n) stack — prefer iteration.

### 10. Pitfalls

- Applying it to **unsorted** data — returns garbage with no error.
- `while lo < hi` with closed-range updates → misses the last remaining element (a one-element range is never tested).
- `lo = mid` or `hi = mid` in the closed form → infinite loop when `hi = lo + 1`.
- `(lo + hi) / 2` overflow in C#/Java on very large arrays.
- Comparing the result to `0` instead of `-1`.
- Searching descending data with an ascending comparison.

### 11. 🎯 Interview kit

**30-second answer:** "Binary search keeps an inclusive range that must contain the target, compares to the middle, and discards the half that can't. O(log n) time, O(1) space, requires sorted random-access data; I compute the midpoint as `lo + (hi-lo)/2` to avoid overflow."

**Likely follow-ups:**
- *Why does the loop condition use `<=`?* → the range `[lo, hi]` is inclusive, so a single element is still a candidate.
- *Recursive vs iterative?* → same time; iterative uses O(1) space.
- *Duplicates?* → search for a boundary: next note.
- *Search a rotated sorted array / find the peak?* → same invariant, different "which half is sorted / which side is rising" test.

### 12. Check yourself

- [ ] State the invariant and prove termination.
- [ ] Why does a failed search leave `lo` at the insertion point?
- [ ] How does `Array.BinarySearch` signal a miss, and how do you decode it?
- [ ] Write the half-open version and say what its loop condition is.

**Where this connects:** [Binary Search](<../../Binary_Search.md>) · [Binary Search Trees](<../../Binary_Search_Trees.md>) · Next → [Binary Search with Duplicates](<03_Binary_Search_with_Duplicates.md>)
<!-- explainer:end -->
