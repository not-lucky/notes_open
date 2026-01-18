# Word Search II

## Overview

Word Search II is a classic hard problem that combines tries with backtracking. Given a 2D grid of characters and a list of words, find all words from the list that exist in the grid. Words can be formed by connecting adjacent cells (horizontally or vertically), and each cell can only be used once per word.

The naive approach would apply Word Search I (backtracking) for each word, giving O(n × m^2 × 4^L) where n is number of words, m is grid size, and L is word length. Using a trie reduces this to O(m^2 × 4^L) by searching for all words simultaneously - we traverse the grid once and check against all words via the trie.

This problem appears frequently in interviews at companies like Google, Facebook, and Amazon because it tests multiple skills: trie construction, backtracking, optimization thinking, and the ability to combine data structures with algorithms.

## Time and Space Complexity

| Approach | Time | Space |
|----------|------|-------|
| Naive (per word) | O(n × m^2 × 4^L) | O(L) |
| Trie + Backtracking | O(m^2 × 4^L) | O(n × L) for trie |

*n = number of words, m = grid dimension, L = max word length

**Analysis:**
- Trie eliminates redundant prefix exploration
- Backtracking explores at most 4 directions from each cell
- Early termination when trie path doesn't exist
- Space is dominated by the trie storing all words

## Key Concepts

### Trie as Search Accelerator

Instead of searching for each word separately:
1. Build a trie containing all target words
2. Start DFS from every grid cell
3. At each step, check if path exists in trie
4. If we reach a complete word in trie, record it
5. Prune branches when trie path doesn't exist

### Backtracking on Grid

Standard grid DFS with marking:
1. Mark current cell as visited (modify temporarily)
2. Explore all 4 directions
3. Unmark cell after exploring (backtrack)

### Pruning Optimization

Key optimization: remove words from trie after finding them:
1. When a word is found, mark it as used
2. If a trie branch has no more words, prune it
3. Prevents finding duplicate results
4. Speeds up subsequent searches

## Implementation

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.word = None  # Store complete word at end node


class Solution:
    def findWords(self, board: list[list[str]], words: list[str]) -> list[str]:
        """
        Find all words from the list that exist in the grid.

        Args:
            board: 2D grid of characters
            words: List of words to find

        Returns:
            List of words found in the grid

        Time: O(m^2 × 4^L) where m=grid size, L=max word length
        Space: O(n × L) for trie where n=number of words
        """
        # Build trie from word list
        root = TrieNode()
        for word in words:
            node = root
            for char in word:
                if char not in node.children:
                    node.children[char] = TrieNode()
                node = node.children[char]
            node.word = word  # Mark end with the complete word

        rows, cols = len(board), len(board[0])
        result = []

        def backtrack(row: int, col: int, parent: TrieNode) -> None:
            """DFS from (row, col) following trie paths."""
            char = board[row][col]

            # Check if this character continues a valid path
            if char not in parent.children:
                return

            node = parent.children[char]

            # Found a complete word
            if node.word is not None:
                result.append(node.word)
                node.word = None  # Mark as found to avoid duplicates

            # Mark cell as visited
            board[row][col] = '#'

            # Explore 4 directions
            for dr, dc in [(0, 1), (0, -1), (1, 0), (-1, 0)]:
                new_row, new_col = row + dr, col + dc

                if (0 <= new_row < rows and
                    0 <= new_col < cols and
                    board[new_row][new_col] != '#'):
                    backtrack(new_row, new_col, node)

            # Restore cell (backtrack)
            board[row][col] = char

            # Optimization: prune empty branches
            if not node.children:
                del parent.children[char]

        # Start backtracking from every cell
        for row in range(rows):
            for col in range(cols):
                if board[row][col] in root.children:
                    backtrack(row, col, root)

        return result
```

### Usage Example

```python
board = [
    ['o', 'a', 'a', 'n'],
    ['e', 't', 'a', 'e'],
    ['i', 'h', 'k', 'r'],
    ['i', 'f', 'l', 'v']
]
words = ["oath", "pea", "eat", "rain"]

solution = Solution()
result = solution.findWords(board, words)
print(result)  # ['oath', 'eat']
```

### Step-by-Step Trace

For word "oath" in the grid above:
1. Start at (0,0) = 'o', trie has path for 'o'
2. Move to (1,0) = 'e'? No, "oe" not in trie paths
3. Move to (0,1) = 'a', trie has path "oa"
4. Move to (1,1) = 't', trie has path "oat"
5. Move to (1,0) = 'e'? No, "oate" not valid
6. Move to (2,1) = 'h', trie has "oath" with word marker
7. Found "oath"!

### Variations

#### Without In-Place Modification

```python
def findWords(self, board: list[list[str]], words: list[str]) -> list[str]:
    """Version using visited set instead of modifying board."""

    # Build trie (same as before)
    root = self._build_trie(words)

    rows, cols = len(board), len(board[0])
    result = []

    def backtrack(row, col, node, visited):
        char = board[row][col]

        if char not in node.children:
            return

        child = node.children[char]

        if child.word:
            result.append(child.word)
            child.word = None

        # Add to visited set
        visited.add((row, col))

        for dr, dc in [(0, 1), (0, -1), (1, 0), (-1, 0)]:
            nr, nc = row + dr, col + dc

            if (0 <= nr < rows and
                0 <= nc < cols and
                (nr, nc) not in visited):
                backtrack(nr, nc, child, visited)

        # Remove from visited (backtrack)
        visited.remove((row, col))

    for row in range(rows):
        for col in range(cols):
            backtrack(row, col, root, set())

    return result
