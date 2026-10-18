---
id: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/01_Sorting/01_Bubble_Sort"
level: 4
type: "concept"
topic: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/01_Sorting"
---

# 1 · Bubble Sort

**L4** · [↑ Sorting](<_index.md>) · Next: [Selection Sort](<02_Selection_Sort.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** repeatedly sweep the array swapping neighbours that are out of order; each sweep fixes the largest remaining value at the end.

### 1. Problem and contract

| | |
|---|---|
| Input | an array of values that can be compared with `<` / `>` |
| Output | the same array, ascending, sorted **in place** |
| Stable | yes — equal values are never swapped (strict `>`) |
| Extra space | O(1) |

### 2. The invariant

> After sweep **p** (counting from 1), the **p largest** values sit in the last **p** slots in their final order.

- *Initialisation*: before sweep 1, zero values are fixed — trivially true.
- *Maintenance*: a sweep carries the largest value of the unsorted prefix to its right end by swapping it past every smaller neighbour. That value is ≥ everything left of it, so it is final.
- *Termination*: after n−1 sweeps, n−1 values are final, so the last one is too.

This is why the inner loop can **shrink**: sweep p only needs to look at `n − p` elements, because the tail is already fixed.

### 3. Decision rules

1. For `pass = 1 … n−1`:
2. Set `swapped = false`.
3. For `i = 0 … n−1−pass`: if `a[i] > a[i+1]`, swap them and set `swapped = true`.
4. If `swapped` is still false, stop — nothing moved, so the array is sorted.

### 4. Trace on `[5, 2, 4, 1, 3]`

| Sweep | Comparisons | Swaps | Array after the sweep | Tail now final |
|---|---|---|---|---|
| 1 | 4 | 4 | `[2, 4, 1, 3, 5]` | `5` |
| 2 | 3 | 2 | `[2, 1, 3, 4, 5]` | `4, 5` |
| 3 | 2 | 1 | `[1, 2, 3, 4, 5]` | `3, 4, 5` |
| 4 | 1 | 0 | `[1, 2, 3, 4, 5]` | no swaps → stop |

Total swaps: 4 + 2 + 1 = **7**, which equals the number of *inversions* in the input (pairs out of order). Each adjacent swap removes exactly one inversion.

### 5. Implementation

### C#

```csharp
public static int[] BubbleSort(int[] a)
{
    int n = a.Length;
    for (int passNo = 0; passNo < n - 1; passNo++)
    {
        bool swapped = false;
        for (int i = 0; i < n - 1 - passNo; i++)
        {
            if (a[i] > a[i + 1])
            {
                (a[i], a[i + 1]) = (a[i + 1], a[i]);
                swapped = true;
            }
        }
        if (!swapped) break;
    }
    return a;
}
```

### Python

```python
def bubble_sort(a):
    n = len(a)
    for pass_no in range(n - 1):
        swapped = False
        # after pass_no passes, the last pass_no slots hold their final values
        for i in range(n - 1 - pass_no):
            if a[i] > a[i + 1]:
                a[i], a[i + 1] = a[i + 1], a[i]
                swapped = True
        if not swapped:          # a full pass without a swap => sorted
            break
    return a
```

### Java
> _pending_

### JavaScript

```javascript
function bubbleSort(a) {
  const n = a.length;
  for (let passNo = 0; passNo < n - 1; passNo++) {
    let swapped = false;
    for (let i = 0; i < n - 1 - passNo; i++) {
      if (a[i] > a[i + 1]) {
        [a[i], a[i + 1]] = [a[i + 1], a[i]];
        swapped = true;
      }
    }
    if (!swapped) break;
  }
  return a;
}
```

> **JavaScript notes:** Swap with destructuring `[a[i], a[j]] = [a[j], a[i]]` (engines usually avoid the temporary array). Comparison operators coerce types: the same code on strings sorts lexicographically, and `'10' > '9'` is `false`.

### 6. Why those two details matter

- **The `swapped` flag** changes the best case. Without it the algorithm always does n(n−1)/2 comparisons, even on sorted input. With it, a sorted array costs one sweep: n−1 comparisons, **O(n)**. Worst and average cases are unchanged.
- **The shrinking bound `n − 1 − passNo`** has two jobs. The `n − 1` keeps `a[i + 1]` in range (the last valid `i` is `n − 2`); a bound of `n` would read `a[n]` — `IndexOutOfRangeException` in C#, `IndexError` in Python. The `− passNo` is purely an optimisation: dropping it stays correct (it just re-compares the already-fixed tail) but does roughly twice the work.

### 7. Where the languages differ

| Point | C# | Python |
|---|---|---|
| Swap | tuple deconstruction `(a[i], a[j]) = (a[j], a[i])` | `a[i], a[j] = a[j], a[i]` |
| Loop upper bound | explicit `i < n - 1 - passNo` | `range(n - 1 - pass_no)` — end exclusive, so same count |
| Element type | fixed `int[]`; generic version needs `where T : IComparable<T>` | any mutually comparable type; mixed `int`/`str` raises `TypeError` at run time |
| Out-of-range | `IndexOutOfRangeException` | `IndexError` — **but** `a[-1]` silently wraps, so a negative index bug is *not* caught |

### 8. Cost, derived

- Comparisons in sweep p: n − p. Total worst: (n−1) + (n−2) + … + 1 = **n(n−1)/2 → O(n²)**.
- Swaps: exactly the number of inversions: 0 (sorted) to n(n−1)/2 (reversed).
- Best case with the flag: **n − 1 comparisons, 0 swaps → O(n)**.
- Space: O(1). Stable: only strictly greater neighbours swap.
- Practical note: bubble sort writes far more than selection sort (up to n²/2 swaps vs n−1), and it is slower than insertion sort on nearly sorted data by a constant factor. It is a teaching algorithm.

### 9. Pitfalls

- Using `>=` instead of `>` → equal values swap, losing stability, and the `swapped` flag is *always* true on arrays of equal values, so the early exit never fires.
- Putting `if (!swapped) break;` inside the inner loop → exits after the first comparison.
- Forgetting to reset `swapped = false` at the start of each pass → early exit never triggers after any swap.
- Python: an off-by-one that produces index `-1` (for example comparing `a[i - 1]` at `i = 0`) does **not** raise; it silently compares with the last element.

### 10. 🎯 Interview kit

**30-second answer:** "Bubble sort sweeps adjacent pairs, swapping out-of-order ones; after k sweeps the k largest are fixed at the end. O(n²) worst, O(n) best with an early-exit flag, O(1) space, stable."

**Likely follow-ups:**
- *How many swaps does it do?* → exactly the number of inversions.
- *Why is the inner loop `n − 1 − pass`?* → the tail is already final; skipping it halves the work.
- *Would you ever use it?* → only for teaching or tiny/nearly sorted data; insertion sort does the same job with fewer writes.

### 11. Check yourself

- [ ] Write the invariant from memory and prove maintenance in two sentences.
- [ ] Trace `[3, 1, 2]` and count comparisons and swaps.
- [ ] Explain what the `swapped` flag buys on a sorted input and on a reversed input.
- [ ] Why can swap count never be less than the inversion count?

**Where this connects:** [Sorting](<../../Sorting.md>) · [Sorting Algorithms](<../../Sorting_Algorithms.md>) · Next → [Selection Sort](<02_Selection_Sort.md>)
<!-- explainer:end -->
