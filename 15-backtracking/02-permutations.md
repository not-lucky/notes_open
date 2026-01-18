# Permutations

## Overview

A permutation is an arrangement of elements where order matters. Given n distinct elements, there are n! (n factorial) possible permutations. For example, the permutations of [1, 2, 3] are: [1,2,3], [1,3,2], [2,1,3], [2,3,1], [3,1,2], [3,2,1]—six arrangements.

Generating all permutations is one of the most fundamental backtracking problems. It demonstrates the core concept of exploring a decision tree where at each level you choose which element to place next, and you backtrack when all elements are placed or options are exhausted.

Permutation problems are interview favorites because they test recursive thinking, state management, and the ability to handle variations like duplicates or constraints. Companies frequently ask about permutations in combination with other concepts like finding the next permutation or counting permutations with specific properties.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Generate All | O(n! × n) | O(n! × n) | O(n! × n) | O(n) |
| Next Permutation | O(n) | O(n) | O(n) | O(1) |
| Kth Permutation | O(n²) | O(n²) | O(n²) | O(n) |

**Analysis:**
- There are n! permutations, and copying each takes O(n), giving O(n! × n) total
- Recursion depth is n, so space is O(n) for the call stack
- We also need O(n) to track which elements are used

## Key Concepts

### Decision Tree Structure

For permutations, the decision tree has n levels, with decreasing choices at each level:
- Level 0: n choices for first position
- Level 1: n-1 choices for second position
- Level k: n-k choices
- Total leaves: n × (n-1) × ... × 1 = n!

```
                    []
        /           |           \
      [1]          [2]          [3]
     /   \        /   \        /   \
  [1,2] [1,3]  [2,1] [2,3]  [3,1] [3,2]
    |     |      |     |      |     |
[1,2,3][1,3,2][2,1,3][2,3,1][3,1,2][3,2,1]
```

### Tracking Used Elements

Two main approaches:
1. **Boolean array**: Mark elements as used/unused
2. **Swap-based**: Swap elements into position, swap back when backtracking

### Handling Duplicates

When input contains duplicates, we must avoid generating duplicate permutations. Key insight: at each level, don't use the same value twice.

## Implementation

```python
def permute(nums: list[int]) -> list[list[int]]:
    """
    Generate all permutations of distinct integers.

    Args:
        nums: List of distinct integers

    Returns:
        List of all permutations

    Example:
        >>> permute([1, 2, 3])
        [[1, 2, 3], [1, 3, 2], [2, 1, 3], [2, 3, 1], [3, 1, 2], [3, 2, 1]]
    """
    result = []
    n = len(nums)

    def backtrack(path: list, used: list[bool]):
        # Base case: permutation complete
        if len(path) == n:
            result.append(path[:])
            return

        for i in range(n):
            # Skip if already used
            if used[i]:
                continue

            # Choose
            path.append(nums[i])
            used[i] = True

            # Explore
            backtrack(path, used)

            # Unchoose (backtrack)
            path.pop()
            used[i] = False

    backtrack([], [False] * n)
    return result


def permute_swap(nums: list[int]) -> list[list[int]]:
    """
    Generate permutations using swap method (in-place).

    More space efficient as it doesn't need a 'used' array.

    Args:
        nums: List of distinct integers

    Returns:
        List of all permutations

    Example:
        >>> permute_swap([1, 2, 3])
        [[1, 2, 3], [1, 3, 2], [2, 1, 3], ...]
    """
    result = []
    n = len(nums)

    def backtrack(start: int):
        # Base case: all positions filled
        if start == n:
            result.append(nums[:])
            return

        for i in range(start, n):
            # Swap element i into position 'start'
            nums[start], nums[i] = nums[i], nums[start]

            # Recurse for remaining positions
            backtrack(start + 1)

            # Swap back (backtrack)
            nums[start], nums[i] = nums[i], nums[start]

    backtrack(0)
    return result
```

### Variations

