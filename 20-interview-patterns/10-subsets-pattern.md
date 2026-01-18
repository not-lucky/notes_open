# Subsets Pattern

## Overview

The subsets pattern generates all possible subsets (power set), permutations, or combinations of a given set of elements. It uses either iteration or backtracking to systematically build all possibilities.

The key insight is that for each element, we have a choice: include it or exclude it. This binary decision tree leads to 2^n subsets. For permutations, we choose which element to place at each position, leading to n! arrangements.

Subsets and permutations are interview favorites because they test your understanding of recursion, combinatorics, and the ability to enumerate possibilities without duplicates.

## Time and Space Complexity

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| All subsets | O(n * 2^n) | O(n * 2^n) | 2^n subsets, each up to n elements |
| Permutations | O(n * n!) | O(n * n!) | n! permutations, each n elements |
| Combinations | O(k * C(n,k)) | O(k * C(n,k)) | C(n,k) combinations |
| With duplicates | Same | Same | Extra sorting/checking |

**Analysis:**
- Can't do better than O(2^n) or O(n!) - that's the output size
- Space includes result storage; recursion adds O(n) stack space
- The n multiplier comes from copying each solution

## Key Concepts

### Iterative BFS Approach
Start with empty set. For each element, add it to all existing subsets to create new subsets. Doubles the number of subsets at each step.

### Recursive Backtracking
For each element, make a choice (include/exclude or place at position), recurse, then undo the choice (backtrack). Explores the decision tree depth-first.

### Handling Duplicates
Sort first, then skip duplicate elements at the same recursion level. Only include duplicates if the previous duplicate was included.

## Implementation

```python
def subsets_iterative(nums: list[int]) -> list[list[int]]:
    """
    Generate all subsets using iterative BFS approach.

    Args:
        nums: List of distinct integers

    Returns:
        List of all subsets

    Example:
        >>> subsets_iterative([1, 2, 3])
        [[], [1], [2], [1, 2], [3], [1, 3], [2, 3], [1, 2, 3]]
    """
    result = [[]]

    for num in nums:
        # Add current number to all existing subsets
        result += [subset + [num] for subset in result]

    return result


def subsets_backtrack(nums: list[int]) -> list[list[int]]:
    """
    Generate all subsets using backtracking.

    Args:
        nums: List of distinct integers

    Returns:
        List of all subsets
    """
    result = []

    def backtrack(start: int, current: list[int]):
        # Every state is a valid subset
        result.append(current[:])

        for i in range(start, len(nums)):
            current.append(nums[i])
            backtrack(i + 1, current)
            current.pop()  # Backtrack

    backtrack(0, [])
    return result


def permutations(nums: list[int]) -> list[list[int]]:
    """
    Generate all permutations.

    Args:
        nums: List of distinct integers

    Returns:
        List of all permutations

    Example:
        >>> permutations([1, 2, 3])
        [[1, 2, 3], [1, 3, 2], [2, 1, 3], [2, 3, 1], [3, 1, 2], [3, 2, 1]]
    """
    result = []

    def backtrack(path: list[int], remaining: set[int]):
        if not remaining:
            result.append(path[:])
            return

        for num in list(remaining):
            path.append(num)
            remaining.remove(num)
            backtrack(path, remaining)
            remaining.add(num)  # Backtrack
            path.pop()

    backtrack([], set(nums))
    return result
```

### Variations

```python
def subsets_with_duplicates(nums: list[int]) -> list[list[int]]:
    """
    Generate subsets with duplicate elements in input.
    Sort first, skip duplicates at same level.
    """
    result = []
    nums.sort()  # Sort to handle duplicates

    def backtrack(start: int, current: list[int]):
        result.append(current[:])

        for i in range(start, len(nums)):
            # Skip duplicates at same level
            if i > start and nums[i] == nums[i - 1]:
                continue
            current.append(nums[i])
            backtrack(i + 1, current)
            current.pop()

    backtrack(0, [])
    return result


def permutations_with_duplicates(nums: list[int]) -> list[list[int]]:
    """Generate permutations with duplicate elements."""
    result = []
    nums.sort()
    used = [False] * len(nums)

    def backtrack(path: list[int]):
        if len(path) == len(nums):
            result.append(path[:])
            return

        for i in range(len(nums)):
            # Skip used or duplicate at same level
            if used[i]:
                continue
            if i > 0 and nums[i] == nums[i - 1] and not used[i - 1]:
                continue

            used[i] = True
            path.append(nums[i])
            backtrack(path)
            path.pop()
            used[i] = False

    backtrack([])
    return result


def combinations(n: int, k: int) -> list[list[int]]:
    """
    Generate all combinations of k numbers from 1 to n.
    """
    result = []

    def backtrack(start: int, current: list[int]):
        if len(current) == k:
            result.append(current[:])
            return

        # Optimization: need at least k - len(current) more elements
        for i in range(start, n - (k - len(current)) + 2):
            current.append(i)
            backtrack(i + 1, current)
            current.pop()

    backtrack(1, [])
    return result


def combination_sum(candidates: list[int], target: int) -> list[list[int]]:
    """
    Find all combinations that sum to target (elements can repeat).
    """
    result = []
    candidates.sort()

    def backtrack(start: int, current: list[int], remaining: int):
        if remaining == 0:
            result.append(current[:])
            return

        for i in range(start, len(candidates)):
            if candidates[i] > remaining:
                break  # Pruning: sorted, so no point continuing

            current.append(candidates[i])
            # Same i because we can reuse elements
            backtrack(i, current, remaining - candidates[i])
            current.pop()

    backtrack(0, [], target)
    return result


def generate_parentheses(n: int) -> list[str]:
    """
    Generate all valid combinations of n pairs of parentheses.
    """
    result = []

    def backtrack(current: list[str], open_count: int, close_count: int):
        if len(current) == 2 * n:
            result.append(''.join(current))
            return

        if open_count < n:
            current.append('(')
            backtrack(current, open_count + 1, close_count)
            current.pop()

        if close_count < open_count:
            current.append(')')
            backtrack(current, open_count, close_count + 1)
            current.pop()

    backtrack([], 0, 0)
    return result
```

