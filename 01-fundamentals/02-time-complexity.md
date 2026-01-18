# Time Complexity

## Overview

Time complexity measures how the runtime of an algorithm grows relative to its input size. While Big-O notation gives us the vocabulary, time complexity analysis is the skill of applying that vocabulary to real code. It's about counting operations, identifying patterns, and understanding how algorithms scale.

In interviews, you'll analyze time complexity for every solution you propose. The ability to quickly determine complexity and explain your reasoning demonstrates strong algorithmic thinking. Interviewers expect you to analyze both your initial brute force approach and any optimizations.

Time complexity analysis goes beyond worst-case. We also consider best-case (optimistic), average-case (typical), and amortized complexity (averaged over a sequence of operations). Understanding when each applies helps you make informed decisions about algorithm selection.

## Time and Space Complexity

| Analysis Type | Description | When to Use |
|---------------|-------------|-------------|
| Best Case (Ω) | Minimum operations possible | Lower bound analysis |
| Average Case (Θ) | Expected operations for random input | Probabilistic analysis |
| Worst Case (O) | Maximum operations possible | Safety guarantees (most common) |
| Amortized | Average over sequence of operations | Data structure analysis |

**Analysis:**
- Worst case is most commonly discussed in interviews (safety first)
- Average case requires probability assumptions
- Amortized analysis explains why "expensive" operations can still be efficient overall

## Key Concepts

### Best, Average, and Worst Case

The same algorithm can have different complexities depending on the input.

```python
def linear_search(arr: list, target: int) -> int:
    """
    Best Case: O(1) - target is first element
    Average Case: O(n/2) = O(n) - target in middle on average
    Worst Case: O(n) - target is last or not present
    """
    for i, val in enumerate(arr):
        if val == target:
            return i
    return -1

def quicksort(arr: list) -> list:
    """
    Best Case: O(n log n) - balanced partitions
    Average Case: O(n log n) - random pivot typically balanced
    Worst Case: O(n²) - already sorted with poor pivot choice
    """
    if len(arr) <= 1:
        return arr

    pivot = arr[len(arr) // 2]  # Middle element as pivot
    left = [x for x in arr if x < pivot]
    middle = [x for x in arr if x == pivot]
    right = [x for x in arr if x > pivot]

    return quicksort(left) + middle + quicksort(right)
```

### Amortized Analysis

Some operations are occasionally expensive but cheap on average. Amortized analysis accounts for this.

```python
class DynamicArray:
    """
    Append operation:
    - Usually O(1)
    - Occasionally O(n) when resizing
    - Amortized O(1) because resize happens rarely

    Analysis: After n appends, total cost is O(n)
    because we resize at 1, 2, 4, 8, ... n
    Total resize work: 1 + 2 + 4 + ... + n ≈ 2n = O(n)
    Amortized per operation: O(n)/n = O(1)
    """
    def __init__(self):
        self.capacity = 1
        self.size = 0
        self.data = [None] * self.capacity

    def append(self, value):
        if self.size == self.capacity:
            self._resize(2 * self.capacity)  # O(n) resize

        self.data[self.size] = value  # O(1) insertion
        self.size += 1

    def _resize(self, new_capacity):
        """O(n) - copy all elements to new array."""
        new_data = [None] * new_capacity
        for i in range(self.size):
            new_data[i] = self.data[i]
        self.data = new_data
        self.capacity = new_capacity
```

### Counting Operations

The fundamental skill: count operations as a function of input size.

```python
def count_operations_example(n: int) -> int:
    """
    Let's count each operation.
    """
    count = 0

    # Loop 1: runs n times
    for i in range(n):
        count += 1  # n operations

    # Loop 2: runs n/2 times (still O(n))
    for i in range(n // 2):
        count += 1  # n/2 operations

    # Nested loops: n * n = n² times
    for i in range(n):
        for j in range(n):
            count += 1  # n² operations

    # Total: n + n/2 + n² = O(n²)
    return count
```

### Recognizing Complexity Patterns

```python
# O(1) - Constant: No loops depending on input
def get_middle(arr):
    return arr[len(arr) // 2]

# O(log n) - Logarithmic: Halving each iteration
def count_halvings(n):
    count = 0
    while n > 1:
        n //= 2
        count += 1
    return count

# O(n) - Linear: Single pass through input
def sum_array(arr):
    total = 0
    for num in arr:
        total += num
    return total

# O(n log n) - Common in divide-and-conquer
def merge_sort_complexity(arr):
    # log n levels of recursion
    # n work at each level
    # Total: n * log n
    pass

# O(n²) - Nested loops over same input
def print_pairs(arr):
    for i in arr:
        for j in arr:
            print(i, j)

# O(2^n) - Branching recursion
def fibonacci_naive(n):
    if n <= 1:
        return n
    return fibonacci_naive(n-1) + fibonacci_naive(n-2)
```

