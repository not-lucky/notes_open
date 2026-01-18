# Two Sum Patterns

## Overview

Two Sum is one of the most iconic interview problems, and its core technique—using a hash map to find complements in O(n) time—extends to many related problems. This pattern transforms O(n²) brute force approaches into efficient O(n) solutions.

The key insight is simple: instead of checking every pair (O(n²)), we store seen elements in a hash map and check if the complement exists (O(1) lookup). This "complement lookup" pattern appears in dozens of interview problems.

Understanding the various Two Sum variants and extensions is crucial because interviewers often modify the basic problem or ask follow-ups. Knowing how to adapt the pattern demonstrates deeper understanding.

## Time and Space Complexity

| Variant | Time | Space |
|---------|------|-------|
| Two Sum (indices) | O(n) | O(n) |
| Two Sum (sorted) | O(n) | O(1) |
| Two Sum II (sorted input) | O(n) | O(1) |
| Three Sum | O(n²) | O(1)* |
| Four Sum | O(n³) | O(1)* |
| Two Sum Count | O(n) | O(n) |

**Analysis:**
- Hash map approach trades O(n) space for O(n) time
- Sorted input enables O(1) space with two pointers
- *Three/Four Sum space excludes output storage
- Multiple calls: preprocess into frequency map

## Key Concepts

### Basic Two Sum with Hash Map

```python
def two_sum(nums: list, target: int) -> list:
    """
    Find indices of two numbers that sum to target.

    Core technique: For each number, check if (target - num) exists.
    Store number -> index mapping for O(1) complement lookup.
    """
    seen = {}  # num -> index

    for i, num in enumerate(nums):
        complement = target - num

        if complement in seen:
            return [seen[complement], i]

        seen[num] = i

    return []  # No solution found


# Example walkthrough for nums=[2,7,11,15], target=9:
# i=0: num=2, complement=7, seen={} -> not found, add {2:0}
# i=1: num=7, complement=2, seen={2:0} -> found! return [0,1]
```

### Why Hash Map Beats Brute Force

```python
# BRUTE FORCE - O(n²)
def two_sum_brute(nums: list, target: int) -> list:
    for i in range(len(nums)):
        for j in range(i + 1, len(nums)):  # Check all pairs
            if nums[i] + nums[j] == target:
                return [i, j]
    return []

# HASH MAP - O(n)
def two_sum_hash(nums: list, target: int) -> list:
    seen = {}
    for i, num in enumerate(nums):
        if target - num in seen:  # O(1) lookup
            return [seen[target - num], i]
        seen[num] = i
    return []

# Improvement: O(n²) -> O(n)
# Trade-off: O(1) space -> O(n) space
```

### Two Sum Variations

```python
def two_sum_sorted(nums: list, target: int) -> list:
    """
    Two Sum with SORTED input - use two pointers for O(1) space.
    """
    left, right = 0, len(nums) - 1

    while left < right:
        current_sum = nums[left] + nums[right]

        if current_sum == target:
            return [left + 1, right + 1]  # 1-indexed for LeetCode
        elif current_sum < target:
            left += 1  # Need larger sum
        else:
            right -= 1  # Need smaller sum

    return []


def two_sum_count(nums: list, target: int) -> int:
    """
    Count pairs that sum to target.
    """
    from collections import Counter
    count = Counter(nums)
    result = 0

    for num in count:
        complement = target - num

        if complement in count:
            if complement == num:
                # Pairs from same number: C(count, 2)
                result += count[num] * (count[num] - 1) // 2
            elif complement > num:
                # Avoid counting twice
                result += count[num] * count[complement]

    return result


def two_sum_all_pairs(nums: list, target: int) -> list:
    """
    Find ALL pairs of indices that sum to target.
    """
    from collections import defaultdict
    index_map = defaultdict(list)  # num -> list of indices
    result = []

    for i, num in enumerate(nums):
        complement = target - num
        if complement in index_map:
            for j in index_map[complement]:
                result.append([j, i])
        index_map[num].append(i)

    return result
```

## Implementation

