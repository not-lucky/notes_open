# Fast Slow Pointers

## Overview

The fast-slow pointer pattern (also called Floyd's tortoise and hare) uses two pointers moving at different speeds through a sequence. The fast pointer moves two steps for every one step of the slow pointer. This simple speed difference enables detecting cycles and finding specific positions without extra space.

The pattern works because in a cycle, the fast pointer will eventually "lap" the slow pointer and catch up. In a non-cyclic sequence, the fast pointer reaches the end first. This mathematical property is the foundation for many linked list and array algorithms.

Fast-slow pointers are essential for linked list interviews. The pattern solves classic problems like cycle detection, finding the middle node, and detecting list intersections with optimal O(n) time and O(1) space.

## Time and Space Complexity

| Application | Time | Space | Notes |
|-------------|------|-------|-------|
| Cycle detection | O(n) | O(1) | Where n is nodes before cycle entry + cycle length |
| Find cycle start | O(n) | O(1) | Additional O(n) after detection |
| Find middle | O(n) | O(1) | Single pass |
| Nth from end | O(n) | O(1) | Single pass with offset |

**Analysis:**
- Time is O(n) because fast pointer traverses at most 2n nodes
- Space is O(1) because we only use two pointer variables
- In a cycle, fast catches slow within cycle_length steps after entering

## Key Concepts

### Cycle Detection (Floyd's Algorithm)
Fast moves 2 steps, slow moves 1 step. If there's a cycle, they will meet inside the cycle. If fast reaches null, there's no cycle. The meeting proves a cycle exists but doesn't identify where.

### Finding Cycle Start
After detection, reset one pointer to head and move both at speed 1. They will meet at the cycle start. This works due to mathematical properties of the distance traveled.

### Finding Middle Element
When fast reaches the end, slow is at the middle. For even-length lists, this gives the second middle node (or first, depending on initialization).

## Implementation

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next


def has_cycle(head: ListNode) -> bool:
    """
    Detect if linked list has a cycle.

    Args:
        head: Head of linked list

    Returns:
        True if cycle exists, False otherwise

    Example:
        >>> # List: 1 -> 2 -> 3 -> 2 (cycle back to 2)
        >>> has_cycle(head)
        True
    """
    if not head or not head.next:
        return False

    slow = head
    fast = head

    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next

        if slow == fast:
            return True

    return False


def find_cycle_start(head: ListNode) -> ListNode:
    """
    Find the node where cycle begins.

    Args:
        head: Head of linked list

    Returns:
        Node where cycle starts, or None if no cycle

    Example:
        >>> # List: 1 -> 2 -> 3 -> 4 -> 2 (cycle at node 2)
        >>> find_cycle_start(head).val
        2
    """
    if not head or not head.next:
        return None

    slow = fast = head

    # Phase 1: Detect cycle
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next

        if slow == fast:
            break
    else:
        return None  # No cycle

    # Phase 2: Find cycle start
    # Reset slow to head, move both at same speed
    slow = head
    while slow != fast:
        slow = slow.next
        fast = fast.next

    return slow


def find_middle(head: ListNode) -> ListNode:
    """
    Find middle node of linked list.

    For even length, returns second middle node.

    Args:
        head: Head of linked list

    Returns:
        Middle node

    Example:
        >>> # List: 1 -> 2 -> 3 -> 4 -> 5
        >>> find_middle(head).val
        3
    """
    if not head:
        return None

    slow = fast = head

    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next

    return slow
```

### Variations

```python
def find_first_middle(head: ListNode) -> ListNode:
    """For even length, returns first middle node."""
    if not head:
        return None

    slow = fast = head

    # Stop one step earlier for even-length lists
    while fast.next and fast.next.next:
        slow = slow.next
        fast = fast.next.next

    return slow


def is_happy_number(n: int) -> bool:
    """
    Determine if n is a happy number.
    Happy number: repeatedly sum squares of digits until 1 or cycle.
    """
    def get_next(num):
        total = 0
        while num > 0:
            digit = num % 10
            total += digit * digit
            num //= 10
        return total

    slow = n
    fast = get_next(n)

    while fast != 1 and slow != fast:
        slow = get_next(slow)
        fast = get_next(get_next(fast))

    return fast == 1


def find_duplicate(nums: list[int]) -> int:
    """
    Find duplicate in array of n+1 integers in range [1, n].

    Uses fast-slow on indices as implicit linked list.
    """
    # Phase 1: Find meeting point
    slow = fast = 0

    while True:
        slow = nums[slow]
        fast = nums[nums[fast]]
        if slow == fast:
            break

    # Phase 2: Find cycle start
    slow = 0
    while slow != fast:
        slow = nums[slow]
        fast = nums[fast]

    return slow
```

## Common Patterns

### Pattern 1: Cycle Detection
**When to use:** Determine if sequence has a cycle (linked list, array indices, number sequences)

**Approach:**
1. Initialize slow and fast to start
2. Move slow by 1, fast by 2
3. If they meet, cycle exists
4. If fast reaches end, no cycle

**Example problems:** Linked List Cycle, Happy Number, Circular Array Loop

### Pattern 2: Find Cycle Start
**When to use:** After detecting cycle, find where cycle begins

**Approach:**
1. First detect cycle and find meeting point
2. Reset one pointer to start
3. Move both at same speed
4. Meeting point is cycle start

**Example problems:** Linked List Cycle II, Find Duplicate Number

### Pattern 3: Find Middle
**When to use:** Need middle element without knowing list length

**Approach:**
1. Initialize both pointers to head
2. Move fast 2x speed of slow
3. When fast reaches end, slow is at middle

**Example problems:** Middle of Linked List, Palindrome Linked List, Reorder List

### Pattern 4: Nth Node from End
**When to use:** Find kth node from end in single pass

**Approach:**
1. Move fast pointer k steps ahead
2. Move both pointers at same speed
3. When fast reaches end, slow is at target

**Example problems:** Remove Nth Node From End, Rotate List

## Interview Tips

### Questions to Ask the Interviewer
- Can the list be empty? Single node?
- If finding cycle, do I need to return the cycle start or just detect?
- For middle element: which one for even-length lists?
- Can I modify the list or must it remain unchanged?

### Common Mistakes to Avoid
- Null pointer dereference: check `fast and fast.next` before moving
- Off-by-one in finding middle (affects palindrome checks)
- Forgetting to handle lists with no cycle in cycle start problems
- Not understanding the math: be able to prove why phase 2 finds cycle start

### Optimization Opportunities
- Fast-slow often replaces O(n) space hashset solution
- Can combine with other operations (e.g., find middle + reverse)
- For arrays, index-following creates implicit linked list

### What Interviewers Look For
- Recognition that cycle = fast-slow pointers
- Correct handling of edge cases (empty, single node)
- Understanding of why the algorithm works
- Clean code without extra variables

## Corner Cases

- **Empty list:** Return null/false immediately
- **Single node:** No cycle possible (unless self-loop)
- **Self-loop:** Node points to itself, cycle exists at first node
- **Two nodes with cycle:** Fast meets slow after one step each
- **Long tail before cycle:** Algorithm still works, just takes longer
- **Even vs odd length:** Different middle behavior

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Linked List Cycle | Easy | [LeetCode 141](https://leetcode.com/problems/linked-list-cycle) | Basic detection |
| Middle of Linked List | Easy | [LeetCode 876](https://leetcode.com/problems/middle-of-the-linked-list) | Basic application |
| Happy Number | Easy | [LeetCode 202](https://leetcode.com/problems/happy-number) | Implicit cycle |
| Linked List Cycle II | Medium | [LeetCode 142](https://leetcode.com/problems/linked-list-cycle-ii) | Find cycle start |
| Palindrome Linked List | Easy | [LeetCode 234](https://leetcode.com/problems/palindrome-linked-list) | Middle + reverse |
| Find the Duplicate Number | Medium | [LeetCode 287](https://leetcode.com/problems/find-the-duplicate-number) | Array as linked list |
| Circular Array Loop | Medium | [LeetCode 457](https://leetcode.com/problems/circular-array-loop) | Complex cycle conditions |

### Recommended Practice Order
1. Start with Linked List Cycle for basic understanding
2. Practice Middle of Linked List for the speed relationship
3. Master Linked List Cycle II for the full algorithm
4. Challenge with Find the Duplicate Number

## Related Topics

- [Linked Lists](../05-linked-lists/README.md) - Primary domain for this pattern
- [Two Pointers Pattern](./01-two-pointers-pattern.md) - Parent pattern family
- [Cycle Detection](../10-graphs/10-detect-cycle.md) - Graph version of cycle detection
