# Sorting

Welcome to the Sorting section! Sorting is one of the most fundamental operations in computer science. Understanding different sorting algorithms, their trade-offs, and when to use each one is essential for technical interviews.

## What You'll Learn

- **Sorting fundamentals** - Stability, in-place algorithms, comparison vs non-comparison sorts
- **Quadratic algorithms** - Bubble sort, selection sort, insertion sort
- **Efficient algorithms** - Merge sort, quick sort, heap sort
- **Linear-time algorithms** - Counting sort, radix sort, bucket sort
- **Selection algorithms** - Quick select for finding Kth element
- **Custom sorting** - Comparators and lambda functions for complex ordering

## Prerequisites

- [Fundamentals](../01-fundamentals/README.md) - Big-O notation, recursion basics
- [Arrays](../02-arrays/README.md) - Array manipulation and partitioning
- [Heaps](../09-heaps/README.md) - For understanding heap sort

## Topics

| # | Topic | Description | Key Concepts |
|---|-------|-------------|--------------|
| 01 | [Sorting Basics](./01-sorting-basics.md) | Core concepts and terminology | Stability, in-place, comparison-based |
| 02 | [Bubble Sort](./02-bubble-sort.md) | Simplest comparison sort | Adjacent swaps, optimization with early exit |
| 03 | [Selection Sort](./03-selection-sort.md) | Find minimum each pass | In-place, predictable swaps |
| 04 | [Insertion Sort](./04-insertion-sort.md) | Build sorted portion incrementally | Adaptive, good for nearly sorted |
| 05 | [Merge Sort](./05-merge-sort.md) | Divide and conquer, stable O(n log n) | Merge operation, external sorting |
| 06 | [Quick Sort](./06-quick-sort.md) | Partition-based, in-place O(n log n) | Pivot selection, Lomuto vs Hoare |
| 07 | [Heap Sort](./07-heap-sort.md) | Using heap data structure | Build heap, extract max |
| 08 | [Counting Sort](./08-counting-sort.md) | Non-comparison, integer keys | Count array, cumulative sum |
| 09 | [Radix Sort](./09-radix-sort.md) | Sort digit by digit | LSD vs MSD, stable subroutine |
| 10 | [Bucket Sort](./10-bucket-sort.md) | Distribute into buckets | Uniform distribution assumption |
| 11 | [Quick Select](./11-quick-select.md) | Find Kth element in O(n) average | Partial partition, order statistics |
| 12 | [Custom Comparators](./12-custom-comparators.md) | Sorting with custom rules | Lambda functions, key functions |

## Learning Path

```
┌─────────────────────────────┐
│      Sorting Basics         │  ← Start here: understand terminology
└───────────────┬─────────────┘
                ↓
┌─────────────────────────────────────────────────────────────┐
│   Bubble Sort → Selection Sort → Insertion Sort             │
│   (Simple O(n²) algorithms - understand trade-offs)         │
└───────────────────────────┬─────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│        Merge Sort → Quick Sort → Heap Sort                  │
│   (Efficient O(n log n) algorithms - interview essentials)  │
└───────────────────────────┬─────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│      Counting Sort → Radix Sort → Bucket Sort               │
│   (Linear-time algorithms for special cases)                │
└───────────────────────────┬─────────────────────────────────┘
                            ↓
          ┌─────────────────┴─────────────────┐
          ↓                                   ↓
┌───────────────────┐             ┌───────────────────┐
│   Quick Select    │             │ Custom Comparators│
│ (Kth element)     │             │ (Complex ordering)│
└───────────────────┘             └───────────────────┘
```

## Why Sorting Matters

Sorting is crucial for interviews because:

1. **Foundational Knowledge** - Understanding sorting algorithms demonstrates core CS knowledge
2. **Frequent Prerequisite** - Many algorithms require sorted input (binary search, two pointers)
3. **Trade-off Analysis** - Interviewers assess your ability to choose the right algorithm
4. **Complexity Mastery** - Sorting spans O(n²) to O(n) with various space trade-offs

## Algorithm Comparison

| Algorithm | Best | Average | Worst | Space | Stable | In-Place | Notes |
|-----------|------|---------|-------|-------|--------|----------|-------|
| Bubble Sort | O(n) | O(n²) | O(n²) | O(1) | Yes | Yes | Simple, early exit possible |
| Selection Sort | O(n²) | O(n²) | O(n²) | O(1) | No | Yes | Minimum swaps (n-1) |
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) | Yes | Yes | Best for nearly sorted |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes | No | Consistent, good for linked lists |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) | No | Yes | Fast in practice, cache-friendly |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | O(1) | No | Yes | Guaranteed O(n log n) |
| Counting Sort | O(n+k) | O(n+k) | O(n+k) | O(k) | Yes | No | k = range of input |
| Radix Sort | O(d(n+k)) | O(d(n+k)) | O(d(n+k)) | O(n+k) | Yes | No | d = digits, k = base |
| Bucket Sort | O(n+k) | O(n+k) | O(n²) | O(n) | Yes | No | Assumes uniform distribution |

## Quick Reference

### Python Built-in Sorting

```python
# sort() - modifies list in place, returns None
nums = [3, 1, 4, 1, 5, 9]
nums.sort()  # [1, 1, 3, 4, 5, 9]

# sorted() - returns new sorted list
nums = [3, 1, 4, 1, 5, 9]
result = sorted(nums)  # [1, 1, 3, 4, 5, 9], nums unchanged

# Reverse sort
nums.sort(reverse=True)

# Sort with key function
words = ["banana", "apple", "cherry"]
words.sort(key=len)  # Sort by length

# Sort with lambda
pairs = [(1, 'b'), (2, 'a'), (1, 'a')]
pairs.sort(key=lambda x: (x[0], x[1]))  # Sort by first, then second

# Sort objects
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

people = [Person("Alice", 30), Person("Bob", 25)]
people.sort(key=lambda p: p.age)  # Sort by age
```

### Choosing the Right Algorithm

```
Is input nearly sorted?
├── Yes → Insertion Sort (O(n) best case)
└── No
    ├── Need stable sort?
    │   ├── Yes → Merge Sort
    │   └── No
    │       ├── Is input integers with small range?
    │       │   ├── Yes → Counting Sort or Radix Sort
    │       │   └── No
    │       │       ├── Space is limited?
    │       │       │   ├── Yes → Quick Sort or Heap Sort
    │       │       │   └── No → Merge Sort
    │       │       └── Need guaranteed O(n log n)?
    │       │           ├── Yes → Heap Sort or Merge Sort
    │       │           └── No → Quick Sort (fastest average)
```

## Common Patterns

1. **"Sort then solve"** - Many problems become easier after sorting
2. **"Two pointers after sort"** - Sorted arrays enable two-pointer techniques
3. **"Custom comparator"** - Define ordering for complex objects
4. **"Partial sort / Top K"** - Use quick select or heap for efficiency
5. **"Stability matters"** - When equal elements must maintain relative order

## Next Steps

After completing this section, you're ready to move on to:
- [Searching](../12-searching/README.md) - Binary search requires sorted input
- [Two Pointers](../02-arrays/03-two-pointers.md) - Efficient patterns on sorted arrays
- [Interview Patterns](../20-interview-patterns/README.md) - Apply sorting in problem-solving
