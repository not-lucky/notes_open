# Bellman-Ford Algorithm

## Overview

The Bellman-Ford algorithm finds the shortest paths from a source vertex to all other vertices in a weighted graph, including graphs with **negative edge weights**. Unlike Dijkstra's algorithm, Bellman-Ford can handle negative weights and detect negative cycles.

The algorithm works by repeatedly relaxing all edges V-1 times. After V-1 iterations, shortest paths are guaranteed (if no negative cycle exists). A V-th iteration can detect negative cycles—if any distance still decreases, a negative cycle exists.

Bellman-Ford is used in network routing protocols (like RIP), detecting arbitrage opportunities in currency exchange, and any shortest path problem where negative weights are possible.

## Time and Space Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Find shortest paths | O(V × E) | O(V) |
| Detect negative cycle | O(V × E) | O(V) |

**Analysis:**
- V-1 iterations, each examining E edges: O(V × E)
- Only stores distances and optional parents: O(V)
- Slower than Dijkstra O((V+E) log V) but handles negative weights

## Key Concepts

### Why V-1 Iterations?

The longest shortest path (without cycles) has at most V-1 edges:
- After iteration 1: Shortest paths using at most 1 edge are correct
- After iteration 2: Shortest paths using at most 2 edges are correct
- ...
- After iteration V-1: All shortest paths are correct

```
Path: A → B → C → D (3 edges, needs 3 iterations)
Iteration 1: dist[B] updated
Iteration 2: dist[C] updated (uses correct dist[B])
Iteration 3: dist[D] updated (uses correct dist[C])
```

### Edge Relaxation

Same as Dijkstra:
```python
if dist[u] + weight(u,v) < dist[v]:
    dist[v] = dist[u] + weight(u,v)
```

### Negative Cycle Detection

If after V-1 iterations, any edge can still be relaxed, a negative cycle exists:
```
Negative cycle: A → B → C → A with total weight < 0
Each traversal around the cycle decreases distance
Path can have arbitrarily small (negative) length
```

### Comparison with Dijkstra

| Aspect | Dijkstra | Bellman-Ford |
|--------|----------|--------------|
| Negative weights | No | Yes |
| Negative cycles | No | Detects |
| Time complexity | O((V+E) log V) | O(V × E) |
| Approach | Greedy | Dynamic Programming |

## Implementation

