# Prim's Algorithm

## Overview

Prim's algorithm finds the **Minimum Spanning Tree (MST)** of a connected, undirected, weighted graph. The MST is a subset of edges that connects all vertices with the minimum total edge weight, without forming any cycles.

Prim's algorithm uses a **greedy approach**: starting from an arbitrary vertex, it repeatedly adds the minimum-weight edge that connects a vertex in the MST to a vertex outside it. This continues until all vertices are included.

MST problems appear in network design (connecting cities with minimum cable), clustering, and approximation algorithms for NP-hard problems. Prim's is particularly efficient for dense graphs when implemented with a priority queue.

## Time and Space Complexity

| Implementation | Time | Space |
|----------------|------|-------|
| Binary Heap | O((V + E) log V) | O(V + E) |
| Fibonacci Heap | O(E + V log V) | O(V) |
| Adjacency Matrix | O(V²) | O(V²) |

**Analysis:**
- With binary heap: each vertex extracted once, each edge relaxed once
- For dense graphs (E ≈ V²), the simple O(V²) version may be faster
- Similar complexity to Dijkstra's algorithm

## Key Concepts

### Minimum Spanning Tree Properties

1. **Spanning:** Includes all vertices
2. **Tree:** Has exactly V-1 edges, no cycles
3. **Minimum:** Total edge weight is minimized

```
Graph:              MST:
A --4-- B           A       B
|       |            \     /
2       5             2   3
|       |              \ /
C --3-- D              C---D
    1                    1
MST edges: A-C, C-D, D-B (total: 6)
```

### Cut Property

The **cut property** guarantees Prim's correctness:
- A cut divides vertices into two sets
- The minimum-weight edge crossing the cut is safe to add to MST
- Prim's always picks such minimum-weight crossing edges

### Prim's vs Kruskal's

| Aspect | Prim's | Kruskal's |
|--------|--------|-----------|
| Approach | Grow from one vertex | Merge forests globally |
| Best for | Dense graphs | Sparse graphs |
| Data structure | Priority queue | Union-Find |
| Time (binary heap) | O((V+E) log V) | O(E log E) |

## Implementation

```python
import heapq
from collections import defaultdict
from typing import List, Tuple, Set

def prim_mst(n: int, edges: List[List[int]]) -> Tuple[int, List[Tuple[int, int, int]]]:
    """
    Find Minimum Spanning Tree using Prim's algorithm.

    Args:
        n: Number of vertices (0 to n-1)
        edges: List of undirected edges [[u, v, weight], ...]

    Returns:
        Tuple of (total MST weight, list of MST edges)

    Time: O((V + E) log V)
    Space: O(V + E)
    """
    # Build adjacency list
    graph = defaultdict(list)
    for u, v, weight in edges:
        graph[u].append((v, weight))
        graph[v].append((u, weight))

    # Start from vertex 0
    mst_weight = 0
    mst_edges = []
    in_mst: Set[int] = set()

    # Min-heap: (weight, vertex, parent)
    # parent is used to record the edge
    heap = [(0, 0, -1)]  # Start from vertex 0 with no parent

    while heap and len(in_mst) < n:
        weight, u, parent = heapq.heappop(heap)

        if u in in_mst:
            continue

        in_mst.add(u)
        mst_weight += weight

        if parent != -1:
            mst_edges.append((parent, u, weight))

        for v, edge_weight in graph[u]:
            if v not in in_mst:
                heapq.heappush(heap, (edge_weight, v, u))

    # Check if MST exists (graph is connected)
    if len(in_mst) != n:
        return -1, []  # Graph is not connected

    return mst_weight, mst_edges


def prim_mst_simple(n: int, edges: List[List[int]]) -> int:
    """
    Simple Prim's returning only MST weight.
    """
    graph = defaultdict(list)
    for u, v, w in edges:
        graph[u].append((v, w))
        graph[v].append((u, w))

    total = 0
    visited = set([0])
    heap = [(w, v) for v, w in graph[0]]
    heapq.heapify(heap)

    while heap and len(visited) < n:
        weight, u = heapq.heappop(heap)
        if u in visited:
            continue

        visited.add(u)
        total += weight

        for v, w in graph[u]:
            if v not in visited:
                heapq.heappush(heap, (w, v))

    return total if len(visited) == n else -1


def min_cost_connect_points(points: List[List[int]]) -> int:
    """
    Min Cost to Connect All Points (LeetCode 1584).
    Connect all points with minimum total Manhattan distance.
    """
    n = len(points)

    def manhattan(i: int, j: int) -> int:
        return abs(points[i][0] - points[j][0]) + abs(points[i][1] - points[j][1])

    # Build complete graph (all pairs connected)
    total = 0
    visited = set([0])
    # Heap: (distance, point_index)
    heap = [(manhattan(0, i), i) for i in range(1, n)]
    heapq.heapify(heap)

    while heap and len(visited) < n:
        dist, u = heapq.heappop(heap)
        if u in visited:
            continue

        visited.add(u)
        total += dist

        for v in range(n):
            if v not in visited:
                heapq.heappush(heap, (manhattan(u, v), v))

    return total


def prim_with_matrix(n: int, matrix: List[List[int]]) -> int:
    """
    Prim's with adjacency matrix input.
    O(V²) implementation good for dense graphs.
    """
    INF = float('inf')

    # min_edge[v] = minimum edge weight to connect v to MST
    min_edge = [INF] * n
    in_mst = [False] * n

    min_edge[0] = 0
    total = 0

    for _ in range(n):
        # Find minimum edge not in MST
        u = -1
        for v in range(n):
            if not in_mst[v] and (u == -1 or min_edge[v] < min_edge[u]):
                u = v

        if min_edge[u] == INF:
            return -1  # Not connected

        in_mst[u] = True
        total += min_edge[u]

        # Update min_edge for neighbors
        for v in range(n):
            if matrix[u][v] > 0 and not in_mst[v]:
                min_edge[v] = min(min_edge[v], matrix[u][v])

    return total


# Example usage
if __name__ == "__main__":
    # Simple graph
    edges = [[0, 1, 4], [0, 2, 2], [1, 2, 5], [1, 3, 10], [2, 3, 3]]
    total, mst_edges = prim_mst(4, edges)
    print(f"MST total weight: {total}")
    print(f"MST edges: {mst_edges}")

    # Min cost to connect points
    points = [[0, 0], [2, 2], [3, 10], [5, 2], [7, 0]]
    cost = min_cost_connect_points(points)
    print(f"Min cost to connect points: {cost}")
```

