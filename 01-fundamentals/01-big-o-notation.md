# Big-O Notation

## Overview

Big-O notation is a mathematical notation used to describe the upper bound of an algorithm's growth rate. It tells us how the runtime or space requirements of an algorithm scale as the input size increases. Rather than measuring exact execution time (which varies by hardware), Big-O provides a hardware-independent way to compare algorithms.

In technical interviews, Big-O is the language you'll use to discuss algorithm efficiency. When an interviewer asks "What's the time complexity?", they expect a Big-O answer. Understanding Big-O is essential not just for answering this question, but for making informed decisions about which approach to use when solving problems.

Big-O focuses on the worst-case scenario and ignores constants and lower-order terms. We care about how algorithms behave as n approaches infinity, not for small inputs. This abstraction helps us compare algorithms at scale, where differences become most significant.

## Time and Space Complexity

| Complexity | Name | Example Operation | Input of 1000 |
|------------|------|-------------------|---------------|
| O(1) | Constant | Array access by index | 1 operation |
| O(log n) | Logarithmic | Binary search | ~10 operations |
| O(n) | Linear | Linear search | 1,000 operations |
| O(n log n) | Linearithmic | Merge sort | ~10,000 operations |
| O(n²) | Quadratic | Bubble sort | 1,000,000 operations |
| O(2^n) | Exponential | Recursive fibonacci | 10^301 operations |
| O(n!) | Factorial | Permutations | Astronomical |

**Analysis:**
- Constants are dropped: O(2n) becomes O(n), O(500) becomes O(1)
- Lower-order terms are dropped: O(n² + n) becomes O(n²)
- We focus on dominant terms as n grows large

## Key Concepts

### Constant Time - O(1)

Operations that take the same amount of time regardless of input size. The "1" doesn't mean one operation; it means the operation count doesn't depend on n.

```python
def get_first(arr: list) -> any:
    """O(1) - Always accesses just one element."""
    return arr[0] if arr else None

def is_even(n: int) -> bool:
    """O(1) - Single arithmetic operation."""
    return n % 2 == 0
```

Common O(1) operations: array access, hash table lookup (average), push/pop on stack, arithmetic.

### Logarithmic Time - O(log n)

The number of operations grows logarithmically. Each step eliminates a fraction of the input (typically half). Binary search is the classic example.

```python
def binary_search(arr: list, target: int) -> int:
    """O(log n) - Halves search space each iteration."""
    left, right = 0, len(arr) - 1

    while left <= right:
        mid = (left + right) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1

    return -1
```

The key insight: to search 1 billion elements, we need only ~30 comparisons (log₂(10^9) ≈ 30).

### Linear Time - O(n)

Operations scale directly with input size. Processing each element once typically results in O(n).

```python
def find_max(arr: list) -> int:
    """O(n) - Must examine every element."""
    if not arr:
        return None

    maximum = arr[0]
    for num in arr:
        if num > maximum:
            maximum = num
    return maximum
```

### Linearithmic Time - O(n log n)

Often seen in efficient sorting algorithms. Think of it as doing O(log n) work for each of n elements.

```python
def merge_sort(arr: list) -> list:
    """O(n log n) - Divide and conquer sorting."""
    if len(arr) <= 1:
        return arr

    mid = len(arr) // 2
    left = merge_sort(arr[:mid])
    right = merge_sort(arr[mid:])

    return merge(left, right)

def merge(left: list, right: list) -> list:
    """O(n) - Merging two sorted arrays."""
    result = []
    i = j = 0

    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1

    result.extend(left[i:])
    result.extend(right[j:])
    return result
```

### Quadratic Time - O(n²)

Typically results from nested loops where each loop iterates over n elements.

```python
def bubble_sort(arr: list) -> list:
    """O(n²) - Nested loops comparing pairs."""
    n = len(arr)
    for i in range(n):
        for j in range(0, n - i - 1):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
    return arr

def has_duplicate_pair(arr: list) -> bool:
    """O(n²) - Comparing every pair."""
    n = len(arr)
    for i in range(n):
        for j in range(i + 1, n):
            if arr[i] == arr[j]:
                return True
    return False
```

## Implementation

Here's a practical function demonstrating how to analyze complexity:

```python
def analyze_algorithm(n: int) -> dict:
    """
    Demonstrates different complexity operations.

    Args:
        n: Input size to demonstrate scaling

    Returns:
        Dictionary with operation counts for each complexity class
    """
    results = {
        'O(1)': 0,
        'O(log n)': 0,
        'O(n)': 0,
        'O(n²)': 0
    }

    # O(1) - Constant time operation
    results['O(1)'] = 1  # Just one operation regardless of n

    # O(log n) - Logarithmic operations
    temp = n
    while temp > 1:
        temp //= 2
        results['O(log n)'] += 1

    # O(n) - Linear operations
    for _ in range(n):
        results['O(n)'] += 1

    # O(n²) - Quadratic operations
    for _ in range(n):
        for _ in range(n):
            results['O(n²)'] += 1

    return results

# Example usage:
# analyze_algorithm(100)
# Returns: {'O(1)': 1, 'O(log n)': 6, 'O(n)': 100, 'O(n²)': 10000}
```

### How to Determine Big-O

