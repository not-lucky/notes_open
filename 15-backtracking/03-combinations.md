# Combinations

## Overview

A combination is a selection of elements where order doesn't matter. Given n elements, the number of ways to choose k of them is C(n, k) = n! / (k! × (n-k)!), also written as "n choose k". Unlike permutations, [1, 2, 3] and [3, 2, 1] are considered the same combination.

Generating combinations is a foundational backtracking problem that teaches how to avoid duplicate selections by always moving forward through the candidate list. This "start index" technique is reused in many interview problems including subset generation and combination sum.

Combination problems appear frequently in interviews because they test understanding of combinatorics, recursive state management, and the ability to recognize when order matters. They form the basis for more complex problems like combination sum and subset partition.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Generate C(n,k) | O(C(n,k) × k) | O(C(n,k) × k) | O(C(n,k) × k) | O(k) |
| Iterate combinations | O(C(n,k)) | O(C(n,k)) | O(C(n,k)) | O(k) |

**Analysis:**
- There are C(n,k) combinations, each of size k
- Copying each combination takes O(k), so total is O(C(n,k) × k)
- Recursion depth is k, so stack space is O(k)
- When k = n/2, C(n,k) is maximized at roughly 2^n / √n

## Key Concepts

### Start Index Technique

The key to generating combinations without duplicates is to only consider elements at or after a "start" index. This ensures we never pick [1,3] and then separately pick [3,1].

```
For n=4, k=2: candidates [1,2,3,4]

Level 0 (pick first): start=0
  Choose 1, then start=1 for level 1
  Choose 2, then start=2 for level 1
  Choose 3, then start=3 for level 1
  Choose 4, then start=4 for level 1

This generates: [1,2], [1,3], [1,4], [2,3], [2,4], [3,4]
```

### Combinations vs Permutations

| Aspect | Combinations | Permutations |
|--------|--------------|--------------|
| Order matters | No | Yes |
| [1,2] and [2,1] | Same | Different |
| Count formula | C(n,k) = n!/(k!(n-k)!) | P(n,k) = n!/(n-k)! |
| C(4,2) vs P(4,2) | 6 | 12 |

### Pascal's Triangle Relationship

C(n,k) = C(n-1,k-1) + C(n-1,k)

This reflects the backtracking choice: either include element n (then choose k-1 from n-1) or exclude it (choose k from n-1).

## Implementation

```python
def combine(n: int, k: int) -> list[list[int]]:
    """
    Generate all combinations of k numbers from 1 to n.

    Args:
        n: Upper bound of range [1, n]
        k: Size of each combination

    Returns:
        List of all k-size combinations

    Example:
        >>> combine(4, 2)
        [[1, 2], [1, 3], [1, 4], [2, 3], [2, 4], [3, 4]]
    """
    result = []

    def backtrack(start: int, path: list):
        # Base case: combination complete
        if len(path) == k:
            result.append(path[:])
            return

        # Pruning: need (k - len(path)) more elements
        # Can't pick more than (n - start + 1) elements
        remaining_needed = k - len(path)
        remaining_available = n - start + 1

        if remaining_available < remaining_needed:
            return  # Prune: impossible to complete

        for i in range(start, n + 1):
            path.append(i)
            backtrack(i + 1, path)
            path.pop()

    backtrack(1, [])
    return result


def combine_from_list(nums: list[int], k: int) -> list[list[int]]:
    """
    Generate all combinations of k elements from a list.

    Args:
        nums: List of elements to choose from
        k: Size of each combination

    Returns:
        List of all k-size combinations

    Example:
        >>> combine_from_list([1, 2, 3, 4], 2)
        [[1, 2], [1, 3], [1, 4], [2, 3], [2, 4], [3, 4]]
    """
    result = []
    n = len(nums)

    def backtrack(start: int, path: list):
        if len(path) == k:
            result.append(path[:])
            return

        for i in range(start, n):
            path.append(nums[i])
            backtrack(i + 1, path)
            path.pop()

    backtrack(0, [])
    return result
```

### Variations

