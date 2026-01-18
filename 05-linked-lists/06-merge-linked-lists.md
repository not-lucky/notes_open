# Merge Linked Lists

## Overview

Merging linked lists is a fundamental operation where two or more lists are combined into one, typically while maintaining sorted order. This operation is central to merge sort on linked lists and appears in many interview problems involving combining data from multiple sources.

The classic merge pattern uses a dummy head node to simplify edge cases, then compares elements from each list to build the result. This technique eliminates special handling for which list provides the first element and creates clean, maintainable code.

Understanding the merge operation is critical because it's not just for sorted lists—the same pattern applies to interleaving lists, zip-style merging, and combining lists based on various criteria. The dummy head pattern learned here applies broadly across linked list problems.

## Time and Space Complexity

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Merge two sorted | O(n + m) | O(1) | n, m = list lengths |
| Merge k sorted | O(N log k) | O(k) | N = total nodes, k = lists |
| Interleave two | O(min(n,m)) | O(1) | Alternating merge |
| Merge at positions | O(n + m) | O(1) | Insert one into other |

**Analysis:**
- Merging two lists visits each node once: O(n + m)
- Space is O(1) because we reuse existing nodes
- For k lists, using a heap gives O(N log k) where N = total nodes
- Naive k-list merge is O(Nk) without heap optimization

## Key Concepts

### Dummy Head Pattern

```python
# Without dummy head - must handle first element specially
def merge_without_dummy(l1, l2):
    if not l1:
        return l2
    if not l2:
        return l1

    if l1.val <= l2.val:
        head = l1
        l1 = l1.next
    else:
        head = l2
        l2 = l2.next

    current = head
    # ... continue merging

# With dummy head - no special cases
def merge_with_dummy(l1, l2):
    dummy = ListNode(0)  # Placeholder
    current = dummy

    while l1 and l2:
        if l1.val <= l2.val:
            current.next = l1
            l1 = l1.next
        else:
            current.next = l2
            l2 = l2.next
        current = current.next

    current.next = l1 or l2  # Append remaining
    return dummy.next  # Skip dummy
```

### Merge Visualization

```
l1: 1 -> 3 -> 5
l2: 2 -> 4 -> 6

Step by step:
dummy -> ?

Compare 1 vs 2: take 1
dummy -> 1
         ↑ current

Compare 3 vs 2: take 2
dummy -> 1 -> 2
              ↑ current

Compare 3 vs 4: take 3
dummy -> 1 -> 2 -> 3
                   ↑ current

Compare 5 vs 4: take 4
dummy -> 1 -> 2 -> 3 -> 4
                        ↑ current

Compare 5 vs 6: take 5
dummy -> 1 -> 2 -> 3 -> 4 -> 5
                             ↑ current

l1 exhausted, append l2 (6)
dummy -> 1 -> 2 -> 3 -> 4 -> 5 -> 6

Return dummy.next: 1 -> 2 -> 3 -> 4 -> 5 -> 6
```

### In-Place vs Creating New Nodes

```python
# In-place (reuses existing nodes) - O(1) space
def merge_in_place(l1, l2):
    dummy = ListNode(0)
    current = dummy
    while l1 and l2:
        if l1.val <= l2.val:
            current.next = l1  # Reuse l1's node
            l1 = l1.next
        else:
            current.next = l2  # Reuse l2's node
            l2 = l2.next
        current = current.next
    current.next = l1 or l2
    return dummy.next

# Creating new nodes - O(n+m) space
def merge_new_nodes(l1, l2):
    dummy = ListNode(0)
    current = dummy
    while l1 and l2:
        if l1.val <= l2.val:
            current.next = ListNode(l1.val)  # New node
            l1 = l1.next
        else:
            current.next = ListNode(l2.val)  # New node
            l2 = l2.next
        current = current.next
    # Copy remaining
    while l1:
        current.next = ListNode(l1.val)
        current = current.next
        l1 = l1.next
    while l2:
        current.next = ListNode(l2.val)
        current = current.next
        l2 = l2.next
    return dummy.next
```

## Implementation

