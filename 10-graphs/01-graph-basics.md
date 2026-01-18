# Graph Basics

## Overview

A graph is a non-linear data structure consisting of **vertices** (nodes) and **edges** (connections between vertices). Graphs model relationships between entities—social networks, road maps, web pages, dependencies, and countless other real-world structures.

Unlike trees, graphs can have cycles, multiple paths between nodes, and disconnected components. This flexibility makes them powerful but also more complex to work with. Understanding graph terminology and properties is essential before tackling graph algorithms.

Graphs appear in 15-20% of technical interviews and are a favorite topic at companies like Google, Facebook, and Amazon. Problems range from simple traversals to complex shortest-path and connectivity questions.

## Time and Space Complexity

| Operation | Adjacency List | Adjacency Matrix |
|-----------|---------------|------------------|
| Add Vertex | O(1) | O(V²) |
| Add Edge | O(1) | O(1) |
| Remove Vertex | O(V + E) | O(V²) |
| Remove Edge | O(E) | O(1) |
| Check Edge Exists | O(degree) | O(1) |
| Get All Neighbors | O(degree) | O(V) |
| Space | O(V + E) | O(V²) |

**Analysis:**
- Adjacency lists are space-efficient for sparse graphs (E << V²)
- Adjacency matrices provide O(1) edge lookup but use O(V²) space
- Most interview problems use adjacency lists

## Key Concepts

### Vertices and Edges

**Vertices (Nodes):** The fundamental units of a graph, representing entities.

**Edges:** Connections between vertices, representing relationships.

```
Vertices: {A, B, C, D}
Edges: {(A,B), (B,C), (C,D), (A,D)}

    A --- B
    |     |
    D --- C
```

### Directed vs Undirected Graphs

**Undirected Graph:** Edges have no direction. If there's an edge between A and B, you can traverse both ways.

**Directed Graph (Digraph):** Edges have direction. An edge from A to B doesn't imply an edge from B to A.

```
Undirected:         Directed:
A --- B             A --> B
|     |             |     |
D --- C             v     v
                    D --> C
```

### Weighted vs Unweighted Graphs

**Unweighted:** All edges are equal (or have weight 1).

**Weighted:** Edges have associated costs/distances.

```
Weighted graph:
    A --5-- B
    |       |
    3       2
    |       |
    D --4-- C
```

### Graph Degree

**Degree:** Number of edges connected to a vertex.

**In-degree (directed):** Number of incoming edges.

**Out-degree (directed):** Number of outgoing edges.

```
    A --> B --> C
    |     ^
    v     |
    D ----+

Degrees:
- A: in=0, out=2
- B: in=2, out=1
- C: in=1, out=0
- D: in=1, out=1
```

### Special Graph Types

| Type | Description | Example |
|------|-------------|---------|
| **DAG** | Directed Acyclic Graph | Task dependencies |
| **Tree** | Connected acyclic graph | File system |
| **Bipartite** | Vertices split into two sets | Matching problems |
| **Complete** | Every pair connected | K_n has n(n-1)/2 edges |
| **Sparse** | E << V² | Road networks |
| **Dense** | E ≈ V² | Social networks |

## Implementation

```python
from collections import defaultdict
from typing import List, Dict, Set, Tuple

class Graph:
    """
    Undirected graph using adjacency list representation.

    Adjacency list maps each vertex to a list of its neighbors.
    Efficient for sparse graphs and most interview problems.
    """

    def __init__(self):
        """Initialize empty graph with defaultdict for auto-creation."""
        self.graph: Dict[int, List[int]] = defaultdict(list)
        self.vertices: Set[int] = set()

    def add_vertex(self, v: int) -> None:
        """
        Add a vertex to the graph.

        Time: O(1)
        """
        self.vertices.add(v)
        # Ensure vertex exists in adjacency list
        _ = self.graph[v]

    def add_edge(self, u: int, v: int) -> None:
        """
        Add an undirected edge between u and v.

        Time: O(1)
        """
        self.vertices.add(u)
        self.vertices.add(v)
        self.graph[u].append(v)
        self.graph[v].append(u)

    def remove_edge(self, u: int, v: int) -> None:
        """
        Remove edge between u and v if it exists.

        Time: O(degree)
        """
        if v in self.graph[u]:
            self.graph[u].remove(v)
        if u in self.graph[v]:
            self.graph[v].remove(u)

    def has_edge(self, u: int, v: int) -> bool:
        """
        Check if edge exists between u and v.

        Time: O(degree)
        """
        return v in self.graph[u]

    def get_neighbors(self, v: int) -> List[int]:
        """
        Get all neighbors of vertex v.

        Time: O(1)
        """
        return self.graph[v]

    def degree(self, v: int) -> int:
        """
        Get degree of vertex v.

        Time: O(1)
        """
        return len(self.graph[v])

    def __str__(self) -> str:
        """String representation of the graph."""
        result = []
        for v in sorted(self.graph.keys()):
            neighbors = sorted(self.graph[v])
            result.append(f"{v}: {neighbors}")
        return "\n".join(result)


class DirectedGraph:
    """
    Directed graph using adjacency list representation.
    """

    def __init__(self):
        self.graph: Dict[int, List[int]] = defaultdict(list)
        self.vertices: Set[int] = set()

    def add_edge(self, u: int, v: int) -> None:
        """Add directed edge from u to v."""
        self.vertices.add(u)
        self.vertices.add(v)
        self.graph[u].append(v)

    def in_degree(self, v: int) -> int:
        """Count incoming edges to v."""
        count = 0
        for u in self.graph:
            if v in self.graph[u]:
                count += 1
        return count

    def out_degree(self, v: int) -> int:
        """Count outgoing edges from v."""
        return len(self.graph[v])


# Example usage
if __name__ == "__main__":
    # Build undirected graph
    g = Graph()
    edges = [(0, 1), (0, 2), (1, 2), (2, 3)]
    for u, v in edges:
        g.add_edge(u, v)

    print("Graph:")
    print(g)
    print(f"\nDegree of vertex 2: {g.degree(2)}")
    print(f"Neighbors of vertex 2: {g.get_neighbors(2)}")
    print(f"Edge (0, 1) exists: {g.has_edge(0, 1)}")
    print(f"Edge (0, 3) exists: {g.has_edge(0, 3)}")
```

