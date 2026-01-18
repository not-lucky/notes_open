# BFS with Queues

## Overview

Breadth-First Search (BFS) is a graph traversal algorithm that explores nodes level by level, visiting all neighbors at the current depth before moving to nodes at the next depth level. The queue is the fundamental data structure that enables this behavior: nodes are processed in the order they are discovered.

BFS is essential for finding shortest paths in unweighted graphs, level-order tree traversal, and exploring state spaces layer by layer. Unlike DFS which goes deep first, BFS guarantees that when you first reach a node, you've found the shortest path (in terms of edges) from the source.

In interviews, BFS appears in a wide variety of problems: shortest path questions, tree level-order traversal, island counting, word ladder, and many matrix exploration problems. Mastering the BFS template with queues is crucial for solving these efficiently.

## Time and Space Complexity

| Metric | Complexity | Notes |
|--------|------------|-------|
| Time | O(V + E) | Visit each vertex and edge once |
| Space | O(V) | Queue can hold all vertices in worst case |
| Shortest path | Guaranteed | In unweighted graphs |

For trees:
| Metric | Complexity | Notes |
|--------|------------|-------|
| Time | O(n) | Visit each node once |
| Space | O(w) | w = maximum width of tree |

**Analysis:**
- Each vertex is enqueued and dequeued exactly once: O(V)
- Each edge is examined when exploring neighbors: O(E)
- Queue size depends on graph structure; can be O(V) for wide graphs

## Key Concepts

### Queue Enables Level-Order

The queue's FIFO property ensures nodes are processed in discovery order:

```
Graph:      1 --- 2 --- 5
            |     |
            3 --- 4

BFS from 1:
  Queue: [1]
  Visit 1, add neighbors → Queue: [2, 3]
  Visit 2, add neighbors → Queue: [3, 4, 5]
  Visit 3, add neighbors → Queue: [4, 5, 4*] (4 already visited, skip)
  ...

Order: 1 → 2 → 3 → 4 → 5 (level by level)
```

### Visited Set Prevents Cycles

Without tracking visited nodes, BFS would loop forever in cyclic graphs:

```python
visited = set()
queue = deque([start])
visited.add(start)  # Mark BEFORE enqueueing, not after dequeueing

while queue:
    node = queue.popleft()
    for neighbor in graph[node]:
        if neighbor not in visited:
            visited.add(neighbor)  # Mark immediately
            queue.append(neighbor)
```

### Level Tracking

Two approaches to track levels:

**Approach 1: Process by level size**
```python
level = 0
while queue:
    level_size = len(queue)
    for _ in range(level_size):
        node = queue.popleft()
        # Process node at 'level'
        for neighbor in get_neighbors(node):
            queue.append(neighbor)
    level += 1
```

**Approach 2: Store level with node**
```python
queue = deque([(start, 0)])  # (node, level)
while queue:
    node, level = queue.popleft()
    for neighbor in get_neighbors(node):
        queue.append((neighbor, level + 1))
```

## Implementation

### Basic BFS Template

```python
from collections import deque
from typing import List, Set, Dict


def bfs(graph: Dict[int, List[int]], start: int) -> List[int]:
    """
    Basic BFS traversal of a graph.

    Args:
        graph: Adjacency list representation
        start: Starting node

    Returns:
        List of nodes in BFS order

    Time: O(V + E)
    Space: O(V)

    Example:
        >>> graph = {1: [2, 3], 2: [4], 3: [4], 4: []}
        >>> bfs(graph, 1)
        [1, 2, 3, 4]
    """
    visited: Set[int] = set()
    queue = deque([start])
    visited.add(start)
    result = []

    while queue:
        node = queue.popleft()
        result.append(node)

        for neighbor in graph.get(node, []):
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)

    return result
```

### Shortest Path in Unweighted Graph