```python
class ListNode:
    def __init__(self, val: int = 0, next: 'ListNode' = None):
        self.val = val
        self.next = next


def merge_two_sorted(l1: ListNode, l2: ListNode) -> ListNode:
    """
    Merge two sorted linked lists into one sorted list.

    Uses dummy head pattern for clean code.
    In-place merge - reuses existing nodes.

    Args:
        l1: Head of first sorted list
        l2: Head of second sorted list

    Returns:
        Head of merged sorted list

    Example:
        l1: 1 -> 3 -> 5
        l2: 2 -> 4 -> 6
        Result: 1 -> 2 -> 3 -> 4 -> 5 -> 6
    """
    dummy = ListNode(0)
    current = dummy

    while l1 and l2:
        if l1.val <= l2.val:
            current.next = l1
            l1 = l1.next
        else:
            current.next = l2
            l2 = l2.next
        current = current.next

    # Append remaining list (one will be None)
    current.next = l1 if l1 else l2

    return dummy.next


def merge_two_sorted_recursive(l1: ListNode, l2: ListNode) -> ListNode:
    """
    Merge two sorted lists recursively.

    Time: O(n + m)
    Space: O(n + m) due to call stack
    """
    if not l1:
        return l2
    if not l2:
        return l1

    if l1.val <= l2.val:
        l1.next = merge_two_sorted_recursive(l1.next, l2)
        return l1
    else:
        l2.next = merge_two_sorted_recursive(l1, l2.next)
        return l2


import heapq

def merge_k_sorted(lists: list) -> ListNode:
    """
    Merge k sorted linked lists.

    Uses min-heap for efficient selection of minimum.
    Time: O(N log k) where N = total nodes, k = number of lists
    Space: O(k) for heap

    Args:
        lists: List of k sorted linked list heads

    Returns:
        Head of merged sorted list
    """
    if not lists:
        return None

    # Create min-heap with (value, list_index, node)
    # list_index used for tie-breaking when values are equal
    heap = []
    for i, head in enumerate(lists):
        if head:
            heapq.heappush(heap, (head.val, i, head))

    dummy = ListNode(0)
    current = dummy

    while heap:
        val, i, node = heapq.heappop(heap)
        current.next = node
        current = current.next

        if node.next:
            heapq.heappush(heap, (node.next.val, i, node.next))

    return dummy.next


def merge_k_sorted_divide_conquer(lists: list) -> ListNode:
    """
    Merge k sorted lists using divide and conquer.

    Pair up lists and merge, reducing to k/2, k/4, etc.
    Time: O(N log k)
    Space: O(log k) for recursion (better than heap for some cases)
    """
    if not lists:
        return None
    if len(lists) == 1:
        return lists[0]

    mid = len(lists) // 2
    left = merge_k_sorted_divide_conquer(lists[:mid])
    right = merge_k_sorted_divide_conquer(lists[mid:])

    return merge_two_sorted(left, right)


def interleave_lists(l1: ListNode, l2: ListNode) -> ListNode:
    """
    Interleave two lists: take one from l1, one from l2, alternating.

    Example:
        l1: 1 -> 3 -> 5
        l2: 2 -> 4 -> 6
        Result: 1 -> 2 -> 3 -> 4 -> 5 -> 6

    If lists have different lengths, remaining nodes are appended.
    """
    dummy = ListNode(0)
    current = dummy
    turn = True  # True = l1's turn, False = l2's turn

    while l1 and l2:
        if turn:
            current.next = l1
            l1 = l1.next
        else:
            current.next = l2
            l2 = l2.next
        current = current.next
        turn = not turn

    # Append remaining
    current.next = l1 if l1 else l2

    return dummy.next


def merge_in_between(l1: ListNode, a: int, b: int, l2: ListNode) -> ListNode:
    """
    Remove nodes from position a to b in l1, insert l2 in their place.

    Example:
        l1: 0 -> 1 -> 2 -> 3 -> 4, a=2, b=3
        l2: 10 -> 11
        Result: 0 -> 1 -> 10 -> 11 -> 4

    Nodes at positions 2 and 3 (values 2, 3) are removed.
    """
    # Find node before position a
    prev = l1
    for _ in range(a - 1):
        prev = prev.next

    # Find node after position b
    after = prev
    for _ in range(b - a + 2):
        after = after.next

    # Find tail of l2
    l2_tail = l2
    while l2_tail.next:
        l2_tail = l2_tail.next

    # Connect: prev -> l2 -> ... -> l2_tail -> after
    prev.next = l2
    l2_tail.next = after

    return l1
```

### Add Two Numbers (Digit Lists)

```python
def add_two_numbers(l1: ListNode, l2: ListNode) -> ListNode:
    """
    Add two numbers represented as reversed linked lists.

    Each node contains a single digit.
    Digits are stored in reverse order.

    Example:
        l1: 2 -> 4 -> 3 (represents 342)
        l2: 5 -> 6 -> 4 (represents 465)
        Result: 7 -> 0 -> 8 (represents 807)
        342 + 465 = 807
    """
    dummy = ListNode(0)
    current = dummy
    carry = 0

    while l1 or l2 or carry:
        # Get values (0 if list exhausted)
        val1 = l1.val if l1 else 0
        val2 = l2.val if l2 else 0

        # Calculate sum and carry
        total = val1 + val2 + carry
        carry = total // 10
        digit = total % 10

        # Create new node
        current.next = ListNode(digit)
        current = current.next

        # Move to next nodes
        if l1:
            l1 = l1.next
        if l2:
            l2 = l2.next

    return dummy.next
```

## Common Patterns

### Pattern 1: Two-Pointer Merge

**When to use:** Combining two sorted lists

**Approach:**
1. Create dummy head
2. Compare current elements from both lists
3. Append smaller to result, advance that pointer
4. Append remaining when one exhausts

