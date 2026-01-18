# Linear Search

## Overview

Linear search, also known as sequential search, is the simplest searching algorithm that checks each element of a list one by one until the target is found or the list is exhausted. It works on both sorted and unsorted data, making it universally applicable but not particularly efficient for large datasets.

The algorithm's simplicity makes it useful in scenarios where the data is unsorted, the dataset is small, or the search is performed only once. While binary search is faster for sorted data, linear search requires no preprocessing and works with any data structure that supports iteration.

In technical interviews, linear search often appears as a baseline comparison for more efficient algorithms. Understanding when linear search is acceptable (small n, unsorted data, one-time search) versus when better alternatives exist is crucial. It also frequently appears in problems where you need to find specific elements, count occurrences, or validate array properties.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Search | O(1) | O(n) | O(n) | O(1) |
| Find All | O(n) | O(n) | O(n) | O(k) |

**Analysis:**
- **Best case O(1):** Target is the first element
- **Average/Worst case O(n):** Must examine half or all elements on average
- **Space O(1):** Only uses a constant amount of extra memory for the loop variable
- **Find All O(k):** Where k is the number of matches to return

## Key Concepts

### Sequential Traversal
Linear search visits each element in sequence from start to end. Unlike binary search, it doesn't rely on any ordering property of the data. This makes it work with linked lists, unsorted arrays, and any iterable container.

### Early Termination
When searching for a single element, the algorithm terminates as soon as a match is found. This optimization means best-case performance is O(1). For "find all" variations, the entire collection must be traversed.

### Sentinel Linear Search
A minor optimization places the target at the end of the array (as a sentinel), eliminating the bounds check inside the loop. After the loop, we check if we found the real target or the sentinel. This reduces the number of comparisons per iteration from 2 to 1.

## Implementation

```python
from typing import List, Optional

def linear_search(arr: List[int], target: int) -> int:
    """
    Search for target in array using linear scan.

    Args:
        arr: List of elements to search
        target: Value to find

    Returns:
        Index of target if found, -1 otherwise

    Example:
        >>> linear_search([4, 2, 7, 1, 9], 7)
        2
        >>> linear_search([4, 2, 7, 1, 9], 5)
        -1
    """
    for i, val in enumerate(arr):
        if val == target:
            return i
    return -1


def linear_search_all(arr: List[int], target: int) -> List[int]:
    """
    Find all indices where target appears.

    Args:
        arr: List of elements to search
        target: Value to find

    Returns:
        List of all indices containing target

    Example:
        >>> linear_search_all([1, 2, 3, 2, 4, 2], 2)
        [1, 3, 5]
    """
    indices = []
    for i, val in enumerate(arr):
        if val == target:
            indices.append(i)
    return indices
```

### Variations

```python
def sentinel_linear_search(arr: List[int], target: int) -> int:
    """
    Linear search with sentinel optimization.

    Places target at end to eliminate bounds checking.
    Modifies array temporarily (restore after search).
    """
    if not arr:
        return -1

    n = len(arr)
    last = arr[-1]
    arr[-1] = target  # Place sentinel

    i = 0
    while arr[i] != target:
        i += 1

    arr[-1] = last  # Restore original value

    # Check if we found real target or sentinel
    if i < n - 1 or last == target:
        return i
    return -1


def linear_search_recursive(arr: List[int], target: int, index: int = 0) -> int:
    """Recursive implementation of linear search."""
    if index >= len(arr):
        return -1
    if arr[index] == target:
        return index
    return linear_search_recursive(arr, target, index + 1)
```

## Common Patterns

### Pattern 1: Find First/Last Occurrence
**When to use:** Need the first or last position of an element in unsorted data

**Approach:**
1. For first: iterate forward, return on first match
2. For last: iterate backward, or track last seen index
3. Return -1 if not found

**Example problems:** Find first negative number, find last zero

### Pattern 2: Count Occurrences
**When to use:** Need to count how many times a value appears

**Approach:**
1. Initialize counter to 0
2. Iterate through all elements
3. Increment counter for each match
4. Return final count

**Example problems:** Count frequency, find majority element (brute force)

### Pattern 3: Search with Condition
**When to use:** Finding elements matching complex criteria

**Approach:**
1. Define predicate function
2. Iterate through elements
3. Return first/all elements satisfying predicate

**Example problems:** Find first even number, find elements > threshold

## Interview Tips

### Questions to Ask the Interviewer
- Is the array sorted? (If yes, consider binary search)
- How large is the dataset? (If small, linear is fine)
- Will this search be performed multiple times? (Consider preprocessing)
- What should I return if element not found?

### Common Mistakes to Avoid
- Using linear search on sorted data when binary search would be O(log n)
- Forgetting to handle empty array case
- Not considering whether to return index or value
- Off-by-one errors with indexing

### Optimization Opportunities
- If data will be searched multiple times, sort it first for binary search
- Use a hash set for O(1) lookups if memory permits
- Move frequently accessed elements to the front (self-organizing list)

### What Interviewers Look For
- Understanding of when linear search is appropriate
- Ability to explain trade-offs vs binary search
- Clean, bug-free implementation
- Edge case handling (empty array, not found)

## Corner Cases

- **Empty input:** Return -1 or empty list immediately
- **Single element:** Check if it matches target
- **All same elements:** Handle correctly for find all variants
- **Target not present:** Return -1 (not found indicator)
- **Target at boundaries:** First or last element should be found correctly
- **Large arrays:** Consider if O(n) time is acceptable for the use case

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Search Insert Position | Easy | [LeetCode 35](https://leetcode.com/problems/search-insert-position) | Can use linear, better with binary |
| Find Numbers with Even Digits | Easy | [LeetCode 1295](https://leetcode.com/problems/find-numbers-with-even-number-of-digits) | Linear scan with condition |
| Check If N and Its Double Exist | Easy | [LeetCode 1346](https://leetcode.com/problems/check-if-n-and-its-double-exist) | Linear search variant |
| Find All Numbers Disappeared | Easy | [LeetCode 448](https://leetcode.com/problems/find-all-numbers-disappeared-in-an-array) | Track all occurrences |
| Find Lucky Integer | Easy | [LeetCode 1394](https://leetcode.com/problems/find-lucky-integer-in-an-array) | Count and search |

### Recommended Practice Order
1. Start with basic search problems to understand iteration
2. Practice problems requiring count or find-all operations
3. Compare your O(n) solutions with optimized O(log n) approaches

## Related Topics

- [Binary Search](./02-binary-search.md) - Faster search for sorted data
- [Array Basics](../02-arrays/01-array-basics.md) - Fundamental array operations
- [Two Pointers](../02-arrays/03-two-pointers.md) - Often combined with searching
- [Hash Tables](../04-hashing/01-hash-table-basics.md) - O(1) lookup alternative
