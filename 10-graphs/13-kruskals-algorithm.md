# Kruskal's Algorithm

## Overview

Kruskal's algorithm finds the **Minimum Spanning Tree (MST)** by sorting all edges by weight and greedily adding edges that don't create cycles. It uses **Union-Find** to efficiently detect whether adding an edge would create a cycle.

Unlike Prim's algorithm which grows the MST from a single vertex, Kruskal's builds a forest of trees that eventually merge into one spanning tree. This makes it particularly well-suited for sparse graphs and scenarios where edges are already sorted.

Kruskal's is conceptually simple: sort edges, then iterate through them adding each edge that connects different components. The Union-Find data structure makes cycle detection nearly O(1) per operation.

## Time and Space Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Sort edges | O(E log E) | O(E) |
| Union-Find operations | O(E × α(V)) | O(V) |
| **Total** | **O(E log E)** | **O(V + E)** |

**Analysis:**
- Sorting dominates: O(E log E) = O(E log V) since E ≤ V²
- Union-Find with path compression and union by rank: nearly O(1) per operation
- α(V) is the inverse Ackermann function, practically constant

## Key Concepts

### Greedy Edge Selection

Kruskal's greedy choice: always pick the minimum-weight edge that doesn't create a cycle.

Why this works:
- Cut property: minimum edge crossing any cut is safe to add
- Cycle property: maximum edge in any cycle is never in MST
- Sorted order ensures we always pick minimum available

### Union-Find for Cycle Detection

Union-Find maintains disjoint sets of vertices:
- **Find:** Which component does this vertex belong to?
- **Union:** Merge two components when adding an edge

```
Before adding edge (2, 3):
Component A: {1, 2}    Component B: {3, 4}
find(2) = A, find(3) = B → Different, safe to add!

After union(2, 3):
Component AB: {1, 2, 3, 4}
```

### Kruskal's vs Prim's

| Aspect | Kruskal's | Prim's |
|--------|-----------|--------|
| Approach | Sort edges, add greedily | Grow from vertex |
| Best for | Sparse graphs | Dense graphs |
| Data structure | Union-Find | Priority queue |
| Edge processing | All edges once | Each edge may be pushed multiple times |

## Implementation

```python
from typing import List, Tuple

class UnionFind:
    """
    Union-Find with path compression and union by rank.
    """

    def __init__(self, n: int):
        self.parent = list(range(n))
        self.rank = [0] * n

    def find(self, x: int) -> int:
        """Find root with path compression."""
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union(self, x: int, y: int) -> bool:
        """
        Union two sets.
        Returns True if they were in different sets (edge added to MST).
        """
        px, py = self.find(x), self.find(y)

        if px == py:
            return False  # Same component, would create cycle

        # Union by rank
        if self.rank[px] < self.rank[py]:
            px, py = py, px
        self.parent[py] = px
        if self.rank[px] == self.rank[py]:
            self.rank[px] += 1

        return True


def kruskal_mst(n: int, edges: List[List[int]]) -> Tuple[int, List[Tuple[int, int, int]]]:
    """
    Find Minimum Spanning Tree using Kruskal's algorithm.

    Args:
        n: Number of vertices (0 to n-1)
        edges: List of edges [[u, v, weight], ...]

    Returns:
        Tuple of (total MST weight, list of MST edges)

    Time: O(E log E)
    Space: O(V + E)
    """
    # Sort edges by weight
    sorted_edges = sorted(edges, key=lambda x: x[2])

    uf = UnionFind(n)
    mst_weight = 0
    mst_edges = []

    for u, v, weight in sorted_edges:
        if uf.union(u, v):
            # Edge connects different components
            mst_weight += weight
            mst_edges.append((u, v, weight))

            # MST has exactly V-1 edges
            if len(mst_edges) == n - 1:
                break

    # Check if MST is complete
    if len(mst_edges) != n - 1:
        return -1, []  # Graph is not connected

    return mst_weight, mst_edges


def kruskal_simple(n: int, edges: List[List[int]]) -> int:
    """
    Kruskal's returning only MST weight.
    """
    sorted_edges = sorted(edges, key=lambda x: x[2])
    uf = UnionFind(n)
    total = 0
    edge_count = 0

    for u, v, weight in sorted_edges:
        if uf.union(u, v):
            total += weight
            edge_count += 1
            if edge_count == n - 1:
                break

    return total if edge_count == n - 1 else -1


def min_cost_connect_points_kruskal(points: List[List[int]]) -> int:
    """
    Min Cost to Connect All Points using Kruskal's.
    """
    n = len(points)

    # Generate all edges
    edges = []
    for i in range(n):
        for j in range(i + 1, n):
            dist = abs(points[i][0] - points[j][0]) + abs(points[i][1] - points[j][1])
            edges.append([i, j, dist])

    return kruskal_simple(n, edges)


def connecting_cities(n: int, connections: List[List[int]]) -> int:
    """
    Connecting Cities With Minimum Cost (LeetCode 1135).
    Cities are 1-indexed.
    """
    # Convert to 0-indexed
    edges = [[u - 1, v - 1, cost] for u, v, cost in connections]
    return kruskal_simple(n, edges)


def min_cost_to_supply_water(
    n: int,
    wells: List[int],
    pipes: List[List[int]]
) -> int:
    """
    Optimize Water Distribution in a Village (LeetCode 1168).
    Add virtual node 0 connected to all houses with well cost.
    """
    # Virtual node 0 for wells
    edges = []

    # Well edges: virtual node 0 to each house
    for house, cost in enumerate(wells, 1):
        edges.append([0, house, cost])

    # Pipe edges
    for house1, house2, cost in pipes:
        edges.append([house1, house2, cost])

    # n+1 nodes: virtual node 0 + n houses
    return kruskal_simple(n + 1, edges)


# Example usage
if __name__ == "__main__":
    # Simple graph
    edges = [[0, 1, 4], [0, 2, 2], [1, 2, 5], [1, 3, 10], [2, 3, 3]]
    total, mst_edges = kruskal_mst(4, edges)
    print(f"MST total weight: {total}")
    print(f"MST edges: {mst_edges}")

    # Min cost to connect points
    points = [[0, 0], [2, 2], [3, 10], [5, 2], [7, 0]]
    cost = min_cost_connect_points_kruskal(points)
    print(f"Min cost: {cost}")
```

