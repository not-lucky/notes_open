# Radix Sort

## Overview

Radix sort is a non-comparison-based sorting algorithm that sorts integers by processing individual digits. It works by sorting numbers digit by digit, starting from the least significant digit (LSD) or most significant digit (MSD). Each digit is sorted using a stable sorting algorithm like counting sort.

Radix sort achieves O(d × (n + k)) time complexity, where d is the number of digits and k is the base (usually 10 or 256). For fixed-width integers, this becomes O(n), making radix sort one of the fastest sorting algorithms for appropriate inputs.

The algorithm is particularly useful for sorting large numbers of integers with a bounded range, such as sorting millions of 32-bit integers, phone numbers, or IP addresses. Understanding LSD vs MSD approaches and when radix sort outperforms comparison sorts is valuable for technical interviews.

## Time and Space Complexity

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| LSD Radix Sort | O(d × (n + k)) | O(n + k) | d = digits, k = base |
| MSD Radix Sort | O(d × (n + k)) | O(n + d × k) | Higher space for recursion |
| 32-bit integers, base 256 | O(4 × n) = O(n) | O(n + 256) | 4 passes, 256 buckets |

**Analysis:**
- d is the number of digits (log_k(max_value))
- k is the radix/base (typically 10 for decimal, 256 for bytes)
- For 32-bit integers with base 256: d = 4, k = 256, so O(4n) = O(n)
- Space is O(n + k) for counting sort subroutine

## Key Concepts

### LSD vs MSD Radix Sort

**LSD (Least Significant Digit):**
- Process digits from right to left
- Must use stable sort for each pass
- Natural for fixed-width integers
- Non-recursive, simpler to implement

```
Sort: [170, 45, 75, 90, 802, 24, 2, 66]

Ones digit (d=1):  [170, 90, 802, 2, 24, 45, 75, 66]
Tens digit (d=10): [802, 2, 24, 45, 66, 170, 75, 90]
Hundreds (d=100):  [2, 24, 45, 66, 75, 90, 170, 802]
```

**MSD (Most Significant Digit):**
- Process digits from left to right
- Recursively sort buckets
- Can short-circuit for strings (variable length)
- Better for strings and variable-length data

```
Sort: [170, 45, 75, 90, 802, 24, 2, 66]

Hundreds bucket:
  0: [45, 75, 90, 24, 2, 66] → recursively sort
  1: [170]
  8: [802]
```

### Why Stability Matters

LSD radix sort requires stable sorting for each pass:

```
After sorting by ones: [170, 90, 802, 2, 24, 45, 75, 66]

If tens sort is UNSTABLE:
  [802, 2] might become [2, 802] (wrong - 802 < 2 from ones)

If tens sort is STABLE:
  [802, 2] stays [802, 2], which is correct
  Then hundreds sort fixes final order
```

### Choosing the Base (Radix)

| Base | Passes for 32-bit | Bucket Count | Trade-off |
|------|-------------------|--------------|-----------|
| 10 | 10 | 10 | More passes, small memory |
| 16 | 8 | 16 | Medium |
| 256 | 4 | 256 | Fewer passes, more memory |

Larger base = fewer passes but more memory for counting sort.

### When Radix Sort Wins

Radix sort beats O(n log n) comparison sorts when:
- `d × (n + k) < n log n`
- For 32-bit integers with base 256: `4 × (n + 256) < n log n`
- This holds when n > ~500 (depending on constants)

For 64-bit integers: 8 passes with base 256, still often faster than comparison.

## Implementation

