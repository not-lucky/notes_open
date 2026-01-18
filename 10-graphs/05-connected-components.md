# Connected Components

## Overview

Connected components are maximal sets of vertices in an undirected graph such that every pair of vertices in the set is connected by a path. Finding connected components is a fundamental graph problem that reveals the structure of a graph and whether it's fully connected.

In an undirected graph, vertices in the same component can reach each other, while vertices in different components cannot. This concept is essential for problems involving grouping, clustering, and determining reachability.

Connected components appear in interviews for problems like counting islands, friend groups, network connectivity, and equivalence relations. Both DFS and BFS can find components, and Union-Find provides an efficient alternative.

## Time and Space Complexity

| Algorithm | Time | Space |
|-----------|------|-------|
| DFS/BFS | O(V + E) | O(V) |
| Union-Find | O(V + E × α(V)) | O(V) |

**Analysis:**
- DFS/BFS visits each vertex once and each edge once
- Union-Find operations are nearly O(1) amortized with path compression
- Space is O(V) for visited set or Union-Find parent array

## Key Concepts

### What Makes a Component

A connected component has two properties:
1. **Connected:** Every pair of vertices has a path between them
2. **Maximal:** No vertex outside the component is connected to any vertex inside

```
Graph with 3 components:

Component 1:   Component 2:   Component 3:
    A---B          D              F
    |   |          |              |
    C---+          E              G---H
```

### Counting Components

To count components:
1. Start with 0 components
2. For each unvisited vertex, run DFS/BFS
3. Increment count after each complete traversal
4. All vertices reached in one traversal form one component

### Labeling Components

To assign each vertex to its component:
1. Maintain a component ID
2. During each DFS/BFS, label all reached vertices with current ID
3. Increment ID for next component

### Component Size

Track the size of each component to answer questions like:
- What's the largest component?
- How many components have at least K vertices?

## Implementation

```python
from collections import defaultdict, deque
from typing import List, Dict, Set, Tuple

def count_components_dfs(n: int, edges: List[List[int]]) -> int:
    """
    Count connected components using DFS.

    Args:
        n: Number of vertices (0 to n-1)
        edges: List of edges [[u, v], ...]

    Returns:
        Number of connected components

    Time: O(V + E)
    Space: O(V)
    """
    # Build adjacency list
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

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


def count_components_bfs(n: int, edges: List[List[int]]) -> int:
    """
    Count connected components using BFS.
    """
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    def bfs(start: int) -> None:
        queue = deque([start])
        visited.add(start)

        while queue:
            node = queue.popleft()
            for neighbor in graph[node]:
                if neighbor not in visited:
                    visited.add(neighbor)
                    queue.append(neighbor)

    visited = set()
    components = 0

    for node in range(n):
        if node not in visited:
            bfs(node)
            components += 1

    return components


def get_components(n: int, edges: List[List[int]]) -> List[List[int]]:
    """
    Get all connected components as lists of vertices.

    Returns:
        List of components, each component is a list of vertices
    """
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    def dfs(node: int, component: List[int]) -> None:
        visited.add(node)
        component.append(node)
        for neighbor in graph[node]:
            if neighbor not in visited:
                dfs(neighbor, component)

    visited = set()
    components = []

    for node in range(n):
        if node not in visited:
            component = []
            dfs(node, component)
            components.append(component)

    return components


def label_components(n: int, edges: List[List[int]]) -> Dict[int, int]:
    """
    Assign each vertex to its component ID.

    Returns:
        Dictionary mapping vertex to component ID (0-indexed)
    """
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    def dfs(node: int, label: int) -> None:
        component_id[node] = label
        for neighbor in graph[node]:
            if neighbor not in component_id:
                dfs(neighbor, label)

    component_id = {}
    current_label = 0

    for node in range(n):
        if node not in component_id:
            dfs(node, current_label)
            current_label += 1

    return component_id


def largest_component_size(n: int, edges: List[List[int]]) -> int:
    """
    Find the size of the largest connected component.
    """
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    def dfs(node: int) -> int:
        visited.add(node)
        size = 1
        for neighbor in graph[node]:
            if neighbor not in visited:
                size += dfs(neighbor)
        return size

    visited = set()
    max_size = 0

    for node in range(n):
        if node not in visited:
            component_size = dfs(node)
            max_size = max(max_size, component_size)

    return max_size


# Example usage
if __name__ == "__main__":
    n = 7
    edges = [[0, 1], [1, 2], [3, 4], [5, 6]]

    print(f"Number of components: {count_components_dfs(n, edges)}")
    print(f"Components: {get_components(n, edges)}")
    print(f"Component labels: {label_components(n, edges)}")
    print(f"Largest component: {largest_component_size(n, edges)}")
```

### Grid Connected Components

