# Dynamic Programming Introduction

## Overview

Dynamic programming (DP) is an algorithmic paradigm that solves complex problems by breaking them down into simpler overlapping subproblems. Unlike divide-and-conquer which solves independent subproblems, DP recognizes when the same subproblem appears multiple times and stores its solution to avoid redundant computation.

The term "dynamic programming" was coined by Richard Bellman in the 1950s. Despite its name, it has nothing to do with "programming" in the coding sense—it refers to "programming" as in planning or optimization. DP is essentially smart recursion with memory.

Dynamic programming is arguably the most important topic for technical interviews at top companies. Nearly every FAANG interview includes at least one DP problem, and mastery of DP patterns can differentiate a good candidate from a great one.

## Time and Space Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Naive Recursion | O(2^n) or worse | O(n) stack | Exponential due to redundant calls |
| Memoization | O(subproblems × work per subproblem) | O(n) or O(n²) | Top-down with cache |
| Tabulation | O(subproblems × work per subproblem) | O(n) or O(n²) | Bottom-up, often optimizable |

**Analysis:**
- DP transforms exponential time into polynomial time by eliminating redundant work
- Space can often be optimized when you only need the last few states

## Key Concepts

### Overlapping Subproblems

A problem has overlapping subproblems if the same subproblem is solved multiple times. This is the key insight that makes DP worthwhile.

```
Fibonacci Recursion Tree for fib(5):
                    fib(5)
                   /      \
              fib(4)       fib(3)
             /    \        /    \
         fib(3)  fib(2)  fib(2) fib(1)
         /   \
     fib(2) fib(1)
```

Notice how `fib(3)` is computed twice, `fib(2)` is computed three times. This redundancy grows exponentially.

### Optimal Substructure

A problem has optimal substructure if an optimal solution to the problem can be constructed from optimal solutions of its subproblems.

**Example:** Shortest path from A to C via B = shortest path from A to B + shortest path from B to C.

Not all problems have this property. For example, the "longest simple path" problem does NOT have optimal substructure because paths must be simple (no repeated nodes).

### State Definition

The "state" captures all the information needed to solve a subproblem. Defining the right state is often the hardest part of DP.

Common state patterns:
- `dp[i]`: Answer considering first i elements
- `dp[i][j]`: Answer considering elements from i to j
- `dp[i][j]`: Answer for first i elements of array1, j elements of array2
- `dp[i][w]`: Answer considering first i items with capacity w

## Implementation

### Naive Fibonacci (Exponential)

```python
def fib_naive(n: int) -> int:
    """
    Calculate nth Fibonacci number using naive recursion.

    Time: O(2^n) - exponential, very slow
    Space: O(n) - recursion stack depth
    """
    if n <= 1:
        return n
    return fib_naive(n - 1) + fib_naive(n - 2)
```

### Fibonacci with Memoization (Top-Down)

```python
def fib_memo(n: int, memo: dict = None) -> int:
    """
    Calculate nth Fibonacci using memoization (top-down DP).

    Time: O(n) - each subproblem solved once
    Space: O(n) - memo dictionary + recursion stack
    """
    if memo is None:
        memo = {}

    if n <= 1:
        return n

    if n in memo:
        return memo[n]

    memo[n] = fib_memo(n - 1, memo) + fib_memo(n - 2, memo)
    return memo[n]
```

### Fibonacci with Tabulation (Bottom-Up)

```python
def fib_tabulation(n: int) -> int:
    """
    Calculate nth Fibonacci using tabulation (bottom-up DP).

    Time: O(n)
    Space: O(n) - can be optimized to O(1)
    """
    if n <= 1:
        return n

    dp = [0] * (n + 1)
    dp[0] = 0
    dp[1] = 1

    for i in range(2, n + 1):
        dp[i] = dp[i - 1] + dp[i - 2]

    return dp[n]


def fib_optimized(n: int) -> int:
    """
    Space-optimized Fibonacci.

    Time: O(n)
    Space: O(1)
    """
    if n <= 1:
        return n

    prev2, prev1 = 0, 1
    for _ in range(2, n + 1):
        curr = prev1 + prev2
        prev2 = prev1
        prev1 = curr

    return prev1
```

