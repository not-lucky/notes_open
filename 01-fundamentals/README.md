# Fundamentals

Welcome to the Fundamentals section! This is the starting point for your DSA journey. Before diving into specific data structures and algorithms, you need to understand how we measure and compare their efficiency.

## What You'll Learn

- **Big-O Notation** - The language we use to describe algorithm efficiency
- **Time Complexity** - How to analyze how long an algorithm takes
- **Space Complexity** - How to analyze how much memory an algorithm uses
- **Recursion Basics** - The foundation for many advanced algorithms

## Prerequisites

None! This is where everyone starts.

## Topics

| # | Topic | Description | Key Concepts |
|---|-------|-------------|--------------|
| 01 | [Big-O Notation](./01-big-o-notation.md) | Understanding algorithm efficiency notation | O(1), O(log n), O(n), O(n log n), O(n²), O(2^n) |
| 02 | [Time Complexity](./02-time-complexity.md) | Analyzing how runtime grows with input | Best/average/worst case, amortized analysis |
| 03 | [Space Complexity](./03-space-complexity.md) | Analyzing memory usage | Auxiliary space, total space, recursion stack |
| 04 | [Recursion Basics](./04-recursion-basics.md) | Foundation of recursive thinking | Base case, recursive case, call stack, memoization |

## Learning Path

```
┌─────────────────┐
│  Big-O Notation │  ← Start here: learn the language
└────────┬────────┘
         ↓
┌─────────────────┐
│ Time Complexity │  ← Apply it to runtime analysis
└────────┬────────┘
         ↓
┌──────────────────┐
│ Space Complexity │  ← Extend to memory analysis
└────────┬─────────┘
         ↓
┌──────────────────┐
│ Recursion Basics │  ← Apply both to recursive functions
└──────────────────┘
```

## Why These Topics Matter

Understanding these fundamentals is crucial because:

1. **Interview communication** - You'll discuss complexity in every technical interview
2. **Algorithm comparison** - You need to choose the right approach for each problem
3. **Optimization** - Knowing where bottlenecks occur helps you improve solutions
4. **Foundation for everything else** - Every topic in this guide builds on these concepts

## Quick Reference

| Complexity | Name | Example | Growth |
|------------|------|---------|--------|
| O(1) | Constant | Array access | Instant |
| O(log n) | Logarithmic | Binary search | Very slow |
| O(n) | Linear | Single loop | Proportional |
| O(n log n) | Linearithmic | Merge sort | Moderate |
| O(n²) | Quadratic | Nested loops | Fast |
| O(2^n) | Exponential | Subsets | Explosive |

## Next Steps

After completing this section, you're ready to move on to:
- [Arrays](../02-arrays/README.md) - The most fundamental data structure
- [Strings](../03-strings/README.md) - Text processing techniques