```python
from typing import List, Tuple, Optional

def bellman_ford(
    n: int,
    edges: List[List[int]],
    source: int
) -> List[float]:
    """
    Find shortest distances from source to all vertices.
    Handles negative weights.

    Args:
        n: Number of vertices (0 to n-1)
        edges: List of directed edges [[u, v, weight], ...]
        source: Starting vertex

    Returns:
        List of distances (float('-inf') if in negative cycle reach,
        float('inf') if unreachable)

    Time: O(V × E)
    Space: O(V)
    """
    dist = [float('inf')] * n
    dist[source] = 0

    # Relax all edges V-1 times
    for _ in range(n - 1):
        for u, v, weight in edges:
            if dist[u] != float('inf') and dist[u] + weight < dist[v]:
                dist[v] = dist[u] + weight

    return dist


def bellman_ford_with_cycle_detection(
    n: int,
    edges: List[List[int]],
    source: int
) -> Tuple[List[float], bool]:
    """
    Bellman-Ford with negative cycle detection.

    Returns:
        (distances, has_negative_cycle)
    """
    dist = [float('inf')] * n
    dist[source] = 0

    # Relax all edges V-1 times
    for _ in range(n - 1):
        for u, v, weight in edges:
            if dist[u] != float('inf') and dist[u] + weight < dist[v]:
                dist[v] = dist[u] + weight

    # Check for negative cycle (V-th iteration)
    has_negative_cycle = False
    for u, v, weight in edges:
        if dist[u] != float('inf') and dist[u] + weight < dist[v]:
            has_negative_cycle = True
            break

    return dist, has_negative_cycle


def bellman_ford_with_path(
    n: int,
    edges: List[List[int]],
    source: int,
    target: int
) -> Tuple[float, List[int]]:
    """
    Find shortest path and distance with path reconstruction.

    Returns:
        (distance, path) or (inf, []) if no path or negative cycle
    """
    dist = [float('inf')] * n
    parent = [-1] * n
    dist[source] = 0

    # Relax all edges V-1 times
    for _ in range(n - 1):
        for u, v, weight in edges:
            if dist[u] != float('inf') and dist[u] + weight < dist[v]:
                dist[v] = dist[u] + weight
                parent[v] = u

    # Check for negative cycle
    for u, v, weight in edges:
        if dist[u] != float('inf') and dist[u] + weight < dist[v]:
            return float('-inf'), []  # Negative cycle affects path

    if dist[target] == float('inf'):
        return float('inf'), []

    # Reconstruct path
    path = []
    current = target
    while current != -1:
        path.append(current)
        current = parent[current]

    return dist[target], path[::-1]


def find_negative_cycle(n: int, edges: List[List[int]]) -> List[int]:
    """
    Find and return a negative cycle if one exists.

    Returns:
        List of vertices in the cycle, or empty if no cycle
    """
    dist = [0] * n  # Start all at 0 to find any negative cycle
    parent = [-1] * n

    # Run V iterations (not V-1)
    vertex_in_cycle = -1
    for i in range(n):
        vertex_in_cycle = -1
        for u, v, weight in edges:
            if dist[u] + weight < dist[v]:
                dist[v] = dist[u] + weight
                parent[v] = u
                vertex_in_cycle = v

    if vertex_in_cycle == -1:
        return []  # No negative cycle

    # Move back n times to ensure we're in the cycle
    current = vertex_in_cycle
    for _ in range(n):
        current = parent[current]

    # Collect cycle
    cycle = [current]
    next_vertex = parent[current]
    while next_vertex != current:
        cycle.append(next_vertex)
        next_vertex = parent[next_vertex]

    return cycle[::-1]


def cheapest_price(
    n: int,
    flights: List[List[int]],
    src: int,
    dst: int,
    k: int
) -> int:
    """
    Cheapest flight with at most K stops.
    Modified Bellman-Ford with limited iterations.
    """
    dist = [float('inf')] * n
    dist[src] = 0

    # At most K stops means at most K+1 edges
    for _ in range(k + 1):
        # Copy to avoid using updates from same iteration
        new_dist = dist.copy()
        for u, v, price in flights:
            if dist[u] != float('inf'):
                new_dist[v] = min(new_dist[v], dist[u] + price)
        dist = new_dist

    return dist[dst] if dist[dst] != float('inf') else -1


# Example usage
if __name__ == "__main__":
    # Graph with negative weights (but no negative cycle)
    edges = [[0, 1, 4], [0, 2, 5], [1, 2, -3], [2, 3, 4]]
    distances = bellman_ford(4, edges, 0)
    print(f"Distances: {distances}")  # [0, 4, 1, 5]

    # Graph with negative cycle
    cycle_edges = [[0, 1, 1], [1, 2, -1], [2, 0, -1]]
    _, has_cycle = bellman_ford_with_cycle_detection(3, cycle_edges, 0)
    print(f"Has negative cycle: {has_cycle}")

    # Find the cycle
    cycle = find_negative_cycle(3, cycle_edges)
    print(f"Negative cycle: {cycle}")
```

### SPFA (Shortest Path Faster Algorithm)

