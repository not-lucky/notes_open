# Tries

Welcome to the Tries section! A trie (pronounced "try") is a tree-like data structure that efficiently stores and retrieves strings, making it ideal for prefix-based operations like autocomplete, spell checking, and word search. Understanding tries is essential for solving string-heavy interview problems efficiently.

## What You'll Learn

- **Trie fundamentals** - TrieNode structure, insert, search, startsWith operations
- **Complete implementation** - Building a full-featured trie with delete operation
- **Prefix matching** - Autocomplete systems and prefix-based retrieval
- **Advanced applications** - Word search in grids, XOR maximum, longest prefix matching

## Prerequisites

- [Trees](../08-trees/README.md) - Understanding tree structures and traversals
- [Hashing](../04-hashing/README.md) - Alternative approaches to string problems
- [Strings](../03-strings/README.md) - String manipulation basics

## Topics

| # | Topic | Description | Key Concepts |
|---|-------|-------------|--------------|
| 01 | [Trie Basics](./01-trie-basics.md) | TrieNode structure, insert, search | Node structure, children dict, end markers |
| 02 | [Trie Implementation](./02-trie-implementation.md) | Complete implementation with delete | Full API, delete operation, memory management |
| 03 | [Prefix Matching](./03-prefix-matching.md) | Autocomplete and startsWith | Prefix search, collecting all words, suggestions |
| 04 | [Word Search II](./04-word-search-ii.md) | Multiple word search with trie | Grid search, backtracking with trie, pruning |
| 05 | [Trie Applications](./05-trie-applications.md) | Advanced trie use cases | XOR maximum, longest prefix, IP routing |

## Learning Path

```
┌─────────────────────────┐
│      Trie Basics        │  ← Start here: understand TrieNode structure
└───────────┬─────────────┘
            ↓
┌─────────────────────────┐
│  Trie Implementation    │  ← Build complete trie with all operations
└───────────┬─────────────┘
            ↓
┌─────────────────────────┐
│    Prefix Matching      │  ← Master autocomplete patterns
└───────────┬─────────────┘
            ↓
┌─────────────────────────┐
│     Word Search II      │  ← Combine trie with backtracking
└───────────┬─────────────┘
            ↓
┌─────────────────────────┐
│   Trie Applications     │  ← Advanced problems: XOR, IP routing
└─────────────────────────┘
```

## Why Tries Matter

Tries are crucial for interviews because:

1. **Prefix Operations** - O(m) time for prefix search where m is prefix length
2. **Space Efficiency** - Shares common prefixes, saving space for similar strings
3. **Specialized Tool** - Perfect for autocomplete, spell check, word games
4. **Google Favorite** - Commonly asked at companies dealing with search

## Quick Reference

| Operation | Time | Space |
|-----------|------|-------|
| Insert | O(m) | O(m) |
| Search | O(m) | O(1) |
| StartsWith | O(m) | O(1) |
| Delete | O(m) | O(1) |
| Autocomplete | O(m + k) | O(k) |

*m = length of word, k = number of matching results

## Trie vs Hash-Based Approaches

| Aspect | Trie | Hash Map |
|--------|------|----------|
| Exact search | O(m) | O(m) average |
| Prefix search | O(m) + iteration | O(n) - check all |
| Space | Shared prefixes | Each word stored |
| Alphabetical order | Natural | Requires sorting |
| Memory overhead | Pointer per char | Hash overhead |

**Use Trie when:** Prefix operations are needed, alphabetical ordering matters
**Use Hash Map when:** Only exact match needed, memory is critical

## Common Patterns

1. **"Find all words with prefix"** → Trie prefix search + DFS
2. **"Autocomplete suggestions"** → Trie with frequency counts
3. **"Search words in grid"** → Trie + backtracking (Word Search II)
4. **"Maximum XOR"** → Binary trie for bit manipulation
5. **"Longest common prefix"** → Trie traversal until branch

## Next Steps

After completing this section, you're ready to move on to:
- [Advanced Data Structures](../19-advanced-data-structures/README.md) - More specialized structures
- [Interview Patterns](../20-interview-patterns/README.md) - Pattern recognition strategies