```python
from collections import deque
from typing import List, Dict, Optional


def shortest_path(
    graph: Dict[int, List[int]],
    start: int,
    end: int
) -> Optional[List[int]]:
    """
    Find shortest path between start and end in unweighted graph.

    Args:
        graph: Adjacency list representation
        start: Starting node
        end: Target node

    Returns:
        Shortest path as list of nodes, or None if no path exists

    Time: O(V + E)
    Space: O(V)

    Example:
        >>> graph = {1: [2, 3], 2: [4], 3: [4], 4: [5], 5: []}
        >>> shortest_path(graph, 1, 5)
        [1, 2, 4, 5]
    """
    if start == end:
        return [start]

    visited = {start}
    queue = deque([start])
    parent = {start: None}  # Track path

    while queue:
        node = queue.popleft()

        for neighbor in graph.get(node, []):
            if neighbor not in visited:
                visited.add(neighbor)
                parent[neighbor] = node
                queue.append(neighbor)

                if neighbor == end:
                    # Reconstruct path
                    path = []
                    current = end
                    while current is not None:
                        path.append(current)
                        current = parent[current]
                    return path[::-1]

    return None  # No path found
```

### Level-Order Tree Traversal

```python
from collections import deque
from typing import List, Optional


class TreeNode:
    def __init__(self, val: int = 0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


def level_order(root: Optional[TreeNode]) -> List[List[int]]:
    """
    Binary tree level order traversal.

    Returns values grouped by level.

    Args:
        root: Root of binary tree

    Returns:
        List of lists, each containing values at that level

    Time: O(n)
    Space: O(w) where w is maximum width

    Example:
        Tree:     3
               /     \
              9      20
                   /    \
                  15     7

        Output: [[3], [9, 20], [15, 7]]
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
```

### Matrix BFS (Number of Islands)

```python
from collections import deque
from typing import List


def num_islands(grid: List[List[str]]) -> int:
    """
    Count number of islands in a grid.

    An island is surrounded by water and formed by connecting adjacent lands.

    Args:
        grid: 2D grid where '1' is land and '0' is water

    Returns:
        Number of islands

    Time: O(m * n)
    Space: O(min(m, n)) for queue

    Example:
        >>> grid = [
        ...     ["1","1","0","0","0"],
        ...     ["1","1","0","0","0"],
        ...     ["0","0","1","0","0"],
        ...     ["0","0","0","1","1"]
        ... ]
        >>> num_islands(grid)
        3
    """
    if not grid or not grid[0]:
        return 0

    rows, cols = len(grid), len(grid[0])
    count = 0

    def bfs(start_row: int, start_col: int) -> None:
        """BFS to mark all connected land as visited."""
        queue = deque([(start_row, start_col)])
        grid[start_row][start_col] = '0'  # Mark visited

        directions = [(0, 1), (0, -1), (1, 0), (-1, 0)]

        while queue:
            row, col = queue.popleft()

            for dr, dc in directions:
                new_row, new_col = row + dr, col + dc

                if (0 <= new_row < rows and
                    0 <= new_col < cols and
                    grid[new_row][new_col] == '1'):

                    grid[new_row][new_col] = '0'  # Mark before enqueueing
                    queue.append((new_row, new_col))

    for i in range(rows):
        for j in range(cols):
            if grid[i][j] == '1':
                bfs(i, j)
                count += 1

    return count
```

### Multi-Source BFS (Rotting Oranges)

```python
from collections import deque
from typing import List


def oranges_rotting(grid: List[List[int]]) -> int:
    """
    Find minimum time for all oranges to rot.

    0 = empty, 1 = fresh, 2 = rotten
    Rotten oranges spread to adjacent fresh oranges each minute.

    Args:
        grid: 2D grid of oranges

    Returns:
        Minutes until all fresh oranges rot, -1 if impossible

    Time: O(m * n)
    Space: O(m * n)

    Example:
        >>> grid = [[2,1,1],[1,1,0],[0,1,1]]
        >>> oranges_rotting(grid)
        4
    """
    if not grid or not grid[0]:
        return 0

    rows, cols = len(grid), len(grid[0])
    queue = deque()
    fresh_count = 0

    # Initialize: enqueue all rotten oranges (multi-source)
    for i in range(rows):
        for j in range(cols):
            if grid[i][j] == 2:
                queue.append((i, j, 0))  # (row, col, time)
            elif grid[i][j] == 1:
                fresh_count += 1

    if fresh_count == 0:
        return 0

    directions = [(0, 1), (0, -1), (1, 0), (-1, 0)]
    max_time = 0

    while queue:
        row, col, time = queue.popleft()
        max_time = max(max_time, time)

        for dr, dc in directions:
            new_row, new_col = row + dr, col + dc

            if (0 <= new_row < rows and
                0 <= new_col < cols and
                grid[new_row][new_col] == 1):

                grid[new_row][new_col] = 2  # Mark as rotten
                fresh_count -= 1
                queue.append((new_row, new_col, time + 1))

    return max_time if fresh_count == 0 else -1
```

