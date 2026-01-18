# In-Place Reversal Pattern

## Overview

The in-place reversal pattern modifies linked lists or arrays by reversing sections without using extra space. Instead of creating new data structures, we manipulate pointers or swap elements to achieve the reversal.

For linked lists, this involves carefully managing three pointers (previous, current, next) to reverse the direction of links. For arrays, we use two pointers from opposite ends, swapping as they move toward each other.

In-place reversal is essential for linked list interviews. It forms the building block for more complex operations like reversing sublists, rotating lists, and checking palindromes with O(1) space.

## Time and Space Complexity

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Reverse entire list | O(n) | O(1) | Single pass |
| Reverse sublist | O(n) | O(1) | Single or two passes |
| Reverse in groups | O(n) | O(1) | Single pass |
| Array reversal | O(n) | O(1) | n/2 swaps |

**Analysis:**
- Time is O(n) because we visit each node/element once
- Space is O(1) because we only use a constant number of pointers/indices
- Recursive reversal uses O(n) space due to call stack

## Key Concepts

### Three-Pointer Technique
For linked lists, maintain three pointers: `prev` (initially null), `curr` (current node), and `next` (saved next pointer). At each step: save next, reverse link, advance all pointers.

### Head and Tail Tracking
When reversing sublists, track the nodes before and after the reversed section. After reversal, connect the unchanged head portion to the new reversed head, and new reversed tail to the unchanged remainder.

### Two-Pointer Array Swap
For arrays, use left and right pointers starting at opposite ends. Swap elements and move pointers toward center until they meet.

## Implementation

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next


def reverse_list(head: ListNode) -> ListNode:
    """
    Reverse entire linked list.

    Args:
        head: Head of linked list

    Returns:
        New head of reversed list

    Example:
        >>> # 1 -> 2 -> 3 -> 4 -> 5
        >>> reverse_list(head)
        >>> # 5 -> 4 -> 3 -> 2 -> 1
    """
    prev = None
    curr = head

    while curr:
        # Save next before breaking the link
        next_temp = curr.next

        # Reverse the link
        curr.next = prev

        # Advance pointers
        prev = curr
        curr = next_temp

    return prev


def reverse_sublist(head: ListNode, left: int, right: int) -> ListNode:
    """
    Reverse nodes from position left to right (1-indexed).

    Args:
        head: Head of linked list
        left: Start position (1-indexed)
        right: End position (1-indexed)

    Returns:
        Head of modified list

    Example:
        >>> # 1 -> 2 -> 3 -> 4 -> 5, left=2, right=4
        >>> reverse_sublist(head, 2, 4)
        >>> # 1 -> 4 -> 3 -> 2 -> 5
    """
    if not head or left == right:
        return head

    # Dummy node simplifies edge cases
    dummy = ListNode(0)
    dummy.next = head
    prev = dummy

    # Move prev to node before left position
    for _ in range(left - 1):
        prev = prev.next

    # Start reversing from left position
    curr = prev.next

    for _ in range(right - left):
        # Remove next node and insert after prev
        next_node = curr.next
        curr.next = next_node.next
        next_node.next = prev.next
        prev.next = next_node

    return dummy.next
```

### Variations

```python
def reverse_k_group(head: ListNode, k: int) -> ListNode:
    """Reverse nodes in groups of k."""
    dummy = ListNode(0)
    dummy.next = head
    prev_group_end = dummy

    while True:
        # Check if k nodes remain
        kth = prev_group_end
        for _ in range(k):
            kth = kth.next
            if not kth:
                return dummy.next

        # Remember next group start
        next_group_start = kth.next

        # Reverse k nodes
        prev = next_group_start
        curr = prev_group_end.next

        for _ in range(k):
            next_temp = curr.next
            curr.next = prev
            prev = curr
            curr = next_temp

        # Connect to previous group
        group_start = prev_group_end.next  # Now end of reversed group
        prev_group_end.next = prev  # prev is now head of reversed group
        prev_group_end = group_start  # Move to end for next iteration

    return dummy.next


def reverse_alternating_k(head: ListNode, k: int) -> ListNode:
    """Reverse every other k nodes."""
    dummy = ListNode(0)
    dummy.next = head
    prev = dummy
    reverse = True

    while prev.next:
        if reverse:
            # Reverse k nodes
            curr = prev.next
            for _ in range(k - 1):
                if not curr.next:
                    break
                next_node = curr.next
                curr.next = next_node.next
                next_node.next = prev.next
                prev.next = next_node
            prev = curr
        else:
            # Skip k nodes
            for _ in range(k):
                if not prev.next:
                    break
                prev = prev.next

        reverse = not reverse

    return dummy.next


