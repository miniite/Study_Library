---
id: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/01_Sorting/04_Merge_Sort"
level: 4
type: "concept"
topic: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/01_Sorting"
---

# 4 · Merge Sort

**L4–L5** · [↑ Sorting](<_index.md>) · Previous: [Insertion Sort](<03_Insertion_Sort.md>) · Next: [Quick Sort](<05_Quick_Sort.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** split the array in half, sort each half recursively, then merge the two sorted halves by repeatedly taking the smaller front element.

### 1. Problem and contract

| | |
|---|---|
| Input | an array of comparable values |
| Output | ascending order (the version below writes the result back into the same array) |
| Stable | yes — on a tie the **left** element is taken first |
| Extra space | O(n) buffer + O(log n) recursion stack |
| Time | Θ(n log n) in **every** case |

### 2. The invariant (two of them)

**Recursion invariant:** `MergeSort(a, lo, hi)` leaves `a[lo..hi]` sorted and touches nothing outside it. Base case: a range of 0 or 1 elements is already sorted.

**Merge invariant:** while merging, the output buffer `buf[lo..k-1]` holds the **k − lo smallest** elements of the two runs in order, and `a[i]`, `a[j]` are the smallest values not yet taken. So the smaller of the two fronts is always the next output value.

### 3. Decision rules

1. If the range has 0 or 1 element, return.
2. `mid = lo + (hi − lo) / 2`.
3. Sort `lo..mid`, then sort `mid+1..hi`.
4. **Merge:** while both runs have elements, copy the smaller front into the buffer (`<=` → left on ties). Copy whatever is left of either run. Copy the buffer back to `a[lo..hi]`.

### 4. Call trace on `[5, 2, 4, 1, 3]`

```
split a[0..4] = [5, 2, 4, 1, 3]
  split a[0..2] = [5, 2, 4]
    split a[0..1] = [5, 2]
    merge [5] + [2]      -> [2, 5]
  merge [2, 5] + [4]     -> [2, 4, 5]
  split a[3..4] = [1, 3]
  merge [1] + [3]        -> [1, 3]
merge [2, 4, 5] + [1, 3] -> [1, 2, 3, 4, 5]
```

Reading the trace: the recursion goes *down the left side first*; no merge happens until the two smallest ranges have been sorted. The stack never holds more than ⌈log₂ n⌉ + 1 split frames.

### 5. Implementation (index based, one reusable buffer)

### C#

```csharp
public static int[] MergeSort(int[] a)
{
    if (a.Length > 1)
    {
        var buf = new int[a.Length];
        MergeSort(a, buf, 0, a.Length - 1);
    }
    return a;
}

private static void MergeSort(int[] a, int[] buf, int lo, int hi)
{
    if (lo >= hi) return;
    int mid = lo + (hi - lo) / 2;           // not (lo + hi) / 2: that can overflow int
    MergeSort(a, buf, lo, mid);
    MergeSort(a, buf, mid + 1, hi);
    Merge(a, buf, lo, mid, hi);
}

private static void Merge(int[] a, int[] buf, int lo, int mid, int hi)
{
    int i = lo, j = mid + 1, k = lo;
    while (i <= mid && j <= hi)
        buf[k++] = a[i] <= a[j] ? a[i++] : a[j++];   // '<=' => stable
    while (i <= mid) buf[k++] = a[i++];
    while (j <= hi) buf[k++] = a[j++];
    Array.Copy(buf, lo, a, lo, hi - lo + 1);
}
```

### Python

```python
def merge_sort(a):
    """Top-down, index based, one reusable buffer. Sorts a[0..n-1] in place."""
    if len(a) > 1:
        buf = [None] * len(a)
        _merge_sort(a, buf, 0, len(a) - 1)
    return a


def _merge_sort(a, buf, lo, hi):
    if lo >= hi:
        return
    mid = lo + (hi - lo) // 2
    _merge_sort(a, buf, lo, mid)
    _merge_sort(a, buf, mid + 1, hi)
    _merge(a, buf, lo, mid, hi)


def _merge(a, buf, lo, mid, hi):
    i, j, k = lo, mid + 1, lo
    while i <= mid and j <= hi:
        if a[i] <= a[j]:                 # '<=' takes the left one on ties => stable
            buf[k] = a[i]; i += 1
        else:
            buf[k] = a[j]; j += 1
        k += 1
    while i <= mid:
        buf[k] = a[i]; i += 1; k += 1
    while j <= hi:
        buf[k] = a[j]; j += 1; k += 1
    a[lo:hi + 1] = buf[lo:hi + 1]
```

### Java
> _pending_

### JavaScript

```javascript
function mergeSort(a) {
  if (a.length > 1) {
    const buf = new Array(a.length);
    mergeSortRange(a, buf, 0, a.length - 1);
  }
  return a;
}

function mergeSortRange(a, buf, lo, hi) {
  if (lo >= hi) return;
  const mid = lo + Math.floor((hi - lo) / 2);   // '/' is float division in JS
  mergeSortRange(a, buf, lo, mid);
  mergeSortRange(a, buf, mid + 1, hi);
  merge(a, buf, lo, mid, hi);
}

function merge(a, buf, lo, mid, hi) {
  let i = lo, j = mid + 1, k = lo;
  while (i <= mid && j <= hi) {
    buf[k++] = a[i] <= a[j] ? a[i++] : a[j++];   // '<=' => stable
  }
  while (i <= mid) buf[k++] = a[i++];
  while (j <= hi) buf[k++] = a[j++];
  for (let t = lo; t <= hi; t++) a[t] = buf[t];
}
```

> **JavaScript notes:** `/` is float division, so the midpoint needs `Math.floor` (`(lo + hi) / 2` can be fractional). Integer overflow is not a concern until 2⁵³. `Array.prototype.sort` is stable since ES2019, but its default comparator sorts as **strings** (`[10, 9, 1].sort()` gives `[1, 10, 9]`) — always pass `(a, b) => a - b`.

### 6. The slicing variant (Python) and why the index version wins

```python
def merge_sort_slicing(a):
    """Functional variant: returns a NEW list."""
    if len(a) <= 1:
        return a[:]
    mid = len(a) // 2
    left, right = merge_sort_slicing(a[:mid]), merge_sort_slicing(a[mid:])
    out, i, j = [], 0, 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            out.append(left[i]); i += 1
        else:
            out.append(right[j]); j += 1
    out.extend(left[i:]); out.extend(right[j:])
    return out
```

| Aspect | Index based (one buffer) | Slicing based |
|---|---|---|
| Sorts | in place (result copied back) | returns a new list; input untouched |
| Extra allocation | one buffer of n | a new list for every slice and every merge result |
| Total copying | O(n) per level → n log n element moves, no extra allocation per call | O(n) slice copies per level **plus** merge output, plus garbage-collector churn |
| Big-O time | Θ(n log n) | Θ(n log n) — slicing adds a constant factor, not a new order |
| Error risk | off-by-one in `lo/mid/hi` | low; bounds handled by slice semantics |
| Best for | large inputs, memory-aware code | short code, immutability, teaching |

### 7. Where the languages differ

| Point | C# | Python |
|---|---|---|
| Midpoint | `lo + (hi - lo) / 2` — `(lo + hi) / 2` can overflow `int` for arrays beyond ~1.07 billion elements | `(lo + hi) // 2` is safe (no overflow), but keep the same form so the two files diff cleanly |
| Block copy | `Array.Copy` (memcpy-like) | slice assignment `a[lo:hi+1] = buf[lo:hi+1]` |
| Recursion depth | ⌈log₂ n⌉ frames — safe | ⌈log₂ n⌉ frames — safe, far below Python's 1000 limit even for millions of items |
| Typed buffer | `new int[n]` | `[None] * n` — untyped slots |
| Library | `Enumerable.OrderBy` is a stable merge-style sort; `Array.Sort` is not stable | `sorted` / `list.sort` is Timsort — a merge-sort hybrid, stable |

### 8. Cost, derived

- The recursion tree has ⌈log₂ n⌉ levels. At each level the merges together touch each element once → **n comparisons/moves per level**.
- Total: **Θ(n log n)** best, average and worst. The input order does not change how the halves split.
- A merge of runs of length p and q does between min(p, q) and p + q − 1 comparisons.
- Space: the buffer is O(n); the call stack is O(log n). It is **not** an in-place sort.
- Counting inversions: during a merge, taking an element from the right run while *r* elements remain in the left run reveals exactly *r* inversions — see [Merge Sort and Counting Inversions](<../../Merge_Sort_and_Counting_Inversions.md>).

### 9. Pitfalls

- `<` instead of `<=` in the merge → still sorted, but equal elements from the right run jump ahead — stability lost.
- Copying the buffer back for the whole array each merge instead of `lo..hi` → turns Θ(n log n) into Θ(n²).
- Allocating a fresh buffer in every `Merge` call → correct but far slower (allocator + GC).
- `mid = (lo + hi) / 2` in C#/Java on very large arrays → overflow → negative `mid`.
- Recursing on `lo..mid` and `mid..hi` (overlapping) → infinite recursion on two elements.

### 10. 🎯 Interview kit

**30-second answer:** "Merge sort splits in half, sorts each half, then merges with two pointers. Θ(n log n) always, stable, but O(n) extra space. It's the sort of choice for linked lists and for external (disk) sorting."

**Likely follow-ups:**
- *Why n log n?* → log n levels, each does linear merge work.
- *Why is it good for linked lists?* → merging only relinks nodes (O(1) extra space) and the split uses fast/slow pointers; there is no random-access cost.
- *Why not always use it?* → O(n) buffer and cache-unfriendly versus in-place quick sort.
- *Can it be bottom-up?* → yes: merge runs of width 1, 2, 4, … with no recursion.

### 11. Check yourself

- [ ] State both invariants and say which one makes the result stable.
- [ ] Redraw the call trace for `[4, 2, 1, 3]` and count comparisons.
- [ ] How many levels does the tree for 1,000,000 elements have?
- [ ] Why does the slicing version allocate more but have the same Big-O?

**Where this connects:** [Sorting Linked Lists](<../../../Complexity_Analysis/Sorting_Linked_Lists.md>) · [Merge Sort and Counting Inversions](<../../Merge_Sort_and_Counting_Inversions.md>) · [Recursion](<../../Recursion.md>) · Next → [Quick Sort](<05_Quick_Sort.md>)
<!-- explainer:end -->
