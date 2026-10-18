---
id: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/03_Linked_Lists/03_Deletion_and_Update"
level: 4
type: "concept"
topic: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/03_Linked_Lists"
---

# 3 · Deletion and Update

**L4** · [↑ Linked Lists](<_index.md>) · Previous: [Insertion](<02_Insertion.md>) · Next: [Search and Traversal](<04_Search_and_Traversal.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** to delete a node, stand on the node *before* it and make that node skip over its target; the head has no "before", so it is its own case.

### 1. Contract

| Operation | Result | Empty list |
|---|---|---|
| `DeleteAtBeginning()` | removes and returns the first value | error |
| `DeleteAtEnd()` | removes and returns the last value | error |
| `DeleteAtPosition(k)` | removes and returns the value at index `k` | error |
| `DeleteFirstOccurrence(v)` | removes the first node with value `v`; returns whether one was removed | returns `false` |
| `UpdateAtPosition(v, k)` | overwrites the value at index `k` | error |

### 2. The invariant

> While walking, `prev` is always the node immediately before `cur`, so `prev.next == cur`.

To delete `cur`, the single write `prev.next = cur.next` removes it from the chain. The deleted node is then unreachable and the garbage collector reclaims it. Nothing else moves.

```
before:  P ──► D ──► N
after:   P ──────────► N        (D is unreachable)
```

### 3. Decision rules

**Head (`k = 0` or head matches):** `head = head.next`. This is separate because there is no `prev`.

**General position `k`:** walk `k − 1` steps to `prev`; if `prev` or `prev.next` is missing → out of range; else `prev.next = prev.next.next`.

**End:** with one node, `head = null`. Otherwise walk until `prev.next.next` is null (the *second-to-last* node) and set `prev.next = null`.

**First occurrence of `v`:** if `head.data == v`, drop the head; else walk with `prev` and, at the first `prev.next.data == v`, bypass it.

### 4. Trace: delete the first `20` from `10 → 20 → 30 → 20`

| Step | `prev` | `prev.next` | Match? | Action |
|---|---|---|---|---|
| 0 | — | head 10 | head ≠ 20 | continue |
| 1 | 10 | 20 | **yes** | `10.next = 30` |
| result | | | | `10 → 30 → 20` (the second 20 stays) |

### 5. Implementation

### C#

```csharp
public int DeleteAtBeginning()
{
    if (Head is null) throw new InvalidOperationException("delete from empty list");
    int value = Head.Data;
    Head = Head.Next;
    return value;
}

public int DeleteAtEnd()
{
    if (Head is null) throw new InvalidOperationException("delete from empty list");
    if (Head.Next is null)
    {
        int only = Head.Data;
        Head = null;
        return only;
    }
    var prev = Head;
    while (prev.Next!.Next is not null) prev = prev.Next;   // second-to-last node
    int value = prev.Next.Data;
    prev.Next = null;
    return value;
}

public int DeleteAtPosition(int position)
{
    if (position < 0 || Head is null) throw new ArgumentOutOfRangeException(nameof(position));
    if (position == 0) return DeleteAtBeginning();
    var prev = Head;
    for (int k = 0; k < position - 1; k++)
    {
        prev = prev.Next;
        if (prev is null) throw new ArgumentOutOfRangeException(nameof(position));
    }
    if (prev.Next is null) throw new ArgumentOutOfRangeException(nameof(position));
    int value = prev.Next.Data;
    prev.Next = prev.Next.Next;
    return value;
}

public bool DeleteFirstOccurrence(int value)
{
    if (Head is null) return false;
    if (Head.Data == value) { Head = Head.Next; return true; }
    var prev = Head;
    while (prev.Next is not null)
    {
        if (prev.Next.Data == value) { prev.Next = prev.Next.Next; return true; }
        prev = prev.Next;
    }
    return false;
}

public void UpdateAtPosition(int newValue, int position)
{
    if (position < 0) throw new ArgumentOutOfRangeException(nameof(position));
    var cur = Head;
    for (int k = 0; k < position && cur is not null; k++) cur = cur.Next;
    if (cur is null) throw new ArgumentOutOfRangeException(nameof(position));
    cur.Data = newValue;
}
```

### Python

```python
def delete_at_beginning(self):
    if self.head is None:
        raise IndexError("delete from empty list")
    value = self.head.data
    self.head = self.head.next
    return value

def delete_at_end(self):
    if self.head is None:
        raise IndexError("delete from empty list")
    if self.head.next is None:
        value = self.head.data
        self.head = None
        return value
    prev = self.head
    while prev.next.next is not None:      # stop on the second-to-last node
        prev = prev.next
    value = prev.next.data
    prev.next = None
    return value

def delete_at_position(self, position):
    if position < 0 or self.head is None:
        raise IndexError("position out of range")
    if position == 0:
        return self.delete_at_beginning()
    prev = self.head
    for _ in range(position - 1):
        prev = prev.next
        if prev is None:
            raise IndexError("position out of range")
    if prev.next is None:
        raise IndexError("position out of range")
    value = prev.next.data
    prev.next = prev.next.next
    return value

def delete_first_occurrence(self, value):
    """Remove the first node whose data == value. Returns True if removed."""
    if self.head is None:
        return False
    if self.head.data == value:
        self.head = self.head.next
        return True
    prev = self.head
    while prev.next is not None:
        if prev.next.data == value:
            prev.next = prev.next.next
            return True
        prev = prev.next
    return False

def update_at_position(self, new_value, position):
    if position < 0:
        raise IndexError("position out of range")
    cur = self.head
    for _ in range(position):
        if cur is None:
            break
        cur = cur.next
    if cur is None:
        raise IndexError("position out of range")
    cur.data = new_value
```

### Java
> _pending_

### JavaScript

```javascript
deleteAtBeginning() {
  if (this.head === null) throw new RangeError('delete from empty list');
  const value = this.head.data;
  this.head = this.head.next;
  return value;
}

deleteAtEnd() {
  if (this.head === null) throw new RangeError('delete from empty list');
  if (this.head.next === null) {
    const only = this.head.data;
    this.head = null;
    return only;
  }
  let prev = this.head;
  while (prev.next.next !== null) prev = prev.next;   // second-to-last node
  const value = prev.next.data;
  prev.next = null;
  return value;
}

deleteAtPosition(position) {
  if (position < 0 || this.head === null) throw new RangeError('position out of range');
  if (position === 0) return this.deleteAtBeginning();
  let prev = this.head;
  for (let k = 0; k < position - 1; k++) {
    prev = prev.next;
    if (prev === null) throw new RangeError('position out of range');
  }
  if (prev.next === null) throw new RangeError('position out of range');
  const value = prev.next.data;
  prev.next = prev.next.next;
  return value;
}

deleteFirstOccurrence(value) {
  if (this.head === null) return false;
  if (this.head.data === value) {
    this.head = this.head.next;
    return true;
  }
  let prev = this.head;
  while (prev.next !== null) {
    if (prev.next.data === value) {
      prev.next = prev.next.next;
      return true;
    }
    prev = prev.next;
  }
  return false;
}

updateAtPosition(newValue, position) {
  if (position < 0) throw new RangeError('position out of range');
  let cur = this.head;
  for (let k = 0; k < position && cur !== null; k++) cur = cur.next;
  if (cur === null) throw new RangeError('position out of range');
  cur.data = newValue;
}
```

> **JavaScript notes:** Removed nodes are reclaimed by the garbage collector once unreachable. Throw `RangeError` (or a custom error) for invalid positions; indexing past the end of an *array* returns `undefined` instead of throwing.

### 6. The dummy-head alternative

A **dummy (sentinel) head** is a throwaway node placed before the real head. Because every real node now has a predecessor, the head special case disappears:

```python
dummy = Node(None, self.head)
prev = dummy
while prev.next is not None:
    if prev.next.data == value:
        prev.next = prev.next.next
        break
    prev = prev.next
self.head = dummy.next
```

Same cost, one fewer branch. It is the standard trick in merge and partition problems (notes 7 and 8).

### 7. Where the languages differ

| Point | C# | Python |
|---|---|---|
| Nullable flow | `prev.Next!.Next` needs `!` to silence the nullable warning after you've proven it non-null | no static check; `None.next` raises `AttributeError` at run time |
| Freed memory | node becomes garbage; reclaimed by the GC at an unspecified time | reference count drops to 0 → freed immediately (CPython) |
| Error type | `InvalidOperationException` (empty) / `ArgumentOutOfRangeException` | `IndexError` for both |

### 8. Cost, derived

| Operation | Links followed | Cost |
|---|---|---|
| Delete at beginning | 0 | O(1) |
| Delete at end | n − 2 | O(n) — you need the *previous* node, which a singly linked list cannot reach backwards |
| Delete at position k | k − 1 | O(k) |
| Delete by value | up to n − 1 | O(n) |
| Update at position k | k | O(k) |

Delete-last is O(n) even with a tail pointer, because the new tail is the node *before* the old one. A doubly linked list fixes that.

### 9. Pitfalls

- Deleting while holding only `cur` (no `prev`) — there is no way to relink.
- Forgetting the head case and the one-node case in delete-at-end.
- Stopping at the *last* node instead of the second-to-last.
- Returning after the first match when the requirement was *all* occurrences (use a loop without advancing `prev` after a delete).
- Using the removed node's `next` after deletion — fine here, but in manual-memory languages it is use-after-free.

### 10. 🎯 Interview kit

**30-second answer:** "Delete by bypassing: keep `prev`, set `prev.next = prev.next.next`. The head has no predecessor so it is a special case — or use a dummy head. O(1) at the head, O(n) otherwise because finding the previous node needs a walk."

**Likely follow-ups:**
- *Delete a node given only a reference to it (not the head)?* → copy the next node's value into it and bypass the next node; fails for the tail.
- *Delete all occurrences?* → one pass with a dummy head; only advance `prev` when nothing was removed.
- *Remove the n-th node from the end?* → two pointers n apart ([next notes](<06_Middle_Fast_Slow_Pointers.md>)).

### 11. Check yourself

- [ ] Draw delete-at-position-2 on `10 → 20 → 30 → 40` before and after.
- [ ] Why can't a singly linked list delete its last node in O(1)?
- [ ] Rewrite delete-by-value with a dummy head.
- [ ] What does `prev.next!.Next` assert in C#?

**Where this connects:** [Linked List Techniques](<../../Linked_List_Techniques.md>) · Next → [Search and Traversal](<04_Search_and_Traversal.md>)
<!-- explainer:end -->