```

#### Early Termination When All Words Found

```python
def findWords(self, board, words):
    """Stop early if all words are found."""
    root = self._build_trie(words)
    result = []
    words_remaining = len(words)

    def backtrack(row, col, node):
        nonlocal words_remaining

        if words_remaining == 0:
            return

        char = board[row][col]
        if char not in node.children:
            return

        child = node.children[char]

        if child.word:
            result.append(child.word)
            child.word = None
            words_remaining -= 1

        board[row][col] = '#'

        for dr, dc in [(0, 1), (0, -1), (1, 0), (-1, 0)]:
            nr, nc = row + dr, col + dc
            if (0 <= nr < len(board) and
                0 <= nc < len(board[0]) and
                board[nr][nc] != '#'):
                backtrack(nr, nc, child)

        board[row][col] = char

        if not child.children:
            del node.children[char]

    for row in range(len(board)):
        for col in range(len(board[0])):
            if words_remaining == 0:
                break
            if board[row][col] in root.children:
                backtrack(row, col, root)

    return result
```

## Common Patterns

### Pattern 1: Multi-Word Grid Search

**When to use:** Finding multiple words in a grid simultaneously

**Approach:**
1. Build trie from all words
2. DFS from each cell with trie guiding the search
3. Record complete words when found

**Example problems:** Word Search II

### Pattern 2: Trie-Guided Backtracking

**When to use:** Exploring paths that must match a dictionary

**Approach:**
1. Use trie to validate each step
2. Prune immediately when path doesn't exist
3. Eliminates most invalid explorations

**Example problems:** Boggle solver, Word Break with backtracking

### Pattern 3: Dynamic Trie Pruning

**When to use:** Avoid finding same word twice

**Approach:**
1. Remove word marker after finding
2. Remove empty branches after exploration
3. Trie shrinks as words are found

**Example problems:** Word Search II optimization

## Interview Tips

### Questions to Ask the Interviewer

- Can words overlap (share cells in different words)?
- Can the same word appear multiple times in the grid?
- Are all words guaranteed to be findable?
- Can words be found multiple times (should we return all or unique)?

### Common Mistakes to Avoid

- Forgetting to restore the cell after backtracking
- Not handling the case where a word is a prefix of another
- Missing the trie branch pruning optimization
- Using global visited set instead of per-path tracking

### Optimization Opportunities

- **Trie pruning:** Remove empty branches to speed future searches
- **Character frequency:** Skip starting cells that can't begin any word
- **Early termination:** Stop when all words found
- **Grid preprocessing:** Check if words can exist (character availability)

### What Interviewers Look For

- Understanding why trie is better than per-word search
- Correct backtracking with state restoration
- Awareness of optimizations and their trade-offs
- Clean code structure separating trie building from search

## Corner Cases

- **Single cell grid:** May still form a one-letter word
- **Single word:** Should still use trie (or acknowledge simpler approach)
- **Overlapping words:** "eat" and "tea" sharing cells - both should be found
- **Word is prefix of another:** "app" and "apple" - finding "app" shouldn't prevent finding "apple"
- **All words share prefix:** Trie compresses shared prefix efficiently
- **No words found:** Return empty list

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Word Search II | Hard | [LeetCode 212](https://leetcode.com/problems/word-search-ii/) | The classic problem |
| Word Search | Medium | [LeetCode 79](https://leetcode.com/problems/word-search/) | Single word version |
| Boggle Game | Hard | [Similar concept](https://www.geeksforgeeks.org/boggle-find-possible-words-board-characters/) | Find all valid words |
| Stream of Characters | Hard | [LeetCode 1032](https://leetcode.com/problems/stream-of-characters/) | Streaming with suffix |
| Design Add and Search Words | Medium | [LeetCode 211](https://leetcode.com/problems/design-add-and-search-words-data-structure/) | Wildcard matching |

### Recommended Practice Order

1. Start with Word Search (79) to master grid backtracking
2. Move to Word Search II (212) to combine with trie
3. Challenge yourself with Stream of Characters (1032)

## Related Topics

- [Trie Basics](./01-trie-basics.md) - Foundation for this problem
- [Backtracking](../15-backtracking/README.md) - Grid exploration technique
- [Graphs](../10-graphs/README.md) - DFS on grid as graph
- [Recursion](../01-fundamentals/04-recursion-basics.md) - Recursive backtracking