```python
def two_sum_less_than(nums: list, target: int) -> int:
    """
    Count pairs with sum less than target.

    Use sorted array + two pointers.
    """
    nums.sort()
    count = 0
    left, right = 0, len(nums) - 1

    while left < right:
        if nums[left] + nums[right] < target:
            # All pairs (left, left+1), (left, left+2), ..., (left, right)
            count += right - left
            left += 1
        else:
            right -= 1

    return count


def two_sum_closest(nums: list, target: int) -> int:
    """
    Find sum of two numbers closest to target.
    """
    nums.sort()
    closest = float('inf')

    left, right = 0, len(nums) - 1

    while left < right:
        current_sum = nums[left] + nums[right]

        if abs(current_sum - target) < abs(closest - target):
            closest = current_sum

        if current_sum < target:
            left += 1
        elif current_sum > target:
            right -= 1
        else:
            return target  # Exact match

    return closest


def three_sum(nums: list) -> list:
    """
    Find all unique triplets that sum to zero.

    Fix one element, then use two pointers for remaining two.
    Time: O(n²), Space: O(1) excluding output
    """
    nums.sort()
    result = []
    n = len(nums)

    for i in range(n - 2):
        # Skip duplicates for first element
        if i > 0 and nums[i] == nums[i - 1]:
            continue

        # If smallest is positive, no solution
        if nums[i] > 0:
            break

        # Two pointers for remaining two elements
        left, right = i + 1, n - 1
        target = -nums[i]

        while left < right:
            current_sum = nums[left] + nums[right]

            if current_sum == target:
                result.append([nums[i], nums[left], nums[right]])

                # Skip duplicates
                while left < right and nums[left] == nums[left + 1]:
                    left += 1
                while left < right and nums[right] == nums[right - 1]:
                    right -= 1

                left += 1
                right -= 1

            elif current_sum < target:
                left += 1
            else:
                right -= 1

    return result


def four_sum(nums: list, target: int) -> list:
    """
    Find all unique quadruplets that sum to target.

    Fix two elements, then use two pointers for remaining two.
    Time: O(n³), Space: O(1) excluding output
    """
    nums.sort()
    result = []
    n = len(nums)

    for i in range(n - 3):
        # Skip duplicates
        if i > 0 and nums[i] == nums[i - 1]:
            continue

        # Early termination
        if nums[i] + nums[i+1] + nums[i+2] + nums[i+3] > target:
            break
        if nums[i] + nums[n-3] + nums[n-2] + nums[n-1] < target:
            continue

        for j in range(i + 1, n - 2):
            # Skip duplicates
            if j > i + 1 and nums[j] == nums[j - 1]:
                continue

            left, right = j + 1, n - 1
            remaining = target - nums[i] - nums[j]

            while left < right:
                current_sum = nums[left] + nums[right]

                if current_sum == remaining:
                    result.append([nums[i], nums[j], nums[left], nums[right]])

                    while left < right and nums[left] == nums[left + 1]:
                        left += 1
                    while left < right and nums[right] == nums[right - 1]:
                        right -= 1

                    left += 1
                    right -= 1

                elif current_sum < remaining:
                    left += 1
                else:
                    right -= 1

    return result
```

### Hash Map Based K-Sum

```python
def four_sum_hash(nums: list, target: int) -> list:
    """
    Four Sum using hash map for pair sums.

    Time: O(n²), but with deduplication overhead
    Space: O(n²) for pair sums
    """
    from collections import defaultdict
    n = len(nums)
    pair_sum = defaultdict(list)

    # Store all pair sums with indices
    for i in range(n):
        for j in range(i + 1, n):
            s = nums[i] + nums[j]
            pair_sum[s].append((i, j))

    result = set()

    for s, pairs in pair_sum.items():
        complement = target - s

        if complement in pair_sum:
            for (i1, j1) in pairs:
                for (i2, j2) in pair_sum[complement]:
                    # Ensure no index overlap
                    if len({i1, j1, i2, j2}) == 4:
                        quad = tuple(sorted([nums[i1], nums[j1], nums[i2], nums[j2]]))
                        result.add(quad)

    return [list(q) for q in result]


def two_sum_bst(nums: list, k: int) -> bool:
    """
    Two Sum in BST - use set while traversing.

    Given BST root, check if two nodes sum to k.
    """
    def dfs(node, seen):
        if not node:
            return False

        if k - node.val in seen:
            return True

        seen.add(node.val)

        return dfs(node.left, seen) or dfs(node.right, seen)

    return dfs(root, set())
```

