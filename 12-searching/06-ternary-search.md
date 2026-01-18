# Ternary Search

## Overview

Ternary search is a search algorithm for finding the maximum or minimum of a unimodal function. A unimodal function has a single peak (maximum) or valley (minimum), with values strictly increasing before the extremum and strictly decreasing after it. Unlike binary search which requires monotonicity, ternary search exploits unimodality.

The algorithm divides the search space into three parts using two midpoints (m1 and m2). By comparing f(m1) and f(m2), we determine which third of the space cannot contain the extremum and eliminate it. This gives O(log₃ n) comparisons, which is O(log n) in big-O terms.

Ternary search appears in optimization problems where you need to find a peak or valley in a sequence or function. Common applications include finding the peak of a mountain array, optimizing convex functions, and solving geometric problems. While less common than binary search in interviews, it's essential for certain problem types.

## Time and Space Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Discrete ternary search | O(log₃ n) ≈ O(log n) | O(1) |
| Continuous ternary search | O(log((hi-lo)/ε)) | O(1) |

**Analysis:**
- **log₃ n vs log₂ n:** Ternary search does fewer iterations but 2 comparisons per iteration, so it's comparable to binary search
- **Space O(1):** Only uses constant extra variables
- **Continuous case:** Iterations depend on required precision ε

## Key Concepts

### Unimodal Functions
A function f is unimodal on [a, b] if there exists a point c where:
- f is strictly increasing on [a, c]
- f is strictly decreasing on [c, b]

For minima, reverse the inequalities. The point c is the extremum we want to find.

### Two Probe Points
Ternary search uses two points that divide the interval into thirds:
- m1 = left + (right - left) / 3
- m2 = right - (right - left) / 3

This ensures both points are in the middle third, with m1 < m2.

### Elimination Logic for Maximum
Comparing f(m1) and f(m2):
- If f(m1) < f(m2): maximum is in [m1, right], eliminate [left, m1)
- If f(m1) > f(m2): maximum is in [left, m2], eliminate (m2, right]
- If f(m1) == f(m2): maximum is in [m1, m2], eliminate both ends

Why? If f(m1) < f(m2), the peak must be to the right of m1 (since values are increasing from m1 to m2).

### Discrete vs Continuous
- **Discrete:** Searching over integer indices, terminate when right - left < 3
- **Continuous:** Searching over real numbers, terminate when right - left < epsilon

## Implementation

```python
from typing import List, Callable

def ternary_search_max_discrete(arr: List[int]) -> int:
    """
    Find index of maximum element in a unimodal array.

    Array first increases then decreases (mountain array).

    Args:
        arr: Unimodal array

    Returns:
        Index of the peak element

    Example:
        >>> ternary_search_max_discrete([1, 3, 5, 7, 6, 4, 2])
        3
    """
    left, right = 0, len(arr) - 1

    while right - left > 2:
        m1 = left + (right - left) // 3
        m2 = right - (right - left) // 3

        if arr[m1] < arr[m2]:
            left = m1  # Peak is to the right
        else:
            right = m2  # Peak is to the left

    # Find max in remaining 3 or fewer elements
    max_idx = left
    for i in range(left + 1, right + 1):
        if arr[i] > arr[max_idx]:
            max_idx = i

    return max_idx


def ternary_search_min_discrete(arr: List[int]) -> int:
    """
    Find index of minimum element in a unimodal array.

    Array first decreases then increases (valley array).

    Returns:
        Index of the valley element

    Example:
        >>> ternary_search_min_discrete([5, 3, 1, 2, 4, 6])
        2
    """
    left, right = 0, len(arr) - 1

    while right - left > 2:
        m1 = left + (right - left) // 3
        m2 = right - (right - left) // 3

        if arr[m1] > arr[m2]:
            left = m1  # Valley is to the right
        else:
            right = m2  # Valley is to the left

    # Find min in remaining elements
    min_idx = left
    for i in range(left + 1, right + 1):
        if arr[i] < arr[min_idx]:
            min_idx = i

    return min_idx


def ternary_search_continuous(f: Callable[[float], float],
                               left: float, right: float,
                               epsilon: float = 1e-9,
                               find_max: bool = True) -> float:
    """
    Find the x that maximizes or minimizes f(x) in [left, right].

    Args:
        f: Unimodal function to optimize
        left: Left bound of search interval
        right: Right bound of search interval
        epsilon: Precision for convergence
        find_max: True for maximum, False for minimum

    Returns:
        x value where f achieves its extremum

    Example:
        >>> # Find minimum of x^2 - 4x + 5
        >>> f = lambda x: x**2 - 4*x + 5
        >>> abs(ternary_search_continuous(f, 0, 5, find_max=False) - 2) < 1e-6
        True
    """
    while right - left > epsilon:
        m1 = left + (right - left) / 3
        m2 = right - (right - left) / 3

        if find_max:
            if f(m1) < f(m2):
                left = m1
            else:
                right = m2
        else:
            if f(m1) > f(m2):
                left = m1
            else:
                right = m2

    return (left + right) / 2
```

### Variations

