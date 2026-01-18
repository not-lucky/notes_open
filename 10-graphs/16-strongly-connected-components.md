# Strongly Connected Components

## Overview

A **Strongly Connected Component (SCC)** is a maximal subset of vertices in a directed graph such that every vertex is reachable from every other vertex within the subset. SCCs partition the graph into groups of mutually reachable vertices.

Unlike connected components in undirected graphs, SCCs account for edge direction. A path from A to B doesn't guarantee a path from B to A. Finding SCCs is crucial for understanding the structure of directed graphs.

**Kosaraju's algorithm** and **Tarjan's algorithm** are two classic approaches for finding SCCs. Both run in O(V + E) time. Kosaraju's is conceptually simpler, while Tarjan's is more efficient in practice.

## Time and Space Complexity

| Algorithm | Time | Space |
|-----------|------|-------|
| Kosaraju's | O(V + E) | O(V + E) |
| Tarjan's | O(V + E) | O(V) |

**Analysis:**
- Both visit each vertex and edge once
- Kosaraju's needs to store the reversed graph: O(V + E)
- Tarjan's uses a single DFS with auxiliary arrays

## Key Concepts

### Strongly vs Weakly Connected

**Strongly connected:** Can reach any vertex from any other (following edge directions)

**Weakly connected:** Connected if we ignore edge directions

```
Strongly connected:    Not strongly connected:
A ←→ B                A → B → C
↑  ↙
C                     A can't reach C through C

All vertices reachable from all others
```

### Condensation Graph

After finding SCCs, we can **condense** the graph:
- Each SCC becomes a single super-node
- Edges between SCCs become edges between super-nodes
- The condensation graph is a DAG (no cycles)

```
Original:         SCCs:           Condensation:
A → B ← C        {A,B,C}          [ABC] → [D]
↑  ↙              ↓
→    D           {D}
```

### Kosaraju's Algorithm

1. **First DFS:** Get finish order (post-order) on original graph
2. **Reverse graph:** Create transpose (reverse all edges)
3. **Second DFS:** Process vertices in reverse finish order on transposed graph

Each tree in second DFS is an SCC.

### Tarjan's Algorithm

Uses low-link values:
- `disc[v]` = discovery time of v
- `low[v]` = minimum discovery time reachable from v's subtree

A vertex v is the root of an SCC if `low[v] == disc[v]`.

## Implementation

```python
from collections import defaultdict
from typing import List, Dict, Set

def kosaraju_scc(n: int, edges: List[List[int]]) -> List[List[int]]:
    """
    Find SCCs using Kosaraju's algorithm.

    Args:
        n: Number of vertices (0 to n-1)
        edges: List of directed edges [[from, to], ...]

    Returns:
        List of SCCs, each SCC is a list of vertices

    Time: O(V + E)
    Space: O(V + E)
    """
    # Build graph and reverse graph
    graph = defaultdict(list)
    reverse_graph = defaultdict(list)

    for u, v in edges:
        graph[u].append(v)
        reverse_graph[v].append(u)

    # Step 1: Get finish order (post-order) on original graph
    visited = set()
    finish_order = []

    def dfs1(node: int) -> None:
        visited.add(node)
        for neighbor in graph[node]:
            if neighbor not in visited:
                dfs1(neighbor)
        finish_order.append(node)  # Post-order

    for node in range(n):
        if node not in visited:
            dfs1(node)

    # Step 2: DFS on reverse graph in reverse finish order
    visited.clear()
    sccs = []

    def dfs2(node: int, component: List[int]) -> None:
        visited.add(node)
        component.append(node)
        for neighbor in reverse_graph[node]:
            if neighbor not in visited:
                dfs2(neighbor, component)

    for node in reversed(finish_order):
        if node not in visited:
            component = []
            dfs2(node, component)
            sccs.append(component)

    return sccs


def tarjan_scc(n: int, edges: List[List[int]]) -> List[List[int]]:
    """
    Find SCCs using Tarjan's algorithm.

    Time: O(V + E)
    Space: O(V)
    """
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)

    disc = [-1] * n  # Discovery time
    low = [-1] * n   # Low-link value
    on_stack = [False] * n
    stack = []
    sccs = []
    time = [0]  # Use list to allow modification in nested function

    def dfs(u: int) -> None:
        disc[u] = low[u] = time[0]
        time[0] += 1
        stack.append(u)
        on_stack[u] = True

        for v in graph[u]:
            if disc[v] == -1:
                # Not visited
                dfs(v)
                low[u] = min(low[u], low[v])
            elif on_stack[v]:
                # Back edge to ancestor in current SCC
                low[u] = min(low[u], disc[v])

        # If u is root of SCC
        if low[u] == disc[u]:
            component = []
            while True:
                v = stack.pop()
                on_stack[v] = False
                component.append(v)
                if v == u:
                    break
            sccs.append(component)

    for node in range(n):
        if disc[node] == -1:
            dfs(node)

    return sccs


def count_sccs(n: int, edges: List[List[int]]) -> int:
    """Count number of SCCs."""
    return len(kosaraju_scc(n, edges))


def largest_scc_size(n: int, edges: List[List[int]]) -> int:
    """Find size of largest SCC."""
    sccs = kosaraju_scc(n, edges)
    return max(len(scc) for scc in sccs) if sccs else 0


def is_strongly_connected(n: int, edges: List[List[int]]) -> bool:
    """Check if entire graph is strongly connected."""
    sccs = kosaraju_scc(n, edges)
    return len(sccs) == 1


def critical_connections(n: int, connections: List[List[int]]) -> List[List[int]]:
    """
    Critical Connections in a Network (LeetCode 1192).
    Find bridges (edges whose removal disconnects the graph).
    Uses Tarjan's algorithm concept.
    """
    graph = defaultdict(list)
    for u, v in connections:
        graph[u].append(v)
        graph[v].append(u)

    disc = [-1] * n
    low = [-1] * n
    bridges = []
    time = [0]

    def dfs(u: int, parent: int) -> None:
        disc[u] = low[u] = time[0]
        time[0] += 1

        for v in graph[u]:
            if disc[v] == -1:
                dfs(v, u)
                low[u] = min(low[u], low[v])

                # Bridge condition: no back edge from v's subtree to u or ancestors
                if low[v] > disc[u]:
                    bridges.append([u, v])
            elif v != parent:
                low[u] = min(low[u], disc[v])

    for node in range(n):
        if disc[node] == -1:
            dfs(node, -1)

    return bridges


# Example usage
if __name__ == "__main__":
    # Graph with 3 SCCs
    edges = [
        [0, 1], [1, 2], [2, 0],  # SCC: {0, 1, 2}
        [2, 3],                  # Edge to another SCC
        [3, 4], [4, 5], [5, 3],  # SCC: {3, 4, 5}
        [5, 6]                   # SCC: {6}
    ]

    print("Kosaraju's SCCs:", kosaraju_scc(7, edges))
    print("Tarjan's SCCs:", tarjan_scc(7, edges))
    print("Number of SCCs:", count_sccs(7, edges))
    print("Largest SCC size:", largest_scc_size(7, edges))

    # Single SCC
    cycle_edges = [[0, 1], [1, 2], [2, 0]]
    print("Is strongly connected:", is_strongly_connected(3, cycle_edges))
```