```python
def combination_sum(
    candidates: list[int],
    target: int
) -> list[list[int]]:
    """
    Find all combinations that sum to target.
    Each number can be used unlimited times.

    Args:
        candidates: Available numbers (positive, distinct)
        target: Target sum

    Returns:
        List of combinations that sum to target

    Example:
        >>> combination_sum([2, 3, 6, 7], 7)
        [[2, 2, 3], [7]]
    """
    result = []
    candidates.sort()  # Enable pruning

    def backtrack(start: int, remaining: int, path: list):
        if remaining == 0:
            result.append(path[:])
            return

        for i in range(start, len(candidates)):
            num = candidates[i]

            # Prune: remaining candidates are all larger
            if num > remaining:
                break

            path.append(num)
            # Use i (not i+1) to allow reuse of same element
            backtrack(i, remaining - num, path)
            path.pop()

    backtrack(0, target, [])
    return result


def combination_sum_unique(
    candidates: list[int],
    target: int
) -> list[list[int]]:
    """
    Find combinations summing to target. Each number used at most once.
    Candidates may contain duplicates.

    Args:
        candidates: Available numbers (may have duplicates)
        target: Target sum

    Returns:
        List of unique combinations

    Example:
        >>> combination_sum_unique([10, 1, 2, 7, 6, 1, 5], 8)
        [[1, 1, 6], [1, 2, 5], [1, 7], [2, 6]]
    """
    result = []
    candidates.sort()

    def backtrack(start: int, remaining: int, path: list):
        if remaining == 0:
            result.append(path[:])
            return

        for i in range(start, len(candidates)):
            num = candidates[i]

            # Prune: too large
            if num > remaining:
                break

            # Skip duplicates at same level
            if i > start and candidates[i] == candidates[i - 1]:
                continue

            path.append(num)
            backtrack(i + 1, remaining - num, path)
            path.pop()

    backtrack(0, target, [])
    return result
```

## Common Patterns

### Pattern 1: Fixed-Size Combinations
**When to use:** Choose exactly k elements from n

**Approach:**
1. Backtrack with start index
2. Base case when path length equals k
3. Prune when not enough elements remain

**Example problems:** Combinations, Letter Combinations of Phone Number

### Pattern 2: Combination Sum (Unlimited Reuse)
**When to use:** Find combinations summing to target, elements reusable

**Approach:**
1. Backtrack with same start index (allows reuse)
2. Base case when remaining = 0
3. Prune when candidate exceeds remaining

**Example problems:** Combination Sum, Coin Change (count combinations)

### Pattern 3: Combination Sum (Each Once, With Duplicates)
**When to use:** Find combinations summing to target, input has duplicates

**Approach:**
1. Sort input to group duplicates
2. Skip duplicates at same tree level
3. Use i+1 for start (no reuse)

**Example problems:** Combination Sum II, Subset Sum

### Pattern 4: Combinations with Constraints
**When to use:** Additional rules on valid combinations

**Approach:**
1. Add constraint check before/after adding element
2. Prune branches that violate constraints
3. May need dynamic state tracking

**Example problems:** Factor Combinations, Shopping Offers

## Interview Tips

### Questions to Ask the Interviewer
- Can elements be reused? (start=i vs start=i+1)
- Are there duplicate elements in input?
- Is there a specific order for the output?
- What if k > n or no valid combinations exist?

### Common Mistakes to Avoid
- **Wrong start index**: Using i instead of i+1 leads to duplicates or reuse issues
- **Forgetting to sort before duplicate handling**: Must sort first
- **Off-by-one in range**: range(start, n) not range(start, n+1) for 0-indexed
- **Not pruning when possible**: Missing early termination opportunities

### Optimization Opportunities
- Add pruning when remaining elements can't reach target
- Sort and break early when candidates exceed remaining
- Use iterative approach to avoid recursion overhead
- Memoization if counting combinations (not enumerating)

### What Interviewers Look For
- **Understanding of start index**: Explain why it prevents duplicates
- **Correct duplicate handling**: Different for input duplicates vs reuse
- **Pruning awareness**: Can identify when to cut branches
- **Edge case handling**: k=0, k>n, empty result

## Corner Cases

- **k = 0:** Return [[]] (one empty combination)
- **k > n:** Return [] (no valid combinations)
- **n = 0:** Return [] unless k = 0
- **Target = 0 in sum problems:** Often return [[]] or handle specially
- **All elements larger than target:** Return []

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Combinations | Medium | [LeetCode 77](https://leetcode.com/problems/combinations) | Foundation problem |
| Combination Sum | Medium | [LeetCode 39](https://leetcode.com/problems/combination-sum) | Unlimited reuse |
| Combination Sum II | Medium | [LeetCode 40](https://leetcode.com/problems/combination-sum-ii) | With duplicates |
| Combination Sum III | Medium | [LeetCode 216](https://leetcode.com/problems/combination-sum-iii) | Fixed k, sum to n |
| Factor Combinations | Medium | [LeetCode 254](https://leetcode.com/problems/factor-combinations) | Factor decomposition |

### Recommended Practice Order
1. Start with Combinations to understand start index
2. Move to Combination Sum for target-based backtracking
3. Challenge yourself with Combination Sum II for duplicate handling

## Related Topics

- [Backtracking Introduction](./01-backtracking-intro.md) - Core template
- [Permutations](./02-permutations.md) - Order matters variant
- [Subsets](./04-subsets.md) - All possible sizes
- [Dynamic Programming](../13-dynamic-programming/README.md) - Counting combinations
