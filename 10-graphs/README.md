# Graphs

Welcome to the Graphs section! Graphs are one of the most versatile data structures in computer science, modeling relationships between entities. They are fundamental for social networks, maps, dependencies, and countless other applications.

## What You'll Learn

- **Graph fundamentals** - Vertices, edges, directed vs undirected, weighted graphs
- **Representations** - Adjacency list, adjacency matrix, edge list
- **Traversal algorithms** - BFS, DFS, and their applications
- **Shortest path algorithms** - Dijkstra, Bellman-Ford, Floyd-Warshall
- **Minimum spanning trees** - Prim's and Kruskal's algorithms
- **Advanced topics** - Topological sort, cycle detection, strongly connected components

## Prerequisites

- [Fundamentals](../01-fundamentals/README.md) - Big-O notation, recursion basics
- [Queues](../07-queues/README.md) - BFS uses queues
- [Stacks](../06-stacks/README.md) - Iterative DFS uses stacks
- [Heaps](../09-heaps/README.md) - Dijkstra's and Prim's use priority queues

## Topics

| # | Topic | Description | Key Concepts |
|---|-------|-------------|--------------|
| 01 | [Graph Basics](./01-graph-basics.md) | Vertices, edges, graph types | Directed, undirected, weighted, degree |
| 02 | [Graph Representations](./02-graph-representations.md) | Adjacency list, matrix, edge list | Space/time tradeoffs, when to use each |
| 03 | [Breadth-First Search](./03-bfs.md) | Level-by-level traversal | Queue-based, shortest path in unweighted |
| 04 | [Depth-First Search](./04-dfs.md) | Explore as deep as possible | Recursive and iterative, backtracking |
| 05 | [Connected Components](./05-connected-components.md) | Finding components in undirected graphs | DFS/BFS marking, counting components |
| 06 | [Cycle Detection (Undirected)](./06-cycle-detection-undirected.md) | Detecting cycles in undirected graphs | DFS with parent, Union-Find approach |
| 07 | [Cycle Detection (Directed)](./07-cycle-detection-directed.md) | Detecting cycles in directed graphs | Three colors: white, gray, black |
| 08 | [Topological Sort](./08-topological-sort.md) | Linear ordering of dependencies | Kahn's algorithm, DFS approach |
| 09 | [Dijkstra's Algorithm](./09-dijkstra.md) | Shortest path (non-negative weights) | Priority queue, greedy approach |
| 10 | [Bellman-Ford Algorithm](./10-bellman-ford.md) | Shortest path with negative weights | Relax all edges V-1 times, negative cycle detection |
| 11 | [Floyd-Warshall Algorithm](./11-floyd-warshall.md) | All-pairs shortest path | Dynamic programming, intermediate vertices |
| 12 | [Prim's Algorithm](./12-prims-algorithm.md) | Minimum spanning tree | Greedy, priority queue, grow from one vertex |
| 13 | [Kruskal's Algorithm](./13-kruskals-algorithm.md) | Minimum spanning tree with Union-Find | Sort edges, Union-Find for cycle detection |
| 14 | [Union-Find (Disjoint Set)](./14-union-find.md) | Disjoint set data structure | Path compression, union by rank |
| 15 | [Bipartite Check](./15-bipartite-check.md) | Two-coloring a graph | BFS/DFS coloring, odd cycle detection |
| 16 | [Strongly Connected Components](./16-strongly-connected-components.md) | SCCs in directed graphs | Kosaraju's algorithm, finish time ordering |
| 17 | [Articulation Points and Bridges](./17-articulation-points.md) | Cut vertices and edges | Tarjan's algorithm, low-link values |
| 18 | [Shortest Path in Unweighted Graph](./18-shortest-path-unweighted.md) | BFS for shortest path | Level-based distance, path reconstruction |
| 19 | [Graph Cloning](./19-graph-cloning.md) | Deep copy of a graph | HashMap for visited, DFS/BFS cloning |
| 20 | [Island Problems](./20-island-problems.md) | Grid-based graph problems | Number of islands, max area, perimeter |

## Learning Path

```
┌─────────────────────────────────────────┐
│        Graph Basics + Representations    │  ← Start here
└─────────────────────┬───────────────────┘
                      ↓
┌─────────────────────────────────────────┐
│             BFS and DFS                  │  ← Core traversals
└───────────────────┬─────────────────────┘
                    ↓
    ┌───────────────┼───────────────┐
    ↓               ↓               ↓
┌─────────┐   ┌───────────┐   ┌───────────┐
│Connected│   │   Cycle   │   │Topological│
│Components│  │ Detection │   │   Sort    │
└─────────┘   └───────────┘   └───────────┘
                    ↓
┌─────────────────────────────────────────┐
│           Shortest Path Algorithms       │
│    Dijkstra → Bellman-Ford → Floyd      │
└───────────────────┬─────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│         Minimum Spanning Trees           │
│         Prim's and Kruskal's             │
└───────────────────┬─────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│           Advanced Topics                │
│    Union-Find, SCCs, Bridges, Bipartite  │
└───────────────────┬─────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│         Interview Patterns               │
│    Cloning, Islands, Grid Problems       │
└─────────────────────────────────────────┘
```

## Why Graphs Matter

Graphs are crucial for interviews because:

1. **Versatility** - Model networks, dependencies, relationships, maps
2. **Algorithm diversity** - BFS, DFS, shortest path, MST, topological sort
3. **High frequency** - Appear in 15-20% of technical interviews
4. **Real-world applications** - Social networks, routing, scheduling, recommendations

## Quick Reference

### Graph Creation in Python

```python
from collections import defaultdict

# Adjacency list (most common)
graph = defaultdict(list)
graph[0].append(1)  # Edge from 0 to 1
graph[1].append(0)  # For undirected, add both directions

# From edge list
edges = [(0, 1), (1, 2), (2, 0)]
graph = defaultdict(list)
for u, v in edges:
    graph[u].append(v)
    graph[v].append(u)  # Undirected

# Adjacency matrix
n = 4
matrix = [[0] * n for _ in range(n)]
matrix[0][1] = 1  # Edge from 0 to 1
```

### BFS Template

```python
from collections import deque

def bfs(graph, start):
    visited = {start}
    queue = deque([start])

    while queue:
        node = queue.popleft()
        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)
```

### DFS Template

```python
def dfs(graph, start, visited=None):
    if visited is None:
        visited = set()
    visited.add(start)

    for neighbor in graph[start]:
        if neighbor not in visited:
            dfs(graph, neighbor, visited)
```

### Complexity Summary

| Algorithm | Time | Space | Notes |
|-----------|------|-------|-------|
| BFS | O(V + E) | O(V) | Shortest path unweighted |
| DFS | O(V + E) | O(V) | Backtracking, components |
| Dijkstra | O((V + E) log V) | O(V) | Non-negative weights |
| Bellman-Ford | O(V × E) | O(V) | Handles negative weights |
| Floyd-Warshall | O(V³) | O(V²) | All-pairs shortest |
| Topological Sort | O(V + E) | O(V) | DAG only |
| Union-Find | O(α(n)) | O(V) | Near-constant per op |

## Common Patterns

1. **"Shortest path"** → BFS (unweighted) or Dijkstra (weighted)
2. **"Is there a path"** → BFS or DFS
3. **"All paths"** → DFS with backtracking
4. **"Dependencies/ordering"** → Topological sort
5. **"Detect cycle"** → DFS with colors (directed) or Union-Find (undirected)
6. **"Connected groups"** → DFS/BFS for components or Union-Find
7. **"Minimum cost to connect"** → MST (Prim's or Kruskal's)
8. **"Grid traversal"** → Treat grid as graph, 4-directional moves

## Next Steps

After completing this section, you're ready to move on to:
- [Sorting](../11-sorting/README.md) - Topological sort is a graph-based sort
- [Dynamic Programming](../13-dynamic-programming/README.md) - Many graph problems use DP
- [Advanced Data Structures](../19-advanced-data-structures/README.md) - Segment trees, sparse tables
