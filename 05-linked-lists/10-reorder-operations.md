# Reorder Operations

## Overview

Reorder operations involve rearranging nodes in a linked list according to specific patterns. Common examples include interleaving from both ends (L0 → Ln → L1 → Ln-1 → ...), partitioning around a value, or rotating the list. These operations test your ability to combine multiple linked list techniques into a single solution.

Reorder problems typically require multiple passes over the list and combine several fundamental operations: finding the middle, reversing a portion, and merging or interleaving. Breaking down the problem into these smaller steps is key to solving them cleanly.

These problems are interview favorites because they require combining techniques (fast/slow pointers, reversal, merge) and handling complex pointer manipulation without losing references to nodes. The ability to decompose a complex problem into manageable steps is exactly what interviewers want to see.

## Time and Space Complexity

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Reorder list (L0→Ln→L1→Ln-1) | O(n) | O(1) | Find middle + reverse + merge |
| Partition list | O(n) | O(1) | Two dummy lists, concatenate |
| Rotate list | O(n) | O(1) | Find length, connect to cycle, break |
| Odd-even grouping | O(n) | O(1) | Two-pointer interweaving |
| Swap pairs | O(n) | O(1) | Local pointer swaps |

**Analysis:**
- All operations require O(n) time for traversal
- O(1) space because we reuse existing nodes
- Multiple passes may be needed but overall still O(n)

## Key Concepts

### Reorder List Decomposition

```
Problem: 1 -> 2 -> 3 -> 4 -> 5
Goal:    1 -> 5 -> 2 -> 4 -> 3

Step 1: Find middle
         1 -> 2 -> 3    and    4 -> 5

Step 2: Reverse second half
         1 -> 2 -> 3    and    5 -> 4

Step 3: Interleave/merge alternating
         1 -> 5 -> 2 -> 4 -> 3
```

### Partition Around Value

```
Problem: 1 -> 4 -> 3 -> 2 -> 5 -> 2, x=3
Goal: All nodes < 3 before nodes >= 3
Result: 1 -> 2 -> 2 -> 4 -> 3 -> 5

Approach:
- Create two dummy heads: less and greater_equal
- Traverse and append to appropriate list
- Concatenate: less_tail -> greater_head
```

### Rotate List

```
Problem: 1 -> 2 -> 3 -> 4 -> 5, k=2
Goal: Rotate right by k positions
Result: 4 -> 5 -> 1 -> 2 -> 3

Approach:
- Find length (5), normalize k (k = k % length = 2)
- Find new tail position (length - k = 3)
- Cut after position 3, connect old tail to old head
- Before: 1 -> 2 -> 3 -> [4 -> 5]
- After:  4 -> 5 -> 1 -> 2 -> 3
```

## Implementation

