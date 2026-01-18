# Interpolation Search

## Overview

Interpolation search is an improved variant of binary search for uniformly distributed sorted data. Instead of always checking the middle element, it estimates the position of the target based on its value relative to the range of values. For uniformly distributed data, this results in O(log log n) average time complexity, making it faster than binary search.

The algorithm uses linear interpolation to guess where the target might be. If you're looking for value 50 in an array ranging from 0 to 100, it makes sense to look near the middle rather than at position 0 or 99. This is exactly what interpolation search does: it calculates a position proportional to the target's value.

While interpolation search can be very fast for uniform data, it degrades to O(n) for non-uniform distributions and has overhead from the position calculation. In interviews, it tests understanding of when algorithm optimization assumptions hold and demonstrates knowledge of specialized search techniques.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Search (uniform) | O(1) | O(log log n) | O(n) | O(1) |
| Search (non-uniform) | O(1) | O(log n) to O(n) | O(n) | O(1) |

**Analysis:**
- **O(log log n) average:** For uniform distribution, each probe dramatically narrows the range
- **O(n) worst case:** If data is exponentially distributed, we may probe each element
- **O(1) space:** Only uses a few variables for indices and calculations
- **Overhead:** Position calculation involves division, which is slower than binary search's shift

## Key Concepts

### Position Estimation Formula
The key formula estimates position based on linear interpolation:

```
pos = left + ((target - arr[left]) * (right - left)) / (arr[right] - arr[left])
```

This assumes the target is located proportionally to its value within the current range.

### Uniform Distribution Assumption
Interpolation search works best when:
- Elements are uniformly distributed
- Values increase roughly linearly from start to end
- No large gaps or clusters in the data

Examples of good data: sequential IDs, timestamps, evenly spaced measurements.

### Comparison with Binary Search
| Aspect | Binary Search | Interpolation Search |
|--------|--------------|---------------------|
| Position choice | Always middle | Estimated by value |
| Best distribution | Any | Uniform |
| Average time | O(log n) | O(log log n) |
| Worst time | O(log n) | O(n) |
| Calculation overhead | Low | Higher (division) |

### Fallback Strategy
A robust implementation should fall back to binary search when:
- The distribution appears non-uniform (many bad probes)
- The estimated position is outside valid bounds
- Division would cause issues (arr[right] == arr[left])

## Implementation

```python
from typing import List

def interpolation_search(arr: List[int], target: int) -> int:
    """
    Search using interpolation for uniformly distributed data.

    Args:
        arr: Sorted list with uniformly distributed elements
        target: Value to find

    Returns:
        Index of target if found, -1 otherwise

    Example:
        >>> interpolation_search([10, 20, 30, 40, 50, 60, 70, 80, 90], 70)
        6
        >>> interpolation_search([10, 20, 30, 40, 50], 35)
        -1
    """
    if not arr:
        return -1

    left, right = 0, len(arr) - 1

    while left <= right and arr[left] <= target <= arr[right]:
        # Avoid division by zero
        if arr[left] == arr[right]:
            if arr[left] == target:
                return left
            break

        # Calculate interpolated position
        pos = left + ((target - arr[left]) * (right - left)) // \
                     (arr[right] - arr[left])

        # Ensure pos is within bounds
        pos = max(left, min(right, pos))

        if arr[pos] == target:
            return pos
        elif arr[pos] < target:
            left = pos + 1
        else:
            right = pos - 1

    return -1


def interpolation_search_recursive(arr: List[int], target: int,
                                    left: int = None, right: int = None) -> int:
    """
    Recursive implementation of interpolation search.

    Example:
        >>> interpolation_search_recursive([1, 2, 3, 4, 5, 6, 7, 8, 9, 10], 7)
        6
    """
    if left is None:
        left = 0
    if right is None:
        right = len(arr) - 1

    # Base cases
    if left > right:
        return -1
    if target < arr[left] or target > arr[right]:
        return -1
    if arr[left] == arr[right]:
        return left if arr[left] == target else -1

    # Calculate position
    pos = left + ((target - arr[left]) * (right - left)) // \
                 (arr[right] - arr[left])
    pos = max(left, min(right, pos))

    if arr[pos] == target:
        return pos
    elif arr[pos] < target:
        return interpolation_search_recursive(arr, target, pos + 1, right)
    else:
        return interpolation_search_recursive(arr, target, left, pos - 1)
```

### Variations

