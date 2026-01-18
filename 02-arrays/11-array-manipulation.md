# Array Manipulation

## Overview

Array manipulation covers in-place operations that rearrange, modify, or transform arrays without using extra space proportional to input size. These techniques are fundamental for interview problems where space complexity matters and demonstrate mastery of array indexing and element movement.

In-place manipulation is important because it shows you understand memory constraints and can optimize beyond the naive "create new array" approach. Many classic problems—remove duplicates, rearrange by parity, segregate elements—require O(1) extra space solutions.

The key techniques include swapping elements, using array positions as implicit data, overwriting from specific positions, and the "read-write pointer" pattern. These skills transfer across many problem types.

## Time and Space Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Swap elements | O(1) | O(1) |
| Remove elements in-place | O(n) | O(1) |
| Rearrange with two pointers | O(n) | O(1) |
| Cycle sort for range [1,n] | O(n) | O(1) |
| Using array as hash map | O(n) | O(1) |

**Analysis:**
- In-place means O(1) extra space (not counting input)
- Most manipulations still require O(n) time to process all elements

## Key Concepts

### Swapping Elements

```python
def swap(arr: list, i: int, j: int) -> None:
    """Basic swap operation."""
    arr[i], arr[j] = arr[j], arr[i]

def reverse_in_place(arr: list, start: int, end: int) -> None:
    """Reverse arr[start:end+1] using swaps."""
    while start < end:
        arr[start], arr[end] = arr[end], arr[start]
        start += 1
        end -= 1
```

### Read-Write Pointer Pattern

Use one pointer to read elements, another to write valid ones:

```python
def remove_element(nums: list, val: int) -> int:
    """
    Remove all occurrences of val in-place.
    Return new length.

    Write pointer 'w' tracks where to write next valid element.
    Read pointer 'r' scans all elements.
    """
    w = 0  # Write position

    for r in range(len(nums)):  # Read position
        if nums[r] != val:
            nums[w] = nums[r]
            w += 1

    return w
```

### Using Array as Hash Map

For arrays with values in range [1, n], use indices to store information:

```python
def find_duplicate(nums: list) -> int:
    """
    Find duplicate in array where values are in [1, n].

    Use negative marking: nums[abs(num)-1] marks that num was seen.
    """
    for num in nums:
        idx = abs(num) - 1
        if nums[idx] < 0:
            return abs(num)  # Already seen
        nums[idx] = -nums[idx]  # Mark as seen

    return -1  # No duplicate
```

## Implementation

```python
def remove_duplicates(nums: list) -> int:
    """
    Remove duplicates from sorted array in-place.

    Args:
        nums: Sorted list with possible duplicates

    Returns:
        Length of array after removing duplicates

    Example:
        >>> nums = [1, 1, 2, 2, 3]
        >>> remove_duplicates(nums)
        3  # nums[:3] = [1, 2, 3]
    """
    if not nums:
        return 0

    write = 0  # Position of last unique element

    for read in range(1, len(nums)):
        if nums[read] != nums[write]:
            write += 1
            nums[write] = nums[read]

    return write + 1


def move_zeros(nums: list) -> None:
    """
    Move all zeros to end, maintaining relative order of non-zeros.

    In-place with O(1) extra space.
    """
    write = 0

    # Move non-zeros to front
    for read in range(len(nums)):
        if nums[read] != 0:
            nums[write] = nums[read]
            write += 1

    # Fill remaining with zeros
    while write < len(nums):
        nums[write] = 0
        write += 1


def rearrange_alternating(nums: list) -> None:
    """
    Rearrange so that nums[0] < nums[1] > nums[2] < nums[3] > ...

    Simple approach: swap neighbors that violate the pattern.
    """
    for i in range(len(nums) - 1):
        if i % 2 == 0:  # Should be: nums[i] < nums[i+1]
            if nums[i] > nums[i + 1]:
                nums[i], nums[i + 1] = nums[i + 1], nums[i]
        else:  # Should be: nums[i] > nums[i+1]
            if nums[i] < nums[i + 1]:
                nums[i], nums[i + 1] = nums[i + 1], nums[i]
```

### Finding Missing/Duplicate Numbers

```python
def find_missing_number(nums: list) -> int:
    """
    Find missing number in array containing [0, n] except one.

    Uses XOR: a ^ a = 0, a ^ 0 = a
    """
    n = len(nums)
    result = n  # Start with n (in case n is missing)

    for i in range(n):
        result ^= i ^ nums[i]

    return result


def find_all_duplicates(nums: list) -> list:
    """
    Find all duplicates in array where values are in [1, n].

    Each integer appears once or twice.
    Uses negative marking.
    """
    result = []

    for num in nums:
        idx = abs(num) - 1
        if nums[idx] < 0:
            result.append(abs(num))
        else:
            nums[idx] = -nums[idx]

    return result


def find_disappeared_numbers(nums: list) -> list:
    """
    Find all numbers in [1, n] that don't appear in array.

    Uses negative marking, then find positive indices.
    """
    # Mark indices corresponding to present numbers
    for num in nums:
        idx = abs(num) - 1
        nums[idx] = -abs(nums[idx])

    # Indices that are still positive are missing numbers
    return [i + 1 for i in range(len(nums)) if nums[i] > 0]
```

### Cycle Sort for Range [1, n]