### Lazy vs Eager Prim's

```python
def prim_eager(n: int, edges: List[List[int]]) -> int:
    """
    Eager Prim's with indexed priority queue.
    Updates existing entries instead of adding duplicates.
    More efficient but more complex.
    """
    from typing import Dict

    graph = defaultdict(list)
    for u, v, w in edges:
        graph[u].append((v, w))
        graph[v].append((u, w))

    # Track best edge to each vertex
    min_cost: Dict[int, int] = {0: 0}
    in_mst: Set[int] = set()
    heap = [(0, 0)]
    total = 0

    while heap and len(in_mst) < n:
        cost, u = heapq.heappop(heap)

        if u in in_mst:
            continue

        in_mst.add(u)
        total += cost

        for v, w in graph[u]:
            if v not in in_mst:
                if v not in min_cost or w < min_cost[v]:
                    min_cost[v] = w
                    heapq.heappush(heap, (w, v))

    return total if len(in_mst) == n else -1
```

## Common Patterns

### Pattern 1: Connect All Points/Nodes
**When to use:** Minimum cost to connect all elements.

**Approach:**
1. Model as complete graph or build edges from connections
2. Run Prim's from any vertex
3. Total MST weight is the answer

**Example problems:** Min Cost to Connect Points, Connecting Cities

### Pattern 2: Network Design
**When to use:** Minimum cable/road to connect all locations.

**Approach:**
1. Build graph with locations as vertices, costs as weights
2. Find MST
3. MST edges are the connections to build

**Example problems:** Minimum Cost to Connect Sticks (with modification)

### Pattern 3: Verify MST Properties
**When to use:** Check if given edges form a valid MST.

**Approach:**
1. MST has exactly V-1 edges
2. MST connects all vertices
3. Total weight should be minimum (compare with Prim's output)

**Example problems:** Validate spanning tree

## Interview Tips

### Questions to Ask the Interviewer
- "Is the graph guaranteed to be connected?"
- "Are edge weights non-negative?" (usually yes for MST)
- "Should I return the edges or just the total weight?"
- "Can there be multiple edges between same vertices?"

### Common Mistakes to Avoid
- Forgetting to handle disconnected graphs
- Not marking vertices as visited before processing neighbors
- Adding edges to vertices already in MST
- Using directed graph logic for undirected MST

### Optimization Opportunities
- For complete graphs, use O(V²) version
- Lazy Prim's is simpler, eager Prim's is more efficient
- For sparse graphs, Kruskal's may be simpler

### What Interviewers Look For
- Correct use of priority queue
- Understanding of MST properties
- Proper handling of visited set
- Knowledge of when to use Prim's vs Kruskal's

## Corner Cases

- **Single vertex:** MST weight is 0
- **Disconnected graph:** No valid MST (return -1 or error)
- **Multiple MSTs:** Same total weight, different edges (any is valid)
- **All edges same weight:** Any spanning tree is MST
- **Negative weights:** Algorithm still works (but unusual for MST)
- **Self-loops:** Ignore them (never in MST)

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Min Cost to Connect All Points | Medium | [LeetCode 1584](https://leetcode.com/problems/min-cost-to-connect-all-points) | Classic Prim's |
| Connecting Cities With Minimum Cost | Medium | [LeetCode 1135](https://leetcode.com/problems/connecting-cities-with-minimum-cost) | Standard MST |
| Minimum Spanning Tree | Medium | [GeeksforGeeks](https://www.geeksforgeeks.org/prims-minimum-spanning-tree-mst-greedy-algo-5/) | Basic implementation |
| Optimize Water Distribution | Hard | [LeetCode 1168](https://leetcode.com/problems/optimize-water-distribution-in-a-village) | MST with virtual node |
| Find Critical and Pseudo-Critical Edges | Hard | [LeetCode 1489](https://leetcode.com/problems/find-critical-and-pseudo-critical-edges-in-minimum-spanning-tree) | MST edge analysis |

### Recommended Practice Order
1. Start with "Min Cost to Connect All Points" for basic Prim's
2. Practice "Connecting Cities" for standard MST
3. Challenge yourself with "Find Critical and Pseudo-Critical Edges"

## Related Topics

- [Kruskal's Algorithm](./13-kruskals-algorithm.md) - Alternative MST algorithm
- [Union-Find](./14-union-find.md) - Used in Kruskal's
- [Dijkstra's Algorithm](./09-dijkstra.md) - Similar greedy structure
- [Heaps](../09-heaps/README.md) - Priority queue implementation
