# Backtracking

Backtracking is an algorithmic technique that considers searching every possible combination to solve a computational problem. It builds candidates for solutions incrementally and abandons candidates ("backtracks") as soon as it determines that the candidate cannot possibly lead to a valid solution.

## Prerequisites

Before studying backtracking, ensure you understand:
- [Recursion Basics](../01-fundamentals/04-recursion-basics.md)
- [Time Complexity](../01-fundamentals/02-time-complexity.md)
- [Trees](../08-trees/README.md)

## Core Principles

### The Backtracking Template
1. **Choose**: Make a choice from available options
2. **Explore**: Recursively explore with that choice
3. **Unchoose**: Undo the choice (backtrack) to try alternatives

### Backtracking vs Other Techniques
| Aspect | Backtracking | Brute Force | Dynamic Programming |
|--------|--------------|-------------|---------------------|
| Approach | Prune invalid branches | Try everything | Optimal substructure |
| Pruning | Yes, early termination | No pruning | N/A |
| Use case | Find all solutions | Simple problems | Optimization problems |
| Efficiency | Better via pruning | Exponential | Polynomial (often) |

## Topics in This Category

### Foundations (Topic 01)
| # | Topic | Description |
|---|-------|-------------|
| 01 | [Backtracking Introduction](./01-backtracking-intro.md) | Template, pruning, state space tree |

### Classic Backtracking Problems (Topics 02-08)
| # | Topic | Description |
|---|-------|-------------|
| 02 | [Permutations](./02-permutations.md) | Generate all permutations |
| 03 | [Combinations](./03-combinations.md) | Generate combinations, C(n,k) |
| 04 | [Subsets](./04-subsets.md) | Power set generation |
| 05 | [N-Queens](./05-n-queens.md) | Classic constraint satisfaction |
| 06 | [Sudoku Solver](./06-sudoku-solver.md) | Constraint propagation |
| 07 | [Word Search](./07-word-search.md) | Grid-based backtracking |
| 08 | [Palindrome Partitioning](./08-palindrome-partitioning.md) | String backtracking |

## Learning Path

### Day 1: Foundations
1. Start with [Backtracking Introduction](./01-backtracking-intro.md) to understand core concepts
2. Learn the recursive template and state space tree visualization

### Day 2: Enumeration Problems
3. Study [Permutations](./02-permutations.md) - the classic generate-all problem
4. Master [Combinations](./03-combinations.md) and [Subsets](./04-subsets.md)

### Day 3: Constraint Satisfaction
5. Learn [N-Queens](./05-n-queens.md) - classic constraint satisfaction
6. Study [Sudoku Solver](./06-sudoku-solver.md) for advanced constraints

### Day 4: Application Problems
7. Practice [Word Search](./07-word-search.md) for grid backtracking
8. Solve [Palindrome Partitioning](./08-palindrome-partitioning.md) for string backtracking

## Common Backtracking Patterns

| Pattern | Example Problems | Key Insight |
|---------|------------------|-------------|
| Generate All | Permutations, Subsets | Build all valid combinations |
| Constraint Satisfaction | N-Queens, Sudoku | Check constraints before placing |
| Path Finding | Word Search | Track visited state |
| Partition | Palindrome Partitioning | Try all split points |

## When to Use Backtracking

### Backtracking Works When
1. **Find all solutions**: Need to enumerate every valid combination
2. **Constraint satisfaction**: Multiple constraints to satisfy
3. **Decision problems**: Yes/no answer with exhaustive search
4. **Optimization with pruning**: Can eliminate invalid branches early

### Backtracking May Be Slow When
1. Few invalid branches to prune
2. State space is too large
3. Dynamic programming solution exists (prefer DP)

## Interview Strategy

### Recognizing Backtracking Problems
1. "Find all possible..."
2. "Generate all valid..."
3. "Return all combinations that..."
4. Problems involving permutations, combinations, subsets
5. Constraint satisfaction puzzles

### Problem-Solving Framework
1. **Define state**: What variables track current progress?
2. **Define choices**: What options exist at each step?
3. **Define constraints**: When is a choice invalid?
4. **Define base case**: When have we found a solution?
5. **Implement backtrack**: Undo choices to explore alternatives

## Complexity Reference

| Problem | Time | Space | Key Insight |
|---------|------|-------|-------------|
| Permutations | O(n! * n) | O(n) | n! arrangements |
| Combinations | O(C(n,k) * k) | O(k) | Binomial coefficient |
| Subsets | O(2^n * n) | O(n) | Power set |
| N-Queens | O(n!) | O(n) | Pruning reduces branching |
| Sudoku | O(9^m) | O(1) | m = empty cells |
| Word Search | O(m*n*4^L) | O(L) | L = word length |

## Related Categories

- [Recursion](../01-fundamentals/04-recursion-basics.md) - Foundation for backtracking
- [Dynamic Programming](../13-dynamic-programming/README.md) - Often alternative approach
- [Trees](../08-trees/README.md) - State space tree visualization
- [Graphs](../10-graphs/README.md) - DFS is backtracking on graphs
