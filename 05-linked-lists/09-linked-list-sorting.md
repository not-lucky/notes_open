# Linked List Sorting

## Overview

Sorting a linked list presents unique challenges compared to sorting arrays because we don't have random access to elements. This makes algorithms like quicksort less efficient (pivot selection becomes O(n)) and favors merge sort, which naturally fits the linked list structure due to its divide-and-conquer approach and sequential access pattern.

Merge sort is the preferred algorithm for sorting linked lists because it achieves O(n log n) time complexity and can be implemented with O(1) extra space (excluding recursion stack). The linked list's ability to split and merge without element shifting makes merge sort particularly elegant for this data structure.

Understanding linked list sorting is important for interviews because it tests your ability to apply algorithms to different data structures, work with pointers, and optimize space usage. The techniques learned here—finding middle, splitting, and merging—are reusable across many linked list problems.

## Time and Space Complexity

| Algorithm | Time | Space | Notes |
|-----------|------|-------|-------|
| Merge Sort | O(n log n) | O(log n)* | *Stack space for recursion |
| Bottom-up Merge Sort | O(n log n) | O(1) | Iterative, truly constant space |
| Insertion Sort | O(n²) | O(1) | Good for nearly sorted |
| Quicksort | O(n log n) avg | O(log n) | O(n²) worst case, less common |

**Analysis:**
- Merge sort is optimal for linked lists: O(n log n) time
- Recursive merge sort uses O(log n) stack space
- Bottom-up merge sort achieves O(1) space
- Insertion sort can be better for small or nearly sorted lists

## Key Concepts

### Why Merge Sort for Linked Lists?

```
Arrays: Random access enables efficient quicksort (O(n log n) average)
        Merge sort needs O(n) extra space for merging

Linked Lists: No random access makes quicksort pivot selection O(n)
              Merge sort needs no extra space - just pointer manipulation
              Finding middle is O(n) but that's acceptable

Winner: Merge Sort for linked lists
```

### Three Key Operations

```
1. SPLIT: Find middle and divide list
   [1] -> [3] -> [2] -> [4] -> [5]
   becomes
   [1] -> [3]    and    [2] -> [4] -> [5]

2. RECURSE: Sort each half (base case: single node is sorted)
   [1] -> [3] sorted   and   [2] -> [4] -> [5] sorted
   becomes
   [1] -> [3]          and   [2] -> [4] -> [5]

3. MERGE: Combine two sorted halves
   [1] -> [3]  +  [2] -> [4] -> [5]
   becomes
   [1] -> [2] -> [3] -> [4] -> [5]
```

### Finding Middle for Split

```python
def get_middle(head):
    """Get node BEFORE middle for clean split."""
    slow = head
    fast = head.next  # Start fast one ahead

    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next

    return slow  # Node before middle

# For list [1, 2, 3, 4, 5]:
# slow ends at [2], which is before middle [3]
# We can then do: mid = slow.next; slow.next = None
```

## Implementation

