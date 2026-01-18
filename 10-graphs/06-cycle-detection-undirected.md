# Cycle Detection in Undirected Graphs

## Overview

Cycle detection in undirected graphs determines whether a graph contains any cycle—a path that starts and ends at the same vertex without repeating edges. This is fundamental for checking if a graph is a tree (connected + acyclic), detecting redundant connections, and validating graph structure.

For undirected graphs, we can detect cycles using **DFS with parent tracking** or **Union-Find**. Both approaches are efficient with O(V + E) time complexity. The key insight is that in undirected graphs, we revisit vertices that are neighbors but not the immediate parent—this indicates a cycle.

Cycle detection appears in interviews for problems like graph valid tree, redundant connection, and minimum spanning tree validation. Understanding both DFS and Union-Find approaches gives you flexibility in solving these problems.

## Time and Space Complexity

| Algorithm | Time | Space |
|-----------|------|-------|
| DFS with parent | O(V + E) | O(V) |
| BFS with parent | O(V + E) | O(V) |
| Union-Find | O(V + E × α(V)) | O(V) |

**Analysis:**
- DFS visits each vertex and edge once
- Parent tracking uses O(V) for recursion stack
- Union-Find operations are nearly O(1) amortized

## Key Concepts

### Why Parent Tracking is Needed

In undirected graphs, edges go both ways. When visiting vertex B from A, B's neighbor list includes A. Without parent tracking, we'd falsely detect a cycle:

```
A --- B
Parent tracking: B came from A, so seeing A from B is not a cycle

A --- B
|     |
+-----+  (actual cycle)
If B sees A and A is not B's parent, that's a cycle
```

### Back Edge Detection

A **back edge** connects a vertex to an ancestor that isn't its parent:
- In DFS tree: edge to visited vertex that isn't parent = cycle
- In undirected graphs: any back edge creates a cycle

### Union-Find Approach

Union-Find detects cycles by checking if adding an edge connects already-connected vertices:
1. For each edge (u, v): check if u and v have same root
2. If yes, adding this edge creates a cycle
3. If no, union u and v

### Types of Cycles

- **Simple cycle:** No repeated vertices (except start/end)
- **Self-loop:** Edge from vertex to itself
- **Multi-edge:** Multiple edges between same vertices (parallel edges)

## Implementation

```python
from collections import defaultdict
from typing import List, Dict, Set, Tuple

def has_cycle_dfs(n: int, edges: List[List[int]]) -> bool:
    """
    Detect cycle in undirected graph using DFS with parent tracking.

    Args:
        n: Number of vertices (0 to n-1)
        edges: List of edges [[u, v], ...]

    Returns:
        True if cycle exists, False otherwise

    Time: O(V + E)
    Space: O(V)
    """
    # Build adjacency list
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    def dfs(node: int, parent: int) -> bool:
        """
        DFS that tracks parent to avoid false positives.
        Returns True if cycle found.
        """
        visited.add(node)

        for neighbor in graph[node]:
            if neighbor not in visited:
                if dfs(neighbor, node):  # Continue DFS
                    return True
            elif neighbor != parent:
                # Visited neighbor that's not parent = back edge = cycle
                return True

        return False

    visited: Set[int] = set()

    # Check all components (graph might be disconnected)
    for node in range(n):
        if node not in visited:
            if dfs(node, -1):  # -1 means no parent
                return True

    return False


def has_cycle_bfs(n: int, edges: List[List[int]]) -> bool:
    """
    Detect cycle using BFS with parent tracking.
    """
    from collections import deque

    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    visited: Set[int] = set()

    for start in range(n):
        if start in visited:
            continue

        queue = deque([(start, -1)])  # (node, parent)
        visited.add(start)

        while queue:
            node, parent = queue.popleft()

            for neighbor in graph[node]:
                if neighbor not in visited:
                    visited.add(neighbor)
                    queue.append((neighbor, node))
                elif neighbor != parent:
                    return True

    return False


class UnionFind:
    """Union-Find with path compression and union by rank."""

    def __init__(self, n: int):
        self.parent = list(range(n))
        self.rank = [0] * n

    def find(self, x: int) -> int:
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union(self, x: int, y: int) -> bool:
        """
        Union x and y.
        Returns False if they're already connected (cycle detected).
        """
        px, py = self.find(x), self.find(y)

        if px == py:
            return False  # Already connected = adding edge creates cycle

        if self.rank[px] < self.rank[py]:
            px, py = py, px
        self.parent[py] = px
        if self.rank[px] == self.rank[py]:
            self.rank[px] += 1

        return True


def has_cycle_union_find(n: int, edges: List[List[int]]) -> bool:
    """
    Detect cycle using Union-Find.
    If edge connects already-connected vertices, cycle exists.
    """
    uf = UnionFind(n)

    for u, v in edges:
        if not uf.union(u, v):
            return True  # Edge creates a cycle

    return False


def find_cycle_edge(n: int, edges: List[List[int]]) -> List[int]:
    """
    Find the edge that creates a cycle (first such edge in order).
    Useful for "Redundant Connection" type problems.
    """
    uf = UnionFind(n)

    for u, v in edges:
        if not uf.union(u, v):
            return [u, v]

    return []


# Example usage
if __name__ == "__main__":
    # Graph without cycle (a tree)
    edges_tree = [[0, 1], [1, 2], [2, 3]]
    print(f"Tree has cycle: {has_cycle_dfs(4, edges_tree)}")

    # Graph with cycle
    edges_cycle = [[0, 1], [1, 2], [2, 0]]
    print(f"Cycle graph has cycle: {has_cycle_dfs(3, edges_cycle)}")

    # Find redundant edge
    edges_redundant = [[1, 2], [1, 3], [2, 3]]
    print(f"Redundant edge: {find_cycle_edge(4, edges_redundant)}")
```

