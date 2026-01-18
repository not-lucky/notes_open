# Linked List Intersection

## Overview

Finding the intersection point of two linked lists means locating the node where two lists merge and share all subsequent nodes. This is a common interview problem that tests understanding of linked list properties and creative problem-solving with space constraints.

The key insight is that after the intersection point, both lists share the exact same nodes (not just values, but the actual node objects in memory). This means we need to find where the two paths converge, not just where they have equal values.

There are multiple approaches to solve this problem, each with different trade-offs. The two-pointer approach is particularly elegant—by traversing both lists and switching to the other list's head upon reaching the end, the pointers will meet at the intersection (or both reach None simultaneously if no intersection exists).

## Time and Space Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Two-pointer switching | O(n + m) | O(1) | Most elegant |
| Length difference | O(n + m) | O(1) | Calculate lengths first |
| Hash set | O(n + m) | O(n) | Store all nodes from one list |
| Brute force | O(n × m) | O(1) | Check each pair |

**Analysis:**
- Two-pointer and length difference are optimal: O(n + m) time, O(1) space
- Hash set trades space for simpler logic
- Brute force is only acceptable for very small lists

## Key Concepts

### What Is an Intersection?

```
List A:     a1 -> a2 ↘
                      c1 -> c2 -> c3 -> None
List B:  b1 -> b2 -> b3 ↗

Intersection at c1: Both lists share nodes c1, c2, c3.
After intersection, they follow the same path.

NOT an intersection (just equal values):
List A: 1 -> 2 -> 3 -> None
List B: 4 -> 2 -> 5 -> None
        These 2's are different nodes that happen to have the same value.
```

### Two-Pointer Switching Intuition

```
List A: a1 -> a2 -> c1 -> c2 -> None  (length = 4)
List B: b1 -> b2 -> b3 -> c1 -> c2 -> None  (length = 5)

Pointer pA starts at a1, pointer pB starts at b1.

When pA reaches end, switch to head of B.
When pB reaches end, switch to head of A.

pA path: a1 -> a2 -> c1 -> c2 -> None -> b1 -> b2 -> b3 -> [c1]
pB path: b1 -> b2 -> b3 -> c1 -> c2 -> None -> a1 -> a2 -> [c1]
                                                           ↑
                                                    Both at c1!

Why it works:
- pA travels: len(A) + len(B) - len(common) steps to intersection
- pB travels: len(B) + len(A) - len(common) steps to intersection
- Same distance! They meet at intersection.
```

### Length Difference Approach

```
List A: a1 -> a2 -> c1 -> c2 -> None  (length = 4)
List B: b1 -> b2 -> b3 -> c1 -> c2 -> None  (length = 5)

Difference = 5 - 4 = 1

Advance longer list by difference:
pB: b1 -> [b2] (now at same "distance from end" as pA)
pA: [a1]

Now traverse together:
pA: a1 -> a2 -> c1 ← meet here
pB: b2 -> b3 -> c1 ← meet here
```

## Implementation

