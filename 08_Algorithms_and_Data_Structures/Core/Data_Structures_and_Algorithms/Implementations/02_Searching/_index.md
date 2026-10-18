---
id: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/02_Searching"
level: 4
type: "topic"
topic: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations"
---

# Searching — C# and Python

**L4 Part** · 3 notes · [↑ Implementations](<../_index.md>)

<!-- explainer:start -->
## 📚 Searching: from "look at everything" to "halve the problem"

> *Find a value, or find where it would go — and know exactly which index you get back when there are duplicates.*

| # | Note | Requires sorted input? | Cost | What you get |
|---|---|---|---|---|
| 1 | [Linear Search](<01_Linear_Search.md>) | no | O(n) | the baseline, sentinel trick, library equivalents |
| 2 | [Binary Search](<02_Binary_Search.md>) | **yes** | O(log n) | invariant, midpoint overflow, closed vs half-open forms |
| 3 | [Binary Search with Duplicates](<03_Binary_Search_with_Duplicates.md>) | **yes** | O(log n) | lower/upper bound, first/last occurrence, count, all indices |

**The one idea to carry:** binary search is not "find the value" — it is "find the boundary between the elements that fail a test and the elements that pass it". Everything in note 3 follows from that.

**30-second answer:** "Linear search scans everything and works on any data. Binary search needs sorted data and halves the candidate range each step, O(log n). For duplicates, search for a boundary (lower/upper bound) instead of a value."

**Where this connects:** [Binary Search](<../../Binary_Search.md>) · [Matrix Search](<../../Matrix_Search.md>) · [Binary Search Trees](<../../Binary_Search_Trees.md>)
<!-- explainer:end -->