```python
def permute_unique(nums: list[int]) -> list[list[int]]:
    """
    Generate permutations when input may contain duplicates.

    Args:
        nums: List of integers (may have duplicates)

    Returns:
        List of unique permutations

    Example:
        >>> permute_unique([1, 1, 2])
        [[1, 1, 2], [1, 2, 1], [2, 1, 1]]
    """
    result = []
    nums.sort()  # Sort to group duplicates
    n = len(nums)
    used = [False] * n

    def backtrack(path: list):
        if len(path) == n:
            result.append(path[:])
            return

        for i in range(n):
            # Skip if used
            if used[i]:
                continue

            # Skip duplicate at same tree level
            # nums[i] == nums[i-1] means duplicate value
            # not used[i-1] means we're at same level (not nested)
            if i > 0 and nums[i] == nums[i - 1] and not used[i - 1]:
                continue

            path.append(nums[i])
            used[i] = True
            backtrack(path)
            path.pop()
            used[i] = False

    backtrack([])
    return result


def next_permutation(nums: list[int]) -> None:
    """
    Modify nums to its next lexicographically larger permutation.
    If already largest, rearrange to smallest (sorted ascending).

    Args:
        nums: List of integers, modified in-place

    Example:
        >>> nums = [1, 2, 3]
        >>> next_permutation(nums)
        >>> nums
        [1, 3, 2]
    """
    n = len(nums)

    # Step 1: Find first decreasing element from right
    i = n - 2
    while i >= 0 and nums[i] >= nums[i + 1]:
        i -= 1

    if i >= 0:
        # Step 2: Find element just larger than nums[i]
        j = n - 1
        while nums[j] <= nums[i]:
            j -= 1
        # Step 3: Swap
        nums[i], nums[j] = nums[j], nums[i]

    # Step 4: Reverse suffix
    left, right = i + 1, n - 1
    while left < right:
        nums[left], nums[right] = nums[right], nums[left]
        left += 1
        right -= 1
```

## Common Patterns

### Pattern 1: Generate All Permutations
**When to use:** Need every possible ordering

**Approach:**
1. Use backtracking with used/unused tracking
2. At each position, try each unused element
3. Mark as used, recurse, then unmark

**Example problems:** Permutations, Permutations II, All Paths From Source to Target

### Pattern 2: Next/Previous Permutation
**When to use:** Find the adjacent permutation in lexicographic order

**Approach:**
1. Find rightmost ascending pair
2. Find element just larger than pivot
3. Swap and reverse suffix

**Example problems:** Next Permutation, Previous Permutation

### Pattern 3: Kth Permutation
**When to use:** Find specific permutation without generating all

**Approach:**
1. Calculate factorial numbers
2. Determine each digit by k / (n-1)!
3. Remove used digits

**Example problems:** Permutation Sequence, Kth Smallest in Lexicographic Order

### Pattern 4: Count Permutations with Constraints
**When to use:** Count valid permutations without enumeration

**Approach:**
1. Use dynamic programming
2. Track state (e.g., last element, positions filled)
3. Apply inclusion-exclusion if needed

**Example problems:** Count Vowels Permutation, Beautiful Arrangement

## Interview Tips

### Questions to Ask the Interviewer
- Are the elements distinct? (Affects duplicate handling)
- Do we need all permutations or just one specific one?
- Is there a memory constraint? (Swap method vs used array)
- Should the result be in any particular order?

### Common Mistakes to Avoid
- **Forgetting to copy path**: Using `result.append(path)` instead of `result.append(path[:])`
- **Wrong duplicate handling**: Condition must check both value equality AND used state
- **Not restoring state**: Forgetting to set `used[i] = False` after backtracking
- **Off-by-one in next permutation**: Edge cases when array is fully descending

### Optimization Opportunities
- Use swap method to reduce space to O(1) extra
- For next permutation, it's O(n) without generating all
- Pruning if looking for permutations with specific properties

### What Interviewers Look For
- **Clean recursive structure**: Clear choose/explore/unchoose pattern
- **Correct state management**: Properly tracking and restoring used elements
- **Duplicate handling**: Correct condition for skipping duplicates
- **Edge cases**: Empty array, single element, all duplicates

## Corner Cases

- **Empty input:** Return [[]] (one empty permutation)
- **Single element:** Return [[element]]
- **All duplicates:** Return one permutation
- **Already last permutation:** For next permutation, wrap to first

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Permutations | Medium | [LeetCode 46](https://leetcode.com/problems/permutations) | Classic backtracking |
| Permutations II | Medium | [LeetCode 47](https://leetcode.com/problems/permutations-ii) | Handle duplicates |
| Next Permutation | Medium | [LeetCode 31](https://leetcode.com/problems/next-permutation) | In-place algorithm |
| Permutation Sequence | Hard | [LeetCode 60](https://leetcode.com/problems/permutation-sequence) | Find kth without generating all |
| Beautiful Arrangement | Medium | [LeetCode 526](https://leetcode.com/problems/beautiful-arrangement) | Constrained counting |

### Recommended Practice Order
1. Start with Permutations to master the template
2. Move to Permutations II for duplicate handling
3. Challenge yourself with Permutation Sequence for optimization

## Related Topics

- [Backtracking Introduction](./01-backtracking-intro.md) - Core concepts and template
- [Combinations](./03-combinations.md) - Order doesn't matter
- [Subsets](./04-subsets.md) - Power set generation
- [Next Greater Element](../06-stacks/05-next-greater-element.md) - Related monotonic stack pattern
