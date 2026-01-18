# Array Basics

## Overview

An array is a collection of elements stored at contiguous memory locations. Each element can be accessed directly using its index, making arrays the most fundamental data structure in computer science. Arrays provide O(1) random access, which is their primary advantage over other data structures like linked lists.

In technical interviews, arrays are everywhere. Almost every coding problem involves arrays in some form, whether as the primary data structure or as part of a solution. Understanding how arrays work at a low level—contiguous memory, cache efficiency, and the trade-offs of different operations—is essential for writing efficient code.

Python's `list` is actually a dynamic array that handles resizing automatically. While this abstraction is convenient, understanding the underlying mechanics helps you reason about performance and choose the right approach for each problem.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Access by index | O(1) | O(1) | O(1) | O(1) |
| Search (unsorted) | O(1) | O(n) | O(n) | O(1) |
| Search (sorted) | O(1) | O(log n) | O(log n) | O(1) |
| Insert at end | O(1) | O(1)* | O(n)* | O(1) |
| Insert at beginning | O(n) | O(n) | O(n) | O(1) |
| Insert at middle | O(n) | O(n) | O(n) | O(1) |
| Delete at end | O(1) | O(1) | O(1) | O(1) |
| Delete at beginning | O(n) | O(n) | O(n) | O(1) |

*Amortized O(1) for dynamic arrays; see [Dynamic Arrays](./02-dynamic-arrays.md)

**Analysis:**
- O(1) access is possible because we can calculate the exact memory address: `base_address + (index × element_size)`
- Insert/delete at beginning is O(n) because all subsequent elements must be shifted
- Search is O(n) for unsorted arrays because we may need to check every element

## Key Concepts

### Contiguous Memory

Arrays store elements in consecutive memory addresses. This has important implications:

```python
# Conceptual memory layout (not actual Python code)
# If array starts at address 1000 and each int is 4 bytes:
# arr[0] → address 1000
# arr[1] → address 1004
# arr[2] → address 1008
# ...
# arr[i] → address 1000 + (i × 4)

arr = [10, 20, 30, 40, 50]
# Accessing arr[3] is O(1) - direct calculation to memory address
```

### Indexing: Zero-Based vs One-Based

Most programming languages use zero-based indexing:

```python
arr = ['a', 'b', 'c', 'd', 'e']

# Zero-based indexing
print(arr[0])   # 'a' - first element
print(arr[4])   # 'e' - last element (length - 1)
print(arr[-1])  # 'e' - Python's negative indexing

# Common patterns
n = len(arr)
first = arr[0]
last = arr[n - 1]  # or arr[-1]
```

### Static vs Dynamic Arrays

Static arrays have fixed size, while dynamic arrays can grow:

```python
# Python lists are dynamic arrays
arr = []
arr.append(1)  # Array grows automatically
arr.append(2)
arr.append(3)

# In interviews, you may need to implement with static arrays
def create_fixed_array(size: int) -> list:
    """Create array with fixed capacity."""
    return [None] * size
```

### Cache Locality

Contiguous memory means better cache performance:

```python
# Arrays have good cache locality - elements near each other
# in memory are likely in the same cache line

# This is fast (sequential access):
def sum_array(arr: list) -> int:
    total = 0
    for x in arr:
        total += x
    return total

# Linked lists have poor cache locality - nodes scattered in memory
# This makes arrays faster for iteration despite same O(n) complexity
```

## Implementation

```python
def array_operations_demo(arr: list) -> dict:
    """
    Demonstrate basic array operations with complexity notes.

    Args:
        arr: Input list to demonstrate operations on

    Returns:
        Dictionary with results of various operations
    """
    if not arr:
        return {"error": "Empty array"}

    results = {}

    # O(1) - Access by index
    results["first"] = arr[0]
    results["last"] = arr[-1]

    # O(n) - Linear search
    def find_index(target):
        for i, val in enumerate(arr):
            if val == target:
                return i
        return -1

    results["index_of_first"] = find_index(arr[0])

    # O(1) - Get length (Python caches this)
    results["length"] = len(arr)

    # O(n) - Find min/max (must check all elements)
    results["min"] = min(arr)
    results["max"] = max(arr)

    return results


def traverse_array(arr: list) -> None:
    """
    Multiple ways to traverse an array.

    Args:
        arr: List to traverse
    """
    # Method 1: Simple iteration
    for element in arr:
        print(element)

    # Method 2: Index-based (when you need the index)
    for i in range(len(arr)):
        print(f"Index {i}: {arr[i]}")

    # Method 3: Enumerate (best of both worlds)
    for i, element in enumerate(arr):
        print(f"Index {i}: {element}")

    # Method 4: Reverse iteration
    for element in reversed(arr):
        print(element)

    # Method 5: Reverse with index
    for i in range(len(arr) - 1, -1, -1):
        print(f"Index {i}: {arr[i]}")
```

