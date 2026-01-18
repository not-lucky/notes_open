# Word Search

## Overview

The Word Search problem asks whether a given word exists in a 2D grid of characters, where the word can be constructed from letters of sequentially adjacent cells (horizontally or vertically). Each cell can only be used once per word. This is a classic grid-based backtracking problem.

Word Search demonstrates backtracking on a 2D grid, combining the exploration pattern of DFS with the state management of backtracking. Unlike tree traversal, grid backtracking requires explicitly marking visited cells to prevent cycles.

This problem is an interview staple that tests your ability to implement recursive grid traversal, manage visited state, and handle boundary conditions. It's also the foundation for more complex problems like Word Search II (finding multiple words using Tries).

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Word Search | O(1) | Variable | O(m×n×4^L) | O(L) |
| Word Search II (Trie) | O(m×n×4^L) | Variable | O(m×n×4^L) | O(sum of word lengths) |

Where m×n is grid size, L is word length.

**Analysis:**
- Start from each of m×n cells
- At each step, up to 4 directions (minus where we came from)
- Maximum path length is L (word length)
- Space is O(L) for recursion stack + visited marking

## Key Concepts

### Grid DFS Pattern

Explore in 4 directions (up, down, left, right) from each cell:
```python
directions = [(0, 1), (0, -1), (1, 0), (-1, 0)]
```

### Marking Visited Cells

Two approaches:
1. **Modify in place**: Change cell to special character (e.g., '#'), restore after
2. **Visited set**: Track (row, col) tuples

In-place modification is more efficient (O(1) vs O(L) space for set).

### Pruning Opportunities

1. **Early termination**: Return True as soon as word found
2. **Character check**: If current cell doesn't match, return immediately
3. **Bounds check**: Skip out-of-bounds positions

## Implementation

```python
def exist(board: list[list[str]], word: str) -> bool:
    """
    Check if word exists in board via adjacent cells.

    Args:
        board: m x n grid of characters
        word: Target word to find

    Returns:
        True if word can be formed

    Example:
        >>> board = [['A','B','C','E'],
        ...          ['S','F','C','S'],
        ...          ['A','D','E','E']]
        >>> exist(board, "ABCCED")
        True
    """
    if not board or not board[0] or not word:
        return False

    rows, cols = len(board), len(board[0])

    def backtrack(r: int, c: int, idx: int) -> bool:
        # Base case: all characters matched
        if idx == len(word):
            return True

        # Bounds check
        if r < 0 or r >= rows or c < 0 or c >= cols:
            return False

        # Character check
        if board[r][c] != word[idx]:
            return False

        # Mark as visited (in-place)
        original = board[r][c]
        board[r][c] = '#'

        # Explore all 4 directions
        found = (
            backtrack(r + 1, c, idx + 1) or
            backtrack(r - 1, c, idx + 1) or
            backtrack(r, c + 1, idx + 1) or
            backtrack(r, c - 1, idx + 1)
        )

        # Restore cell (backtrack)
        board[r][c] = original

        return found

    # Try starting from each cell
    for r in range(rows):
        for c in range(cols):
            if backtrack(r, c, 0):
                return True

    return False


def word_search_path(
    board: list[list[str]],
    word: str
) -> list[tuple[int, int]] | None:
    """
    Find the path forming the word, if it exists.

    Args:
        board: m x n grid of characters
        word: Target word to find

    Returns:
        List of (row, col) coordinates forming the word, or None

    Example:
        >>> word_search_path([['A','B'],['C','D']], "ABC")
        None
        >>> word_search_path([['A','B'],['D','C']], "ABC")
        [(0, 0), (0, 1), (1, 1)]
    """
    if not board or not board[0] or not word:
        return None

    rows, cols = len(board), len(board[0])
    path = []

    def backtrack(r: int, c: int, idx: int) -> bool:
        if idx == len(word):
            return True

        if r < 0 or r >= rows or c < 0 or c >= cols:
            return False

        if board[r][c] != word[idx]:
            return False

        # Add to path
        path.append((r, c))
        original = board[r][c]
        board[r][c] = '#'

        # Explore
        for dr, dc in [(0, 1), (0, -1), (1, 0), (-1, 0)]:
            if backtrack(r + dr, c + dc, idx + 1):
                board[r][c] = original
                return True

        # Backtrack
        path.pop()
        board[r][c] = original
        return False

    for r in range(rows):
        for c in range(cols):
            if backtrack(r, c, 0):
                return path

    return None
```

### Variations

