# Reverse Linked List

## Overview

Reversing a linked list is a fundamental operation that involves changing the direction of all pointers so that the list runs backward. This operation appears in countless interview problems and is a building block for more complex algorithms like palindrome checking and list reordering.

The key insight is that we're not moving nodes in memory—we're just redirecting pointers. Each node's next pointer, which originally points forward, gets changed to point backward. The challenge is doing this without losing track of nodes in the process.

Mastering both iterative and recursive approaches to reversal is essential. Iterative reversal is more space-efficient (O(1) vs O(n) stack space), while recursive reversal can be more elegant for certain variations. Interviewers often ask for both or ask you to convert between them.

## Time and Space Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Iterative | O(n) | O(1) | Three pointers, constant space |
| Recursive | O(n) | O(n) | Call stack uses n space |
| Partial reverse | O(k) | O(1) | k = section length |

**Analysis:**
- Both approaches visit each node exactly once: O(n)
- Iterative uses constant extra space (three pointers)
- Recursive uses O(n) space due to call stack depth
- For partial reversal, complexity depends on reversed section length

## Key Concepts

### Pointer Redirection Visualization

```
Original:
    1 -> 2 -> 3 -> 4 -> None

After reversal:
    None <- 1 <- 2 <- 3 <- 4

Step by step:
    prev   curr   next
     ↓      ↓      ↓
    None    1  ->  2 -> 3 -> 4 -> None

After step 1:
           prev   curr   next
            ↓      ↓      ↓
    None <- 1      2  ->  3 -> 4 -> None

After step 2:
                  prev   curr   next
                   ↓      ↓      ↓
    None <- 1 <-   2      3  ->  4 -> None

And so on...
```

### Three Pointer Technique

```python
# The three essential pointers:
prev = None      # Points to the already-reversed portion
curr = head      # Points to the current node being processed
next = curr.next # Saves the next node before we redirect curr.next

# In each iteration:
# 1. Save next
# 2. Reverse pointer: curr.next = prev
# 3. Move prev and curr forward
```

### Recursive Intuition

```
reverse([1, 2, 3, 4])
  = reverse([2, 3, 4]) + connect 1 to end
  = [4, 3, 2] + 1
  = [4, 3, 2, 1]

Key: After recursive call returns the new head (4),
     node 2's next still points to node 1.
     We use this: node.next.next = node (2.next.next = 1 means 1 points to 2)
```

## Implementation

