# Recursion Basics

## Overview

Recursion is a problem-solving technique where a function calls itself to solve smaller instances of the same problem. It's a fundamental concept that underlies many advanced algorithms including divide-and-conquer, dynamic programming, backtracking, and tree/graph traversals.

In technical interviews, recursion appears constantly. Many problems have elegant recursive solutions, and understanding recursion is essential for tackling trees, graphs, and dynamic programming. Interviewers assess whether you understand base cases, can trace through recursive calls, and recognize when recursion is appropriate.

The key insight is that recursion breaks complex problems into simpler subproblems. If you can solve the problem for size n-1 (or n/2), you can often extend that to solve for size n. This "recursive leap of faith" - trusting that the recursive call works correctly - is central to thinking recursively.

## Time and Space Complexity

| Recursion Pattern | Time Complexity | Space Complexity | Example |
|-------------------|-----------------|------------------|---------|
| Linear (single call) | O(n) | O(n) stack | Factorial |
| Binary (two calls, n-1) | O(2^n) | O(n) stack | Naive Fibonacci |
| Binary (two calls, n/2) | O(n log n) | O(log n) stack | Merge sort |
| Multiple branches | Varies | O(depth) stack | Backtracking |
| Tail recursive | O(n) | O(1) if optimized | Accumulator pattern |

**Analysis:**
- Space = O(maximum recursion depth) for the call stack
- Each recursive call adds a stack frame with local variables
- Tail recursion can be optimized to O(1) space in some languages (not Python)

## Key Concepts

### Base Case and Recursive Case

Every recursive function needs at least one base case (when to stop) and at least one recursive case (how to reduce the problem).

```python
def factorial(n: int) -> int:
    """
    Classic recursion example.

    Base case: n <= 1 returns 1
    Recursive case: n * factorial(n-1)

    Time: O(n) - n recursive calls
    Space: O(n) - n stack frames
    """
    # Base case: stop recursion
    if n <= 1:
        return 1

    # Recursive case: reduce problem size
    return n * factorial(n - 1)


def sum_array(arr: list, index: int = 0) -> int:
    """
    Sum array elements recursively.

    Base case: index reaches end of array
    Recursive case: current element + sum of rest
    """
    # Base case
    if index >= len(arr):
        return 0

    # Recursive case
    return arr[index] + sum_array(arr, index + 1)
```

### The Call Stack

Understanding the call stack is crucial for tracing recursion and understanding space complexity.

```python
def countdown(n: int) -> None:
    """
    Visualizing the call stack.

    countdown(3) call stack:
    [countdown(3)] prints 3
    [countdown(3), countdown(2)] prints 2
    [countdown(3), countdown(2), countdown(1)] prints 1
    [countdown(3), countdown(2), countdown(1), countdown(0)] returns
    Stack unwinds...
    """
    if n < 0:
        return

    print(n)
    countdown(n - 1)
    print(f"Returned from countdown({n - 1})")


def trace_factorial(n: int, depth: int = 0) -> int:
    """Factorial with call stack visualization."""
    indent = "  " * depth
    print(f"{indent}factorial({n}) called")

    if n <= 1:
        print(f"{indent}factorial({n}) returns 1 (base case)")
        return 1

    result = n * trace_factorial(n - 1, depth + 1)
    print(f"{indent}factorial({n}) returns {result}")
    return result

# trace_factorial(4) output:
# factorial(4) called
#   factorial(3) called
#     factorial(2) called
#       factorial(1) called
#       factorial(1) returns 1 (base case)
#     factorial(2) returns 2
#   factorial(3) returns 6
# factorial(4) returns 24
```

### Recursion vs Iteration

Most recursive solutions can be converted to iterative ones, often with better space efficiency.

```python
def fibonacci_recursive(n: int) -> int:
    """
    Naive recursive Fibonacci - DON'T USE THIS.

    Time: O(2^n) - exponential due to repeated calculations
    Space: O(n) - recursion depth

    Problem: Calculates same values multiple times.
    fib(5) calls fib(4) and fib(3)
    fib(4) calls fib(3) and fib(2)  # fib(3) calculated twice!
    """
    if n <= 1:
        return n
    return fibonacci_recursive(n - 1) + fibonacci_recursive(n - 2)


def fibonacci_iterative(n: int) -> int:
    """
    Iterative Fibonacci - efficient.

    Time: O(n) - single pass
    Space: O(1) - only two variables
    """
    if n <= 1:
        return n

    prev2, prev1 = 0, 1
    for _ in range(2, n + 1):
        current = prev1 + prev2
        prev2 = prev1
        prev1 = current

    return prev1


def fibonacci_memoized(n: int, memo: dict = None) -> int:
    """
    Memoized Fibonacci - best of both worlds.

    Time: O(n) - each value calculated once
    Space: O(n) - memo storage + stack

    Memoization caches results to avoid recalculation.
    """
    if memo is None:
        memo = {}

    if n in memo:
        return memo[n]

    if n <= 1:
        return n

    memo[n] = fibonacci_memoized(n - 1, memo) + fibonacci_memoized(n - 2, memo)
    return memo[n]
```

