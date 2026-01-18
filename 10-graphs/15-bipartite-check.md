# Bipartite Graph Check

## Overview

A **bipartite graph** is a graph whose vertices can be divided into two disjoint sets such that every edge connects a vertex from one set to a vertex in the other set. No edge exists between vertices within the same set.

Bipartite checking is equivalent to **two-coloring**: can we color all vertices with two colors such that no adjacent vertices have the same color? This is possible if and only if the graph has no odd-length cycles.

Bipartite graphs appear in matching problems (job assignments, dating apps), scheduling (conflicts), and graph analysis. BFS and DFS both work for bipartite checking.

## Time and Space Complexity

| Algorithm | Time | Space |
|-----------|------|-------|
| BFS coloring | O(V + E) | O(V) |
| DFS coloring | O(V + E) | O(V) |

**Analysis:**
- Each vertex visited once: O(V)
- Each edge examined once: O(E)
- Color array uses O(V) space

## Key Concepts

### Two-Coloring

Assign colors 0 and 1 to vertices:
1. Start with any uncolored vertex, color it 0
2. Color all neighbors with opposite color (1)
3. If any neighbor already has same color, not bipartite
4. Repeat for all components

```
Bipartite:              Not bipartite:
A(0) -- B(1)            A(0) -- B(1)
|       |                 \     /
C(1) -- D(0)               C(?)

Can color: yes          Triangle: A-B-C needs 3 colors
```

### Odd Cycle Detection

A graph is bipartite if and only if it has no odd-length cycles:
- Odd cycle: Alternating colors return to start with same color
- Even cycle: Colors alternate correctly back to start

```
Odd cycle (3 nodes):    Even cycle (4 nodes):
A(0) - B(1)             A(0) - B(1)
 \   /                  |     |
  C(?)                  D(1) - C(0) ✓
C must be 0 (from A) and 1 (from B) - contradiction!
```

### Bipartite Graph Properties

| Property | Value |
|----------|-------|
| Chromatic number | 2 |
| Max independent set | ≥ n/2 |
| Contains odd cycle | No |
| Edge count max | ⌊n²/4⌋ (complete bipartite) |

## Implementation

```python
from collections import deque, defaultdict
from typing import List, Dict, Set, Tuple

def is_bipartite_bfs(n: int, edges: List[List[int]]) -> bool:
    """
    Check if graph is bipartite using BFS coloring.

    Args:
        n: Number of vertices (0 to n-1)
        edges: List of undirected edges [[u, v], ...]

    Returns:
        True if graph is bipartite

    Time: O(V + E)
    Space: O(V)
    """
    # Build adjacency list
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    # -1 = uncolored, 0 = color A, 1 = color B
    color = [-1] * n

    for start in range(n):
        if color[start] != -1:
            continue

        # BFS from this vertex
        queue = deque([start])
        color[start] = 0

        while queue:
            node = queue.popleft()

            for neighbor in graph[node]:
                if color[neighbor] == -1:
                    # Color with opposite color
                    color[neighbor] = 1 - color[node]
                    queue.append(neighbor)
                elif color[neighbor] == color[node]:
                    # Same color as neighbor - not bipartite
                    return False

    return True


def is_bipartite_dfs(n: int, edges: List[List[int]]) -> bool:
    """
    Check if graph is bipartite using DFS coloring.
    """
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    color = [-1] * n

    def dfs(node: int, c: int) -> bool:
        color[node] = c

        for neighbor in graph[node]:
            if color[neighbor] == -1:
                if not dfs(neighbor, 1 - c):
                    return False
            elif color[neighbor] == c:
                return False

        return True

    for node in range(n):
        if color[node] == -1:
            if not dfs(node, 0):
                return False

    return True


def is_bipartite_matrix(graph: List[List[int]]) -> bool:
    """
    Is Graph Bipartite? (LeetCode 785)
    Input is adjacency list directly.
    """
    n = len(graph)
    color = [-1] * n

    for start in range(n):
        if color[start] != -1:
            continue

        queue = deque([start])
        color[start] = 0

        while queue:
            node = queue.popleft()
            for neighbor in graph[node]:
                if color[neighbor] == -1:
                    color[neighbor] = 1 - color[node]
                    queue.append(neighbor)
                elif color[neighbor] == color[node]:
                    return False

    return True


def possible_bipartition(n: int, dislikes: List[List[int]]) -> bool:
    """
    Possible Bipartition (LeetCode 886).
    Split n people into two groups where dislikes are in different groups.
    """
    graph = defaultdict(list)
    for a, b in dislikes:
        graph[a].append(b)
        graph[b].append(a)

    color = {}

    def dfs(person: int, c: int) -> bool:
        color[person] = c

        for dislike in graph[person]:
            if dislike in color:
                if color[dislike] == c:
                    return False
            else:
                if not dfs(dislike, 1 - c):
                    return False

        return True

    # Check all components (1-indexed people)
    for person in range(1, n + 1):
        if person not in color:
            if not dfs(person, 0):
                return False

    return True


def get_bipartition(n: int, edges: List[List[int]]) -> Tuple[bool, List[int], List[int]]:
    """
    Get the actual bipartition if graph is bipartite.

    Returns:
        (is_bipartite, set_a, set_b)
    """
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    color = [-1] * n

    for start in range(n):
        if color[start] != -1:
            continue

        queue = deque([start])
        color[start] = 0

        while queue:
            node = queue.popleft()
            for neighbor in graph[node]:
                if color[neighbor] == -1:
                    color[neighbor] = 1 - color[node]
                    queue.append(neighbor)
                elif color[neighbor] == color[node]:
                    return False, [], []

    set_a = [v for v in range(n) if color[v] == 0]
    set_b = [v for v in range(n) if color[v] == 1]

    return True, set_a, set_b


# Example usage
if __name__ == "__main__":
    # Bipartite graph (square)
    edges_bipartite = [[0, 1], [1, 2], [2, 3], [3, 0]]
    print(f"Square is bipartite: {is_bipartite_bfs(4, edges_bipartite)}")

    # Non-bipartite (triangle)
    edges_triangle = [[0, 1], [1, 2], [2, 0]]
    print(f"Triangle is bipartite: {is_bipartite_bfs(3, edges_triangle)}")

    # Get partition
    is_bp, set_a, set_b = get_bipartition(4, edges_bipartite)
    print(f"Partition: {set_a} and {set_b}")

    # Possible bipartition
    dislikes = [[1, 2], [1, 3], [2, 4]]
    print(f"Can split with dislikes: {possible_bipartition(4, dislikes)}")
```

