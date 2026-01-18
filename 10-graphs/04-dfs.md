# Depth-First Search (DFS)

## Overview

Depth-First Search (DFS) is a graph traversal algorithm that explores as far as possible along each branch before backtracking. It uses a **stack** (either explicit or via recursion) to keep track of vertices to visit, diving deep into the graph before exploring siblings.

DFS is versatile and forms the basis for many graph algorithms: cycle detection, topological sorting, finding connected components, and path enumeration. While BFS is better for shortest paths in unweighted graphs, DFS excels at problems requiring complete exploration or backtracking.

DFS appears frequently in interviews for problems involving path finding, tree traversals, detecting cycles, and solving puzzles. Mastering both recursive and iterative implementations is essential.

## Time and Space Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Traverse all vertices | O(V + E) | O(V) |
| Find any path | O(V + E) | O(V) |
| Find all paths | O(V! × V) | O(V) |
| Detect cycle | O(V + E) | O(V) |

**Analysis:**
- Each vertex visited once: O(V)
- Each edge examined once: O(E)
- Recursive call stack or explicit stack: O(V) in worst case (linear graph)
- Finding all paths is exponential in the number of paths

## Key Concepts

### Depth-First Exploration

DFS explores one path completely before trying another:

```
DFS from A:
Visit A → Visit B → Visit D → Backtrack to B
       → Visit E → Backtrack to B → Backtrack to A
       → Visit C → Visit F → Done

    A
   / \
  B   C
 / \   \
D   E   F

Order: A, B, D, E, C, F
```

### Recursive vs Iterative

**Recursive DFS:**
- Cleaner, more intuitive code
- Uses call stack implicitly
- May cause stack overflow for deep graphs

**Iterative DFS:**
- Uses explicit stack
- Can handle deeper graphs
- More control over traversal order

### Pre-order, In-order, Post-order

DFS can process vertices at different times:

```python
def dfs(node):
    # PRE-ORDER: Process before children
    process_pre(node)

    for child in children(node):
        dfs(child)

    # POST-ORDER: Process after children
    process_post(node)
```

Post-order is crucial for topological sort and dependency resolution.

### Backtracking with DFS

DFS naturally supports backtracking:
1. Make a choice
2. Explore recursively
3. Undo the choice
4. Try next option

## Implementation

```python
from collections import defaultdict
from typing import List, Dict, Set, Optional

def dfs_recursive(
    graph: Dict[int, List[int]],
    start: int,
    visited: Optional[Set[int]] = None
) -> List[int]:
    """
    Recursive DFS traversal.

    Args:
        graph: Adjacency list representation
        start: Starting vertex
        visited: Set of visited vertices (for internal use)

    Returns:
        List of vertices in DFS order

    Time: O(V + E)
    Space: O(V) for recursion stack
    """
    if visited is None:
        visited = set()

    visited.add(start)
    result = [start]

    for neighbor in graph[start]:
        if neighbor not in visited:
            result.extend(dfs_recursive(graph, neighbor, visited))

    return result


def dfs_iterative(graph: Dict[int, List[int]], start: int) -> List[int]:
    """
    Iterative DFS traversal using explicit stack.

    Args:
        graph: Adjacency list representation
        start: Starting vertex

    Returns:
        List of vertices in DFS order

    Time: O(V + E)
    Space: O(V) for stack
    """
    visited = set()
    stack = [start]
    result = []

    while stack:
        vertex = stack.pop()

        if vertex in visited:
            continue

        visited.add(vertex)
        result.append(vertex)

        # Add neighbors in reverse order for same order as recursive
        for neighbor in reversed(graph[vertex]):
            if neighbor not in visited:
                stack.append(neighbor)

    return result


def dfs_find_path(
    graph: Dict[int, List[int]],
    start: int,
    end: int
) -> List[int]:
    """
    Find a path from start to end using DFS.

    Returns:
        Path as list of vertices, or empty list if no path
    """
    def dfs(node: int, path: List[int]) -> bool:
        if node == end:
            return True

        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                path.append(neighbor)
                if dfs(neighbor, path):
                    return True
                path.pop()  # Backtrack

        return False

    visited = {start}
    path = [start]

    if dfs(start, path):
        return path
    return []


def dfs_all_paths(
    graph: Dict[int, List[int]],
    start: int,
    end: int
) -> List[List[int]]:
    """
    Find all paths from start to end using DFS with backtracking.

    Note: Can be exponential in the number of paths.
    """
    def dfs(node: int, path: List[int]) -> None:
        if node == end:
            all_paths.append(path[:])  # Make a copy
            return

        for neighbor in graph[node]:
            if neighbor not in path:  # Use path as visited for backtracking
                path.append(neighbor)
                dfs(neighbor, path)
                path.pop()  # Backtrack

    all_paths = []
    dfs(start, [start])
    return all_paths


def count_connected_components(
    n: int,
    graph: Dict[int, List[int]]
) -> int:
    """
    Count connected components in an undirected graph.
    """
    def dfs(node: int) -> None:
        visited.add(node)
        for neighbor in graph[node]:
            if neighbor not in visited:
                dfs(neighbor)

    visited = set()
    components = 0

    for node in range(n):
        if node not in visited:
            dfs(node)
            components += 1

    return components


# Example usage
if __name__ == "__main__":
    # Build graph
    edges = [(0, 1), (0, 2), (1, 3), (1, 4), (2, 5)]
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    print(f"DFS recursive from 0: {dfs_recursive(graph, 0)}")
    print(f"DFS iterative from 0: {dfs_iterative(graph, 0)}")
    print(f"Path 0 to 5: {dfs_find_path(graph, 0, 5)}")
    print(f"All paths 0 to 5: {dfs_all_paths(graph, 0, 5)}")
```

