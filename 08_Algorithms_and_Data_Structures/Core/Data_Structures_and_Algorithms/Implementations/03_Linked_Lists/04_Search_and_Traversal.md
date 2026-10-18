---
id: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/03_Linked_Lists/04_Search_and_Traversal"
level: 4
type: "concept"
topic: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/03_Linked_Lists"
---

# 4 · Search and Traversal

**L4** · [↑ Linked Lists](<_index.md>) · Previous: [Deletion and Update](<03_Deletion_and_Update.md>) · Next: [Reverse](<05_Reverse.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** with no random access, every lookup walks from the head; searching by value and fetching by index are both O(n).

### 1. Contract

| Operation | Input | Output |
|---|---|---|
| `SearchByValue(key)` | a value | index of the **first** node holding it, or −1 |
| `SearchByIndex(i)` | an index `0 … length−1` | the value there; error if out of range |
| `ToList()` / display | — | all values in order |

### 2. The invariant

> At the top of each iteration, `cur` is node number `i` (0-based) and the first `i` nodes did not match.

It is [linear search](<../02_Searching/01_Linear_Search.md>) with `cur = cur.next` in place of `i++`. Binary search is **not** possible: reaching the middle costs O(n), so halving gains nothing.

### 3. Decision rules

**By value:** `i = 0`, `cur = head`; while `cur` is not null: if `cur.data == key` return `i`; `cur = cur.next`, `i++`. Return −1.

**By index:** if `i < 0` → error. Step `i` times from the head, stopping early if `cur` becomes null; if `cur` is null → error; else return `cur.data`.

### 4. Trace on `5 → 8 → 3 → 8`

| Query | Walk | Result |
|---|---|---|
| `SearchByValue(8)` | 5 (no), 8 (yes, i = 1) | **1** |
| `SearchByValue(7)` | 5, 8, 3, 8, then null | **−1** |
| `SearchByIndex(2)` | head → 8 → 3 (2 steps) | **3** |
| `SearchByIndex(4)` | head → 8 → 3 → 8 → null after 4 steps | **error** |

### 5. Implementation

### C#

```csharp
public int SearchByValue(int key)
{
    int i = 0;
    for (var cur = Head; cur is not null; cur = cur.Next, i++)
        if (cur.Data == key) return i;
    return -1;
}

public int SearchByIndex(int index)
{
    if (index < 0) throw new ArgumentOutOfRangeException(nameof(index));
    var cur = Head;
    for (int k = 0; k < index && cur is not null; k++) cur = cur.Next;
    if (cur is null) throw new ArgumentOutOfRangeException(nameof(index));
    return cur.Data;
}

public static List<int> ToList(Node? head)
{
    var res = new List<int>();
    for (var cur = head; cur is not null; cur = cur.Next) res.Add(cur.Data);
    return res;
}
```

### Python

```python
def search_by_value(self, key):
    i, cur = 0, self.head
    while cur is not None:
        if cur.data == key:
            return i
        cur = cur.next
        i += 1
    return -1

def search_by_index(self, index):
    if index < 0:
        raise IndexError("index out of range")
    cur = self.head
    for _ in range(index):
        if cur is None:
            break
        cur = cur.next
    if cur is None:
        raise IndexError("index out of range")
    return cur.data

def to_list(self):
    out, cur = [], self.head
    while cur is not None:
        out.append(cur.data)
        cur = cur.next
    return out
```

### Java
> _pending_

### JavaScript

```javascript
searchByValue(key) {
  let i = 0;
  for (let cur = this.head; cur !== null; cur = cur.next, i++) {
    if (cur.data === key) return i;
  }
  return -1;
}

searchByIndex(index) {
  if (index < 0) throw new RangeError('index out of range');
  let cur = this.head;
  for (let k = 0; k < index && cur !== null; k++) cur = cur.next;
  if (cur === null) throw new RangeError('index out of range');
  return cur.data;
}

toList() {
  return toList(this.head);
}

function toList(head) {
  const res = [];
  for (let cur = head; cur !== null; cur = cur.next) res.push(cur.data);
  return res;
}
```

> **JavaScript notes:** A generator method `*[Symbol.iterator]()` with `yield` makes `for (const x of list)` and `[...list]` work. The duplicated `toList` above shows both forms: the method delegates to the plain function.

### 6. Index of the last match, count, and "does it contain"

Variations are the same loop with a different action:

| Task | Change |
|---|---|
| Last index of `key` | do not return on a match; remember `i`, return it after the loop |
| Count of `key` | `count++` on a match |
| Contains | `SearchByValue(key) != -1` |
| Maximum | keep the largest value seen |
| Nth from the end | measure length first, or use two pointers *n* apart |

### 7. Where the languages differ

| Point | C# | Python |
|---|---|---|
| `for` over a chain | `for (var cur = Head; cur is not null; cur = cur.Next)` | `while cur is not None` (no C-style `for`) |
| Making it iterable | implement `IEnumerable<int>` with `yield return` | implement `__iter__` as a generator with `yield` — then `for x in lst` and `x in lst` work |
| Not found | `-1` | `-1` here; a Python `list.index` would raise `ValueError` |

A generator-based iterator is the idiomatic way to expose traversal:

```python
def __iter__(self):
    cur = self.head
    while cur is not None:
        yield cur.data
        cur = cur.next
```

### 8. Cost, derived

- By value: best 1 comparison (head), worst n (last or absent) → **O(n)**.
- By index `i`: exactly `i` link follows → **O(i)**, worst O(n). Compare array index: O(1).
- Space: O(1).
- A full traversal in a loop that calls `SearchByIndex(i)` for every `i` is **O(n²)** — iterate once instead.

### 9. Pitfalls

- Calling `SearchByIndex` inside a loop over all indices → quadratic.
- Off-by-one: index `length` is invalid (valid range is `0 … length − 1`).
- Returning `0` for "not found".
- Mutating the list (insert/delete) while iterating without reconnecting `cur` properly.

### 10. 🎯 Interview kit

**30-second answer:** "Searching a linked list is a linear walk, O(n); fetching index *i* is O(i) because there is no random access, so binary search doesn't help."

**Likely follow-ups:**
- *Why not binary search on a sorted linked list?* → finding the middle costs O(n), giving O(n) total — no gain.
- *How do skip lists help?* → add express lanes (extra forward links) to get expected O(log n).
- *Find the k-th node from the end in one pass?* → two pointers k apart.

### 11. Check yourself

- [ ] Trace `SearchByIndex(3)` on a 3-node list; where does it fail?
- [ ] Why is "loop `i` from 0 to n−1 calling `SearchByIndex(i)`" O(n²)?
- [ ] Implement `__iter__`/`IEnumerable` and use it to count occurrences.

**Where this connects:** [Linear Search](<../02_Searching/01_Linear_Search.md>) · [Linked List](<../../Linked_List.md>) · Next → [Reverse](<05_Reverse.md>)
<!-- explainer:end -->
