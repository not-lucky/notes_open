# Arrays

Welcome to the Arrays section! Arrays are the most fundamental data structure and form the foundation for understanding more complex structures. Mastering array techniques is essential for technical interviews.

## What You'll Learn

- **Array fundamentals** - How arrays work at a low level
- **Two-pointer techniques** - Efficient traversal strategies
- **Sliding window** - Fixed and variable window patterns
- **Common algorithms** - Kadane's, Dutch National Flag, and more
- **Matrix operations** - 2D array traversal patterns

## Prerequisites

- [Fundamentals](../01-fundamentals/README.md) - Understanding of Big-O notation and complexity analysis

## Topics

| # | Topic | Description | Key Concepts |
|---|-------|-------------|--------------|
| 01 | [Array Basics](./01-array-basics.md) | Array fundamentals, indexing, memory layout | Contiguous memory, O(1) access, O(n) search |
| 02 | [Dynamic Arrays](./02-dynamic-arrays.md) | Resizing arrays, amortized analysis | Amortized O(1) append, growth factor |
| 03 | [Two Pointers](./03-two-pointers.md) | Left/right and fast/slow pointer techniques | Opposite direction, same direction |
| 04 | [Sliding Window](./04-sliding-window.md) | Fixed and variable window techniques | Window expansion, contraction |
| 05 | [Prefix Sum](./05-prefix-sum.md) | Cumulative sums for range queries | Precomputation, O(1) range queries |
| 06 | [Kadane's Algorithm](./06-kadanes-algorithm.md) | Maximum subarray problem | Dynamic programming, local vs global max |
| 07 | [Dutch National Flag](./07-dutch-national-flag.md) | Three-way partitioning | Three pointers, in-place sorting |
| 08 | [Matrix Traversal](./08-matrix-traversal.md) | 2D array patterns | Spiral order, diagonal traversal |
| 09 | [Array Rotation](./09-array-rotation.md) | Rotating arrays by k positions | Reversal algorithm, cyclic replacement |
| 10 | [Subarray Problems](./10-subarray-problems.md) | Sum, product, count patterns | Contiguous elements, optimization |
| 11 | [Array Manipulation](./11-array-manipulation.md) | In-place operations, swapping | Rearrangement, partitioning |
| 12 | [Interval Problems](./12-interval-problems.md) | Merge, insert, overlap detection | Sorting by start, greedy merging |

## Learning Path

```
┌─────────────────┐
│  Array Basics   │  ← Start here: understand the fundamentals
└────────┬────────┘
         ↓
┌─────────────────┐
│ Dynamic Arrays  │  ← How arrays grow and resize
└────────┬────────┘
         ↓
    ┌────┴────┐
    ↓         ↓
┌─────────┐ ┌──────────────┐
│Two Ptrs │ │Sliding Window│  ← Core traversal techniques
└────┬────┘ └──────┬───────┘
    ↓              ↓
┌─────────┐ ┌──────────────┐
│Prefix   │ │Kadane's      │  ← Range/subarray techniques
│Sum      │ │Algorithm     │
└────┬────┘ └──────┬───────┘
    └──────┬───────┘
           ↓
┌──────────────────┐
│Dutch Nat'l Flag  │  ← Partitioning techniques
└────────┬─────────┘
         ↓
┌──────────────────┐
│Matrix Traversal  │  ← 2D array patterns
└────────┬─────────┘
         ↓
┌──────────────────┐
│Rotation/Manip    │  ← In-place operations
└────────┬─────────┘
         ↓
┌──────────────────┐
│Subarray/Interval │  ← Advanced patterns
└──────────────────┘
```

## Why Arrays Matter

Arrays are foundational because:

1. **Most frequently asked** - Array problems appear in almost every interview
2. **Building block** - Many data structures are built on arrays (stacks, heaps, hash tables)
3. **Pattern recognition** - Techniques here apply to strings, linked lists, and more
4. **Memory efficiency** - Understanding contiguous memory helps with optimization

## Quick Reference

| Technique | When to Use | Time | Space |
|-----------|-------------|------|-------|
| Two Pointers | Sorted array, pair finding | O(n) | O(1) |
| Sliding Window | Contiguous subarray, substring | O(n) | O(1) |
| Prefix Sum | Range sum queries | O(n) preprocess, O(1) query | O(n) |
| Binary Search | Sorted array lookup | O(log n) | O(1) |

## Common Patterns

1. **"Find pair with sum X"** → Two pointers or hash map
2. **"Maximum/minimum subarray"** → Sliding window or Kadane's
3. **"Range sum queries"** → Prefix sum
4. **"Sort colors/partition"** → Dutch National Flag
5. **"Merge intervals"** → Sort + greedy merge

## Next Steps

After completing this section, you're ready to move on to:
- [Strings](../03-strings/README.md) - Text processing (similar techniques apply)
- [Hashing](../04-hashing/README.md) - Optimize array lookups to O(1)
- [Sorting](../11-sorting/README.md) - Fundamental sorting algorithms