## Implementation

Here's a comprehensive example analyzing different approaches to the same problem:

```python
def find_duplicates_quadratic(arr: list) -> list:
    """
    Brute force approach - compare every pair.

    Time: O(n²) - nested loops
    Space: O(1) - ignoring output space

    Args:
        arr: List of integers that may contain duplicates

    Returns:
        List of duplicate values
    """
    duplicates = set()
    n = len(arr)

    for i in range(n):  # O(n)
        for j in range(i + 1, n):  # O(n)
            if arr[i] == arr[j]:
                duplicates.add(arr[i])

    return list(duplicates)

def find_duplicates_sorting(arr: list) -> list:
    """
    Sort first, then check adjacent elements.

    Time: O(n log n) - dominated by sorting
    Space: O(1) if sorting in place, O(n) otherwise

    Args:
        arr: List of integers that may contain duplicates

    Returns:
        List of duplicate values
    """
    if len(arr) < 2:
        return []

    arr_sorted = sorted(arr)  # O(n log n)
    duplicates = set()

    for i in range(1, len(arr_sorted)):  # O(n)
        if arr_sorted[i] == arr_sorted[i - 1]:
            duplicates.add(arr_sorted[i])

    return list(duplicates)

def find_duplicates_hash(arr: list) -> list:
    """
    Use hash set for O(1) lookups.

    Time: O(n) - single pass
    Space: O(n) - hash set storage

    Args:
        arr: List of integers that may contain duplicates

    Returns:
        List of duplicate values
    """
    seen = set()
    duplicates = set()

    for num in arr:  # O(n)
        if num in seen:  # O(1) average
            duplicates.add(num)
        else:
            seen.add(num)  # O(1) average

    return list(duplicates)

# Comparison:
# n = 10,000
# Quadratic: ~50,000,000 comparisons
# Sorting: ~132,877 operations (n log n)
# Hash: ~10,000 operations
```

### Analyzing Recursive Functions

```python
def analyze_recursion(n: int, depth: int = 0) -> int:
    """
    Analyzing recursive time complexity.

    For this function:
    - Recurrence: T(n) = T(n-1) + O(1)
    - Solution: T(n) = O(n)

    Each level does O(1) work, n levels total.
    """
    if n <= 0:
        return 0

    # O(1) work at this level
    result = n

    # One recursive call with n-1
    return result + analyze_recursion(n - 1, depth + 1)


def analyze_binary_recursion(n: int) -> int:
    """
    Binary recursion analysis.

    Recurrence: T(n) = 2T(n/2) + O(n)
    Solution: T(n) = O(n log n) by Master Theorem

    This is the merge sort recurrence.
    """
    if n <= 1:
        return n

    mid = n // 2
    # O(n) work at this level (merging)
    # Two subproblems of size n/2
    return analyze_binary_recursion(mid) + analyze_binary_recursion(n - mid)


def analyze_exponential(n: int) -> int:
    """
    Exponential recursion analysis.

    Recurrence: T(n) = 2T(n-1) + O(1)
    Solution: T(n) = O(2^n)

    Each call branches into 2, depth is n.
    Total calls: 2^0 + 2^1 + ... + 2^n = 2^(n+1) - 1
    """
    if n <= 0:
        return 1

    # Two recursive calls with n-1
    return analyze_exponential(n - 1) + analyze_exponential(n - 1)
```

## Common Patterns

### Pattern 1: Loop Analysis
**When to use:** Most common - analyzing iterative code

**Approach:**
1. Identify each loop and its iteration count
2. Nested loops multiply, sequential loops add
3. Drop constants and lower-order terms

**Example problems:** Nearly every algorithm

```python
def loop_analysis_example(n):
    # Pattern 1: Simple loop - O(n)
    for i in range(n):
        pass

    # Pattern 2: Nested same-size - O(n²)
    for i in range(n):
        for j in range(n):
            pass

    # Pattern 3: Dependent iteration - O(n²)
    for i in range(n):
        for j in range(i):  # j goes 0,1,2,...,n-1
            pass
    # Sum: 0+1+2+...+(n-1) = n(n-1)/2 = O(n²)

    # Pattern 4: Logarithmic - O(log n)
    i = n
    while i > 0:
        i //= 2
```

