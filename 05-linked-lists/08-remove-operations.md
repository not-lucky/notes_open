# Remove Operations

## Overview

Remove operations on linked lists involve deleting nodes based on various criteria: by position (nth from start/end), by value (first occurrence, all occurrences), or by condition (duplicates). These operations are fundamental interview topics because they test precise pointer manipulation and edge case handling.

The key challenge in removal is maintaining references to both the node to delete and the node before it. Since singly linked lists only have forward pointers, we can't access the previous node directly—we must track it during traversal or use clever techniques like the two-pointer gap method for "nth from end" problems.

Sentinel (dummy) nodes are particularly useful for remove operations because they eliminate special handling when the head itself needs to be removed. This pattern should become second nature for linked list problems.

## Time and Space Complexity

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Remove by position | O(n) | O(1) | Single traversal |
| Remove nth from end | O(n) | O(1) | Two-pointer gap |
| Remove first occurrence | O(n) | O(1) | Stop at first match |
| Remove all occurrences | O(n) | O(1) | Full traversal |
| Remove duplicates (sorted) | O(n) | O(1) | Adjacent comparison |
| Remove duplicates (unsorted) | O(n) | O(n) | Hash set required |

**Analysis:**
- All operations require single traversal: O(n)
- Most use O(1) extra space
- Removing duplicates from unsorted list needs hash set: O(n) space
- Cannot do better than O(n) as we must find the node first

## Key Concepts

### Tracking Previous Node

```python
# Need prev pointer to delete current node in singly linked list
# Can't access prev directly from current

def remove_by_value(head, val):
    prev = None
    curr = head

    while curr:
        if curr.val == val:
            if prev:
                prev.next = curr.next  # Skip curr
            else:
                head = curr.next  # curr was head
            break
        prev = curr
        curr = curr.next

    return head
```

### Dummy Node Simplification

```python
# Without dummy - must handle head removal separately
def remove_without_dummy(head, val):
    # Handle head removal
    while head and head.val == val:
        head = head.next

    if not head:
        return None

    prev = head
    curr = head.next
    while curr:
        if curr.val == val:
            prev.next = curr.next
        else:
            prev = curr
        curr = curr.next

    return head

# With dummy - uniform handling
def remove_with_dummy(head, val):
    dummy = ListNode(0)
    dummy.next = head
    prev = dummy

    while prev.next:
        if prev.next.val == val:
            prev.next = prev.next.next  # Skip
        else:
            prev = prev.next

    return dummy.next
```

### Two-Pointer Gap for Nth From End

```
Remove 2nd from end (n=2):

    1 -> 2 -> 3 -> 4 -> 5 -> None

Create gap of n+1 between fast and slow (using dummy):

    dummy -> 1 -> 2 -> 3 -> 4 -> 5 -> None
      ↑slow                    ↑fast (n+1=3 steps ahead)

Move together until fast reaches None:

    dummy -> 1 -> 2 -> 3 -> 4 -> 5 -> None
                   ↑slow                ↑fast

Now slow.next (node 4) is the node to remove:
    slow.next = slow.next.next

    dummy -> 1 -> 2 -> 3 -> 5 -> None
```

## Implementation

