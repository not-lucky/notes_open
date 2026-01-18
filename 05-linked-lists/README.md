# Linked Lists

Welcome to the Linked Lists section! Linked lists are fundamental data structures that form the basis of many other structures like stacks, queues, and graphs. They are a favorite topic in coding interviews due to their focus on pointer manipulation and edge case handling.

## What You'll Learn

- **Node structures** - Singly, doubly, and circular linked lists
- **Pointer techniques** - Fast/slow pointers, reversal, merging
- **Classic problems** - Cycle detection, intersection, reordering
- **Implementation details** - Building and manipulating linked lists from scratch

## Prerequisites

- [Fundamentals](../01-fundamentals/README.md) - Understanding of Big-O notation and recursion
- [Arrays](../02-arrays/README.md) - Comparison with array-based structures

## Topics

| # | Topic | Description | Key Concepts |
|---|-------|-------------|--------------|
| 01 | [Singly Linked List](./01-singly-linked-list.md) | Node structure and basic operations | Node class, traversal, insertion, deletion |
| 02 | [Doubly Linked List](./02-doubly-linked-list.md) | Bidirectional traversal | Prev/next pointers, reverse traversal |
| 03 | [Circular Linked List](./03-circular-linked-list.md) | Circular connections and use cases | Tail to head link, Josephus problem |
| 04 | [Fast and Slow Pointers](./04-fast-slow-pointers.md) | Floyd's cycle detection, middle finding | Two pointer technique, tortoise and hare |
| 05 | [Reverse Linked List](./05-reverse-linked-list.md) | Iterative and recursive reversal | Pointer manipulation, in-place reversal |
| 06 | [Merge Linked Lists](./06-merge-linked-lists.md) | Merging sorted lists | Dummy head, merge pattern |
| 07 | [Linked List Intersection](./07-linked-list-intersection.md) | Finding intersection point | Length difference, two-pointer technique |
| 08 | [Remove Operations](./08-remove-operations.md) | Remove nth, remove duplicates | Sentinel nodes, prev pointer tracking |
| 09 | [Linked List Sorting](./09-linked-list-sorting.md) | Merge sort on linked lists | Divide and conquer, slow/fast split |
| 10 | [Reorder Operations](./10-reorder-operations.md) | Reorder list, partition list | Multiple passes, list splitting |

## Learning Path

```
┌─────────────────────────┐
│   Singly Linked List    │  ← Start here: understand node structure
└───────────┬─────────────┘
            ↓
┌─────────────────────────┐
│   Doubly Linked List    │  ← Add backward traversal
└───────────┬─────────────┘
            ↓
┌─────────────────────────┐
│  Circular Linked List   │  ← Special circular connections
└───────────┬─────────────┘
            ↓
┌─────────────────────────┐
│  Fast and Slow Pointers │  ← Critical technique for many problems
└───────────┬─────────────┘
            ↓
      ┌─────┴─────┐
      ↓           ↓
┌───────────┐ ┌─────────────┐
│  Reverse  │ │    Merge    │  ← Core manipulation patterns
└─────┬─────┘ └──────┬──────┘
      └──────┬───────┘
             ↓
┌─────────────────────────┐
│ Intersection & Remove   │  ← Combining techniques
└───────────┬─────────────┘
            ↓
┌─────────────────────────┐
│    Sorting & Reorder    │  ← Advanced operations
└─────────────────────────┘
```

## Why Linked Lists Matter

Linked lists are crucial for interviews because:

1. **Pointer Manipulation** - Tests understanding of references and memory
2. **Edge Cases** - Empty lists, single nodes, cycles require careful handling
3. **Foundation** - Basis for stacks, queues, LRU cache, and more
4. **Interview Favorites** - Reverse, detect cycle, merge are extremely common

## Quick Reference

| Operation | Singly | Doubly | Notes |
|-----------|--------|--------|-------|
| Access by index | O(n) | O(n) | Must traverse from head |
| Insert at head | O(1) | O(1) | Just update pointers |
| Insert at tail | O(n)/O(1)* | O(1)* | O(1) with tail pointer |
| Delete at head | O(1) | O(1) | Just update head |
| Delete at tail | O(n) | O(1) | Doubly has prev pointer |
| Search | O(n) | O(n) | Linear scan required |

*With tail pointer maintained

## Common Patterns

1. **"Find middle/cycle"** → Fast and slow pointers
2. **"Reverse part or all"** → Three-pointer reversal
3. **"Merge sorted lists"** → Dummy head + comparison
4. **"Remove nth from end"** → Two pointers n apart
5. **"Detect intersection"** → Length calculation or concatenation trick

## ListNode Class (Standard Definition)

```python
class ListNode:
    """Standard singly linked list node used throughout this section."""

    def __init__(self, val: int = 0, next: 'ListNode' = None):
        self.val = val
        self.next = next
```

## Next Steps

After completing this section, you're ready to move on to:
- [Stacks](../06-stacks/README.md) - Often implemented with linked lists
- [Queues](../07-queues/README.md) - Linked list enables O(1) operations
- [Trees](../08-trees/README.md) - Trees extend the linked structure concept
