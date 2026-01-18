# Fibonacci Variants

## Overview

Fibonacci variants are problems that follow the same recurrence pattern as the classic Fibonacci sequence: the answer for a state depends on a fixed number of previous states. These problems are the foundation of linear dynamic programming and appear frequently in interviews as introductory DP questions.

The classic Fibonacci sequence (F(n) = F(n-1) + F(n-2)) teaches the core DP concept: overlapping subproblems that can be solved once and cached. Variants include Tribonacci (three previous states), climbing stairs with different step sizes, and counting problems where you sum possibilities from previous positions.

These problems are interview favorites because they test DP understanding without complex state design. They're often the warm-up question or used to assess if a candidate understands the difference between O(2^n) recursion and O(n) DP.

## Time and Space Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Naive Recursion | O(2^n) | O(n) | Exponential, unusable for n > 40 |
| Memoization | O(n) | O(n) | Cache + stack |
| Tabulation | O(n) | O(n) | Array-based |
| Space Optimized | O(n) | O(1) | Keep only last k values |

**Analysis:**
- Time is always O(n) with DP since each subproblem is solved once
- Space can always be reduced to O(k) where k is the number of previous states needed (usually 2-3)

## Key Concepts

### The Fibonacci Pattern

Any problem where `dp[i]` depends only on a constant number of previous values:

```
dp[i] = f(dp[i-1])                    # Single dependency
dp[i] = f(dp[i-1], dp[i-2])           # Two dependencies (Fibonacci)
dp[i] = f(dp[i-1], dp[i-2], dp[i-3])  # Three dependencies (Tribonacci)
```

### Recognizing Fibonacci Variants

Look for these signals:
1. "Number of ways to reach position n"
2. "Minimum/maximum cost to reach position n"
3. Each step, you can move 1, 2, (or k) positions
4. Linear structure (array, sequence, steps)

### Common Transformations

