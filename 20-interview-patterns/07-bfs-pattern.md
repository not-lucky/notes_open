# BFS Pattern

## Overview

Breadth-First Search (BFS) explores a graph or tree level by level, visiting all nodes at the current depth before moving to nodes at the next depth. It uses a queue to maintain the order of exploration.

BFS is optimal for finding the shortest path in unweighted graphs because it explores nodes in order of their distance from the source. This property makes it the go-to algorithm for problems involving minimum steps, levels, or shortest distances.

BFS is fundamental for graph and tree interviews. It appears in level-order traversal, shortest path problems, and scenarios where you need to process nodes by their distance from a starting point.

## Time and Space Complexity

| Application | Time | Space | Notes |
|-------------|------|-------|-------|
| Graph traversal | O(V + E) | O(V) | V vertices, E edges |
| Tree level order | O(n) | O(w) | w = max width of tree |
| Grid traversal | O(R * C) | O(R * C) | R rows, C columns |
| Shortest path | O(V + E) | O(V) | Unweighted graphs only |

**Analysis:**
- Time is O(V + E) because each vertex and edge is visited once
- Space is O(V) for the queue in worst case (all nodes at same level)
- For trees, space can be O(w) where w is maximum width

## Key Concepts

### Queue-Based Exploration
Use a queue (FIFO) to process nodes in order of discovery. Enqueue starting node, then repeatedly dequeue, process, and enqueue neighbors.

### Level-by-Level Processing
To track levels explicitly, process all nodes in the queue at once (the current level) before moving to nodes added during that iteration (the next level).

### Visited Tracking
Mark nodes as visited when enqueuing (not when dequeuing) to prevent adding the same node multiple times and ensure shortest path property.

## Implementation

```python
from collections import deque


def level_order_traversal(root) -> list[list[int]]:
    """
    Return nodes grouped by level (level-order traversal).

    Args:
        root: Root of binary tree

    Returns:
        List of levels, each level is a list of values

    Example:
        >>> #     3
        >>> #    / \
        >>> #   9  20
        >>> #     /  \
        >>> #    15   7
        >>> level_order_traversal(root)
        [[3], [9, 20], [15, 7]]
    """
    if not root:
        return []

    result = []
    queue = deque([root])

    while queue:
        level_size = len(queue)
        current_level = []

        for _ in range(level_size):
            node = queue.popleft()
            current_level.append(node.val)

            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)

        result.append(current_level)

    return result


def shortest_path_binary_matrix(grid: list[list[int]]) -> int:
    """
    Find shortest path from top-left to bottom-right in binary grid.
    Can move in 8 directions. 0 = passable, 1 = blocked.

    Args:
        grid: Binary grid

    Returns:
        Length of shortest path, or -1 if no path

    Example:
        >>> grid = [[0,0,0],[1,1,0],[1,1,0]]
        >>> shortest_path_binary_matrix(grid)
        4
    """
    if not grid or grid[0][0] == 1 or grid[-1][-1] == 1:
        return -1

    n = len(grid)
    if n == 1:
        return 1

    # 8 directions: horizontal, vertical, diagonal
    directions = [
        (-1, -1), (-1, 0), (-1, 1),
        (0, -1),           (0, 1),
        (1, -1),  (1, 0),  (1, 1)
    ]

    queue = deque([(0, 0, 1)])  # (row, col, distance)
    grid[0][0] = 1  # Mark as visited

    while queue:
        row, col, dist = queue.popleft()

        for dr, dc in directions:
            new_row, new_col = row + dr, col + dc

            if 0 <= new_row < n and 0 <= new_col < n and grid[new_row][new_col] == 0:
                if new_row == n - 1 and new_col == n - 1:
                    return dist + 1

                grid[new_row][new_col] = 1  # Mark visited
                queue.append((new_row, new_col, dist + 1))

    return -1
```

### Variations

```python
def min_depth_binary_tree(root) -> int:
    """Find minimum depth of binary tree (BFS finds it first)."""
    if not root:
        return 0

    queue = deque([(root, 1)])

    while queue:
        node, depth = queue.popleft()

        # First leaf node found - this is minimum depth
        if not node.left and not node.right:
            return depth

        if node.left:
            queue.append((node.left, depth + 1))
        if node.right:
            queue.append((node.right, depth + 1))

    return 0


def word_ladder(begin: str, end: str, word_list: list[str]) -> int:
    """Find shortest transformation sequence length."""
    word_set = set(word_list)
    if end not in word_set:
        return 0

    queue = deque([(begin, 1)])
    visited = {begin}

    while queue:
        word, length = queue.popleft()

        if word == end:
            return length

        # Try all single-character changes
        for i in range(len(word)):
            for c in 'abcdefghijklmnopqrstuvwxyz':
                new_word = word[:i] + c + word[i+1:]

                if new_word in word_set and new_word not in visited:
                    visited.add(new_word)
                    queue.append((new_word, length + 1))

    return 0


def rotting_oranges(grid: list[list[int]]) -> int:
    """
    Multi-source BFS: all rotten oranges spread simultaneously.
    0 = empty, 1 = fresh, 2 = rotten
    """
    rows, cols = len(grid), len(grid[0])
    queue = deque()
    fresh = 0

    # Find all rotten oranges (multiple sources) and count fresh
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 2:
                queue.append((r, c, 0))
            elif grid[r][c] == 1:
                fresh += 1

    if fresh == 0:
        return 0

    directions = [(0, 1), (0, -1), (1, 0), (-1, 0)]
    minutes = 0

    while queue:
        r, c, minutes = queue.popleft()

        for dr, dc in directions:
            nr, nc = r + dr, c + dc

            if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == 1:
                grid[nr][nc] = 2  # Make rotten
                fresh -= 1
                queue.append((nr, nc, minutes + 1))

    return minutes if fresh == 0 else -1


def zigzag_level_order(root) -> list[list[int]]:
    """Level order but alternating direction each level."""
    if not root:
        return []

    result = []
    queue = deque([root])
    left_to_right = True

    while queue:
        level_size = len(queue)
        level = deque()

        for _ in range(level_size):
            node = queue.popleft()

            if left_to_right:
                level.append(node.val)
            else:
                level.appendleft(node.val)

            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)

        result.append(list(level))
        left_to_right = not left_to_right

    return result
```

