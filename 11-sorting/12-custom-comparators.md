# Custom Comparators

## Overview

Custom comparators allow you to define how elements should be ordered when sorting. Instead of using the natural order (numeric or lexicographic), you can sort by any criteria: object attributes, complex business rules, or derived values. This is one of the most practical sorting skills for real-world programming.

In Python, custom sorting is primarily done through key functions (preferred) or comparison functions (using `functools.cmp_to_key`). Key functions extract a value to sort by, while comparison functions directly compare two elements. Understanding both approaches and when to use each is essential.

Custom sorting appears frequently in interviews, especially when dealing with objects, multi-criteria sorting, or problems where the "largest" arrangement isn't the numeric maximum (like forming the largest number from digits).

## Time and Space Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Key function | O(n log n) | O(n) | Key computed once per element |
| Comparison function | O(n log n) | O(n) | Comparison on each compare |

**Analysis:**
- Key functions are called once per element (O(n) calls)
- The keys are cached, so sorting is O(n log n) comparisons
- Comparison functions are called O(n log n) times during sort
- Key functions are generally more efficient in Python

## Key Concepts

### Key Functions vs Comparison Functions

**Key function:** Extracts a sortable value from each element

```python
# Sort by string length
words = ["banana", "apple", "cherry"]
sorted(words, key=len)  # ['apple', 'banana', 'cherry']

# Sort by second element of tuple
pairs = [(1, 'b'), (2, 'a'), (1, 'a')]
sorted(pairs, key=lambda x: x[1])  # [(2, 'a'), (1, 'a'), (1, 'b')]
```

**Comparison function:** Directly compares two elements

```python
from functools import cmp_to_key

# Compare function returns negative, zero, or positive
def compare(a, b):
    if a < b:
        return -1
    elif a > b:
        return 1
    return 0

sorted(items, key=cmp_to_key(compare))
```

### Lambda Functions for Simple Keys

```python
# Sort by attribute
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

people.sort(key=lambda p: p.age)

# Sort by multiple criteria (tuple)
people.sort(key=lambda p: (p.age, p.name))

# Sort with transformation
words.sort(key=lambda w: w.lower())  # Case-insensitive

# Sort by computed value
points.sort(key=lambda p: p[0]**2 + p[1]**2)  # By distance
```

### Multi-Criteria Sorting

Python tuple comparison provides lexicographic ordering:

```python
# Sort by age (ascending), then name (ascending)
people.sort(key=lambda p: (p.age, p.name))

# Sort by age (descending), then name (ascending)
people.sort(key=lambda p: (-p.age, p.name))

# For non-numeric descending, need comparison function or reverse
```

### Reverse Sort

```python
# Reverse entire sort
nums.sort(reverse=True)  # [5, 4, 3, 2, 1]

# Negate for reverse numeric
nums.sort(key=lambda x: -x)  # Same effect

# For strings, need comparison or two passes
```

## Implementation