```python
from typing import List


def radix_sort_lsd(arr: List[int]) -> List[int]:
    """
    LSD Radix sort for non-negative integers.

    Sorts digit by digit from least significant to most significant.

    Time: O(d × n) where d = number of digits
    Space: O(n)

    Args:
        arr: Array of non-negative integers

    Returns:
        Sorted array

    Example:
        >>> radix_sort_lsd([170, 45, 75, 90, 802, 24, 2, 66])
        [2, 24, 45, 66, 75, 90, 170, 802]
    """
    if not arr:
        return []

    max_val = max(arr)

    # Process each digit position
    exp = 1
    while max_val // exp > 0:
        arr = counting_sort_by_digit(arr, exp)
        exp *= 10

    return arr


def counting_sort_by_digit(arr: List[int], exp: int) -> List[int]:
    """
    Stable counting sort by a specific digit position.

    Args:
        arr: Array to sort
        exp: Position (1=ones, 10=tens, 100=hundreds)

    Returns:
        Array sorted by the specified digit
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

    # Build output array (traverse backwards for stability)
    for i in range(n - 1, -1, -1):
        digit = (arr[i] // exp) % 10
        count[digit] -= 1
        output[count[digit]] = arr[i]

    return output


def radix_sort_base256(arr: List[int]) -> List[int]:
    """
    LSD Radix sort with base 256 for 32-bit integers.

    Uses 4 passes instead of up to 10 passes for base 10.

    Args:
        arr: Array of non-negative integers

    Returns:
        Sorted array
    """
    if not arr:
        return []

    # Process each byte (8 bits)
    for byte_num in range(4):  # 4 bytes for 32-bit integers
        shift = byte_num * 8
        arr = counting_sort_by_byte(arr, shift)

    return arr


def counting_sort_by_byte(arr: List[int], shift: int) -> List[int]:
    """Sort by a specific byte position."""
    n = len(arr)
    output = [0] * n
    count = [0] * 256  # 256 possible byte values

    # Count occurrences
    for num in arr:
        byte_val = (num >> shift) & 0xFF
        count[byte_val] += 1

    # Cumulative sum
    for i in range(1, 256):
        count[i] += count[i - 1]

    # Build output (backwards for stability)
    for i in range(n - 1, -1, -1):
        byte_val = (arr[i] >> shift) & 0xFF
        count[byte_val] -= 1
        output[count[byte_val]] = arr[i]

    return output


def radix_sort_negative(arr: List[int]) -> List[int]:
    """
    Radix sort supporting negative integers.

    Separates negative and positive, sorts each, then combines.

    Args:
        arr: Array of integers (can be negative)

    Returns:
        Sorted array
    """
    if not arr:
        return []

    # Separate positive and negative
    negatives = [-x for x in arr if x < 0]  # Make positive
    positives = [x for x in arr if x >= 0]

    # Sort each group
    sorted_neg = radix_sort_lsd(negatives) if negatives else []
    sorted_pos = radix_sort_lsd(positives) if positives else []

    # Combine: reversed negatives (made negative again) + positives
    return [-x for x in reversed(sorted_neg)] + sorted_pos


def radix_sort_strings(arr: List[str]) -> List[str]:
    """
    MSD Radix sort for fixed-length strings.

    Sorts character by character from left to right.

    Args:
        arr: Array of strings (should be same length)

    Returns:
        Sorted array
    """
    if not arr:
        return []

    max_len = max(len(s) for s in arr)

    # Pad strings to same length
    padded = [s.ljust(max_len) for s in arr]

    # MSD sort
    result = msd_radix_sort(padded, 0)

    # Remove padding
    return [s.rstrip() for s in result]


def msd_radix_sort(arr: List[str], d: int) -> List[str]:
    """
    MSD radix sort helper for strings.

    Args:
        arr: Array of padded strings
        d: Current digit position

    Returns:
        Sorted array
    """
    if len(arr) <= 1 or d >= len(arr[0]):
        return arr

    # Create buckets for each character
    buckets = [[] for _ in range(256)]

    for s in arr:
        char_code = ord(s[d]) if d < len(s) else 0
        buckets[char_code].append(s)

    # Recursively sort each bucket and concatenate
    result = []
    for bucket in buckets:
        if len(bucket) > 1:
            result.extend(msd_radix_sort(bucket, d + 1))
        else:
            result.extend(bucket)

    return result


def radix_sort_by_key(arr: List, key=lambda x: x) -> List:
    """
    Radix sort for objects with integer keys.

    Args:
        arr: Array of objects
        key: Function to extract integer key

    Returns:
        Sorted array
    """
    if not arr:
        return []

    max_val = max(key(x) for x in arr)

    exp = 1
    while max_val // exp > 0:
        arr = counting_sort_objects_by_digit(arr, exp, key)
        exp *= 10

    return arr


def counting_sort_objects_by_digit(arr: List, exp: int, key) -> List:
    """Counting sort for objects by specific digit of key."""
    n = len(arr)
    output = [None] * n
    count = [0] * 10

    for item in arr:
        digit = (key(item) // exp) % 10
        count[digit] += 1

    for i in range(1, 10):
        count[i] += count[i - 1]

    for i in range(n - 1, -1, -1):
        digit = (key(arr[i]) // exp) % 10
        count[digit] -= 1
        output[count[digit]] = arr[i]

    return output


# Example usage
if __name__ == "__main__":
    # Basic LSD radix sort
    arr1 = [170, 45, 75, 90, 802, 24, 2, 66]
    print(f"Original: {arr1}")
    print(f"Sorted: {radix_sort_lsd(arr1)}")

    # Show digit-by-digit process
    print("\n=== Digit by Digit ===")
    arr2 = [170, 45, 75, 90, 802, 24, 2, 66]
    exp = 1
    while max(arr2) // exp > 0:
        arr2 = counting_sort_by_digit(arr2, exp)
        print(f"After {exp}s digit: {arr2}")
        exp *= 10

    # Base 256 for efficiency
    print("\n=== Base 256 (4 passes for 32-bit) ===")
    arr3 = [170, 45, 75, 90, 802, 24, 2, 66]
    print(f"Base 256: {radix_sort_base256(arr3)}")

    # Negative numbers
    print("\n=== Negative Numbers ===")
    arr4 = [-5, 12, -3, 0, 8, -1, 4, 2]
    print(f"With negatives: {arr4}")
    print(f"Sorted: {radix_sort_negative(arr4)}")

    # Strings
    print("\n=== String Sorting ===")
    strings = ["banana", "apple", "cherry", "date", "elderberry"]
    print(f"Strings: {strings}")
    print(f"Sorted: {radix_sort_strings(strings)}")

    # Objects with key
    print("\n=== Objects with Key ===")
    people = [("Alice", 170), ("Bob", 45), ("Charlie", 802), ("Diana", 24)]
    sorted_people = radix_sort_by_key(people, key=lambda x: x[1])
    print(f"By value: {sorted_people}")
```

