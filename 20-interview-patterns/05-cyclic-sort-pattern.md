# Cyclic Sort Pattern

## Overview

The cyclic sort pattern efficiently places numbers in their correct positions when dealing with arrays containing numbers in a specific range (usually 1 to n or 0 to n). Instead of using comparison-based sorting, we place each number at its correct index directly.

The key insight is that if we have numbers 1 to n, the number i should be at index i-1 (for 1-indexed) or index i (for 0-indexed). By swapping each number to its correct position, we can sort in O(n) time with O(1) space.

This pattern excels at finding missing, duplicate, or corrupt numbers in arrays containing a contiguous range of integers. Interviewers love it because it tests in-place manipulation and reveals understanding of index-value relationships.

## Time and Space Complexity

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Cyclic sort | O(n) | O(1) | Each element moved at most once |
| Find missing | O(n) | O(1) | Sort then scan |
| Find duplicate | O(n) | O(1) | During sort process |

**Analysis:**
- Time is O(n) because each element is swapped at most once to its correct position
- Space is O(1) because we sort in-place using only swaps
- Each swap places at least one element in its final position

## Key Concepts

### Index-Value Relationship
For numbers in range [1, n], the number k belongs at index k-1. For range [0, n-1], number k belongs at index k. This direct mapping allows O(1) placement decisions.

### Swap Until Correct
At each position, swap the current element to its correct position until the current position contains its correct element (or an out-of-range element). Then move to the next position.

### Finding Anomalies
After cyclic sort, any position where the value doesn't match expected indicates an anomaly (missing number, duplicate, etc.).

## Implementation

```python
def cyclic_sort(nums: list[int]) -> list[int]:
    """
    Sort array containing numbers 1 to n using cyclic sort.

    Args:
        nums: Array of integers from 1 to n

    Returns:
        Sorted array (modified in-place)

    Example:
        >>> cyclic_sort([3, 1, 5, 4, 2])
        [1, 2, 3, 4, 5]
    """
    i = 0
    n = len(nums)

    while i < n:
        # Correct index for nums[i] (value k goes to index k-1)
        correct = nums[i] - 1

        if nums[i] != nums[correct]:
            # Swap to correct position
            nums[i], nums[correct] = nums[correct], nums[i]
        else:
            # Current position is correct, move forward
            i += 1

    return nums


def find_missing_number(nums: list[int]) -> int:
    """
    Find missing number in array containing 0 to n with one missing.

    Args:
        nums: Array of n numbers from 0 to n with one missing

    Returns:
        The missing number

    Example:
        >>> find_missing_number([3, 0, 1])
        2
    """
    i = 0
    n = len(nums)

    while i < n:
        # For range [0, n], number k goes to index k
        correct = nums[i]

        # Skip if out of range or already correct
        if correct < n and nums[i] != nums[correct]:
            nums[i], nums[correct] = nums[correct], nums[i]
        else:
            i += 1

    # Find position with wrong number
    for i in range(n):
        if nums[i] != i:
            return i

    return n  # All 0 to n-1 present, so n is missing
```

### Variations

```python
def find_all_missing(nums: list[int]) -> list[int]:
    """Find all missing numbers in range [1, n]."""
    i = 0
    n = len(nums)

    while i < n:
        correct = nums[i] - 1
        if 0 <= correct < n and nums[i] != nums[correct]:
            nums[i], nums[correct] = nums[correct], nums[i]
        else:
            i += 1

    # Collect positions with wrong numbers
    missing = []
    for i in range(n):
        if nums[i] != i + 1:
            missing.append(i + 1)

    return missing


def find_duplicate(nums: list[int]) -> int:
    """Find duplicate in array of n+1 integers in range [1, n]."""
    i = 0
    n = len(nums)

    while i < n:
        if nums[i] != i + 1:
            correct = nums[i] - 1
            if nums[i] != nums[correct]:
                nums[i], nums[correct] = nums[correct], nums[i]
            else:
                # Found duplicate - two positions want same spot
                return nums[i]
        else:
            i += 1

    return -1


def find_corrupt_pair(nums: list[int]) -> list[int]:
    """
    Find [duplicate, missing] in array with one duplicate and one missing.
    Array should contain 1 to n but one is duplicated and one is missing.
    """
    i = 0
    n = len(nums)

    while i < n:
        correct = nums[i] - 1
        if nums[i] != nums[correct]:
            nums[i], nums[correct] = nums[correct], nums[i]
        else:
            i += 1

    # Find the wrong position
    for i in range(n):
        if nums[i] != i + 1:
            return [nums[i], i + 1]  # [duplicate, missing]

    return []


def first_missing_positive(nums: list[int]) -> int:
    """
    Find smallest missing positive integer.
    Can contain any integers, not just 1 to n.
    """
    n = len(nums)
    i = 0

    while i < n:
        correct = nums[i] - 1
        # Only place if in valid range and not already correct
        if 0 < nums[i] <= n and nums[i] != nums[correct]:
            nums[i], nums[correct] = nums[correct], nums[i]
        else:
            i += 1

    # Find first position with wrong number
    for i in range(n):
        if nums[i] != i + 1:
            return i + 1

    return n + 1
```

