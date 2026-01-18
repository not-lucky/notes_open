# Trie Implementation

## Overview

While basic trie operations (insert, search, startsWith) are relatively straightforward, a production-ready trie implementation needs additional functionality like deletion, word counting, and memory management. This topic covers the complete implementation of a full-featured trie.

The delete operation is particularly interesting because it requires careful handling of shared prefixes. When removing "apple," we can't simply delete all nodes along the path if "app" is also a word. We need to identify which nodes are safe to remove and which are shared with other words.

In interviews, you may be asked to extend a basic trie with operations like counting words with a prefix, finding the shortest unique prefix, or implementing a spell checker. Understanding the complete implementation gives you the flexibility to handle these variations.

## Time and Space Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Insert | O(m) | O(m) |
| Search | O(m) | O(1) |
| StartsWith | O(m) | O(1) |
| Delete | O(m) | O(1) |
| CountWordsWithPrefix | O(m) | O(1) |
| GetAllWords | O(total chars) | O(n × m) |

*m = word length, n = number of words

**Analysis:**
- Delete is O(m) because we traverse the word once and potentially remove nodes
- Actual deletion space is O(1) - we're freeing memory, not allocating
- GetAllWords needs to build result list, hence O(n × m) space

## Key Concepts

### Word Count Tracking

For practical applications, we often need to count:
1. **word_count** - How many words end at this node (handles duplicates)
2. **prefix_count** - How many words pass through this node

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.word_count = 0    # Words ending here
        self.prefix_count = 0  # Words with this prefix
```

### Safe Deletion Strategy

When deleting a word, we need to:
1. Verify the word exists
2. Decrement counts along the path
3. Remove nodes that are no longer needed

A node can be removed if:
- Its `prefix_count` becomes 0 (no words pass through it)
- It has no children

### Memory Management

Two approaches to deletion:
1. **Lazy deletion:** Just mark `word_count = 0`, leave nodes in place
2. **Eager deletion:** Actually remove unused nodes to free memory

Lazy is simpler; eager is more memory-efficient for dynamic dictionaries.

## Implementation

```python
class TrieNode:
    """Enhanced trie node with word and prefix counting."""

    def __init__(self):
        """Initialize an empty node with counters."""
        self.children = {}      # char -> TrieNode
        self.word_count = 0     # Number of words ending at this node
        self.prefix_count = 0   # Number of words with this prefix

    def has_children(self) -> bool:
        """Check if this node has any children."""
        return len(self.children) > 0


class Trie:
    """Full-featured trie with insert, search, delete, and counting."""

    def __init__(self):
        """Initialize the trie with an empty root."""
        self.root = TrieNode()

    def insert(self, word: str) -> None:
        """
        Insert a word into the trie.

        Handles duplicate insertions by incrementing word_count.

        Args:
            word: The string to insert

        Time: O(m) where m is length of word
        """
        node = self.root

        for char in word:
            if char not in node.children:
                node.children[char] = TrieNode()

            node = node.children[char]
            node.prefix_count += 1  # One more word passes through

        node.word_count += 1  # Word ends here

    def search(self, word: str) -> bool:
        """
        Check if a word exists in the trie.

        Args:
            word: The string to search for

        Returns:
            True if word exists (word_count > 0), False otherwise
        """
        node = self._find_node(word)
        return node is not None and node.word_count > 0

    def startsWith(self, prefix: str) -> bool:
        """
        Check if any word starts with the given prefix.

        Args:
            prefix: The prefix to check

        Returns:
            True if any word has this prefix
        """
        node = self._find_node(prefix)
        return node is not None and node.prefix_count > 0

    def countWordsEqualTo(self, word: str) -> int:
        """
        Count how many times a word has been inserted.

        Args:
            word: The word to count

        Returns:
            Number of times the word was inserted
        """
        node = self._find_node(word)
        return node.word_count if node else 0

    def countWordsStartingWith(self, prefix: str) -> int:
        """
        Count words that start with the given prefix.

        Args:
            prefix: The prefix to count

        Returns:
            Number of words with this prefix
        """
        node = self._find_node(prefix)
        return node.prefix_count if node else 0

    def delete(self, word: str) -> bool:
        """
        Delete a word from the trie.

        If word was inserted multiple times, decrements count by 1.
        Removes nodes that are no longer needed.

        Args:
            word: The word to delete

        Returns:
            True if word was deleted, False if word didn't exist

        Time: O(m) where m is length of word
        """
        if not self.search(word):
            return False

        node = self.root
        nodes_to_check = []  # Stack of (parent, char, child)

        for char in word:
            parent = node
            node = node.children[char]
            node.prefix_count -= 1
            nodes_to_check.append((parent, char, node))

        node.word_count -= 1

        # Clean up nodes with no words passing through
        for parent, char, child in reversed(nodes_to_check):
            if child.prefix_count == 0 and child.word_count == 0:
                del parent.children[char]
            else:
                break  # Stop if we hit a node still in use

        return True

    def getAllWords(self) -> list:
        """
        Retrieve all words stored in the trie.

        Returns:
            List of all words in the trie

        Time: O(total characters across all words)
        Space: O(n * m) for the result list
        """
        words = []
        self._collect_words(self.root, [], words)
        return words

    def _find_node(self, prefix: str) -> TrieNode:
        """Find the node at the end of the prefix path."""
        node = self.root

        for char in prefix:
            if char not in node.children:
                return None
            node = node.children[char]

        return node

    def _collect_words(self, node: TrieNode, path: list, words: list) -> None:
        """DFS to collect all words from a node."""
        if node.word_count > 0:
            word = ''.join(path)
            # Add word multiple times if it was inserted multiple times
            for _ in range(node.word_count):
                words.append(word)

        for char, child in node.children.items():
            path.append(char)
            self._collect_words(child, path, words)
            path.pop()
