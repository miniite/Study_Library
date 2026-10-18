---
id: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/03_Linked_Lists/05_Reverse"
level: 4
type: "concept"
topic: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/03_Linked_Lists"
---

# 5 · Reverse

**L4–L5** · [↑ Linked Lists](<_index.md>) · Previous: [Search and Traversal](<04_Search_and_Traversal.md>) · Next: [Middle and Fast/Slow Pointers](<06_Middle_Fast_Slow_Pointers.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** walk the chain once, flipping each node's `next` to point backwards, using three references so the rest of the list is never lost.

### 1. Contract

| | |
|---|---|
| Input | head of a singly linked list (possibly empty) |
| Output | head of the reversed list (the old last node) |
| In place | yes — no new nodes; only `next` links change |
| Time / space | O(n) / O(1) iterative, O(n) stack recursive |

### 2. The invariant (iterative)

> At the top of each iteration, `prev` is the head of the **already reversed** part, `cur` is the head of the **not yet processed** part, and the two parts together contain every node exactly once.

- *Initialisation*: `prev = null` (empty reversed part), `cur = head`.
- *Maintenance*: one iteration moves the first node of the unprocessed part to the front of the reversed part.
- *Termination*: `cur = null` → everything is reversed, and `prev` is its head.

### 3. Decision rules

For each node `cur`:

1. `next = cur.next` — **save** the rest (this is what stops you losing the list).
2. `cur.next = prev` — flip the link.
3. `prev = cur` — the reversed part grew by one.
4. `cur = next` — advance.

Return `prev`.

### 4. Trace on `1 → 2 → 3`

| Iteration | `prev` | `cur` | `next` saved | After the flip |
|---|---|---|---|---|
| start | null | 1 | — | — |
| 1 | 1 | 2 | 2 | `1 → null`, rest: `2 → 3` |
| 2 | 2 | 3 | 3 | `2 → 1 → null`, rest: `3` |
| 3 | 3 | null | null | `3 → 2 → 1 → null` |

Return `prev` = node 3. The list is `3 → 2 → 1`.

### 5. Implementation

### C#

```csharp
public static Node? ReverseIterative(Node? head)
{
    Node? prev = null, cur = head;
    while (cur is not null)
    {
        Node? next = cur.Next;   // 1. remember the rest
        cur.Next = prev;         // 2. flip the link
        prev = cur;              // 3. advance both pointers
        cur = next;
    }
    return prev;                 // prev is the new head
}

public static Node? ReverseRecursive(Node? head)
{
    if (head is null || head.Next is null) return head;
    Node? newHead = ReverseRecursive(head.Next);
    head.Next.Next = head;       // the node after me now points back at me
    head.Next = null;
    return newHead;
}
```

### Python

```python
def reverse_iterative(head):
    prev = None
    cur = head
    while cur is not None:
        nxt = cur.next          # 1. remember the rest
        cur.next = prev         # 2. flip the link
        prev = cur              # 3. advance both pointers
        cur = nxt
    return prev                 # prev is the new head


def reverse_recursive(head):
    if head is None or head.next is None:
        return head
    new_head = reverse_recursive(head.next)
    head.next.next = head       # the node after me now points back at me
    head.next = None
    return new_head
```

### Java
> _pending_

### JavaScript

```javascript
function reverseIterative(head) {
  let prev = null;
  let cur = head;
  while (cur !== null) {
    const next = cur.next;   // 1. remember the rest
    cur.next = prev;         // 2. flip the link
    prev = cur;              // 3. advance both pointers
    cur = next;
  }
  return prev;               // prev is the new head
}

function reverseRecursive(head) {
  if (head === null || head.next === null) return head;
  const newHead = reverseRecursive(head.next);
  head.next.next = head;     // the node after me now points back at me
  head.next = null;
  return newHead;
}
```

> **JavaScript notes:** Recursion depth equals list length: roughly 12,000 nodes exhaust the stack in Node 24 (engine-dependent) — prefer the iterative form for long lists.

### 6. The recursive version, understood

Assume `reverse(head.next)` correctly reverses the *tail* and returns its new head. Before the call the picture is `head → N → …`; after it, `N` is the **last** node of the reversed tail, and `head.next` still points at `N`.

```
head ──► N ◄── … ◄── newHead        (tail already reversed; N.next = null)
head.next.next = head   makes   N ──► head
head.next = null        makes   head ──► null
```

The base case (`null` or one node) returns itself. The new head is passed up unchanged through every frame.

### 7. Where the languages differ

| Point | C# | Python |
|---|---|---|
| Recursive depth = n | stack ~1 MB → roughly tens of thousands of nodes, then `StackOverflowException` (uncatchable) | `RecursionError` at 1000 nodes — **use the iterative version** |
| Tuple trick | no | `cur.next, prev, cur = prev, cur, cur.next` does the three steps at once; correct but easy to get wrong because right-hand side is evaluated first |
| Nullable | `Node?` everywhere | `None` |

### 8. Cost, derived

- Iterative: n iterations × O(1) → **O(n)** time, **O(1)** extra space.
- Recursive: n frames → O(n) time, **O(n)** stack space.
- Exactly n link writes (one flip per node) plus the final head assignment.

### 9. Pitfalls

- Flipping the link **before** saving `next` → the remainder of the list is unreachable.
- Returning `head` instead of `prev` — `head` is now the *tail*.
- In the recursive version, forgetting `head.Next = null` → the old head still points to the second node, creating a two-node cycle.
- Reversing a *sub*-range (positions m…n) needs the node before m and a final reconnect of both ends.
- Reversing a list you are still iterating over elsewhere.

### 10. 🎯 Interview kit

**30-second answer:** "Iterate with `prev`, `cur`, `next`: save `next`, point `cur` back at `prev`, advance both. O(n) time, O(1) space, in place. The new head is the last `prev`."

**Likely follow-ups:**
- *Recursive version and its cost?* → O(n) stack; fails on long lists in Python.
- *Reverse in groups of k? reverse between positions m and n?* → same flip, plus reconnecting group boundaries.
- *Check a palindrome list in O(1) space?* → find the middle, reverse the second half, compare, (restore).
- *Reverse a doubly linked list?* → swap `prev` and `next` in each node.

### 11. Check yourself

- [ ] State the invariant in your own words (what are `prev` and `cur`?).
- [ ] Trace `1 → 2` and `1`, and the empty list.
- [ ] Which line, if reordered, loses the list?
- [ ] Why does the recursive version need `head.next = null`?

**Where this connects:** [Linked List Techniques](<../../Linked_List_Techniques.md>) · [Recursion vs Explicit Stack](<../../Recursion_vs_Explicit_Stack.md>) · Next → [Middle and Fast/Slow Pointers](<06_Middle_Fast_Slow_Pointers.md>)
<!-- explainer:end -->