### Graph Valid Tree

```python
def valid_tree(n: int, edges: List[List[int]]) -> bool:
    """
    Check if graph is a valid tree.
    Tree = connected + no cycles = exactly n-1 edges for n nodes.
    """
    # Quick check: tree must have exactly n-1 edges
    if len(edges) != n - 1:
        return False

    # Check if connected (DFS from node 0 should reach all nodes)
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    visited = set()

    def dfs(node):
        visited.add(node)
        for neighbor in graph[node]:
            if neighbor not in visited:
                dfs(neighbor)

    dfs(0)

    return len(visited) == n


def valid_tree_union_find(n: int, edges: List[List[int]]) -> bool:
    """
    Tree validation using Union-Find.
    """
    if len(edges) != n - 1:
        return False

    uf = UnionFind(n)

    for u, v in edges:
        if not uf.union(u, v):
            return False  # Cycle detected

    return True
```

## Common Patterns

### Pattern 1: Detect Any Cycle
**When to use:** Checking if graph has any cycle.

**Approach:**
1. Use DFS with parent tracking
2. If neighbor is visited and not parent, cycle exists
3. Check all components for disconnected graphs

**Example problems:** Graph Valid Tree, Redundant Connection

### Pattern 2: Find the Redundant Edge
**When to use:** Finding which edge to remove to make tree.

**Approach:**
1. Use Union-Find
2. First edge that connects already-connected nodes is redundant
3. Return that edge

**Example problems:** Redundant Connection, Remove Edge to Make Tree

### Pattern 3: Count Edges to Remove
**When to use:** Counting extra edges beyond spanning tree.

**Approach:**
1. A tree with n nodes has exactly n-1 edges
2. Extra edges = total edges - (n - 1)
3. Alternative: count Union-Find failures

**Example problems:** Minimum Cost to Make Graph Valid Tree

## Interview Tips

### Questions to Ask the Interviewer
- "Can there be self-loops (edge from vertex to itself)?"
- "Can there be multiple edges between same vertices?"
- "Is the graph guaranteed to be connected?"
- "Should I return boolean or the actual cycle?"

### Common Mistakes to Avoid
- Forgetting to check parent (false positive on every edge)
- Not handling disconnected graphs (missing cycles in other components)
- Confusing with directed graph cycle detection (different algorithm)
- Off-by-one with tree edge count (n-1 edges, not n)

### Optimization Opportunities
- For tree validation, check edge count first (must be n-1)
- Union-Find is often simpler for edge-based input
- DFS is better when you need the actual cycle path

### What Interviewers Look For
- Correct parent tracking in DFS
- Understanding of why parent check is needed
- Ability to use Union-Find for cycle detection
- Handling disconnected components

## Corner Cases

- **Empty graph:** No edges = no cycle
- **Single vertex:** No cycle possible
- **Self-loop:** Immediate cycle (edge from v to v)
- **Parallel edges:** Multiple edges between same vertices create cycle
- **Disconnected graph:** Check all components
- **Tree (n-1 edges):** No cycle if connected

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Graph Valid Tree | Medium | [LeetCode 261](https://leetcode.com/problems/graph-valid-tree) | Connected + no cycle |
| Redundant Connection | Medium | [LeetCode 684](https://leetcode.com/problems/redundant-connection) | Find cycle-creating edge |
| Number of Operations to Make Network Connected | Medium | [LeetCode 1319](https://leetcode.com/problems/number-of-operations-to-make-network-connected) | Use Union-Find |
| Regions Cut By Slashes | Medium | [LeetCode 959](https://leetcode.com/problems/regions-cut-by-slashes) | Grid to graph |
| Critical Connections | Hard | [LeetCode 1192](https://leetcode.com/problems/critical-connections-in-a-network) | Find bridges |

### Recommended Practice Order
1. Start with "Graph Valid Tree" for basic cycle detection
2. Move to "Redundant Connection" for finding the edge
3. Challenge yourself with "Number of Operations to Make Network Connected"

## Related Topics

- [Cycle Detection (Directed)](./07-cycle-detection-directed.md) - Different algorithm for directed graphs
- [Union-Find](./14-union-find.md) - Alternative cycle detection approach
- [Connected Components](./05-connected-components.md) - Check connectivity alongside cycles
- [DFS](./04-dfs.md) - Base traversal for cycle detection
