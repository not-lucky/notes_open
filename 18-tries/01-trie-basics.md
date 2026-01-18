# Trie Basics

## Overview

A **trie** (derived from "retrieval," pronounced "try") is a tree-like data structure used to efficiently store and retrieve strings. Unlike binary search trees where each node contains a complete key, in a trie each node represents a single character, and paths from root to nodes spell out the stored strings.

Tries are particularly powerful when you need to perform prefix-based operations. While a hash map can tell you if a word exists in O(1) average time, finding all words that start with a given prefix requires checking every key. A trie can find all words with a prefix in O(m) time where m is the prefix length, plus the time to collect results.

In interviews, tries appear in problems involving autocomplete systems, spell checkers, word games (like Boggle or Word Search), and IP routing tables. Companies like Google, which deal heavily with search and text prediction, frequently ask trie-related questions.

## Time and Space Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Insert | O(m) | O(m) |
| Search | O(m) | O(1) |
| StartsWith | O(m) | O(1) |

*m = length of the word being inserted/searched

**Analysis:**
- Time is proportional to word length because we traverse one node per character
- Insert space is O(m) in the worst case (new word shares no prefix)
- Search/StartsWith use O(1) extra space (just pointer traversal)
- Total space for n words of average length m: O(n × m) worst case, but often much better due to prefix sharing

## Key Concepts

### TrieNode Structure

Each node in a trie contains:
1. **children** - A mapping from characters to child nodes
2. **is_end** - A boolean marking if this node completes a valid word

```python
class TrieNode:
    def __init__(self):
        self.children = {}  # char -> TrieNode
        self.is_end = False  # True if this node ends a valid word
```

Using a dictionary for children allows:
- O(1) child lookup by character
- Support for any character set (not just a-z)
- Memory efficiency for sparse tries

### The Root Node

The trie always has a root node that represents the empty string. All words are stored as paths from this root. The root itself never has `is_end = True` (unless empty string is a valid word).

```
Root (empty)
├── 'a' -> Node
│   └── 'p' -> Node
│       └── 'p' -> Node (is_end=True for "app")
│           └── 'l' -> Node
│               └── 'e' -> Node (is_end=True for "apple")
└── 'b' -> Node
    └── 'a' -> Node
        └── 't' -> Node (is_end=True for "bat")
```

### Path Representation

Words are represented as paths from root to a node with `is_end = True`:
- The word itself is not stored explicitly at any single node
- Each character transitions from one node to the next
- Multiple words can share the same prefix path

## Implementation

```python
class TrieNode:
    """A node in the trie structure."""

    def __init__(self):
        """Initialize an empty node."""
        self.children = {}  # Maps character to child TrieNode
        self.is_end = False  # True if this node completes a word


class Trie:
    """A trie (prefix tree) for efficient string operations."""

    def __init__(self):
        """Initialize the trie with an empty root node."""
        self.root = TrieNode()

    def insert(self, word: str) -> None:
        """
        Insert a word into the trie.

        Args:
            word: The string to insert

        Time: O(m) where m is length of word
        Space: O(m) worst case for new nodes
        """
        node = self.root

        for char in word:
            # Create child node if it doesn't exist
            if char not in node.children:
                node.children[char] = TrieNode()
            # Move to the child node
            node = node.children[char]

        # Mark the end of the word
        node.is_end = True

    def search(self, word: str) -> bool:
        """
        Check if a word exists in the trie.

        Args:
            word: The string to search for

        Returns:
            True if the exact word exists, False otherwise

        Time: O(m) where m is length of word
        Space: O(1)
        """
        node = self._find_node(word)
        # Word exists only if we found the node AND it's marked as end
        return node is not None and node.is_end

    def startsWith(self, prefix: str) -> bool:
        """
        Check if any word in the trie starts with the given prefix.

        Args:
            prefix: The prefix to search for

        Returns:
            True if any word has this prefix, False otherwise

        Time: O(m) where m is length of prefix
        Space: O(1)
        """
        return self._find_node(prefix) is not None

    def _find_node(self, prefix: str) -> TrieNode:
        """
        Find the node corresponding to the last character of prefix.

        Args:
            prefix: The string path to follow

        Returns:
            The node at the end of the path, or None if path doesn't exist
        """
        node = self.root

        for char in prefix:
            if char not in node.children:
                return None
            node = node.children[char]

        return node
```

