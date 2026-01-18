# Shortest Path in Unweighted Graphs

## Overview

Finding the shortest path in an **unweighted graph** is elegantly solved by **Breadth-First Search (BFS)**. Since all edges have equal weight (implicitly 1), BFS naturally discovers vertices in order of their distance from the source, making the first path found to any vertex the shortest.

This is a fundamental application of BFS and appears frequently in interviews. Key variations include finding the path itself (not just the distance), counting shortest paths, and handling grid-based problems.

Understanding shortest path in unweighted graphs is essential before tackling weighted graph algorithms like Dijkstra. The simplicity of BFS makes it both efficient and easy to implement correctly.

## Time and Space Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Find shortest distance | O(V + E) | O(V) |
| Find shortest path | O(V + E) | O(V) |
| Count all shortest paths | O(V + E) | O(V) |

**Analysis:**
- BFS visits each vertex once: O(V)
- BFS examines each edge once: O(E)
- Queue and distance array: O(V)

## Key Concepts

### BFS Gives Shortest Paths

BFS explores vertices level by level:
- Level 0: source
- Level 1: vertices 1 edge from source
- Level k: vertices k edges from source

First time reaching a vertex = shortest distance (can't find shorter later).

```
BFS from A:
Level 0: A (dist=0)
Level 1: B, C (dist=1)
Level 2: D, E (dist=2)

    A
   / \
  B   C
 /     \
D       E
```

### Path Reconstruction

To recover the actual path:
1. Store `parent[v] = u` when discovering v from u
2. Trace back from target to source using parent pointers
3. Reverse to get path from source to target

### Multiple Shortest Paths

In unweighted graphs, there can be multiple shortest paths:
- Same length, different routes
- To count: track number of ways to reach each vertex
- To enumerate: use backtracking from target

### Grid as Graph

Many shortest path problems use grids:
- Each cell is a vertex
- Adjacent cells (4 or 8 directions) are edges
- Obstacles block movement

## Implementation

```python
from collections import deque, defaultdict
from typing import List, Dict, Tuple, Optional

def shortest_distance(
    graph: Dict[int, List[int]],
    source: int,
    target: int
) -> int:
    """
    Find shortest distance (number of edges) from source to target.

    Returns:
        Distance, or -1 if no path exists
    """
    if source == target:
        return 0

    visited = {source}
    queue = deque([(source, 0)])

    while queue:
        node, dist = queue.popleft()

        for neighbor in graph[node]:
            if neighbor == target:
                return dist + 1

            if neighbor not in visited:
                visited.add(neighbor)
                queue.append((neighbor, dist + 1))

    return -1


def shortest_path(
    graph: Dict[int, List[int]],
    source: int,
    target: int
) -> List[int]:
    """
    Find shortest path from source to target.

    Returns:
        List of vertices in path, or empty list if no path
    """
    if source == target:
        return [source]

    visited = {source}
    parent = {source: None}
    queue = deque([source])

    while queue:
        node = queue.popleft()

        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                parent[neighbor] = node
                queue.append(neighbor)

                if neighbor == target:
                    # Reconstruct path
                    path = []
                    current = target
                    while current is not None:
                        path.append(current)
                        current = parent[current]
                    return path[::-1]

    return []


def all_distances(
    graph: Dict[int, List[int]],
    source: int
) -> Dict[int, int]:
    """
    Find shortest distances from source to all reachable vertices.

    Returns:
        Dictionary mapping vertex to distance
    """
    distances = {source: 0}
    queue = deque([source])

    while queue:
        node = queue.popleft()

        for neighbor in graph[node]:
            if neighbor not in distances:
                distances[neighbor] = distances[node] + 1
                queue.append(neighbor)

    return distances


def count_shortest_paths(
    graph: Dict[int, List[int]],
    source: int,
    target: int
) -> int:
    """
    Count the number of distinct shortest paths.

    Returns:
        Number of shortest paths, 0 if no path exists
    """
    if source == target:
        return 1

    dist = {source: 0}
    count = {source: 1}
    queue = deque([source])

    while queue:
        node = queue.popleft()

        for neighbor in graph[node]:
            if neighbor not in dist:
                # First time reaching neighbor
                dist[neighbor] = dist[node] + 1
                count[neighbor] = count[node]
                queue.append(neighbor)
            elif dist[neighbor] == dist[node] + 1:
                # Another shortest path found
                count[neighbor] += count[node]

    return count.get(target, 0)


def grid_shortest_path(
    grid: List[List[int]],
    start: Tuple[int, int],
    end: Tuple[int, int]
) -> int:
    """
    Shortest path in binary grid (0 = passable, 1 = obstacle).

    Returns:
        Shortest distance, or -1 if no path
    """
    if not grid or grid[start[0]][start[1]] == 1 or grid[end[0]][end[1]] == 1:
        return -1

    rows, cols = len(grid), len(grid[0])
    directions = [(0, 1), (1, 0), (0, -1), (-1, 0)]

    if start == end:
        return 0

    visited = {start}
    queue = deque([(start[0], start[1], 0)])

    while queue:
        r, c, dist = queue.popleft()

        for dr, dc in directions:
            nr, nc = r + dr, c + dc

            if (nr, nc) == end:
                return dist + 1

            if (0 <= nr < rows and 0 <= nc < cols and
                grid[nr][nc] == 0 and (nr, nc) not in visited):
                visited.add((nr, nc))
                queue.append((nr, nc, dist + 1))

    return -1


def grid_shortest_path_with_route(
    grid: List[List[int]],
    start: Tuple[int, int],
    end: Tuple[int, int]
) -> List[Tuple[int, int]]:
    """
    Shortest path in grid with actual route returned.
    """
    if not grid or grid[start[0]][start[1]] == 1:
        return []

    rows, cols = len(grid), len(grid[0])
    directions = [(0, 1), (1, 0), (0, -1), (-1, 0)]

    if start == end:
        return [start]

    parent = {start: None}
    queue = deque([start])

    while queue:
        r, c = queue.popleft()

        for dr, dc in directions:
            nr, nc = r + dr, c + dc

            if (0 <= nr < rows and 0 <= nc < cols and
                grid[nr][nc] == 0 and (nr, nc) not in parent):
                parent[(nr, nc)] = (r, c)
                queue.append((nr, nc))

                if (nr, nc) == end:
                    # Reconstruct path
                    path = []
                    current = end
                    while current is not None:
                        path.append(current)
                        current = parent[current]
                    return path[::-1]

    return []


# Example usage
if __name__ == "__main__":
    # Build graph
    edges = [(0, 1), (0, 2), (1, 3), (2, 3), (3, 4), (2, 5), (5, 4)]
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    print(f"Distance 0 to 4: {shortest_distance(graph, 0, 4)}")
    print(f"Path 0 to 4: {shortest_path(graph, 0, 4)}")
    print(f"All distances from 0: {all_distances(graph, 0)}")
    print(f"Number of shortest paths 0 to 4: {count_shortest_paths(graph, 0, 4)}")

    # Grid example
    grid = [
        [0, 0, 0, 0],
        [1, 1, 0, 0],
        [0, 0, 0, 1],
        [0, 0, 0, 0]
    ]
    print(f"Grid shortest path: {grid_shortest_path(grid, (0, 0), (3, 3))}")
    print(f"Grid route: {grid_shortest_path_with_route(grid, (0, 0), (3, 3))}")
```

### Bidirectional BFS

```python
def bidirectional_bfs(
    graph: Dict[int, List[int]],
    source: int,
    target: int
) -> int:
    """
    Bidirectional BFS for faster shortest path.
    Search from both ends, meet in the middle.

    Time: O(V + E) but often faster in practice
    """
    if source == target:
        return 0

    # Forward search from source
    front_visited = {source: 0}
    front_queue = deque([source])

    # Backward search from target
    back_visited = {target: 0}
    back_queue = deque([target])

    while front_queue and back_queue:
        # Expand the smaller frontier
        if len(front_queue) <= len(back_queue):
            node = front_queue.popleft()
            dist = front_visited[node]

            for neighbor in graph[node]:
                if neighbor in back_visited:
                    return dist + 1 + back_visited[neighbor]
                if neighbor not in front_visited:
                    front_visited[neighbor] = dist + 1
                    front_queue.append(neighbor)
        else:
            node = back_queue.popleft()
            dist = back_visited[node]

            for neighbor in graph[node]:
                if neighbor in front_visited:
                    return dist + 1 + front_visited[neighbor]
                if neighbor not in back_visited:
                    back_visited[neighbor] = dist + 1
                    back_queue.append(neighbor)

    return -1
```

## Common Patterns

### Pattern 1: Grid Navigation
**When to use:** Finding shortest path in 2D matrix.

**Approach:**
1. Start BFS from source cell
2. Explore 4 (or 8) adjacent cells
3. Track visited to avoid revisits
4. Return distance when target reached

**Example problems:** Shortest Path in Binary Matrix, Rotting Oranges

### Pattern 2: State Space Search
**When to use:** Minimum steps to transform one state to another.

**Approach:**
1. Treat each state as a vertex
2. Transitions as edges
3. BFS finds minimum transitions

**Example problems:** Word Ladder, Open the Lock, Sliding Puzzle

### Pattern 3: Multi-Source BFS
**When to use:** Shortest distance to nearest "source" from any cell.

**Approach:**
1. Start BFS with all sources in queue (distance 0)
2. BFS propagates distances outward
3. Each cell gets distance to nearest source

**Example problems:** 01 Matrix, Walls and Gates, Rotting Oranges

## Interview Tips

### Questions to Ask the Interviewer
- "Is the graph unweighted?" (Confirms BFS is optimal)
- "Should I return distance or actual path?"
- "Can I modify the grid/graph in place?"
- "What if there's no path?"

### Common Mistakes to Avoid
- Not marking as visited when adding to queue (causes duplicates)
- Using DFS for shortest path (doesn't work)
- Forgetting to check if source == target
- Off-by-one errors in distance calculation

### Optimization Opportunities
- Bidirectional BFS for known source and target
- Modify grid in place instead of visited set
- Early termination when target found
- Use tuple coordinates for grid visited set

### What Interviewers Look For
- Correct BFS implementation
- Proper path reconstruction if needed
- Understanding of why BFS gives shortest path
- Clean handling of grid boundaries

## Corner Cases

- **Source equals target:** Return 0 distance or [source]
- **No path exists:** Return -1 or empty list
- **Single vertex:** Distance 0 to itself
- **Disconnected graph:** BFS only reaches one component
- **Grid fully blocked:** No valid path
- **Large grid:** Ensure O(V + E) not O(V²)

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Shortest Path in Binary Matrix | Medium | [LeetCode 1091](https://leetcode.com/problems/shortest-path-in-binary-matrix) | 8-directional grid |
| Word Ladder | Hard | [LeetCode 127](https://leetcode.com/problems/word-ladder) | State space BFS |
| 01 Matrix | Medium | [LeetCode 542](https://leetcode.com/problems/01-matrix) | Multi-source BFS |
| Rotting Oranges | Medium | [LeetCode 994](https://leetcode.com/problems/rotting-oranges) | Multi-source with time |
| Open the Lock | Medium | [LeetCode 752](https://leetcode.com/problems/open-the-lock) | State transformations |

### Recommended Practice Order
1. Start with "Shortest Path in Binary Matrix" for grid BFS
2. Practice "01 Matrix" for multi-source BFS
3. Challenge yourself with "Word Ladder" for state space

## Related Topics

- [BFS](./03-bfs.md) - Core algorithm for unweighted shortest path
- [Dijkstra's Algorithm](./09-dijkstra.md) - Weighted graphs generalization
- [Graph Representations](./02-graph-representations.md) - Building adjacency list
- [Queues](../07-queues/README.md) - BFS data structure