## Common Patterns

### Pattern 1: State + Transition Framework

**When to use:** Every DP problem follows this pattern

**Approach:**
1. Define the state: What does `dp[i]` (or `dp[i][j]`) represent?
2. Find the recurrence relation: How does `dp[i]` depend on smaller states?
3. Identify base cases: What are the trivial cases?
4. Determine computation order: Which direction to fill the table?
5. Extract the answer: Where is the final answer stored?

**Example:**
```
Climbing Stairs Problem:
- State: dp[i] = number of ways to reach step i
- Recurrence: dp[i] = dp[i-1] + dp[i-2] (can take 1 or 2 steps)
- Base cases: dp[0] = 1, dp[1] = 1
- Order: Left to right (i = 2 to n)
- Answer: dp[n]
```

### Pattern 2: Decision at Each Step

**When to use:** When you make a choice at each step (take/skip, include/exclude)

**Approach:**
1. Consider all possible decisions at current state
2. Take the optimal choice (min/max) among all decisions
3. Each decision leads to a smaller subproblem

**Example problems:** House Robber, Knapsack, Coin Change

### Pattern 3: Subproblem as Prefix/Suffix

**When to use:** When the problem involves sequences

**Approach:**
1. `dp[i]` represents answer for first `i` elements (prefix)
2. Or `dp[i]` represents answer for elements from `i` to end (suffix)
3. Build solution by extending by one element at a time

**Example problems:** Longest Increasing Subsequence, Maximum Subarray

## Interview Tips

### Questions to Ask the Interviewer
- What are the constraints on input size? (Helps determine if O(n²) is acceptable)
- Can the input contain negative numbers? (Affects some DP solutions)
- Should I return the count, the actual path, or just true/false?

### Common Mistakes to Avoid
- **Wrong state definition:** If your recurrence doesn't work, your state might be incomplete
- **Missing base cases:** Always handle the trivial cases (empty, single element)
- **Off-by-one errors:** Be careful with array indices and loop bounds
- **Not initializing properly:** Understand what initial values mean (0, 1, infinity?)

### Optimization Opportunities
- **Space optimization:** If current state only depends on last few states, reduce space
- **Early termination:** If you find the answer, stop early
- **Dimension reduction:** Sometimes O(n²) can become O(n) with clever state

### What Interviewers Look For
- Can you recognize when DP applies?
- Can you define a clear state and recurrence?
- Can you trace through the solution with an example?
- Can you analyze and optimize complexity?

## Corner Cases

- **Empty input:** Usually return 0 or 1 depending on problem
- **Single element:** Often a base case
- **All same elements:** Test your recurrence handles this
- **Maximum/minimum values:** Check for integer overflow
- **Input size of 0 or 1:** Always handle explicitly

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Climbing Stairs | Easy | [LeetCode 70](https://leetcode.com/problems/climbing-stairs) | Classic intro to DP |
| Fibonacci Number | Easy | [LeetCode 509](https://leetcode.com/problems/fibonacci-number) | Start here |
| Min Cost Climbing Stairs | Easy | [LeetCode 746](https://leetcode.com/problems/min-cost-climbing-stairs) | Add cost to climbing |
| Tribonacci Number | Easy | [LeetCode 1137](https://leetcode.com/problems/n-th-tribonacci-number) | Fibonacci variant |
| House Robber | Medium | [LeetCode 198](https://leetcode.com/problems/house-robber) | Decision at each step |

### Recommended Practice Order
1. Start with Fibonacci Number to understand memoization vs tabulation
2. Move to Climbing Stairs to see DP in a different context
3. Try House Robber to practice the "take or skip" pattern

## Related Topics

- [Memoization](./02-memoization.md) - Deep dive into top-down approach
- [Tabulation](./03-tabulation.md) - Deep dive into bottom-up approach
- [Recursion Basics](../01-fundamentals/04-recursion-basics.md) - Foundation for DP