## Common Patterns

### Pattern 1: Level-Order Tree Traversal
**When to use:** Need nodes grouped by level, or process level-by-level

**Approach:**
1. Initialize queue with root
2. Process all nodes in queue (current level)
3. Add their children (next level)
4. Repeat until queue empty

**Example problems:** Level Order Traversal, Zigzag Level Order, Average of Levels

### Pattern 2: Shortest Path in Unweighted Graph
**When to use:** Find minimum steps/distance in unweighted graph or grid

**Approach:**
1. Start from source, track distance
2. Process nodes in BFS order
3. First time reaching target is shortest path
4. Mark visited when enqueuing

**Example problems:** Shortest Path in Binary Matrix, Word Ladder, Open the Lock

### Pattern 3: Multi-Source BFS
**When to use:** Multiple starting points spreading simultaneously

**Approach:**
1. Add all sources to queue initially
2. Process normally - all sources spread at same "speed"
3. First to reach any point is closest source

**Example problems:** Rotting Oranges, Walls and Gates, As Far from Land as Possible

### Pattern 4: BFS with State
**When to use:** State includes more than just position (keys held, health remaining, etc.)

**Approach:**
1. Track full state in queue entries and visited set
2. Same position with different state is different node
3. Expand state space as needed

**Example problems:** Shortest Path to Get All Keys, Open the Lock

## Interview Tips

### Questions to Ask the Interviewer
- Is the graph weighted? (BFS only works for unweighted)
- Can we modify the input (for visited tracking)?
- What's the graph representation? (Adjacency list vs matrix)
- Are there multiple sources or destinations?

### Common Mistakes to Avoid
- Marking visited when dequeuing instead of enqueuing (causes duplicates)
- Using BFS for weighted graphs (use Dijkstra instead)
- Forgetting to check if start equals end
- Not handling disconnected components

### Optimization Opportunities
- Bi-directional BFS for problems with known start and end
- Early termination when target found
- Use grid itself for visited tracking to save space
- 0-1 BFS for graphs with only 0 and 1 weight edges

### What Interviewers Look For
- Recognition that shortest path + unweighted = BFS
- Correct queue usage and level tracking
- Proper visited handling
- Clean direction/neighbor enumeration

## Corner Cases

- **Empty graph/tree:** Return 0 or empty list
- **Single node:** Already at destination
- **No path exists:** Return -1 or indication
- **Start equals end:** Distance is 0
- **Disconnected components:** Won't reach all nodes from single source
- **Very wide tree:** Queue can be large (but still valid)

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Binary Tree Level Order Traversal | Medium | [LeetCode 102](https://leetcode.com/problems/binary-tree-level-order-traversal) | Basic level order |
| Minimum Depth of Binary Tree | Easy | [LeetCode 111](https://leetcode.com/problems/minimum-depth-of-binary-tree) | BFS finds first |
| Rotting Oranges | Medium | [LeetCode 994](https://leetcode.com/problems/rotting-oranges) | Multi-source BFS |
| Word Ladder | Hard | [LeetCode 127](https://leetcode.com/problems/word-ladder) | Implicit graph |
| Shortest Path in Binary Matrix | Medium | [LeetCode 1091](https://leetcode.com/problems/shortest-path-in-binary-matrix) | 8-directional grid |
| Open the Lock | Medium | [LeetCode 752](https://leetcode.com/problems/open-the-lock) | State-space BFS |
| Shortest Path to Get All Keys | Hard | [LeetCode 864](https://leetcode.com/problems/shortest-path-to-get-all-keys) | BFS with state |

### Recommended Practice Order
1. Start with Level Order Traversal for BFS mechanics
2. Practice Rotting Oranges for multi-source
3. Master Word Ladder for implicit graphs
4. Challenge with Shortest Path to Get All Keys

## Related Topics

- [DFS Pattern](./08-dfs-pattern.md) - Alternative traversal
- [Graphs](../10-graphs/README.md) - Graph fundamentals
- [Trees](../08-trees/README.md) - Tree traversals
- [Queues](../07-queues/README.md) - BFS data structure