```python
from typing import List, TypeVar, Callable
from functools import cmp_to_key, total_ordering
import operator

T = TypeVar('T')


def sort_by_key(arr: List[T], key: Callable[[T], any]) -> List[T]:
    """
    Sort using a key function.

    Args:
        arr: Array to sort
        key: Function to extract sort key

    Returns:
        Sorted array

    Example:
        >>> sort_by_key(['banana', 'apple', 'cherry'], key=len)
        ['apple', 'banana', 'cherry']
    """
    return sorted(arr, key=key)


def sort_multi_criteria(arr: List, criteria: List[Callable]) -> List:
    """
    Sort by multiple criteria using tuple of keys.

    Args:
        arr: Array to sort
        criteria: List of key functions in priority order

    Returns:
        Sorted array

    Example:
        >>> people = [('Bob', 25), ('Alice', 30), ('Bob', 20)]
        >>> sort_multi_criteria(people, [lambda x: x[0], lambda x: x[1]])
        [('Alice', 30), ('Bob', 20), ('Bob', 25)]
    """
    return sorted(arr, key=lambda x: tuple(c(x) for c in criteria))


def largest_number(nums: List[int]) -> str:
    """
    Arrange numbers to form the largest number.

    LeetCode 179: Custom comparison for concatenation.

    Args:
        nums: List of non-negative integers

    Returns:
        Largest number as string

    Example:
        >>> largest_number([3, 30, 34, 5, 9])
        '9534330'
    """
    if not nums:
        return "0"

    # Convert to strings for comparison
    strs = [str(n) for n in nums]

    # Custom comparator: which concatenation is larger?
    def compare(a: str, b: str) -> int:
        if a + b > b + a:
            return -1  # a should come first
        elif a + b < b + a:
            return 1   # b should come first
        return 0

    strs.sort(key=cmp_to_key(compare))

    # Handle case of all zeros
    result = ''.join(strs)
    return result if result[0] != '0' else '0'


def custom_sort_string(order: str, s: str) -> str:
    """
    Sort string by custom character order.

    LeetCode 791.

    Args:
        order: String defining character order
        s: String to sort

    Returns:
        Sorted string

    Example:
        >>> custom_sort_string("cba", "abcd")
        "cbad"
    """
    # Create priority map
    priority = {c: i for i, c in enumerate(order)}

    # Sort using priority (characters not in order go to end)
    return ''.join(sorted(s, key=lambda c: priority.get(c, len(order))))


def sort_by_frequency(arr: List[int]) -> List[int]:
    """
    Sort by frequency (descending), then by value (ascending) for ties.

    Args:
        arr: Input array

    Returns:
        Sorted array

    Example:
        >>> sort_by_frequency([1, 1, 2, 2, 2, 3])
        [2, 2, 2, 1, 1, 3]
    """
    from collections import Counter
    count = Counter(arr)

    # Sort by: -frequency (descending), value (ascending)
    return sorted(arr, key=lambda x: (-count[x], x))


def relative_sort_array(arr1: List[int], arr2: List[int]) -> List[int]:
    """
    Sort arr1 by order in arr2, remaining elements at end sorted.

    LeetCode 1122.

    Args:
        arr1: Array to sort
        arr2: Array defining order

    Returns:
        Sorted array

    Example:
        >>> relative_sort_array([2,3,1,3,2,4,6,7,9,2,19], [2,1,4,3,9,6])
        [2,2,2,1,4,3,3,9,6,7,19]
    """
    order = {v: i for i, v in enumerate(arr2)}

    # Elements in arr2 sorted by their position, others by value at end
    return sorted(arr1, key=lambda x: (order.get(x, len(arr2)), x))


@total_ordering
class Point:
    """
    Point class with custom ordering by distance from origin.

    Uses @total_ordering to generate all comparison methods.
    """
    def __init__(self, x: int, y: int):
        self.x = x
        self.y = y

    @property
    def distance(self) -> float:
        return (self.x ** 2 + self.y ** 2) ** 0.5

    def __eq__(self, other):
        return self.distance == other.distance

    def __lt__(self, other):
        return self.distance < other.distance

    def __repr__(self):
        return f"Point({self.x}, {self.y})"


def k_closest_points(points: List[List[int]], k: int) -> List[List[int]]:
    """
    Find k closest points to origin.

    LeetCode 973.

    Args:
        points: List of [x, y] coordinates
        k: Number of closest points to find

    Returns:
        K closest points
    """
    # Sort by distance squared (avoid sqrt for efficiency)
    points.sort(key=lambda p: p[0]**2 + p[1]**2)
    return points[:k]


def interval_scheduling(intervals: List[List[int]]) -> int:
    """
    Maximum number of non-overlapping intervals.

    LeetCode 435 variant: sort by end time for greedy approach.

    Args:
        intervals: List of [start, end] intervals

    Returns:
        Maximum non-overlapping count
    """
    if not intervals:
        return 0

    # Sort by end time
    intervals.sort(key=lambda x: x[1])

    count = 1
    end = intervals[0][1]

    for i in range(1, len(intervals)):
        if intervals[i][0] >= end:
            count += 1
            end = intervals[i][1]

    return count


def sort_strings_by_custom_alphabet(words: List[str], order: str) -> List[str]:
    """
    Sort strings lexicographically by custom alphabet.

    Related to LeetCode 953.

    Args:
        words: List of words to sort
        order: Custom alphabet order

    Returns:
        Sorted word list
    """
    priority = {c: i for i, c in enumerate(order)}

    def word_key(word):
        return [priority[c] for c in word]

    return sorted(words, key=word_key)


def sort_by_ones_count(arr: List[int]) -> List[int]:
    """
    Sort by number of 1 bits, then by value.

    LeetCode 1356.

    Args:
        arr: Input integers

    Returns:
        Sorted array
    """
    return sorted(arr, key=lambda x: (bin(x).count('1'), x))


# Comparison function examples
def compare_version(v1: str, v2: str) -> int:
    """
    Compare version strings.

    Returns: -1 if v1 < v2, 1 if v1 > v2, 0 if equal

    Example:
        >>> compare_version("1.2", "1.10")
        -1
    """
    parts1 = [int(p) for p in v1.split('.')]
    parts2 = [int(p) for p in v2.split('.')]

    # Pad shorter list
    max_len = max(len(parts1), len(parts2))
    parts1.extend([0] * (max_len - len(parts1)))
    parts2.extend([0] * (max_len - len(parts2)))

    for p1, p2 in zip(parts1, parts2):
        if p1 < p2:
            return -1
        elif p1 > p2:
            return 1
    return 0


def sort_versions(versions: List[str]) -> List[str]:
    """Sort version strings correctly."""
    return sorted(versions, key=cmp_to_key(compare_version))


# Example usage
if __name__ == "__main__":
    # Sort by key
    print("=== Key Function Sorting ===")
    words = ["banana", "apple", "cherry", "date"]
    print(f"By length: {sorted(words, key=len)}")
    print(f"By last char: {sorted(words, key=lambda w: w[-1])}")

    # Multi-criteria
    print("\n=== Multi-Criteria ===")
    students = [("Bob", 25), ("Alice", 30), ("Bob", 20), ("Alice", 25)]
    print(f"By name, then age: {sorted(students, key=lambda x: (x[0], x[1]))}")
    print(f"By age desc, name: {sorted(students, key=lambda x: (-x[1], x[0]))}")

    # Largest number
    print("\n=== Largest Number ===")
    nums = [3, 30, 34, 5, 9]
    print(f"{nums} → {largest_number(nums)}")

    # Custom string sort
    print("\n=== Custom String Order ===")
    print(f"custom_sort_string('cba', 'abcd'): {custom_sort_string('cba', 'abcd')}")

    # Sort by frequency
    print("\n=== Sort by Frequency ===")
    arr = [1, 1, 2, 2, 2, 3]
    print(f"{arr} → {sort_by_frequency(arr)}")

    # Point sorting with @total_ordering
    print("\n=== Point Sorting ===")
    points = [Point(3, 4), Point(1, 1), Point(0, 5)]
    print(f"Points sorted by distance: {sorted(points)}")

    # K closest points
    print("\n=== K Closest Points ===")
    pts = [[1, 3], [-2, 2], [5, 8], [0, 1]]
    print(f"2 closest: {k_closest_points(pts.copy(), 2)}")

    # Version sorting
    print("\n=== Version Sorting ===")
    versions = ["1.2", "1.10", "1.1", "2.0", "1.2.1"]
    print(f"Sorted versions: {sort_versions(versions)}")

    # Sort by ones count
    print("\n=== Sort by Ones Count ===")
    nums = [0, 1, 2, 3, 4, 5, 6, 7, 8]
    print(f"By 1-bits: {sort_by_ones_count(nums)}")
```

