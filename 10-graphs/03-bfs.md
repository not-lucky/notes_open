# Breadth-First Search (BFS)

## Overview

Breadth-First Search (BFS) is a graph traversal algorithm that explores vertices level by level, visiting all neighbors of a vertex before moving to the next level. It uses a **queue** to maintain the order of exploration, ensuring that closer vertices are visited before farther ones.

BFS is the go-to algorithm for finding the **shortest path in unweighted graphs**. Because it explores nodes in order of distance from the source, the first time it reaches a target, that path is guaranteed to be the shortest (in terms of number of edges).

BFS appears in many interview problems: shortest path in grids, minimum operations, level-order traversal, and multi-source shortest path. Understanding BFS deeply is essential for success in technical interviews.

## Time and Space Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Traverse all vertices | O(V + E) | O(V) |
| Find shortest path (unweighted) | O(V + E) | O(V) |
| Check connectivity | O(V + E) | O(V) |

**Analysis:**
- Each vertex is visited once: O(V)
- Each edge is checked once: O(E)
- Queue can hold at most O(V) vertices
- Visited set uses O(V) space

## Key Concepts

### Level-by-Level Exploration

BFS explores in "waves" radiating outward from the source:

```
Level 0: [A]           (start)
Level 1: [B, C]        (neighbors of A)
Level 2: [D, E, F]     (neighbors of B, C not yet visited)
Level 3: [G]           (neighbors of D, E, F not yet visited)

    A
   / \
  B   C
 / \   \
D   E   F
     \
      G
```

### Queue-Based Processing

The queue ensures FIFO (First-In-First-Out) order:
1. Start by adding source to queue
2. Remove front of queue, process it
3. Add all unvisited neighbors to back of queue
4. Repeat until queue is empty

### Shortest Path Property

In unweighted graphs, BFS finds shortest paths because:
- First time we reach a vertex, we're using minimum edges
- All paths of length k are explored before paths of length k+1
- No shorter path can be found later

### Visited Tracking

We must track visited vertices to:
- Avoid infinite loops in cyclic graphs
- Ensure O(V + E) time complexity
- Mark vertices when adding to queue (not when processing)

## Implementation

```python
from collections import deque
from typing import List, Dict, Set, Optional

def bfs_traversal(graph: Dict[int, List[int]], start: int) -> List[int]:
    """
    BFS traversal of a graph.

    Args:
        graph: Adjacency list representation
        start: Starting vertex

    Returns:
        List of vertices in BFS order

    Time: O(V + E)
    Space: O(V)
    """
    visited = {start}
    queue = deque([start])
    order = []

    while queue:
        vertex = queue.popleft()
        order.append(vertex)

        for neighbor in graph[vertex]:
            if neighbor not in visited:
                visited.add(neighbor)  # Mark when adding to queue
                queue.append(neighbor)

    return order


def bfs_shortest_path(
    graph: Dict[int, List[int]],
    start: int,
    end: int
) -> List[int]:
    """
    Find shortest path between two vertices using BFS.

    Args:
        graph: Adjacency list representation
        start: Starting vertex
        end: Target vertex

    Returns:
        List representing the path, or empty list if no path exists

    Time: O(V + E)
    Space: O(V)
    """
    if start == end:
        return [start]

    visited = {start}
    queue = deque([start])
    parent = {start: None}  # Track path

    while queue:
        vertex = queue.popleft()

        for neighbor in graph[vertex]:
            if neighbor not in visited:
                visited.add(neighbor)
                parent[neighbor] = vertex
                queue.append(neighbor)

                if neighbor == end:
                    # Reconstruct path
                    path = []
                    current = end
                    while current is not None:
                        path.append(current)
                        current = parent[current]
                    return path[::-1]

    return []  # No path found


def bfs_shortest_distance(
    graph: Dict[int, List[int]],
    start: int,
    end: int
) -> int:
    """
    Find shortest distance (number of edges) between two vertices.

    Returns:
        Distance, or -1 if no path exists
    """
    if start == end:
        return 0

    visited = {start}
    queue = deque([(start, 0)])  # (vertex, distance)

    while queue:
        vertex, dist = queue.popleft()

        for neighbor in graph[vertex]:
            if neighbor not in visited:
                if neighbor == end:
                    return dist + 1
                visited.add(neighbor)
                queue.append((neighbor, dist + 1))

    return -1


def bfs_all_distances(
    graph: Dict[int, List[int]],
    start: int
) -> Dict[int, int]:
    """
    Find distances from start to all reachable vertices.

    Returns:
        Dictionary mapping vertex to its distance from start
    """
    distances = {start: 0}
    queue = deque([start])

    while queue:
        vertex = queue.popleft()

        for neighbor in graph[vertex]:
            if neighbor not in distances:
                distances[neighbor] = distances[vertex] + 1
                queue.append(neighbor)

    return distances


# Example usage
if __name__ == "__main__":
    from collections import defaultdict

    # Build graph
    edges = [(0, 1), (0, 2), (1, 3), (2, 3), (3, 4)]
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    print(f"BFS order from 0: {bfs_traversal(graph, 0)}")
    print(f"Shortest path 0 to 4: {bfs_shortest_path(graph, 0, 4)}")
    print(f"Distance 0 to 4: {bfs_shortest_distance(graph, 0, 4)}")
    print(f"All distances from 0: {bfs_all_distances(graph, 0)}")
```

### BFS Level-by-Level Template