```python
from collections import deque

def spfa(n: int, edges: List[List[int]], source: int) -> Tuple[List[float], bool]:
    """
    SPFA: Bellman-Ford with queue optimization.
    Average case much faster, worst case still O(V × E).

    Returns:
        (distances, has_negative_cycle)
    """
    from collections import defaultdict

    graph = defaultdict(list)
    for u, v, w in edges:
        graph[u].append((v, w))

    dist = [float('inf')] * n
    dist[source] = 0
    in_queue = [False] * n
    count = [0] * n  # Count how many times vertex added to queue

    queue = deque([source])
    in_queue[source] = True

    while queue:
        u = queue.popleft()
        in_queue[u] = False

        for v, w in graph[u]:
            if dist[u] + w < dist[v]:
                dist[v] = dist[u] + w

                if not in_queue[v]:
                    queue.append(v)
                    in_queue[v] = True
                    count[v] += 1

                    if count[v] >= n:
                        return dist, True  # Negative cycle

    return dist, False
```

## Common Patterns

### Pattern 1: Negative Weights Allowed
**When to use:** Shortest paths with possible negative edge weights.

**Approach:**
1. Use Bellman-Ford instead of Dijkstra
2. Run V-1 iterations of edge relaxation
3. Check for negative cycles if needed

**Example problems:** Currency arbitrage, minimum cost with discounts

### Pattern 2: Limited Edges/Stops
**When to use:** Shortest path using at most K edges.

**Approach:**
1. Run exactly K iterations (not V-1)
2. Use copy of distances to avoid same-iteration updates
3. Answer is distance after K iterations

**Example problems:** Cheapest Flights Within K Stops

### Pattern 3: Negative Cycle Detection
**When to use:** Detecting cycles with negative total weight.

**Approach:**
1. Run standard Bellman-Ford
2. Try one more iteration (V-th)
3. If any edge relaxes, negative cycle exists

**Example problems:** Arbitrage detection, game infinite loops

## Interview Tips

### Questions to Ask the Interviewer
- "Can edge weights be negative?"
- "Should I detect negative cycles?"
- "What to return if negative cycle exists?"
- "Is there a limit on number of edges in path?"

### Common Mistakes to Avoid
- Using Dijkstra when negative weights exist
- Forgetting to copy distances in limited-edge version
- Not handling unreachable vertices (dist = inf)
- Incorrect negative cycle detection (must check after V-1 iterations)

### Optimization Opportunities
- Early termination if no changes in an iteration
- SPFA for average case improvement
- For limited edges, only K iterations needed

### What Interviewers Look For
- Understanding of when to use Bellman-Ford vs Dijkstra
- Correct V-1 iteration count
- Proper negative cycle detection
- Handling of edge cases

## Corner Cases

- **Source to itself:** Distance is 0
- **Unreachable vertex:** Distance remains infinity
- **Negative cycle:** Report it or return special value
- **Single vertex:** No edges, distance to source is 0
- **All positive weights:** Bellman-Ford works but Dijkstra is faster
- **Zero-weight edges:** Valid, no special handling needed

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Cheapest Flights Within K Stops | Medium | [LeetCode 787](https://leetcode.com/problems/cheapest-flights-within-k-stops) | K iterations |
| Network Delay Time | Medium | [LeetCode 743](https://leetcode.com/problems/network-delay-time) | Can use Bellman-Ford |
| Find Negative Cycle | Medium | [GeeksforGeeks](https://www.geeksforgeeks.org/detect-negative-cycle-graph-bellman-ford/) | Cycle detection |
| Arbitrage | Medium | [Various](https://www.geeksforgeeks.org/arbitrage/) | Log transform + negative cycle |
| Minimum Cost to Reach Destination | Hard | [LeetCode 1928](https://leetcode.com/problems/minimum-cost-to-reach-destination-in-time) | Limited time constraint |

### Recommended Practice Order
1. Implement basic Bellman-Ford for "Network Delay Time"
2. Practice "Cheapest Flights Within K Stops" for limited iterations
3. Try negative cycle detection problems

## Related Topics

- [Dijkstra's Algorithm](./09-dijkstra.md) - Faster for non-negative weights
- [Floyd-Warshall](./11-floyd-warshall.md) - All-pairs with negative weights
- [Graph Basics](./01-graph-basics.md) - Graph representation
- [Dynamic Programming](../13-dynamic-programming/README.md) - Bellman-Ford is DP
