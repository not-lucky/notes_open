# Bucket Sort

## Overview

Bucket sort is a distribution-based sorting algorithm that works by distributing elements into a number of buckets, sorting each bucket individually, and then concatenating the buckets. It achieves linear time complexity O(n) when input is uniformly distributed across a known range.

The algorithm divides the input range into equal-sized buckets. Elements are distributed into buckets based on their value, each bucket is sorted (using any sorting algorithm), and finally buckets are concatenated in order. This divide-and-distribute approach works well when data is evenly spread.

Bucket sort is particularly effective for sorting floating-point numbers in a range [0, 1), sorting uniformly distributed data, and as a building block for other algorithms. Understanding when bucket sort provides linear time versus quadratic time is essential for interviews.

## Time and Space Complexity

| Case | Time | Space | Condition |
|------|------|-------|-----------|
| Best | O(n + k) | O(n + k) | Uniform distribution |
| Average | O(n + k) | O(n + k) | Reasonably uniform |
| Worst | O(n²) | O(n + k) | All elements in one bucket |

**Analysis:**
- k = number of buckets (typically k = n)
- Best case: each bucket gets ~n/k elements, sorting each is O(1)
- Worst case: all elements in one bucket, degrades to inner sort complexity
- If using insertion sort for buckets: O(n) average when uniform

## Key Concepts

### How Bucket Sort Works

```
Input: [0.78, 0.17, 0.39, 0.26, 0.72, 0.94, 0.21, 0.12, 0.23, 0.68]
Range: [0, 1)
Buckets: 10 (indices 0-9)

Step 1: Distribute into buckets (bucket = floor(value × 10))
Bucket 0: []
Bucket 1: [0.17, 0.12]
Bucket 2: [0.26, 0.21, 0.23]
Bucket 3: [0.39]
Bucket 4: []
Bucket 5: []
Bucket 6: [0.68]
Bucket 7: [0.78, 0.72]
Bucket 8: []
Bucket 9: [0.94]

Step 2: Sort each bucket
Bucket 1: [0.12, 0.17]
Bucket 2: [0.21, 0.23, 0.26]
Bucket 7: [0.72, 0.78]
...

Step 3: Concatenate buckets
[0.12, 0.17, 0.21, 0.23, 0.26, 0.39, 0.68, 0.72, 0.78, 0.94]
```

### Choosing Number of Buckets

| Strategy | Buckets | Trade-off |
|----------|---------|-----------|
| k = n | n buckets | Best for uniform, more memory |
| k = √n | √n buckets | Balance of time and space |
| k = fixed | Constant | Simple, but may degrade |

For optimal performance with uniform distribution, k = n gives O(1) expected elements per bucket.

### Bucket Index Calculation

For values in range [min, max]:
```python
bucket_idx = int((value - min_val) / (max_val - min_val) * (k - 1))
```

For values in range [0, 1):
```python
bucket_idx = int(value * k)  # simpler formula
```

### When Bucket Sort Excels

- **Uniformly distributed data:** O(n) time
- **Floating-point numbers in [0, 1):** Natural fit
- **Known range:** Can calculate bucket boundaries
- **External sorting:** Distribute to files, sort separately

### When Bucket Sort Fails

- **Skewed distribution:** Most elements in few buckets
- **Unknown range:** Can't pre-allocate buckets
- **Discrete values:** Counting sort is better

## Implementation

