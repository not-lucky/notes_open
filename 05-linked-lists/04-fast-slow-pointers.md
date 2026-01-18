# Fast and Slow Pointers

## Overview

The fast and slow pointer technique (also known as Floyd's Tortoise and Hare algorithm) uses two pointers moving at different speeds to solve linked list problems efficiently. The slow pointer moves one step at a time while the fast pointer moves two steps, enabling detection of cycles, finding middle elements, and solving other linked list problems in a single pass.

This technique is one of the most important patterns for linked list problems in coding interviews. It eliminates the need for extra space to track visited nodes and avoids multiple traversals that would be required otherwise. The mathematical properties of the two-pointer movement guarantee certain behaviors that we can exploit.

Understanding why this technique works (the mathematics behind it) is as important as knowing how to apply it. When fast moves at 2x speed, the pointers meet at predictable locations, and the distance relationships enable solving problems like finding cycle start points.

## Time and Space Complexity

| Problem | Time | Space | Notes |
|---------|------|-------|-------|
| Cycle detection | O(n) | O(1) | Floyd's algorithm |
| Find middle | O(n) | O(1) | Single pass |
| Find cycle start | O(n) | O(1) | Two-phase algorithm |
| Find cycle length | O(n) | O(1) | Count after meeting |
| Kth from end | O(n) | O(1) | Gap of k between pointers |

**Analysis:**
- All operations are O(n) time because we traverse at most a constant multiple of n nodes
- O(1) space as we only use two pointers regardless of list size
- This is optimal—we can't do better than O(n) without preprocessing

## Key Concepts

### Tortoise and Hare Movement

```
Initial:
    slow, fast
      ↓
    [1] -> [2] -> [3] -> [4] -> [5] -> None

After 1 step (slow += 1, fast += 2):
          slow         fast
           ↓            ↓
    [1] -> [2] -> [3] -> [4] -> [5] -> None

After 2 steps:
                 slow               fast
                  ↓                  ↓
    [1] -> [2] -> [3] -> [4] -> [5] -> None

After 3 steps (fast reaches end):
                        slow              fast
                         ↓                 ↓
    [1] -> [2] -> [3] -> [4] -> [5] -> None
```

### Why They Meet in a Cycle

```
In a cycle, fast gains 1 node per step on slow:
- slow moves 1, fast moves 2
- Gap decreases by 1 each step
- Eventually gap becomes 0 (they meet)

    ┌───────────────────────┐
    ↓                       │
    [1] -> [2] -> [3] -> [4]┘

If slow is at position s and fast at position f:
- Each step: slow -> s+1, fast -> f+2
- Relative speed of fast to slow: 1 node/step
- If cycle length is C, they meet within C steps
```

### Finding Cycle Start

```
List structure:
    [1] -> [2] -> [3] -> [4] -> [5]
                   ↑              │
                   └──────────────┘
    |---- F ----|  |---- C -------|

F = nodes before cycle
C = cycle length

When fast and slow meet at point M (inside cycle):
- slow traveled: F + d (where d = distance into cycle)
- fast traveled: F + d + nC (completed n full cycles)
- fast = 2 * slow: F + d + nC = 2(F + d)
- Simplifying: nC = F + d, so F = nC - d

This means: starting from head and meeting point,
moving same speed, they'll meet at cycle start!
```

## Implementation

```python
class ListNode:
    def __init__(self, val: int = 0, next: 'ListNode' = None):
        self.val = val
        self.next = next


def has_cycle(head: ListNode) -> bool:
    """
    Detect if linked list has a cycle.

    Uses Floyd's cycle detection algorithm.
    Fast pointer moves 2x speed of slow.
    If cycle exists, they will eventually meet.

    Args:
        head: Head of the linked list

    Returns:
        True if cycle exists, False otherwise

    Example:
        1 -> 2 -> 3 -> 4 -> 2 (cycle)
        >>> has_cycle(head)
        True
    """
    if not head or not head.next:
        return False

    slow = head
    fast = head

    while fast and fast.next:
        slow = slow.next       # Move 1 step
        fast = fast.next.next  # Move 2 steps

        if slow == fast:
            return True  # Cycle detected

    return False  # Fast reached end, no cycle


def find_middle(head: ListNode) -> ListNode:
    """
    Find the middle node of linked list.

    When fast reaches end, slow is at middle.
    For even length, returns second middle node.

    Args:
        head: Head of the linked list

    Returns:
        Middle node

    Example:
        [1] -> [2] -> [3] -> [4] -> [5]
                       ↑
                    returns this

        [1] -> [2] -> [3] -> [4]
                       ↑
                    returns this (second middle)
    """
    if not head:
        return None

    slow = head
    fast = head

    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next

    return slow  # slow is at middle


def find_middle_first(head: ListNode) -> ListNode:
    """
    Find middle node (first middle for even length).

    Stop when fast.next.next is None instead of fast.next.

    Example:
        [1] -> [2] -> [3] -> [4]
                ↑
             returns this (first middle)
    """
    if not head:
        return None

    slow = head
    fast = head

    while fast.next and fast.next.next:
        slow = slow.next
        fast = fast.next.next

    return slow


def detect_cycle_start(head: ListNode) -> ListNode:
    """
    Find the node where cycle begins.

    Phase 1: Find meeting point inside cycle
    Phase 2: Move from head and meeting point at same speed

    Args:
        head: Head of the linked list

    Returns:
        Node where cycle starts, or None if no cycle

    Example:
        1 -> 2 -> 3 -> 4 -> 5
                  ↑         │
                  └─────────┘
        Returns node with value 3
    """
    if not head or not head.next:
        return None

    # Phase 1: Detect cycle and find meeting point
    slow = head
    fast = head

    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next

        if slow == fast:
            break
    else:
        return None  # No cycle

    # Phase 2: Find cycle start
    # Reset one pointer to head, keep other at meeting point
    # Move both at same speed - they meet at cycle start
    slow = head
    while slow != fast:
        slow = slow.next
        fast = fast.next

    return slow  # Cycle start


def get_cycle_length(head: ListNode) -> int:
    """
    Get the length of the cycle.

    First detect cycle, then count nodes in cycle.

    Returns:
        Length of cycle, or 0 if no cycle
    """
    if not head or not head.next:
        return 0

    # Find meeting point
    slow = head
    fast = head

    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next

        if slow == fast:
            # Count cycle length
            count = 1
            current = slow.next
            while current != slow:
                count += 1
                current = current.next
            return count

    return 0  # No cycle


def find_kth_from_end(head: ListNode, k: int) -> ListNode:
    """
    Find kth node from the end.

    Move fast pointer k steps ahead, then move both
    until fast reaches end. Slow is at kth from end.

    Args:
        head: Head of the linked list
        k: Position from end (1-indexed)

    Returns:
        Kth node from end, or None if k > length
    """
    fast = head
    slow = head

    # Move fast k steps ahead
    for _ in range(k):
        if not fast:
            return None  # k > length
        fast = fast.next

    # Move both until fast reaches end
    while fast:
        slow = slow.next
        fast = fast.next

    return slow
```

### Visualization of Cycle Detection

```python
def visualize_cycle_detection(head: ListNode) -> None:
    """Print step-by-step cycle detection."""
    slow = head
    fast = head
    step = 0

    print(f"Step {step}: slow at {slow.val}, fast at {fast.val}")

    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        step += 1

        if not fast:
            print(f"Step {step}: slow at {slow.val}, fast reached None")
            break

        print(f"Step {step}: slow at {slow.val}, fast at {fast.val}")

        if slow == fast:
            print(f"Cycle detected! Meeting at node {slow.val}")
            return

    print("No cycle detected")
```

## Common Patterns

### Pattern 1: Cycle Detection

**When to use:** Determine if list has a loop

**Approach:**
1. Initialize slow and fast to head
2. Move slow by 1, fast by 2
3. If they meet, cycle exists
4. If fast reaches None, no cycle

```python
def has_cycle(head: ListNode) -> bool:
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow == fast:
            return True
    return False
```

**Example problems:** Linked List Cycle, Happy Number

### Pattern 2: Middle Finding

**When to use:** Find middle without knowing length

**Approach:**
1. Move slow by 1, fast by 2
2. When fast reaches end, slow is at middle
3. For even length, decide first or second middle

```python
def get_middle(head: ListNode) -> ListNode:
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
    return slow
```

**Example problems:** Middle of Linked List, Sort List, Palindrome Linked List

### Pattern 3: Gap Between Pointers

**When to use:** Find node at specific position from end

**Approach:**
1. Create gap of k between fast and slow
2. Move both at same speed
3. When fast reaches end, slow is at target

```python
def kth_from_end(head: ListNode, k: int) -> ListNode:
    fast = slow = head
    for _ in range(k):
        fast = fast.next
    while fast:
        slow = slow.next
        fast = fast.next
    return slow
```

**Example problems:** Remove Nth From End, Rotate List

### Pattern 4: Split List in Half

**When to use:** Need to work with two halves separately

**Approach:**
1. Find middle using fast/slow
2. Store reference to second half
3. Cut the link at middle

```python
def split_list(head: ListNode) -> tuple:
    """Split list into two halves."""
    if not head or not head.next:
        return head, None

    # Find the node before middle
    slow = head
    fast = head.next  # Start fast one ahead for first middle

    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next

    # slow is at end of first half
    second_half = slow.next
    slow.next = None  # Cut the link

    return head, second_half
```

**Example problems:** Sort List, Reorder List, Palindrome Linked List

## Interview Tips

### Questions to Ask the Interviewer

- "For finding middle, should I return first or second middle for even length?"
- "If there's a cycle, should I return the cycle start or just detect it?"
- "Can I modify the list, or should it remain unchanged?"
- "What should I return if the list is empty?"

### Common Mistakes to Avoid

- **Off-by-one in middle:** Different conditions give first vs second middle
- **Null pointer access:** Always check `fast.next` before `fast.next.next`
- **Wrong initialization:** Starting fast at head.next vs head
- **Forgetting edge cases:** Empty list, single node, two nodes

### Optimization Opportunities

- No space optimization needed—already O(1)
- Combine operations (find middle + split in one pass)
- Use the technique for non-linked-list problems (Happy Number)
- Early termination when possible

### What Interviewers Look For

- Understanding why the technique works mathematically
- Correct handling of even vs odd length lists
- Clean null checks preventing crashes
- Ability to adapt the pattern to variations

## Corner Cases

- **Empty list:** Return None or False immediately
- **Single node:** Handle `fast.next` being None
- **Two nodes:** Careful with middle selection
- **Self-loop:** Single node pointing to itself
- **No cycle:** Fast reaches None
- **k > length:** For kth from end, handle gracefully

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Linked List Cycle | Easy | [LeetCode 141](https://leetcode.com/problems/linked-list-cycle) | Basic cycle detection |
| Middle of Linked List | Easy | [LeetCode 876](https://leetcode.com/problems/middle-of-the-linked-list) | Fast/slow to find middle |
| Linked List Cycle II | Medium | [LeetCode 142](https://leetcode.com/problems/linked-list-cycle-ii) | Find cycle start |
| Remove Nth From End | Medium | [LeetCode 19](https://leetcode.com/problems/remove-nth-node-from-end-of-list) | Gap between pointers |
| Palindrome Linked List | Easy | [LeetCode 234](https://leetcode.com/problems/palindrome-linked-list) | Find middle + reverse |
| Happy Number | Easy | [LeetCode 202](https://leetcode.com/problems/happy-number) | Cycle detection on numbers |
| Reorder List | Medium | [LeetCode 143](https://leetcode.com/problems/reorder-list) | Split + reverse + merge |

### Recommended Practice Order

1. Start with Linked List Cycle for basic detection
2. Move to Middle of Linked List for middle finding
3. Try Linked List Cycle II for cycle start (harder)
4. Challenge yourself with Reorder List combining techniques

## Related Topics

- [Singly Linked List](./01-singly-linked-list.md) - Base structure
- [Reverse Linked List](./05-reverse-linked-list.md) - Often combined with fast/slow
- [Two Pointers](../02-arrays/03-two-pointers.md) - Similar technique for arrays
