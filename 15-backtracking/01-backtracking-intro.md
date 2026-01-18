# Backtracking Introduction

## Overview

Backtracking is a systematic algorithmic technique for finding solutions by exploring all potential candidates and abandoning those that fail to satisfy the problem's constraints. Think of it as a depth-first search through a decision tree—at each node, you make a choice, explore its consequences, and if you hit a dead end, you "backtrack" to try alternative choices.

The power of backtracking lies in its pruning capability. Unlike brute force, which exhaustively tries every possibility, backtracking eliminates entire branches of the search tree as soon as it detects they cannot lead to valid solutions. This early termination, called "pruning," can dramatically reduce the search space.

Backtracking is a cornerstone of technical interviews, appearing frequently at top tech companies. It tests your ability to think recursively, manage state, and optimize through pruning. Problems like N-Queens, Sudoku, and generating permutations/combinations are interview classics that every candidate should master.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Permutations | O(n!) | O(n!) | O(n!) | O(n) |
| Combinations | O(C(n,k)) | O(C(n,k)) | O(C(n,k)) | O(k) |
| Subsets | O(2^n) | O(2^n) | O(2^n) | O(n) |
| With Pruning | Variable | Reduced | Same | O(depth) |

**Analysis:**
- Worst case is often exponential or factorial due to the nature of generating all possibilities
- Pruning can dramatically reduce average case but doesn't change worst case
- Space complexity is typically O(depth) for the recursion stack, plus space for the current state

## Key Concepts

### State Space Tree

The state space tree represents all possible states of a problem. Each node is a partial solution, and edges represent choices. Leaves are either complete solutions or dead ends.

```
                    []
           /        |        \
         [1]       [2]       [3]      <- Choose first element
        /   \       |
     [1,2] [1,3]  [2,3]               <- Choose second element
       |     |      |
    [1,2,3] [1,3,2] [2,3,1]           <- Complete permutations
```

### The Backtracking Template

Every backtracking solution follows the same pattern:

```python
def backtrack(state, choices):
    if is_solution(state):
        record_solution(state)
        return

    for choice in choices:
        if is_valid(choice, state):  # Pruning
            make_choice(choice, state)
            backtrack(state, remaining_choices)
            undo_choice(choice, state)  # Backtrack
```

### Pruning Strategies

Pruning eliminates invalid branches early. Common strategies:
1. **Constraint checking**: Skip choices that violate constraints
2. **Bound checking**: Skip if current path can't improve best solution
3. **Symmetry breaking**: Avoid exploring symmetric states

## Implementation

```python
def backtrack_template(
    candidates: list,
    target,
    start: int = 0,
    path: list = None,
    result: list = None
) -> list:
    """
    General backtracking template for combinatorial problems.

    Args:
        candidates: Available choices
        target: Goal condition or remaining target
        start: Starting index to avoid duplicates
        path: Current partial solution
        result: Collection of all valid solutions

    Returns:
        List of all valid solutions

    Example:
        >>> backtrack_template([1, 2, 3], target=2, ...)
        [[1, 2], [2], [1, 1], ...]  # depending on problem
    """
    if path is None:
        path = []
    if result is None:
        result = []

    # Base case: found a solution
    if is_goal(target, path):
        result.append(path[:])  # Copy current path
        return result

    # Pruning: impossible to reach goal
    if should_prune(target, path):
        return result

    # Explore all choices from current position
    for i in range(start, len(candidates)):
        choice = candidates[i]

        # Make choice
        path.append(choice)

        # Recurse with updated state
        backtrack_template(
            candidates,
            update_target(target, choice),
            i + 1,  # or i for reuse
            path,
            result
        )

        # Undo choice (backtrack)
        path.pop()

    return result


def generate_subsets(nums: list[int]) -> list[list[int]]:
    """
    Generate all subsets of a list using backtracking.

    Args:
        nums: Input list of integers

    Returns:
        List of all possible subsets

    Example:
        >>> generate_subsets([1, 2, 3])
        [[], [1], [1, 2], [1, 2, 3], [1, 3], [2], [2, 3], [3]]
    """
    result = []

    def backtrack(start: int, path: list):
        # Every partial path is a valid subset
        result.append(path[:])

        for i in range(start, len(nums)):
            path.append(nums[i])
            backtrack(i + 1, path)
            path.pop()

    backtrack(0, [])
    return result
```