### DFS on Grid Template

```python
def grid_dfs(
    grid: List[List[int]],
    start_r: int,
    start_c: int
) -> int:
    """
    DFS on a grid, counting connected cells.
    """
    rows, cols = len(grid), len(grid[0])
    directions = [(0, 1), (1, 0), (0, -1), (-1, 0)]

    def dfs(r: int, c: int) -> int:
        if (r < 0 or r >= rows or c < 0 or c >= cols or
            grid[r][c] == 0):
            return 0

        grid[r][c] = 0  # Mark as visited
        count = 1

        for dr, dc in directions:
            count += dfs(r + dr, c + dc)

        return count

    return dfs(start_r, start_c)
```

### Post-Order DFS Template

```python
def dfs_postorder(
    graph: Dict[int, List[int]],
    start: int,
    visited: Set[int],
    result: List[int]
) -> None:
    """
    Post-order DFS: process node after all descendants.
    Used in topological sort.
    """
    visited.add(start)

    for neighbor in graph[start]:
        if neighbor not in visited:
            dfs_postorder(graph, neighbor, visited, result)

    result.append(start)  # Post-order: add after children
```

## Common Patterns

### Pattern 1: Island Counting / Grid Components
**When to use:** Counting or exploring connected regions in a grid.

**Approach:**
```python
def count_islands(grid: List[List[str]]) -> int:
    if not grid:
        return 0

    rows, cols = len(grid), len(grid[0])
    count = 0

    def dfs(r, c):
        if (r < 0 or r >= rows or c < 0 or c >= cols or
            grid[r][c] != '1'):
            return
        grid[r][c] = '0'  # Mark visited
        dfs(r+1, c)
        dfs(r-1, c)
        dfs(r, c+1)
        dfs(r, c-1)

    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == '1':
                dfs(r, c)
                count += 1

    return count
```

**Example problems:** Number of Islands, Max Area of Island, Flood Fill

### Pattern 2: Path Enumeration with Backtracking
**When to use:** Finding all paths or combinations.

**Approach:**
```python
def find_all_paths(graph, src, dst):
    result = []

    def dfs(node, path):
        if node == dst:
            result.append(path[:])
            return

        for neighbor in graph[node]:
            if neighbor not in path:  # Avoid cycles
                path.append(neighbor)
                dfs(neighbor, path)
                path.pop()  # Backtrack

    dfs(src, [src])
    return result
```

**Example problems:** All Paths From Source to Target, Path Sum II

### Pattern 3: Detect Cycle Using Colors
**When to use:** Detecting cycles in directed graphs.

**Approach:**
```python
def has_cycle(graph):
    WHITE, GRAY, BLACK = 0, 1, 2
    color = {v: WHITE for v in graph}

    def dfs(v):
        color[v] = GRAY  # Currently exploring

        for neighbor in graph[v]:
            if color[neighbor] == GRAY:  # Back edge = cycle
                return True
            if color[neighbor] == WHITE and dfs(neighbor):
                return True

        color[v] = BLACK  # Done exploring
        return False

    return any(color[v] == WHITE and dfs(v) for v in graph)
```

**Example problems:** Course Schedule, Detect Cycle in Directed Graph

## Interview Tips

### Questions to Ask the Interviewer
- "Should I find one path or all paths?"
- "Can the graph have cycles?"
- "Is recursion depth a concern (very deep graphs)?"
- "Should I modify the input or use extra space for visited?"

### Common Mistakes to Avoid
- Forgetting to mark vertices as visited
- Stack overflow on deep graphs (use iterative for safety)
- Not properly backtracking (forgetting to pop from path)
- Visiting same vertex multiple times in all-paths problems

### Optimization Opportunities
- Mark visited before recursing (not after returning)
- Use grid modification instead of visited set when allowed
- Early termination when target found (if finding one path)
- Iterative DFS for very deep graphs

### What Interviewers Look For
- Correct recursive/iterative implementation
- Proper backtracking when finding all paths
- Understanding of pre-order vs post-order processing
- Clean handling of cycles and visited tracking

## Corner Cases

- **Single vertex:** Return immediately or count as 1 component
- **Disconnected graph:** Need to start DFS from each unvisited vertex
- **Cycles:** Must track visited to avoid infinite loops
- **Empty graph:** Return empty result or 0
- **Very deep graph:** May need iterative to avoid stack overflow
- **Self-loops:** Should be handled by visited check

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Number of Islands | Medium | [LeetCode 200](https://leetcode.com/problems/number-of-islands) | Grid DFS |
| Max Area of Island | Medium | [LeetCode 695](https://leetcode.com/problems/max-area-of-island) | Grid DFS with counting |
| All Paths From Source to Target | Medium | [LeetCode 797](https://leetcode.com/problems/all-paths-from-source-to-target) | Backtracking in DAG |
| Clone Graph | Medium | [LeetCode 133](https://leetcode.com/problems/clone-graph) | DFS with mapping |
| Course Schedule | Medium | [LeetCode 207](https://leetcode.com/problems/course-schedule) | Cycle detection |

### Recommended Practice Order
1. Start with "Number of Islands" for grid DFS basics
2. Move to "All Paths From Source to Target" for backtracking
3. Challenge yourself with "Course Schedule" for cycle detection

## Related Topics

- [BFS](./03-bfs.md) - Level-by-level traversal, shortest path
- [Cycle Detection (Directed)](./07-cycle-detection-directed.md) - DFS with colors
- [Topological Sort](./08-topological-sort.md) - DFS-based ordering
- [Stacks](../06-stacks/README.md) - DFS uses stack data structure