| Classic Fibonacci | Variant |
|-------------------|---------|
| F(n) = F(n-1) + F(n-2) | Climbing Stairs (ways to reach step n) |
| Sum of previous 2 | Min/max of previous 2 + current cost |
| Fixed step sizes (1, 2) | Variable step sizes |
| No constraints | Constraints (can't use consecutive) |

## Implementation

### Classic Fibonacci

```python
def fibonacci(n: int) -> int:
    """
    Calculate nth Fibonacci number (0-indexed).
    F(0)=0, F(1)=1, F(n)=F(n-1)+F(n-2)

    Time: O(n)
    Space: O(1)
    """
    if n <= 1:
        return n

    prev2, prev1 = 0, 1
    for _ in range(2, n + 1):
        curr = prev1 + prev2
        prev2, prev1 = prev1, curr

    return prev1
```

### Climbing Stairs

```python
def climb_stairs(n: int) -> int:
    """
    Count ways to climb n stairs taking 1 or 2 steps at a time.

    State: dp[i] = number of ways to reach step i
    Recurrence: dp[i] = dp[i-1] + dp[i-2]
    (arrive from step i-1 with 1 step, or step i-2 with 2 steps)

    Time: O(n)
    Space: O(1)
    """
    if n <= 2:
        return n

    prev2, prev1 = 1, 2  # dp[1] = 1, dp[2] = 2

    for _ in range(3, n + 1):
        curr = prev1 + prev2
        prev2, prev1 = prev1, curr

    return prev1
```

### Tribonacci Number

```python
def tribonacci(n: int) -> int:
    """
    Calculate nth Tribonacci number.
    T(0)=0, T(1)=1, T(2)=1, T(n)=T(n-1)+T(n-2)+T(n-3)

    Time: O(n)
    Space: O(1)
    """
    if n == 0:
        return 0
    if n <= 2:
        return 1

    prev3, prev2, prev1 = 0, 1, 1

    for _ in range(3, n + 1):
        curr = prev1 + prev2 + prev3
        prev3, prev2, prev1 = prev2, prev1, curr

    return prev1
```

### Climbing Stairs with K Steps

```python
def climb_stairs_k_steps(n: int, k: int) -> int:
    """
    Count ways to climb n stairs taking 1 to k steps at a time.

    State: dp[i] = ways to reach step i
    Recurrence: dp[i] = sum(dp[i-j] for j in 1..k if i-j >= 0)

    Time: O(n*k)
    Space: O(n) - can optimize to O(k) with sliding window
    """
    if n == 0:
        return 1

    dp = [0] * (n + 1)
    dp[0] = 1  # One way to stay at ground

    for i in range(1, n + 1):
        for j in range(1, min(k, i) + 1):
            dp[i] += dp[i - j]

    return dp[n]
```

### Min Cost Climbing Stairs

```python
def min_cost_climbing_stairs(cost: list[int]) -> int:
    """
    Find minimum cost to reach top of stairs.
    cost[i] is the cost to step on stair i.
    Can take 1 or 2 steps. Can start from stair 0 or 1.

    State: dp[i] = min cost to reach step i
    Recurrence: dp[i] = cost[i] + min(dp[i-1], dp[i-2])

    Time: O(n)
    Space: O(1)
    """
    n = len(cost)
    if n <= 1:
        return 0

    prev2, prev1 = cost[0], cost[1]

    for i in range(2, n):
        curr = cost[i] + min(prev1, prev2)
        prev2, prev1 = prev1, curr

    # Can reach top from last or second-to-last step
    return min(prev1, prev2)
```

### House Robber (Fibonacci with Constraint)

```python
def house_robber(nums: list[int]) -> int:
    """
    Find max sum of non-adjacent elements.

    This is a Fibonacci variant with a twist:
    dp[i] = max money robbing houses 0..i
    dp[i] = max(dp[i-1], dp[i-2] + nums[i])
    Either skip house i, or rob it (can't rob i-1)

    Time: O(n)
    Space: O(1)
    """
    if not nums:
        return 0
    if len(nums) == 1:
        return nums[0]

    prev2 = nums[0]
    prev1 = max(nums[0], nums[1])

    for i in range(2, len(nums)):
        curr = max(prev1, prev2 + nums[i])
        prev2, prev1 = prev1, curr

    return prev1
```

## Common Patterns

### Pattern 1: Count Ways

**When to use:** "How many ways to reach..." problems

**Approach:**
1. dp[i] = number of ways to reach state i
2. Sum up ways from all states that can transition to i
3. Base case: dp[0] = 1 (one way to be at start)

**Example problems:** Climbing Stairs, Decode Ways, Unique Paths

### Pattern 2: Min/Max Cost

**When to use:** "Minimum cost to reach..." problems

**Approach:**
1. dp[i] = min/max cost to reach state i
2. Take min/max of costs from all states that can transition to i
3. Add current cost if applicable
4. Base case: dp[0] = 0 or initial cost

**Example problems:** Min Cost Climbing Stairs, Paint House, Paint Fence

### Pattern 3: Non-Adjacent Selection

**When to use:** "Can't select consecutive elements" problems

**Approach:**
1. dp[i] = best result considering elements 0..i
2. dp[i] = max(dp[i-1], dp[i-2] + value[i])
3. Either skip current or take it (but then must skip previous)

**Example problems:** House Robber, Delete and Earn, Maximum Alternating Sum

## Interview Tips

### Questions to Ask the Interviewer
- Is the sequence 0-indexed or 1-indexed?
- What should I return for edge cases (n=0)?
- Are there constraints on step sizes or selections?

### Common Mistakes to Avoid
- **Off-by-one in base cases:** F(0)=0 vs F(0)=1 matters
- **Forgetting edge cases:** n=0, n=1, empty array
- **Wrong variable update order:** Update all at once or use temp
- **Not returning the right value:** Return prev1, not curr

### Optimization Opportunities
- Almost always can reduce space from O(n) to O(1)
- Consider matrix exponentiation for O(log n) if n is huge
- Look for patterns in output (modular arithmetic often requested)

### What Interviewers Look For
- Recognition that it's a Fibonacci variant
- Clean space optimization
- Correct handling of edge cases
- Clear explanation of recurrence relation

## Corner Cases

- **n = 0:** Typically return 0 or 1 depending on problem
- **n = 1:** Often a simple base case
- **Empty input array:** Return 0 or handle specially
- **Single element:** Usually trivial, but verify
- **Large n with modulo:** Watch for overflow, apply modulo

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Fibonacci Number | Easy | [LeetCode 509](https://leetcode.com/problems/fibonacci-number) | Start here |
| Climbing Stairs | Easy | [LeetCode 70](https://leetcode.com/problems/climbing-stairs) | Classic variant |
| N-th Tribonacci | Easy | [LeetCode 1137](https://leetcode.com/problems/n-th-tribonacci-number) | Three states |
| Min Cost Climbing Stairs | Easy | [LeetCode 746](https://leetcode.com/problems/min-cost-climbing-stairs) | With costs |
| House Robber | Medium | [LeetCode 198](https://leetcode.com/problems/house-robber) | Non-adjacent |
| Decode Ways | Medium | [LeetCode 91](https://leetcode.com/problems/decode-ways) | Count valid decodings |

### Recommended Practice Order
1. Fibonacci Number - pure classic
2. Climbing Stairs - same recurrence, different story
3. Tribonacci - extend to 3 states
4. House Robber - add constraint
5. Decode Ways - more complex conditions

## Related Topics

- [DP Introduction](./01-dp-introduction.md) - Core DP concepts
- [House Robber](./05-house-robber.md) - Extended linear DP
- [Tabulation](./03-tabulation.md) - Bottom-up approach
