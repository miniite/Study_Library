---
id: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations/03_Linked_Lists"
level: 4
type: "topic"
topic: "08_Algorithms_and_Data_Structures/Core/Data_Structures_and_Algorithms/Implementations"
---

# Linked Lists — C# and Python

**L4 Part** · 8 notes · [↑ Implementations](<../_index.md>)

<!-- explainer:start -->
## 📚 Linked lists are pointer surgery

> *Every linked-list algorithm is a question of which links to change, and in what order, so that no node is lost.*

A singly linked list is a chain of nodes; each holds a value and a reference to the next. There is no index arithmetic — to reach position *k* you must walk *k* links. In return, inserting or removing after a node you already hold costs O(1) and moves no other data.

### Reading order

| # | Note | The one idea |
|---|---|---|
| 1 | [Node and List Structure](<01_Node_and_List_Structure.md>) | head, `next`, traversal, the empty and single-node cases |
| 2 | [Insertion](<02_Insertion.md>) | stop one node *before* the slot; link the new node forward first |
| 3 | [Deletion and Update](<03_Deletion_and_Update.md>) | keep a `prev`; bypass the node; head is a special case |
| 4 | [Search and Traversal](<04_Search_and_Traversal.md>) | O(n) by value and by index; no random access |
| 5 | [Reverse](<05_Reverse.md>) | three pointers, flip one link per step; recursion vs iteration |
| 6 | [Middle and Fast/Slow Pointers](<06_Middle_Fast_Slow_Pointers.md>) | two speeds find the middle in one pass |
| 7 | [Merge and Concatenate](<07_Merge_and_Concatenate.md>) | dummy head; relink, never copy |
| 8 | [Merge Sort on Linked Lists](<08_Merge_Sort_on_Linked_Lists.md>) | split with fast/slow, merge by relinking: O(n log n), O(log n) space |

### Cost cheat-sheet (singly linked, head pointer only)

| Operation | Cost |
|---|---|
| Insert / delete at head | O(1) |
| Insert / delete at end | O(n) (O(1) with a tail pointer, except delete-last) |
| Insert / delete at position *k* | O(k) to find + O(1) to link |
| Access by index, search by value | O(n) |
| Length | O(n) unless a count is stored |
| Reverse, middle, merge sort | O(n), O(n), O(n log n) |

**30-second answer:** "A linked list trades random access for cheap relinking. Most problems are solved with a `prev`/`cur` pair, a dummy head, or slow/fast pointers — and by drawing the links before and after each step."

**Where this connects:** [Linked List](<../../Linked_List.md>) · [Linked List Techniques](<../../Linked_List_Techniques.md>) · [Cycle Detection in Linked Lists](<../../Cycle_Detection_in_Linked_Lists.md>) · [Linked List Arithmetic](<../../Linked_List_Arithmetic.md>)
<!-- explainer:end -->