### Common Array Operations

```python
def common_operations():
    """Demonstrate common array operations in Python."""
    arr = [1, 2, 3, 4, 5]

    # Slicing - O(k) where k is slice size
    first_three = arr[:3]      # [1, 2, 3]
    last_two = arr[-2:]        # [4, 5]
    middle = arr[1:4]          # [2, 3, 4]
    reversed_arr = arr[::-1]   # [5, 4, 3, 2, 1]

    # Copying - O(n)
    shallow_copy = arr[:]
    import copy
    deep_copy = copy.deepcopy(arr)

    # Concatenation - O(n + m)
    combined = arr + [6, 7, 8]

    # Membership test - O(n) for lists!
    exists = 3 in arr  # True

    # Count occurrences - O(n)
    count = arr.count(3)  # 1

    # Find index - O(n)
    idx = arr.index(3)  # 2

    return {
        "first_three": first_three,
        "last_two": last_two,
        "reversed": reversed_arr
    }
```

## Common Patterns

### Pattern 1: Iteration with Index Tracking

**When to use:** When you need both the element and its position

**Approach:**
1. Use `enumerate()` for clean code
2. Track indices for comparisons or modifications

**Example problems:** Find first/last occurrence, track positions

```python
def find_all_indices(arr: list, target: int) -> list:
    """Find all indices where target appears."""
    return [i for i, val in enumerate(arr) if val == target]
```

### Pattern 2: In-Place Modification

**When to use:** When space is constrained (O(1) extra space required)

**Approach:**
1. Modify array elements directly
2. Use swapping instead of creating new arrays
3. Be careful with iteration while modifying

```python
def square_in_place(arr: list) -> None:
    """Square all elements in place."""
    for i in range(len(arr)):
        arr[i] = arr[i] ** 2
```

### Pattern 3: Build Result Array

**When to use:** When you need to create a new array based on conditions

**Approach:**
1. Initialize empty result or pre-sized array
2. Iterate and append/assign based on logic

```python
def filter_positives(arr: list) -> list:
    """Return new array with only positive numbers."""
    return [x for x in arr if x > 0]
```

## Interview Tips

### Questions to Ask the Interviewer

- "Is the array sorted?" (Opens up binary search, two pointers)
- "Can I modify the input array?" (In-place vs extra space)
- "What's the range of values?" (May enable counting sort or bit manipulation)
- "Are there duplicates?" (Affects approach for many problems)
- "What should I return for empty input?"

### Common Mistakes to Avoid

- **Off-by-one errors:** Double-check `<` vs `<=` in loops
- **Modifying while iterating:** Can skip elements or cause errors
- **Assuming O(1) for `in` operator:** It's O(n) for lists, O(1) for sets
- **Forgetting empty array case:** Always check `if not arr`

### Optimization Opportunities

- **Sort first:** If order doesn't matter, sorting enables better algorithms
- **Use hash set:** Convert to set for O(1) lookups instead of O(n)
- **Two pointers:** Avoid nested loops with pointer techniques

### What Interviewers Look For

- Correct handling of edge cases (empty, single element)
- Understanding of time/space trade-offs
- Clean, readable iteration
- Appropriate use of Python idioms (enumerate, slicing)

## Corner Cases

- **Empty array:** Return appropriate default (empty list, None, 0, -1)
- **Single element:** Often the simplest case, but don't forget it
- **All same elements:** Test your logic with [5, 5, 5, 5]
- **Negative numbers:** Affects min/max, product calculations
- **Very large array:** Consider memory usage and timeout
- **Sorted vs unsorted:** Different optimal approaches

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Remove Duplicates from Sorted Array | Easy | [LeetCode 26](https://leetcode.com/problems/remove-duplicates-from-sorted-array) | In-place with two pointers |
| Remove Element | Easy | [LeetCode 27](https://leetcode.com/problems/remove-element) | In-place modification |
| Concatenation of Array | Easy | [LeetCode 1929](https://leetcode.com/problems/concatenation-of-array) | Basic array operations |
| Build Array from Permutation | Easy | [LeetCode 1920](https://leetcode.com/problems/build-array-from-permutation) | Index-based access |
| Shuffle the Array | Easy | [LeetCode 1470](https://leetcode.com/problems/shuffle-the-array) | Interleaving elements |

### Recommended Practice Order

1. Start with Remove Element - simple in-place modification
2. Move to Remove Duplicates - adds sorted array constraint
3. Challenge yourself with more complex in-place problems

## Related Topics

- [Dynamic Arrays](./02-dynamic-arrays.md) - How arrays grow and resize
- [Two Pointers](./03-two-pointers.md) - Efficient array traversal techniques
- [Strings](../03-strings/README.md) - Strings are essentially character arrays