```python
class ListNode:
    def __init__(self, val: int = 0, next: 'ListNode' = None):
        self.val = val
        self.next = next


def reorder_list(head: ListNode) -> None:
    """
    Reorder list: L0 → Ln → L1 → Ln-1 → L2 → Ln-2 → ...

    Modifies list in-place.

    Approach:
    1. Find middle using fast/slow pointers
    2. Reverse second half
    3. Merge alternating from each half

    Time: O(n)
    Space: O(1)

    Example:
        1 -> 2 -> 3 -> 4 -> 5
        becomes
        1 -> 5 -> 2 -> 4 -> 3
    """
    if not head or not head.next:
        return

    # Step 1: Find middle (end of first half)
    slow = head
    fast = head.next
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next

    # Step 2: Reverse second half
    second = slow.next
    slow.next = None  # Cut first half

    prev = None
    while second:
        next_temp = second.next
        second.next = prev
        prev = second
        second = next_temp
    second = prev  # second now points to reversed second half

    # Step 3: Merge alternating
    first = head
    while second:
        # Save next pointers
        first_next = first.next
        second_next = second.next

        # Interleave
        first.next = second
        second.next = first_next

        # Move forward
        first = first_next
        second = second_next


def partition_list(head: ListNode, x: int) -> ListNode:
    """
    Partition list around value x.

    All nodes < x come before nodes >= x.
    Preserves relative order within each partition.

    Time: O(n)
    Space: O(1)

    Example:
        1 -> 4 -> 3 -> 2 -> 5 -> 2, x=3
        Result: 1 -> 2 -> 2 -> 4 -> 3 -> 5
    """
    # Two dummy heads for less and greater_equal lists
    less_head = less_tail = ListNode(0)
    greater_head = greater_tail = ListNode(0)

    while head:
        if head.val < x:
            less_tail.next = head
            less_tail = less_tail.next
        else:
            greater_tail.next = head
            greater_tail = greater_tail.next
        head = head.next

    # Connect less list to greater list
    greater_tail.next = None  # Important: terminate greater list
    less_tail.next = greater_head.next

    return less_head.next


def rotate_right(head: ListNode, k: int) -> ListNode:
    """
    Rotate list to the right by k places.

    Time: O(n)
    Space: O(1)

    Example:
        1 -> 2 -> 3 -> 4 -> 5, k=2
        Result: 4 -> 5 -> 1 -> 2 -> 3
    """
    if not head or not head.next or k == 0:
        return head

    # Find length and tail
    length = 1
    tail = head
    while tail.next:
        length += 1
        tail = tail.next

    # Normalize k
    k = k % length
    if k == 0:
        return head

    # Find new tail (position: length - k)
    new_tail = head
    for _ in range(length - k - 1):
        new_tail = new_tail.next

    # Rotate
    new_head = new_tail.next
    new_tail.next = None
    tail.next = head

    return new_head


def odd_even_list(head: ListNode) -> ListNode:
    """
    Group odd-indexed nodes before even-indexed nodes.

    Index is position in list (1-indexed), not value.

    Time: O(n)
    Space: O(1)

    Example:
        1 -> 2 -> 3 -> 4 -> 5
        Result: 1 -> 3 -> 5 -> 2 -> 4
        (positions 1,3,5 before positions 2,4)
    """
    if not head or not head.next:
        return head

    odd = head
    even = head.next
    even_head = even  # Save to connect later

    while even and even.next:
        # Link odd to next odd
        odd.next = even.next
        odd = odd.next

        # Link even to next even
        even.next = odd.next
        even = even.next

    # Connect odd list to even list
    odd.next = even_head

    return head


def swap_pairs(head: ListNode) -> ListNode:
    """
    Swap every two adjacent nodes.

    Time: O(n)
    Space: O(1)

    Example:
        1 -> 2 -> 3 -> 4
        Result: 2 -> 1 -> 4 -> 3
    """
    dummy = ListNode(0)
    dummy.next = head
    prev = dummy

    while prev.next and prev.next.next:
        # Nodes to swap
        first = prev.next
        second = first.next

        # Swap
        first.next = second.next
        second.next = first
        prev.next = second

        # Move to next pair
        prev = first

    return dummy.next


def swap_nodes_at_positions(head: ListNode, k: int) -> ListNode:
    """
    Swap the kth node from beginning with kth node from end.

    Time: O(n)
    Space: O(1)

    Example:
        1 -> 2 -> 3 -> 4 -> 5, k=2
        Result: 1 -> 4 -> 3 -> 2 -> 5
        (position 2 and position 4 swapped)
    """
    dummy = ListNode(0)
    dummy.next = head

    # Find kth from beginning
    first = head
    for _ in range(k - 1):
        first = first.next

    # Find kth from end using two-pointer technique
    slow = head
    fast = head
    for _ in range(k):
        fast = fast.next

    while fast:
        slow = slow.next
        fast = fast.next

    second = slow

    # Swap values (simpler than swapping nodes)
    first.val, second.val = second.val, first.val

    return head


def split_list_to_parts(head: ListNode, k: int) -> list:
    """
    Split linked list into k consecutive parts.

    Parts should have sizes as equal as possible, with larger parts first.

    Time: O(n + k)
    Space: O(k) for result array

    Example:
        1 -> 2 -> 3, k=5
        Result: [[1], [2], [3], [], []]
    """
    # Get length
    length = 0
    current = head
    while current:
        length += 1
        current = current.next

    # Calculate part sizes
    base_size = length // k
    extra = length % k  # First 'extra' parts get one more node

    result = []
    current = head

    for i in range(k):
        part_head = current
        part_size = base_size + (1 if i < extra else 0)

        # Traverse part_size - 1 nodes
        for _ in range(part_size - 1):
            if current:
                current = current.next

        # Cut the link
        if current:
            next_part = current.next
            current.next = None
            current = next_part

        result.append(part_head)

    return result


def reverse_between(head: ListNode, left: int, right: int) -> ListNode:
    """
    Reverse nodes from position left to right.

    Time: O(n)
    Space: O(1)

    Example:
        1 -> 2 -> 3 -> 4 -> 5, left=2, right=4
        Result: 1 -> 4 -> 3 -> 2 -> 5
    """
    if not head or left == right:
        return head

    dummy = ListNode(0)
    dummy.next = head
    prev = dummy

    # Move to node before left
    for _ in range(left - 1):
        prev = prev.next

    # Reverse from left to right
    curr = prev.next
    for _ in range(right - left):
        next_node = curr.next
        curr.next = next_node.next
        next_node.next = prev.next
        prev.next = next_node

    return dummy.next
```

### Interleave Two Lists

```python
def interleave(l1: ListNode, l2: ListNode) -> ListNode:
    """
    Interleave two lists: take alternating nodes.

    Example:
        l1: 1 -> 3 -> 5
        l2: 2 -> 4 -> 6
        Result: 1 -> 2 -> 3 -> 4 -> 5 -> 6
    """
    dummy = ListNode(0)
    current = dummy
    turn = True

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
```

## Common Patterns

### Pattern 1: Split-Reverse-Merge

**When to use:** Reorder list, palindrome check

**Approach:**
1. Find middle using fast/slow
2. Reverse second half
3. Merge/interleave the two halves