```python
def interpolation_search_with_fallback(arr: List[int], target: int) -> int:
    """
    Interpolation search that falls back to binary search if needed.

    Switches to binary search after too many bad probes.
    """
    if not arr:
        return -1

    left, right = 0, len(arr) - 1
    bad_probes = 0
    max_bad_probes = 3  # Switch after 3 bad interpolation guesses

    while left <= right and arr[left] <= target <= arr[right]:
        if arr[left] == arr[right]:
            return left if arr[left] == target else -1

        # Use interpolation or binary search based on probe history
        if bad_probes < max_bad_probes:
            pos = left + ((target - arr[left]) * (right - left)) // \
                         (arr[right] - arr[left])
            pos = max(left, min(right, pos))
        else:
            pos = left + (right - left) // 2

        if arr[pos] == target:
            return pos
        elif arr[pos] < target:
            # Check if this was a good probe
            if pos < left + (right - left) // 4:
                bad_probes += 1
            left = pos + 1
        else:
            if pos > right - (right - left) // 4:
                bad_probes += 1
            right = pos - 1

    return -1


def string_interpolation_search(strings: List[str], target: str) -> int:
    """
    Interpolation search for sorted strings.

    Uses first character for interpolation position estimate.
    """
    if not strings:
        return -1

    left, right = 0, len(strings) - 1

    while left <= right:
        if strings[left] == strings[right]:
            return left if strings[left] == target else -1

        # Use ordinal of first character for interpolation
        left_ord = ord(strings[left][0]) if strings[left] else 0
        right_ord = ord(strings[right][0]) if strings[right] else 0
        target_ord = ord(target[0]) if target else 0

        if left_ord == right_ord:
            pos = left + (right - left) // 2
        else:
            pos = left + ((target_ord - left_ord) * (right - left)) // \
                         (right_ord - left_ord)

        pos = max(left, min(right, pos))

        if strings[pos] == target:
            return pos
        elif strings[pos] < target:
            left = pos + 1
        else:
            right = pos - 1

    return -1


def interpolation_search_floats(arr: List[float], target: float,
                                 epsilon: float = 1e-9) -> int:
    """
    Interpolation search for floating point numbers.

    Uses epsilon for floating point comparison.
    """
    if not arr:
        return -1

    left, right = 0, len(arr) - 1

    while left <= right and arr[left] - epsilon <= target <= arr[right] + epsilon:
        if abs(arr[right] - arr[left]) < epsilon:
            return left if abs(arr[left] - target) < epsilon else -1

        # Calculate position using float arithmetic
        pos = int(left + ((target - arr[left]) * (right - left)) /
                        (arr[right] - arr[left]))
        pos = max(left, min(right, pos))

        if abs(arr[pos] - target) < epsilon:
            return pos
        elif arr[pos] < target:
            left = pos + 1
        else:
            right = pos - 1

    return -1
```

## Common Patterns

### Pattern 1: Uniformly Distributed Data
**When to use:** Data is known to be uniformly distributed (IDs, timestamps)

**Approach:**
1. Calculate interpolated position
2. Compare and narrow range
3. Benefits from O(log log n) average case

**Example problems:** Phone directory lookup, searching in sensor data

### Pattern 2: Hybrid Search
**When to use:** Distribution unknown or mixed

**Approach:**
1. Start with interpolation search
2. Track probe quality
3. Fall back to binary search if interpolation is poor

**Example problems:** General-purpose search libraries

### Pattern 3: String Dictionary Search
**When to use:** Searching in sorted string arrays

**Approach:**
1. Use character ordinals for interpolation
2. Consider string lengths for better estimates
3. Handle empty strings and prefix similarities

**Example problems:** Dictionary lookup, autocomplete

## Interview Tips

### Questions to Ask the Interviewer
- Is the data uniformly distributed?
- What is the typical data size?
- Are there duplicate elements?
- Is the overhead of division acceptable?

### Common Mistakes to Avoid
- **Division by zero:** Check if arr[left] == arr[right]
- **Integer overflow:** Use appropriate data types for multiplication
- **Out of bounds:** Clamp position to [left, right]
- **Non-uniform data:** Don't assume O(log log n) for all data

### Optimization Opportunities
- Use binary search for small ranges (< 100 elements)
- Cache division results if searching multiple times
- Consider distribution characteristics of specific data

### What Interviewers Look For
- Understanding of when interpolation beats binary search
- Awareness of worst-case degradation
- Correct implementation of position formula
- Handling of edge cases (division by zero, bounds)

## Corner Cases

- **Empty array:** Return -1 immediately
- **Single element:** Check direct match
- **All same elements:** Handle arr[left] == arr[right]
- **Target outside range:** Check arr[left] <= target <= arr[right]
- **Non-uniform distribution:** Falls back to O(n) worst case
- **Integer overflow:** (target - arr[left]) * (right - left) may overflow
- **Negative numbers:** Formula still works, but be careful with division

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Binary Search | Easy | [LeetCode 704](https://leetcode.com/problems/binary-search) | Compare performance |
| Search Insert Position | Easy | [LeetCode 35](https://leetcode.com/problems/search-insert-position) | Adapt for interpolation |
| Search in Sorted Array of Unknown Size | Medium | [LeetCode 702](https://leetcode.com/problems/search-in-a-sorted-array-of-unknown-size) | Combine with exponential |
| Time Based Key-Value Store | Medium | [LeetCode 981](https://leetcode.com/problems/time-based-key-value-store) | Good for timestamps |
| Random Pick with Weight | Medium | [LeetCode 528](https://leetcode.com/problems/random-pick-with-weight) | Prefix sums are uniform |

### Recommended Practice Order
1. Implement basic binary search for comparison baseline
2. Implement interpolation search with test cases
3. Create test data with different distributions
4. Measure performance differences

## Related Topics

- [Binary Search](./02-binary-search.md) - Standard O(log n) approach
- [Exponential Search](./07-exponential-search.md) - For unbounded arrays
- [Linear Search](./01-linear-search.md) - Baseline comparison
- [Hash Tables](../04-hashing/01-hash-table-basics.md) - O(1) average alternative