## Common Patterns

### Pattern 1: Complement Lookup

**When to use:** Finding pairs with target sum, difference, product

**Approach:**
1. For each element, compute what we need (complement)
2. Check if complement exists in hash map
3. Add current element to hash map

```python
def pair_with_target_sum(nums: list, target: int) -> list:
    seen = {}
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i
    return []
```

### Pattern 2: Sorted Array + Two Pointers

**When to use:** Input is sorted OR we can sort without losing information

**Approach:**
1. Sort array (if needed)
2. Use two pointers from both ends
3. Adjust pointers based on sum comparison

```python
def two_sum_sorted(nums: list, target: int) -> bool:
    nums.sort()  # O(n log n)
    left, right = 0, len(nums) - 1

    while left < right:
        s = nums[left] + nums[right]
        if s == target:
            return True
        elif s < target:
            left += 1
        else:
            right -= 1
    return False
```

### Pattern 3: Fix One, Two Sum Rest

**When to use:** Three Sum, Four Sum

**Approach:**
1. Sort array for deduplication
2. Fix first element(s) with loop
3. Apply Two Sum to remaining elements

```python
def three_sum_pattern(nums: list, target: int) -> list:
    nums.sort()
    result = []

    for i in range(len(nums) - 2):
        if i > 0 and nums[i] == nums[i-1]:
            continue  # Skip duplicates

        # Two sum on remaining
        remaining = target - nums[i]
        # ... two pointer logic
```

## Interview Tips

### Questions to Ask the Interviewer

- "Is the input sorted?"
- "Can I modify the input array?"
- "Are there duplicate values?"
- "Should I return indices or values?"
- "Is there exactly one solution?"

### Common Mistakes to Avoid

- **Using same element twice:** Check indices, not just values
- **Missing duplicates in k-sum:** Sort and skip consecutive duplicates
- **Wrong indices after sorting:** Store original indices if needed
- **Off-by-one in two pointers:** Use < not <= for left < right

### Optimization Opportunities

- Use two pointers when array is sorted
- Early termination when smallest element > target (for positive arrays)
- Pre-sort for k-sum problems to enable deduplication
- Use frequency map for counting problems

### What Interviewers Look For

- O(n) solution using hash map
- Understanding of complement pattern
- Handling duplicates correctly
- Extension to Three Sum / Four Sum

## Corner Cases

- **Empty array:** Return empty result
- **Single element:** Can't form pair
- **Duplicate values:** Handle carefully for uniqueness requirements
- **Negative numbers:** Algorithm works the same
- **Target is double of element:** Ensure different indices (2*nums[i] == target)
- **No solution:** Return appropriate value (empty, -1, False)

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Two Sum | Easy | [LeetCode 1](https://leetcode.com/problems/two-sum) | Classic hash map |
| Two Sum II (Sorted) | Medium | [LeetCode 167](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted) | Two pointers |
| 3Sum | Medium | [LeetCode 15](https://leetcode.com/problems/3sum) | Fix one + two pointers |
| 4Sum | Medium | [LeetCode 18](https://leetcode.com/problems/4sum) | Fix two + two pointers |
| 3Sum Closest | Medium | [LeetCode 16](https://leetcode.com/problems/3sum-closest) | Track closest sum |
| Two Sum Less Than K | Easy | [LeetCode 1099](https://leetcode.com/problems/two-sum-less-than-k) | Variation with inequality |

### Recommended Practice Order

1. Start with Two Sum - master the hash map pattern
2. Move to Two Sum II - learn two pointer approach
3. Try 3Sum - combine fixed element with two pointers
4. Challenge yourself with 4Sum - generalize the pattern

## Related Topics

- [Hash Map Usage](./04-hash-map-usage.md) - Dict fundamentals
- [Hash-Based Problems](./08-hash-based-problems.md) - More hash applications
- [Two Pointers](../02-arrays/03-two-pointers.md) - Alternative approach
- [Sliding Window](../02-arrays/04-sliding-window.md) - Related technique
