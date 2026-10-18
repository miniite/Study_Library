---
id: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/01_Sorting/03_Insertion_Sort"
level: 4
type: "concept"
topic: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/01_Sorting"
---

# 3 · Insertion Sort

**L4** · [↑ Sorting](<_index.md>) · Previous: [Selection Sort](<02_Selection_Sort.md>) · Next: [Merge Sort](<04_Merge_Sort.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** keep a sorted prefix; take the next element, shift larger prefix elements one place right, and drop the element into the gap.

### 1. Problem and contract

| | |
|---|---|
| Input | an array of comparable values |
| Output | same array, ascending, **in place** |
| Stable | yes (shifts only while the neighbour is *strictly* greater) |
| Extra space | O(1) |
| Adaptive | yes — cost is proportional to n + inversions |

### 2. The invariant

> Before iteration **i**, `a[0..i-1]` contains the **original first i elements**, sorted ascending.

Unlike selection sort, the prefix is *not* final — later elements may still land inside it. What is guaranteed is that it is sorted.

- *Initialisation*: i = 1 — a one-element prefix is sorted.
- *Maintenance*: removing `key = a[i]`, shifting every prefix element greater than `key` one slot right, and writing `key` into the gap keeps the prefix sorted and now one longer.
- *Termination*: at i = n the prefix is the whole array.

### 3. Decision rules

1. For `i = 1 … n−1`:
2. Hold `key = a[i]`; set `j = i − 1`.
3. While `j ≥ 0` **and** `a[j] > key`: copy `a[j]` to `a[j+1]`, then `j = j − 1`.
4. Write `key` at `a[j+1]`.

The order of the two tests in step 3 matters: check `j ≥ 0` **first**, so `a[j]` is never read at index −1 (see Pitfalls).

### 4. Trace on `[5, 2, 4, 1, 3]`

| i | key | Elements shifted | Array after the insert |
|---|---|---|---|
| 1 | 2 | 1 (`5`) | `[2, 5, 4, 1, 3]` |
| 2 | 4 | 1 (`5`) | `[2, 4, 5, 1, 3]` |
| 3 | 1 | 3 (`5, 4, 2`) | `[1, 2, 4, 5, 3]` |
| 4 | 3 | 2 (`5, 4`) | `[1, 2, 3, 4, 5]` |

Total shifts 1 + 1 + 3 + 2 = **7 = the number of inversions** of the input. That identity is the whole cost analysis.

### 5. Implementation

### C#

```csharp
public static int[] InsertionSort(int[] a)
{
    for (int i = 1; i < a.Length; i++)
    {
        int key = a[i];
        int j = i - 1;
        while (j >= 0 && a[j] > key)
        {
            a[j + 1] = a[j];
            j--;
        }
        a[j + 1] = key;
    }
    return a;
}
```

### Python

```python
def insertion_sort(a):
    for i in range(1, len(a)):
        key = a[i]
        j = i - 1
        while j >= 0 and a[j] > key:     # strict '>' keeps equal keys in order => stable
            a[j + 1] = a[j]
            j -= 1
        a[j + 1] = key
    return a
```

### Java
> _pending_

### JavaScript

```javascript
function insertionSort(a) {
  for (let i = 1; i < a.length; i++) {
    const key = a[i];
    let j = i - 1;
    while (j >= 0 && a[j] > key) {
      a[j + 1] = a[j];
      j--;
    }
    a[j + 1] = key;
  }
  return a;
}
```

> **JavaScript notes:** `a[-1]` is `undefined` (not the last element as in Python), so `undefined > key` is `false` and a swapped condition order silently stops the loop instead of failing. Swap with destructuring `[a[i], a[j]] = [a[j], a[i]]` (engines usually avoid the temporary array). Comparison operators coerce types: the same code on strings sorts lexicographically, and `'10' > '9'` is `false`.

### 6. Three ways to write the inner loop — and which to prefer

All three produce the same result; they differ in clarity and constant factor.

| Style | Shape | Verdict |
|---|---|---|
| **While loop** (above) | `while j ≥ 0 && a[j] > key` shift; place after the loop | the standard form: no `break`, ends exactly when the position is found |
| **Double `for` with `break`** | `for j in i … 1`: if `a[j−1] > key` then `a[j] = a[j−1]` else `break`; then `a[j] = key` | same cost; needs an explicit `break` and a separate bounds test |
| **Built-ins** (Python only) | `key = a.pop(i)`, find the slot, `a.insert(j, key)` | reads naturally, but `pop(i)` and `insert(j, ·)` are each **O(n)** inside a list, so the constant is higher; fine for teaching, not for performance |

The double-`for` form, for completeness:

```python
for i in range(1, len(a)):
    key = a[i]
    for j in range(i, -1, -1):
        if j > 0 and a[j - 1] > key:
            a[j] = a[j - 1]
        else:
            a[j] = key
            break
```

A mnemonic for the while-loop form: **Pick, Hold, Shift, Insert**.

### 7. Where the languages differ

| Point | C# | Python |
|---|---|---|
| Short-circuit order | `j >= 0 && a[j] > key` — `&&` stops before indexing | `j >= 0 and a[j] > key` — same |
| What if the order is swapped | `IndexOutOfRangeException` at `a[-1]` | **no error**: `a[-1]` is the *last* element, silently comparing the wrong value |
| Moving a block | `Array.Copy` / `Span.CopyTo` can shift many slots with one call | slice assignment `a[j+1:i+1] = a[j:i]` shifts a block (O(i−j), implemented in C) |
| Library `Insert` | `List<T>.Insert(index, x)` is O(n) | `list.insert(index, x)` is O(n) |

### 8. Cost, derived

- Each shift removes exactly one inversion, and there is one comparison per shift plus at most one extra to stop. So: **comparisons ≈ n − 1 + inversions**, shifts = inversions.
- Sorted input: 0 inversions → n − 1 comparisons → **O(n)**.
- Reversed input: n(n−1)/2 inversions → **O(n²)**.
- Average over random permutations: half of the pairs are inversions → ≈ n²/4 → **O(n²)**.
- Space O(1), stable, online (can sort a stream as it arrives).
- Because it is so cheap on small or nearly sorted input, library sorts use it for short runs (Timsort's small runs, introsort's final pass).

> Binary insertion sort finds the slot with binary search (O(log n) comparisons per element) but still shifts O(n) elements, so total time stays O(n²).

### 9. Pitfalls

- Testing `a[j] > key` before `j >= 0` → out-of-range in C#, silent wrong comparison in Python.
- Using `>=` → equal keys are shifted past each other, losing stability and doing wasted work.
- Overwriting `a[i]` before saving it to `key`.
- Writing the key at `a[j]` instead of `a[j + 1]` after the while loop (`j` has stepped one past the slot).

### 10. 🎯 Interview kit

**30-second answer:** "Insertion sort grows a sorted prefix by inserting each next element: shift larger ones right, drop the key into the gap. O(n²) worst, O(n) on nearly sorted data, O(1) space, stable, online. Cost equals the number of inversions."

**Likely follow-ups:**
- *Why is it fast on nearly sorted data?* → few inversions, so few shifts.
- *How does it compare with bubble and selection?* → same worst case; far fewer writes than bubble, adaptive unlike selection.
- *Where is it used in production?* → small partitions inside hybrid sorts.

### 11. Check yourself

- [ ] State the invariant and explain why it is *not* "the prefix is final".
- [ ] Trace `[3, 1, 2]` and count shifts versus inversions.
- [ ] What breaks if the `while` conditions are swapped in C#? In Python?
- [ ] Why is the `pop`/`insert` version slower even though it has the same Big-O?

**Where this connects:** [Sorting](<../../Sorting.md>) · [Time-space Trade-offs](<../../../Complexity_Analysis/Time-space_Trade-offs.md>) · Next → [Merge Sort](<04_Merge_Sort.md>)
<!-- explainer:end -->