```python
def peak_index_in_mountain(arr: List[int]) -> int:
    """
    Find peak index in mountain array (LeetCode 852).

    Note: Binary search is actually more efficient for this problem,
    but ternary search works too.

    Example:
        >>> peak_index_in_mountain([0, 2, 1, 0])
        1
    """
    left, right = 0, len(arr) - 1

    while left < right:
        m1 = left + (right - left) // 3
        m2 = right - (right - left) // 3

        if arr[m1] < arr[m2]:
            left = m1 + 1
        elif arr[m1] > arr[m2]:
            right = m2 - 1
        else:
            # Both equal, peak is between them
            left = m1 + 1
            right = m2 - 1

    return left


def golden_section_search(f: Callable[[float], float],
                          left: float, right: float,
                          epsilon: float = 1e-9,
                          find_max: bool = True) -> float:
    """
    Golden section search - more efficient variant of ternary search.

    Uses golden ratio to reuse one function evaluation per iteration.
    """
    phi = (1 + 5 ** 0.5) / 2  # Golden ratio
    resphi = 2 - phi  # 1 / phi

    m1 = left + resphi * (right - left)
    m2 = right - resphi * (right - left)
    f1, f2 = f(m1), f(m2)

    while right - left > epsilon:
        if (find_max and f1 < f2) or (not find_max and f1 > f2):
            left = m1
            m1 = m2
            f1 = f2
            m2 = right - resphi * (right - left)
            f2 = f(m2)
        else:
            right = m2
            m2 = m1
            f2 = f1
            m1 = left + resphi * (right - left)
            f1 = f(m1)

    return (left + right) / 2
```

## Common Patterns

### Pattern 1: Peak/Valley Finding
**When to use:** Find maximum or minimum in unimodal array

**Approach:**
1. Set up ternary search with left and right bounds
2. Compare f(m1) and f(m2)
3. Eliminate the third that cannot contain extremum
4. Return index when range is small

**Example problems:** Peak Index in Mountain Array, Find Peak Element

### Pattern 2: Convex Optimization
**When to use:** Minimize/maximize a convex/concave function

**Approach:**
1. Define the function to optimize
2. Set up continuous ternary search with bounds
3. Iterate until precision is reached
4. Return optimal x value

**Example problems:** Minimize travel distance, optimal point location

### Pattern 3: Bitonic Sequence Processing
**When to use:** Array first increases then decreases (or vice versa)

**Approach:**
1. Use ternary search to find the peak/valley
2. Binary search on appropriate half for target
3. Combine results

**Example problems:** Search in bitonic array

## Interview Tips

### Questions to Ask the Interviewer
- Is the function/array guaranteed to be unimodal?
- Are there plateaus (consecutive equal values)?
- What precision is needed for continuous problems?
- Should I return the index or the value?

### Common Mistakes to Avoid
- **Assuming unimodality:** Verify the function is actually unimodal
- **Wrong elimination direction:** Trace through small examples
- **Not handling plateaus:** Equal values need careful handling
- **Off-by-one in discrete case:** Use linear search for final few elements

### Optimization Opportunities
- For many peak-finding problems, binary search comparing neighbors is simpler
- Golden section search reduces function evaluations
- Consider if the problem can be reformulated for binary search

### What Interviewers Look For
- Understanding of unimodality vs monotonicity
- Correct elimination logic and reasoning
- Clean handling of discrete vs continuous cases
- Awareness of when ternary vs binary search applies

## Corner Cases

- **Plateau at peak:** Multiple consecutive maximum values
- **Peak at boundary:** Monotonically increasing or decreasing
- **Two elements:** Both could be "peaks" depending on definition
- **All same elements:** Any index is valid peak
- **Very narrow peaks:** May need smaller epsilon for precision
- **Floating point precision:** Use relative rather than absolute epsilon for large values

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Peak Index in Mountain Array | Easy | [LeetCode 852](https://leetcode.com/problems/peak-index-in-a-mountain-array) | Classic unimodal |
| Find Peak Element | Medium | [LeetCode 162](https://leetcode.com/problems/find-peak-element) | Can use binary search |
| Maximum Value at Given Index | Medium | [LeetCode 1802](https://leetcode.com/problems/maximum-value-at-a-given-index-with-bounded-array) | Optimization variant |
| Find in Mountain Array | Hard | [LeetCode 1095](https://leetcode.com/problems/find-in-mountain-array) | Find peak then search |
| Minimize Maximum Pair Sum | Medium | [LeetCode 1877](https://leetcode.com/problems/minimize-maximum-pair-sum-in-array) | Related optimization |

### Recommended Practice Order
1. Start with Peak Index in Mountain Array (simplest case)
2. Do Find Peak Element (understand when binary works)
3. Practice Find in Mountain Array (combine techniques)
4. Explore geometric optimization problems

## Related Topics

- [Binary Search](./02-binary-search.md) - Simpler for monotonic functions
- [Binary Search on Answer](./04-binary-search-on-answer.md) - Related optimization technique
- [Dynamic Programming](../13-dynamic-programming/README.md) - Alternative for some optimization
- [Greedy Algorithms](../14-greedy/README.md) - Another optimization approach