## Common Patterns

### Pattern 1: All Subsets
**When to use:** Generate power set (all possible subsets)

**Approach:**
1. Start with empty set in result
2. For each element, add it to all existing subsets
3. Or use backtracking with include/exclude choices

**Example problems:** Subsets, Subsets II (with duplicates)

### Pattern 2: All Permutations
**When to use:** Generate all orderings of elements

**Approach:**
1. Track used elements
2. At each position, try each unused element
3. Recurse, then backtrack (mark unused)

**Example problems:** Permutations, Permutations II, Letter Case Permutation

### Pattern 3: Combinations of Size K
**When to use:** Choose k elements from n

**Approach:**
1. Track current position and count
2. Only move forward (avoid duplicates)
3. Prune if not enough elements remain

**Example problems:** Combinations, Combination Sum, K-Sum

### Pattern 4: Constrained Generation
**When to use:** Generate sequences with validity constraints

**Approach:**
1. Track state that determines validity
2. Only add elements that maintain validity
3. Check constraint at each step, not just at end

**Example problems:** Generate Parentheses, Letter Combinations of Phone

## Interview Tips

### Questions to Ask the Interviewer
- Are there duplicates in the input?
- Should output be sorted in any particular order?
- Can elements be reused?
- Any size constraints on subsets/combinations?

### Common Mistakes to Avoid
- Forgetting to copy current list when adding to result
- Not handling duplicates properly (need sorting)
- Off-by-one in combination pruning
- Modifying collection while iterating

### Optimization Opportunities
- Prune early when constraint cannot be satisfied
- For combinations, limit loop range based on remaining needs
- Use bit manipulation for simpler subset generation
- Sort early for duplicate handling

### What Interviewers Look For
- Clean backtracking structure
- Proper handling of duplicates
- Understanding of why exponential time is unavoidable
- Ability to adapt pattern to constraints

## Corner Cases

- **Empty input:** Return [[]] for subsets, [] for permutations
- **Single element:** One subset (plus empty), one permutation
- **All duplicates:** Many fewer unique results
- **Large n:** Will be slow - 2^n or n! is huge
- **K > n for combinations:** Return empty result
- **Target = 0 for combination sum:** Empty combination works

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Subsets | Medium | [LeetCode 78](https://leetcode.com/problems/subsets) | Basic power set |
| Subsets II | Medium | [LeetCode 90](https://leetcode.com/problems/subsets-ii) | With duplicates |
| Permutations | Medium | [LeetCode 46](https://leetcode.com/problems/permutations) | Basic permutations |
| Permutations II | Medium | [LeetCode 47](https://leetcode.com/problems/permutations-ii) | With duplicates |
| Combinations | Medium | [LeetCode 77](https://leetcode.com/problems/combinations) | Choose k from n |
| Combination Sum | Medium | [LeetCode 39](https://leetcode.com/problems/combination-sum) | Elements can repeat |
| Generate Parentheses | Medium | [LeetCode 22](https://leetcode.com/problems/generate-parentheses) | Constrained generation |
| Letter Combinations of Phone | Medium | [LeetCode 17](https://leetcode.com/problems/letter-combinations-of-a-phone-number) | Cartesian product |

### Recommended Practice Order
1. Start with Subsets for iterative and backtracking approaches
2. Practice Permutations to understand ordering
3. Master Subsets II for duplicate handling
4. Challenge with Combination Sum for constraints

## Related Topics

- [Backtracking](../15-backtracking/README.md) - General backtracking problems
- [DFS Pattern](./08-dfs-pattern.md) - Tree of choices exploration
- [Bit Manipulation](../16-bit-manipulation/README.md) - Bit-based subset generation
- [Recursion](../01-fundamentals/04-recursion-basics.md) - Foundation for backtracking