### Memoization

Memoization stores computed results to avoid redundant calculations. It's the key to making recursive solutions efficient.

```python
def climb_stairs(n: int) -> int:
    """
    Count ways to climb n stairs (1 or 2 steps at a time).

    Without memo: O(2^n) time
    With memo: O(n) time, O(n) space

    This is essentially Fibonacci in disguise.
    """
    memo = {}

    def helper(remaining: int) -> int:
        if remaining in memo:
            return memo[remaining]

        if remaining <= 0:
            return 1 if remaining == 0 else 0

        memo[remaining] = helper(remaining - 1) + helper(remaining - 2)
        return memo[remaining]

    return helper(n)


# Using functools.lru_cache for automatic memoization
from functools import lru_cache

@lru_cache(maxsize=None)
def climb_stairs_cached(n: int) -> int:
    """Same as above but using Python's built-in cache."""
    if n <= 1:
        return 1
    return climb_stairs_cached(n - 1) + climb_stairs_cached(n - 2)
```

## Implementation

Classic recursive implementations you should know:

```python
def binary_search_recursive(arr: list, target: int,
                           left: int = None, right: int = None) -> int:
    """
    Binary search using recursion.

    Time: O(log n) - halving each call
    Space: O(log n) - recursion depth

    Args:
        arr: Sorted list to search
        target: Value to find
        left: Left boundary
        right: Right boundary

    Returns:
        Index of target, or -1 if not found
    """
    if left is None:
        left, right = 0, len(arr) - 1

    # Base case: element not found
    if left > right:
        return -1

    mid = (left + right) // 2

    # Base case: element found
    if arr[mid] == target:
        return mid

    # Recursive cases: search appropriate half
    if arr[mid] < target:
        return binary_search_recursive(arr, target, mid + 1, right)
    else:
        return binary_search_recursive(arr, target, left, mid - 1)


def reverse_string_recursive(s: str) -> str:
    """
    Reverse string using recursion.

    Time: O(n) - n recursive calls
    Space: O(n) - stack + string creation

    Demonstrates simple linear recursion.
    """
    # Base case
    if len(s) <= 1:
        return s

    # Recursive case: last char + reverse of rest
    return s[-1] + reverse_string_recursive(s[:-1])


def power(base: float, exponent: int) -> float:
    """
    Calculate base^exponent using fast exponentiation.

    Time: O(log n) - halving exponent each call
    Space: O(log n) - recursion depth

    Uses: x^n = (x^(n/2))^2 for even n
          x^n = x * x^(n-1) for odd n
    """
    # Base cases
    if exponent == 0:
        return 1
    if exponent < 0:
        return 1 / power(base, -exponent)

    # Recursive cases
    if exponent % 2 == 0:
        half = power(base, exponent // 2)
        return half * half
    else:
        return base * power(base, exponent - 1)
```

### Tree Recursion

Trees are naturally recursive structures where recursion shines.

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


def tree_height(root: TreeNode) -> int:
    """
    Calculate height of binary tree.

    Time: O(n) - visit every node
    Space: O(h) - height of tree (recursion depth)

    Base case: empty tree has height -1 (or 0 depending on definition)
    Recursive case: 1 + max(left height, right height)
    """
    if root is None:
        return -1

    left_height = tree_height(root.left)
    right_height = tree_height(root.right)

    return 1 + max(left_height, right_height)


def count_nodes(root: TreeNode) -> int:
    """Count total nodes in binary tree."""
    if root is None:
        return 0

    return 1 + count_nodes(root.left) + count_nodes(root.right)


def inorder_traversal(root: TreeNode) -> list:
    """
    Inorder traversal: left, root, right.

    For BST, this gives sorted order.
    """
    if root is None:
        return []

    return (inorder_traversal(root.left) +
            [root.val] +
            inorder_traversal(root.right))
```

## Common Patterns

### Pattern 1: Linear Recursion
**When to use:** Processing sequences one element at a time

**Approach:**
1. Base case: empty input or single element
2. Recursive case: process first/last element + recurse on rest

**Example:**
```python
def find_max(arr: list, index: int = 0) -> int:
    """Find maximum element recursively."""
    if index == len(arr) - 1:
        return arr[index]

    rest_max = find_max(arr, index + 1)
    return max(arr[index], rest_max)
```

### Pattern 2: Divide and Conquer
**When to use:** Problem can be split into independent subproblems

**Approach:**
1. Divide: split problem into smaller parts
2. Conquer: solve subproblems recursively
3. Combine: merge solutions

**Example:**
```python
def merge_sort(arr: list) -> list:
    """Classic divide and conquer."""
    if len(arr) <= 1:
        return arr

    mid = len(arr) // 2
    left = merge_sort(arr[:mid])    # Divide
    right = merge_sort(arr[mid:])   # Divide

    # Combine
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