```python
def bfs_by_levels(graph: Dict[int, List[int]], start: int) -> List[List[int]]:
    """
    BFS returning vertices grouped by level.
    Useful for level-order problems.
    """
    visited = {start}
    queue = deque([start])
    levels = []

    while queue:
        level_size = len(queue)
        current_level = []

        for _ in range(level_size):
            vertex = queue.popleft()
            current_level.append(vertex)

            for neighbor in graph[vertex]:
                if neighbor not in visited:
                    visited.add(neighbor)
                    queue.append(neighbor)

        levels.append(current_level)

    return levels
```

### Multi-Source BFS Template

```python
def multi_source_bfs(
    graph: Dict[int, List[int]],
    sources: List[int]
) -> Dict[int, int]:
    """
    BFS from multiple sources simultaneously.
    Finds minimum distance to any source.
    """
    distances = {s: 0 for s in sources}
    queue = deque(sources)

    while queue:
        vertex = queue.popleft()

        for neighbor in graph[vertex]:
            if neighbor not in distances:
                distances[neighbor] = distances[vertex] + 1
                queue.append(neighbor)

    return distances
```

## Common Patterns

### Pattern 1: Grid BFS
**When to use:** Finding shortest path in 2D grid.

**Approach:**
```python
def grid_bfs(grid: List[List[int]], start: tuple, end: tuple) -> int:
    rows, cols = len(grid), len(grid[0])
    directions = [(0, 1), (1, 0), (0, -1), (-1, 0)]

    queue = deque([(start[0], start[1], 0)])  # r, c, dist
    visited = {start}

    while queue:
        r, c, dist = queue.popleft()

        if (r, c) == end:
            return dist

        for dr, dc in directions:
            nr, nc = r + dr, c + dc
            if (0 <= nr < rows and 0 <= nc < cols and
                grid[nr][nc] != 1 and  # Not obstacle
                (nr, nc) not in visited):
                visited.add((nr, nc))
                queue.append((nr, nc, dist + 1))

    return -1  # No path
```

**Example problems:** Shortest Path in Binary Matrix, Rotting Oranges

### Pattern 2: Minimum Operations / Transformations
**When to use:** Finding minimum steps to transform one state to another.

**Approach:**
```python
def min_operations(start: str, target: str, get_neighbors) -> int:
    """BFS on implicit state graph."""
    if start == target:
        return 0

    visited = {start}
    queue = deque([(start, 0)])

    while queue:
        state, steps = queue.popleft()

        for next_state in get_neighbors(state):
            if next_state == target:
                return steps + 1
            if next_state not in visited:
                visited.add(next_state)
                queue.append((next_state, steps + 1))

    return -1
```

**Example problems:** Word Ladder, Open the Lock, Minimum Genetic Mutation

### Pattern 3: Multi-Source BFS
**When to use:** Finding distance from multiple sources simultaneously.

**Approach:**
1. Add all sources to queue initially (all at distance 0)
2. BFS expands from all sources simultaneously
3. Each cell gets distance to nearest source

**Example problems:** Rotting Oranges, 01 Matrix, Walls and Gates

## Interview Tips

### Questions to Ask the Interviewer
- "Is the graph weighted? If unweighted, BFS gives shortest path."
- "Should I return the path or just the distance?"
- "Can there be multiple shortest paths? Should I find all of them?"
- "Is the graph guaranteed to be connected?"

### Common Mistakes to Avoid
- Marking visited when processing instead of when adding to queue (causes duplicates)
- Forgetting to check bounds in grid problems
- Not handling the case where start == end
- Using list instead of deque (O(n) popleft vs O(1))

### Optimization Opportunities
- Use `visited.add()` when adding to queue, not when processing
- For grid problems, modify grid in-place instead of visited set
- Bidirectional BFS for finding path between two known endpoints
- Early termination when target is found

### What Interviewers Look For
- Correct queue-based implementation
- Proper visited tracking (mark when adding)
- Understanding of why BFS gives shortest path
- Clean handling of edge cases

## Corner Cases

- **Start equals end:** Return 0 distance or [start]
- **No path exists:** Return -1 or empty list
- **Single vertex graph:** Only start vertex, no edges
- **Disconnected graph:** BFS only reaches one component
- **Large graphs:** Ensure O(V + E) time, avoid redundant work
- **Grid boundaries:** Check row and column bounds

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Binary Tree Level Order Traversal | Medium | [LeetCode 102](https://leetcode.com/problems/binary-tree-level-order-traversal) | Level-by-level BFS |
| Shortest Path in Binary Matrix | Medium | [LeetCode 1091](https://leetcode.com/problems/shortest-path-in-binary-matrix) | Grid BFS |
| Rotting Oranges | Medium | [LeetCode 994](https://leetcode.com/problems/rotting-oranges) | Multi-source BFS |
| Word Ladder | Hard | [LeetCode 127](https://leetcode.com/problems/word-ladder) | State graph BFS |
| Open the Lock | Medium | [LeetCode 752](https://leetcode.com/problems/open-the-lock) | State transformation |

### Recommended Practice Order
1. Start with "Binary Tree Level Order Traversal" for basic BFS
2. Move to "Shortest Path in Binary Matrix" for grid BFS
3. Challenge yourself with "Word Ladder" for state space BFS

## Related Topics

- [DFS](./04-dfs.md) - Alternative traversal, better for backtracking
- [Dijkstra's Algorithm](./09-dijkstra.md) - BFS for weighted graphs
- [Shortest Path Unweighted](./18-shortest-path-unweighted.md) - More path reconstruction examples
- [Queues](../07-queues/README.md) - BFS uses queue data structure
