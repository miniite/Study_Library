---
id: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/02_Searching/01_Linear_Search"
level: 4
type: "concept"
topic: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/02_Searching"
---

# 1 · Linear Search

**L4** · [↑ Searching](<_index.md>) · Next: [Binary Search](<02_Binary_Search.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** look at each element in order until you find the target or run out of elements.

### 1. Problem and contract

| | |
|---|---|
| Input | any sequence (sorted or not) and a target value |
| Output | the index of the **first** element equal to the target, or **−1** |
| Modifies input | no |
| Extra space | O(1) |

### 2. The invariant

> Before testing index **i**, the target does **not** occur in `a[0..i-1]`.

- *Initialisation*: `i = 0` — empty prefix.
- *Maintenance*: if `a[i] ≠ target`, the prefix `a[0..i]` still contains no target.
- *Termination*: either a match at `i` (and by the invariant it is the **first**), or `i = n` and the target is absent from the whole array.

### 3. Decision rules

1. For `i = 0 … n−1`: if `a[i] == target`, return `i`.
2. Return −1.

### 4. Trace: target `9` in `[4, 8, 9, 2, 9]`

| i | a[i] | equals 9? |
|---|---|---|
| 0 | 4 | no |
| 1 | 8 | no |
| 2 | 9 | **yes → return 2** |

Index 4 also holds a 9 but is never examined: the algorithm returns the first match.

### 5. Implementation

### C#

```csharp
public static int LinearSearch(int[] a, int target)
{
    for (int i = 0; i < a.Length; i++)
        if (a[i] == target) return i;
    return -1;
}
```

### Python

```python
def linear_search(a, target):
    """Index of the first element equal to target, or -1."""
    for i in range(len(a)):
        if a[i] == target:
            return i
    return -1
```

### Java
> _pending_

### JavaScript

```javascript
function linearSearch(a, target) {
  for (let i = 0; i < a.length; i++) {
    if (a[i] === target) return i;
  }
  return -1;
}
```

> **JavaScript notes:** `indexOf` uses strict equality and never finds `NaN`; `includes` does. `arr.find` / `findIndex` take a predicate and return `undefined` / `-1`.

### 6. Variants worth knowing

- **Sentinel search**: put the target in the last slot (after saving the real last element) so the loop needs no bounds test — one comparison per element instead of two. It matters only in low-level code; in C# and Python the bounds check is handled for you.
- **Search with a predicate**: replace `a[i] == target` with `test(a[i])` — "first element satisfying a condition". This is what `FindIndex` / `next(...)` do.
- **Search a sorted array**: you can stop early when `a[i] > target`; still O(n) worst case — use binary search instead.
- **Self-organising lists**: move a found item toward the front so frequent items become cheap (move-to-front). Useful when access is heavily skewed.

### 7. Where the languages differ

| Task | C# | Python |
|---|---|---|
| Index of first match | `Array.IndexOf(a, x)` · `list.IndexOf(x)` — returns −1 if absent | `a.index(x)` — **raises `ValueError`** if absent |
| Membership only | `Array.Exists` / `list.Contains(x)` | `x in a` |
| First match for a condition | `Array.FindIndex(a, p)` · LINQ `FirstOrDefault` | `next((i for i, v in enumerate(a) if p(v)), -1)` |
| Fast membership repeated many times | `HashSet<T>.Contains` — O(1) average | `x in some_set` — O(1) average |
| Equality used | `EqualityComparer<T>.Default` (ordinal for `string`) | `==` — `1 == 1.0` and `True == 1` are all true |

### 8. Cost, derived

- Best: target at index 0 → **1 comparison**, O(1).
- Worst: absent or last → **n comparisons**, O(n).
- Average (target present, uniformly placed): **(n + 1) / 2** comparisons → O(n).
- When you will search the same data many times, pay O(n log n) once to sort and use binary search, or O(n) once to build a hash set; each later query becomes O(log n) / O(1). Break-even is roughly after log n queries.

### 9. Pitfalls

- Returning `0` for "not found" — index 0 is a valid position. Use −1 (or an `Optional`/nullable).
- Python `a.index(x)` on a missing value raises instead of returning −1; guard with `in` or `try/except`.
- Comparing floats with `==` after arithmetic — search by tolerance instead.
- Using linear search inside a loop over another list → accidental O(n·m); build a set or dict.

### 10. 🎯 Interview kit

**30-second answer:** "Scan left to right and return the first match. O(n) time, O(1) space, no ordering required. If I will query repeatedly I would sort once and binary-search, or build a hash set."

**Likely follow-ups:**
- *Best/worst/average case?* → 1 / n / (n+1)/2 comparisons.
- *How does a sentinel help?* → removes the bounds test from the loop.
- *Why not always binary search?* → needs sorted data and random access; sorting costs O(n log n).

### 11. Check yourself

- [ ] State the invariant and use it to justify "first match".
- [ ] Why is average cost (n+1)/2 and not n/2?
- [ ] Rewrite the loop as "first element greater than 10".
- [ ] After how many queries does sorting + binary search beat repeated linear search on 1,000 items?

**Where this connects:** [Time-space Trade-offs](<../../../Complexity_Analysis/Time-space_Trade-offs.md>) · [Set Operation Complexity](<../../../Complexity_Analysis/Set_Operation_Complexity.md>) · Next → [Binary Search](<02_Binary_Search.md>)
<!-- explainer:end -->
