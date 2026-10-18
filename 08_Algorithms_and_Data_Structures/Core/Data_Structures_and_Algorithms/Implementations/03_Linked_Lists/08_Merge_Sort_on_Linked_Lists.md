---
id: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/03_Linked_Lists/08_Merge_Sort_on_Linked_Lists"
level: 4
type: "concept"
topic: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/03_Linked_Lists"
---

# 8 · Merge Sort on Linked Lists

**L4–L5** · [↑ Linked Lists](<_index.md>) · Previous: [Merge and Concatenate](<07_Merge_and_Concatenate.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** split the list at its middle with slow/fast pointers, sort each half recursively, then merge the halves by relinking — Θ(n log n) time with no element buffer.

### 1. Why merge sort suits linked lists

| Need of the sort | Array | Linked list |
|---|---|---|
| Random access (quick sort partition, heap sort) | O(1) | **O(n)** — kills the algorithm |
| Splitting in half | index arithmetic | slow/fast pointers, one pass |
| Merging two sorted runs | needs an O(n) buffer | **relink nodes, O(1) extra** |
| Stability | yes | yes |

Merge sort touches the data only sequentially, which is exactly what a linked list is good at.

### 2. The invariants

**Recursion:** `MergeSort(h)` returns the head of a sorted chain containing exactly the nodes of `h`. A chain of 0 or 1 nodes is already sorted.

**Split:** after the loop, `slow` is the **last node of the first half**; cutting `slow.next` produces two independent chains whose lengths differ by at most one (first half is the larger).

**Merge:** as in [the previous note](<07_Merge_and_Concatenate.md>).

### 3. Decision rules

1. If `head` is null or `head.next` is null → return `head`.
2. `slow = head`, `fast = head.next` (starting one ahead puts `slow` at the end of the first half).
3. While `fast` and `fast.next` exist: `slow = slow.next`, `fast = fast.next.next`.
4. `second = slow.next`; `slow.next = null` (cut).
5. Return `MergeSorted(MergeSort(head), MergeSort(second))`.

### 4. Trace on `4 → 2 → 1 → 3`

```
sort [4,2,1,3]
  split → [4,2] | [1,3]
  sort [4,2]
    split → [4] | [2]
    merge → [2,4]
  sort [1,3]
    split → [1] | [3]
    merge → [1,3]
  merge [2,4] + [1,3] → [1,2,3,4]
```

For the split on `4 → 2 → 1 → 3`: `slow = 4`, `fast = 2`; `fast.next` exists, so `slow = 2`, `fast = 3`; `fast.next` is null → stop. `slow = 2` is the end of the first half; `second = 1`.

### 5. Implementation (uses `MergeSorted` from note 7)

### C#

```csharp
public static Node? MergeSort(Node? head)
{
    if (head is null || head.Next is null) return head;
    Node slow = head;
    Node? fast = head.Next;              // slow stops at the end of the first half
    while (fast is not null && fast.Next is not null)
    {
        slow = slow.Next!;
        fast = fast.Next.Next;
    }
    Node? second = slow.Next;
    slow.Next = null;
    return MergeSorted(MergeSort(head), MergeSort(second));
}
```

### Python

```python
def merge_sort(head):
    if head is None or head.next is None:
        return head
    # split: slow stops at the end of the first half
    slow, fast = head, head.next
    while fast is not None and fast.next is not None:
        slow = slow.next
        fast = fast.next.next
    second = slow.next
    slow.next = None
    return merge_sorted(merge_sort(head), merge_sort(second))
```

### Java
> _pending_

### JavaScript

```javascript
function mergeSort(head) {
  if (head === null || head.next === null) return head;
  let slow = head;
  let fast = head.next;                  // slow stops at the end of the first half
  while (fast !== null && fast.next !== null) {
    slow = slow.next;
    fast = fast.next.next;
  }
  const second = slow.next;
  slow.next = null;
  return mergeSorted(mergeSort(head), mergeSort(second));
}
```

> **JavaScript notes:** Recursion depth is only about log₂ n, so this recursive version is safe even for a million nodes.

### 6. Why `fast = head.next` (and not `head`)

With `fast = head` the loop leaves `slow` at the *second* middle for even lengths. For a two-node list `a → b`, `slow` would end on `b`; the first half would be `a → b` and the second empty, so the recursion would never shrink — **infinite recursion**. Starting `fast` one node ahead guarantees both halves are strictly smaller than the input.

| List length | `slow` ends at | First half | Second half |
|---|---|---|---|
| 2 | node 1 | 1 | 1 |
| 3 | node 2 | 2 | 1 |
| 4 | node 2 | 2 | 2 |
| 5 | node 3 | 3 | 2 |

### 7. Bottom-up variant (no recursion)

Merge runs of length 1, then 2, 4, …: for each width, walk the list cutting two runs at a time and merging them. It has the same Θ(n log n) time and **O(1)** extra space (no call stack), at the cost of more pointer bookkeeping. Use it when recursion depth is a concern — though for n = 1,000,000 the recursive depth is only ~20.

### 8. Where the languages differ

| Point | C# | Python |
|---|---|---|
| Recursion depth | ⌈log₂ n⌉ ≈ 20 for a million nodes — safe | same ≈ 20 — safe (unlike reverse/merge recursion, depth is logarithmic) |
| Nullable types | `Node slow` (non-null) vs `Node? fast` | untyped |
| Library comparison | `List<T>.Sort` copies a linked list into an array first | `sorted(iterable)` does the same; a custom node-level sort avoids the copy but is slower in pure Python |

### 9. Cost, derived

- Recursion tree: ⌈log₂ n⌉ levels; each level splits (n/2 pointer moves) and merges (≤ n comparisons) → **Θ(n log n)** in all cases.
- Space: **O(log n)** call stack, no node copies (compare O(n) buffer for the array version).
- Stable: `MergeSorted` takes from the left half on ties.

### 10. Pitfalls

- Forgetting `slow.next = null` → both halves still share a tail; the merge walks into the other half and creates cycles or duplicates.
- `fast = head` → infinite recursion on 2-node lists.
- Using `<` in the merge → lost stability.
- Recomputing length at every level → O(n log n) extra but needless.
- Believing sorting a list is cheaper than an array — it is the same big-O but slower in constant terms (cache misses).

### 11. 🎯 Interview kit

**30-second answer:** "Find the middle with slow/fast pointers, cut the list, recursively sort both halves, and merge by relinking. Θ(n log n), stable, O(log n) stack, no buffer — which is why it's the sort of choice for linked lists."

**Likely follow-ups:**
- *Why not quick sort?* → partitioning needs random access / swaps by position; on lists it degrades or needs extra structure.
- *Why not insertion sort?* → O(n²) — though a list makes the *insert* O(1), the search for the slot is O(n).
- *O(1) space?* → bottom-up merge sort.
- *Sort a list of a million nodes in Python?* → recursion depth is only ~20, so merge sort is safe even though reverse/merge recursion is not.

### 12. Check yourself

- [ ] Trace the split of a 5-node list and say which node `slow` ends on.
- [ ] Why does `fast = head` loop forever on two nodes?
- [ ] Draw the state if `slow.next = null` is omitted.
- [ ] Compare space cost with array merge sort.

**Where this connects:** [Merge Sort](<../01_Sorting/04_Merge_Sort.md>) · [Sorting Linked Lists](<../../../Complexity_Analysis/Sorting_Linked_Lists.md>) · [Linked List Techniques](<../../Linked_List_Techniques.md>)
<!-- explainer:end -->