```python
def first_missing_positive(nums: list) -> int:
    """
    Find smallest missing positive integer.

    Uses cycle sort: place each number at its "correct" index.
    nums[i] should be i+1 (if possible).
    """
    n = len(nums)

    # Place each number in its correct position
    for i in range(n):
        while 1 <= nums[i] <= n and nums[nums[i] - 1] != nums[i]:
            # Swap nums[i] to its correct position
            correct_idx = nums[i] - 1
            nums[i], nums[correct_idx] = nums[correct_idx], nums[i]

    # Find first position where nums[i] != i+1
    for i in range(n):
        if nums[i] != i + 1:
            return i + 1

    return n + 1


def set_mismatch(nums: list) -> list:
    """
    Find [duplicate, missing] in array that should contain [1, n].

    Uses cycle sort approach.
    """
    n = len(nums)

    # Place each number in correct position
    for i in range(n):
        while nums[i] != nums[nums[i] - 1]:
            correct_idx = nums[i] - 1
            nums[i], nums[correct_idx] = nums[correct_idx], nums[i]

    # Find misplaced element
    for i in range(n):
        if nums[i] != i + 1:
            return [nums[i], i + 1]

    return []
```

### Partition Operations

```python
def sort_by_parity(nums: list) -> None:
    """
    Rearrange so even numbers come before odd.

    Two-pointer swap approach.
    """
    left, right = 0, len(nums) - 1

    while left < right:
        while left < right and nums[left] % 2 == 0:
            left += 1
        while left < right and nums[right] % 2 == 1:
            right -= 1

        if left < right:
            nums[left], nums[right] = nums[right], nums[left]
            left += 1
            right -= 1


def segregate_negatives(nums: list) -> None:
    """
    Move all negative numbers to the left.

    Maintains relative order within each group.
    """
    write = 0

    for read in range(len(nums)):
        if nums[read] < 0:
            # Shift elements to make room
            temp = nums[read]
            for j in range(read, write, -1):
                nums[j] = nums[j - 1]
            nums[write] = temp
            write += 1
```

## Common Patterns

### Pattern 1: Read-Write Pointers

**When to use:** Remove elements, compress array, filter in-place

**Approach:**
1. Read pointer scans all elements
2. Write pointer tracks where to place valid elements
3. Copy from read to write when condition met

**Example problems:** Remove Duplicates, Remove Element, Move Zeros

### Pattern 2: Negative Marking

**When to use:** Finding duplicates/missing in range [1, n]

**Approach:**
1. For each value v, mark nums[v-1] as negative
2. Already negative means v was seen before (duplicate)
3. Positive positions at end indicate missing values

**Example problems:** Find Duplicates, Find Disappeared Numbers

### Pattern 3: Cycle Sort

**When to use:** Place elements at their "correct" indices

**Approach:**
1. For value v in range [1, n], correct position is v-1
2. Swap elements until each is in correct position or impossible
3. Scan for violations to find answer

**Example problems:** First Missing Positive, Set Mismatch

## Interview Tips

### Questions to Ask the Interviewer

- "Should I solve this in-place?" (Confirms O(1) space needed)
- "Can I modify the input array?" (Usually yes for manipulation)
- "What's the range of values?" (Enables cycle sort / marking)
- "Is relative order important?" (Affects approach)

### Common Mistakes to Avoid

- **Modifying while iterating incorrectly:** Can skip elements
- **Off-by-one in index calculations:** nums[v] vs nums[v-1]
- **Forgetting to restore array:** Some problems need original state
- **Infinite loops in cycle sort:** Check termination condition

### Optimization Opportunities

- **Single pass:** Many problems can be solved in one iteration
- **XOR for missing/duplicate:** O(1) space, handles certain patterns
- **Combine operations:** Do multiple things in same pass

### What Interviewers Look For

- Understanding of in-place constraints
- Clean pointer management
- Correct handling of edge cases
- Ability to use array indices as implicit data

## Corner Cases

- **Empty array:** Nothing to manipulate
- **Single element:** Usually trivial case
- **All same elements:** May result in no change
- **All elements removed:** Return 0 or empty result
- **Values outside expected range:** Handle gracefully

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Remove Duplicates from Sorted Array | Easy | [LeetCode 26](https://leetcode.com/problems/remove-duplicates-from-sorted-array) | Read-write pointers |
| Move Zeroes | Easy | [LeetCode 283](https://leetcode.com/problems/move-zeroes) | Partition pattern |
| Remove Element | Easy | [LeetCode 27](https://leetcode.com/problems/remove-element) | Read-write pointers |
| Find All Numbers Disappeared | Easy | [LeetCode 448](https://leetcode.com/problems/find-all-numbers-disappeared-in-an-array) | Negative marking |
| Find the Duplicate Number | Medium | [LeetCode 287](https://leetcode.com/problems/find-the-duplicate-number) | Floyd's cycle detection |
| First Missing Positive | Hard | [LeetCode 41](https://leetcode.com/problems/first-missing-positive) | Cycle sort |
| Set Mismatch | Easy | [LeetCode 645](https://leetcode.com/problems/set-mismatch) | Cycle sort or marking |

### Recommended Practice Order

1. Start with Remove Duplicates - basic read-write pattern
2. Move to Move Zeroes - partition variant
3. Practice Find All Numbers Disappeared - negative marking
4. Challenge with First Missing Positive - cycle sort
5. Master Find the Duplicate Number - Floyd's algorithm

## Related Topics

- [Two Pointers](./03-two-pointers.md) - Foundation for manipulation
- [Dutch National Flag](./07-dutch-national-flag.md) - Three-way partition
- [Array Basics](./01-array-basics.md) - Fundamental operations
- [Sorting](../11-sorting/README.md) - Cycle sort and other algorithms
