# Floyd-Warshall Algorithm

## Overview

The Floyd-Warshall algorithm finds the shortest paths between **all pairs** of vertices in a weighted graph. It works with both positive and negative edge weights (but not negative cycles) and uses dynamic programming to systematically consider all possible intermediate vertices.

While single-source algorithms like Dijkstra and Bellman-Ford find paths from one source, Floyd-Warshall computes the entire distance matrix in O(V³) time. This makes it ideal for dense graphs or when you need distances between all pairs of vertices.

Floyd-Warshall is used in routing protocols, transitive closure computation, and problems requiring reachability between all vertex pairs. Its elegance lies in its simple triple-nested loop implementation.

## Time and Space Complexity

| Operation | Time | Space |
|-----------|------|-------|
| All-pairs shortest paths | O(V³) | O(V²) |
| With path reconstruction | O(V³) | O(V²) |

**Analysis:**
- Three nested loops over V vertices: O(V³)
- Distance matrix requires O(V²) space
- Same complexity for sparse or dense graphs

## Key Concepts

### Dynamic Programming Formulation

Let `dist[k][i][j]` = shortest path from i to j using only vertices {0, 1, ..., k-1} as intermediates.

**Recurrence:**
```
dist[k][i][j] = min(
    dist[k-1][i][j],           // Don't use vertex k
    dist[k-1][i][k] + dist[k-1][k][j]  // Use vertex k
)
```

**Space optimization:** We only need the previous layer, so we can update in-place:
```python
dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j])
```

### Why This Works

For each intermediate vertex k:
- Either the shortest path from i to j doesn't go through k
- Or it goes through k, splitting into i→k and k→j

By considering all vertices as potential intermediates, we find all shortest paths.

```
Without k:   i -----> j  (direct or through {0..k-1})
With k:      i -----> k -----> j
```

### Detecting Negative Cycles

After Floyd-Warshall, if `dist[i][i] < 0` for any vertex i, there's a negative cycle:
- A path from i to i with negative length means a negative cycle through i

### Comparison with Other Algorithms

| Algorithm | Best For | Time |
|-----------|----------|------|
| Dijkstra (V times) | All-pairs, non-negative | O(V(V+E) log V) |
| Bellman-Ford (V times) | All-pairs, negative allowed | O(V² × E) |
| Floyd-Warshall | All-pairs, any graph | O(V³) |

Floyd-Warshall is simplest to implement and best for dense graphs.

## Implementation

```python
from typing import List, Tuple, Optional

def floyd_warshall(n: int, edges: List[List[int]]) -> List[List[float]]:
    """
    Find shortest distances between all pairs of vertices.

    Args:
        n: Number of vertices (0 to n-1)
        edges: List of directed edges [[u, v, weight], ...]

    Returns:
        2D distance matrix where dist[i][j] is shortest distance from i to j

    Time: O(V³)
    Space: O(V²)
    """
    INF = float('inf')

    # Initialize distance matrix
    dist = [[INF] * n for _ in range(n)]

    # Distance to self is 0
    for i in range(n):
        dist[i][i] = 0

    # Add edges
    for u, v, weight in edges:
        dist[u][v] = weight

    # Floyd-Warshall: try each vertex as intermediate
    for k in range(n):
        for i in range(n):
            for j in range(n):
                if dist[i][k] != INF and dist[k][j] != INF:
                    dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j])

    return dist


def floyd_warshall_with_path(
    n: int,
    edges: List[List[int]]
) -> Tuple[List[List[float]], List[List[int]]]:
    """
    Floyd-Warshall with path reconstruction.

    Returns:
        (distance matrix, next vertex matrix for path reconstruction)
    """
    INF = float('inf')

    dist = [[INF] * n for _ in range(n)]
    next_vertex = [[-1] * n for _ in range(n)]

    for i in range(n):
        dist[i][i] = 0
        next_vertex[i][i] = i

    for u, v, weight in edges:
        dist[u][v] = weight
        next_vertex[u][v] = v

    for k in range(n):
        for i in range(n):
            for j in range(n):
                if dist[i][k] != INF and dist[k][j] != INF:
                    if dist[i][k] + dist[k][j] < dist[i][j]:
                        dist[i][j] = dist[i][k] + dist[k][j]
                        next_vertex[i][j] = next_vertex[i][k]

    return dist, next_vertex


def reconstruct_path(
    next_vertex: List[List[int]],
    start: int,
    end: int
) -> List[int]:
    """
    Reconstruct shortest path from start to end using next_vertex matrix.
    """
    if next_vertex[start][end] == -1:
        return []  # No path

    path = [start]
    current = start
    while current != end:
        current = next_vertex[current][end]
        path.append(current)

    return path


def has_negative_cycle(dist: List[List[float]]) -> bool:
    """
    Check if graph has negative cycle after Floyd-Warshall.
    """
    n = len(dist)
    for i in range(n):
        if dist[i][i] < 0:
            return True
    return False


def transitive_closure(n: int, edges: List[List[int]]) -> List[List[bool]]:
    """
    Compute transitive closure: can vertex i reach vertex j?

    Returns:
        2D boolean matrix where reach[i][j] = True if path exists
    """
    reach = [[False] * n for _ in range(n)]

    # Self-reachable
    for i in range(n):
        reach[i][i] = True

    # Direct edges
    for u, v, _ in edges:
        reach[u][v] = True

    # Warshall's algorithm (Floyd-Warshall for reachability)
    for k in range(n):
        for i in range(n):
            for j in range(n):
                reach[i][j] = reach[i][j] or (reach[i][k] and reach[k][j])

    return reach


def find_city_with_fewest_neighbors(
    n: int,
    edges: List[List[int]],
    threshold: int
) -> int:
    """
    Find the City With the Smallest Number of Neighbors at a Threshold Distance.
    LeetCode 1334.
    """
    INF = float('inf')
    dist = [[INF] * n for _ in range(n)]

    for i in range(n):
        dist[i][i] = 0

    for u, v, w in edges:
        dist[u][v] = w
        dist[v][u] = w  # Undirected

    for k in range(n):
        for i in range(n):
            for j in range(n):
                if dist[i][k] != INF and dist[k][j] != INF:
                    dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j])

    # Count reachable cities within threshold for each city
    min_count = INF
    result = -1

    for city in range(n):
        count = sum(1 for j in range(n) if j != city and dist[city][j] <= threshold)
        if count <= min_count:
            min_count = count
            result = city  # Take larger index if tie

    return result


# Example usage
if __name__ == "__main__":
    # Simple weighted graph
    edges = [[0, 1, 3], [0, 2, 8], [1, 2, 2], [2, 0, 5], [2, 3, 1]]
    n = 4

    dist = floyd_warshall(n, edges)
    print("Distance matrix:")
    for row in dist:
        print([x if x != float('inf') else 'INF' for x in row])

    # With path reconstruction
    dist, next_v = floyd_warshall_with_path(n, edges)
    path = reconstruct_path(next_v, 0, 3)
    print(f"\nShortest path 0 to 3: {path}")
    print(f"Distance: {dist[0][3]}")
```