### Pattern 2: Recursion Tree Method
**When to use:** Analyzing divide-and-conquer and branching recursion

**Approach:**
1. Draw the recursion tree
2. Calculate work at each level
3. Sum across all levels

**Example:**
```python
def recursive_analysis(n):
    """
    Recursion tree for merge sort:

    Level 0:          n           → n work
    Level 1:     n/2     n/2      → n work
    Level 2:   n/4 n/4 n/4 n/4    → n work
    ...
    Level log n: 1 1 1 ... 1      → n work

    Total: n * log n = O(n log n)
    """
    pass
```

### Pattern 3: Master Theorem
**When to use:** Divide-and-conquer recurrences of form T(n) = aT(n/b) + f(n)

**Approach:**
- Compare f(n) with n^(log_b(a))
- Case 1: f(n) < n^(log_b(a)) → T(n) = Θ(n^(log_b(a)))
- Case 2: f(n) = n^(log_b(a)) → T(n) = Θ(n^(log_b(a)) log n)
- Case 3: f(n) > n^(log_b(a)) → T(n) = Θ(f(n))

**Common results:**
```python
# T(n) = T(n/2) + O(1) → O(log n) [Binary search]
# T(n) = 2T(n/2) + O(n) → O(n log n) [Merge sort]
# T(n) = 2T(n/2) + O(1) → O(n) [Tree traversal]
# T(n) = T(n-1) + O(1) → O(n) [Linear recursion]
# T(n) = T(n-1) + O(n) → O(n²) [Selection sort]
```

## Interview Tips

### Questions to Ask the Interviewer
- "What's the typical input size?" (Helps determine if O(n²) is acceptable)
- "Should I analyze best, worst, or average case?"
- "Is the input sorted or have any special properties?"

### Common Mistakes to Avoid
- Not analyzing built-in functions: `list.sort()` is O(n log n), `x in list` is O(n)
- Confusing recursive depth with time complexity
- Forgetting that string concatenation in a loop is O(n²) total
- Not recognizing when loops don't actually iterate n times

```python
# Common mistake: Thinking this is O(n²)
def efficient_sliding(arr):
    for i in range(len(arr)):
        for j in range(i, min(i + 10, len(arr))):  # Only 10 iterations!
            pass
    # Actually O(10n) = O(n)
```

### Optimization Opportunities
- O(n²) → O(n log n): Can we sort and use binary search?
- O(n²) → O(n): Can we use a hash map?
- O(n) → O(log n): Can we use binary search?
- O(n) → O(1): Can we use math formula or constant space?

### What Interviewers Look For
- Correct identification of complexity
- Clear explanation of reasoning
- Recognition of optimization opportunities
- Understanding of when complexity matters (n=100 vs n=10^6)

## Corner Cases

- **Empty input:** Often O(1) - immediate return
- **Single element:** Same as empty for most algorithms
- **Already sorted:** May improve (merge sort) or degrade (quicksort)
- **All same elements:** Edge case for partitioning algorithms
- **Power of 2 vs other:** Only matters for some analyses

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Single Number | Easy | [LeetCode 136](https://leetcode.com/problems/single-number) | O(n) vs O(n log n) analysis |
| Best Time to Buy and Sell Stock | Easy | [LeetCode 121](https://leetcode.com/problems/best-time-to-buy-and-sell-stock) | O(n²) brute force vs O(n) |
| Product of Array Except Self | Medium | [LeetCode 238](https://leetcode.com/problems/product-of-array-except-self) | O(n) without division |
| Kth Largest Element | Medium | [LeetCode 215](https://leetcode.com/problems/kth-largest-element-in-an-array) | O(n log n) sort vs O(n) quickselect |
| Maximum Subarray | Medium | [LeetCode 53](https://leetcode.com/problems/maximum-subarray) | O(n²) vs O(n) Kadane's |

### Recommended Practice Order
1. Start with Single Number - simple but illustrates analysis
2. Move to Best Time to Buy Stock - compare approaches
3. Challenge yourself with Product of Array - think about optimization

## Related Topics

- [Big-O Notation](./01-big-o-notation.md) - The foundation for complexity notation
- [Space Complexity](./03-space-complexity.md) - Memory analysis complements time
- [Recursion Basics](./04-recursion-basics.md) - Special analysis techniques for recursive functions