def reverse_array_in_place(arr: list[int]) -> list[int]:
    """Reverse array using two pointers."""
    left, right = 0, len(arr) - 1

    while left < right:
        arr[left], arr[right] = arr[right], arr[left]
        left += 1
        right -= 1

    return arr


def rotate_array(nums: list[int], k: int) -> None:
    """Rotate array right by k positions using reversal."""
    n = len(nums)
    k = k % n  # Handle k > n

    def reverse(start, end):
        while start < end:
            nums[start], nums[end] = nums[end], nums[start]
            start += 1
            end -= 1

    # Reverse all, then reverse first k, then reverse rest
    reverse(0, n - 1)
    reverse(0, k - 1)
    reverse(k, n - 1)
```

## Common Patterns

### Pattern 1: Reverse Entire List
**When to use:** Need to reverse all links in a linked list

**Approach:**
1. Initialize prev = null, curr = head
2. While curr exists: save next, reverse link, advance pointers
3. Return prev as new head

**Example problems:** Reverse Linked List, Palindrome Linked List

### Pattern 2: Reverse Sublist
**When to use:** Reverse only a portion of the list

**Approach:**
1. Navigate to node before reversal starts
2. Reverse the specified section
3. Reconnect the reversed section to unchanged parts

**Example problems:** Reverse Linked List II, Rotate List

### Pattern 3: Reverse in Groups
**When to use:** Reverse every k consecutive nodes

**Approach:**
1. Check if k nodes remain
2. Reverse k nodes
3. Connect reversed group to previous group
4. Move to next group

**Example problems:** Reverse Nodes in k-Group, Swap Nodes in Pairs

### Pattern 4: Rotation via Reversal
**When to use:** Rotate array or list by k positions

**Approach:**
1. Reverse the entire structure
2. Reverse first k elements
3. Reverse remaining elements

**Example problems:** Rotate Array, Rotate List

## Interview Tips

### Questions to Ask the Interviewer
- Should I reverse in-place or can I use extra space?
- For sublist reversal: are positions 0-indexed or 1-indexed?
- For k-group reversal: what if fewer than k nodes remain?
- Can the list be modified or should I return a new list?

### Common Mistakes to Avoid
- Losing track of next pointer before reversing link
- Off-by-one errors with position counting
- Forgetting to handle edge cases (empty list, single node)
- Not reconnecting reversed section properly in sublist problems

### Optimization Opportunities
- Use dummy node to simplify head manipulation
- Iterative is O(1) space; avoid recursion for large lists
- For rotation, use modulo to handle k > length

### What Interviewers Look For
- Correct pointer manipulation without losing references
- Clean handling of edge cases
- Understanding of why iterative is O(1) space vs recursive O(n)
- Ability to break down complex reversal into simpler steps

## Corner Cases

- **Empty list:** Return null immediately
- **Single node:** Already reversed, return as-is
- **k = list length:** Full reversal
- **k > list length:** For rotation, use k % length
- **Sublist equals full list:** Equivalent to full reversal
- **left = right:** No reversal needed
- **Odd vs even length:** Both work correctly

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Reverse Linked List | Easy | [LeetCode 206](https://leetcode.com/problems/reverse-linked-list) | Basic reversal |
| Palindrome Linked List | Easy | [LeetCode 234](https://leetcode.com/problems/palindrome-linked-list) | Reverse half + compare |
| Reverse Linked List II | Medium | [LeetCode 92](https://leetcode.com/problems/reverse-linked-list-ii) | Sublist reversal |
| Swap Nodes in Pairs | Medium | [LeetCode 24](https://leetcode.com/problems/swap-nodes-in-pairs) | k=2 group reversal |
| Reverse Nodes in k-Group | Hard | [LeetCode 25](https://leetcode.com/problems/reverse-nodes-in-k-group) | General k-group |
| Rotate List | Medium | [LeetCode 61](https://leetcode.com/problems/rotate-list) | Linked list rotation |
| Rotate Array | Medium | [LeetCode 189](https://leetcode.com/problems/rotate-array) | Array rotation via reversal |

### Recommended Practice Order
1. Start with Reverse Linked List for basic mechanics
2. Practice Reverse Linked List II for sublist handling
3. Master Swap Nodes in Pairs as k-group warm-up
4. Challenge with Reverse Nodes in k-Group

## Related Topics

- [Linked Lists](../05-linked-lists/README.md) - Primary domain
- [Fast Slow Pointers](./03-fast-slow-pointers.md) - Often combined with reversal
- [Two Pointers Pattern](./01-two-pointers-pattern.md) - Array reversal technique
- [Recursion](../01-fundamentals/04-recursion-basics.md) - Recursive reversal approach
