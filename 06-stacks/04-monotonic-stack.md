# Monotonic Stack

## Overview

A monotonic stack is a stack that maintains its elements in either strictly increasing or strictly decreasing order. When pushing a new element, we pop elements that would violate this ordering. This seemingly simple modification unlocks efficient solutions to a class of problems involving "next greater element," "next smaller element," or finding ranges dominated by each element.

The power of monotonic stacks comes from their ability to process relationships between elements in O(n) time that would otherwise require O(n²) with nested loops. By maintaining ordering invariants, each element is pushed and popped at most once, giving linear time complexity.

In interviews, monotonic stacks appear frequently in problems about temperatures, stock prices, histograms, and skylines. They're a common "aha moment" pattern—once you recognize the structure, the solution becomes elegant. Mastering this pattern is a significant advantage.

## Time and Space Complexity

| Problem Type | Time | Space |
|--------------|------|-------|
| Next Greater Element | O(n) | O(n) |
| Next Smaller Element | O(n) | O(n) |
| Daily Temperatures | O(n) | O(n) |
| Largest Rectangle | O(n) | O(n) |
| Sliding Window Maximum | O(n) | O(k) |

**Analysis:**
- Each element is pushed exactly once and popped at most once
- Total operations: 2n pushes + pops = O(n)
- Stack space is at most O(n) in worst case
- The "work" done at each pop is what solves the problem

## Key Concepts

### Monotonic Increasing vs Decreasing

```python
# Monotonic INCREASING (bottom to top): each element > previous
# Stack: [1, 3, 5, 7]  (smallest at bottom)
# Use for: Finding PREVIOUS SMALLER element, NEXT SMALLER element

# Monotonic DECREASING (bottom to top): each element < previous
# Stack: [7, 5, 3, 1]  (largest at bottom)
# Use for: Finding PREVIOUS GREATER element, NEXT GREATER element

# Visual for decreasing stack processing [2, 1, 5, 6, 2, 3]:
#
# i=0: push 2        stack: [2]
# i=1: push 1        stack: [2, 1]
# i=2: pop 1, pop 2, push 5   stack: [5]
#      (5 is next greater for both 1 and 2)
# i=3: pop 5, push 6 stack: [6]
# i=4: push 2        stack: [6, 2]
# i=5: pop 2, push 3 stack: [6, 3]
```

### The Core Pattern

```python
def monotonic_stack_pattern(nums):
    """
    Generic monotonic stack pattern.

    Key insight: When we pop an element, we know something about it:
    - Current element is the "answer" for popped elements
    - For next greater: current is the next greater of popped
    - For next smaller: current is the next smaller of popped
    """
    stack = []  # Can store indices or (value, index) tuples
    result = [-1] * len(nums)  # Default: no answer found

    for i, num in enumerate(nums):
        # Pop while current element "beats" stack top
        # For next greater: pop while num > stack top
        # For next smaller: pop while num < stack top
        while stack and nums[stack[-1]] < num:  # Adjust comparison
            popped_idx = stack.pop()
            result[popped_idx] = num  # Current is the answer for popped

        stack.append(i)

    return result
```

### Why It Works

The stack maintains elements "waiting for their answer":
- Elements stay in stack until we find what they're looking for
- When found, they're popped and recorded
- Elements remaining in stack at end have no answer (e.g., no next greater)

```
Example: Next Greater Element for [2, 1, 2, 4, 3]

Index 0 (val=2): Stack empty, push 0          Stack: [0]
Index 1 (val=1): 1 < 2, push 1                Stack: [0, 1]
Index 2 (val=2): 2 > 1, pop 1, answer[1]=2    Stack: [0]
                 2 <= 2, push 2               Stack: [0, 2]
Index 3 (val=4): 4 > 2, pop 2, answer[2]=4    Stack: [0]
                 4 > 2, pop 0, answer[0]=4    Stack: []
                 push 3                       Stack: [3]
Index 4 (val=3): 3 < 4, push 4                Stack: [3, 4]

Remaining in stack: [3, 4] → answer is -1 (no next greater)
Result: [4, 2, 4, -1, -1]
```

## Implementation