### Pattern 3: Accumulator Pattern
**When to use:** Building up a result through recursion

**Approach:**
1. Pass accumulator as parameter
2. Update accumulator at each step
3. Return accumulator at base case

**Example:**
```python
def factorial_tail(n: int, accumulator: int = 1) -> int:
    """
    Tail-recursive factorial.

    The recursive call is the last operation.
    Some languages optimize this to O(1) space.
    """
    if n <= 1:
        return accumulator
    return factorial_tail(n - 1, n * accumulator)


def reverse_list(arr: list, result: list = None) -> list:
    """Reverse using accumulator."""
    if result is None:
        result = []

    if not arr:
        return result

    result.append(arr[-1])
    return reverse_list(arr[:-1], result)
```

### Pattern 4: Backtracking
**When to use:** Exploring all possibilities, pruning invalid paths

**Approach:**
1. Make a choice
2. Recurse
3. Undo the choice (backtrack)

**Example:**
```python
def generate_parentheses(n: int) -> list:
    """Generate all valid combinations of n pairs of parentheses."""
    result = []

    def backtrack(current: str, open_count: int, close_count: int):
        # Base case: valid complete string
        if len(current) == 2 * n:
            result.append(current)
            return

        # Can add open paren if we haven't used all
        if open_count < n:
            backtrack(current + '(', open_count + 1, close_count)

        # Can add close paren if it wouldn't exceed open
        if close_count < open_count:
            backtrack(current + ')', open_count, close_count + 1)

    backtrack('', 0, 0)
    return result
```

## Interview Tips

### Questions to Ask the Interviewer
- "Can I use recursion, or do you prefer iterative?"
- "Are there any stack depth constraints?"
- "Is memoization acceptable for optimization?"

### Common Mistakes to Avoid
- **Missing base case:** Causes infinite recursion and stack overflow
- **Wrong base case:** Returns incorrect result for edge cases
- **Not reducing problem size:** Each recursive call must move toward base case
- **Forgetting to return:** Missing return statement in recursive call
- **Modifying shared state incorrectly:** Pass by reference issues

```python
# Common mistake: Forgetting to return
def broken_sum(arr, i=0):
    if i >= len(arr):
        return 0
    arr[i] + broken_sum(arr, i + 1)  # Missing return!

# Fixed
def correct_sum(arr, i=0):
    if i >= len(arr):
        return 0
    return arr[i] + correct_sum(arr, i + 1)
```

### Optimization Opportunities
- Add memoization to avoid recalculation
- Convert to iteration for O(1) space
- Use tail recursion when possible
- Prune branches early in backtracking

### What Interviewers Look For
- Correct identification of base cases
- Clear recursive relationship
- Awareness of time/space complexity
- Ability to convert between recursive/iterative
- Understanding of when memoization helps

## Corner Cases

- **Empty input:** Base case should handle it
- **Single element:** Often a base case itself
- **Maximum recursion depth:** Python default is ~1000
- **Negative numbers:** May need special base case
- **Large inputs:** Consider iterative solution

```python
# Handle potential stack overflow
import sys
sys.setrecursionlimit(10000)  # Use carefully

# Or better: convert to iterative
def safe_factorial(n: int) -> int:
    """Iterative version avoids stack limits."""
    result = 1
    for i in range(2, n + 1):
        result *= i
    return result
```

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Climbing Stairs | Easy | [LeetCode 70](https://leetcode.com/problems/climbing-stairs) | Classic recursion + memoization |
| Reverse Linked List | Easy | [LeetCode 206](https://leetcode.com/problems/reverse-linked-list) | Recursive vs iterative |
| Maximum Depth of Binary Tree | Easy | [LeetCode 104](https://leetcode.com/problems/maximum-depth-of-binary-tree) | Tree recursion intro |
| Generate Parentheses | Medium | [LeetCode 22](https://leetcode.com/problems/generate-parentheses) | Backtracking |
| Pow(x, n) | Medium | [LeetCode 50](https://leetcode.com/problems/powx-n) | Fast exponentiation |
| Subsets | Medium | [LeetCode 78](https://leetcode.com/problems/subsets) | Backtracking pattern |

### Recommended Practice Order
1. Start with Climbing Stairs - understand memoization
2. Move to Maximum Depth - tree recursion basics
3. Practice Generate Parentheses - backtracking fundamentals
4. Challenge yourself with Subsets - more complex backtracking

## Related Topics

- [Big-O Notation](./01-big-o-notation.md) - Complexity analysis for recursion
- [Time Complexity](./02-time-complexity.md) - Analyzing recursive time
- [Space Complexity](./03-space-complexity.md) - Stack space implications
- [Trees](../08-trees/README.md) - Natural recursive structures
- [Dynamic Programming](../13-dynamic-programming/README.md) - Optimized recursion
- [Backtracking](../15-backtracking/README.md) - Recursive exploration
