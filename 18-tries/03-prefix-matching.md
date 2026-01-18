# Prefix Matching

## Overview

Prefix matching is where tries truly shine. While a hash map can check if an exact word exists, finding all words that start with a given prefix requires scanning every key. A trie navigates directly to the prefix node and then explores all words branching from that point.

The most common application of prefix matching is **autocomplete** - as users type, the system suggests completions. Search engines, IDEs, mobile keyboards, and command-line tools all use this pattern. The trie efficiently filters the dictionary to words matching what the user has typed so far.

In interviews, prefix matching questions test your ability to extend the basic trie with DFS traversal. You'll need to collect all words under a prefix, often with constraints like "return top K suggestions" or "suggestions in lexicographical order."

## Time and Space Complexity

| Operation | Time | Space |
|-----------|------|-------|
| StartsWith (check) | O(p) | O(1) |
| Get all with prefix | O(p + total chars in results) | O(number of results) |
| Get K suggestions | O(p + k × m) if optimized | O(k) |

*p = prefix length, k = number of results, m = average word length

**Analysis:**
- Finding the prefix node is O(p)
- Collecting all words requires visiting every node under the prefix
- With proper pruning or precomputation, K suggestions can be faster
- Lexicographic order comes free from sorted traversal of children

## Key Concepts

### Navigating to Prefix Node

The first step in any prefix operation is finding the node where the prefix ends:

```python
def _find_prefix_node(self, prefix: str) -> TrieNode:
    node = self.root
    for char in prefix:
        if char not in node.children:
            return None
        node = node.children[char]
    return node
```

If this returns None, no words have the prefix. Otherwise, all words with the prefix are in the subtree rooted at this node.

### DFS Collection

After finding the prefix node, we use DFS to collect all words:

```python
def _collect_words(self, node, path, results):
    if node.is_end:
        results.append(''.join(path))

    for char in sorted(node.children.keys()):  # Sorted for lex order
        path.append(char)
        self._collect_words(node.children[char], path, results)
        path.pop()
```

### Lexicographic Order

Tries naturally support alphabetical ordering. By iterating over children in sorted order, we get results in lexicographic order without additional sorting.

## Implementation

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end = False
        self.word = None  # Store complete word for easy retrieval


class AutocompleteTrie:
    """Trie optimized for autocomplete/prefix matching."""

    def __init__(self):
        self.root = TrieNode()

    def insert(self, word: str) -> None:
        """Insert a word into the trie."""
        node = self.root

        for char in word:
            if char not in node.children:
                node.children[char] = TrieNode()
            node = node.children[char]

        node.is_end = True
        node.word = word  # Store complete word at terminal node

    def search(self, word: str) -> bool:
        """Check if exact word exists."""
        node = self._find_node(word)
        return node is not None and node.is_end

    def starts_with(self, prefix: str) -> bool:
        """Check if any word has this prefix."""
        return self._find_node(prefix) is not None

    def get_all_with_prefix(self, prefix: str) -> list:
        """
        Get all words that start with the given prefix.

        Args:
            prefix: The prefix to match

        Returns:
            List of words starting with prefix, in lexicographic order

        Time: O(p + total chars in results)
        Space: O(number of matching words)
        """
        results = []
        node = self._find_node(prefix)

        if node:
            self._collect_all(node, results)

        return results

    def get_suggestions(self, prefix: str, limit: int = 3) -> list:
        """
        Get up to 'limit' autocomplete suggestions.

        Args:
            prefix: The prefix typed by user
            limit: Maximum number of suggestions

        Returns:
            Up to 'limit' words starting with prefix, lexicographically first

        Time: O(p + limit * average_word_length)
        """
        results = []
        node = self._find_node(prefix)

        if node:
            self._collect_limited(node, results, limit)

        return results

    def _find_node(self, prefix: str) -> TrieNode:
        """Find node at end of prefix path."""
        node = self.root

        for char in prefix:
            if char not in node.children:
                return None
            node = node.children[char]

        return node

    def _collect_all(self, node: TrieNode, results: list) -> None:
        """Collect all words from node's subtree in lex order."""
        if node.is_end:
            results.append(node.word)

        # Iterate in sorted order for lexicographic results
        for char in sorted(node.children.keys()):
            self._collect_all(node.children[char], results)

    def _collect_limited(self, node: TrieNode, results: list, limit: int) -> bool:
        """
        Collect up to 'limit' words, stopping early when limit reached.

        Returns True if limit was reached (to stop recursion).
        """
        if len(results) >= limit:
            return True

        if node.is_end:
            results.append(node.word)
            if len(results) >= limit:
                return True

        for char in sorted(node.children.keys()):
            if self._collect_limited(node.children[char], results, limit):
                return True

        return False
```

### Usage Example

```python
trie = AutocompleteTrie()

# Build dictionary
words = ["app", "apple", "application", "apply", "apt", "bat", "bath", "batman"]
for word in words:
    trie.insert(word)

# Get all words with prefix
print(trie.get_all_with_prefix("app"))
# ['app', 'apple', 'application', 'apply']

print(trie.get_all_with_prefix("ba"))
# ['bat', 'bath', 'batman']

# Get limited suggestions (for autocomplete UI)
print(trie.get_suggestions("app", 3))
# ['app', 'apple', 'application']

print(trie.get_suggestions("b", 2))
# ['bat', 'bath']

# No matches
print(trie.get_all_with_prefix("xyz"))
# []
```

### Variations

#### Suggestions with Frequency/Priority

```python
class TrieNodeWithPriority:
    def __init__(self):
        self.children = {}
        self.is_end = False
        self.word = None
        self.frequency = 0  # Higher = more popular