```python
from typing import List
import math


def bucket_sort(arr: List[float], num_buckets: int = None) -> List[float]:
    """
    Sort array using bucket sort.

    Distributes elements into buckets, sorts each, concatenates.
    Best for uniformly distributed floating-point numbers.

    Args:
        arr: Array of floats (typically in range [0, 1))
        num_buckets: Number of buckets (default: len(arr))

    Returns:
        Sorted array

    Example:
        >>> bucket_sort([0.78, 0.17, 0.39, 0.26, 0.72])
        [0.17, 0.26, 0.39, 0.72, 0.78]
    """
    if not arr:
        return []

    n = len(arr)
    if num_buckets is None:
        num_buckets = n

    # Find range
    min_val = min(arr)
    max_val = max(arr)

    if min_val == max_val:
        return arr.copy()

    # Create empty buckets
    buckets = [[] for _ in range(num_buckets)]

    # Distribute elements into buckets
    range_val = max_val - min_val
    for num in arr:
        # Calculate bucket index
        idx = int((num - min_val) / range_val * (num_buckets - 1))
        buckets[idx].append(num)

    # Sort each bucket using insertion sort (good for small arrays)
    for bucket in buckets:
        insertion_sort(bucket)

    # Concatenate buckets
    result = []
    for bucket in buckets:
        result.extend(bucket)

    return result


def insertion_sort(arr: List) -> None:
    """In-place insertion sort for bucket contents."""
    for i in range(1, len(arr)):
        key = arr[i]
        j = i - 1
        while j >= 0 and arr[j] > key:
            arr[j + 1] = arr[j]
            j -= 1
        arr[j + 1] = key


def bucket_sort_integers(arr: List[int], num_buckets: int = None) -> List[int]:
    """
    Bucket sort for integers.

    Args:
        arr: Array of integers
        num_buckets: Number of buckets (default: sqrt(n))

    Returns:
        Sorted array
    """
    if not arr:
        return []

    n = len(arr)
    if num_buckets is None:
        num_buckets = max(1, int(math.sqrt(n)))

    min_val = min(arr)
    max_val = max(arr)

    if min_val == max_val:
        return arr.copy()

    # Create buckets
    buckets = [[] for _ in range(num_buckets)]

    # Bucket size
    range_val = max_val - min_val
    bucket_size = range_val / num_buckets + 1

    # Distribute
    for num in arr:
        idx = int((num - min_val) / bucket_size)
        idx = min(idx, num_buckets - 1)  # Handle edge case
        buckets[idx].append(num)

    # Sort buckets and concatenate
    result = []
    for bucket in buckets:
        bucket.sort()  # Can use any sort
        result.extend(bucket)

    return result


def bucket_sort_with_comparator(arr: List, key=lambda x: x,
                                 num_buckets: int = None) -> List:
    """
    Bucket sort for objects with custom key function.

    Args:
        arr: Array of objects
        key: Function to extract numeric key
        num_buckets: Number of buckets

    Returns:
        Sorted array
    """
    if not arr:
        return []

    n = len(arr)
    if num_buckets is None:
        num_buckets = n

    # Get key values
    keys = [key(x) for x in arr]
    min_key = min(keys)
    max_key = max(keys)

    if min_key == max_key:
        return arr.copy()

    # Create buckets
    buckets = [[] for _ in range(num_buckets)]
    range_key = max_key - min_key

    # Distribute
    for item in arr:
        k = key(item)
        idx = int((k - min_key) / range_key * (num_buckets - 1))
        buckets[idx].append(item)

    # Sort buckets
    result = []
    for bucket in buckets:
        bucket.sort(key=key)
        result.extend(bucket)

    return result


def bucket_sort_negative(arr: List[float]) -> List[float]:
    """
    Bucket sort supporting negative numbers.

    Args:
        arr: Array of floats (any range)

    Returns:
        Sorted array
    """
    if not arr:
        return []

    # Separate positive and negative
    negatives = [-x for x in arr if x < 0]
    positives = [x for x in arr if x >= 0]

    # Sort each group
    sorted_neg = bucket_sort(negatives) if negatives else []
    sorted_pos = bucket_sort(positives) if positives else []

    # Combine: negatives (reversed and negated) + positives
    return [-x for x in reversed(sorted_neg)] + sorted_pos


def maximum_gap(nums: List[int]) -> int:
    """
    Find maximum gap between successive elements in sorted form.

    Uses bucket sort logic to achieve O(n) time.
    LeetCode 164.

    Args:
        nums: Array of integers

    Returns:
        Maximum gap value
    """
    if len(nums) < 2:
        return 0

    min_val = min(nums)
    max_val = max(nums)

    if min_val == max_val:
        return 0

    n = len(nums)
    # Bucket size: maximum gap must be at least (max-min)/(n-1)
    bucket_size = max(1, (max_val - min_val) // (n - 1))
    bucket_count = (max_val - min_val) // bucket_size + 1

    # Each bucket stores (min, max) of elements in it
    buckets = [[float('inf'), float('-inf')] for _ in range(bucket_count)]

    for num in nums:
        idx = (num - min_val) // bucket_size
        buckets[idx][0] = min(buckets[idx][0], num)
        buckets[idx][1] = max(buckets[idx][1], num)

    # Maximum gap is between max of one bucket and min of next non-empty bucket
    max_gap = 0
    prev_max = min_val

    for bucket in buckets:
        if bucket[0] == float('inf'):  # Empty bucket
            continue
        max_gap = max(max_gap, bucket[0] - prev_max)
        prev_max = bucket[1]

    return max_gap


def top_k_frequent_bucket(nums: List[int], k: int) -> List[int]:
    """
    Find k most frequent elements using bucket sort.

    Time: O(n)
    LeetCode 347.

    Args:
        nums: Input array
        k: Number of frequent elements to find

    Returns:
        K most frequent elements
    """
    from collections import Counter

    # Count frequencies
    count = Counter(nums)

    # Create frequency buckets (index = frequency)
    n = len(nums)
    freq_buckets = [[] for _ in range(n + 1)]

    for num, freq in count.items():
        freq_buckets[freq].append(num)

    # Collect top k from highest frequency buckets
    result = []
    for freq in range(n, 0, -1):
        for num in freq_buckets[freq]:
            result.append(num)
            if len(result) == k:
                return result

    return result


# Example usage
if __name__ == "__main__":
    # Basic bucket sort
    arr1 = [0.78, 0.17, 0.39, 0.26, 0.72, 0.94, 0.21, 0.12, 0.23, 0.68]
    print(f"Original: {arr1}")
    print(f"Sorted: {bucket_sort(arr1)}")

    # Integer bucket sort
    print("\n=== Integer Bucket Sort ===")
    arr2 = [29, 25, 3, 49, 9, 37, 21, 43]
    print(f"Integers: {arr2}")
    print(f"Sorted: {bucket_sort_integers(arr2)}")

    # Negative numbers
    print("\n=== Negative Numbers ===")
    arr3 = [-0.5, 0.3, -0.2, 0.8, -0.1, 0.5]
    print(f"With negatives: {arr3}")
    print(f"Sorted: {bucket_sort_negative(arr3)}")

    # Maximum gap problem
    print("\n=== Maximum Gap ===")
    arr4 = [3, 6, 9, 1]
    print(f"Array: {arr4}")
    print(f"Maximum gap: {maximum_gap(arr4)}")  # 3 (between 6 and 9)

    # Top K frequent
    print("\n=== Top K Frequent ===")
    arr5 = [1, 1, 1, 2, 2, 3]
    print(f"Array: {arr5}")
    print(f"Top 2 frequent: {top_k_frequent_bucket(arr5, 2)}")

    # Objects with key
    print("\n=== Objects with Key ===")
    students = [("Alice", 85), ("Bob", 92), ("Charlie", 78), ("Diana", 85)]
    sorted_students = bucket_sort_with_comparator(students, key=lambda x: x[1])
    print(f"By grade: {sorted_students}")
```

