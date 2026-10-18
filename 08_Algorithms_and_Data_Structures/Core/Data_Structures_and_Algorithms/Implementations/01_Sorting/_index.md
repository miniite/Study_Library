---
id: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/01_Sorting"
level: 4
type: "topic"
topic: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations"
---

# Sorting — C#, Python and JavaScript

**L4 Part** · 6 notes · [↑ Implementations](<../_index.md>)

<!-- explainer:start -->
## 📚 Sorting, from simple to practical

> *Put the elements in order — and know which algorithm to pick, why it works, and what the library already gives you.*

Five algorithms, each defined by **what it keeps true after every step**:

| Algorithm | Invariant after each outer step | Worst | Best | Extra space | Stable |
|---|---|---|---|---|---|
| Bubble | the last *k* slots hold the *k* largest, in place | O(n²) | O(n)\* | O(1) | yes |
| Selection | the first *k* slots hold the *k* smallest, in place | O(n²) | O(n²) | O(1) | no |
| Insertion | the first *k* slots are the original first *k*, sorted | O(n²) | O(n) | O(1) | yes |
| Merge | each half is sorted before they are combined | O(n log n) | O(n log n) | O(n) | yes |
| Quick | the pivot is at its final slot; smaller left, larger right | O(n²), expected O(n log n) | O(n log n) | O(log n) | no |

\* with the early-exit flag.

### Reading order

| # | Note | What you get |
|---|---|---|
| 1 | [Bubble Sort](<01_Bubble_Sort.md>) | invariant, the early-exit flag, why the inner bound shrinks |
| 2 | [Selection Sort](<02_Selection_Sort.md>) | minimum-first, swap count = n−1, why it is unstable |
| 3 | [Insertion Sort](<03_Insertion_Sort.md>) | shift-and-place, loop styles compared, cost = inversions |
| 4 | [Merge Sort](<04_Merge_Sort.md>) | divide, merge, index-based vs slicing, call trace |
| 5 | [Quick Sort](<05_Quick_Sort.md>) | partition, pivot choice, worst case, recursion depth |
| 6 | [Choosing a Sort and the Built-ins](<06_Choosing_a_Sort_and_Built-ins.md>) | decision table, `Array.Sort` vs `sorted`, stability traps |

**30-second answer:** "O(n²) sorts are for small or nearly sorted data; merge sort is the stable O(n log n) option at O(n) space; quick sort is the fastest in practice but unstable with an O(n²) worst case; in real code call the library sort."

**Where this connects:** [Sorting](<../../Sorting.md>) · [Sorting Algorithms](<../../Sorting_Algorithms.md>) · [Counting and Radix Sort](<../../Counting_and_Radix_Sort.md>) · [Merge Sort and Counting Inversions](<../../Merge_Sort_and_Counting_Inversions.md>)
<!-- explainer:end -->