```python
class ListNode:
    def __init__(self, val: int = 0, next: 'ListNode' = None):
        self.val = val
        self.next = next


def remove_nth_from_end(head: ListNode, n: int) -> ListNode:
    """
    Remove the nth node from the end of the list.

    Uses two-pointer technique with gap of n.

    Args:
        head: Head of the linked list
        n: Position from end (1-indexed)

    Returns:
        Head of modified list

    Example:
        1 -> 2 -> 3 -> 4 -> 5, n=2
        Result: 1 -> 2 -> 3 -> 5
    """
    dummy = ListNode(0)
    dummy.next = head
    fast = slow = dummy

    # Move fast n+1 steps ahead
    for _ in range(n + 1):
        fast = fast.next

    # Move together until fast reaches end
    while fast:
        slow = slow.next
        fast = fast.next

    # Remove slow.next
    slow.next = slow.next.next

    return dummy.next


def remove_elements(head: ListNode, val: int) -> ListNode:
    """
    Remove all nodes with the given value.

    Args:
        head: Head of the linked list
        val: Value to remove

    Returns:
        Head of modified list

    Example:
        1 -> 2 -> 6 -> 3 -> 6, val=6
        Result: 1 -> 2 -> 3
    """
    dummy = ListNode(0)
    dummy.next = head
    prev = dummy

    while prev.next:
        if prev.next.val == val:
            prev.next = prev.next.next  # Skip node
        else:
            prev = prev.next

    return dummy.next


def remove_first_occurrence(head: ListNode, val: int) -> ListNode:
    """
    Remove first node with the given value.

    Args:
        head: Head of the linked list
        val: Value to remove

    Returns:
        Head of modified list
    """
    dummy = ListNode(0)
    dummy.next = head
    prev = dummy

    while prev.next:
        if prev.next.val == val:
            prev.next = prev.next.next
            break  # Stop after first
        prev = prev.next

    return dummy.next


def remove_duplicates_sorted(head: ListNode) -> ListNode:
    """
    Remove duplicates from sorted list (keep one of each).

    Args:
        head: Head of sorted linked list

    Returns:
        Head of deduplicated list

    Example:
        1 -> 1 -> 2 -> 3 -> 3
        Result: 1 -> 2 -> 3
    """
    if not head:
        return None

    current = head
    while current.next:
        if current.val == current.next.val:
            current.next = current.next.next  # Skip duplicate
        else:
            current = current.next

    return head


def remove_duplicates_sorted_all(head: ListNode) -> ListNode:
    """
    Remove all nodes that have duplicates (keep none).

    Args:
        head: Head of sorted linked list

    Returns:
        Head of modified list

    Example:
        1 -> 2 -> 3 -> 3 -> 4 -> 4 -> 5
        Result: 1 -> 2 -> 5
    """
    dummy = ListNode(0)
    dummy.next = head
    prev = dummy

    while prev.next:
        current = prev.next

        # Check if current has duplicates
        if current.next and current.val == current.next.val:
            # Skip all nodes with this value
            while current.next and current.val == current.next.val:
                current = current.next
            prev.next = current.next  # Skip all duplicates
        else:
            prev = prev.next

    return dummy.next


def remove_duplicates_unsorted(head: ListNode) -> ListNode:
    """
    Remove duplicates from unsorted list.

    Uses hash set to track seen values.

    Time: O(n)
    Space: O(n)

    Example:
        3 -> 1 -> 2 -> 3 -> 1
        Result: 3 -> 1 -> 2
    """
    if not head:
        return None

    seen = {head.val}
    current = head

    while current.next:
        if current.next.val in seen:
            current.next = current.next.next  # Skip duplicate
        else:
            seen.add(current.next.val)
            current = current.next

    return head


def remove_nodes_greater_right(head: ListNode) -> ListNode:
    """
    Remove every node with a greater node to its right.

    Example:
        5 -> 2 -> 13 -> 3 -> 8
        Result: 13 -> 8

    Approach: Reverse, keep only non-decreasing from left, reverse back.
    """
    # Reverse the list
    prev = None
    curr = head
    while curr:
        curr.next, prev, curr = prev, curr, curr.next
    head = prev

    # Keep only nodes where no larger node came before
    max_val = float('-inf')
    dummy = ListNode(0)
    dummy.next = head
    prev = dummy

    while prev.next:
        if prev.next.val < max_val:
            prev.next = prev.next.next
        else:
            max_val = prev.next.val
            prev = prev.next

    # Reverse back
    prev = None
    curr = dummy.next
    while curr:
        curr.next, prev, curr = prev, curr, curr.next

    return prev


def delete_node_in_place(node: ListNode) -> None:
    """
    Delete a node given only access to that node (not head).

    Trick: Copy next node's value, delete next node.
    Only works if node is not the tail.

    Args:
        node: The node to delete (guaranteed not to be tail)

    Example:
        Given node with value 5 in list: 4 -> 5 -> 1 -> 9
        After: 4 -> 1 -> 9
    """
    # Copy value from next node
    node.val = node.next.val
    # Delete next node
    node.next = node.next.next
```

### Remove with Specific Conditions

```python
def remove_zero_sum_consecutive(head: ListNode) -> ListNode:
    """
    Remove consecutive nodes that sum to zero.

    Example:
        1 -> 2 -> -3 -> 3 -> 1
        Result: 3 -> 1 (because 1 + 2 + (-3) = 0)
    """
    dummy = ListNode(0)
    dummy.next = head

    # prefix_sum -> node mapping
    prefix_sum = 0
    seen = {0: dummy}

    # First pass: record prefix sums
    current = head
    while current:
        prefix_sum += current.val
        seen[prefix_sum] = current
        current = current.next

    # Second pass: skip nodes between same prefix sums
    prefix_sum = 0
    current = dummy
    while current:
        prefix_sum += current.val
        current.next = seen[prefix_sum].next
        current = current.next

    return dummy.next


def remove_kth_occurrence(head: ListNode, val: int, k: int) -> ListNode:
    """
    Remove the kth occurrence of value.

    Example:
        1 -> 2 -> 1 -> 2 -> 1, val=1, k=2
        Result: 1 -> 2 -> 2 -> 1 (second 1 removed)
    """
    dummy = ListNode(0)
    dummy.next = head
    prev = dummy
    count = 0

    while prev.next:
        if prev.next.val == val:
            count += 1
            if count == k:
                prev.next = prev.next.next
                break
        prev = prev.next

    return dummy.next
```

