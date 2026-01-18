# Articulation Points and Bridges

## Overview

**Articulation points** (cut vertices) are vertices whose removal disconnects a connected graph. **Bridges** (cut edges) are edges whose removal disconnects the graph. Finding these critical elements reveals the vulnerabilities in network structure.

Both can be found using **Tarjan's algorithm** with low-link values. The key insight is that an edge or vertex is critical if there's no "back edge" that bypasses it—meaning no alternative path exists.

These concepts are crucial for network reliability analysis, finding single points of failure, and understanding graph structure. The algorithm runs in O(V + E) time with a single DFS traversal.

## Time and Space Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Find all articulation points | O(V + E) | O(V) |
| Find all bridges | O(V + E) | O(V) |

**Analysis:**
- Single DFS traversal visits each vertex and edge once
- Arrays for discovery time and low-link values: O(V)
- No additional graph storage needed

## Key Concepts

### Low-Link Values

For each vertex v during DFS:
- `disc[v]` = discovery time (when v was first visited)
- `low[v]` = minimum discovery time reachable from v's DFS subtree

Low-link captures: "What's the earliest vertex we can reach from v using tree edges followed by at most one back edge?"

```
    1 (disc=1, low=1)
   /
  2 (disc=2, low=1)  -- back edge to 1
   \
    3 (disc=3, low=1)  -- can reach 1 through 2
```

### Bridge Condition

Edge (u, v) is a bridge if `low[v] > disc[u]`:
- v's subtree cannot reach u or any ancestor
- Removing (u, v) disconnects v's subtree from u

```
Bridge:                Not a bridge:
1 --- 2 --- 3          1 --- 2
                       |     |
low[3] > disc[2]       +--3--+
Edge (2,3) is bridge   Back edge makes (1,2) not a bridge
```

### Articulation Point Conditions

Vertex u is an articulation point if:
1. **Root case:** u is DFS root with 2+ children
2. **Non-root case:** u has a child v where `low[v] >= disc[u]`
   - v's subtree cannot reach above u

```
Articulation point:       Not articulation:
    1                         1
   / \                       /|\
  2   3                     2 3 4

If 1 removed,              All connected through 1
2 and 3 disconnect         but no single child disconnects
```

### Difference from SCCs

| Concept | Graph Type | Question |
|---------|------------|----------|
| Bridges | Undirected | Does removing edge disconnect? |
| Articulation points | Undirected | Does removing vertex disconnect? |
| SCCs | Directed | Are vertices mutually reachable? |

## Implementation

```python
from collections import defaultdict
from typing import List, Set, Tuple

def find_bridges(n: int, edges: List[List[int]]) -> List[List[int]]:
    """
    Find all bridges (critical edges) in an undirected graph.

    Args:
        n: Number of vertices (0 to n-1)
        edges: List of undirected edges [[u, v], ...]

    Returns:
        List of bridges [[u, v], ...]

    Time: O(V + E)
    Space: O(V)
    """
    graph = defaultdict(list)
    for u, v in edges:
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
            if disc[v] == -1:  # Not visited
                dfs(v, u)
                low[u] = min(low[u], low[v])

                # Bridge condition: no back edge from v's subtree to u or above
                if low[v] > disc[u]:
                    bridges.append([u, v])
            elif v != parent:
                # Back edge (don't go back to parent in undirected graph)
                low[u] = min(low[u], disc[v])

    for node in range(n):
        if disc[node] == -1:
            dfs(node, -1)

    return bridges


def find_articulation_points(n: int, edges: List[List[int]]) -> List[int]:
    """
    Find all articulation points (cut vertices) in an undirected graph.

    Returns:
        List of articulation points

    Time: O(V + E)
    Space: O(V)
    """
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    disc = [-1] * n
    low = [-1] * n
    articulation_points: Set[int] = set()
    time = [0]

    def dfs(u: int, parent: int) -> None:
        disc[u] = low[u] = time[0]
        time[0] += 1
        children = 0

        for v in graph[u]:
            if disc[v] == -1:  # Not visited
                children += 1
                dfs(v, u)
                low[u] = min(low[u], low[v])

                # Non-root articulation point condition
                if parent != -1 and low[v] >= disc[u]:
                    articulation_points.add(u)
            elif v != parent:
                low[u] = min(low[u], disc[v])

        # Root articulation point condition: 2+ children in DFS tree
        if parent == -1 and children > 1:
            articulation_points.add(u)

    for node in range(n):
        if disc[node] == -1:
            dfs(node, -1)

    return list(articulation_points)


def critical_connections(n: int, connections: List[List[int]]) -> List[List[int]]:
    """
    Critical Connections in a Network (LeetCode 1192).
    Same as finding bridges.
    """
    return find_bridges(n, connections)


def min_vertices_to_disconnect(n: int, edges: List[List[int]]) -> int:
    """
    Minimum vertices to remove to disconnect graph.
    This is the number of vertex-disjoint paths between any two vertices,
    which relates to articulation points.
    """
    # A connected graph with articulation points can be disconnected
    # by removing just one vertex (any articulation point)
    aps = find_articulation_points(n, edges)
    if aps:
        return 1
    # If no articulation points, need to check vertex connectivity
    # (beyond scope of basic Tarjan's)
    return 2  # At least 2 for 2-connected graph


def find_biconnected_components(
    n: int,
    edges: List[List[int]]
) -> List[List[Tuple[int, int]]]:
    """
    Find biconnected components (maximal subgraphs with no articulation points).
    Each bridge forms its own biconnected component.
    """
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    disc = [-1] * n
    low = [-1] * n
    time = [0]
    edge_stack = []
    components = []

    def dfs(u: int, parent: int) -> None:
        disc[u] = low[u] = time[0]
        time[0] += 1

        for v in graph[u]:
            if disc[v] == -1:
                edge_stack.append((u, v))
                dfs(v, u)
                low[u] = min(low[u], low[v])

                # u is articulation point or root: extract component
                if low[v] >= disc[u]:
                    component = []
                    while edge_stack and edge_stack[-1] != (u, v):
                        component.append(edge_stack.pop())
                    if edge_stack:
                        component.append(edge_stack.pop())
                    components.append(component)
            elif v != parent and disc[v] < disc[u]:
                edge_stack.append((u, v))
                low[u] = min(low[u], disc[v])

    for node in range(n):
        if disc[node] == -1:
            dfs(node, -1)

    return components


# Example usage
if __name__ == "__main__":
    # Graph with bridges and articulation points
    edges = [[0, 1], [1, 2], [2, 0], [1, 3], [3, 4], [4, 5], [5, 3]]

    bridges = find_bridges(6, edges)
    print(f"Bridges: {bridges}")  # [[1, 3]] - edge connecting two cycles

    aps = find_articulation_points(6, edges)
    print(f"Articulation points: {aps}")  # [1, 3]

    # Simple path graph
    path_edges = [[0, 1], [1, 2], [2, 3]]
    print(f"Path bridges: {find_bridges(4, path_edges)}")  # All edges
    print(f"Path articulation points: {find_articulation_points(4, path_edges)}")  # [1, 2]
```

