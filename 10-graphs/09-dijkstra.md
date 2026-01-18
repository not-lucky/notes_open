# Dijkstra's Algorithm

## Overview

Dijkstra's algorithm finds the shortest path from a source vertex to all other vertices in a weighted graph with **non-negative edge weights**. It's a greedy algorithm that repeatedly selects the unvisited vertex with the smallest known distance and updates distances to its neighbors.

Dijkstra's is one of the most important graph algorithms, used in GPS navigation, network routing protocols, and finding optimal paths in games. It's a cornerstone of technical interviews for shortest path problems with weights.

The algorithm uses a **priority queue (min-heap)** to efficiently select the next vertex to process. With a binary heap, the time complexity is O((V + E) log V), making it efficient for sparse graphs.

## Time and Space Complexity

| Implementation | Time | Space |
|----------------|------|-------|
| Binary Heap | O((V + E) log V) | O(V) |
| Fibonacci Heap | O(E + V log V) | O(V) |
| Simple Array | O(V²) | O(V) |

**Analysis:**
- Binary heap: Each vertex extracted once (V × log V), each edge relaxed once (E × log V)
- Fibonacci heap is theoretically better but rarely used in practice
- Simple array is better for dense graphs where E ≈ V²

## Key Concepts

### Greedy Selection

Dijkstra's greedy choice: always process the vertex with smallest known distance.

Why this works (for non-negative weights):
- Once a vertex is processed, we've found its shortest distance
- Any other path would go through unprocessed vertices with larger distances
- Non-negative edges mean going through them can only increase distance

### Edge Relaxation

**Relaxation:** Update distance if a shorter path is found.

```
If dist[u] + weight(u,v) < dist[v]:
    dist[v] = dist[u] + weight(u,v)
    parent[v] = u  # For path reconstruction
```

### Why Non-Negative Weights Required

With negative weights, the greedy assumption fails:

```
A → B (weight 5)    A → C (weight 10)    C → B (weight -20)

Processing order: A, B, C
After B: dist[B] = 5 (final? No!)
After C: Could update dist[B] = 10 + (-20) = -10

Dijkstra would miss this because B was already "done"
```

### Priority Queue Usage

The min-heap stores (distance, vertex) pairs:
1. Extract minimum distance vertex
2. If already processed (distance > stored), skip
3. Otherwise, relax all outgoing edges
4. Push updated neighbors to heap

## Implementation

```python
import heapq
from collections import defaultdict
from typing import List, Dict, Tuple, Optional

def dijkstra(
    n: int,
    edges: List[List[int]],
    source: int
) -> List[int]:
    """
    Find shortest distances from source to all vertices.

    Args:
        n: Number of vertices (0 to n-1)
        edges: List of weighted edges [[u, v, weight], ...]
        source: Starting vertex

    Returns:
        List of distances from source (inf if unreachable)

    Time: O((V + E) log V)
    Space: O(V + E)
    """
    # Build weighted adjacency list
    graph = defaultdict(list)
    for u, v, weight in edges:
        graph[u].append((v, weight))
        graph[v].append((u, weight))  # For undirected graph

    # Initialize distances
    dist = [float('inf')] * n
    dist[source] = 0

    # Min-heap: (distance, vertex)
    heap = [(0, source)]

    while heap:
        d, u = heapq.heappop(heap)

        # Skip if we've already found a shorter path
        if d > dist[u]:
            continue

        # Relax all edges from u
        for v, weight in graph[u]:
            new_dist = dist[u] + weight
            if new_dist < dist[v]:
                dist[v] = new_dist
                heapq.heappush(heap, (new_dist, v))

    return dist


def dijkstra_with_path(
    n: int,
    edges: List[List[int]],
    source: int,
    target: int
) -> Tuple[int, List[int]]:
    """
    Find shortest path and distance from source to target.

    Returns:
        Tuple of (distance, path). Distance is inf if unreachable.
    """
    graph = defaultdict(list)
    for u, v, weight in edges:
        graph[u].append((v, weight))
        graph[v].append((u, weight))

    dist = [float('inf')] * n
    parent = [-1] * n
    dist[source] = 0

    heap = [(0, source)]

    while heap:
        d, u = heapq.heappop(heap)

        if u == target:
            break

        if d > dist[u]:
            continue

        for v, weight in graph[u]:
            new_dist = dist[u] + weight
            if new_dist < dist[v]:
                dist[v] = new_dist
                parent[v] = u
                heapq.heappush(heap, (new_dist, v))

    # Reconstruct path
    if dist[target] == float('inf'):
        return float('inf'), []

    path = []
    current = target
    while current != -1:
        path.append(current)
        current = parent[current]

    return dist[target], path[::-1]


def network_delay_time(
    times: List[List[int]],
    n: int,
    k: int
) -> int:
    """
    Network Delay Time problem (LeetCode 743).
    Find time for all nodes to receive signal from node k.

    Returns:
        Time for all nodes to receive, or -1 if impossible
    """
    graph = defaultdict(list)
    for u, v, w in times:
        graph[u].append((v, w))

    dist = {k: 0}
    heap = [(0, k)]

    while heap:
        d, u = heapq.heappop(heap)

        if d > dist.get(u, float('inf')):
            continue

        for v, w in graph[u]:
            new_dist = d + w
            if new_dist < dist.get(v, float('inf')):
                dist[v] = new_dist
                heapq.heappush(heap, (new_dist, v))

    if len(dist) != n:
        return -1

    return max(dist.values())


def cheapest_flights(
    n: int,
    flights: List[List[int]],
    src: int,
    dst: int,
    k: int
) -> int:
    """
    Cheapest Flights Within K Stops (LeetCode 787).
    Modified Dijkstra with stop constraint.
    """
    graph = defaultdict(list)
    for u, v, price in flights:
        graph[u].append((v, price))

    # (cost, stops, node)
    heap = [(0, 0, src)]
    # Track minimum stops to reach each node (not just distance)
    visited = {}  # node -> min stops to reach with current or better cost

    while heap:
        cost, stops, node = heapq.heappop(heap)

        if node == dst:
            return cost

        if stops > k:
            continue

        # Skip if we've visited this node with fewer stops
        if node in visited and visited[node] <= stops:
            continue
        visited[node] = stops

        for neighbor, price in graph[node]:
            heapq.heappush(heap, (cost + price, stops + 1, neighbor))

    return -1


# Example usage
if __name__ == "__main__":
    # Simple weighted graph
    edges = [[0, 1, 4], [0, 2, 1], [2, 1, 2], [1, 3, 1], [2, 3, 5]]
    distances = dijkstra(4, edges, 0)
    print(f"Distances from 0: {distances}")

    # With path reconstruction
    dist, path = dijkstra_with_path(4, edges, 0, 3)
    print(f"Shortest path 0 to 3: {path}, distance: {dist}")

    # Network delay
    times = [[2, 1, 1], [2, 3, 1], [3, 4, 1]]
    delay = network_delay_time(times, 4, 2)
    print(f"Network delay: {delay}")
```