### Usage Example

```python
# Create trie and insert words
trie = Trie()
trie.insert("apple")
trie.insert("app")
trie.insert("application")
trie.insert("bat")

# Search operations
print(trie.search("app"))         # True - exact match
print(trie.search("apple"))       # True - exact match
print(trie.search("appl"))        # False - not a complete word
print(trie.search("application")) # True - exact match

# Prefix operations
print(trie.startsWith("app"))     # True - "app", "apple", "application"
print(trie.startsWith("appl"))    # True - "apple", "application"
print(trie.startsWith("b"))       # True - "bat"
print(trie.startsWith("cat"))     # False - no words start with "cat"
```

## Common Patterns

### Pattern 1: Building Word Dictionary

**When to use:** Need to store a dictionary of words for multiple lookups

**Approach:**
1. Create trie and insert all dictionary words
2. Use search() for exact match queries
3. Use startsWith() for prefix queries

**Example problems:** Implement Trie, Design Add and Search Words Data Structure

### Pattern 2: Prefix Counting

**When to use:** Need to count words with a given prefix

**Approach:**
1. Modify TrieNode to include a count field
2. Increment count during insert at each node
3. Return the count at the prefix node

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end = False
        self.prefix_count = 0  # Words passing through this node
```

**Example problems:** Counting Words With a Given Prefix

### Pattern 3: Find All Words with Prefix

**When to use:** Need to retrieve all words starting with a prefix

**Approach:**
1. Navigate to the prefix node
2. DFS from that node to collect all words
3. Reconstruct words by tracking the path

**Example problems:** Autocomplete System, Search Suggestions System

## Interview Tips

### Questions to Ask the Interviewer

- What character set are we dealing with? (lowercase a-z, all ASCII, Unicode?)
- Are there duplicate insertions? Should we handle them specially?
- What's the expected size of the dictionary?
- Do we need case-sensitive or case-insensitive matching?

### Common Mistakes to Avoid

- Forgetting to mark `is_end = True` after insertion
- Confusing search (exact match) with startsWith (prefix match)
- Not handling empty string edge cases
- Using a fixed-size array for children when dictionary suffices

### Optimization Opportunities

- **Array vs Dict for children:** For lowercase a-z only, use `[None] * 26` for O(1) indexing
- **Compressed trie:** Merge single-child chains for memory efficiency
- **Lazy deletion:** Mark deleted instead of restructuring

### What Interviewers Look For

- Understanding the difference between search and startsWith
- Correct TrieNode design with children mapping
- Clean traversal logic in insert and search
- Ability to extend basic trie for problem requirements

## Corner Cases

- **Empty string:** Should empty string be a valid word? Usually no, but clarify
- **Single character:** Should work - creates one child from root
- **Duplicate insertions:** Should be idempotent - second insert does nothing extra
- **Search for non-existent word:** Return False, don't error
- **Prefix is a complete word:** "app" is both a prefix of "apple" and a word itself
- **Case sensitivity:** "App" vs "app" - clarify requirements

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Implement Trie | Medium | [LeetCode 208](https://leetcode.com/problems/implement-trie-prefix-tree/) | Core implementation - start here |
| Design Add and Search Words | Medium | [LeetCode 211](https://leetcode.com/problems/design-add-and-search-words-data-structure/) | Adds wildcard '.' matching |
| Search Suggestions System | Medium | [LeetCode 1268](https://leetcode.com/problems/search-suggestions-system/) | Autocomplete with trie |
| Longest Word in Dictionary | Medium | [LeetCode 720](https://leetcode.com/problems/longest-word-in-dictionary/) | Build word char by char |
| Map Sum Pairs | Medium | [LeetCode 677](https://leetcode.com/problems/map-sum-pairs/) | Trie with values |

### Recommended Practice Order

1. Start with Implement Trie (208) to nail the basic structure
2. Move to Design Add and Search Words (211) to handle wildcards
3. Challenge yourself with Search Suggestions System (1268)

## Related Topics

- [Trees](../08-trees/README.md) - Trie is a specialized tree structure
- [Hashing](../04-hashing/README.md) - Alternative for exact match (but not prefix)
- [Strings](../03-strings/README.md) - String manipulation fundamentals
- [Backtracking](../15-backtracking/README.md) - Often combined with trie for word search