## Common Patterns

### Pattern 1: Object Attribute Sorting
**When to use:** Sort objects by one or more attributes.

**Approach:**
1. Use key function to extract attribute
2. Use tuple for multiple attributes
3. Negate numeric values for descending

**Example problems:** Sort students by grade, employees by salary

### Pattern 2: Custom String/Number Ordering
**When to use:** Non-standard ordering rules.

**Approach:**
1. Create priority map for custom order
2. Use cmp_to_key for complex comparisons
3. Build key function from priority

**Example problems:** Largest number, alien dictionary

### Pattern 3: Multi-Criteria with Mixed Order
**When to use:** Some criteria ascending, some descending.

**Approach:**
1. Negate numeric values for descending
2. Use cmp_to_key for complex cases
3. Consider separate sorts (stable sort chain)

**Example problems:** Sort by frequency then value, leaderboard

## Interview Tips

### Questions to Ask the Interviewer
- "What should happen for ties?"
- "Is there a defined order for equal elements?"
- "Should the sort be stable?"

### Common Mistakes to Avoid
- Using comparison function when key function suffices
- Forgetting stability requirements
- Wrong sign in comparison function (return values)
- Not handling None/missing values

### Optimization Opportunities
- Key function caches keys (faster than cmp_to_key)
- Consider operator.attrgetter/itemgetter for simple cases
- Use @total_ordering for class comparison methods

### What Interviewers Look For
- Understanding of key vs comparison functions
- Clean lambda expressions
- Handling of edge cases
- Efficient implementation

## Corner Cases

- **Empty array:** Return empty
- **Single element:** Return as-is
- **All equal:** Stable sort preserves order
- **Ties:** Behavior depends on stability and secondary criteria
- **None values:** Handle explicitly (sort first or last)
- **Invalid comparisons:** TypeError if not comparable

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Largest Number | Medium | [LeetCode 179](https://leetcode.com/problems/largest-number) | Custom comparison |
| Custom Sort String | Medium | [LeetCode 791](https://leetcode.com/problems/custom-sort-string) | Priority-based |
| Relative Sort Array | Easy | [LeetCode 1122](https://leetcode.com/problems/relative-sort-array) | Custom order |
| K Closest Points | Medium | [LeetCode 973](https://leetcode.com/problems/k-closest-points-to-origin) | Distance as key |
| Sort Array by Ones Count | Easy | [LeetCode 1356](https://leetcode.com/problems/sort-integers-by-the-number-of-1-bits) | Derived key |

### Recommended Practice Order
1. Start with "Relative Sort Array" for basic custom ordering
2. Solve "Custom Sort String" for character priority
3. Master "Largest Number" for comparison functions
4. Study "K Closest Points" for practical application

## Related Topics

- [Sorting Basics](./01-sorting-basics.md) - Stability and fundamentals
- [Merge Sort](./05-merge-sort.md) - Stable sort for chained criteria
- [Quick Sort](./06-quick-sort.md) - In-place with comparator
- [Hashing](../04-hashing/README.md) - For frequency-based sorting