### SCC Condensation Graph

```python
def build_condensation(n: int, edges: List[List[int]]) -> tuple:
    """
    Build the condensation (DAG) from SCCs.

    Returns:
        (scc_graph, vertex_to_scc_mapping, scc_list)
    """
    sccs = kosaraju_scc(n, edges)

    # Map each vertex to its SCC index
    vertex_to_scc = {}
    for scc_idx, scc in enumerate(sccs):
        for vertex in scc:
            vertex_to_scc[vertex] = scc_idx

    # Build condensation graph (edges between SCCs)
    scc_graph = defaultdict(set)
    for u, v in edges:
        scc_u, scc_v = vertex_to_scc[u], vertex_to_scc[v]
        if scc_u != scc_v:
            scc_graph[scc_u].add(scc_v)

    # Convert sets to lists
    scc_graph = {k: list(v) for k, v in scc_graph.items()}

    return scc_graph, vertex_to_scc, sccs
```

## Common Patterns

### Pattern 1: Count/Find SCCs
**When to use:** Analyze structure of directed graph.

**Approach:**
1. Run Kosaraju's or Tarjan's
2. Each returned component is an SCC
3. Count or analyze as needed

**Example problems:** Number of SCCs, Largest SCC

### Pattern 2: 2-SAT Problem
**When to use:** Boolean satisfiability with clauses of 2 literals.

**Approach:**
1. Build implication graph
2. Find SCCs
3. If x and ¬x in same SCC, unsatisfiable

**Example problems:** Satisfiability of equations, Boolean assignments

### Pattern 3: Reachability in DAG
**When to use:** Analyzing flow/reachability in directed graph.

**Approach:**
1. Find SCCs (condensation is DAG)
2. Run analysis on DAG
3. Apply results to original vertices

**Example problems:** Minimum vertices to reach all, Maximum reachability

## Interview Tips

### Questions to Ask the Interviewer
- "Is the graph directed?" (SCCs only for directed)
- "Do I need the actual SCCs or just the count?"
- "Should I build the condensation graph?"
- "Are there isolated vertices?"

### Common Mistakes to Avoid
- Confusing SCCs with connected components (directed vs undirected)
- Forgetting to reverse edges in Kosaraju's
- Wrong order processing in second DFS
- Not handling disconnected vertices

### Optimization Opportunities
- Tarjan's is slightly faster (single DFS)
- Kosaraju's is easier to understand and debug
- Early termination if only checking connectivity

### What Interviewers Look For
- Understanding of strongly connected definition
- Correct implementation of either algorithm
- Knowledge of condensation graph property
- Clean handling of edge cases

## Corner Cases

- **Single vertex:** Forms its own SCC
- **No edges:** n vertices = n SCCs
- **Fully connected:** All vertices in one SCC
- **DAG:** Each vertex is its own SCC
- **Self-loops:** Vertex forms SCC with itself
- **Disconnected components:** Multiple SCCs

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Critical Connections | Hard | [LeetCode 1192](https://leetcode.com/problems/critical-connections-in-a-network) | Find bridges |
| Number of Strongly Connected Components | Medium | [GeeksforGeeks](https://www.geeksforgeeks.org/strongly-connected-components/) | Basic SCC |
| 2-SAT Problem | Hard | Various | Use SCC for satisfiability |
| Minimum Vertices to Reach All Nodes | Medium | [LeetCode 1557](https://leetcode.com/problems/minimum-number-of-vertices-to-reach-all-nodes) | DAG property |
| Reorder Routes | Medium | [LeetCode 1466](https://leetcode.com/problems/reorder-routes-to-make-all-paths-lead-to-the-city-zero) | Directed connectivity |

### Recommended Practice Order
1. Implement basic Kosaraju's algorithm
2. Practice "Critical Connections" for Tarjan's concept
3. Explore 2-SAT for advanced applications

## Related Topics

- [Cycle Detection (Directed)](./07-cycle-detection-directed.md) - Related to SCC finding
- [Topological Sort](./08-topological-sort.md) - SCCs condense to DAG
- [DFS](./04-dfs.md) - Base algorithm for SCC
- [Articulation Points and Bridges](./17-articulation-points.md) - Related Tarjan's concepts
