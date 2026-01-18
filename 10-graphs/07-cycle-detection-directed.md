# Cycle Detection in Directed Graphs

## Overview

Cycle detection in directed graphs is more complex than in undirected graphs because direction matters—a path A→B→C doesn't mean C can reach A. A directed cycle exists when following directed edges leads back to a starting vertex.

The standard approach uses **DFS with three colors** (or states): WHITE (unvisited), GRAY (currently exploring), and BLACK (finished exploring). A back edge to a GRAY vertex indicates a cycle. This is different from undirected graphs where we simply track the parent.

Cycle detection in directed graphs is essential for topological sorting (only works on DAGs), dependency resolution (detecting circular dependencies), and deadlock detection. It's a frequent interview topic, especially in course scheduling problems.

## Time and Space Complexity

| Algorithm | Time | Space |
|-----------|------|-------|
| DFS with colors | O(V + E) | O(V) |
| Kahn's algorithm | O(V + E) | O(V) |

**Analysis:**
- Each vertex colored once, each edge checked once: O(V + E)
- Color array/map uses O(V) space
- Recursion stack depth is at most O(V)

## Key Concepts

### Why Parent Tracking Doesn't Work

In directed graphs, parent tracking fails because:

```
A → B → C
↑       |
+-------+  (cycle: C → A)

With parent tracking, when at C:
- Parent is B
- Neighbor A is visited but not parent
- This could be valid (just a diamond) or a cycle

In directed graphs, we need to know if A is currently being explored.
```

### Three-Color Algorithm

Colors represent vertex states during DFS:

1. **WHITE (0):** Not yet visited
2. **GRAY (1):** Currently being explored (on recursion stack)
3. **BLACK (2):** Finished exploring (all descendants processed)

**Cycle detection rule:** If we encounter a GRAY vertex, we've found a back edge (cycle).

```
DFS from A:
A: WHITE → GRAY
  B: WHITE → GRAY
    C: WHITE → GRAY
      Sees A which is GRAY → CYCLE!
```

### Back Edges in Directed Graphs

In DFS of a directed graph, edges are classified as:
- **Tree edges:** Lead to unvisited vertices
- **Back edges:** Lead to ancestor (GRAY) → indicates cycle
- **Forward edges:** Lead to descendant (BLACK)
- **Cross edges:** Lead to non-ancestor/descendant (BLACK)

Only back edges indicate cycles.

### Kahn's Algorithm Alternative

Kahn's algorithm for topological sort can detect cycles:
1. Find all vertices with in-degree 0
2. Remove them and their edges, repeat
3. If vertices remain with no 0 in-degree vertex, cycle exists

## Implementation

```python
from collections import defaultdict, deque
from typing import List, Dict, Set, Tuple

# Color constants
WHITE, GRAY, BLACK = 0, 1, 2


def has_cycle_dfs(n: int, edges: List[List[int]]) -> bool:
    """
    Detect cycle in directed graph using DFS with three colors.

    Args:
        n: Number of vertices (0 to n-1)
        edges: List of directed edges [[from, to], ...]

    Returns:
        True if cycle exists, False otherwise

    Time: O(V + E)
    Space: O(V)
    """
    # Build adjacency list
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)

    color = [WHITE] * n

    def dfs(node: int) -> bool:
        """Returns True if cycle found starting from node."""
        color[node] = GRAY  # Start exploring

        for neighbor in graph[node]:
            if color[neighbor] == GRAY:
                # Back edge to vertex currently being explored
                return True
            if color[neighbor] == WHITE:
                if dfs(neighbor):
                    return True

        color[node] = BLACK  # Done exploring
        return False

    # Check all vertices (graph might be disconnected)
    for node in range(n):
        if color[node] == WHITE:
            if dfs(node):
                return True

    return False


def has_cycle_kahns(n: int, edges: List[List[int]]) -> bool:
    """
    Detect cycle using Kahn's algorithm (topological sort).
    If we can't process all vertices, there's a cycle.
    """
    graph = defaultdict(list)
    in_degree = [0] * n

    for u, v in edges:
        graph[u].append(v)
        in_degree[v] += 1

    # Start with all vertices having in-degree 0
    queue = deque([v for v in range(n) if in_degree[v] == 0])
    processed = 0

    while queue:
        node = queue.popleft()
        processed += 1

        for neighbor in graph[node]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)

    # If not all vertices processed, cycle exists
    return processed != n


def find_cycle_path(n: int, edges: List[List[int]]) -> List[int]:
    """
    Find and return the actual cycle path if one exists.

    Returns:
        List of vertices forming a cycle, or empty list if no cycle
    """
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)

    color = [WHITE] * n
    parent = [-1] * n
    cycle_start = -1
    cycle_end = -1

    def dfs(node: int) -> bool:
        nonlocal cycle_start, cycle_end
        color[node] = GRAY

        for neighbor in graph[node]:
            if color[neighbor] == GRAY:
                cycle_start = neighbor
                cycle_end = node
                return True
            if color[neighbor] == WHITE:
                parent[neighbor] = node
                if dfs(neighbor):
                    return True

        color[node] = BLACK
        return False

    for node in range(n):
        if color[node] == WHITE:
            if dfs(node):
                # Reconstruct cycle
                cycle = []
                current = cycle_end
                while current != cycle_start:
                    cycle.append(current)
                    current = parent[current]
                cycle.append(cycle_start)
                cycle.reverse()
                return cycle

    return []


def can_finish_courses(
    num_courses: int,
    prerequisites: List[List[int]]
) -> bool:
    """
    Course Schedule problem: can all courses be finished?
    Prerequisites form directed edges. If cycle, can't finish.
    """
    graph = defaultdict(list)
    for course, prereq in prerequisites:
        graph[prereq].append(course)

    color = [WHITE] * num_courses

    def has_cycle(course: int) -> bool:
        color[course] = GRAY

        for next_course in graph[course]:
            if color[next_course] == GRAY:
                return True
            if color[next_course] == WHITE and has_cycle(next_course):
                return True

        color[course] = BLACK
        return False

    for course in range(num_courses):
        if color[course] == WHITE:
            if has_cycle(course):
                return False

    return True


# Example usage
if __name__ == "__main__":
    # DAG (no cycle)
    dag_edges = [[0, 1], [1, 2], [0, 2]]
    print(f"DAG has cycle: {has_cycle_dfs(3, dag_edges)}")

    # Graph with cycle
    cycle_edges = [[0, 1], [1, 2], [2, 0]]
    print(f"Cycle graph has cycle: {has_cycle_dfs(3, cycle_edges)}")

    # Find cycle path
    cycle_path = find_cycle_path(3, cycle_edges)
    print(f"Cycle path: {cycle_path}")

    # Course schedule
    prereqs = [[1, 0], [0, 1]]  # Circular dependency
    print(f"Can finish courses: {can_finish_courses(2, prereqs)}")
```