```python
class ListNode:
    def __init__(self, val: int = 0, next: 'ListNode' = None):
        self.val = val
        self.next = next


def get_intersection_node(headA: ListNode, headB: ListNode) -> ListNode:
    """
    Find the node where two linked lists intersect.

    Two-pointer switching approach:
    - Each pointer traverses its own list, then switches to other list
    - They meet at intersection or both reach None

    Time: O(n + m)
    Space: O(1)

    Args:
        headA: Head of first list
        headB: Head of second list

    Returns:
        Intersection node, or None if no intersection
    """
    if not headA or not headB:
        return None

    pA = headA
    pB = headB

    # Traverse until they meet (at intersection or both None)
    while pA != pB:
        # Switch to other list's head when reaching end
        pA = pA.next if pA else headB
        pB = pB.next if pB else headA

    return pA  # Either intersection node or None


def get_intersection_length_method(headA: ListNode, headB: ListNode) -> ListNode:
    """
    Find intersection using length difference approach.

    1. Calculate lengths of both lists
    2. Advance longer list by difference
    3. Traverse together until they meet

    Time: O(n + m)
    Space: O(1)
    """
    if not headA or not headB:
        return None

    # Calculate lengths
    def get_length(head):
        length = 0
        while head:
            length += 1
            head = head.next
        return length

    lenA = get_length(headA)
    lenB = get_length(headB)

    # Advance longer list
    pA, pB = headA, headB
    if lenA > lenB:
        for _ in range(lenA - lenB):
            pA = pA.next
    else:
        for _ in range(lenB - lenA):
            pB = pB.next

    # Traverse together
    while pA != pB:
        pA = pA.next
        pB = pB.next

    return pA


def get_intersection_hash_set(headA: ListNode, headB: ListNode) -> ListNode:
    """
    Find intersection using hash set.

    Store all nodes from list A, then traverse B looking for match.

    Time: O(n + m)
    Space: O(n)
    """
    if not headA or not headB:
        return None

    # Store all nodes from A
    nodes_in_A = set()
    current = headA
    while current:
        nodes_in_A.add(current)  # Store node reference, not value
        current = current.next

    # Find first node in B that's also in A
    current = headB
    while current:
        if current in nodes_in_A:
            return current
        current = current.next

    return None


def has_intersection(headA: ListNode, headB: ListNode) -> bool:
    """
    Check if two lists intersect (without finding the node).

    If they intersect, they must share the same tail.

    Time: O(n + m)
    Space: O(1)
    """
    if not headA or not headB:
        return False

    # Find tails
    tailA = headA
    while tailA.next:
        tailA = tailA.next

    tailB = headB
    while tailB.next:
        tailB = tailB.next

    # If same tail node, they intersect
    return tailA == tailB


def get_intersection_length_after(headA: ListNode, headB: ListNode) -> int:
    """
    Get length of the shared portion after intersection.

    Returns 0 if no intersection.
    """
    intersection = get_intersection_node(headA, headB)

    if not intersection:
        return 0

    length = 0
    while intersection:
        length += 1
        intersection = intersection.next

    return length
```

### Intersection with Cycle

```python
def get_intersection_with_cycle(headA: ListNode, headB: ListNode) -> ListNode:
    """
    Handle case where lists might have cycles.

    If both lists share a cycle, they must intersect somewhere.
    The intersection could be in the non-cyclic part or in the cycle itself.

    This is more complex and usually not asked in interviews,
    but understanding it deepens cycle detection mastery.
    """
    def detect_cycle(head):
        """Return a node in the cycle, or None if no cycle."""
        if not head:
            return None
        slow = fast = head
        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next
            if slow == fast:
                return slow
        return None

    cycleA = detect_cycle(headA)
    cycleB = detect_cycle(headB)

    # Case 1: Neither has a cycle - use standard algorithm
    if not cycleA and not cycleB:
        return get_intersection_node(headA, headB)

    # Case 2: One has cycle, other doesn't - no intersection possible
    if (cycleA is None) != (cycleB is None):
        return None

    # Case 3: Both have cycles
    # Check if they share the same cycle
    if cycleA == cycleB:
        # Intersection in non-cyclic part
        # Temporarily break cycle and use standard algorithm
        # (complex to implement correctly)
        pass
    else:
        # Check if cycleA can reach cycleB within the cycle
        current = cycleA.next
        while current != cycleA:
            if current == cycleB:
                return cycleA  # or cycleB, both are valid intersection points
            current = current.next
        return None  # Different cycles, no intersection
```

## Common Patterns

### Pattern 1: Two-Pointer Switching

**When to use:** Finding intersection with O(1) space

**Approach:**
1. Start pointers at each head
2. Move forward; switch to other list's head at end
3. They meet at intersection or both reach None

```python
def find_intersection(headA, headB):
    if not headA or not headB:
        return None
    pA, pB = headA, headB
    while pA != pB:
        pA = pA.next if pA else headB
        pB = pB.next if pB else headA
    return pA
```

**Example problems:** Intersection of Two Linked Lists

### Pattern 2: Length Alignment

**When to use:** When you want to understand the approach step by step

