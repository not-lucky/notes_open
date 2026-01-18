# Dynamic Programming

Dynamic programming (DP) is a problem-solving technique that solves complex problems by breaking them into simpler overlapping subproblems, storing their solutions to avoid redundant computation. It's one of the most important topics for technical interviews.

## Prerequisites

Before studying dynamic programming, ensure you understand:
- [Recursion Basics](../01-fundamentals/04-recursion-basics.md)
- [Time Complexity](../01-fundamentals/02-time-complexity.md)
- [Space Complexity](../01-fundamentals/03-space-complexity.md)

## Core Principles

### Two Key Properties
1. **Overlapping Subproblems**: Same subproblems are solved multiple times
2. **Optimal Substructure**: Optimal solution can be constructed from optimal solutions of subproblems

### Two Approaches
1. **Top-Down (Memoization)**: Recursive with caching
2. **Bottom-Up (Tabulation)**: Iterative, building from base cases

## Topics in This Category

### Foundations (Topics 01-03)
| # | Topic | Description |
|---|-------|-------------|
| 01 | [DP Introduction](./01-dp-introduction.md) | Overlapping subproblems, optimal substructure |
| 02 | [Memoization](./02-memoization.md) | Top-down approach with caching |
| 03 | [Tabulation](./03-tabulation.md) | Bottom-up iterative approach |

### Classic DP Patterns (Topics 04-08)
| # | Topic | Description |
|---|-------|-------------|
| 04 | [Fibonacci Variants](./04-fibonacci-variants.md) | Climbing stairs, tribonacci sequences |
| 05 | [House Robber](./05-house-robber.md) | Linear DP patterns |
| 06 | [Coin Change](./06-coin-change.md) | Unbounded knapsack pattern |
| 07 | [0/1 Knapsack](./07-01-knapsack.md) | Classic bounded knapsack problem |
| 08 | [Unbounded Knapsack](./08-unbounded-knapsack.md) | Items can be reused unlimited times |

### String DP (Topics 09-13)
| # | Topic | Description |
|---|-------|-------------|
| 09 | [Longest Common Subsequence](./09-longest-common-subsequence.md) | LCS and variations |
| 10 | [Longest Increasing Subsequence](./10-longest-increasing-subsequence.md) | LIS with O(n log n) solution |
| 11 | [Edit Distance](./11-edit-distance.md) | Levenshtein distance algorithm |
| 12 | [Matrix Chain Multiplication](./12-matrix-chain-multiplication.md) | Interval DP pattern |
| 13 | [Palindrome DP](./13-palindrome-dp.md) | Longest palindromic subsequence/substring |

### Grid DP (Topics 14-15)
| # | Topic | Description |
|---|-------|-------------|
| 14 | [Unique Paths](./14-unique-paths.md) | Grid traversal counting |
| 15 | [Minimum Path Sum](./15-minimum-path-sum.md) | Grid DP optimization |

### Advanced DP (Topics 16-22)
| # | Topic | Description |
|---|-------|-------------|
| 16 | [Word Break](./16-word-break.md) | String partitioning problems |
| 17 | [Partition Problems](./17-partition-problems.md) | Equal subset sum, partition into K subsets |
| 18 | [Stock Problems](./18-stock-problems.md) | Buy/sell stock problem series |
| 19 | [DP on Strings](./19-dp-on-strings.md) | Distinct subsequences, interleaving strings |
| 20 | [DP with Bitmask](./20-dp-with-bitmask.md) | State compression techniques |
| 21 | [DP on Trees](./21-dp-on-trees.md) | Tree DP patterns |
| 22 | [State Machine DP](./22-state-machine-dp.md) | State transition modeling |

## Learning Path

### Week 1: Foundations
1. Start with [DP Introduction](./01-dp-introduction.md) to understand core concepts
2. Learn [Memoization](./02-memoization.md) for top-down approach
3. Master [Tabulation](./03-tabulation.md) for bottom-up approach

### Week 2: Classic Patterns
4. Practice [Fibonacci Variants](./04-fibonacci-variants.md)
5. Study [House Robber](./05-house-robber.md) for linear DP
6. Learn [Coin Change](./06-coin-change.md) problems
7. Master [0/1 Knapsack](./07-01-knapsack.md) - a fundamental pattern

### Week 3: String and Sequence DP
8. Study [LCS](./09-longest-common-subsequence.md) and [LIS](./10-longest-increasing-subsequence.md)
9. Learn [Edit Distance](./11-edit-distance.md)
10. Practice [Palindrome DP](./13-palindrome-dp.md)

### Week 4: Advanced Topics
11. Study grid problems: [Unique Paths](./14-unique-paths.md), [Min Path Sum](./15-minimum-path-sum.md)
12. Learn [State Machine DP](./22-state-machine-dp.md)
13. Practice [DP with Bitmask](./20-dp-with-bitmask.md) for optimization

## Common DP Patterns

| Pattern | Example Problems | Key Insight |
|---------|------------------|-------------|
| Linear DP | House Robber, Climbing Stairs | State depends on previous 1-2 elements |
| Knapsack | 0/1 Knapsack, Coin Change | Take or skip each item |
| String DP | LCS, Edit Distance | 2D table for two strings |
| Grid DP | Unique Paths, Min Path Sum | Move right or down |
| Interval DP | Matrix Chain, Palindrome | Consider all subintervals |
| State Machine | Stock Problems, State Transitions | Model as finite state machine |

## Interview Strategy

### Recognizing DP Problems
1. "Find the minimum/maximum..."
2. "Count the number of ways..."
3. "Is it possible to..."
4. Can the problem be broken into subproblems?
5. Are there overlapping subproblems?

### Problem-Solving Framework
1. **Define the state**: What does `dp[i]` (or `dp[i][j]`) represent?
2. **Find the recurrence**: How is `dp[i]` computed from smaller states?
3. **Identify base cases**: What are the trivial cases?
4. **Determine traversal order**: Which direction to fill the table?
5. **Optimize space**: Can you reduce from 2D to 1D?

## Complexity Reference

| Problem Type | Time | Space | Optimized Space |
|--------------|------|-------|-----------------|
| Linear DP | O(n) | O(n) | O(1) |
| 2D DP (strings) | O(n*m) | O(n*m) | O(min(n,m)) |
| Knapsack | O(n*W) | O(n*W) | O(W) |
| Interval DP | O(n^3) | O(n^2) | O(n^2) |
| Bitmask DP | O(2^n * n) | O(2^n) | O(2^n) |

## Related Categories

- [Recursion](../01-fundamentals/04-recursion-basics.md) - Foundation for memoization
- [Greedy](../14-greedy/README.md) - Alternative when local optimum leads to global
- [Backtracking](../15-backtracking/README.md) - When DP won't work (need all solutions)