```python
def reorder(head):
    # Find middle
    slow = fast = head
    while fast.next and fast.next.next:
        slow = slow.next
        fast = fast.next.next

    # Reverse second half
    second = reverse(slow.next)
    slow.next = None

    # Merge alternating
    merge_alternating(head, second)
```

**Example problems:** Reorder List, Palindrome Linked List

### Pattern 2: Two-List Partition

**When to use:** Partition around value, odd-even grouping

**Approach:**
1. Create two dummy heads
2. Append nodes to appropriate list
3. Concatenate the lists

```python
def partition(head, predicate):
    true_head = true_tail = ListNode(0)
    false_head = false_tail = ListNode(0)

    while head:
        if predicate(head):
            true_tail.next = head
            true_tail = true_tail.next
        else:
            false_tail.next = head
            false_tail = false_tail.next
        head = head.next

    false_tail.next = None
    true_tail.next = false_head.next
    return true_head.next
```

**Example problems:** Partition List, Sort by criteria

### Pattern 3: Find Position and Rotate

**When to use:** Rotate list by k positions

**Approach:**
1. Find length and normalize k
2. Find new tail position
3. Reconnect: old tail → old head, cut at new tail

```python
def rotate(head, k):
    # Get length and tail
    length, tail = 1, head
    while tail.next:
        length += 1
        tail = tail.next

    k %= length
    if k == 0:
        return head

    # Find new tail
    new_tail = head
    for _ in range(length - k - 1):
        new_tail = new_tail.next

    # Rotate
    new_head = new_tail.next
    new_tail.next = None
    tail.next = head
    return new_head
```

**Example problems:** Rotate List

### Pattern 4: In-Place Swap

**When to use:** Swap adjacent pairs or specific positions

**Approach:**
1. Track nodes before swap positions
2. Redirect pointers carefully
3. Move to next swap position

```python
def swap_pairs(head):
    dummy = ListNode(0, head)
    prev = dummy

    while prev.next and prev.next.next:
        first, second = prev.next, prev.next.next
        first.next = second.next
        second.next = first
        prev.next = second
        prev = first

    return dummy.next
```

**Example problems:** Swap Nodes in Pairs, Reverse Nodes in k-Group

## Interview Tips

### Questions to Ask the Interviewer

- "Should I modify in-place or create a new list?"
- "For partition, should I maintain relative order?"
- "For rotation, is k guaranteed to be less than length?"
- "What if the list is empty or has one node?"

### Common Mistakes to Avoid

- **Losing references:** Save next pointers before redirecting
- **Not terminating lists:** Set tail.next = None after splitting
- **Off-by-one in rotation:** Carefully calculate new tail position
- **Forgetting dummy node:** Simplifies head modification cases

### Optimization Opportunities

- Combine operations where possible (single pass for some problems)
- Use value swap instead of node swap when allowed
- Early return for trivial cases (empty, single node)
- Normalize rotation k before processing

### What Interviewers Look For

- Ability to break complex problem into simpler steps
- Clean pointer management without losing nodes
- Correct edge case handling
- Understanding of time/space trade-offs

## Corner Cases

- **Empty list:** Return None or empty
- **Single node:** Usually return as-is
- **Two nodes:** May be special case for odd-even, pairs
- **k >= length:** For rotation, use k % length
- **k = 0 or k = length:** No change needed
- **Partition value not in list:** All nodes go to one side
- **All same values:** Partition puts all in one list

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Reorder List | Medium | [LeetCode 143](https://leetcode.com/problems/reorder-list) | Classic split-reverse-merge |
| Partition List | Medium | [LeetCode 86](https://leetcode.com/problems/partition-list) | Two-list pattern |
| Rotate List | Medium | [LeetCode 61](https://leetcode.com/problems/rotate-list) | Find position and reconnect |
| Odd Even Linked List | Medium | [LeetCode 328](https://leetcode.com/problems/odd-even-linked-list) | Two-pointer grouping |
| Swap Nodes in Pairs | Medium | [LeetCode 24](https://leetcode.com/problems/swap-nodes-in-pairs) | Local pointer swaps |
| Reverse Linked List II | Medium | [LeetCode 92](https://leetcode.com/problems/reverse-linked-list-ii) | Partial reversal |
| Split Linked List in Parts | Medium | [LeetCode 725](https://leetcode.com/problems/split-linked-list-in-parts) | Calculate part sizes |

### Recommended Practice Order

1. Start with Swap Nodes in Pairs for basic swapping
2. Move to Partition List for two-list pattern
3. Try Reorder List for combined techniques
4. Challenge yourself with Rotate List

## Related Topics

- [Singly Linked List](./01-singly-linked-list.md) - Base operations
- [Fast and Slow Pointers](./04-fast-slow-pointers.md) - Finding middle
- [Reverse Linked List](./05-reverse-linked-list.md) - Reversal technique
- [Merge Linked Lists](./06-merge-linked-lists.md) - Merge/interleave
