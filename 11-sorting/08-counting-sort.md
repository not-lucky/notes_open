# Counting Sort

## Overview

Counting sort is a non-comparison-based sorting algorithm that sorts integers by counting the occurrences of each unique value. Instead of comparing elements to determine order, it uses the values themselves as indices into a count array. This allows counting sort to achieve O(n + k) time complexity, where k is the range of input values.

Counting sort breaks the O(n log n) lower bound of comparison-based sorting because it doesn't rely on comparisons. However, it only works for integers (or values that can be mapped to integers) and requires O(k) extra space for the count array. When k is O(n) or smaller, counting sort is extremely efficient.

This algorithm is frequently used as a subroutine in radix sort and is practical when sorting integers with a limited range, such as ages (0-150), grades (0-100), or ASCII characters (0-127).

## Time and Space Complexity

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Counting Sort | O(n + k) | O(n + k) | k = range of values |
| Count Phase | O(n) | O(k) | Build count array |
| Output Phase | O(n + k) | O(n) | Generate sorted output |

**Analysis:**
- Time is O(n + k): O(n) to count, O(k) to iterate counts, O(n) to build output
- Space is O(n + k): O(k) for count array, O(n) for output array
- When k = O(n), total is O(n) time and space
- When k >> n, counting sort becomes inefficient

## Key Concepts

### How Counting Sort Works

```
Input: [4, 2, 2, 8, 3, 3, 1]
Range: 1 to 8 (k = 8)

Step 1: Count occurrences
Index:  0  1  2  3  4  5  6  7  8
Count: [0, 1, 2, 2, 1, 0, 0, 0, 1]
        ^  ^  ^  ^  ^           ^
        0  1  2  2  1           1

Step 2: Cumulative sum (for stable version)
Index:  0  1  2  3  4  5  6  7  8
Cum:   [0, 1, 3, 5, 6, 6, 6, 6, 7]
           ^  ^  ^  ^
           1 goes at 0
           2s go at 1,2
           3s go at 3,4
           4 goes at 5

Step 3: Build output (traverse input in reverse for stability)
Input backwards: [1, 3, 3, 8, 2, 2, 4]
Output: [1, 2, 2, 3, 3, 4, 8]
```

### Stable vs Unstable Version

**Stable version:** Uses cumulative count and traverses input in reverse:

```python
def counting_sort_stable(arr, max_val):
    count = [0] * (max_val + 1)

    for num in arr:
        count[num] += 1

    # Cumulative sum
    for i in range(1, len(count)):
        count[i] += count[i-1]

    output = [0] * len(arr)
    # Traverse in reverse for stability
    for i in range(len(arr) - 1, -1, -1):
        num = arr[i]
        output[count[num] - 1] = num
        count[num] -= 1

    return output
```

**Simple version:** Not stable, but simpler:

```python
def counting_sort_simple(arr, max_val):
    count = [0] * (max_val + 1)
    for num in arr:
        count[num] += 1

    result = []
    for i, c in enumerate(count):
        result.extend([i] * c)
    return result
```

### When to Use Counting Sort

| Condition | Use Counting Sort? |
|-----------|-------------------|
| k = O(n) | Yes, O(n) time |
| k = O(n²) | No, O(n²) time |
| Floating point numbers | No, need integer keys |
| Negative numbers | Yes, with offset |
| Need stability | Yes, use cumulative version |

### Handling Negative Numbers

Shift all values to make them non-negative:

```python
def counting_sort_negative(arr):
    if not arr:
        return arr

    min_val = min(arr)
    max_val = max(arr)
    range_val = max_val - min_val + 1

    # Shift values by -min_val
    count = [0] * range_val
    for num in arr:
        count[num - min_val] += 1

    # Build output
    result = []
    for i, c in enumerate(count):
        result.extend([i + min_val] * c)
    return result
```

## Implementation