### Building Graphs from Common Input Formats

```python
from collections import defaultdict
from typing import List

def from_edge_list(edges: List[List[int]], directed: bool = False) -> dict:
    """Build graph from edge list [[u, v], ...]."""
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        if not directed:
            graph[v].append(u)
    return graph


def from_adjacency_matrix(matrix: List[List[int]]) -> dict:
    """Build graph from adjacency matrix."""
    n = len(matrix)
    graph = defaultdict(list)
    for i in range(n):
        for j in range(n):
            if matrix[i][j]:
                graph[i].append(j)
    return graph


def grid_to_graph(grid: List[List[int]]) -> dict:
    """
    Convert grid to graph.
    Each cell is a vertex, edges to 4-directional neighbors.
    """
    if not grid or not grid[0]:
        return {}

    rows, cols = len(grid), len(grid[0])
    graph = defaultdict(list)
    directions = [(0, 1), (1, 0), (0, -1), (-1, 0)]

    for r in range(rows):
        for c in range(cols):
            if grid[r][c]:  # If cell is valid (e.g., not obstacle)
                node = r * cols + c
                for dr, dc in directions:
                    nr, nc = r + dr, c + dc
                    if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc]:
                        neighbor = nr * cols + nc
                        graph[node].append(neighbor)

    return graph
```

## Common Patterns

### Pattern 1: Edge List to Adjacency List
**When to use:** LeetCode often gives edges as `[[u, v], ...]`.

**Approach:**
1. Create defaultdict(list)
2. For each edge, add both directions (undirected) or one direction (directed)
3. Handle weighted edges with tuples: `graph[u].append((v, weight))`

**Example problems:** Course Schedule, Clone Graph, Network Delay Time

### Pattern 2: Grid as Graph
**When to use:** 2D matrix problems where you move between cells.

**Approach:**
1. Each cell (r, c) is a vertex
2. 4-directional (or 8-directional) neighbors are edges
3. Use `r * cols + c` to convert 2D to 1D index

**Example problems:** Number of Islands, Rotting Oranges, Shortest Path in Binary Matrix

### Pattern 3: Implicit Graph
**When to use:** Graph is defined by rules, not explicitly given.

**Approach:**
1. Define a function to generate neighbors
2. BFS/DFS without building full adjacency list
3. Common in word ladder, puzzle problems

**Example problems:** Word Ladder, Open the Lock, Sliding Puzzle

## Interview Tips

### Questions to Ask the Interviewer
- "Is the graph directed or undirected?"
- "Can there be self-loops or multiple edges between same vertices?"
- "Is the graph connected or could it have multiple components?"
- "Are edge weights positive, or could they be negative/zero?"
- "How is the input given—edge list, adjacency list, or matrix?"

### Common Mistakes to Avoid
- Forgetting to handle disconnected components
- Not adding both directions for undirected graphs
- Index errors when converting between representations
- Assuming 0-indexed vs 1-indexed vertices

### Optimization Opportunities
- Use adjacency list for sparse graphs (most interview problems)
- Use adjacency matrix when you need O(1) edge queries
- For grids, avoid building explicit graph—traverse directly

### What Interviewers Look For
- Clear understanding of graph types and representations
- Correct choice of representation for the problem
- Clean code for building graphs from input
- Awareness of space/time tradeoffs

## Corner Cases

- **Empty graph:** No vertices or edges
- **Single vertex:** Graph with one node, no edges
- **Disconnected graph:** Multiple components, no path between some pairs
- **Self-loops:** Edge from vertex to itself
- **Parallel edges:** Multiple edges between same pair of vertices
- **Dense graph:** E ≈ V², matrix might be better
- **Isolated vertices:** Vertices with no edges

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Find the Town Judge | Easy | [LeetCode 997](https://leetcode.com/problems/find-the-town-judge) | In-degree and out-degree |
| Find Center of Star Graph | Easy | [LeetCode 1791](https://leetcode.com/problems/find-center-of-star-graph) | Degree analysis |
| Find if Path Exists in Graph | Easy | [LeetCode 1971](https://leetcode.com/problems/find-if-path-exists-in-graph) | Basic connectivity |
| Keys and Rooms | Medium | [LeetCode 841](https://leetcode.com/problems/keys-and-rooms) | Graph traversal |
| All Paths From Source to Target | Medium | [LeetCode 797](https://leetcode.com/problems/all-paths-from-source-to-target) | DAG traversal |

### Recommended Practice Order
1. Start with "Find the Town Judge" to understand degree concepts
2. Move to "Find if Path Exists" for basic graph traversal
3. Challenge yourself with "All Paths From Source to Target"

## Related Topics

- [Graph Representations](./02-graph-representations.md) - Detailed comparison of representations
- [BFS](./03-bfs.md) - Breadth-first search traversal
- [DFS](./04-dfs.md) - Depth-first search traversal
- [Trees](../08-trees/README.md) - Trees are special graphs
