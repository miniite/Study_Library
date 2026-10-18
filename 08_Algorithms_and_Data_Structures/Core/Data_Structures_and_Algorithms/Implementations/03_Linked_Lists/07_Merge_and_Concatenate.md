---
id: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/03_Linked_Lists/07_Merge_and_Concatenate"
level: 4
type: "concept"
topic: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/03_Linked_Lists"
---

# 7 · Merge and Concatenate

**L4** · [↑ Linked Lists](<_index.md>) · Previous: [Middle and Fast/Slow Pointers](<06_Middle_Fast_Slow_Pointers.md>) · Next: [Merge Sort on Linked Lists](<08_Merge_Sort_on_Linked_Lists.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** build the result by relinking existing nodes behind a dummy head — never copying values — either end to end (concatenate) or by repeatedly taking the smaller front (merge).

### 1. Contract

| Operation | Input | Output | Stable? |
|---|---|---|---|
| `Concatenate(h1, h2, …)` | any number of chains | one chain: all of `h1`, then all of `h2`, … | order preserved |
| `MergeSorted(a, b)` | two **ascending** chains | one ascending chain containing all nodes | yes (ties take from `a`) |

Both **destroy** the input chains as separate lists — the nodes now belong to the result.

### 2. The invariant (merge)

> `tail` is the last node of the merged part; everything before and including it is the sorted merge of the nodes consumed so far, and every unconsumed node in `a` and `b` is ≥ everything already placed.

Because both inputs are sorted, the smaller of the two fronts is the smallest unconsumed value overall, so appending it keeps the output sorted.

### 3. The dummy head

Without it, the first appended node needs a special case (`head` is still null). A throwaway node `dummy` makes `tail = dummy` valid from the start; the result is `dummy.next`.

```
dummy ──► (result …)
 tail starts here
```

### 4. Decision rules

**Merge:**
1. `dummy = new node`, `tail = dummy`.
2. While `a` and `b` are both non-null: if `a.data <= b.data` append `a` and advance `a`; else append `b` and advance `b`; then `tail = tail.next`.
3. Attach whichever is non-null: `tail.next = a ?? b`. One of them is already empty; the rest is already sorted, so it is linked as a whole.
4. Return `dummy.next`.

**Concatenate:** for each non-null head, `tail.next = head`, then walk `tail` to the end of that chain (or keep each chain's tail if known).

### 5. Trace: merge `1 → 4 → 7` and `2 → 3 → 9`

| Step | `a` | `b` | Take | Result so far |
|---|---|---|---|---|
| 1 | 1 | 2 | a (1) | `1` |
| 2 | 4 | 2 | b (2) | `1 2` |
| 3 | 4 | 3 | b (3) | `1 2 3` |
| 4 | 4 | 9 | a (4) | `1 2 3 4` |
| 5 | 7 | 9 | a (7) | `1 2 3 4 7` |
| end | null | 9 | attach rest of `b` | `1 2 3 4 7 9` |

Only 5 comparisons for 6 elements: when one list runs out, no more comparisons are needed.

### 6. Implementation

### C#

```csharp
/// <summary>Merge two ascending chains by relinking nodes. Stable: ties take from a.</summary>
public static Node? MergeSorted(Node? a, Node? b)
{
    var dummy = new Node(0);
    var tail = dummy;
    while (a is not null && b is not null)
    {
        if (a.Data <= b.Data) { tail.Next = a; a = a.Next; }
        else { tail.Next = b; b = b.Next; }
        tail = tail.Next;
    }
    tail.Next = a ?? b;
    return dummy.Next;
}

public static Node? Concatenate(params Node?[] heads)
{
    var dummy = new Node(0);
    var tail = dummy;
    foreach (var h in heads)
    {
        if (h is null) continue;
        tail.Next = h;
        while (tail.Next is not null) tail = tail.Next;
    }
    return dummy.Next;
}
```

### Python

```python
def merge_sorted(a, b):
    """Merge two ascending chains by relinking nodes. Stable: ties take from a."""
    dummy = Node(None)
    tail = dummy
    while a is not None and b is not None:
        if a.data <= b.data:
            tail.next, a = a, a.next
        else:
            tail.next, b = b, b.next
        tail = tail.next
    tail.next = a if a is not None else b
    return dummy.next


def concatenate(*heads):
    """Join chains in order by linking each tail to the next non-empty head."""
    dummy = Node(None)
    tail = dummy
    for h in heads:
        if h is None:
            continue
        tail.next = h
        while tail.next is not None:
            tail = tail.next
    return dummy.next
```

### Java
> _pending_

### JavaScript

```javascript
/** Merge two ascending chains by relinking nodes. Stable: ties take from a. */
function mergeSorted(a, b) {
  const dummy = new Node(null);
  let tail = dummy;
  while (a !== null && b !== null) {
    if (a.data <= b.data) { tail.next = a; a = a.next; }
    else { tail.next = b; b = b.next; }
    tail = tail.next;
  }
  tail.next = a !== null ? a : b;
  return dummy.next;
}

function concatenate(...heads) {
  const dummy = new Node(null);
  let tail = dummy;
  for (const h of heads) {
    if (h === null) continue;
    tail.next = h;
    while (tail.next !== null) tail = tail.next;
  }
  return dummy.next;
}
```

> **JavaScript notes:** Rest parameters `...heads` collect the lists. Because the tests use `<=`, ties come from `a`. The recursive merge's depth equals the combined length, so avoid it for long lists.

### 7. A recursive merge, and why not to use it

```python
def merge_recursive(a, b):
    if a is None: return b
    if b is None: return a
    if a.data <= b.data:
        a.next = merge_recursive(a.next, b); return a
    b.next = merge_recursive(a, b.next); return b
```

Elegant, but its depth is the combined length — it overflows Python at ~1000 nodes. Prefer the iterative form.

### 8. Where the languages differ

| Point | C# | Python |
|---|---|---|
| Dummy node data | `new Node(0)` — `int` is not nullable here | `Node(None)` |
| Variable number of lists | `params Node?[] heads` | `*heads` |
| Simultaneous assignment | two statements | `tail.next, a = a, a.next` — the right side is evaluated first, so it is safe |
| "Take the non-null one" | `a ?? b` | `a if a is not None else b` (`a or b` also works when nodes are truthy) |

### 9. Merging *unsorted* lists

`MergeSorted` on unsorted input never fails — it produces *some* interleaving that is generally **not** sorted. The precondition is yours to guarantee; if unsure, sort first (next note) or concatenate instead.

### 10. Cost, derived

- Merge: each iteration consumes one node → at most `n + m − 1` comparisons and `n + m` link writes → **O(n + m)**, **O(1)** extra space (only the dummy).
- Concatenate: walking to each tail is O(total length); with stored tails it is O(number of lists).
- Contrast with merging arrays, which must copy values into a new buffer (O(n + m) space).

### 11. Pitfalls

- Forgetting to attach the leftover → the rest of the longer list is silently dropped.
- Using `<` instead of `<=` → ties come from `b`, losing stability.
- Returning `dummy` instead of `dummy.Next`.
- Concatenating a chain to itself (or to a chain that contains it) → a cycle, and the tail walk never ends.
- Re-using the input list variables after the merge — their nodes now live in the result.

### 12. 🎯 Interview kit

**30-second answer:** "Use a dummy head and a `tail`; repeatedly link the smaller front node and advance, then attach the leftover chain. O(n + m) time, O(1) extra space, stable with `<=`. Concatenation is just linking tails to heads."

**Likely follow-ups:**
- *Merge k sorted lists?* → pairwise (divide and conquer, O(N log k)) or a min-heap of fronts.
- *Why is this better than merging arrays?* → no extra buffer; only pointers change.
- *Remove duplicates while merging?* → skip when the new value equals `tail.data`.

### 13. Check yourself

- [ ] Say what the dummy head replaces.
- [ ] Merge `[1,2,2]` and `[2,3]` by hand and identify which `2` comes first.
- [ ] What happens if the leftover attachment is omitted?
- [ ] How would you make concatenate O(1) per list?

**Where this connects:** [Linked List Techniques](<../../Linked_List_Techniques.md>) · [Merge Sort](<../01_Sorting/04_Merge_Sort.md>) (array merge needs a buffer) · Next → [Merge Sort on Linked Lists](<08_Merge_Sort_on_Linked_Lists.md>)
<!-- explainer:end -->
