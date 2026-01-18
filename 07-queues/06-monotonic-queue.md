# Monotonic Queue

## Overview

A monotonic queue is a specialized data structure that maintains elements in either strictly increasing or strictly decreasing order. It uses a deque internally and is designed to efficiently answer "sliding window maximum/minimum" queries in O(1) time per element, giving O(n) total time for processing an entire array.

The key insight is that when processing elements from left to right, if a new element is larger than elements before it in the window, those smaller elements can never be the maximum for any future window. We can safely remove them. This "pruning" keeps the deque size manageable and maintains the maximum at the front.

Monotonic queues are essential for a specific class of problems: sliding window extrema, constrained optimization, and certain DP optimizations. The "Sliding Window Maximum" problem is the canonical example and appears frequently in interviews at top tech companies.

## Time and Space Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Add element | O(1) amortized | O(1) |
| Get max/min | O(1) | O(1) |
| Remove expired element | O(1) | O(1) |
| Process n elements | O(n) total | O(k) where k is window size |

**Analysis:**
- Each element is added to deque at most once
- Each element is removed from deque at most once
- Therefore, total operations across n elements is O(n)
- Amortized O(1) per element for all operations

## Key Concepts

### Monotonic Property

A **decreasing monotonic queue** (for finding maximum):
- Elements decrease from front to back
- Front always holds the maximum
- When adding element x, remove all elements smaller than x from back

```
Window: [1, 3, -1, -3]  Finding max in window
Deque:  [3, -1, -3]     (decreasing order)
        Front = 3 = max

Add 5:  Remove all < 5 from back
Deque:  [5]             New max is 5
```

An **increasing monotonic queue** (for finding minimum):
- Elements increase from front to back
- Front always holds the minimum
- When adding element x, remove all elements larger than x from back

### Why It Works

Consider finding maximum in a sliding window:

1. If element A comes before B in the array, and A < B
2. While both are in the window, A can never be the maximum
3. After B enters, we can discard A
4. Only keep elements that could potentially be the maximum

This pruning ensures the deque contains at most k elements (window size).

### Deque Operations

```python
from collections import deque

# For maximum: maintain decreasing order
dq = deque()

# Adding element x:
while dq and arr[dq[-1]] < x:  # Remove smaller elements
    dq.pop()
dq.append(index_of_x)

# Getting maximum:
max_val = arr[dq[0]]  # Front is always max

# Removing expired (index out of window):
while dq and dq[0] <= current_index - k:
    dq.popleft()
```

## Implementation

### Sliding Window Maximum

```python
from collections import deque
from typing import List


def max_sliding_window(nums: List[int], k: int) -> List[int]:
    """
    Find maximum in each sliding window of size k.

    Uses decreasing monotonic queue (deque) to maintain candidates.
    Elements in deque are indices, ordered by decreasing values.

    Args:
        nums: Input array
        k: Window size

    Returns:
        List of maximums for each window position

    Time: O(n) - each element added/removed at most once
    Space: O(k) - deque stores at most k indices

    Example:
        >>> max_sliding_window([1,3,-1,-3,5,3,6,7], 3)
        [3, 3, 5, 5, 6, 7]
    """
    if not nums or k <= 0:
        return []

    n = len(nums)
    result = []
    dq = deque()  # Stores indices, values are decreasing

    for i in range(n):
        # Remove indices outside current window
        while dq and dq[0] < i - k + 1:
            dq.popleft()

        # Remove indices of elements smaller than current
        # They can never be maximum while current is in window
        while dq and nums[dq[-1]] < nums[i]:
            dq.pop()

        # Add current index
        dq.append(i)

        # Once window is complete, record maximum
        if i >= k - 1:
            result.append(nums[dq[0]])

    return result
```

### Sliding Window Minimum

```python
from collections import deque
from typing import List


def min_sliding_window(nums: List[int], k: int) -> List[int]:
    """
    Find minimum in each sliding window of size k.

    Uses increasing monotonic queue.

    Args:
        nums: Input array
        k: Window size

    Returns:
        List of minimums for each window position

    Time: O(n)
    Space: O(k)

    Example:
        >>> min_sliding_window([1,3,-1,-3,5,3,6,7], 3)
        [-1, -3, -3, -3, 3, 3]
    """
    if not nums or k <= 0:
        return []

    result = []
    dq = deque()  # Stores indices, values are increasing

    for i in range(len(nums)):
        # Remove indices outside window
        while dq and dq[0] < i - k + 1:
            dq.popleft()

        # Remove indices of elements larger than current
        while dq and nums[dq[-1]] > nums[i]:
            dq.pop()

        dq.append(i)

        if i >= k - 1:
            result.append(nums[dq[0]])

    return result
```

### Shortest Subarray with Sum at Least K

```python
from collections import deque
from typing import List


def shortest_subarray(nums: List[int], k: int) -> int:
    """
    Find shortest subarray with sum at least k.

    Uses monotonic queue on prefix sums.
    For each position j, we want smallest i where prefix[j] - prefix[i] >= k.
    This means prefix[i] <= prefix[j] - k.

    Maintains increasing monotonic queue of prefix sum indices.

    Args:
        nums: Input array (may contain negative numbers)
        k: Target sum

    Returns:
        Length of shortest subarray with sum >= k, or -1 if none exists

    Time: O(n)
    Space: O(n)

    Example:
        >>> shortest_subarray([2,-1,2], 3)
        3
    """
    n = len(nums)

    # Compute prefix sums
    prefix = [0] * (n + 1)
    for i in range(n):
        prefix[i + 1] = prefix[i] + nums[i]

    result = float('inf')
    dq = deque()  # Stores indices into prefix, increasing by value

    for j in range(n + 1):
        # Check if we found a valid subarray
        # prefix[j] - prefix[dq[0]] >= k
        while dq and prefix[j] - prefix[dq[0]] >= k:
            result = min(result, j - dq.popleft())

        # Maintain increasing monotonic queue
        # Remove larger prefix sums (they're worse starting points)
        while dq and prefix[dq[-1]] >= prefix[j]:
            dq.pop()

        dq.append(j)

    return result if result != float('inf') else -1
```

