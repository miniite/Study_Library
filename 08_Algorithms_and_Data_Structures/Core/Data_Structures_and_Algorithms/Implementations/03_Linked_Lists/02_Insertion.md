---
id: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/03_Linked_Lists/02_Insertion"
level: 4
type: "concept"
topic: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/03_Linked_Lists"
---

# 2 · Insertion

**L4** · [↑ Linked Lists](<_index.md>) · Previous: [Node and List Structure](<01_Node_and_List_Structure.md>) · Next: [Deletion and Update](<03_Deletion_and_Update.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** to insert, find the node *before* the slot, point the new node at what that node pointed to, then point that node at the new one — in that order.

### 1. Contract

| Operation | Result | Cost |
|---|---|---|
| `InsertAtBeginning(x)` | `x` becomes the new head | O(1) |
| `InsertAtEnd(x)` | `x` becomes the last node | O(n) walk |
| `InsertAtPosition(x, k)` | `x` ends up at index `k` (valid `0 … length`) | O(k) |

Out-of-range positions raise (`IndexError` in Python, `ArgumentOutOfRangeException` in C#).

### 2. The invariant and the order of the two writes

> Before the second write, the **old successor** is still reachable — either through `prev.next` or through the new node.

To insert `X` between `P` and `Q` (`P.next == Q`):

| Step | Write | State |
|---|---|---|
| 1 | `X.next = P.next` (that is `Q`) | `X` now points at `Q`; `P` still points at `Q`; nothing lost |
| 2 | `P.next = X` | `P → X → Q` |

Doing it in the **other order** (`P.next = X` first) overwrites the only reference to `Q`, and unless you saved `Q` the whole tail of the list is lost.

```
before:   P ──► Q ──► …
step 1:   P ──► Q ──► …        X ──► Q
step 2:   P ──► X ──► Q ──► …
```

### 3. Decision rules

**At the beginning:** `new.next = head; head = new`. Works for an empty list as well (`new.next = null`).

**At the end:** if empty, `head = new`; otherwise walk until `cur.next` is null and set `cur.next = new`.

**At position k:** if `k = 0`, insert at the beginning. Otherwise walk `k − 1` steps from the head to reach the node *before* the slot (`prev`), failing if you fall off the end; then do the two writes.

### 4. Trace: insert `99` at position 2 into `10 → 20 → 30`

| Step | `prev` | Action | List |
|---|---|---|---|
| start | head (10) | need prev at index 1 | `10 → 20 → 30` |
| walk 1 step | 20 | stop (k − 1 = 1 step) | `10 → 20 → 30` |
| `new.next = prev.next` | 20 | new(99) → 30 | `10 → 20 → 30` (99 hangs off) |
| `prev.next = new` | 20 | 20 → 99 | `10 → 20 → 99 → 30` |

### 5. Implementation

### C#

```csharp
public void InsertAtBeginning(int data) => Head = new Node(data, Head);

public void InsertAtEnd(int data)
{
    var node = new Node(data);
    if (Head is null) { Head = node; return; }
    var cur = Head;
    while (cur.Next is not null) cur = cur.Next;
    cur.Next = node;
}

/// <summary>Insert so the new node ends up at index position (0..Length).</summary>
public void InsertAtPosition(int data, int position)
{
    if (position < 0) throw new ArgumentOutOfRangeException(nameof(position));
    if (position == 0) { InsertAtBeginning(data); return; }
    var prev = Head;
    for (int k = 0; k < position - 1; k++)      // stop on the node BEFORE the slot
    {
        if (prev is null) throw new ArgumentOutOfRangeException(nameof(position));
        prev = prev.Next;
    }
    if (prev is null) throw new ArgumentOutOfRangeException(nameof(position));
    prev.Next = new Node(data, prev.Next);       // constructor does step 1, assignment is step 2
}
```

### Python

```python
def insert_at_beginning(self, data):
    self.head = Node(data, self.head)

def insert_at_end(self, data):
    node = Node(data)
    if self.head is None:
        self.head = node
        return
    cur = self.head
    while cur.next is not None:
        cur = cur.next
    cur.next = node

def insert_at_position(self, data, position):
    """Insert so the new node ends up at index `position` (0..length)."""
    if position < 0:
        raise IndexError("position out of range")
    if position == 0:
        self.insert_at_beginning(data)
        return
    prev = self.head
    for _ in range(position - 1):          # stop on the node BEFORE the slot
        if prev is None:
            raise IndexError("position out of range")
        prev = prev.next
    if prev is None:
        raise IndexError("position out of range")
    prev.next = Node(data, prev.next)
```

### Java
> _pending_

### JavaScript

```javascript
insertAtBeginning(data) {
  this.head = new Node(data, this.head);
}

insertAtEnd(data) {
  const node = new Node(data);
  if (this.head === null) {
    this.head = node;
    return;
  }
  let cur = this.head;
  while (cur.next !== null) cur = cur.next;
  cur.next = node;
}

insertAtPosition(data, position) {
  if (position < 0) throw new RangeError('position out of range');
  if (position === 0) {
    this.insertAtBeginning(data);
    return;
  }
  let prev = this.head;
  for (let k = 0; k < position - 1; k++) {      // stop on the node BEFORE the slot
    if (prev === null) throw new RangeError('position out of range');
    prev = prev.next;
  }
  if (prev === null) throw new RangeError('position out of range');
  prev.next = new Node(data, prev.next);
}
```

> **JavaScript notes:** `new Node(data, prev.next)` performs write 1 in the constructor; `prev.next = ...` is write 2. Array methods `splice`/`unshift` are O(n), unlike linked insertion.

### 6. Making insert-at-end O(1)

Keep a `tail` reference alongside `head`: `tail.next = new; tail = new` (and handle the empty list by setting both). This costs one more field and one more thing to keep correct on every delete. A queue built on a linked list uses exactly this.

### 7. Where the languages differ

| Point | C# | Python |
|---|---|---|
| Constructor does step 1 | `new Node(data, prev.Next)` | `Node(data, prev.next)` |
| Position beyond the end | explicit check, throws | explicit check, raises — `list.insert(100, x)` on a *Python list* silently appends, so don't copy that expectation |
| Negative position | rejected | rejected — Python lists accept negatives, linked-list code usually should not |

### 8. Cost, derived

- Head: 2 writes → **O(1)**.
- End without tail: n − 1 link follows → **O(n)**.
- Position k: k − 1 link follows + 2 writes → **O(k)**.
- Space: one new node, O(1).

### 9. Pitfalls

- Walking `k` steps instead of `k − 1` → you hold the node *at* the slot and cannot link before it.
- Writing `prev.next = new` before `new.next = prev.next` → the tail is lost.
- Forgetting the empty-list case in insert-at-end (`head.next` on `None`).
- Allowing `position == length + 1` — one past the end is allowed only as `position == length`.

### 10. 🎯 Interview kit

**30-second answer:** "Insertion is pointer surgery: find the previous node, set `new.next = prev.next`, then `prev.next = new`. O(1) at the head, O(n) at the end or at an index because I have to walk. A tail pointer makes append O(1)."

**Likely follow-ups:**
- *Why that order of writes?* → otherwise the old successor is unreachable.
- *Insert before a given node you only have a reference to?* → copy the node's value into a new node placed after it, then overwrite the original's value (trick) — or keep `prev`.
- *Insert into a sorted list?* → walk while `cur.next.data < x`, then link; use a dummy head to avoid the head special case.

### 11. Check yourself

- [ ] Draw the three states of inserting `X` between `P` and `Q`.
- [ ] Why does position 0 need its own branch?
- [ ] What goes wrong if you walk `k` steps instead of `k − 1`?
- [ ] Add a tail pointer — which operations must update it?

**Where this connects:** [Linked List Techniques](<../../Linked_List_Techniques.md>) · Next → [Deletion and Update](<03_Deletion_and_Update.md>)
<!-- explainer:end -->
