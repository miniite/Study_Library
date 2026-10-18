---
id: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/01_Sorting/05_Quick_Sort"
level: 4
type: "concept"
topic: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/01_Sorting"
---

# 5 · Quick Sort

**L4–L5** · [↑ Sorting](<_index.md>) · Previous: [Merge Sort](<04_Merge_Sort.md>) · Next: [Choosing a Sort and the Built-ins](<06_Choosing_a_Sort_and_Built-ins.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** pick a pivot, rearrange so everything smaller is on its left and everything else on its right (the pivot is now final), then sort the two sides.

### 1. Problem and contract

| | |
|---|---|
| Input | an array of comparable values |
| Output | same array, ascending, **in place** |
| Stable | **no** — partitioning swaps across distances |
| Extra space | O(log n) stack (when the smaller side is processed first) |
| Time | expected O(n log n) with a random pivot; worst O(n²) |

### 2. The invariant

**Partition invariant** (Lomuto scheme, pivot parked at `a[hi]`). While scanning `j` from `lo` to `hi − 1`:

> `a[lo..i-1]` are all **< pivot**, `a[i..j-1]` are all **≥ pivot**, `a[j..hi-1]` are unexamined, `a[hi]` is the pivot.

When `j` reaches `hi`, swapping `a[i]` with `a[hi]` puts the pivot at index `i`: everything left is smaller, everything right is not. That slot is **final** — it never moves again.

**Recursion invariant:** after sorting `lo..i-1` and `i+1..hi`, the whole range is sorted, because the pivot separates them.

### 3. Decision rules

1. If `lo ≥ hi`, nothing to do.
2. Choose a pivot index at random in `lo..hi` and swap that element to `a[hi]`.
3. `i = lo`. For `j = lo … hi−1`: if `a[j] < pivot`, swap `a[i]` and `a[j]`, then `i++`.
4. Swap `a[i]` and `a[hi]`. The pivot is at `i`.
5. Sort `lo..i−1` and `i+1..hi`. (The listing below handles the *larger* side with a loop and the smaller side with a stack entry, so the stack stays O(log n).)

### 4. Trace on `[5, 2, 4, 1, 3]` (pivot = last element, for a repeatable hand run)

| Range | Pivot | Array after partition | Pivot's final index |
|---|---|---|---|
| `0..4` | 3 | `[2, 1, 3, 5, 4]` | 2 |
| `0..1` | 1 | `[1, 2, 3, 5, 4]` | 0 |
| `3..4` | 4 | `[1, 2, 3, 4, 5]` | 3 |

Each row fixes one value permanently. The ranges `1..1` and `4..4` have a single element and stop.

### 5. Implementation (random pivot, Lomuto partition, explicit stack)

### C#

```csharp
public static int[] QuickSort(int[] a, Random? rng = null)
{
    rng ??= Random.Shared;
    var stack = new Stack<(int Lo, int Hi)>();
    stack.Push((0, a.Length - 1));
    while (stack.Count > 0)
    {
        var (lo, hi) = stack.Pop();
        while (lo < hi)
        {
            int p = rng.Next(lo, hi + 1);       // upper bound is exclusive
            (a[p], a[hi]) = (a[hi], a[p]);
            int pivot = a[hi];
            int i = lo;
            for (int j = lo; j < hi; j++)
            {
                if (a[j] < pivot)
                {
                    (a[i], a[j]) = (a[j], a[i]);
                    i++;
                }
            }
            (a[i], a[hi]) = (a[hi], a[i]);
            if (i - lo < hi - i) { stack.Push((i + 1, hi)); hi = i - 1; }
            else { stack.Push((lo, i - 1)); lo = i + 1; }
        }
    }
    return a;
}
```

### Python

```python
def quick_sort(a, rng=None):
    """In place, Lomuto partition, random pivot (expected O(n log n))."""
    rng = rng or random
    # explicit stack, recurse on smaller side first => depth O(log n), no recursion limit issue
    stack = [(0, len(a) - 1)]
    while stack:
        lo, hi = stack.pop()
        while lo < hi:
            p = rng.randint(lo, hi)
            a[p], a[hi] = a[hi], a[p]
            pivot = a[hi]
            i = lo                        # a[lo..i-1] < pivot ; a[i..j-1] >= pivot
            for j in range(lo, hi):
                if a[j] < pivot:
                    a[i], a[j] = a[j], a[i]
                    i += 1
            a[i], a[hi] = a[hi], a[i]     # pivot lands in its final slot i
            if i - lo < hi - i:
                stack.append((i + 1, hi)); hi = i - 1
            else:
                stack.append((lo, i - 1)); lo = i + 1
    return a
```

(`import random` at the top of the file. Python's `randint` includes both ends; C#'s `Next(lo, hi + 1)` excludes the upper bound — hence the `+ 1`.)

### Java
> _pending_

### JavaScript

```javascript
function quickSort(a, rng = Math.random) {
  const stack = [[0, a.length - 1]];
  while (stack.length > 0) {
    let [lo, hi] = stack.pop();
    while (lo < hi) {
      const p = lo + Math.floor(rng() * (hi - lo + 1));   // random index in [lo, hi]
      [a[p], a[hi]] = [a[hi], a[p]];
      const pivot = a[hi];
      let i = lo;
      for (let j = lo; j < hi; j++) {
        if (a[j] < pivot) {
          [a[i], a[j]] = [a[j], a[i]];
          i++;
        }
      }
      [a[i], a[hi]] = [a[hi], a[i]];
      if (i - lo < hi - i) { stack.push([i + 1, hi]); hi = i - 1; }
      else { stack.push([lo, i - 1]); lo = i + 1; }
    }
  }
  return a;
}
```

> **JavaScript notes:** `Math.random()` cannot be seeded; inject the `rng` function (as the tests do with a small PRNG) for repeatable runs. A recursive version would hit the engine's stack limit (about 12,000 frames for a trivial function in Node 24, engine-dependent) — the explicit stack avoids it.

### 6. Why the pivot choice and the stack discipline matter

- **Sorted input + "last element" pivot**: every partition puts the pivot at the end, leaving a range of n−1 and an empty one. Depth n, work n + (n−1) + … = **O(n²)**, and with a recursive implementation, depth n will overflow Python's 1000-frame limit at around 1000 items (and the .NET stack at ~tens of thousands).
- **Random pivot** makes the bad split sequence astronomically unlikely for any fixed input: expected comparisons ≈ 1.39 n log₂ n.
- **Median-of-three** (first, middle, last) is the common deterministic improvement; it fixes sorted/reversed inputs but is not adversary-proof.
- **Many equal keys**: Lomuto with `<` sends all equal values to one side. An array of n equal values degrades to O(n²) *even with a random pivot*. Fix: **three-way partition** (`<`, `=`, `>`), which makes equal-key input O(n).
- **Smaller side first, loop on the larger**: depth is bounded by log₂ n because each pushed range is at most half the current one.

### 7. Where the languages differ

| Point | C# | Python |
|---|---|---|
| Random source | `Random.Shared` (thread-safe, .NET 6+); `Next(lo, hi+1)` | `random.randint(lo, hi)` — inclusive |
| Deep recursion | stack ~1 MB; recursive version overflows (`StackOverflowException`, **not catchable**) on adversarial input | `RecursionError` at depth 1000 (catchable, but still a failure) |
| Tuples on a stack | `Stack<(int Lo, int Hi)>` value tuples — no allocation per entry | list of tuples — one small object each |
| Library | `Array.Sort` = introsort (quick sort that falls back to heap sort at depth 2·log n, insertion sort for ≤16 items) | `sorted` is Timsort, not quick sort |

### 8. Cost, derived

- Partition of a range of size m: exactly **m − 1 comparisons** with the pivot.
- Balanced splits (≈ half each): T(n) = 2T(n/2) + n → **Θ(n log n)**.
- Fully unbalanced splits: T(n) = T(n−1) + n → **Θ(n²)**.
- Random pivot: every pair of values is compared at most once and values *i < j* are compared with probability 2/(j − i + 1) → expected ≈ **2 n ln n ≈ 1.39 n log₂ n** comparisons.
- Space: O(log n) with smaller-side-first, O(n) worst case without it.
- Not stable; in-place; cache-friendly (sequential scans) — the main reason it beats merge sort in practice.

### 9. Pitfalls

- Partitioning without parking the pivot first, then losing it during swaps.
- Recursing on `lo..i` instead of `lo..i−1` (the pivot is final) → infinite recursion when the pivot lands at `hi`.
- Always choosing `a[hi]` / `a[lo]` → quadratic on sorted input.
- Believing quick sort is stable, or in-place with O(1) space (the stack is O(log n)).
- C#: `rng.Next(lo, hi)` forgetting that the upper bound is exclusive → the last element is never chosen as pivot, harmless to correctness but a silent bias.

### 10. 🎯 Interview kit

**30-second answer:** "Quick sort partitions around a pivot so the pivot lands in its final slot, then sorts each side. Expected O(n log n) with a random pivot, worst O(n²), in place, O(log n) stack, not stable. It's the fastest general in-memory sort because it scans memory sequentially."

**Likely follow-ups:**
- *How do you avoid the worst case?* → random or median-of-three pivot; fall back to heap sort (introsort).
- *What about duplicates?* → three-way partition.
- *Lomuto vs Hoare?* → Hoare does ~3× fewer swaps and scans from both ends; Lomuto is simpler and has the cleaner invariant.
- *Quick select?* → recurse into only the side containing the k-th index → expected O(n).

### 11. Check yourself

- [ ] State the partition invariant and say what `i` means at the end.
- [ ] Construct an input that makes the "last element" pivot do n²/2 comparisons.
- [ ] Why does a random pivot not help for an array of identical values with Lomuto?
- [ ] Why is the stack depth O(log n) when the smaller side is pushed and the larger is looped on?

**Where this connects:** [Sorting Algorithms](<../../Sorting_Algorithms.md>) · [Recursion vs Explicit Stack](<../../Recursion_vs_Explicit_Stack.md>) · Next → [Choosing a Sort and the Built-ins](<06_Choosing_a_Sort_and_Built-ins.md>)
<!-- explainer:end -->