```python
def next_greater_element(nums: list) -> list:
    """
    Find next greater element for each position.

    For each element, find the first element to its right that is larger.
    If no such element exists, the answer is -1.

    Args:
        nums: List of integers

    Returns:
        List where result[i] is next greater element for nums[i]

    Example:
        >>> next_greater_element([2, 1, 2, 4, 3])
        [4, 2, 4, -1, -1]
    """
    n = len(nums)
    result = [-1] * n
    stack = []  # Stack of indices, maintaining decreasing values

    for i in range(n):
        # Pop all elements smaller than current
        # Current is the "next greater" for all of them
        while stack and nums[stack[-1]] < nums[i]:
            idx = stack.pop()
            result[idx] = nums[i]
        stack.append(i)

    return result


def next_smaller_element(nums: list) -> list:
    """
    Find next smaller element for each position.

    Args:
        nums: List of integers

    Returns:
        List where result[i] is next smaller element for nums[i]

    Example:
        >>> next_smaller_element([4, 2, 1, 5, 3])
        [2, 1, -1, 3, -1]
    """
    n = len(nums)
    result = [-1] * n
    stack = []  # Stack of indices, maintaining increasing values

    for i in range(n):
        # Pop all elements larger than current
        while stack and nums[stack[-1]] > nums[i]:
            idx = stack.pop()
            result[idx] = nums[i]
        stack.append(i)

    return result


def previous_greater_element(nums: list) -> list:
    """
    Find previous greater element for each position.

    Iterate left to right, stack stores candidates for "previous greater".

    Args:
        nums: List of integers

    Returns:
        List where result[i] is previous greater element for nums[i]

    Example:
        >>> previous_greater_element([1, 4, 2, 3, 5])
        [-1, -1, 4, 4, -1]
    """
    n = len(nums)
    result = [-1] * n
    stack = []  # Stack of indices, maintaining decreasing values

    for i in range(n):
        # Pop elements smaller than or equal to current
        while stack and nums[stack[-1]] <= nums[i]:
            stack.pop()

        # Stack top (if exists) is the previous greater element
        if stack:
            result[i] = nums[stack[-1]]

        stack.append(i)

    return result


def daily_temperatures(temperatures: list) -> list:
    """
    Find days until warmer temperature.

    For each day, find how many days until a warmer temperature.
    If no future day is warmer, answer is 0.

    Args:
        temperatures: Daily temperatures

    Returns:
        Days until warmer for each day

    Example:
        >>> daily_temperatures([73, 74, 75, 71, 69, 72, 76, 73])
        [1, 1, 4, 2, 1, 1, 0, 0]
    """
    n = len(temperatures)
    result = [0] * n
    stack = []  # Stack of indices (days waiting for warmer)

    for i in range(n):
        # Pop all days with lower temperature
        while stack and temperatures[stack[-1]] < temperatures[i]:
            prev_day = stack.pop()
            result[prev_day] = i - prev_day  # Days between
        stack.append(i)

    return result


def largest_rectangle_in_histogram(heights: list) -> int:
    """
    Find largest rectangle in histogram.

    Classic monotonic stack problem. For each bar, find how far it
    can extend left and right while being the minimum height.

    Args:
        heights: Height of each bar

    Returns:
        Area of largest rectangle

    Example:
        >>> largest_rectangle_in_histogram([2, 1, 5, 6, 2, 3])
        10
    """
    stack = []  # Stack of (index, height)
    max_area = 0
    heights = heights + [0]  # Sentinel to flush remaining bars

    for i, h in enumerate(heights):
        start = i

        # Pop bars taller than current
        while stack and stack[-1][1] > h:
            idx, height = stack.pop()
            # Width extends from idx to i-1
            width = i - idx
            max_area = max(max_area, height * width)
            start = idx  # Current bar can extend back to here

        stack.append((start, h))

    return max_area


def trapping_rain_water(height: list) -> int:
    """
    Calculate trapped rain water.

    For each position, water level = min(max_left, max_right) - height.

    Args:
        height: Elevation at each position

    Returns:
        Total water trapped

    Example:
        >>> trapping_rain_water([0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1])
        6
    """
    stack = []  # Stack of indices
    water = 0

    for i, h in enumerate(height):
        while stack and height[stack[-1]] < h:
            bottom = stack.pop()

            if not stack:
                break

            # Calculate water between stack[-1] and i, above bottom
            left = stack[-1]
            width = i - left - 1
            bounded_height = min(height[left], h) - height[bottom]
            water += width * bounded_height

        stack.append(i)

    return water


def online_stock_span(prices: list) -> list:
    """
    Calculate stock span for each day.

    Span = number of consecutive days with price <= today's price,
    including today.

    Args:
        prices: Stock prices

    Returns:
        Span for each day

    Example:
        >>> online_stock_span([100, 80, 60, 70, 60, 75, 85])
        [1, 1, 1, 2, 1, 4, 6]
    """
    n = len(prices)
    result = [0] * n
    stack = []  # Stack of (index, price)

    for i, price in enumerate(prices):
        # Pop all days with price <= current
        span = 1

        while stack and stack[-1][1] <= price:
            stack.pop()

        # Span extends to day after stack top (or day 0)
        if stack:
            result[i] = i - stack[-1][0]
        else:
            result[i] = i + 1

        stack.append((i, price))

    return result
```

## Common Patterns

### Pattern 1: Next Greater/Smaller Element

**When to use:** "Find the first X to the right that is greater/smaller"

**Approach:**
1. Use decreasing stack for next greater, increasing for next smaller
2. Pop elements beaten by current
3. Current is the answer for all popped elements