## Common Patterns

### Pattern 1: Basic Cyclic Sort
**When to use:** Array contains all numbers 1 to n (or 0 to n-1), need to sort in-place

**Approach:**
1. For each position, calculate where current element should go
2. Swap until current position has correct element
3. Move to next position

**Example problems:** Sort integers 1 to n, reorder array

### Pattern 2: Find Missing Number(s)
**When to use:** Array of n elements from range 1 to n with some missing

**Approach:**
1. Cyclic sort, skipping out-of-range values
2. Scan array for positions where value != expected
3. Those expected values are missing

**Example problems:** Missing Number, Find All Duplicates

### Pattern 3: Find Duplicate(s)
**When to use:** Array with n+1 elements in range 1 to n (must have duplicate)

**Approach:**
1. During cyclic sort, detect when two positions want same value
2. Or after sort, scan for position with mismatched value

**Example problems:** Find Duplicate Number, Find All Duplicates

### Pattern 4: First Missing Positive
**When to use:** Arbitrary array, find smallest positive integer not present

**Approach:**
1. Ignore non-positive and > n values (answer must be in 1 to n+1)
2. Cyclic sort valid values
3. First position with wrong value gives answer

**Example problems:** First Missing Positive

## Interview Tips

### Questions to Ask the Interviewer
- What's the range of numbers? (1 to n? 0 to n-1?)
- Are there duplicates? How many?
- Can I modify the input array?
- Are all numbers guaranteed to be in range?

### Common Mistakes to Avoid
- Infinite loop: forgetting to increment i when current is out of range
- Off-by-one: confusing 0-indexed vs 1-indexed ranges
- Wrong swap condition: not checking if already in correct position
- Not handling duplicates: swapping back and forth forever

### Optimization Opportunities
- Cyclic sort achieves O(n) vs O(n log n) for comparison sort
- O(1) space vs O(n) for hashset approach
- Can combine finding and sorting in single pass

### What Interviewers Look For
- Recognition that numbers in range [1,n] suggests cyclic sort
- Correct handling of index-value mapping
- Understanding why it's O(n) despite nested loop appearance
- Proper handling of out-of-range values

## Corner Cases

- **Empty array:** Return early or return 1 for first missing positive
- **Single element:** Handle correctly (might be missing, might be correct)
- **All correct:** Loop completes without changes
- **All duplicates:** All same number
- **Negatives/zeros:** Skip during placement phase
- **Large gaps:** Answer is still in [1, n+1] for first missing positive

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Missing Number | Easy | [LeetCode 268](https://leetcode.com/problems/missing-number) | Range [0, n] |
| Find All Numbers Disappeared | Easy | [LeetCode 448](https://leetcode.com/problems/find-all-numbers-disappeared-in-an-array) | Multiple missing |
| Find the Duplicate Number | Medium | [LeetCode 287](https://leetcode.com/problems/find-the-duplicate-number) | Can also use fast-slow |
| Find All Duplicates | Medium | [LeetCode 442](https://leetcode.com/problems/find-all-duplicates-in-an-array) | Multiple duplicates |
| Set Mismatch | Easy | [LeetCode 645](https://leetcode.com/problems/set-mismatch) | One missing, one duplicate |
| First Missing Positive | Hard | [LeetCode 41](https://leetcode.com/problems/first-missing-positive) | Arbitrary input |
| Couples Holding Hands | Hard | [LeetCode 765](https://leetcode.com/problems/couples-holding-hands) | Variation with pairs |

### Recommended Practice Order
1. Start with Missing Number for basic understanding
2. Practice Find All Disappeared for multiple missing
3. Master Find the Duplicate for detection during sort
4. Challenge with First Missing Positive

## Related Topics

- [Arrays](../02-arrays/README.md) - Foundation for cyclic sort
- [Sorting](../11-sorting/README.md) - Comparison with other sorting methods
- [Fast Slow Pointers](./03-fast-slow-pointers.md) - Alternative for duplicate finding
- [Hashing](../04-hashing/README.md) - Alternative O(n) space approach