## Common Patterns

### Pattern 1: Dummy Node + Prev Pointer

**When to use:** Most removal operations

**Approach:**
1. Create dummy pointing to head
2. Keep prev pointer, check prev.next
3. Skip by setting prev.next = prev.next.next

```python
def remove_pattern(head, condition):
    dummy = ListNode(0)
    dummy.next = head
    prev = dummy

    while prev.next:
        if condition(prev.next):
            prev.next = prev.next.next
        else:
            prev = prev.next

    return dummy.next
```

**Example problems:** Remove Linked List Elements, Remove Duplicates

### Pattern 2: Two-Pointer Gap

**When to use:** Remove nth from end

**Approach:**
1. Create gap of n between fast and slow
2. Move together until fast reaches end
3. Slow is at position to delete

```python
def remove_nth_from_end(head, n):
    dummy = ListNode(0)
    dummy.next = head
    fast = slow = dummy

    for _ in range(n + 1):
        fast = fast.next

    while fast:
        slow = slow.next
        fast = fast.next

    slow.next = slow.next.next
    return dummy.next
```

**Example problems:** Remove Nth Node From End of List

### Pattern 3: Copy and Skip (Delete Without Head)

**When to use:** Delete node given only that node

**Approach:**
1. Copy next node's value to current
2. Delete next node
3. Only works if not tail

```python
def delete_node(node):
    node.val = node.next.val
    node.next = node.next.next
```

**Example problems:** Delete Node in a Linked List

### Pattern 4: Hash Set for Unsorted Duplicates

**When to use:** Remove duplicates from unsorted list

**Approach:**
1. Track seen values in hash set
2. Skip nodes whose values are already seen

```python
def remove_duplicates_unsorted(head):
    if not head:
        return None

    seen = {head.val}
    current = head

    while current.next:
        if current.next.val in seen:
            current.next = current.next.next
        else:
            seen.add(current.next.val)
            current = current.next

    return head
```

**Example problems:** Remove duplicates from unsorted list

## Interview Tips

### Questions to Ask the Interviewer

- "Is the list sorted?" (affects duplicate removal approach)
- "Should I remove first occurrence or all occurrences?"
- "Is the position 0-indexed or 1-indexed?"
- "What if the node to remove is the head?"

### Common Mistakes to Avoid

- **Forgetting dummy node:** Makes head removal complex
- **Wrong gap for nth from end:** Gap should be n+1 with dummy
- **Not advancing prev correctly:** Only advance when not deleting
- **Assuming access to head:** "Delete node" problem tricks on this

### Optimization Opportunities

- Single pass with two pointers for nth from end
- Early termination when removing first occurrence
- Hash set for unsorted duplicates (trade space for time)
- No optimization needed for sorted duplicates

### What Interviewers Look For

- Clean use of dummy node pattern
- Correct pointer management without losing nodes
- Understanding of different removal variants
- Proper edge case handling

## Corner Cases

- **Empty list:** Return None
- **Single node:** May become empty after removal
- **Remove head:** Dummy node handles this
- **Remove tail:** Need to update previous node's next to None
- **All elements removed:** Return None (via dummy.next)
- **Value not found:** Return original list unchanged
- **n > length:** For nth from end, clarify expected behavior

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Remove Nth Node From End | Medium | [LeetCode 19](https://leetcode.com/problems/remove-nth-node-from-end-of-list) | Two-pointer gap |
| Remove Linked List Elements | Easy | [LeetCode 203](https://leetcode.com/problems/remove-linked-list-elements) | Remove all occurrences |
| Remove Duplicates from Sorted List | Easy | [LeetCode 83](https://leetcode.com/problems/remove-duplicates-from-sorted-list) | Keep one of each |
| Remove Duplicates II | Medium | [LeetCode 82](https://leetcode.com/problems/remove-duplicates-from-sorted-list-ii) | Keep none if duplicated |
| Delete Node in a Linked List | Medium | [LeetCode 237](https://leetcode.com/problems/delete-node-in-a-linked-list) | No head access |
| Remove Zero Sum Consecutive | Medium | [LeetCode 1171](https://leetcode.com/problems/remove-zero-sum-consecutive-nodes-from-linked-list) | Prefix sum technique |

### Recommended Practice Order

1. Start with Remove Linked List Elements for basic removal
2. Move to Remove Nth From End for two-pointer technique
3. Try Remove Duplicates I and II for sorted list patterns
4. Challenge yourself with Remove Zero Sum Consecutive

## Related Topics

- [Singly Linked List](./01-singly-linked-list.md) - Base operations
- [Fast and Slow Pointers](./04-fast-slow-pointers.md) - Related to nth from end
- [Hash Set Usage](../04-hashing/05-hash-set-usage.md) - For unsorted duplicates
