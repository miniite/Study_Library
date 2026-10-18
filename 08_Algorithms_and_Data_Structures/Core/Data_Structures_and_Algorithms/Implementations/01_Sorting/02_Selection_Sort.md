---
id: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/01_Sorting/02_Selection_Sort"
level: 4
type: "concept"
topic: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/01_Sorting"
---

# 2 · Selection Sort

**L4** · [↑ Sorting](<_index.md>) · Previous: [Bubble Sort](<01_Bubble_Sort.md>) · Next: [Insertion Sort](<03_Insertion_Sort.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** find the smallest value in the unsorted part, swap it to the front of that part, and repeat.

### 1. Problem and contract

| | |
|---|---|
| Input | an array of comparable values |
| Output | same array, ascending, **in place** |
| Stable | **no** (the long-distance swap can jump an element over its equals) |
| Extra space | O(1) |
| Writes | at most **n − 1 swaps** — the fewest of the simple sorts |

### 2. The invariant

> Before iteration **i**, `a[0..i-1]` holds the **i smallest** values of the whole array, in ascending order, and they never move again.

- *Initialisation*: i = 0 — empty prefix.
- *Maintenance*: the minimum of `a[i..n-1]` is ≥ everything in the prefix (the prefix holds the smallest), so placing it at index i extends the prefix correctly.
- *Termination*: at i = n−1 one element remains and it is the largest; the loop can stop one step early.

### 3. Decision rules

1. For `i = 0 … n−2`:
2. Let `minIdx = i`.
3. For `j = i+1 … n−1`: if `a[j] < a[minIdx]`, set `minIdx = j`.
4. If `minIdx ≠ i`, swap `a[i]` and `a[minIdx]`.

### 4. Trace on `[5, 2, 4, 1, 3]`

| i | Index of minimum found | Array after the swap |
|---|---|---|
| 0 | 3 (value 1) | `[1, 2, 4, 5, 3]` |
| 1 | 1 (value 2, already in place) | `[1, 2, 4, 5, 3]` |
| 2 | 4 (value 3) | `[1, 2, 3, 5, 4]` |
| 3 | 4 (value 4) | `[1, 2, 3, 4, 5]` |

Note that iteration i = 0 moved `5` to index 3: it jumped over `2` and `4`. That long jump is where stability is lost.

### 5. Implementation

### C#

```csharp
public static int[] SelectionSort(int[] a)
{
    int n = a.Length;
    for (int i = 0; i < n - 1; i++)
    {
        int minIdx = i;
        for (int j = i + 1; j < n; j++)
            if (a[j] < a[minIdx]) minIdx = j;
        if (minIdx != i) (a[i], a[minIdx]) = (a[minIdx], a[i]);
    }
    return a;
}
```

### Python

```python
def selection_sort(a):
    n = len(a)
    for i in range(n - 1):
        min_idx = i
        for j in range(i + 1, n):
            if a[j] < a[min_idx]:
                min_idx = j
        if min_idx != i:
            a[i], a[min_idx] = a[min_idx], a[i]
    return a
```

### Java
> _pending_

### JavaScript

```javascript
function selectionSort(a) {
  const n = a.length;
  for (let i = 0; i < n - 1; i++) {
    let minIdx = i;
    for (let j = i + 1; j < n; j++) {
      if (a[j] < a[minIdx]) minIdx = j;
    }
    if (minIdx !== i) [a[i], a[minIdx]] = [a[minIdx], a[i]];
  }
  return a;
}
```

> **JavaScript notes:** Swap with destructuring `[a[i], a[j]] = [a[j], a[i]]` (engines usually avoid the temporary array). Comparison operators coerce types: the same code on strings sorts lexicographically, and `'10' > '9'` is `false`. `Math.min(...a.slice(i))` spreads the array into arguments, which fails for very large arrays.

### 6. Duplicates and the "built-in" version

The strict `<` in step 3 means that among equal minimums the **first** one is chosen. That is deterministic but still not stable, as the example shows:

| Input (`2ₐ`, `2_b` are equal values) | After iteration 0 |
|---|---|
| `[2ₐ, 2_b, 1]` | `[1, 2_b, 2ₐ]` — the two 2s changed order |

A shorter Python form uses the built-ins `min` and `index`:

```python
for i in range(len(a) - 1):
    m = min(a[i:])                 # O(n) copy + scan
    j = a.index(m, i)              # first occurrence at or after i
    a[i], a[j] = a[j], a[i]
```

It is the same algorithm, but `a[i:]` copies the suffix on every iteration, so the constant factor is worse and it allocates O(n) per step.

### 7. Where the languages differ

| Point | C# | Python |
|---|---|---|
| Finding the minimum | explicit loop (or `Enumerable.Min` — returns the value, not the index) | `min(a[i:])` returns a value; `min(range(i, n), key=a.__getitem__)` returns an index without copying |
| Swap when `minIdx == i` | tuple swap of an element with itself is harmless; the guard avoids a pointless write | same |
| Generic version | `where T : IComparable<T>` and `a[j].CompareTo(a[minIdx]) < 0` | works unchanged for any ordered type |

### 8. Cost, derived

- Comparisons: iteration i scans n−1−i elements, **always**, regardless of the input. Total n(n−1)/2 → **Θ(n²)** in best, average and worst cases. There is no early exit.
- Swaps: ≤ n−1 → **O(n)**.
- Space: O(1). Not stable. Not adaptive (does no less work on sorted input).

> When writes are expensive (flash memory, large records moved by value) selection sort's n−1 writes are its one genuine advantage.

### 9. Pitfalls

- Swapping inside the inner loop (every time a smaller value is seen) → still sorts, but turns O(n) swaps into O(n²) and is really a different (worse) algorithm.
- Looping the outer index to `n` instead of `n − 1` → harmless but wasted pass.
- Assuming it is stable because "it only swaps once per pass".

### 10. 🎯 Interview kit

**30-second answer:** "Selection sort picks the minimum of the unsorted suffix and swaps it into place. Always Θ(n²) comparisons, at most n−1 swaps, O(1) space, not stable."

**Likely follow-ups:**
- *Why not stable?* → the swap moves an element across others; show `[2,2,1]`.
- *Make it stable?* → shift elements right instead of swapping (that is insertion-like and costs O(n) writes per pass).
- *When is it the right choice?* → when the number of writes is the cost to minimise.

### 11. Check yourself

- [ ] State the invariant and say what it says about `a[i..n-1]`.
- [ ] Why does the algorithm do the same number of comparisons on sorted and reversed input?
- [ ] Produce a 3-element counter-example to stability.
- [ ] Why can the outer loop stop at `n − 2`?

**Where this connects:** [Sorting](<../../Sorting.md>) · [Heap (Priority Queue)](<../../Heap_(Priority_Queue).md>) (selection sort with a smarter "find the minimum" is heap sort) · Next → [Insertion Sort](<03_Insertion_Sort.md>)
<!-- explainer:end -->