### Handling Multiple Edges

```python
def find_bridges_multi_edge(
    n: int,
    edges: List[List[int]]
) -> List[Tuple[int, int, int]]:
    """
    Find bridges allowing multiple edges between same vertices.
    Returns (u, v, edge_index) for each bridge.
    """
    graph = defaultdict(list)  # graph[u] = [(v, edge_index), ...]
    for i, (u, v) in enumerate(edges):
        graph[u].append((v, i))
        graph[v].append((u, i))

    disc = [-1] * n
    low = [-1] * n
    bridges = []
    time = [0]

    def dfs(u: int, parent_edge: int) -> None:
        disc[u] = low[u] = time[0]
        time[0] += 1

        for v, edge_idx in graph[u]:
            if edge_idx == parent_edge:
                continue  # Don't go back on same edge

            if disc[v] == -1:
                dfs(v, edge_idx)
                low[u] = min(low[u], low[v])

                if low[v] > disc[u]:
                    bridges.append((u, v, edge_idx))
            else:
                low[u] = min(low[u], disc[v])

    for node in range(n):
        if disc[node] == -1:
            dfs(node, -1)

    return bridges
```

## Common Patterns

### Pattern 1: Find Critical Elements
**When to use:** Identifying vulnerabilities in network.

**Approach:**
1. Build adjacency list
2. DFS with disc and low arrays
3. Apply bridge/articulation point conditions

**Example problems:** Critical Connections, Network Reliability

### Pattern 2: 2-Edge-Connected Components
**When to use:** Grouping vertices that remain connected after any single edge removal.

**Approach:**
1. Find all bridges
2. Remove bridges (conceptually)
3. Remaining connected components are 2-edge-connected

**Example problems:** Network redundancy, Backup paths

### Pattern 3: Biconnected Components
**When to use:** Finding subgraphs with no cut vertices.

**Approach:**
1. Use edge stack during DFS
2. Pop component when articulation point found
3. Each component is 2-vertex-connected

**Example problems:** Graph decomposition, Reliability analysis

## Interview Tips

### Questions to Ask the Interviewer
- "Is the graph connected?"
- "Are there multiple edges between same vertices?"
- "Should I return all bridges/APs or just count?"
- "Is the graph undirected?" (These concepts are for undirected)

### Common Mistakes to Avoid
- Forgetting to skip the parent edge (not just parent vertex)
- Confusing bridge condition (> not >=) with AP condition (>=)
- Not handling the root case for articulation points
- Using disc[v] instead of low[v] in updates

### Optimization Opportunities
- Single DFS finds both bridges and articulation points
- Can combine with finding biconnected components
- Early termination if only checking existence

### What Interviewers Look For
- Correct low-link computation
- Understanding of bridge vs AP conditions
- Proper handling of root in DFS tree
- Clean code structure

## Corner Cases

- **Empty graph:** No bridges, no articulation points
- **Single vertex:** Not an articulation point (removal leaves empty graph)
- **Single edge:** Both endpoints are APs, edge is bridge
- **Complete graph:** No bridges, no APs (every edge has backup)
- **Cycle:** No bridges, no APs
- **Tree:** All non-leaf vertices are APs, all edges are bridges

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Critical Connections | Hard | [LeetCode 1192](https://leetcode.com/problems/critical-connections-in-a-network) | Find bridges |
| Articulation Points | Medium | [GeeksforGeeks](https://www.geeksforgeeks.org/articulation-points-or-cut-vertices-in-a-graph/) | Find cut vertices |
| Biconnected Components | Hard | [GeeksforGeeks](https://www.geeksforgeeks.org/biconnected-components/) | Component decomposition |
| Find Bridges | Medium | [CSES](https://cses.fi/problemset/task/1666) | Classic bridge finding |
| Minimum Edge Additions for 2-Edge Connectivity | Hard | Various | Add edges to eliminate bridges |

### Recommended Practice Order
1. Start with "Critical Connections" for bridge finding
2. Implement articulation points finding
3. Explore biconnected components for deeper understanding

## Related Topics

- [DFS](./04-dfs.md) - Base algorithm
- [Strongly Connected Components](./16-strongly-connected-components.md) - Related Tarjan's concept
- [Connected Components](./05-connected-components.md) - Basic connectivity
- [Cycle Detection (Undirected)](./06-cycle-detection-undirected.md) - Cycles prevent bridges
