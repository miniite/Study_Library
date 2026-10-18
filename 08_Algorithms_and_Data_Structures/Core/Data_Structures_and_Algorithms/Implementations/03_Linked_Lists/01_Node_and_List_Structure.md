---
id: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/03_Linked_Lists/01_Node_and_List_Structure"
level: 4
type: "concept"
topic: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/03_Linked_Lists"
---

# 1 · Node and List Structure

**L4** · [↑ Linked Lists](<_index.md>) · Next: [Insertion](<02_Insertion.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** a list is a `head` reference to a node that holds a value and a reference to the next node; `null`/`None` marks the end.

### 1. The structure

```
head ──► [ 10 | ● ]──► [ 20 | ● ]──► [ 30 | ∅ ]
          data next     data next     data next=null
```

| Part | Meaning |
|---|---|
| **Node** | one cell: `data` and `next` |
| **Head** | reference to the first node; `null` means the list is empty |
| **Tail** | the node whose `next` is `null` (not stored in this series) |
| **Link** | a `next` reference; *changing links is the only way the list changes* |

Nodes live wherever the allocator put them — they are **not** contiguous, which is why there is no `list[i]`.

### 2. The invariant that every operation preserves

> Starting at `head` and following `next` visits every element exactly once and then reaches `null`.

Two ways to break it: **losing** a node (overwriting the only reference to it) and **creating a cycle** (a link pointing backwards). Every algorithm in this series is checked against those two failures.

### 3. Implementation

### C#

```csharp
public class Node
{
    public int Data;
    public Node? Next;
    public Node(int data, Node? next = null) { Data = data; Next = next; }
}

public class SinglyLinkedList
{
    public Node? Head;

    public int Length()
    {
        int n = 0;
        for (var cur = Head; cur is not null; cur = cur.Next) n++;
        return n;
    }
}
```

### Python

```python
class Node:
    def __init__(self, data, next=None):
        self.data = data
        self.next = next


class SinglyLinkedList:
    def __init__(self):
        self.head = None

    def length(self):
        n, cur = 0, self.head
        while cur is not None:
            n += 1
            cur = cur.next
        return n
```

### Java
> _pending_

### JavaScript

```javascript
class Node {
  constructor(data, next = null) {
    this.data = data;
    this.next = next;
  }
}

class SinglyLinkedList {
  constructor() {
    this.head = null;
  }

  length() {
    let n = 0;
    for (let cur = this.head; cur !== null; cur = cur.next) n++;
    return n;
  }
}
```

> **JavaScript notes:** Use `null` for "no next" consistently; `undefined` appears when a property is missing, and `typeof null` is `'object'`. Objects are references, so `a === b` tests node identity. There is no built-in linked list; `Array` is the usual choice.

### 4. Traversal — the loop everything is built from

1. `cur = head`.
2. While `cur` is not null: use `cur.data`, then `cur = cur.next`.

Two cases to check every time: **empty list** (`head` is null — loop body never runs) and **single node** (`head.next` is null).

Trace for `10 → 20 → 30`, computing length:

| Step | `cur` | `n` after |
|---|---|---|
| start | 10 | 0 |
| 1 | 10 → 20 | 1 |
| 2 | 20 → 30 | 2 |
| 3 | 30 → null | 3 |
| end | null | **3** |

### 5. Array vs linked list

| | Array / `List<T>` / Python `list` | Singly linked list |
|---|---|---|
| Access by index | O(1) | O(n) |
| Insert at front | O(n) (shifts) | O(1) |
| Insert after a node you hold | O(n) | O(1) |
| Memory per element | value only | value + reference (≈ 8 bytes on 64-bit) + object header |
| Cache behaviour | excellent (contiguous) | poor (pointer chasing) |
| Typical use | almost everything | LRU/queue internals, splicing, teaching, interview problems |

> In practice an array-backed list wins on speed for most workloads even for "insert in the middle", because of cache locality. Linked lists earn their place when you hold node references and splice often.

### 6. Where the languages differ

| Point | C# | Python |
|---|---|---|
| "No next" | `null`, with nullable reference types (`Node?`) | `None` |
| Identity check | `ReferenceEquals(a, b)` / `a == b` on reference types without overloads | `a is b` — never use `==` for node identity if `__eq__` is defined |
| Memory | `Node` is a heap object; the GC reclaims unreachable nodes | same, via reference counting + cycle collector |
| Built-in | `LinkedList<T>` — **doubly** linked, with `LinkedListNode<T>` | none; `collections.deque` is a block-linked deque, not a general linked list |
| Very long lists | recursion over nodes can overflow the stack (~tens of thousands) | `RecursionError` at depth 1000 — traverse iteratively |

### 7. Pitfalls

- Dereferencing `head.next` without checking `head` for null.
- Using `==` on data when you meant "is this the same node".
- Treating `Length()` as O(1) — it is O(n) unless you store a count and keep it in sync.
- Assuming every language's "list" is a linked list — Python's `list` and .NET's `List<T>` are arrays.

### 8. 🎯 Interview kit

**30-second answer:** "A singly linked list is nodes of `data` plus `next`, reached from a `head`. No random access — indexing is O(n) — but inserting or deleting at a known position is O(1) because only links change."

**Likely follow-ups:**
- *Why use a linked list over an array?* → O(1) splice at a known node, no reallocation; but cache-unfriendly.
- *Singly vs doubly?* → doubly stores `prev`, enabling O(1) delete given the node and backward traversal, at the cost of memory.
- *Where do linked lists appear in real systems?* → hash-table chaining, LRU caches, free lists, adjacency lists.

### 9. Check yourself

- [ ] Draw `10 → 20 → 30` and label head, data, next, tail.
- [ ] State the structural invariant and two ways to violate it.
- [ ] Why is `Length()` O(n)? How would you make it O(1)?
- [ ] What does `LinkedList<T>` in .NET give you that this class doesn't?

**Where this connects:** [Linked List](<../../Linked_List.md>) · Next → [Insertion](<02_Insertion.md>)
<!-- explainer:end -->