**Approach:**
1. Calculate lengths of both lists
2. Advance longer list's pointer by difference
3. Move both together until they meet

```python
def find_intersection_length(headA, headB):
    def length(head):
        count = 0
        while head:
            count += 1
            head = head.next
        return count

    lenA, lenB = length(headA), length(headB)
    pA, pB = headA, headB

    # Align starting positions
    while lenA > lenB:
        pA = pA.next
        lenA -= 1
    while lenB > lenA:
        pB = pB.next
        lenB -= 1

    # Find intersection
    while pA != pB:
        pA = pA.next
        pB = pB.next

    return pA
```

**Example problems:** Intersection of Two Linked Lists

### Pattern 3: Tail Check for Quick Detection

**When to use:** Just need to know IF lists intersect

**Approach:**
1. Traverse to tail of each list
2. If same tail node, they intersect

```python
def has_intersection(headA, headB):
    if not headA or not headB:
        return False

    # Find tails
    tailA = headA
    while tailA.next:
        tailA = tailA.next

    tailB = headB
    while tailB.next:
        tailB = tailB.next

    return tailA == tailB
```

**Example problems:** Quick check before full intersection finding

### Pattern 4: Create Cycle to Use Cycle Detection

**When to use:** Alternative approach (modifies list temporarily)

**Approach:**
1. Connect tail of list A to head of list A (creates cycle)
2. If B intersects A, B now also has a cycle
3. Use cycle detection on B to find intersection
4. Restore original structure

```python
def find_intersection_via_cycle(headA, headB):
    """
    Create temporary cycle in A, detect it from B.
    WARNING: Modifies list temporarily - must restore!
    """
    if not headA or not headB:
        return None

    # Find tail of A
    tailA = headA
    while tailA.next:
        tailA = tailA.next

    # Create cycle: tailA -> headA
    tailA.next = headA

    # Now if B intersects A, there's a cycle starting from B
    # Use Floyd's algorithm on B
    result = detect_cycle_start(headB)

    # Restore A (remove cycle)
    tailA.next = None

    return result
```

**Example problems:** Alternative solution for Intersection

## Interview Tips

### Questions to Ask the Interviewer

- "By intersection, do you mean the same node object or same value?"
- "Can either list be empty?"
- "Is there guaranteed to be an intersection?"
- "Should I return the node or the value?"

### Common Mistakes to Avoid

- **Comparing values instead of nodes:** `node1.val == node2.val` is wrong; use `node1 == node2`
- **Not handling no intersection:** Both pointers should eventually be None
- **Infinite loop:** Ensure loop terminates when both are None
- **Modifying without restoring:** If you create a temporary cycle, restore the list

### Optimization Opportunities

- Two-pointer switching is optimal: O(n + m) time, O(1) space
- Hash set approach trades O(n) space for simpler logic
- For quick "does it intersect?" check, just compare tails
- No way to do better than O(n + m) without preprocessing

### What Interviewers Look For

- Understanding that intersection means same node object
- Clean two-pointer implementation
- Correct handling of no intersection case
- Ability to explain why the algorithm works

## Corner Cases

- **No intersection:** Return None (pointers both become None)
- **One list empty:** Return None
- **Both empty:** Return None
- **Same head:** Entire list is shared (head is intersection)
- **Intersection at last node:** Lists only share tail
- **One list is subset:** Shorter list starts at intersection point

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Intersection of Two Linked Lists | Easy | [LeetCode 160](https://leetcode.com/problems/intersection-of-two-linked-lists) | Core problem |
| Linked List Cycle II | Medium | [LeetCode 142](https://leetcode.com/problems/linked-list-cycle-ii) | Related cycle detection |

### Recommended Practice Order

1. Start with Intersection of Two Linked Lists
2. Implement both two-pointer and length difference approaches
3. Understand relationship to cycle detection

## Related Topics

- [Singly Linked List](./01-singly-linked-list.md) - Base operations
- [Fast and Slow Pointers](./04-fast-slow-pointers.md) - Related pointer technique
- [Hash Set Usage](../04-hashing/05-hash-set-usage.md) - Alternative approach