```python
def count_grid_components(grid: List[List[int]]) -> int:
    """
    Count connected components in a binary grid.
    1 = land, 0 = water.
    """
    if not grid or not grid[0]:
        return 0

    rows, cols = len(grid), len(grid[0])
    directions = [(0, 1), (1, 0), (0, -1), (-1, 0)]

    def dfs(r: int, c: int) -> None:
        if (r < 0 or r >= rows or c < 0 or c >= cols or
            grid[r][c] != 1):
            return

        grid[r][c] = 0  # Mark visited

        for dr, dc in directions:
            dfs(r + dr, c + dc)

    count = 0
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 1:
                dfs(r, c)
                count += 1

    return count
```

### Union-Find for Connected Components

```python
class UnionFind:
    """Union-Find for counting connected components."""

    def __init__(self, n: int):
        self.parent = list(range(n))
        self.rank = [0] * n
        self.component_count = n

    def find(self, x: int) -> int:
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])  # Path compression
        return self.parent[x]

    def union(self, x: int, y: int) -> bool:
        px, py = self.find(x), self.find(y)
        if px == py:
            return False  # Already connected

        # Union by rank
        if self.rank[px] < self.rank[py]:
            px, py = py, px
        self.parent[py] = px
        if self.rank[px] == self.rank[py]:
            self.rank[px] += 1

        self.component_count -= 1
        return True


def count_components_uf(n: int, edges: List[List[int]]) -> int:
    """Count components using Union-Find."""
    uf = UnionFind(n)
    for u, v in edges:
        uf.union(u, v)
    return uf.component_count
```

## Common Patterns

### Pattern 1: Count Groups / Clusters
**When to use:** Counting distinct groups where elements in same group are related.

**Approach:**
1. Build graph from relationships
2. Run DFS/BFS from each unvisited node
3. Count number of traversals

**Example problems:** Number of Provinces, Number of Islands, Friend Circles

### Pattern 2: Check Full Connectivity
**When to use:** Verifying all nodes can reach each other.

**Approach:**
```python
def is_connected(n, edges):
    if n <= 1:
        return True
    components = count_components_dfs(n, edges)
    return components == 1
```

**Example problems:** Graph Valid Tree, Redundant Connection

### Pattern 3: Largest Component
**When to use:** Finding the biggest group.

**Approach:**
1. DFS returns size of component
2. Track maximum across all components

**Example problems:** Max Area of Island, Largest Component Size by Common Factor

## Interview Tips

### Questions to Ask the Interviewer
- "Is the graph guaranteed to be connected?"
- "Should I modify the input or use extra space?"
- "Are there isolated vertices (not in any edge)?"
- "What should I return—count, list, or labels?"

### Common Mistakes to Avoid
- Forgetting isolated vertices when building from edge list
- Not handling empty graph (return 0 components)
- Off-by-one with 0-indexed vs 1-indexed vertices
- Modifying grid when not allowed

### Optimization Opportunities
- Use Union-Find for dynamic connectivity (edges added over time)
- Modify grid in-place instead of using visited set
- Early termination if only checking connectivity (stop after 1 DFS)

### What Interviewers Look For
- Correct DFS/BFS implementation
- Proper handling of isolated vertices
- Understanding of when to use Union-Find
- Clean code structure

## Corner Cases

- **Empty graph:** 0 vertices = 0 components
- **No edges:** n vertices = n components (all isolated)
- **Fully connected:** n vertices, enough edges = 1 component
- **Self-loops:** Don't affect component count
- **Isolated vertices:** Each is its own component
- **0-indexed vs 1-indexed:** Check problem constraints

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Number of Provinces | Medium | [LeetCode 547](https://leetcode.com/problems/number-of-provinces) | Matrix input |
| Number of Islands | Medium | [LeetCode 200](https://leetcode.com/problems/number-of-islands) | Grid components |
| Number of Connected Components | Medium | [LeetCode 323](https://leetcode.com/problems/number-of-connected-components-in-an-undirected-graph) | Standard problem |
| Max Area of Island | Medium | [LeetCode 695](https://leetcode.com/problems/max-area-of-island) | Largest component |
| Graph Valid Tree | Medium | [LeetCode 261](https://leetcode.com/problems/graph-valid-tree) | Single component + no cycle |

### Recommended Practice Order
1. Start with "Number of Islands" for grid components
2. Move to "Number of Provinces" for adjacency matrix input
3. Challenge yourself with "Graph Valid Tree" combining concepts

## Related Topics

- [DFS](./04-dfs.md) - Primary algorithm for finding components
- [BFS](./03-bfs.md) - Alternative traversal for components
- [Union-Find](./14-union-find.md) - Efficient for dynamic connectivity
- [Cycle Detection (Undirected)](./06-cycle-detection-undirected.md) - Related to tree validation