### Variations

```python
def backtrack_with_duplicates(nums: list[int]) -> list[list[int]]:
    """Handle input with duplicate elements."""
    result = []
    nums.sort()  # Sort to group duplicates

    def backtrack(start: int, path: list):
        result.append(path[:])

        for i in range(start, len(nums)):
            # Skip duplicates at the same level
            if i > start and nums[i] == nums[i - 1]:
                continue

            path.append(nums[i])
            backtrack(i + 1, path)
            path.pop()

    backtrack(0, [])
    return result
```

## Common Patterns

### Pattern 1: Generate All Combinations
**When to use:** Need to find all ways to select/arrange elements

**Approach:**
1. Choose next element (or skip it)
2. Recurse with remaining elements
3. Backtrack and try next option

**Example problems:** Subsets, Combinations, Permutations, Letter Combinations

### Pattern 2: Constraint Satisfaction
**When to use:** Must satisfy multiple constraints simultaneously

**Approach:**
1. Try placing an element
2. Check all constraints
3. If valid, continue; if not, try next option
4. Backtrack if all options exhausted

**Example problems:** N-Queens, Sudoku, Graph Coloring

### Pattern 3: Path Finding with Backtracking
**When to use:** Find all paths or check if path exists

**Approach:**
1. Mark current position as visited
2. Explore all directions
3. If goal reached, record path
4. Unmark current position (backtrack)

**Example problems:** Word Search, Maze Solving, Hamiltonian Path

### Pattern 4: Partition Problems
**When to use:** Divide input into groups with specific properties

**Approach:**
1. Try making a cut at each position
2. Validate the partition
3. Recursively partition the remainder
4. Backtrack and try different cuts

**Example problems:** Palindrome Partitioning, Split Array, Word Break

## Interview Tips

### Questions to Ask the Interviewer
- Can elements be reused? (combinations vs permutations)
- Are there duplicates in the input?
- Do we need all solutions or just one?
- Any constraints that could help with pruning?

### Common Mistakes to Avoid
- **Forgetting to backtrack**: Always undo your choice after recursion
- **Not copying the path**: When adding to result, use `path[:]` not `path`
- **Missing base case**: Always check if you've found a solution
- **Inefficient pruning**: Add constraint checks before recursing, not after

### Optimization Opportunities
- Add early termination when first solution is sufficient
- Use bit manipulation for subset problems
- Precompute validity checks (e.g., is_palindrome lookup table)
- Sort input to enable efficient duplicate skipping

### What Interviewers Look For
- **Template mastery**: Clean implementation of the backtracking pattern
- **State management**: Correctly tracking and undoing changes
- **Pruning insight**: Adding constraints to reduce search space
- **Edge case handling**: Empty input, single element, no valid solutions

## Corner Cases

- **Empty input:** Return empty result or [[]]
- **Single element:** Usually straightforward base case
- **All elements same:** Handle duplicates to avoid repeated solutions
- **No valid solution:** Return empty result
- **Large input:** May need memoization or DP instead

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Subsets | Medium | [LeetCode 78](https://leetcode.com/problems/subsets) | Foundation problem |
| Subsets II | Medium | [LeetCode 90](https://leetcode.com/problems/subsets-ii) | Handle duplicates |
| Permutations | Medium | [LeetCode 46](https://leetcode.com/problems/permutations) | Classic backtracking |
| Combination Sum | Medium | [LeetCode 39](https://leetcode.com/problems/combination-sum) | With element reuse |
| Letter Combinations | Medium | [LeetCode 17](https://leetcode.com/problems/letter-combinations-of-a-phone-number) | Different choices per level |

### Recommended Practice Order
1. Start with Subsets to understand the template
2. Move to Permutations to see a different pattern
3. Challenge yourself with Combination Sum for reuse logic

## Related Topics

- [Permutations](./02-permutations.md) - Generate all orderings
- [Combinations](./03-combinations.md) - Generate selections
- [Subsets](./04-subsets.md) - Power set generation
- [Recursion Basics](../01-fundamentals/04-recursion-basics.md) - Foundation for backtracking
- [DFS](../10-graphs/02-dfs.md) - Backtracking on graphs
