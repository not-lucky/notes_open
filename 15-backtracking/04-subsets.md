# Subsets

## Overview

The subset problem asks to generate all possible subsets (the power set) of a given set. For a set with n elements, there are 2^n subsets, ranging from the empty set to the full set. For example, the subsets of [1, 2, 3] are: [], [1], [2], [3], [1,2], [1,3], [2,3], [1,2,3].

Generating subsets is foundational to understanding backtracking because every recursive path through the decision tree represents a valid subset. Unlike combinations (fixed size) or permutations (all elements), subsets capture all possible selections regardless of size.

Subset generation appears in many interview contexts—directly as "generate all subsets" or indirectly in problems involving partition, selection, or enumeration. It's also the basis for understanding bit manipulation approaches to combinatorial problems.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Generate All | O(n × 2^n) | O(n × 2^n) | O(n × 2^n) | O(n) |
| Bit Manipulation | O(n × 2^n) | O(n × 2^n) | O(n × 2^n) | O(n) |
| With Duplicates | O(n × 2^n) | O(n × 2^n) | O(n × 2^n) | O(n) |

**Analysis:**
- There are 2^n subsets (each element is either included or excluded)
- Copying each subset takes O(n) on average, giving O(n × 2^n) total
- Recursion depth is n, so stack space is O(n)
- With duplicates, actual count may be less than 2^n but worst case is same

## Key Concepts

### Binary Representation Insight

Each subset corresponds to an n-bit binary number. Bit i indicates whether element i is included:
```
[1, 2, 3] subsets:
000 → []
001 → [3]
010 → [2]
011 → [2, 3]
100 → [1]
101 → [1, 3]
110 → [1, 2]
111 → [1, 2, 3]
```

### Include/Exclude Decision Tree

The backtracking tree for subsets has a binary branching at each level:
```
                    []
          /                   \
        [1]                   []
       /    \               /    \
    [1,2]   [1]           [2]    []
    /  \    /  \          / \    / \
[1,2,3][1,2][1,3][1]  [2,3][2][3] []
```

### Subsets vs Combinations

| Aspect | Subsets | Combinations |
|--------|---------|--------------|
| Size constraint | Any size (0 to n) | Fixed size k |
| Count | 2^n | C(n, k) |
| Relationship | Union of all C(n,0) + C(n,1) + ... + C(n,n) | Single term |

## Implementation

```python
def subsets(nums: list[int]) -> list[list[int]]:
    """
    Generate all subsets of a list using backtracking.

    Args:
        nums: List of distinct integers

    Returns:
        List of all possible subsets

    Example:
        >>> subsets([1, 2, 3])
        [[], [1], [1, 2], [1, 2, 3], [1, 3], [2], [2, 3], [3]]
    """
    result = []

    def backtrack(start: int, path: list):
        # Every path is a valid subset
        result.append(path[:])

        for i in range(start, len(nums)):
            path.append(nums[i])
            backtrack(i + 1, path)
            path.pop()

    backtrack(0, [])
    return result


def subsets_iterative(nums: list[int]) -> list[list[int]]:
    """
    Generate subsets iteratively by building up.

    For each element, add it to all existing subsets.

    Args:
        nums: List of distinct integers

    Returns:
        List of all possible subsets

    Example:
        >>> subsets_iterative([1, 2, 3])
        [[], [1], [2], [1, 2], [3], [1, 3], [2, 3], [1, 2, 3]]
    """
    result = [[]]

    for num in nums:
        # For each existing subset, create a new one with num added
        result += [subset + [num] for subset in result]

    return result


def subsets_bitmask(nums: list[int]) -> list[list[int]]:
    """
    Generate subsets using bit manipulation.

    Each integer from 0 to 2^n - 1 represents a subset.

    Args:
        nums: List of distinct integers

    Returns:
        List of all possible subsets

    Example:
        >>> subsets_bitmask([1, 2, 3])
        [[], [1], [2], [1, 2], [3], [1, 3], [2, 3], [1, 2, 3]]
    """
    n = len(nums)
    result = []

    for mask in range(1 << n):  # 0 to 2^n - 1
        subset = []
        for i in range(n):
            if mask & (1 << i):  # Check if bit i is set
                subset.append(nums[i])
        result.append(subset)

    return result
```

### Variations