## Common Patterns

### Pattern 1: Floating-Point Numbers in [0, 1)
**When to use:** Normalize data to [0, 1) range.

**Approach:**
1. Create n buckets for range [0, 1)
2. Bucket i contains elements in [i/n, (i+1)/n)
3. Expected O(1) elements per bucket with uniform distribution

**Example problems:** Sort random floats, normalize and sort

### Pattern 2: Maximum Gap Problem
**When to use:** Find maximum difference between successive elements in sorted order.

**Approach:**
1. Use pigeonhole principle: max gap ≥ (max-min)/(n-1)
2. Create buckets of this size
3. Max gap is between buckets, not within
4. O(n) time without actually sorting

**Example problems:** LeetCode 164 Maximum Gap

### Pattern 3: Frequency Buckets
**When to use:** Sort by frequency of occurrence.

**Approach:**
1. Count frequencies of elements
2. Create buckets indexed by frequency
3. Traverse from highest frequency bucket
4. O(n) time for top K frequent elements

**Example problems:** Top K Frequent Elements, Sort by Frequency

## Interview Tips

### Questions to Ask the Interviewer
- "Is the data uniformly distributed?"
- "What's the range of values?"
- "Can I assume floating-point input?"

### Common Mistakes to Avoid
- Assuming uniform distribution when it's not
- Wrong bucket index calculation
- Forgetting to handle empty buckets
- Not handling edge cases (all same value, negative numbers)

### Optimization Opportunities
- Choose bucket count based on data characteristics
- Use insertion sort for small buckets
- Switch to counting sort for integers with small range

### What Interviewers Look For
- Understanding of distribution requirements
- Ability to analyze when bucket sort is O(n) vs O(n²)
- Clean bucket index calculation
- Knowledge of alternatives (counting sort, radix sort)

## Corner Cases

- **Empty array:** Return empty array
- **Single element:** Return as-is
- **All same value:** All in one bucket, still works
- **Negative numbers:** Need offset or separate handling
- **Large range, sparse data:** Many empty buckets
- **Skewed distribution:** Degrades to O(n²)

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Maximum Gap | Medium | [LeetCode 164](https://leetcode.com/problems/maximum-gap) | Classic bucket sort |
| Top K Frequent Elements | Medium | [LeetCode 347](https://leetcode.com/problems/top-k-frequent-elements) | Frequency buckets |
| Sort Characters By Frequency | Medium | [LeetCode 451](https://leetcode.com/problems/sort-characters-by-frequency) | Frequency buckets |
| Contains Duplicate III | Hard | [LeetCode 220](https://leetcode.com/problems/contains-duplicate-iii) | Bucket for range check |
| Sort an Array | Medium | [LeetCode 912](https://leetcode.com/problems/sort-an-array) | Bucket sort option |

### Recommended Practice Order
1. Start with "Maximum Gap" for classic bucket sort thinking
2. Solve "Top K Frequent" with frequency buckets
3. Study "Contains Duplicate III" for bucket-based range checking
4. Implement "Sort an Array" with bucket sort

## Related Topics

- [Sorting Basics](./01-sorting-basics.md) - Comparison vs non-comparison
- [Counting Sort](./08-counting-sort.md) - Related non-comparison sort
- [Radix Sort](./09-radix-sort.md) - Uses buckets for digits
- [Hashing](../04-hashing/README.md) - Related distribution concepts