```python
class TrieNode:
    """Trie node for Word Search II."""

    def __init__(self):
        self.children = {}
        self.word = None  # Store complete word at leaf


def find_words(
    board: list[list[str]],
    words: list[str]
) -> list[str]:
    """
    Find all words from the list that exist in the board.
    Uses Trie for efficient multiple word search.

    Args:
        board: m x n grid of characters
        words: List of words to find

    Returns:
        List of words found in board

    Example:
        >>> board = [['o','a','a','n'],
        ...          ['e','t','a','e'],
        ...          ['i','h','k','r'],
        ...          ['i','f','l','v']]
        >>> find_words(board, ["oath", "pea", "eat", "rain"])
        ["oath", "eat"]
    """
    # Build Trie
    root = TrieNode()
    for word in words:
        node = root
        for char in word:
            if char not in node.children:
                node.children[char] = TrieNode()
            node = node.children[char]
        node.word = word

    rows, cols = len(board), len(board[0])
    result = []

    def backtrack(r: int, c: int, node: TrieNode):
        # Bounds and character check
        if r < 0 or r >= rows or c < 0 or c >= cols:
            return

        char = board[r][c]
        if char not in node.children:
            return

        next_node = node.children[char]

        # Check if we found a word
        if next_node.word:
            result.append(next_node.word)
            next_node.word = None  # Prevent duplicates

        # Mark visited
        board[r][c] = '#'

        # Explore all directions
        for dr, dc in [(0, 1), (0, -1), (1, 0), (-1, 0)]:
            backtrack(r + dr, c + dc, next_node)

        # Restore
        board[r][c] = char

        # Optimization: prune empty branches
        if not next_node.children:
            del node.children[char]

    # Start search from each cell
    for r in range(rows):
        for c in range(cols):
            backtrack(r, c, root)

    return result


def word_search_8_directions(
    board: list[list[str]],
    word: str
) -> bool:
    """
    Word search allowing 8 directions (including diagonals).

    Args:
        board: m x n grid
        word: Target word

    Returns:
        True if word exists
    """
    if not board or not word:
        return False

    rows, cols = len(board), len(board[0])
    directions = [
        (0, 1), (0, -1), (1, 0), (-1, 0),  # Cardinal
        (1, 1), (1, -1), (-1, 1), (-1, -1)  # Diagonal
    ]

    def backtrack(r: int, c: int, idx: int) -> bool:
        if idx == len(word):
            return True

        if r < 0 or r >= rows or c < 0 or c >= cols:
            return False

        if board[r][c] != word[idx]:
            return False

        original = board[r][c]
        board[r][c] = '#'

        for dr, dc in directions:
            if backtrack(r + dr, c + dc, idx + 1):
                board[r][c] = original
                return True

        board[r][c] = original
        return False

    for r in range(rows):
        for c in range(cols):
            if backtrack(r, c, 0):
                return True

    return False
```

## Common Patterns

### Pattern 1: Single Word Search
**When to use:** Find if one word exists in grid

**Approach:**
1. Try starting from each cell matching first character
2. DFS in 4 directions
3. Mark visited, restore on backtrack

**Example problems:** Word Search, Boggle

### Pattern 2: Multiple Word Search with Trie
**When to use:** Find multiple words efficiently

**Approach:**
1. Build Trie from word list
2. DFS follows Trie structure
3. Collect words at Trie leaf nodes
4. Prune empty Trie branches

**Example problems:** Word Search II, Boggle with dictionary

### Pattern 3: Path Collection
**When to use:** Need the actual path, not just existence

**Approach:**
1. Maintain path list during backtracking
2. Add position on entry, remove on backtrack
3. Copy path when solution found

**Example problems:** Robot path finding, Maze solving

### Pattern 4: Multi-directional Search
**When to use:** Diagonal or other movement patterns allowed

**Approach:**
1. Define directions array with all valid moves
2. Iterate through directions in backtracking
3. Same visited/restore pattern

**Example problems:** 8-direction word search, Knight's tour

## Interview Tips

### Questions to Ask the Interviewer
- Can we modify the board in place? (Affects space complexity)
- Can the same cell be used twice? (Typically no)
- Only horizontal/vertical, or diagonals too?
- Case sensitive?

### Common Mistakes to Avoid
- **Not restoring visited state**: Must restore cell after backtracking
- **Wrong bounds check order**: Check bounds before accessing board
- **Checking after recursion**: Check character match before exploring
- **Not trying all starting positions**: Word can start anywhere

### Optimization Opportunities
- Use in-place marking instead of visited set
- For Word Search II, prune empty Trie branches
- Check if first/last character exist in board before searching
- Count character frequencies as early pruning

### What Interviewers Look For
- **Clean grid traversal**: Correct bounds checking and direction handling
- **Proper backtracking**: Restore state after exploration
- **Efficiency awareness**: In-place vs extra space trade-offs
- **Extension ability**: Can discuss Trie approach for multiple words

## Corner Cases

- **Empty board:** Return False
- **Empty word:** Return True (or clarify with interviewer)
- **Single cell board:** Check if it matches single-character word
- **Word longer than grid size:** Can't exist, but backtracking handles naturally
- **All same characters:** Ensure visited marking works correctly

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Word Search | Medium | [LeetCode 79](https://leetcode.com/problems/word-search) | Foundation problem |
| Word Search II | Hard | [LeetCode 212](https://leetcode.com/problems/word-search-ii) | Multiple words, use Trie |
| Surrounded Regions | Medium | [LeetCode 130](https://leetcode.com/problems/surrounded-regions) | Grid DFS pattern |
| Number of Islands | Medium | [LeetCode 200](https://leetcode.com/problems/number-of-islands) | Grid DFS counting |
| Pacific Atlantic Water Flow | Medium | [LeetCode 417](https://leetcode.com/problems/pacific-atlantic-water-flow) | Multi-source grid DFS |

### Recommended Practice Order
1. Start with Word Search to master grid backtracking
2. Solve Number of Islands for grid DFS counting
3. Challenge yourself with Word Search II for Trie integration

## Related Topics

- [Backtracking Introduction](./01-backtracking-intro.md) - Core concepts
- [N-Queens](./05-n-queens.md) - Grid constraint satisfaction
- [DFS](../10-graphs/02-dfs.md) - Graph traversal foundation
- [Tries](../18-tries/README.md) - For Word Search II optimization