```python
from typing import List


def counting_sort(arr: List[int], max_val: int = None) -> List[int]:
    """
    Sort non-negative integers using counting sort.

    Time: O(n + k) where k is max value
    Space: O(n + k)

    Args:
        arr: Array of non-negative integers
        max_val: Maximum value in array (computed if not provided)

    Returns:
        New sorted array

    Example:
        >>> counting_sort([4, 2, 2, 8, 3, 3, 1])
        [1, 2, 2, 3, 3, 4, 8]
    """
    if not arr:
        return []

    if max_val is None:
        max_val = max(arr)

    # Count occurrences
    count = [0] * (max_val + 1)
    for num in arr:
        count[num] += 1

    # Build output from counts
    result = []
    for i, c in enumerate(count):
        result.extend([i] * c)

    return result


def counting_sort_stable(arr: List[int], max_val: int = None) -> List[int]:
    """
    Stable counting sort preserving relative order of equal elements.

    Uses cumulative count to determine final positions.

    Args:
        arr: Array of non-negative integers
        max_val: Maximum value in array

    Returns:
        Sorted array (stable)
    """
    if not arr:
        return []

    if max_val is None:
        max_val = max(arr)

    # Count occurrences
    count = [0] * (max_val + 1)
    for num in arr:
        count[num] += 1

    # Cumulative sum - count[i] now contains position of next element with value i
    for i in range(1, len(count)):
        count[i] += count[i - 1]

    # Build output array (traverse backwards for stability)
    output = [0] * len(arr)
    for i in range(len(arr) - 1, -1, -1):
        num = arr[i]
        count[num] -= 1
        output[count[num]] = num

    return output


def counting_sort_in_place(arr: List[int], max_val: int = None) -> List[int]:
    """
    In-place counting sort (not stable).

    Space: O(k) for count array only.

    Args:
        arr: Array to sort (will be modified)
        max_val: Maximum value

    Returns:
        Sorted array (same reference)
    """
    if not arr:
        return arr

    if max_val is None:
        max_val = max(arr)

    # Count occurrences
    count = [0] * (max_val + 1)
    for num in arr:
        count[num] += 1

    # Overwrite array in place
    idx = 0
    for i, c in enumerate(count):
        for _ in range(c):
            arr[idx] = i
            idx += 1

    return arr


def counting_sort_negative(arr: List[int]) -> List[int]:
    """
    Counting sort supporting negative integers.

    Shifts values to make them non-negative.

    Args:
        arr: Array of integers (can be negative)

    Returns:
        Sorted array
    """
    if not arr:
        return []

    min_val = min(arr)
    max_val = max(arr)
    range_val = max_val - min_val + 1

    # Count with offset
    count = [0] * range_val
    for num in arr:
        count[num - min_val] += 1

    # Build output
    result = []
    for i, c in enumerate(count):
        result.extend([i + min_val] * c)

    return result


def counting_sort_objects(arr: List, key=lambda x: x, max_key: int = None) -> List:
    """
    Counting sort for objects with integer keys.

    Stable sort that can be used as subroutine in radix sort.

    Args:
        arr: Array of objects
        key: Function to extract integer key
        max_key: Maximum key value

    Returns:
        Sorted array (stable)
    """
    if not arr:
        return []

    if max_key is None:
        max_key = max(key(x) for x in arr)

    # Count occurrences of each key
    count = [0] * (max_key + 1)
    for item in arr:
        count[key(item)] += 1

    # Cumulative sum
    for i in range(1, len(count)):
        count[i] += count[i - 1]

    # Build output (traverse backwards for stability)
    output = [None] * len(arr)
    for i in range(len(arr) - 1, -1, -1):
        item = arr[i]
        k = key(item)
        count[k] -= 1
        output[count[k]] = item

    return output


def counting_sort_by_digit(arr: List[int], exp: int) -> List[int]:
    """
    Counting sort by specific digit position.

    Used as subroutine in radix sort.

    Args:
        arr: Array of non-negative integers
        exp: Exponent (1 for ones, 10 for tens, etc.)

    Returns:
        Array sorted by the digit at position exp
    """
    n = len(arr)
    output = [0] * n
    count = [0] * 10  # Digits 0-9

    # Count occurrences of each digit
    for num in arr:
        digit = (num // exp) % 10
        count[digit] += 1

    # Cumulative sum
    for i in range(1, 10):
        count[i] += count[i - 1]

    # Build output (traverse backwards for stability)
    for i in range(n - 1, -1, -1):
        digit = (arr[i] // exp) % 10
        count[digit] -= 1
        output[count[digit]] = arr[i]

    return output


def sort_colors(nums: List[int]) -> None:
    """
    Sort array containing only 0, 1, 2 (Dutch National Flag).

    This is a specialized counting sort with k=3.

    Args:
        nums: Array to sort in place
    """
    count = [0, 0, 0]

    for num in nums:
        count[num] += 1

    idx = 0
    for color in range(3):
        for _ in range(count[color]):
            nums[idx] = color
            idx += 1


# Example usage
if __name__ == "__main__":
    # Basic counting sort
    arr1 = [4, 2, 2, 8, 3, 3, 1]
    print(f"Original: {arr1}")
    print(f"Sorted: {counting_sort(arr1)}")

    # Stable version
    print("\n=== Stability Demo ===")
    arr2 = [4, 2, 2, 8, 3, 3, 1]
    print(f"Stable sort: {counting_sort_stable(arr2)}")

    # Negative numbers
    print("\n=== Negative Numbers ===")
    arr3 = [-5, 2, -3, 8, 0, -1, 4]
    print(f"With negatives: {arr3}")
    print(f"Sorted: {counting_sort_negative(arr3)}")

    # Objects with key
    print("\n=== Sort Objects ===")
    students = [("Alice", 85), ("Bob", 92), ("Charlie", 85), ("Diana", 78)]
    sorted_students = counting_sort_objects(students, key=lambda x: x[1], max_key=100)
    print(f"By grade: {sorted_students}")

    # Sort colors (LeetCode 75)
    print("\n=== Sort Colors ===")
    colors = [2, 0, 2, 1, 1, 0]
    print(f"Original: {colors}")
    sort_colors(colors)
    print(f"Sorted: {colors}")
```