### Dijkstra on Grid

```python
def shortest_path_grid(grid: List[List[int]]) -> int:
    """
    Shortest path in weighted grid from top-left to bottom-right.
    Grid values are the weights to enter that cell.
    """
    if not grid:
        return 0

    rows, cols = len(grid), len(grid[0])
    directions = [(0, 1), (1, 0), (0, -1), (-1, 0)]

    dist = [[float('inf')] * cols for _ in range(rows)]
    dist[0][0] = grid[0][0]

    heap = [(grid[0][0], 0, 0)]  # (distance, row, col)

    while heap:
        d, r, c = heapq.heappop(heap)

        if r == rows - 1 and c == cols - 1:
            return d

        if d > dist[r][c]:
            continue

        for dr, dc in directions:
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols:
                new_dist = d + grid[nr][nc]
                if new_dist < dist[nr][nc]:
                    dist[nr][nc] = new_dist
                    heapq.heappush(heap, (new_dist, nr, nc))

    return dist[rows - 1][cols - 1]
```

## Common Patterns

### Pattern 1: Single Source Shortest Paths
**When to use:** Find shortest distances from one source to all/some vertices.

**Approach:**
1. Build weighted adjacency list
2. Initialize distances to infinity, source to 0
3. Use min-heap to process vertices in order of distance
4. Relax edges and update heap

**Example problems:** Network Delay Time, Path with Minimum Effort

### Pattern 2: Shortest Path with Constraints
**When to use:** Shortest path with additional constraints (max stops, fuel, etc.).

**Approach:**
1. Modify state: (distance, constraint, vertex)
2. Track visited with constraint consideration
3. May need to revisit vertices with different constraint values

**Example problems:** Cheapest Flights Within K Stops, Minimum Cost to Reach Destination

### Pattern 3: Modified Edge Weights
**When to use:** Edge weight depends on path properties.

**Approach:**
1. Define effective weight function
2. State includes what affects weight
3. Apply Dijkstra with modified weights

**Example problems:** Path with Maximum Probability (use -log for multiplication)

## Interview Tips

### Questions to Ask the Interviewer
- "Are all edge weights non-negative?" (Dijkstra requirement)
- "Is the graph directed or undirected?"
- "Should I return distance only or the actual path?"
- "What should I return if destination is unreachable?"

### Common Mistakes to Avoid
- Using Dijkstra with negative weights (use Bellman-Ford instead)
- Not skipping already-processed vertices
- Forgetting to build graph for both directions in undirected graphs
- Integer overflow with large weights (use long or check)

### Optimization Opportunities
- Early termination when target is reached
- Skip vertices already processed with better distance
- For dense graphs, consider O(V²) simple version

### What Interviewers Look For
- Correct use of priority queue
- Understanding of why non-negative weights required
- Proper edge relaxation
- Clean handling of unreachable vertices

## Corner Cases

- **Source equals target:** Return 0
- **Unreachable vertex:** Return infinity or -1
- **Single vertex:** Return 0 for source, infinity for others
- **Disconnected graph:** Handle unreachable components
- **Zero-weight edges:** Valid, algorithm works correctly
- **Multiple edges between same vertices:** Take minimum weight

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Network Delay Time | Medium | [LeetCode 743](https://leetcode.com/problems/network-delay-time) | Classic Dijkstra |
| Path with Minimum Effort | Medium | [LeetCode 1631](https://leetcode.com/problems/path-with-minimum-effort) | Grid + Dijkstra |
| Cheapest Flights Within K Stops | Medium | [LeetCode 787](https://leetcode.com/problems/cheapest-flights-within-k-stops) | Constrained Dijkstra |
| Swim in Rising Water | Hard | [LeetCode 778](https://leetcode.com/problems/swim-in-rising-water) | Binary search + Dijkstra |
| Path With Maximum Probability | Medium | [LeetCode 1514](https://leetcode.com/problems/path-with-maximum-probability) | Max product path |

### Recommended Practice Order
1. Start with "Network Delay Time" for basic implementation
2. Move to "Path with Minimum Effort" for grid Dijkstra
3. Challenge yourself with "Cheapest Flights Within K Stops"

## Related Topics

- [Bellman-Ford](./10-bellman-ford.md) - Handles negative weights
- [Floyd-Warshall](./11-floyd-warshall.md) - All-pairs shortest paths
- [BFS](./03-bfs.md) - Dijkstra for unweighted graphs
- [Heaps](../09-heaps/README.md) - Priority queue implementation