### Union-Find Approach

```python
class UnionFind:
    def __init__(self, n):
        self.parent = list(range(n))

    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union(self, x, y):
        self.parent[self.find(x)] = self.find(y)


def is_bipartite_union_find(n: int, edges: List[List[int]]) -> bool:
    """
    Bipartite check using Union-Find.
    Idea: For each node, union all its neighbors.
    If node and neighbor are in same set, not bipartite.
    """
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    uf = UnionFind(n)

    for node in range(n):
        neighbors = graph[node]
        if not neighbors:
            continue

        # All neighbors should be in same set (opposite to node)
        first_neighbor = neighbors[0]
        for neighbor in neighbors:
            # If node and neighbor in same set, not bipartite
            if uf.find(node) == uf.find(neighbor):
                return False
            # Union all neighbors together
            uf.union(first_neighbor, neighbor)

    return True
```

## Common Patterns

### Pattern 1: Two-Group Division
**When to use:** Split elements into two groups with constraints.

**Approach:**
1. Build graph where edges represent "must be in different groups"
2. Check if graph is bipartite
3. If yes, the coloring gives the two groups

**Example problems:** Possible Bipartition, Team Splitting

### Pattern 2: Conflict Graph
**When to use:** Check if assignments without conflicts are possible.

**Approach:**
1. Edges represent conflicts
2. Bipartite means conflict-free assignment exists
3. Two colors are the two assignments

**Example problems:** Scheduling conflicts, Resource allocation

### Pattern 3: Odd Cycle Detection
**When to use:** Explicitly finding odd cycles.

**Approach:**
1. If not bipartite, odd cycle exists
2. Modify BFS/DFS to track parent and reconstruct cycle
3. Cycle found when same-color conflict detected

**Example problems:** Find odd cycle, Graph cycle analysis

## Interview Tips

### Questions to Ask the Interviewer
- "Is the graph connected?"
- "Should I return the partition or just boolean?"
- "Are there self-loops?" (Automatically not bipartite)
- "Can there be isolated vertices?"

### Common Mistakes to Avoid
- Not checking all components (disconnected graph)
- Wrong color initialization (use -1 for uncolored, not 0)
- Forgetting that bipartite means no ODD cycles (even cycles are fine)
- Not handling empty graph (trivially bipartite)

### Optimization Opportunities
- Early termination on first conflict
- BFS may be slightly faster in practice
- Can use Union-Find for alternative approach

### What Interviewers Look For
- Correct BFS/DFS coloring logic
- Handling disconnected components
- Understanding the odd cycle connection
- Clean code structure

## Corner Cases

- **Empty graph:** Bipartite (no edges to violate)
- **Single vertex:** Bipartite
- **Self-loop:** Not bipartite (vertex adjacent to itself)
- **Disconnected components:** Check each separately
- **Complete graph K_n (n > 2):** Not bipartite
- **Tree:** Always bipartite (no cycles)

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Is Graph Bipartite? | Medium | [LeetCode 785](https://leetcode.com/problems/is-graph-bipartite) | Basic check |
| Possible Bipartition | Medium | [LeetCode 886](https://leetcode.com/problems/possible-bipartition) | Dislike graph |
| Flower Planting With No Adjacent | Medium | [LeetCode 1042](https://leetcode.com/problems/flower-planting-with-no-adjacent) | Graph coloring |
| Maximum Bipartite Matching | Hard | Various | Hungarian algorithm |
| Check If Move Is Legal | Medium | [LeetCode 1958](https://leetcode.com/problems/check-if-move-is-legal) | Grid coloring |

### Recommended Practice Order
1. Start with "Is Graph Bipartite?" for basic implementation
2. Practice "Possible Bipartition" for application
3. Explore graph coloring problems

## Related Topics

- [BFS](./03-bfs.md) - Primary algorithm for bipartite check
- [DFS](./04-dfs.md) - Alternative approach
- [Cycle Detection (Undirected)](./06-cycle-detection-undirected.md) - Odd cycle detection
- [Union-Find](./14-union-find.md) - Alternative approach