## Common Patterns

### Pattern 1: Sort Limited Range Integers
**When to use:** Integers with known small range.

**Approach:**
1. Determine range (min to max)
2. Create count array
3. O(n + k) time, O(k) space

**Example problems:** Sort ages, grades, exam scores

### Pattern 2: Subroutine for Radix Sort
**When to use:** Multi-digit integer sorting.

**Approach:**
1. Use counting sort for each digit position
2. Must be stable to preserve order from previous passes
3. Total: O(d(n + k)) where d = digits

**Example problems:** Sort large integers, radix sort

### Pattern 3: Frequency-Based Problems
**When to use:** Need counts of elements anyway.

**Approach:**
1. Count array provides frequencies
2. Use for "sort by frequency" problems
3. Can combine with other sorting for ties

**Example problems:** Sort by frequency, top K frequent elements

## Interview Tips

### Questions to Ask the Interviewer
- "What's the range of input values?"
- "Are all values non-negative integers?"
- "Is stability required?"

### Common Mistakes to Avoid
- Not handling negative numbers properly
- Forgetting cumulative sum for stable version
- Using counting sort when k >> n
- Off-by-one errors in range calculation

### Optimization Opportunities
- Use in-place version when stability not needed
- Only allocate for actual range (min to max)
- Consider for fixed-size integer types (bytes, shorts)

### What Interviewers Look For
- Understanding of when counting sort is appropriate
- Knowledge of stability requirements
- Clean implementation
- Awareness of time-space trade-offs

## Corner Cases

- **Empty array:** Return empty array
- **Single element:** Return as-is
- **All equal:** Count array has one non-zero entry
- **Range 0 to 0:** Single value array
- **Large range, small n:** Counting sort inefficient
- **Negative numbers:** Need offset handling

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Sort Colors | Medium | [LeetCode 75](https://leetcode.com/problems/sort-colors) | k=3 counting sort |
| Sort an Array | Medium | [LeetCode 912](https://leetcode.com/problems/sort-an-array) | Use if range is small |
| H-Index | Medium | [LeetCode 274](https://leetcode.com/problems/h-index) | Count-based approach |
| Maximum Gap | Medium | [LeetCode 164](https://leetcode.com/problems/maximum-gap) | Bucket/counting approach |
| Relative Sort Array | Easy | [LeetCode 1122](https://leetcode.com/problems/relative-sort-array) | Counting + custom order |

### Recommended Practice Order
1. Start with "Sort Colors" for simple k=3 case
2. Solve "H-Index" for count array thinking
3. Study "Relative Sort Array" for custom ordering
4. Challenge yourself with "Maximum Gap"

## Related Topics

- [Sorting Basics](./01-sorting-basics.md) - Comparison vs non-comparison sorts
- [Radix Sort](./09-radix-sort.md) - Uses counting sort as subroutine
- [Bucket Sort](./10-bucket-sort.md) - Another non-comparison sort
- [Hashing](../04-hashing/README.md) - Related counting concepts
