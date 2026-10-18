---
id: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/01_Sorting/06_Choosing_a_Sort_and_Built-ins"
level: 4
type: "concept"
topic: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/01_Sorting"
---

# 6 · Choosing a Sort and the Built-ins

**L4** · [↑ Sorting](<_index.md>) · Previous: [Quick Sort](<05_Quick_Sort.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** in real code call the library sort; know the five hand-written algorithms to understand its guarantees — stability, worst case, memory — and to choose when the library does not fit.

### 1. Side by side

| | Bubble | Selection | Insertion | Merge | Quick |
|---|---|---|---|---|---|
| Best | O(n) (flag) | Θ(n²) | O(n) | Θ(n log n) | Θ(n log n) |
| Average | O(n²) | Θ(n²) | O(n²) | Θ(n log n) | Θ(n log n) |
| Worst | O(n²) | Θ(n²) | O(n²) | Θ(n log n) | O(n²) |
| Extra space | O(1) | O(1) | O(1) | O(n) | O(log n) |
| Stable | yes | no | yes | yes | no |
| Writes | up to n²/2 swaps | ≤ n−1 swaps | = inversions | n log n | ≈ n log n / 3 swaps |
| Adaptive (faster on nearly sorted) | with flag | no | **yes** | no | no |
| Online (accepts a stream) | no | no | **yes** | no | no |

### 2. Decision table

| Situation | Pick | Why |
|---|---|---|
| ≤ ~20 elements, or a nearly sorted array | insertion sort | no overhead; cost ≈ n + inversions |
| General in-memory, order of equal items matters | stable library sort (`sorted`, `OrderBy`, `List.Sort` + tie-breaker) | stability is guaranteed |
| General in-memory, stability irrelevant, primitives | library sort (`Array.Sort`, `sorted`) | already a tuned hybrid |
| Must guarantee O(n log n) and may use O(n) space | merge sort | no bad inputs |
| Linked list | merge sort | relinking nodes, no random access needed |
| Data larger than memory | external merge sort | sequential run merges |
| Writes are very expensive | selection sort | ≤ n−1 writes |
| Keys are small integers / bounded range | counting or radix sort | beats comparison lower bound Ω(n log n) |

### 3. What the standard libraries actually run

| Library call | Algorithm | Stable? | Notes |
|---|---|---|---|
| C# `Array.Sort`, `List<T>.Sort` | **introsort**: quick sort, heap sort when recursion gets too deep, insertion sort on small ranges | **No** | worst case O(n log n) guaranteed; sorts in place |
| C# `Enumerable.OrderBy` (LINQ) | stable merge-style sort over a key array | **Yes** | allocates; `ThenBy` for secondary keys |
| Python `list.sort()` / `sorted()` | **Timsort**: finds existing ascending/descending runs, extends short runs with binary insertion sort, merges runs with galloping | **Yes** | O(n) on already-sorted input; `key=` computes each key once |
| Java `Arrays.sort(int[])` | dual-pivot quick sort | no (primitives) | *(reserved — verify when the Java part is written)* |
| JavaScript `Array.prototype.sort` | engine-defined, stable since ES2019 | yes | default comparator sorts as **strings** (`[10, 9, 1]` → `[1, 10, 9]`) |

### 4. The same task in both languages

Sort people by age, keeping the original order among equal ages:

```csharp
// C# — LINQ is stable; Array.Sort/List.Sort are not
var byAge = people.OrderBy(p => p.Age).ToList();

// In-place with List.Sort needs the original index as a tie-breaker
var indexed = people.Select((p, idx) => (p, idx)).ToList();
indexed.Sort((x, y) => x.p.Age != y.p.Age ? x.p.Age.CompareTo(y.p.Age) : x.idx.CompareTo(y.idx));
```

```python
# Python — stable by specification
people.sort(key=lambda p: p.age)               # in place
by_age = sorted(people, key=lambda p: p.age)   # new list
by_age_desc = sorted(people, key=lambda p: p.age, reverse=True)   # still stable
```

### 5. Stability, shown

Sort `[(2,'a'), (1,'x'), (2,'b'), (1,'y')]` by the number only:

| Algorithm | Result |
|---|---|
| Stable (insertion / merge / Timsort / LINQ) | `[(1,'x'), (1,'y'), (2,'a'), (2,'b')]` |
| Unstable (quick / selection / `Array.Sort`) | may give `[(1,'y'), (1,'x'), (2,'b'), (2,'a')]` — the result is *allowed* to differ |

Why it matters: sort by *city*, then stable-sort by *name* gives "name order within each city" only if the second sort is stable. Multi-key sorts are built this way (stable sort per key, least significant key first).

### 6. Common library traps

- **C# `Array.Sort` and equal keys** — assuming input order is preserved. It is not guaranteed.
- **Comparator not consistent** — a comparator that returns `a.X - b.X` overflows for large/small `int` values and corrupts the order; use `CompareTo`. In Python use `key=` rather than a comparison function (`functools.cmp_to_key` exists but is slower).
- **Python `list.sort()` returns `None`** — `x = a.sort()` loses the data; use `sorted(a)` for a copy.
- **Default string ordering** — C# `string.CompareTo` is culture-sensitive; use `StringComparer.Ordinal` for byte-wise order. Python compares code points.
- **JavaScript default sort is lexicographic** (for the reserved JS section).
- **Sorting a `float` array containing NaN** — comparisons with NaN are false, so the result is unspecified; filter NaNs first.

### 7. 🎯 Interview kit

**30-second answer:** "I'd use the library sort: Timsort in Python (stable, O(n) on sorted data), introsort in .NET's `Array.Sort` (not stable, guaranteed O(n log n)), LINQ's `OrderBy` when I need stability. By hand: insertion for tiny/nearly sorted, merge for stable guaranteed bounds, quick for speed."

**Likely follow-ups:**
- *Lower bound for comparison sorts?* → Ω(n log n): n! outcomes need log₂(n!) comparisons.
- *Why is Python's sort stable but .NET's not?* → design choices; Python guarantees it (it enables multi-pass key sorting), .NET trades it for in-place introsort.
- *When can you beat n log n?* → counting / radix / bucket sort on bounded keys.

### 8. Check yourself

- [ ] Fill the comparison table from memory for all five algorithms.
- [ ] Explain how to get a stable sort out of `Array.Sort`.
- [ ] Why does Timsort take O(n) on sorted input but introsort does not?
- [ ] Pick a sort for: 10 items; 10 million items needing stability; a linked list; 1 million ages 0–120.

**Where this connects:** [Sorting](<../../Sorting.md>) · [Counting and Radix Sort](<../../Counting_and_Radix_Sort.md>) · [Sorting Cost in Services](<../../../Complexity_Analysis/Sorting_Cost_in_Services.md>) · [Big-O vs Constant Factors](<../../../Complexity_Analysis/Big-O_vs_Constant_Factors.md>)
<!-- explainer:end -->