```python
class ListNode:
    def __init__(self, val: int = 0, next: 'ListNode' = None):
        self.val = val
        self.next = next


def reverse_iterative(head: ListNode) -> ListNode:
    """
    Reverse linked list iteratively.

    Uses three pointers: prev, curr, next.
    Time: O(n), Space: O(1)

    Args:
        head: Head of the linked list

    Returns:
        New head (original tail)

    Example:
        1 -> 2 -> 3 -> 4 -> None
        becomes
        4 -> 3 -> 2 -> 1 -> None
    """
    prev = None
    curr = head

    while curr:
        # Save next node before redirecting
        next_temp = curr.next

        # Reverse the pointer
        curr.next = prev

        # Move pointers forward
        prev = curr
        curr = next_temp

    return prev  # prev is the new head


def reverse_recursive(head: ListNode) -> ListNode:
    """
    Reverse linked list recursively.

    Base case: empty or single node (return as-is)
    Recursive case: reverse rest, then fix connections

    Time: O(n), Space: O(n) - call stack

    Args:
        head: Head of the linked list

    Returns:
        New head (original tail)
    """
    # Base case: empty list or single node
    if not head or not head.next:
        return head

    # Recursively reverse the rest
    new_head = reverse_recursive(head.next)

    # Fix connections
    # head.next is now the tail of reversed portion
    # Make it point back to head
    head.next.next = head
    head.next = None  # head is now the new tail

    return new_head


def reverse_between(head: ListNode, left: int, right: int) -> ListNode:
    """
    Reverse portion of list from position left to right (1-indexed).

    Example:
        1 -> 2 -> 3 -> 4 -> 5, left=2, right=4
        becomes
        1 -> 4 -> 3 -> 2 -> 5

    Time: O(n), Space: O(1)
    """
    if not head or left == right:
        return head

    # Use dummy to simplify edge cases (reversing from head)
    dummy = ListNode(0)
    dummy.next = head
    prev = dummy

    # Move to node before left
    for _ in range(left - 1):
        prev = prev.next

    # prev is now at position left-1
    # Start reversing from position left
    curr = prev.next

    # Reverse right-left nodes
    for _ in range(right - left):
        # Remove next node and insert after prev
        next_node = curr.next
        curr.next = next_node.next
        next_node.next = prev.next
        prev.next = next_node

    return dummy.next


def reverse_k_group(head: ListNode, k: int) -> ListNode:
    """
    Reverse every k nodes in the list.

    If remaining nodes < k, leave them as-is.

    Example:
        1 -> 2 -> 3 -> 4 -> 5, k=2
        becomes
        2 -> 1 -> 4 -> 3 -> 5

        1 -> 2 -> 3 -> 4 -> 5, k=3
        becomes
        3 -> 2 -> 1 -> 4 -> 5
    """
    # Check if we have k nodes
    count = 0
    curr = head
    while curr and count < k:
        curr = curr.next
        count += 1

    if count < k:
        return head  # Not enough nodes, don't reverse

    # Reverse first k nodes
    prev = None
    curr = head
    for _ in range(k):
        next_temp = curr.next
        curr.next = prev
        prev = curr
        curr = next_temp

    # head is now the tail of reversed portion
    # Recursively process remaining list
    head.next = reverse_k_group(curr, k)

    return prev  # prev is new head


def reverse_alternate_k(head: ListNode, k: int) -> ListNode:
    """
    Reverse alternate k nodes.

    Reverse first k, skip next k, reverse next k, etc.

    Example:
        1 -> 2 -> 3 -> 4 -> 5 -> 6, k=2
        becomes
        2 -> 1 -> 3 -> 4 -> 6 -> 5
    """
    if not head or k <= 1:
        return head

    # Reverse first k nodes
    prev = None
    curr = head
    count = 0

    while curr and count < k:
        next_temp = curr.next
        curr.next = prev
        prev = curr
        curr = next_temp
        count += 1

    # head is now tail of reversed portion
    # Connect to remaining list
    if head:
        head.next = curr

    # Skip k nodes
    count = 0
    while curr and count < k - 1:
        curr = curr.next
        count += 1

    # Recursively process remaining list
    if curr:
        curr.next = reverse_alternate_k(curr.next, k)

    return prev
```

### In-Place Reversal Visualization

```python
def reverse_with_visualization(head: ListNode) -> ListNode:
    """Reverse with step-by-step output."""
    prev = None
    curr = head
    step = 0

    print(f"Initial: prev=None, curr={curr.val if curr else None}")

    while curr:
        next_temp = curr.next

        print(f"\nStep {step + 1}:")
        print(f"  next_temp = {next_temp.val if next_temp else None}")

        curr.next = prev
        print(f"  curr.next = prev ({curr.val}.next = {prev.val if prev else None})")

        prev = curr
        curr = next_temp
        print(f"  prev = {prev.val}, curr = {curr.val if curr else None}")

        step += 1

    print(f"\nFinal: new_head = {prev.val}")
    return prev
```

## Common Patterns

### Pattern 1: Full Reversal

**When to use:** Reverse entire linked list

**Approach:**
1. Initialize prev = None, curr = head
2. In each iteration: save next, reverse pointer, move forward
3. Return prev as new head

```python
def reverse(head: ListNode) -> ListNode:
    prev, curr = None, head
    while curr:
        curr.next, prev, curr = prev, curr, curr.next
    return prev
```

**Example problems:** Reverse Linked List, Palindrome Linked List

### Pattern 2: Partial Reversal (Between Positions)

**When to use:** Reverse only a section of the list

**Approach:**
1. Use dummy node for edge cases
2. Find node before reversal start
3. Reverse the section
4. Reconnect ends

```python
def reverse_section(head: ListNode, left: int, right: int) -> ListNode:
    dummy = ListNode(0, head)
    prev = dummy

    for _ in range(left - 1):
        prev = prev.next

    curr = prev.next
    for _ in range(right - left):
        next_node = curr.next
        curr.next = next_node.next
        next_node.next = prev.next
        prev.next = next_node

    return dummy.next
```