```python
class ListNode:
    def __init__(self, val: int = 0, next: 'ListNode' = None):
        self.val = val
        self.next = next


def sort_list(head: ListNode) -> ListNode:
    """
    Sort linked list using merge sort.

    Time: O(n log n)
    Space: O(log n) for recursion stack

    Args:
        head: Head of unsorted list

    Returns:
        Head of sorted list

    Example:
        4 -> 2 -> 1 -> 3
        Result: 1 -> 2 -> 3 -> 4
    """
    # Base case: empty or single node
    if not head or not head.next:
        return head

    # Split list into two halves
    mid = get_middle(head)
    right_head = mid.next
    mid.next = None  # Cut the link

    # Recursively sort both halves
    left = sort_list(head)
    right = sort_list(right_head)

    # Merge sorted halves
    return merge(left, right)


def get_middle(head: ListNode) -> ListNode:
    """
    Find the node before the middle.

    For even length, returns first middle's predecessor.
    This allows clean split: mid.next is second half.
    """
    slow = head
    fast = head.next

    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next

    return slow


def merge(l1: ListNode, l2: ListNode) -> ListNode:
    """
    Merge two sorted lists.

    Standard merge using dummy head.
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

    current.next = l1 if l1 else l2

    return dummy.next


def sort_list_bottom_up(head: ListNode) -> ListNode:
    """
    Sort linked list using bottom-up merge sort.

    Truly O(1) space - no recursion.

    Approach:
    - Start with sublists of size 1
    - Merge adjacent pairs
    - Double sublist size and repeat

    Example progression for [4, 2, 1, 3]:
    Size 1: [4], [2], [1], [3] -> merge pairs -> [2,4], [1,3]
    Size 2: [2,4], [1,3] -> merge pairs -> [1,2,3,4]
    """
    if not head or not head.next:
        return head

    # Get length
    length = 0
    current = head
    while current:
        length += 1
        current = current.next

    dummy = ListNode(0)
    dummy.next = head

    size = 1  # Start with sublists of size 1
    while size < length:
        prev = dummy
        current = dummy.next

        while current:
            # Get first sublist of 'size' nodes
            left = current
            right = split(left, size)

            # Get second sublist and pointer to remaining
            current = split(right, size)

            # Merge and connect
            prev = merge_and_connect(prev, left, right)

        size *= 2

    return dummy.next


def split(head: ListNode, size: int) -> ListNode:
    """
    Split off 'size' nodes and return head of remaining.

    Also cuts the link after 'size' nodes.
    """
    if not head:
        return None

    for _ in range(size - 1):
        if head.next:
            head = head.next
        else:
            break

    remaining = head.next
    head.next = None  # Cut
    return remaining


def merge_and_connect(prev: ListNode, l1: ListNode, l2: ListNode) -> ListNode:
    """
    Merge l1 and l2, connect to prev, return new tail.
    """
    current = prev

    while l1 and l2:
        if l1.val <= l2.val:
            current.next = l1
            l1 = l1.next
        else:
            current.next = l2
            l2 = l2.next
        current = current.next

    current.next = l1 if l1 else l2

    # Move to end
    while current.next:
        current = current.next

    return current


def insertion_sort_list(head: ListNode) -> ListNode:
    """
    Sort linked list using insertion sort.

    Good for small lists or nearly sorted lists.
    Time: O(n²) worst, O(n) best (already sorted)
    Space: O(1)
    """
    if not head or not head.next:
        return head

    dummy = ListNode(0)  # Sorted portion starts empty

    current = head
    while current:
        next_to_sort = current.next

        # Find insertion position in sorted portion
        prev = dummy
        while prev.next and prev.next.val < current.val:
            prev = prev.next

        # Insert current after prev
        current.next = prev.next
        prev.next = current

        current = next_to_sort

    return dummy.next


def sort_list_values_only(head: ListNode) -> ListNode:
    """
    Sort by extracting values, sorting, and reassigning.

    Time: O(n log n) for sort
    Space: O(n) for value array

    This is sometimes acceptable if node manipulation isn't the focus.
    """
    if not head:
        return None

    # Extract values
    values = []
    current = head
    while current:
        values.append(current.val)
        current = current.next

    # Sort values
    values.sort()

    # Reassign
    current = head
    for val in values:
        current.val = val
        current = current.next

    return head
```

### Quicksort on Linked List

```python
def sort_list_quicksort(head: ListNode) -> ListNode:
    """
    Sort linked list using quicksort.

    Less common for linked lists due to pivot selection overhead.
    Time: O(n log n) average, O(n²) worst
    Space: O(log n) for recursion

    Uses first element as pivot for simplicity.
    """
    if not head or not head.next:
        return head

    # Partition around first element
    pivot = head
    less_head = less_tail = ListNode(0)
    equal_head = equal_tail = ListNode(0)
    greater_head = greater_tail = ListNode(0)

    current = head
    while current:
        if current.val < pivot.val:
            less_tail.next = current
            less_tail = less_tail.next
        elif current.val > pivot.val:
            greater_tail.next = current
            greater_tail = greater_tail.next
        else:
            equal_tail.next = current
            equal_tail = equal_tail.next
        current = current.next

    # Terminate lists
    less_tail.next = None
    equal_tail.next = None
    greater_tail.next = None

    # Recursively sort less and greater
    sorted_less = sort_list_quicksort(less_head.next)
    sorted_greater = sort_list_quicksort(greater_head.next)

    # Concatenate: less + equal + greater
    return concatenate(sorted_less, equal_head.next, sorted_greater)


def concatenate(l1: ListNode, l2: ListNode, l3: ListNode) -> ListNode:
    """Concatenate three lists."""
    dummy = ListNode(0)
    current = dummy

    for lst in [l1, l2, l3]:
        while lst:
            current.next = lst
            lst = lst.next
            current = current.next

    return dummy.next
```