### Undirected Graph Version

```python
def floyd_warshall_undirected(n: int, edges: List[List[int]]) -> List[List[float]]:
    """
    Floyd-Warshall for undirected graph.
    """
    INF = float('inf')
    dist = [[INF] * n for _ in range(n)]

    for i in range(n):
        dist[i][i] = 0

    # Add edges in both directions
    for u, v, weight in edges:
        dist[u][v] = min(dist[u][v], weight)
        dist[v][u] = min(dist[v][u], weight)

    for k in range(n):
        for i in range(n):
            for j in range(n):
                if dist[i][k] != INF and dist[k][j] != INF:
                    dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j])

    return dist
```

## Common Patterns

### Pattern 1: All-Pairs Shortest Path
**When to use:** Need distances between all vertex pairs.

**Approach:**
1. Initialize distance matrix (0 for diagonal, edge weight for edges, inf otherwise)
2. Three nested loops: for each intermediate k, update all i-j pairs
3. Result is complete distance matrix

**Example problems:** Find the City, Network Connectivity

### Pattern 2: Transitive Closure
**When to use:** Determine if path exists between all pairs (reachability).

**Approach:**
1. Use boolean matrix instead of distances
2. `reach[i][j] = reach[i][j] or (reach[i][k] and reach[k][j])`
3. True means path exists

**Example problems:** Course prerequisites (can course A lead to B?)

### Pattern 3: Graph Diameter
**When to use:** Find the longest shortest path in the graph.

**Approach:**
1. Run Floyd-Warshall
2. Find maximum finite value in distance matrix
3. That's the diameter

**Example problems:** Network diameter, graph eccentricity

## Interview Tips

### Questions to Ask the Interviewer
- "Do I need all pairs or just from one source?"
- "Are there negative edges? Negative cycles?"
- "Is the graph dense or sparse?" (affects algorithm choice)
- "Should I reconstruct paths or just distances?"

### Common Mistakes to Avoid
- Wrong loop order (k must be outermost)
- Not handling infinity properly in addition
- Forgetting self-loops (dist[i][i] = 0)
- Using Floyd-Warshall for single-source (overkill)

### Optimization Opportunities
- For sparse graphs, running Dijkstra V times may be faster
- Early termination if only checking reachability
- Can parallelize the inner loops

### What Interviewers Look For
- Correct understanding of DP formulation
- Proper loop order (k outermost)
- Handling of infinity values
- Knowledge of when to use Floyd-Warshall vs alternatives

## Corner Cases

- **Disconnected vertices:** Distance remains infinity
- **Self-loops with negative weight:** Creates negative cycle
- **No edges:** Only diagonal is 0, rest is infinity
- **Single vertex:** 1x1 matrix with value 0
- **Multiple edges:** Take minimum weight during initialization
- **Undirected graph:** Initialize both directions

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Find the City With Smallest Neighbors | Medium | [LeetCode 1334](https://leetcode.com/problems/find-the-city-with-the-smallest-number-of-neighbors-at-a-threshold-distance) | Classic Floyd-Warshall |
| Evaluate Division | Medium | [LeetCode 399](https://leetcode.com/problems/evaluate-division) | Can use Floyd-Warshall |
| Network Delay Time | Medium | [LeetCode 743](https://leetcode.com/problems/network-delay-time) | Floyd-Warshall or Dijkstra |
| Course Schedule IV | Medium | [LeetCode 1462](https://leetcode.com/problems/course-schedule-iv) | Transitive closure |
| Shortest Path Visiting All Nodes | Hard | [LeetCode 847](https://leetcode.com/problems/shortest-path-visiting-all-nodes) | Floyd + bitmask DP |

### Recommended Practice Order
1. Start with "Find the City" for basic implementation
2. Practice "Course Schedule IV" for transitive closure
3. Challenge yourself with "Shortest Path Visiting All Nodes"

## Related Topics

- [Dijkstra's Algorithm](./09-dijkstra.md) - Single-source, non-negative weights
- [Bellman-Ford](./10-bellman-ford.md) - Single-source, negative weights
- [Graph Representations](./02-graph-representations.md) - Matrix representation
- [Dynamic Programming](../13-dynamic-programming/README.md) - Floyd-Warshall is DP