## Common Patterns

### Pattern 1: Sort Large Integer Arrays
**When to use:** Many integers with bounded range.

**Approach:**
1. Use LSD radix sort with base 256 for efficiency
2. 4 passes for 32-bit, 8 passes for 64-bit
3. O(n) time when number of passes is constant

**Example problems:** Sort millions of integers, database indexes

### Pattern 2: Sort Fixed-Length Strings
**When to use:** Strings of same length (like phone numbers, IDs).

**Approach:**
1. Use MSD for variable length (can short-circuit)
2. Use LSD for fixed length (simpler)
3. Treat characters as digits in base 256

**Example problems:** Sort phone numbers, IP addresses, license plates

### Pattern 3: Bucket Sort Subroutine
**When to use:** As stable subroutine for bucket sort.

**Approach:**
1. Radix sort each bucket after distribution
2. Or use radix sort logic within bucket sort
3. Combines distribution and digit-by-digit sorting

**Example problems:** External sorting, distributed sorting

## Interview Tips

### Questions to Ask the Interviewer
- "What's the range of values?"
- "Are the integers fixed-width (32-bit, 64-bit)?"
- "Is memory a constraint?"

### Common Mistakes to Avoid
- Forgetting stability requirement for LSD
- Using wrong base (affecting number of passes)
- Not handling negative numbers
- Off-by-one in digit extraction

### Optimization Opportunities
- Use base 256 instead of base 10 for fewer passes
- Combine with insertion sort for small buckets in MSD
- Use in-place variation for memory constraints

### What Interviewers Look For
- Understanding of when radix sort beats comparison sorts
- Knowledge of LSD vs MSD trade-offs
- Ability to implement counting sort subroutine
- Awareness of stability requirements

## Corner Cases

- **Empty array:** Return empty array
- **Single element:** Return as-is
- **All same value:** One bucket, O(n) with no reordering
- **Single-digit numbers:** One pass of counting sort
- **Maximum value 0:** One pass, all in bucket 0
- **Very large numbers:** More passes needed

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Sort an Array | Medium | [LeetCode 912](https://leetcode.com/problems/sort-an-array) | Radix sort option |
| Maximum Gap | Medium | [LeetCode 164](https://leetcode.com/problems/maximum-gap) | Radix/bucket approach |
| Sort List | Medium | [LeetCode 148](https://leetcode.com/problems/sort-list) | Can use radix for integers |
| Largest Number | Medium | [LeetCode 179](https://leetcode.com/problems/largest-number) | Custom string comparison |
| Sort Characters By Frequency | Medium | [LeetCode 451](https://leetcode.com/problems/sort-characters-by-frequency) | Count-based |

### Recommended Practice Order
1. Start with "Sort an Array" using radix sort
2. Solve "Maximum Gap" for practical application
3. Study "Largest Number" for string comparison insight
4. Challenge yourself with custom radix applications

## Related Topics

- [Sorting Basics](./01-sorting-basics.md) - Comparison vs non-comparison
- [Counting Sort](./08-counting-sort.md) - Subroutine for radix sort
- [Bucket Sort](./10-bucket-sort.md) - Related non-comparison sort
- [Quick Sort](./06-quick-sort.md) - Comparison alternative