## Common Patterns

### Pattern 1: Recursive Merge Sort

**When to use:** Standard sorting for linked lists

**Approach:**
1. Find middle using fast/slow pointers
2. Split into two halves
3. Recursively sort each half
4. Merge sorted halves

```python
def merge_sort(head):
    if not head or not head.next:
        return head

    # Split
    mid = get_middle(head)
    right = mid.next
    mid.next = None

    # Sort and merge
    return merge(merge_sort(head), merge_sort(right))
```

**Example problems:** Sort List

### Pattern 2: Bottom-Up Merge Sort

**When to use:** When O(1) space is required

**Approach:**
1. Start with sublists of size 1
2. Merge adjacent pairs
3. Double size and repeat until one list remains

```python
def bottom_up_sort(head):
    length = get_length(head)
    dummy = ListNode(0, head)

    size = 1
    while size < length:
        prev, curr = dummy, dummy.next
        while curr:
            left = curr
            right = split(left, size)
            curr = split(right, size)
            prev = merge_append(prev, left, right)
        size *= 2

    return dummy.next
```

**Example problems:** Sort List with O(1) space constraint

### Pattern 3: Insertion Sort for Nearly Sorted

**When to use:** Small lists or nearly sorted data

**Approach:**
1. Build sorted list from empty
2. Insert each node in correct position
3. O(n) for nearly sorted, O(n²) worst

```python
def insertion_sort(head):
    dummy = ListNode(0)
    while head:
        next_node = head.next
        prev = dummy
        while prev.next and prev.next.val < head.val:
            prev = prev.next
        head.next = prev.next
        prev.next = head
        head = next_node
    return dummy.next
```

**Example problems:** Insertion Sort List

### Pattern 4: Sort Then Process

**When to use:** When problem requires sorted order

**Approach:**
1. Sort the linked list
2. Process sorted list for final result

```python
def process_sorted(head):
    # Sort first
    sorted_head = sort_list(head)

    # Process (e.g., find median, remove duplicates, etc.)
    # ...
```

**Example problems:** Sort + merge, sort + search

## Interview Tips

### Questions to Ask the Interviewer

- "Are there memory constraints?" (affects recursive vs iterative)
- "Is the list nearly sorted?" (insertion sort might be better)
- "Can I modify node values, or must I rearrange nodes?"
- "Is stability required?" (merge sort is stable)

### Common Mistakes to Avoid

- **Wrong middle finding:** Start fast at head.next for clean split
- **Not cutting the link:** Must set mid.next = None to split
- **Modifying values instead of nodes:** Sometimes not allowed
- **Forgetting base case:** Single node or empty is already sorted

### Optimization Opportunities

- Use bottom-up for O(1) space
- Use insertion sort for small sublists
- Detect nearly sorted input for early termination
- Consider parallel merge for very large lists

### What Interviewers Look For

- Correct merge sort implementation
- Understanding of why merge sort fits linked lists
- Clean separation of find-middle, split, merge operations
- Proper edge case handling

## Corner Cases

- **Empty list:** Return None
- **Single node:** Already sorted, return as-is
- **Two nodes:** Simple comparison and swap if needed
- **Already sorted:** Should still work correctly
- **Reverse sorted:** Worst case for some approaches
- **All same values:** Should handle without issues
- **Duplicates:** Merge should be stable

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Sort List | Medium | [LeetCode 148](https://leetcode.com/problems/sort-list) | Classic merge sort |
| Insertion Sort List | Medium | [LeetCode 147](https://leetcode.com/problems/insertion-sort-list) | O(n²) alternative |
| Merge Two Sorted Lists | Easy | [LeetCode 21](https://leetcode.com/problems/merge-two-sorted-lists) | Merge helper |
| Sort Colors | Medium | [LeetCode 75](https://leetcode.com/problems/sort-colors) | Dutch flag for 3 values |

### Recommended Practice Order

1. Start with Merge Two Sorted Lists to master merging
2. Move to Sort List for full merge sort
3. Try Insertion Sort List for the alternative approach

## Related Topics

- [Singly Linked List](./01-singly-linked-list.md) - Base structure
- [Fast and Slow Pointers](./04-fast-slow-pointers.md) - Finding middle
- [Merge Linked Lists](./06-merge-linked-lists.md) - Merge operation
- [Sorting](../11-sorting/README.md) - General sorting algorithms
