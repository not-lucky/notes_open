# Graph Representations

## Overview

Graph representation is how we store a graph in memory. The choice of representation significantly impacts the time and space complexity of graph algorithms. There are three main representations: **adjacency list**, **adjacency matrix**, and **edge list**.

Each representation has tradeoffs. Adjacency lists are space-efficient for sparse graphs and provide fast neighbor iteration. Adjacency matrices offer O(1) edge lookup but use O(V²) space. Edge lists are simple but inefficient for most operations.

Understanding when to use each representation is crucial for interviews. Most problems use adjacency lists, but knowing all three helps you make informed decisions and discuss tradeoffs with interviewers.

## Time and Space Complexity

| Operation | Adjacency List | Adjacency Matrix | Edge List |
|-----------|---------------|------------------|-----------|
| Space | O(V + E) | O(V²) | O(E) |
| Add Edge | O(1) | O(1) | O(1) |
| Remove Edge | O(degree) | O(1) | O(E) |
| Check Edge | O(degree) | O(1) | O(E) |
| Get Neighbors | O(1) | O(V) | O(E) |
| Iterate All Edges | O(V + E) | O(V²) | O(E) |

**Analysis:**
- Adjacency list: Best for sparse graphs (E << V²), which is most interview problems
- Adjacency matrix: Best when you need O(1) edge lookup or for dense graphs
- Edge list: Best for algorithms that iterate over all edges (Kruskal's MST)

## Key Concepts

### Adjacency List

Maps each vertex to a list of its neighbors. Most common representation.

```python
# Using defaultdict
from collections import defaultdict
graph = defaultdict(list)
graph[0] = [1, 2]
graph[1] = [0, 2]
graph[2] = [0, 1, 3]
graph[3] = [2]

# Visual:
#   0 → [1, 2]
#   1 → [0, 2]
#   2 → [0, 1, 3]
#   3 → [2]
```

**Weighted adjacency list** uses tuples (neighbor, weight):
```python
graph[0] = [(1, 5), (2, 3)]  # Edge to 1 with weight 5, edge to 2 with weight 3
```

### Adjacency Matrix

2D array where `matrix[i][j]` indicates an edge from i to j.

```python
# 0 means no edge, 1 means edge exists
matrix = [
    [0, 1, 1, 0],  # Vertex 0 connects to 1, 2
    [1, 0, 1, 0],  # Vertex 1 connects to 0, 2
    [1, 1, 0, 1],  # Vertex 2 connects to 0, 1, 3
    [0, 0, 1, 0]   # Vertex 3 connects to 2
]

# For weighted graphs, store weights instead of 1
# Use infinity for no edge
INF = float('inf')
weighted = [
    [0,   5,   3, INF],
    [5,   0,   2, INF],
    [3,   2,   0,   4],
    [INF, INF, 4,   0]
]
```

### Edge List

List of all edges as tuples.

```python
# Unweighted
edges = [(0, 1), (0, 2), (1, 2), (2, 3)]

# Weighted: (source, destination, weight)
weighted_edges = [(0, 1, 5), (0, 2, 3), (1, 2, 2), (2, 3, 4)]
```

### Comparison Summary

| Aspect | Adjacency List | Adjacency Matrix | Edge List |
|--------|---------------|------------------|-----------|
| Space | O(V + E) | O(V²) | O(E) |
| Sparse graphs | ✓ Best | ✗ Wasteful | ✓ Good |
| Dense graphs | ✓ Good | ✓ Best | ✓ Good |
| Edge lookup | O(degree) | O(1) ✓ | O(E) |
| Find neighbors | O(1) ✓ | O(V) | O(E) |
| Add edge | O(1) ✓ | O(1) ✓ | O(1) ✓ |

## Implementation

```python
from collections import defaultdict
from typing import List, Tuple, Dict, Optional

class AdjacencyListGraph:
    """
    Graph using adjacency list representation.

    Best for: Sparse graphs, neighbor iteration, most interview problems.
    """

    def __init__(self, directed: bool = False):
        self.graph: Dict[int, List[int]] = defaultdict(list)
        self.directed = directed

    def add_edge(self, u: int, v: int) -> None:
        """Add edge between u and v. O(1)."""
        self.graph[u].append(v)
        if not self.directed:
            self.graph[v].append(u)

    def has_edge(self, u: int, v: int) -> bool:
        """Check if edge exists. O(degree)."""
        return v in self.graph[u]

    def neighbors(self, u: int) -> List[int]:
        """Get all neighbors of u. O(1)."""
        return self.graph[u]

    def remove_edge(self, u: int, v: int) -> None:
        """Remove edge between u and v. O(degree)."""
        if v in self.graph[u]:
            self.graph[u].remove(v)
        if not self.directed and u in self.graph[v]:
            self.graph[v].remove(u)


class AdjacencyMatrixGraph:
    """
    Graph using adjacency matrix representation.

    Best for: Dense graphs, O(1) edge lookup, Floyd-Warshall.
    """

    def __init__(self, num_vertices: int, directed: bool = False):
        self.n = num_vertices
        self.directed = directed
        self.matrix: List[List[int]] = [[0] * num_vertices for _ in range(num_vertices)]

    def add_edge(self, u: int, v: int, weight: int = 1) -> None:
        """Add edge between u and v. O(1)."""
        self.matrix[u][v] = weight
        if not self.directed:
            self.matrix[v][u] = weight

    def has_edge(self, u: int, v: int) -> bool:
        """Check if edge exists. O(1)."""
        return self.matrix[u][v] != 0

    def neighbors(self, u: int) -> List[int]:
        """Get all neighbors of u. O(V)."""
        return [v for v in range(self.n) if self.matrix[u][v] != 0]

    def remove_edge(self, u: int, v: int) -> None:
        """Remove edge between u and v. O(1)."""
        self.matrix[u][v] = 0
        if not self.directed:
            self.matrix[v][u] = 0


class EdgeListGraph:
    """
    Graph using edge list representation.

    Best for: Algorithms that iterate all edges (Kruskal's MST).
    """

    def __init__(self, directed: bool = False):
        self.edges: List[Tuple[int, int]] = []
        self.weighted_edges: List[Tuple[int, int, int]] = []
        self.directed = directed

    def add_edge(self, u: int, v: int, weight: Optional[int] = None) -> None:
        """Add edge. O(1)."""
        if weight is None:
            self.edges.append((u, v))
        else:
            self.weighted_edges.append((u, v, weight))

    def has_edge(self, u: int, v: int) -> bool:
        """Check if edge exists. O(E)."""
        if self.edges:
            if self.directed:
                return (u, v) in self.edges
            return (u, v) in self.edges or (v, u) in self.edges
        else:
            for edge in self.weighted_edges:
                if self.directed:
                    if edge[0] == u and edge[1] == v:
                        return True
                else:
                    if (edge[0] == u and edge[1] == v) or (edge[0] == v and edge[1] == u):
                        return True
        return False

    def get_edges(self) -> List[Tuple[int, int]]:
        """Get all edges. O(1)."""
        return self.edges if self.edges else [(e[0], e[1]) for e in self.weighted_edges]


def convert_edge_list_to_adj_list(
    edges: List[List[int]],
    directed: bool = False
) -> Dict[int, List[int]]:
    """
    Convert edge list to adjacency list.
    Common transformation for LeetCode problems.
    """
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        if not directed:
            graph[v].append(u)
    return graph


def convert_matrix_to_adj_list(matrix: List[List[int]]) -> Dict[int, List[int]]:
    """Convert adjacency matrix to adjacency list."""
    n = len(matrix)
    graph = defaultdict(list)
    for i in range(n):
        for j in range(n):
            if matrix[i][j] != 0:
                graph[i].append(j)
    return graph


# Example usage
if __name__ == "__main__":
    # Build from edge list (common LeetCode input format)
    edges = [[0, 1], [0, 2], [1, 2], [2, 3]]
    adj_list = convert_edge_list_to_adj_list(edges)

    print("Adjacency List:")
    for v in sorted(adj_list.keys()):
        print(f"  {v}: {adj_list[v]}")

    # Build adjacency matrix
    matrix_graph = AdjacencyMatrixGraph(4)
    for u, v in edges:
        matrix_graph.add_edge(u, v)

    print("\nAdjacency Matrix:")
    for row in matrix_graph.matrix:
        print(f"  {row}")
```

## Common Patterns

### Pattern 1: Build Graph from Edge List
**When to use:** Most LeetCode problems give edges as `[[u, v], ...]`.

**Approach:**
```python
from collections import defaultdict

def build_graph(edges, directed=False):
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        if not directed:
            graph[v].append(u)
    return graph
```

**Example problems:** Course Schedule, Number of Provinces, Clone Graph

### Pattern 2: Weighted Graph with Costs
**When to use:** Problems with edge weights (distances, costs).

**Approach:**
```python
def build_weighted_graph(edges):
    """edges: [[u, v, weight], ...]"""
    graph = defaultdict(list)
    for u, v, w in edges:
        graph[u].append((v, w))
        graph[v].append((u, w))  # If undirected
    return graph
```

**Example problems:** Network Delay Time, Cheapest Flights, Path with Maximum Probability

### Pattern 3: Matrix as Graph (No Explicit Build)
**When to use:** Grid problems where you don't need to pre-build the graph.

**Approach:**
```python
def get_neighbors(grid, r, c):
    """Generate neighbors on-the-fly."""
    rows, cols = len(grid), len(grid[0])
    directions = [(0, 1), (1, 0), (0, -1), (-1, 0)]
    for dr, dc in directions:
        nr, nc = r + dr, c + dc
        if 0 <= nr < rows and 0 <= nc < cols:
            yield nr, nc
```

**Example problems:** Number of Islands, Rotting Oranges, Shortest Path in Binary Matrix

## Interview Tips

### Questions to Ask the Interviewer
- "What's the expected number of vertices and edges?"
- "Is the graph sparse or dense?"
- "Will I need to frequently check if an edge exists?"
- "How is the input provided—edge list, matrix, or something else?"

### Common Mistakes to Avoid
- Using adjacency matrix for sparse graphs (wastes space)
- Forgetting to add both directions for undirected graphs
- Not handling disconnected vertices (they might not appear in edge list)
- Off-by-one errors with 0-indexed vs 1-indexed vertices

### Optimization Opportunities
- For sparse graphs, always prefer adjacency list
- Use `defaultdict(list)` to avoid key existence checks
- For weighted graphs, use `(neighbor, weight)` tuples
- Convert edge list to adjacency list at the start of your solution

### What Interviewers Look For
- Correct choice of representation for the problem
- Understanding of time/space tradeoffs
- Clean, bug-free conversion code
- Awareness of when to use each representation

## Corner Cases

- **Empty graph:** Handle graphs with no edges
- **Single vertex:** Vertex with no edges
- **Disconnected vertices:** Vertices not in any edge (might need separate handling)
- **Self-loops:** Edge from vertex to itself (`matrix[i][i] = 1`)
- **Parallel edges:** Multiple edges between same vertices (use list, not set)
- **0-indexed vs 1-indexed:** LeetCode often uses 1-indexed vertices

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Find the Town Judge | Easy | [LeetCode 997](https://leetcode.com/problems/find-the-town-judge) | Practice degree calculation |
| Find Center of Star Graph | Easy | [LeetCode 1791](https://leetcode.com/problems/find-center-of-star-graph) | Quick edge list analysis |
| All Paths From Source to Target | Medium | [LeetCode 797](https://leetcode.com/problems/all-paths-from-source-to-target) | Use given adjacency list directly |
| Course Schedule | Medium | [LeetCode 207](https://leetcode.com/problems/course-schedule) | Build graph from edge list |
| Network Delay Time | Medium | [LeetCode 743](https://leetcode.com/problems/network-delay-time) | Weighted graph construction |

### Recommended Practice Order
1. Start with "Find the Town Judge" for basic edge analysis
2. Move to "Course Schedule" to practice building adjacency lists
3. Challenge yourself with "Network Delay Time" for weighted graphs

## Related Topics

- [Graph Basics](./01-graph-basics.md) - Fundamental graph concepts
- [BFS](./03-bfs.md) - Traversal that iterates neighbors
- [Dijkstra's Algorithm](./09-dijkstra.md) - Uses weighted adjacency list
- [Floyd-Warshall](./11-floyd-warshall.md) - Uses adjacency matrix