### Critical and Pseudo-Critical Edges

```python
def find_critical_and_pseudo_critical_edges(
    n: int,
    edges: List[List[int]]
) -> List[List[int]]:
    """
    Find Critical and Pseudo-Critical Edges in MST (LeetCode 1489).

    Critical edge: Removing it increases MST weight.
    Pseudo-critical edge: Can be in some MST but not all.
    """
    # Add index to edges for tracking
    indexed_edges = [(u, v, w, i) for i, (u, v, w) in enumerate(edges)]
    indexed_edges.sort(key=lambda x: x[2])

    def find_mst_weight(n, edges, exclude=-1, include=-1):
        """Find MST weight, optionally excluding or force-including an edge."""
        uf = UnionFind(n)
        weight = 0
        count = 0

        # Force include the edge first
        if include != -1:
            u, v, w, _ = edges[include]
            uf.union(u, v)
            weight += w
            count += 1

        for i, (u, v, w, idx) in enumerate(edges):
            if i == exclude:
                continue
            if uf.union(u, v):
                weight += w
                count += 1
                if count == n - 1:
                    break

        return weight if count == n - 1 else float('inf')

    base_mst = find_mst_weight(n, indexed_edges)
    critical = []
    pseudo_critical = []

    for i, (u, v, w, idx) in enumerate(indexed_edges):
        # Check if critical: MST increases when excluded
        if find_mst_weight(n, indexed_edges, exclude=i) > base_mst:
            critical.append(idx)
        # Check if pseudo-critical: can be in some MST
        elif find_mst_weight(n, indexed_edges, include=i) == base_mst:
            pseudo_critical.append(idx)

    return [critical, pseudo_critical]
```

## Common Patterns

### Pattern 1: Connect All Nodes Minimally
**When to use:** Minimum cost to connect n points/cities/nodes.

**Approach:**
1. Generate all edges with weights
2. Sort by weight
3. Union-Find to avoid cycles
4. Sum weights of added edges

**Example problems:** Min Cost to Connect Points, Connecting Cities

### Pattern 2: Virtual Node Technique
**When to use:** Some nodes can be "activated" individually with cost.

**Approach:**
1. Create virtual node 0
2. Connect it to all nodes with activation cost
3. Run Kruskal's on extended graph

**Example problems:** Optimize Water Distribution (wells as virtual edges)

### Pattern 3: Edge Classification
**When to use:** Identifying which edges must/can be in MST.

**Approach:**
1. Find base MST weight
2. For each edge: check if excluding increases weight (critical)
3. For each non-critical: check if including gives same weight (pseudo-critical)

**Example problems:** Critical and Pseudo-Critical Edges

## Interview Tips

### Questions to Ask the Interviewer
- "Are edge weights unique?" (Affects MST uniqueness)
- "Is the graph guaranteed to be connected?"
- "Should I return edges or just total weight?"
- "Are edges given as list or need to be computed?"

### Common Mistakes to Avoid
- Not handling disconnected graphs
- Forgetting to check if MST has exactly V-1 edges
- Using wrong indexing (0-based vs 1-based)
- Not sorting edges before processing

### Optimization Opportunities
- Early termination after V-1 edges added
- For dense graphs, Prim's may be faster
- If edges already sorted, skip sorting step

### What Interviewers Look For
- Correct Union-Find implementation
- Understanding of MST properties
- Proper handling of graph connectivity
- Knowledge of when to use Kruskal's vs Prim's

## Corner Cases

- **Single vertex:** MST weight is 0
- **Disconnected graph:** No valid MST
- **All edges same weight:** Any spanning tree works
- **Parallel edges:** Sorted order handles them
- **Self-loops:** Automatically rejected by Union-Find
- **Negative weights:** Algorithm still works

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Min Cost to Connect All Points | Medium | [LeetCode 1584](https://leetcode.com/problems/min-cost-to-connect-all-points) | Generate all edges |
| Connecting Cities With Min Cost | Medium | [LeetCode 1135](https://leetcode.com/problems/connecting-cities-with-minimum-cost) | Standard Kruskal's |
| Optimize Water Distribution | Hard | [LeetCode 1168](https://leetcode.com/problems/optimize-water-distribution-in-a-village) | Virtual node |
| Find Critical and Pseudo-Critical Edges | Hard | [LeetCode 1489](https://leetcode.com/problems/find-critical-and-pseudo-critical-edges-in-minimum-spanning-tree) | Edge classification |
| Redundant Connection | Medium | [LeetCode 684](https://leetcode.com/problems/redundant-connection) | Find cycle-creating edge |

### Recommended Practice Order
1. Start with "Connecting Cities" for basic Kruskal's
2. Practice "Min Cost to Connect Points" for edge generation
3. Challenge yourself with "Critical and Pseudo-Critical Edges"

## Related Topics

- [Prim's Algorithm](./12-prims-algorithm.md) - Alternative MST algorithm
- [Union-Find](./14-union-find.md) - Core data structure for Kruskal's
- [Cycle Detection (Undirected)](./06-cycle-detection-undirected.md) - Cycle avoidance
- [Sorting](../11-sorting/README.md) - Edge sorting step
