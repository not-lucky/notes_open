# Greedy Algorithms

Greedy algorithms make locally optimal choices at each step with the hope of finding a global optimum. Unlike dynamic programming, greedy algorithms don't reconsider previous choices—they commit to decisions immediately. This makes them efficient when the problem has the right structure.

## Prerequisites

Before studying greedy algorithms, ensure you understand:
- [Recursion Basics](../01-fundamentals/04-recursion-basics.md)
- [Time Complexity](../01-fundamentals/02-time-complexity.md)
- [Dynamic Programming Introduction](../13-dynamic-programming/01-dp-introduction.md)

## Core Principles

### Two Key Properties
1. **Greedy Choice Property**: A locally optimal choice leads to a globally optimal solution
2. **Optimal Substructure**: An optimal solution contains optimal solutions to subproblems

### Greedy vs Dynamic Programming
| Aspect | Greedy | Dynamic Programming |
|--------|--------|---------------------|
| Decision making | Make best choice now, never reconsider | Consider all choices, pick best |
| Subproblems | Solves one subproblem | May solve many overlapping subproblems |
| Proof required | Greedy choice property | Optimal substructure |
| Efficiency | Usually O(n) or O(n log n) | Often O(n²) or higher |

## Topics in This Category

### Foundations (Topic 01)
| # | Topic | Description |
|---|-------|-------------|
| 01 | [Greedy Introduction](./01-greedy-introduction.md) | Greedy choice property, when greedy works |

### Classic Greedy Problems (Topics 02-08)
| # | Topic | Description |
|---|-------|-------------|
| 02 | [Activity Selection](./02-activity-selection.md) | Interval scheduling maximization |
| 03 | [Fractional Knapsack](./03-fractional-knapsack.md) | Greedy vs DP knapsack comparison |
| 04 | [Huffman Coding](./04-huffman-coding.md) | Optimal prefix-free codes |
| 05 | [Jump Game](./05-jump-game.md) | Jump Game I and II problems |
| 06 | [Gas Station](./06-gas-station.md) | Circular tour problem |
| 07 | [Task Scheduler](./07-task-scheduler.md) | CPU task scheduling with cooldown |
| 08 | [Interval Partitioning](./08-interval-partitioning.md) | Meeting Rooms II problem |

## Learning Path

### Day 1: Foundations
1. Start with [Greedy Introduction](./01-greedy-introduction.md) to understand core concepts
2. Learn to prove greedy correctness with exchange arguments

### Day 2: Interval Problems
3. Study [Activity Selection](./02-activity-selection.md) - the classic greedy problem
4. Master [Interval Partitioning](./08-interval-partitioning.md) for resource allocation

### Day 3: Optimization Problems
5. Learn [Fractional Knapsack](./03-fractional-knapsack.md) - compare with 0/1 knapsack
6. Study [Huffman Coding](./04-huffman-coding.md) for optimal encoding

### Day 4: Interview Favorites
7. Practice [Jump Game](./05-jump-game.md) variations
8. Solve [Gas Station](./06-gas-station.md) and [Task Scheduler](./07-task-scheduler.md)

## Common Greedy Patterns

| Pattern | Example Problems | Key Insight |
|---------|------------------|-------------|
| Interval Scheduling | Activity Selection, Meeting Rooms | Sort by end time, pick non-overlapping |
| Fractional Selection | Fractional Knapsack | Take items by value/weight ratio |
| Greedy Counting | Jump Game, Gas Station | Track cumulative resources |
| Priority Queue Greedy | Huffman, Task Scheduler | Always process highest priority |

## When Does Greedy Work?

### Greedy Works When
1. **Optimal substructure exists**: Solution to problem contains solutions to subproblems
2. **Greedy choice property holds**: Local optimum leads to global optimum
3. **No backtracking needed**: Decisions are final

### Greedy Fails When
1. Future choices depend on current state in complex ways
2. Need to consider all combinations (use DP instead)
3. Problem requires finding all solutions (use backtracking)

## Interview Strategy

### Recognizing Greedy Problems
1. "Find the minimum/maximum number of..."
2. Interval or scheduling problems
3. Problems with clear sorting criteria
4. When optimal solution seems intuitively greedy

### Problem-Solving Framework
1. **Identify the greedy choice**: What's the best local decision?
2. **Prove it works**: Exchange argument or contradiction
3. **Reduce to subproblem**: After greedy choice, what remains?
4. **Implement efficiently**: Usually involves sorting

### Proving Greedy Correctness
1. **Greedy stays ahead**: Show greedy is never worse at any step
2. **Exchange argument**: Show swapping any choice for greedy doesn't improve
3. **Contradiction**: Assume greedy is wrong, derive contradiction

## Complexity Reference

| Problem | Time | Space | Key Operation |
|---------|------|-------|---------------|
| Activity Selection | O(n log n) | O(1) | Sort by end time |
| Fractional Knapsack | O(n log n) | O(1) | Sort by value/weight |
| Huffman Coding | O(n log n) | O(n) | Priority queue operations |
| Jump Game | O(n) | O(1) | Single pass |
| Gas Station | O(n) | O(1) | Single pass |
| Task Scheduler | O(n) | O(1) | Count frequencies |

## Related Categories

- [Dynamic Programming](../13-dynamic-programming/README.md) - When greedy doesn't work
- [Sorting](../11-sorting/README.md) - Often first step in greedy algorithms
- [Heaps](../09-heaps/README.md) - Priority queues for greedy selection