```python
def merge(l1, l2):
    dummy = ListNode(0)
    tail = dummy
    while l1 and l2:
        if l1.val <= l2.val:
            tail.next, l1 = l1, l1.next
        else:
            tail.next, l2 = l2, l2.next
        tail = tail.next
    tail.next = l1 or l2
    return dummy.next
```

**Example problems:** Merge Two Sorted Lists, Merge Sorted Array

### Pattern 2: Heap for k-way Merge

**When to use:** Merging k sorted lists efficiently

**Approach:**
1. Initialize heap with first element of each list
2. Pop minimum, append to result
3. Push next element from that list
4. Repeat until heap empty

```python
def merge_k(lists):
    heap = [(l.val, i, l) for i, l in enumerate(lists) if l]
    heapq.heapify(heap)
    dummy = ListNode(0)
    tail = dummy
    while heap:
        _, i, node = heapq.heappop(heap)
        tail.next = node
        tail = tail.next
        if node.next:
            heapq.heappush(heap, (node.next.val, i, node.next))
    return dummy.next
```

**Example problems:** Merge k Sorted Lists, Smallest Range Covering Elements from K Lists

### Pattern 3: Divide and Conquer

**When to use:** Alternative to heap for k-way merge

**Approach:**
1. Split list of lists in half
2. Recursively merge each half
3. Merge the two results

```python
def merge_k_dc(lists):
    if not lists:
        return None
    while len(lists) > 1:
        merged = []
        for i in range(0, len(lists), 2):
            l1 = lists[i]
            l2 = lists[i + 1] if i + 1 < len(lists) else None
            merged.append(merge_two(l1, l2))
        lists = merged
    return lists[0]
```

**Example problems:** Merge k Sorted Lists

### Pattern 4: Carry-Based Merge (Addition)

**When to use:** Adding numbers represented as lists

**Approach:**
1. Process both lists simultaneously with carry
2. Create new nodes for sum digits
3. Handle remaining carry after lists exhausted

```python
def add(l1, l2):
    dummy = ListNode(0)
    tail = dummy
    carry = 0
    while l1 or l2 or carry:
        s = (l1.val if l1 else 0) + (l2.val if l2 else 0) + carry
        carry, digit = divmod(s, 10)
        tail.next = ListNode(digit)
        tail = tail.next
        l1, l2 = l1.next if l1 else None, l2.next if l2 else None
    return dummy.next
```

**Example problems:** Add Two Numbers, Add Two Numbers II

## Interview Tips

### Questions to Ask the Interviewer

- "Are the input lists sorted?"
- "Should I merge in-place or can I create new nodes?"
- "For k lists, what's the typical value of k?"
- "Can the lists have different lengths?"

### Common Mistakes to Avoid

- **Forgetting dummy.next:** Return dummy.next, not dummy
- **Not handling empty lists:** One or both inputs could be None
- **Modifying input unexpectedly:** Clarify if input should be preserved
- **Wrong heap element format:** Need tie-breaker for equal values

### Optimization Opportunities

- Use heap for k > 2 lists (O(N log k) vs O(Nk))
- Consider divide and conquer for very large k
- Iterative merge uses O(1) space vs O(n) for recursive
- For mostly merged lists, consider insertion sort approach

### What Interviewers Look For

- Clean use of dummy head pattern
- Correct handling of remaining elements
- Understanding of heap vs D&C trade-offs
- Proper complexity analysis

## Corner Cases

- **Both lists empty:** Return None
- **One list empty:** Return the other
- **Single element lists:** Should work correctly
- **Different lengths:** Append remaining after merge
- **Equal values:** Stable merge (preserve relative order)
- **All same values:** Should handle without issues

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Merge Two Sorted Lists | Easy | [LeetCode 21](https://leetcode.com/problems/merge-two-sorted-lists) | Basic merge pattern |
| Merge k Sorted Lists | Hard | [LeetCode 23](https://leetcode.com/problems/merge-k-sorted-lists) | Heap or D&C |
| Add Two Numbers | Medium | [LeetCode 2](https://leetcode.com/problems/add-two-numbers) | Carry-based merge |
| Add Two Numbers II | Medium | [LeetCode 445](https://leetcode.com/problems/add-two-numbers-ii) | Reverse or stack |
| Merge In Between | Medium | [LeetCode 1669](https://leetcode.com/problems/merge-in-between-linked-lists) | Insert one into other |

### Recommended Practice Order

1. Start with Merge Two Sorted Lists - master the pattern
2. Move to Add Two Numbers - different merge variant
3. Try Merge k Sorted Lists - scale to multiple lists

## Related Topics

- [Singly Linked List](./01-singly-linked-list.md) - Base operations
- [Linked List Sorting](./09-linked-list-sorting.md) - Uses merge as building block
- [Heaps](../09-heaps/README.md) - For k-way merge optimization