```python
def determine_complexity(code_pattern: str) -> str:
    """
    Common patterns and their complexities.

    This is a conceptual guide, not executable code.
    """
    patterns = {
        # O(1) patterns
        "single_operation": "O(1)",
        "fixed_iterations": "O(1)",  # for i in range(100)
        "hash_lookup": "O(1)",

        # O(log n) patterns
        "halving_loop": "O(log n)",  # while n > 1: n //= 2
        "binary_search": "O(log n)",

        # O(n) patterns
        "single_loop": "O(n)",
        "two_sequential_loops": "O(n)",  # O(n + n) = O(n)

        # O(n log n) patterns
        "divide_conquer_sort": "O(n log n)",
        "loop_with_binary_search": "O(n log n)",

        # O(n²) patterns
        "nested_loops": "O(n²)",
        "loop_with_linear_search": "O(n²)",

        # O(2^n) patterns
        "recursive_subsets": "O(2^n)",
        "recursive_fib_naive": "O(2^n)",
    }
    return patterns.get(code_pattern, "Unknown")
```

## Common Patterns

### Pattern 1: Drop Constants
**When to use:** Always when expressing final Big-O

**Approach:**
1. Count operations in terms of n
2. Remove all constant multipliers
3. O(2n) → O(n), O(n/2) → O(n), O(100n) → O(n)

**Example:**
```python
def process_twice(arr):
    # First pass: O(n)
    for x in arr:
        print(x)
    # Second pass: O(n)
    for x in arr:
        print(x)
    # Total: O(2n) → O(n)
```

### Pattern 2: Drop Non-Dominant Terms
**When to use:** When you have multiple terms with different growth rates

**Approach:**
1. Identify all terms: n², n, log n, 1
2. Keep only the fastest-growing term
3. O(n² + n) → O(n²), O(n + log n) → O(n)

**Example:**
```python
def mixed_complexity(arr):
    # O(n²)
    for i in arr:
        for j in arr:
            print(i, j)

    # O(n)
    for x in arr:
        print(x)

    # Total: O(n² + n) → O(n²)
```

### Pattern 3: Add vs Multiply
**When to use:** Determining how to combine complexities

**Approach:**
1. Sequential operations: ADD - O(A + B)
2. Nested operations: MULTIPLY - O(A × B)

**Example:**
```python
def sequential(arr_a, arr_b):
    # O(A) where A = len(arr_a)
    for a in arr_a:
        print(a)
    # O(B) where B = len(arr_b)
    for b in arr_b:
        print(b)
    # Total: O(A + B)

def nested(arr_a, arr_b):
    # O(A × B)
    for a in arr_a:
        for b in arr_b:
            print(a, b)
```

## Interview Tips

### Questions to Ask the Interviewer
- "Should I optimize for time or space?" (trade-offs exist)
- "What's the expected input size?" (helps choose algorithm)
- "Are there any constraints on memory usage?"

### Common Mistakes to Avoid
- Forgetting to analyze space complexity (interviewers notice!)
- Confusing O(n) with O(1) for operations like `in` on lists (O(n)) vs sets (O(1))
- Not considering the complexity of built-in operations (sorting is O(n log n))
- Saying O(log n) without explaining why (must halve/divide input each step)

### Optimization Opportunities
- Can we trade space for time? (Use a hash map to avoid nested loops)
- Can we sort first? (Opens up binary search, two pointers)
- Can we precompute anything? (Prefix sums, frequency counts)

### What Interviewers Look For
- Ability to correctly identify complexity without prompting
- Understanding of why an algorithm has a particular complexity
- Awareness of trade-offs between time and space
- Ability to optimize from brute force to efficient solution

## Corner Cases

- **Empty input:** O(1) - no iterations occur
- **Single element:** Same as empty, base case reached immediately
- **Already sorted data:** May affect average case (e.g., quicksort degrades to O(n²))
- **Highly repetitive data:** Can affect hash-based solutions
- **Maximum constraints:** Always consider what happens at the limit (10^5, 10^6)

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Running Sum of 1d Array | Easy | [LeetCode 1480](https://leetcode.com/problems/running-sum-of-1d-array) | Analyze O(n) solution |
| Contains Duplicate | Easy | [LeetCode 217](https://leetcode.com/problems/contains-duplicate) | O(n²) vs O(n) comparison |
| Two Sum | Easy | [LeetCode 1](https://leetcode.com/problems/two-sum) | O(n²) brute force vs O(n) hash |
| Valid Anagram | Easy | [LeetCode 242](https://leetcode.com/problems/valid-anagram) | O(n log n) sort vs O(n) hash |
| Merge Sorted Array | Easy | [LeetCode 88](https://leetcode.com/problems/merge-sorted-array) | O(m+n) linear merge |

### Recommended Practice Order
1. Start with Contains Duplicate - compare brute force and optimal
2. Move to Two Sum - classic hash map optimization example
3. Practice Valid Anagram - multiple valid approaches to compare

## Related Topics

- [Time Complexity](./02-time-complexity.md) - Deep dive into analyzing runtime
- [Space Complexity](./03-space-complexity.md) - Memory analysis techniques
- [Recursion Basics](./04-recursion-basics.md) - Analyzing recursive algorithms