**Example problems:** Reverse Linked List II, Reverse Nodes in k-Group

### Pattern 3: Swap Pairs / Reverse in Groups

**When to use:** Reverse every k nodes as a group

**Approach:**
1. Check if k nodes remain
2. Reverse those k nodes
3. Recursively process remaining
4. Connect reversed portion to recursive result

```python
def swap_pairs(head: ListNode) -> ListNode:
    """Special case of reverse k-group with k=2."""
    if not head or not head.next:
        return head

    # Swap first two
    second = head.next
    head.next = swap_pairs(second.next)
    second.next = head

    return second
```

**Example problems:** Swap Nodes in Pairs, Reverse Nodes in k-Group

### Pattern 4: Reverse + Compare (Palindrome)

**When to use:** Check if list is a palindrome

**Approach:**
1. Find middle using fast/slow pointers
2. Reverse second half
3. Compare first and second halves
4. Optionally restore original structure

```python
def is_palindrome(head: ListNode) -> bool:
    # Find middle
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next

    # Reverse second half
    prev = None
    while slow:
        slow.next, prev, slow = prev, slow, slow.next

    # Compare halves
    left, right = head, prev
    while right:
        if left.val != right.val:
            return False
        left = left.next
        right = right.next

    return True
```

**Example problems:** Palindrome Linked List

## Interview Tips

### Questions to Ask the Interviewer

- "Should I reverse in place or can I create a new list?"
- "For partial reversal, are positions 0-indexed or 1-indexed?"
- "Should I restore the original list after checking (e.g., palindrome)?"
- "For k-group reversal, what if remaining nodes < k?"

### Common Mistakes to Avoid

- **Losing the next pointer:** Must save `next` before redirecting `curr.next`
- **Off-by-one errors:** Careful with 1-indexed vs 0-indexed positions
- **Forgetting to return new head:** Original head is now the tail
- **Not handling edge cases:** Empty list, single node, two nodes

### Optimization Opportunities

- Use iterative over recursive for O(1) space
- Combine with other operations (find middle + reverse in one pass)
- For partial reversal, avoid traversing entire list
- Use Pythonic simultaneous assignment: `curr.next, prev, curr = prev, curr, curr.next`

### What Interviewers Look For

- Clean three-pointer management without losing nodes
- Understanding of both iterative and recursive approaches
- Ability to adapt to variations (partial, k-group)
- Correct edge case handling

## Corner Cases

- **Empty list:** Return None immediately
- **Single node:** Return as-is (already reversed)
- **Two nodes:** Just swap the two nodes
- **Reverse entire list:** left=1, right=length
- **k larger than list:** Don't reverse (for k-group)
- **k = 1:** No reversal needed

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Reverse Linked List | Easy | [LeetCode 206](https://leetcode.com/problems/reverse-linked-list) | Fundamental, practice both approaches |
| Reverse Linked List II | Medium | [LeetCode 92](https://leetcode.com/problems/reverse-linked-list-ii) | Partial reversal |
| Swap Nodes in Pairs | Medium | [LeetCode 24](https://leetcode.com/problems/swap-nodes-in-pairs) | k=2 group reversal |
| Reverse Nodes in k-Group | Hard | [LeetCode 25](https://leetcode.com/problems/reverse-nodes-in-k-group) | General k-group |
| Palindrome Linked List | Easy | [LeetCode 234](https://leetcode.com/problems/palindrome-linked-list) | Reverse + compare |

### Recommended Practice Order

1. Start with Reverse Linked List - master basic reversal
2. Move to Reverse Linked List II - partial reversal
3. Try Swap Nodes in Pairs - group reversal
4. Challenge yourself with Reverse Nodes in k-Group

## Related Topics

- [Singly Linked List](./01-singly-linked-list.md) - Base structure
- [Fast and Slow Pointers](./04-fast-slow-pointers.md) - Finding middle for palindrome
- [Recursion Basics](../01-fundamentals/04-recursion-basics.md) - Recursive reversal foundation
