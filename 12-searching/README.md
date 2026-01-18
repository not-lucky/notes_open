# Searching Algorithms

Searching algorithms are fundamental techniques for finding elements within data structures. This category covers essential search algorithms from simple linear scans to sophisticated binary search variants.

## Topics

| # | Topic | Description | Key Concepts |
|---|-------|-------------|--------------|
| 1 | [Linear Search](./01-linear-search.md) | Simple sequential scan | O(n) scan, unsorted arrays |
| 2 | [Binary Search](./02-binary-search.md) | Classic divide and conquer | O(log n), sorted arrays, templates |
| 3 | [Binary Search Variants](./03-binary-search-variants.md) | First/last occurrence, bounds | Lower/upper bound, bisect |
| 4 | [Binary Search on Answer](./04-binary-search-on-answer.md) | Minimize/maximize problems | Monotonic functions, feasibility |
| 5 | [Rotated Array Search](./05-rotated-array-search.md) | Search in rotated sorted array | Pivot finding, modified binary search |
| 6 | [Ternary Search](./06-ternary-search.md) | Unimodal function optimization | Peak/valley finding |
| 7 | [Exponential Search](./07-exponential-search.md) | Unbounded array search | Range doubling, infinite lists |
| 8 | [Interpolation Search](./08-interpolation-search.md) | Uniform distribution search | Position estimation, O(log log n) |

## Learning Path

1. **Start with fundamentals**: Begin with Linear Search to understand basic scanning
2. **Master binary search**: The classic Binary Search is the foundation for all variants
3. **Learn variants**: Binary Search Variants teach boundary finding patterns
4. **Apply to problems**: Binary Search on Answer shows how to use search for optimization
5. **Special cases**: Rotated Array Search applies binary search to modified arrays
6. **Advanced techniques**: Ternary, Exponential, and Interpolation for specialized scenarios

## Prerequisites

- [Big O Notation](../01-fundamentals/01-big-o-notation.md)
- [Arrays](../02-arrays/01-array-basics.md)
- [Recursion Basics](../01-fundamentals/04-recursion-basics.md)

## Key Takeaways

- **Binary search** reduces O(n) problems to O(log n) when data is sorted
- The **while left < right** vs **while left <= right** distinction is crucial
- **Binary search on answer** transforms optimization problems into decision problems
- Searching is a building block for many complex algorithms

## Interview Frequency

| Company Type | Frequency | Common Problems |
|--------------|-----------|-----------------|
| FAANG | Very High | Binary search variants, rotated arrays |
| Startups | High | Basic binary search, search on answer |
| Finance | High | Interpolation search, binary search |
