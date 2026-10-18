---
id: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/03_Linked_Lists/06_Middle_Fast_Slow_Pointers"
level: 4
type: "concept"
topic: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/03_Linked_Lists"
---

# 6 · Middle and Fast/Slow Pointers

**L4** · [↑ Linked Lists](<_index.md>) · Previous: [Reverse](<05_Reverse.md>) · Next: [Merge and Concatenate](<07_Merge_and_Concatenate.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** move one pointer one step and another two steps at a time; when the fast one reaches the end, the slow one is in the middle — one pass, no length needed.

### 1. Contract

| | |
|---|---|
| Input | head of a singly linked list |
| Output | the middle node; for even length, the **second** of the two middles (index `n / 2`) |
| Empty list | returns `null` |
| Time / space | O(n) / O(1) |

### 2. The invariant

> After *t* iterations, `slow` is at index *t* and `fast` is at index *2t*.

The loop stops when `fast` cannot take another full double step. At that moment `fast` is at the last node (odd n: `2t = n − 1`) or past it (even n: `2t = n`), so `slow` is at `t = ⌊n/2⌋` — the middle.

### 3. Two ways to find the middle

| Method | Passes | Idea |
|---|---|---|
| **Length first** | 2 | count `n`, then walk `n / 2` steps |
| **Slow/fast** | 1 | `slow` moves 1, `fast` moves 2 |

Both do about the same number of link follows (1.5 n vs n + n/2); slow/fast is a single traversal, which matters for streams and when the list may change.

### 4. Decision rules

1. `slow = fast = head`.
2. While `fast` is not null **and** `fast.next` is not null: `slow = slow.next`, `fast = fast.next.next`.
3. Return `slow`.

### 5. Trace

**Odd length, `1 → 2 → 3 → 4 → 5`:**

| Iteration | `slow` | `fast` | Continue? |
|---|---|---|---|
| start | 1 | 1 | yes |
| 1 | 2 | 3 | yes |
| 2 | 3 | 5 | `fast.next` is null → stop |

Middle = **3** (index 2).

**Even length, `1 → 2 → 3 → 4`:**

| Iteration | `slow` | `fast` | Continue? |
|---|---|---|---|
| start | 1 | 1 | yes |
| 1 | 2 | 3 | yes |
| 2 | 3 | null | `fast` is null → stop |

Middle = **3** (index 2 = n/2, the second middle). To get the **first** middle (index 1), start `fast = head.next`, as the merge-sort split does.

### 6. Implementation

### C#

```csharp
/// <summary>Second middle for even length (index n / 2). Null for an empty list.</summary>
public static Node? Middle(Node? head)
{
    Node? slow = head, fast = head;
    while (fast is not null && fast.Next is not null)
    {
        slow = slow!.Next;
        fast = fast.Next.Next;
    }
    return slow;
}
```

### Python

```python
def middle(head):
    """Second middle for even length (index n // 2). None for an empty list."""
    slow = fast = head
    while fast is not None and fast.next is not None:
        slow = slow.next
        fast = fast.next.next
    return slow
```

### Java
> _pending_

### JavaScript

```javascript
/** Second middle for even length (index n / 2). null for an empty list. */
function middle(head) {
  let slow = head, fast = head;
  while (fast !== null && fast.next !== null) {
    slow = slow.next;
    fast = fast.next.next;
  }
  return slow;
}
```

> **JavaScript notes:** Test `fast !== null && fast.next !== null` in that order; `null.next` throws a `TypeError`.

### 7. The same trick, other problems

| Problem | Pointer setup | Stop / answer |
|---|---|---|
| **Cycle detection** | slow +1, fast +2 | they meet ⇒ cycle; `fast` hits null ⇒ none (see [Cycle Detection](<../../Cycle_Detection_in_Linked_Lists.md>)) |
| **Nth node from the end** | advance `lead` n steps, then move both | when `lead` reaches the end, `trail` is the answer |
| **Split into halves** | stop at the end of the first half | cut `slow.next` (merge sort, note 8) |
| **Palindrome list** | find middle, reverse second half | compare halves |

### 8. Where the languages differ

| Point | C# | Python |
|---|---|---|
| Null safety | `slow!.Next` — the compiler can't prove `slow` is non-null when `fast` isn't | no check; `None.next` would raise, but the loop condition guarantees safety |
| Chained assignment | `Node? slow = head, fast = head;` | `slow = fast = head` — both names bind to the *same* node object |

### 9. Cost, derived

`fast` advances 2 per iteration and stops after at most ⌊n/2⌋ iterations. Total link follows: `slow` ⌊n/2⌋ + `fast` ≈ n = **≈ 1.5 n → O(n)**, space O(1).

### 10. Pitfalls

- Testing `fast.next` before checking `fast` → null dereference on even lengths.
- Writing `while (fast.next != null && fast != null)` — wrong order.
- Assuming "the middle" is unique — define which one you return for even lengths.
- Forgetting the empty and single-node cases (the loop handles them: empty returns `null`, single returns the node).

### 11. 🎯 Interview kit

**30-second answer:** "Slow moves one, fast moves two; when fast hits the end, slow is at the middle — a single pass, O(1) space. For even length it lands on the second middle unless I start fast one node ahead."

**Likely follow-ups:**
- *How do you detect a cycle?* → same pointers; if they ever meet there is a cycle.
- *Find the start of the cycle?* → after meeting, reset one pointer to the head and move both one step at a time.
- *Why does Floyd's algorithm terminate?* → inside a cycle, fast gains one step on slow per iteration, so the gap hits a multiple of the cycle length.

### 12. Check yourself

- [ ] Prove `slow` ends at ⌊n/2⌋ from the invariant.
- [ ] Which loop-condition change gives the first middle?
- [ ] Use the trick to remove the n-th node from the end.
- [ ] Why does the order of the two null tests matter?

**Where this connects:** [Cycle Detection in Linked Lists](<../../Cycle_Detection_in_Linked_Lists.md>) · [Linked List Techniques](<../../Linked_List_Techniques.md>) · Next → [Merge and Concatenate](<07_Merge_and_Concatenate.md>)
<!-- explainer:end -->
