---
id: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/00_How_to_Read_These_Notes"
level: 4
type: "concept"
topic: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations"
---

# 0 · How to read these notes

**L4** · [↑ Series index](<_index.md>) · Next: [Sorting](<01_Sorting/_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** every algorithm note has the same shape — contract, invariant, rules, trace, code in each language, differences, cost — so you can compare algorithms and languages side by side.

### 1. The fixed layout

| Section | Question it answers |
|---|---|
| **Problem and contract** | What goes in, what comes out, is the input modified, are ties kept in order (stable)? |
| **The invariant** | What is *always true* at the start of each loop iteration? This is the logic. |
| **Decision rules** | The algorithm as numbered steps, with no language syntax. |
| **Trace table** | The same small input, one row per step, so you can check your own hand run. |
| **Implementation** | C#, Python and JavaScript (Java is reserved), same variable names and shape. |
| **Where the languages differ** | Only differences that change behaviour or correctness. |
| **Cost, derived** | Comparisons and moves counted from the invariant, not quoted. |
| **Pitfalls** | The bugs people actually write. |

### 2. Invariant, in thirty seconds

A **loop invariant** is a statement that is true before the loop starts, stays true after every iteration, and — combined with the loop's exit condition — proves the result is right. Writing the invariant first turns "try things until the tests pass" into three checkable claims:

1. **Initialisation** — it is true before the first iteration.
2. **Maintenance** — if it is true before an iteration, it is true after.
3. **Termination** — when the loop ends, the invariant plus the exit condition imply the goal.

Example (insertion sort): *"`a[0..i-1]` holds the original first `i` values in sorted order."* At `i = 1` it is a one-element prefix (true). Inserting `a[i]` into place keeps it true. At `i = n` the prefix is the whole array (done).

### 3. Reading a trace table

Pick the smallest input that exercises every branch. Run the rules by hand; every row records the *state after* one step. When your own code disagrees with the table, the first row where they differ is the bug.

### 4. Language differences that recur in this series

| Concern | C# (.NET 8) | Python 3 | Java *(reserved)* | JavaScript (Node) |
|---|---|---|---|---|
| Fixed array vs growable list | `int[]` (fixed) vs `List<int>` | `list` only | `int[]` vs `ArrayList` | `Array` |
| Integer overflow, e.g. `(lo+hi)/2` | wraps silently (unless `checked`) | impossible, ints are unbounded | wraps silently | exact only up to 2⁵³ |
| Integer division | `/` truncates toward 0 | `//` floors (differs for negatives) | `/` truncates | `/` is float division |
| Swap | tuple `(a, b) = (b, a)` or temp | `a, b = b, a` | temp variable | destructuring |
| Range bounds | `for (i = 0; i < n; i++)` | `range(n)` — end exclusive | like C# | like C# |
| Recursion depth | stack-bound (~1 MB main thread) | **1000 frames by default** | stack-bound | stack-bound |
| No reference | `null` | `None` | `null` | `null` / `undefined` |
| Sort in the standard library | `Array.Sort` — introsort, **not stable** | `sorted` / `list.sort` — Timsort, **stable** | `Arrays.sort` | `Array.prototype.sort` — stable |

### 5. How the code was verified

All listings live as runnable source (`_pipeline/dsa_code/python`, `.../csharp`, `.../js`). Both languages run the same classes of input and compare against the language's own sort/oracle. If a note says "stable" or "O(n log n)", that was either proven from the invariant or measured — never copied from memory.

### 6. Check yourself

- [ ] State the three obligations of a loop invariant.
- [ ] Why does `(lo + hi) / 2` need a different form in C# than in Python?
- [ ] Which Python feature has no safe equivalent in C#'s fixed arrays?
<!-- explainer:end -->