class PriorityAutocompleteTrie:
    """Autocomplete that prioritizes popular words."""

    def __init__(self):
        self.root = TrieNodeWithPriority()

    def insert(self, word: str, frequency: int = 1) -> None:
        """Insert word with frequency/priority."""
        node = self.root

        for char in word:
            if char not in node.children:
                node.children[char] = TrieNodeWithPriority()
            node = node.children[char]

        node.is_end = True
        node.word = word
        node.frequency = frequency

    def get_top_suggestions(self, prefix: str, k: int = 3) -> list:
        """
        Get top K suggestions by frequency.

        Uses heap to efficiently find top K.
        """
        import heapq

        node = self._find_node(prefix)
        if not node:
            return []

        # Collect all words with their frequencies
        candidates = []
        self._collect_with_freq(node, candidates)

        # Get top K by frequency
        top_k = heapq.nlargest(k, candidates, key=lambda x: x[1])
        return [word for word, freq in top_k]

    def _find_node(self, prefix: str):
        node = self.root
        for char in prefix:
            if char not in node.children:
                return None
            node = node.children[char]
        return node

    def _collect_with_freq(self, node, results):
        if node.is_end:
            results.append((node.word, node.frequency))

        for child in node.children.values():
            self._collect_with_freq(child, results)
```

#### Streaming Autocomplete (Search Suggestions System)

```python
def suggested_products(products: list, searchWord: str) -> list:
    """
    LeetCode 1268: Return top 3 suggestions after each character typed.

    Args:
        products: List of product names
        searchWord: Characters typed by user

    Returns:
        List of lists - suggestions after each character
    """
    # Build trie
    trie = AutocompleteTrie()
    for product in products:
        trie.insert(product)

    results = []
    prefix = ""

    for char in searchWord:
        prefix += char
        suggestions = trie.get_suggestions(prefix, 3)
        results.append(suggestions)

    return results


# Example
products = ["mobile", "mouse", "moneypot", "monitor", "mousepad"]
search_word = "mouse"

result = suggested_products(products, search_word)
# [
#   ['mobile', 'moneypot', 'monitor'],  # 'm'
#   ['mobile', 'moneypot', 'monitor'],  # 'mo'
#   ['mouse', 'mousepad'],              # 'mou'
#   ['mouse', 'mousepad'],              # 'mous'
#   ['mouse', 'mousepad']               # 'mouse'
# ]
```

## Common Patterns

### Pattern 1: Basic Autocomplete

**When to use:** Need to suggest completions as user types

**Approach:**
1. Build trie from dictionary
2. For each prefix, navigate to prefix node
3. DFS to collect all/limited words

**Example problems:** Search Suggestions System, Implement Trie

### Pattern 2: Top K by Frequency

**When to use:** Popular words should appear first

**Approach:**
1. Store frequency at each word's terminal node
2. Collect all candidates with frequencies
3. Use heap to extract top K

**Example problems:** Design Search Autocomplete System

### Pattern 3: Streaming Prefix Queries

**When to use:** Process queries as characters arrive

**Approach:**
1. Build trie once
2. For each new character, extend prefix
3. Query suggestions with current prefix

**Example problems:** Search Suggestions System, Stream of Characters

## Interview Tips

### Questions to Ask the Interviewer

- How many suggestions should we return?
- Should results be sorted by relevance or alphabetically?
- Can the dictionary change after initial build?
- What's the expected dictionary size vs query rate?

### Common Mistakes to Avoid

- Not sorting children for lexicographic order
- Forgetting to check if prefix node exists (no matches case)
- Inefficiently collecting all words when only K needed
- Not storing the complete word at terminal nodes

### Optimization Opportunities

- **Early termination:** Stop DFS when limit reached
- **Pre-sorted children:** Use list of (char, node) sorted at insert time
- **Top-K at each node:** Cache top K completions during insert
- **Compressed paths:** Merge single-child chains

### What Interviewers Look For

- Clean separation of prefix finding and word collection
- Efficient early termination when collecting limited results
- Understanding of lexicographic ordering from sorted traversal
- Ability to extend for frequency-based ranking

## Corner Cases

- **Empty prefix:** Return all words (or handle specially)
- **Prefix not in trie:** Return empty list
- **Prefix is a complete word:** Include it in results
- **Single character prefix:** May match many words
- **Very long prefix:** Should be efficient regardless
- **Limit larger than matches:** Return all available matches

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Search Suggestions System | Medium | [LeetCode 1268](https://leetcode.com/problems/search-suggestions-system/) | Classic autocomplete |
| Design Search Autocomplete | Hard | [LeetCode 642](https://leetcode.com/problems/design-search-autocomplete-system/) | With frequency ranking |
| Longest Word in Dictionary | Medium | [LeetCode 720](https://leetcode.com/problems/longest-word-in-dictionary/) | Build char by char |
| Camelcase Matching | Medium | [LeetCode 1023](https://leetcode.com/problems/camelcase-matching/) | Pattern with lowercase |
| Replace Words | Medium | [LeetCode 648](https://leetcode.com/problems/replace-words/) | Find shortest prefix |

### Recommended Practice Order

1. Start with Search Suggestions System (1268) for core pattern
2. Move to Replace Words (648) for shortest prefix finding
3. Challenge yourself with Design Search Autocomplete (642)

## Related Topics

- [Trie Basics](./01-trie-basics.md) - Foundation for prefix operations
- [Trie Implementation](./02-trie-implementation.md) - Complete trie with all operations
- [Heaps](../09-heaps/README.md) - For top-K selection
- [Sorting](../11-sorting/README.md) - Alternative approach (binary search on sorted list)