## Common Patterns

### Pattern 1: Standard BFS
**When to use:** Basic graph/tree traversal in level order

**Approach:**
1. Initialize queue with starting node(s)
2. While queue not empty: dequeue, process, enqueue neighbors
3. Track visited to avoid cycles

**Example problems:** Binary Tree Level Order, Graph Traversal

### Pattern 2: Shortest Path BFS
**When to use:** Find minimum steps/distance in unweighted graph

**Approach:**
1. BFS guarantees shortest path in unweighted graphs
2. Track distance or parent pointers
3. Stop when target found

**Example problems:** Word Ladder, Shortest Path in Binary Matrix

### Pattern 3: Multi-Source BFS
**When to use:** Multiple starting points, find distance to nearest source

**Approach:**
1. Enqueue all sources initially
2. BFS spreads from all sources simultaneously
3. First visit to any cell is from nearest source

**Example problems:** Rotting Oranges, 01 Matrix, Walls and Gates

### Pattern 4: State-Space BFS
**When to use:** States with transitions, find minimum transformations

**Approach:**
1. State = configuration (may be complex: tuple, frozenset)
2. Transition = valid state change
3. BFS finds minimum transitions

**Example problems:** Open the Lock, Sliding Puzzle

## Interview Tips

### Questions to Ask the Interviewer
- Is the graph weighted? (If yes, use Dijkstra instead)
- Can the graph have cycles?
- Are we looking for shortest path or just any path?
- What represents a "level" in this problem?

### Common Mistakes to Avoid
- Marking visited when dequeueing instead of enqueueing (causes duplicates)
- Forgetting to check bounds in matrix problems
- Not handling disconnected components
- Using DFS when BFS is needed for shortest path

### Optimization Opportunities
- Bidirectional BFS for source-to-target problems
- Early termination when target found
- For sparse graphs, adjacency list over matrix

### What Interviewers Look For
- Correct BFS template implementation
- Understanding when BFS gives shortest path
- Proper visited handling (mark before enqueue)
- Level tracking when needed

## Corner Cases

- **Empty graph:** Return empty result or 0
- **Single node:** Start equals end, distance is 0
- **Disconnected graph:** BFS only reaches connected component
- **No path exists:** Return -1 or None
- **Self-loops:** Handle with visited set
- **Grid boundaries:** Always check row/col bounds

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Binary Tree Level Order Traversal | Medium | [LeetCode 102](https://leetcode.com/problems/binary-tree-level-order-traversal) | Basic level-order |
| Number of Islands | Medium | [LeetCode 200](https://leetcode.com/problems/number-of-islands) | Matrix BFS |
| Rotting Oranges | Medium | [LeetCode 994](https://leetcode.com/problems/rotting-oranges) | Multi-source BFS |
| Word Ladder | Hard | [LeetCode 127](https://leetcode.com/problems/word-ladder) | State-space BFS |
| Shortest Path in Binary Matrix | Medium | [LeetCode 1091](https://leetcode.com/problems/shortest-path-in-binary-matrix) | 8-directional BFS |

### Recommended Practice Order
1. Start with "Binary Tree Level Order Traversal" for tree BFS
2. Move to "Number of Islands" for matrix BFS
3. Master "Rotting Oranges" for multi-source BFS
4. Challenge with "Word Ladder" for state-space BFS

## Related Topics

- [Queue Basics](./01-queue-basics.md) - Queue fundamentals
- [Trees](../08-trees/README.md) - Tree traversals
- [Graphs](../10-graphs/README.md) - Graph algorithms including BFS
- [Stacks](../06-stacks/README.md) - For DFS comparison