```python
def subsets_with_dup(nums: list[int]) -> list[list[int]]:
    """
    Generate unique subsets when input may contain duplicates.

    Args:
        nums: List of integers (may have duplicates)

    Returns:
        List of unique subsets

    Example:
        >>> subsets_with_dup([1, 2, 2])
        [[], [1], [1, 2], [1, 2, 2], [2], [2, 2]]
    """
    result = []
    nums.sort()  # Sort to group duplicates

    def backtrack(start: int, path: list):
        result.append(path[:])

        for i in range(start, len(nums)):
            # Skip duplicates at same tree level
            if i > start and nums[i] == nums[i - 1]:
                continue

            path.append(nums[i])
            backtrack(i + 1, path)
            path.pop()

    backtrack(0, [])
    return result


def subsets_of_size_k(nums: list[int], k: int) -> list[list[int]]:
    """
    Generate all subsets of exactly size k.

    Equivalent to generating combinations C(n, k).

    Args:
        nums: List of distinct integers
        k: Required subset size

    Returns:
        List of all k-sized subsets

    Example:
        >>> subsets_of_size_k([1, 2, 3, 4], 2)
        [[1, 2], [1, 3], [1, 4], [2, 3], [2, 4], [3, 4]]
    """
    result = []

    def backtrack(start: int, path: list):
        if len(path) == k:
            result.append(path[:])
            return

        # Prune: not enough elements left
        remaining = len(nums) - start
        needed = k - len(path)
        if remaining < needed:
            return

        for i in range(start, len(nums)):
            path.append(nums[i])
            backtrack(i + 1, path)
            path.pop()

    backtrack(0, [])
    return result


def subsets_sum_equals_k(nums: list[int], k: int) -> list[list[int]]:
    """
    Find all subsets whose sum equals k.

    Args:
        nums: List of positive integers
        k: Target sum

    Returns:
        List of subsets that sum to k

    Example:
        >>> subsets_sum_equals_k([1, 2, 3, 4], 5)
        [[1, 4], [2, 3]]
    """
    result = []
    nums.sort()

    def backtrack(start: int, path: list, current_sum: int):
        if current_sum == k:
            result.append(path[:])
            return

        if current_sum > k:
            return  # Prune

        for i in range(start, len(nums)):
            path.append(nums[i])
            backtrack(i + 1, path, current_sum + nums[i])
            path.pop()

    backtrack(0, [], 0)
    return result
```

## Common Patterns

### Pattern 1: Basic Subset Generation
**When to use:** Need all possible selections from a set

**Approach:**
1. Add current path to result at each node
2. Iterate through remaining elements
3. Include element, recurse, remove element

**Example problems:** Subsets, Power Set

### Pattern 2: Subsets with Duplicates
**When to use:** Input has duplicate elements

**Approach:**
1. Sort input first
2. Skip element if same as previous AND at same level
3. Standard backtracking otherwise

**Example problems:** Subsets II, Subsets with Duplicates

### Pattern 3: Subsets with Constraints
**When to use:** Only certain subsets are valid

**Approach:**
1. Add constraint check before adding to result
2. Prune when constraint cannot be satisfied
3. May combine with size or sum constraints

**Example problems:** Subset Sum, Partition Equal Subset Sum

### Pattern 4: Subset Counting
**When to use:** Count valid subsets without enumerating

**Approach:**
1. Use dynamic programming
2. State: (index, constraint_state)
3. Transition: include or exclude current element

**Example problems:** Number of Subsets with Sum K, Target Sum

## Interview Tips

### Questions to Ask the Interviewer
- Are there duplicate elements? (Affects algorithm choice)
- Do we need the actual subsets or just a count?
- Is there a constraint (size, sum) on valid subsets?
- What's the input size? (Determines if 2^n is feasible)

### Common Mistakes to Avoid
- **Modifying result in place**: Must copy path with `path[:]`
- **Wrong duplicate handling**: Check `i > start` not just `i > 0`
- **Missing empty subset**: Should be included in result
- **Infinite recursion**: Ensure start increases each level

### Optimization Opportunities
- Use bit manipulation for simpler code
- Use iterative approach to avoid stack overhead
- For counting, use DP instead of enumeration
- Prune early when constraints can't be met

### What Interviewers Look For
- **Understanding of 2^n nature**: Explain binary inclusion/exclusion
- **Clean code structure**: Clear backtracking pattern
- **Duplicate handling**: Correct sorting and skipping logic
- **Alternative approaches**: Know both recursive and iterative

## Corner Cases

- **Empty input:** Return [[]] (just empty subset)
- **Single element:** Return [[], [element]]
- **All duplicates:** [2, 2, 2] → [[], [2], [2,2], [2,2,2]]
- **Large n (n > 20):** May exceed time/space limits
- **Negative numbers:** Usually work the same, but watch for sum constraints

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Subsets | Medium | [LeetCode 78](https://leetcode.com/problems/subsets) | Foundation problem |
| Subsets II | Medium | [LeetCode 90](https://leetcode.com/problems/subsets-ii) | Handle duplicates |
| Partition Equal Subset Sum | Medium | [LeetCode 416](https://leetcode.com/problems/partition-equal-subset-sum) | DP optimization |
| Target Sum | Medium | [LeetCode 494](https://leetcode.com/problems/target-sum) | Count with constraint |
| Matchsticks to Square | Medium | [LeetCode 473](https://leetcode.com/problems/matchsticks-to-square) | Subset partition |

### Recommended Practice Order
1. Start with Subsets to master the template
2. Move to Subsets II for duplicate handling
3. Challenge yourself with Partition Equal Subset Sum

## Related Topics

- [Backtracking Introduction](./01-backtracking-intro.md) - Core template
- [Combinations](./03-combinations.md) - Fixed-size subsets
- [Permutations](./02-permutations.md) - Order matters
- [Bit Manipulation](../16-bit-manipulation/README.md) - Alternative approach
- [Dynamic Programming](../13-dynamic-programming/README.md) - Subset sum optimization