### Jump Game VI (DP with Monotonic Queue)

```python
from collections import deque
from typing import List


def max_result(nums: List[int], k: int) -> int:
    """
    Find maximum score path from index 0 to n-1.
    Can jump at most k steps forward.

    DP: dp[i] = nums[i] + max(dp[i-k], ..., dp[i-1])
    Monotonic queue optimizes the max lookup.

    Args:
        nums: Score at each position
        k: Maximum jump distance

    Returns:
        Maximum score to reach the end

    Time: O(n)
    Space: O(n)

    Example:
        >>> max_result([1,-1,-2,4,-7,3], 2)
        7  # Path: 1 -> -1 -> 4 -> 3 = 7
    """
    n = len(nums)
    dp = [0] * n
    dp[0] = nums[0]

    dq = deque([0])  # Stores indices, dp values decreasing

    for i in range(1, n):
        # Remove indices outside window [i-k, i-1]
        while dq and dq[0] < i - k:
            dq.popleft()

        # dp[i] = nums[i] + max dp value in window
        dp[i] = nums[i] + dp[dq[0]]

        # Maintain decreasing monotonic queue
        while dq and dp[dq[-1]] <= dp[i]:
            dq.pop()

        dq.append(i)

    return dp[n - 1]
```

## Common Patterns

### Pattern 1: Sliding Window Maximum/Minimum
**When to use:** Find extremum in each position of sliding window in O(n)

**Approach:**
1. Use deque storing indices
2. Maintain monotonic order (decreasing for max, increasing for min)
3. Remove out-of-window indices from front
4. Remove dominated elements from back

**Example problems:** Sliding Window Maximum, Sliding Window Minimum

### Pattern 2: DP Optimization
**When to use:** DP recurrence involves max/min of last k states

**Approach:**
1. Standard DP: dp[i] = f(max/min over dp[i-k:i])
2. Naively O(nk), with monotonic queue O(n)
3. Query window max/min in O(1)

**Example problems:** Jump Game VI, Constrained Subsequence Sum

### Pattern 3: Shortest Subarray with Constraint
**When to use:** Find shortest subarray meeting sum/constraint condition

**Approach:**
1. Use prefix sums to convert to "find pair (i,j) where prefix[j] - prefix[i] meets condition"
2. Monotonic queue finds optimal i for each j efficiently

**Example problems:** Shortest Subarray with Sum at Least K

## Interview Tips

### Questions to Ask the Interviewer
- Is the window size fixed or variable?
- Are elements positive only, or can they be negative?
- Do I need just the max/min values, or also their positions?

### Common Mistakes to Avoid
- Using indices vs values confusion (store indices, compare values)
- Forgetting to remove expired indices from front
- Wrong comparison direction (< vs <= or > vs >=)
- Processing the window condition at wrong time (before k elements)

### Optimization Opportunities
- Process in one pass: add, remove expired, remove dominated, query
- For variations, consider what property you need to maintain

### What Interviewers Look For
- Understanding the monotonic invariant and why it enables O(1) queries
- Correct implementation of add/remove operations
- Ability to recognize when monotonic queue applies

## Corner Cases

- **Empty array:** Return empty result
- **k = 1:** Each element is its own window
- **k >= n:** Single window covering entire array
- **All same elements:** Deque may contain all indices
- **Strictly increasing input:** Deque always has 1 element after initial k
- **Strictly decreasing input:** Deque contains all k elements

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Sliding Window Maximum | Hard | [LeetCode 239](https://leetcode.com/problems/sliding-window-maximum) | Classic monotonic queue |
| Shortest Subarray with Sum >= K | Hard | [LeetCode 862](https://leetcode.com/problems/shortest-subarray-with-sum-at-least-k) | Prefix sum + monotonic queue |
| Jump Game VI | Medium | [LeetCode 1696](https://leetcode.com/problems/jump-game-vi) | DP optimization |
| Constrained Subsequence Sum | Hard | [LeetCode 1425](https://leetcode.com/problems/constrained-subsequence-sum) | DP optimization |
| Longest Continuous Subarray | Medium | [LeetCode 1438](https://leetcode.com/problems/longest-continuous-subarray-with-absolute-diff-less-than-or-equal-to-limit) | Two monotonic queues |

### Recommended Practice Order
1. Start with "Sliding Window Maximum" - the canonical problem
2. Apply to "Jump Game VI" for DP optimization understanding
3. Challenge with "Shortest Subarray with Sum >= K" for advanced usage

## Related Topics

- [Deque](./04-deque.md) - Underlying data structure
- [Sliding Window](../02-arrays/04-sliding-window.md) - General sliding window technique
- [Monotonic Stack](../06-stacks/04-monotonic-stack.md) - Similar concept for next greater/smaller
- [Dynamic Programming](../13-dynamic-programming/README.md) - DP optimization applications