```python
# Template for "next greater to the right"
def next_greater(nums):
    result = [-1] * len(nums)
    stack = []
    for i in range(len(nums)):
        while stack and nums[stack[-1]] < nums[i]:
            result[stack.pop()] = nums[i]
        stack.append(i)
    return result
```

### Pattern 2: Previous Greater/Smaller Element

**When to use:** "Find the first X to the left that is greater/smaller"

**Approach:**
1. Process left to right
2. Stack top IS the answer for current element
3. Pop elements that can't be answers for future elements

```python
# Template for "previous greater to the left"
def prev_greater(nums):
    result = [-1] * len(nums)
    stack = []
    for i in range(len(nums)):
        while stack and nums[stack[-1]] <= nums[i]:
            stack.pop()
        if stack:
            result[i] = nums[stack[-1]]
        stack.append(i)
    return result
```

### Pattern 3: Range Dominated by Element

**When to use:** "For each element, find range where it's min/max"

**Approach:**
1. Find left and right boundaries for each element
2. Combine next smaller left + next smaller right
3. Calculate contribution of each element to answer

```python
def sum_of_subarray_minimums(arr):
    """Sum of minimums of all subarrays."""
    n = len(arr)
    # prev_smaller[i] = index of previous smaller (-1 if none)
    # next_smaller[i] = index of next smaller (n if none)

    prev_smaller = [-1] * n
    next_smaller = [n] * n
    stack = []

    for i in range(n):
        while stack and arr[stack[-1]] >= arr[i]:
            stack.pop()
        if stack:
            prev_smaller[i] = stack[-1]
        stack.append(i)

    stack = []
    for i in range(n - 1, -1, -1):
        while stack and arr[stack[-1]] > arr[i]:
            stack.pop()
        if stack:
            next_smaller[i] = stack[-1]
        stack.append(i)

    result = 0
    for i in range(n):
        left_count = i - prev_smaller[i]
        right_count = next_smaller[i] - i
        result += arr[i] * left_count * right_count

    return result % (10**9 + 7)
```

## Interview Tips

### Questions to Ask the Interviewer

- "Should I handle duplicates specially?"
- "What should I return if no greater/smaller element exists?"
- "Is the array circular?" (Next greater in circular array)
- "Can values be negative?"

### Common Mistakes to Avoid

- **Direction confusion:** Increasing stack for next smaller, decreasing for next greater
- **Strict vs non-strict:** `<` vs `<=` matters for duplicates
- **Off-by-one:** Using indices vs values, calculating distances
- **Forgetting remaining:** Elements in stack at end have no answer

### Optimization Opportunities

- Process in reverse for "previous" instead of "next"
- Use one pass for both directions (record when popping AND when pushing)
- For circular arrays, iterate twice through array

### What Interviewers Look For

- Recognition of monotonic stack pattern
- Correct choice of increasing vs decreasing
- Understanding why O(n) despite inner while loop
- Clean implementation with proper edge cases

## Corner Cases

- **Empty array:** Return empty
- **Single element:** No next greater/smaller
- **All same values:** Depends on strict inequality choice
- **Sorted ascending:** All -1 for next greater
- **Sorted descending:** All -1 for next smaller
- **Duplicates:** Handle carefully with <= vs <

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Daily Temperatures | Medium | [LeetCode 739](https://leetcode.com/problems/daily-temperatures) | Classic introduction |
| Next Greater Element I | Easy | [LeetCode 496](https://leetcode.com/problems/next-greater-element-i) | Hash map + stack |
| Next Greater Element II | Medium | [LeetCode 503](https://leetcode.com/problems/next-greater-element-ii) | Circular array |
| Largest Rectangle in Histogram | Hard | [LeetCode 84](https://leetcode.com/problems/largest-rectangle-in-histogram) | Classic hard problem |
| Trapping Rain Water | Hard | [LeetCode 42](https://leetcode.com/problems/trapping-rain-water) | Multiple approaches |
| Sum of Subarray Minimums | Medium | [LeetCode 907](https://leetcode.com/problems/sum-of-subarray-minimums) | Contribution technique |
| Online Stock Span | Medium | [LeetCode 901](https://leetcode.com/problems/online-stock-span) | Online processing |

### Recommended Practice Order

1. Start with Daily Temperatures - intuitive problem setup
2. Move to Next Greater Element I - understand the pattern
3. Try Largest Rectangle in Histogram - challenging application
4. Challenge with Sum of Subarray Minimums - counting technique

## Related Topics

- [Stack Basics](./01-stack-basics.md) - Fundamental operations
- [Sliding Window](../02-arrays/04-sliding-window.md) - Related optimization technique
- [Dynamic Programming](../13-dynamic-programming/README.md) - Alternative solutions for some problems
- [Two Pointers](../02-arrays/03-two-pointers.md) - Alternative approach for some problems