```

### Usage Example

```python
trie = Trie()

# Insert words (including duplicates)
trie.insert("apple")
trie.insert("apple")  # Duplicate
trie.insert("app")
trie.insert("application")
trie.insert("banana")

# Counting operations
print(trie.countWordsEqualTo("apple"))        # 2 (inserted twice)
print(trie.countWordsEqualTo("app"))          # 1
print(trie.countWordsStartingWith("app"))     # 4 (apple x2, app, application)
print(trie.countWordsStartingWith("ban"))     # 1

# Delete operations
trie.delete("apple")
print(trie.countWordsEqualTo("apple"))        # 1 (one left)
print(trie.countWordsStartingWith("app"))     # 3

trie.delete("apple")
print(trie.countWordsEqualTo("apple"))        # 0
print(trie.countWordsStartingWith("appl"))    # 1 (just application)

# Get all words
print(trie.getAllWords())  # ['app', 'application', 'banana']
```

### Variations

#### Lazy Deletion

```python
def delete_lazy(self, word: str) -> bool:
    """Delete by marking only, without removing nodes."""
    node = self._find_node(word)

    if node is None or node.word_count == 0:
        return False

    # Just decrement counts without removing nodes
    current = self.root
    for char in word:
        current = current.children[char]
        current.prefix_count -= 1

    node.word_count -= 1
    return True
```

#### Array-Based Children (Lowercase Only)

```python
class TrieNodeArray:
    """Optimized node using array for lowercase a-z only."""

    def __init__(self):
        self.children = [None] * 26
        self.word_count = 0
        self.prefix_count = 0

    def _index(self, char: str) -> int:
        return ord(char) - ord('a')

    def get_child(self, char: str):
        return self.children[self._index(char)]

    def set_child(self, char: str, node):
        self.children[self._index(char)] = node
```

## Common Patterns

### Pattern 1: Duplicate Handling

**When to use:** Dictionary allows multiple insertions of same word

**Approach:**
1. Use word_count instead of boolean is_end
2. Increment on insert, decrement on delete
3. Word exists if word_count > 0

**Example problems:** Implement Trie II (with counting)

### Pattern 2: Prefix Statistics

**When to use:** Need aggregate information about prefixes

**Approach:**
1. Store prefix_count at each node
2. Update during insert/delete
3. Query returns prefix_count at the node

**Example problems:** Prefix and Suffix Search, Number of Distinct Substrings

### Pattern 3: Undo/Redo Operations

**When to use:** Need to revert insertions or deletions

**Approach:**
1. Store operations in a stack
2. Delete is the undo of insert (and vice versa)
3. Apply reverse operation from stack

**Example problems:** Design data structures with undo

## Interview Tips

### Questions to Ask the Interviewer

- Should the trie support duplicate word insertions?
- Do we need a delete operation?
- What's the expected ratio of insertions to deletions?
- Should we optimize for memory or speed?

### Common Mistakes to Avoid

- Deleting nodes that are shared by other words
- Forgetting to update prefix_count during delete
- Not checking if word exists before deletion
- Off-by-one errors in count tracking

### Optimization Opportunities

- **Lazy deletion:** Simpler, but wastes memory for many deletions
- **Compressed trie:** Merge chains of single children
- **Ternary search tree:** Alternative with better memory for sparse data
- **PATRICIA trie:** Compressed trie with path labels

### What Interviewers Look For

- Correct handling of shared prefixes during deletion
- Understanding of count-based vs boolean-based word tracking
- Clean separation of concerns (_find_node helper)
- Ability to explain trade-offs between approaches

## Corner Cases

- **Delete non-existent word:** Return False, don't modify trie
- **Delete word that is prefix of another:** Remove word marker, keep path
- **Delete word whose prefix is also a word:** Remove only this word's marker
- **Insert same word multiple times:** Should increment count
- **Delete all occurrences:** May need deleteAll() method
- **Empty trie operations:** Search/delete should handle gracefully

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Implement Trie II | Medium | [LeetCode 1804](https://leetcode.com/problems/implement-trie-ii-prefix-tree/) | Counting variant |
| Design Add and Search Words | Medium | [LeetCode 211](https://leetcode.com/problems/design-add-and-search-words-data-structure/) | Wildcard support |
| Replace Words | Medium | [LeetCode 648](https://leetcode.com/problems/replace-words/) | Find shortest prefix |
| Stream of Characters | Hard | [LeetCode 1032](https://leetcode.com/problems/stream-of-characters/) | Reverse trie for suffixes |
| Palindrome Pairs | Hard | [LeetCode 336](https://leetcode.com/problems/palindrome-pairs/) | Trie with reverse strings |

### Recommended Practice Order

1. Start with Implement Trie II (1804) to master counting
2. Move to Replace Words (648) for practical prefix matching
3. Challenge yourself with Stream of Characters (1032)

## Related Topics

- [Trie Basics](./01-trie-basics.md) - Foundation concepts
- [Prefix Matching](./03-prefix-matching.md) - Autocomplete applications
- [Hashing](../04-hashing/README.md) - Alternative for exact match only
- [Trees](../08-trees/README.md) - General tree operations like deletion