### Iterative DFS with Colors

```python
def has_cycle_iterative(n: int, edges: List[List[int]]) -> bool:
    """
    Iterative DFS with colors to detect cycle.
    Uses explicit stack to avoid recursion limit.
    """
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)

    color = [WHITE] * n

    for start in range(n):
        if color[start] != WHITE:
            continue

        # Stack contains (node, iterator over neighbors)
        stack = [(start, iter(graph[start]))]
        color[start] = GRAY

        while stack:
            node, neighbors = stack[-1]

            try:
                neighbor = next(neighbors)
                if color[neighbor] == GRAY:
                    return True
                if color[neighbor] == WHITE:
                    color[neighbor] = GRAY
                    stack.append((neighbor, iter(graph[neighbor])))
            except StopIteration:
                # Done with all neighbors
                color[node] = BLACK
                stack.pop()

    return False
```

## Common Patterns

### Pattern 1: Course Schedule / Dependency Check
**When to use:** Checking if tasks with dependencies can be completed.

**Approach:**
1. Build directed graph: dependency → task
2. Check for cycles using DFS with colors
3. No cycle means all tasks can be completed

**Example problems:** Course Schedule I & II, Task Scheduler

### Pattern 2: Topological Sort Validity
**When to use:** Before computing topological order.

**Approach:**
1. Topological sort only works on DAGs
2. Detect cycle first
3. If cycle exists, no valid ordering

**Example problems:** Alien Dictionary, Course Schedule II

### Pattern 3: Deadlock Detection
**When to use:** Checking for circular waits in resource allocation.

**Approach:**
1. Model as directed graph: process → resource → process
2. Cycle means deadlock
3. DFS with colors detects deadlock

**Example problems:** Detect deadlock in concurrent systems

## Interview Tips

### Questions to Ask the Interviewer
- "Is the graph guaranteed to be connected?"
- "Should I return just boolean or the actual cycle?"
- "Can there be self-loops?"
- "Are vertex indices 0-based or 1-based?"

### Common Mistakes to Avoid
- Using undirected cycle detection (parent tracking doesn't work)
- Forgetting to check all components (disconnected graphs)
- Not handling self-loops (edge from v to v is a cycle)
- Confusing edge direction in Course Schedule problems

### Optimization Opportunities
- Iterative DFS avoids recursion limit for deep graphs
- Kahn's algorithm processes in topological order as a bonus
- Early termination once cycle is found

### What Interviewers Look For
- Understanding of why three colors are needed
- Correct handling of back edges
- Ability to explain the difference from undirected case
- Clean implementation of Course Schedule pattern

## Corner Cases

- **Empty graph:** No edges = no cycle
- **Single vertex with self-loop:** Edge [v, v] is a cycle
- **Disconnected graph:** Check all components
- **Multiple edges same direction:** Handle naturally
- **Vertex with no outgoing edges:** Can't start a cycle from it
- **All vertices in one cycle:** Every vertex is GRAY when exploring

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Course Schedule | Medium | [LeetCode 207](https://leetcode.com/problems/course-schedule) | Classic cycle detection |
| Course Schedule II | Medium | [LeetCode 210](https://leetcode.com/problems/course-schedule-ii) | Topo sort if no cycle |
| Alien Dictionary | Hard | [LeetCode 269](https://leetcode.com/problems/alien-dictionary) | Build graph + topo sort |
| Detect Cycles in 2D Grid | Medium | [LeetCode 1559](https://leetcode.com/problems/detect-cycles-in-2d-grid) | Grid as directed graph |
| Parallel Courses | Medium | [LeetCode 1136](https://leetcode.com/problems/parallel-courses) | Topo sort with levels |

### Recommended Practice Order
1. Start with "Course Schedule" for basic cycle detection
2. Move to "Course Schedule II" for topological ordering
3. Challenge yourself with "Alien Dictionary"

## Related Topics

- [Cycle Detection (Undirected)](./06-cycle-detection-undirected.md) - Different approach for undirected
- [Topological Sort](./08-topological-sort.md) - Requires cycle detection first
- [DFS](./04-dfs.md) - Base algorithm for cycle detection
- [Strongly Connected Components](./16-strongly-connected-components.md) - Related directed graph concept
