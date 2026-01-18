# Strings

Welcome to the Strings section! Strings are sequences of characters and one of the most commonly tested data structures in coding interviews. Many string problems use similar techniques to arrays, but with unique considerations like immutability and character-based operations.

## What You'll Learn

- **String fundamentals** - Immutability, character operations, memory
- **Manipulation techniques** - Reversal, rotation, transformation
- **Pattern recognition** - Palindromes, anagrams, matching
- **Hashing for strings** - Rolling hash, polynomial hashing
- **Classic interview patterns** - Parentheses, substrings, compression

## Prerequisites

- [Arrays](../02-arrays/README.md) - Many string techniques build on array concepts
- [Fundamentals](../01-fundamentals/README.md) - Understanding of Big-O notation

## Topics

| # | Topic | Description | Key Concepts |
|---|-------|-------------|--------------|
| 01 | [String Basics](./01-string-basics.md) | Immutability, character operations | String creation, indexing, memory |
| 02 | [String Manipulation](./02-string-manipulation.md) | Reversal, rotation, transformation | In-place vs new string, efficiency |
| 03 | [Palindromes](./03-palindromes.md) | Detection, longest palindromic substring | Two pointers, expand around center |
| 04 | [Anagrams](./04-anagrams.md) | Detection, grouping anagrams | Character counting, sorting |
| 05 | [Pattern Matching Intro](./05-pattern-matching-intro.md) | Naive approach, optimization needs | Brute force, when to optimize |
| 06 | [String Hashing](./06-string-hashing.md) | Rolling hash, polynomial hashing | Rabin-Karp, hash collisions |
| 07 | [String Comparison](./07-string-comparison.md) | Lexicographic ordering, custom comparators | Sorting strings, comparison rules |
| 08 | [String Compression](./08-string-compression.md) | Run-length encoding, decompression | Counting consecutive, encoding |
| 09 | [Parentheses Problems](./09-parentheses-problems.md) | Valid parentheses, generation | Stack-based validation, backtracking |
| 10 | [Substring Problems](./10-substring-problems.md) | Longest substring variants | Sliding window, hash maps |

## Learning Path

```
┌─────────────────┐
│  String Basics  │  ← Start here: understand immutability
└────────┬────────┘
         ↓
┌─────────────────────┐
│ String Manipulation │  ← Common operations
└────────┬────────────┘
         ↓
    ┌────┴────┐
    ↓         ↓
┌───────────┐ ┌──────────┐
│Palindromes│ │ Anagrams │  ← Classic interview patterns
└─────┬─────┘ └────┬─────┘
      └──────┬─────┘
             ↓
┌───────────────────────┐
│ Pattern Matching Intro│  ← Search fundamentals
└───────────┬───────────┘
            ↓
┌───────────────────────┐
│   String Hashing      │  ← Efficient pattern matching
└───────────┬───────────┘
            ↓
    ┌───────┴───────┐
    ↓               ↓
┌────────────┐ ┌─────────────┐
│Comparison  │ │Compression  │  ← Ordering and encoding
└──────┬─────┘ └──────┬──────┘
       └──────┬───────┘
              ↓
┌────────────────────────┐
│  Parentheses Problems  │  ← Stack-based string patterns
└───────────┬────────────┘
            ↓
┌────────────────────────┐
│  Substring Problems    │  ← Advanced sliding window
└────────────────────────┘
```

## Why Strings Matter

Strings are crucial for interviews because:

1. **Ubiquitous** - Almost every application processes text
2. **Immutability trap** - Understanding Python string behavior is essential
3. **Pattern overlap** - Two pointers, sliding window, hashing all apply
4. **Real-world relevance** - Parsing, validation, search are common tasks

## Quick Reference

| Technique | When to Use | Time | Space |
|-----------|-------------|------|-------|
| Two Pointers | Palindrome check, reversal | O(n) | O(1) |
| Sliding Window | Substring with constraints | O(n) | O(k) |
| Character Counting | Anagrams, frequency problems | O(n) | O(1)* |
| Hashing | Pattern matching, duplicates | O(n) | O(n) |

*O(1) when alphabet size is fixed (26 letters)

## Common Patterns

1. **"Is it a palindrome?"** → Two pointers from ends
2. **"Find anagrams"** → Character frequency counting
3. **"Longest substring without X"** → Sliding window
4. **"Valid parentheses"** → Stack
5. **"Pattern in text"** → String hashing or KMP

## Next Steps

After completing this section, you're ready to move on to:
- [Hashing](../04-hashing/README.md) - Hash maps for string problems
- [Tries](../18-tries/README.md) - Prefix-based string operations
- [Dynamic Programming](../13-dynamic-programming/README.md) - Edit distance, LCS
