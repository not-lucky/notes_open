# Topological Sort

## Overview

Topological sort produces a linear ordering of vertices in a Directed Acyclic Graph (DAG) such that for every directed edge (u, v), vertex u comes before v. This ordering represents a valid sequence for completing tasks with dependencies.

Topological sort has many real-world applications: build systems (compiling in dependency order), course scheduling (taking prerequisites first), task scheduling, and package installation. It only works on DAGs—if there's a cycle, no valid ordering exists.

Two main algorithms compute topological sort: **Kahn's algorithm** (BFS-based using in-degrees) and **DFS-based** (using finish times). Both run in O(V + E) time and are common in interviews.

## Time and Space Complexity

| Algorithm | Time | Space |
|-----------|------|-------|
| Kahn's (BFS) | O(V + E) | O(V) |
| DFS-based | O(V + E) | O(V) |

**Analysis:**
- Both visit each vertex and edge once: O(V + E)
- Kahn's uses queue of at most O(V) vertices
- DFS uses recursion stack of at most O(V) depth

## Key Concepts

### DAG Requirement

Topological sort only works on DAGs:
- **Directed:** Edge direction defines ordering constraint
- **Acyclic:** A cycle would create impossible ordering (A before B, B before C, C before A)

```
Valid DAG for topo sort:    Invalid (has cycle):
A → B → D                   A → B
    ↓                       ↑   ↓
    C                       D ← C
Order: A, B, C, D           No valid order
```

### Multiple Valid Orderings

A DAG may have multiple valid topological orders:

```
A → C
B → C
Both [A, B, C] and [B, A, C] are valid
```

### Kahn's Algorithm (BFS-based)

1. Compute in-degree for each vertex
2. Add all vertices with in-degree 0 to queue
3. Process queue: remove vertex, decrease in-degrees of neighbors
4. When neighbor's in-degree becomes 0, add to queue
5. If not all vertices processed, cycle exists

### DFS-based Algorithm

1. Run DFS, tracking visit state
2. After visiting all descendants of a vertex, add it to result
3. Reverse the result (or prepend instead of append)
4. Post-order traversal gives reverse topological order

## Implementation

```python
from collections import defaultdict, deque
from typing import List, Dict, Optional

def topological_sort_kahn(n: int, edges: List[List[int]]) -> List[int]:
    """
    Topological sort using Kahn's algorithm (BFS with in-degrees).

    Args:
        n: Number of vertices (0 to n-1)
        edges: List of directed edges [[from, to], ...]

    Returns:
        List of vertices in topological order, or empty if cycle exists

    Time: O(V + E)
    Space: O(V)
    """
    # Build graph and compute in-degrees
    graph = defaultdict(list)
    in_degree = [0] * n

    for u, v in edges:
        graph[u].append(v)
        in_degree[v] += 1

    # Start with vertices having no incoming edges
    queue = deque([v for v in range(n) if in_degree[v] == 0])
    result = []

    while queue:
        vertex = queue.popleft()
        result.append(vertex)

        for neighbor in graph[vertex]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)

    # Check if all vertices are included (no cycle)
    if len(result) != n:
        return []  # Cycle detected

    return result


def topological_sort_dfs(n: int, edges: List[List[int]]) -> List[int]:
    """
    Topological sort using DFS (post-order approach).

    Args:
        n: Number of vertices (0 to n-1)
        edges: List of directed edges [[from, to], ...]

    Returns:
        List of vertices in topological order, or empty if cycle exists

    Time: O(V + E)
    Space: O(V)
    """
    WHITE, GRAY, BLACK = 0, 1, 2

    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)

    color = [WHITE] * n
    result = []
    has_cycle = False

    def dfs(node: int) -> None:
        nonlocal has_cycle
        if has_cycle:
            return

        color[node] = GRAY

        for neighbor in graph[node]:
            if color[neighbor] == GRAY:
                has_cycle = True
                return
            if color[neighbor] == WHITE:
                dfs(neighbor)

        color[node] = BLACK
        result.append(node)  # Post-order: add after descendants

    for node in range(n):
        if color[node] == WHITE:
            dfs(node)

    if has_cycle:
        return []

    return result[::-1]  # Reverse to get correct order


def course_schedule_order(
    num_courses: int,
    prerequisites: List[List[int]]
) -> List[int]:
    """
    Course Schedule II: Find order to take all courses.
    Returns empty if impossible (cycle in prerequisites).
    """
    graph = defaultdict(list)
    in_degree = [0] * num_courses

    # Build graph: prereq → course (prereq must come before course)
    for course, prereq in prerequisites:
        graph[prereq].append(course)
        in_degree[course] += 1

    queue = deque([c for c in range(num_courses) if in_degree[c] == 0])
    order = []

    while queue:
        course = queue.popleft()
        order.append(course)

        for next_course in graph[course]:
            in_degree[next_course] -= 1
            if in_degree[next_course] == 0:
                queue.append(next_course)

    return order if len(order) == num_courses else []


def all_topological_sorts(n: int, edges: List[List[int]]) -> List[List[int]]:
    """
    Find all valid topological orderings.
    Uses backtracking. Can be exponential!
    """
    graph = defaultdict(list)
    in_degree = [0] * n

    for u, v in edges:
        graph[u].append(v)
        in_degree[v] += 1

    result = []
    current = []
    visited = [False] * n

    def backtrack():
        if len(current) == n:
            result.append(current[:])
            return

        for v in range(n):
            if not visited[v] and in_degree[v] == 0:
                # Choose
                visited[v] = True
                current.append(v)
                for neighbor in graph[v]:
                    in_degree[neighbor] -= 1

                # Explore
                backtrack()

                # Unchoose (backtrack)
                visited[v] = False
                current.pop()
                for neighbor in graph[v]:
                    in_degree[neighbor] += 1

    backtrack()
    return result


# Example usage
if __name__ == "__main__":
    # Simple DAG
    edges = [[0, 1], [0, 2], [1, 3], [2, 3]]
    print(f"Kahn's order: {topological_sort_kahn(4, edges)}")
    print(f"DFS order: {topological_sort_dfs(4, edges)}")
    print(f"All orders: {all_topological_sorts(4, edges)}")

    # Course schedule
    prereqs = [[1, 0], [2, 0], [3, 1], [3, 2]]
    print(f"Course order: {course_schedule_order(4, prereqs)}")
```

### Parallel Task Scheduling

```python
def parallel_courses(n: int, relations: List[List[int]]) -> int:
    """
    Find minimum semesters to take all courses.
    Each semester, take all courses with 0 in-degree.
    Returns -1 if cycle exists.
    """
    graph = defaultdict(list)
    in_degree = [0] * (n + 1)  # 1-indexed

    for prev, next_c in relations:
        graph[prev].append(next_c)
        in_degree[next_c] += 1

    # Start with courses having no prerequisites
    queue = deque([c for c in range(1, n + 1) if in_degree[c] == 0])
    semesters = 0
    completed = 0

    while queue:
        semesters += 1
        # Take all available courses this semester
        for _ in range(len(queue)):
            course = queue.popleft()
            completed += 1

            for next_course in graph[course]:
                in_degree[next_course] -= 1
                if in_degree[next_course] == 0:
                    queue.append(next_course)

    return semesters if completed == n else -1
```

## Common Patterns

### Pattern 1: Course Schedule
**When to use:** Ordering tasks with prerequisites.

**Approach:**
1. Build graph: prerequisite → dependent task
2. Apply Kahn's or DFS topological sort
3. If not all tasks in result, cycle exists (impossible)

**Example problems:** Course Schedule I & II, Parallel Courses

### Pattern 2: Alien Dictionary
**When to use:** Deriving order from constraints.

**Approach:**
1. Extract ordering constraints by comparing adjacent strings
2. Build directed graph from constraints
3. Topological sort gives the order

**Example problems:** Alien Dictionary, Largest Lexicographical String

### Pattern 3: Build Order with Levels
**When to use:** Finding minimum rounds to complete all tasks.

**Approach:**
1. Use Kahn's algorithm
2. Process queue level by level (like BFS)
3. Each level is one round

**Example problems:** Parallel Courses, Minimum Height Trees

## Interview Tips

### Questions to Ask the Interviewer
- "Is the graph guaranteed to be acyclic?"
- "If there's a cycle, should I return empty or error?"
- "Is there a unique correct order or are multiple valid?"
- "Are vertices 0-indexed or 1-indexed?"

### Common Mistakes to Avoid
- Not handling cycles (checking if all vertices processed)
- Edge direction confusion (u before v means u → v)
- Forgetting to reverse result in DFS approach
- Not considering disconnected components

### Optimization Opportunities
- Kahn's naturally gives one valid order
- DFS can be combined with cycle detection
- For parallel scheduling, track level in Kahn's

### What Interviewers Look For
- Understanding DAG requirement
- Correct implementation of either algorithm
- Cycle detection as part of the solution
- Ability to explain why the algorithm works

## Corner Cases

- **Empty graph:** Return empty list or [0, 1, ..., n-1]
- **Single vertex:** Return [0]
- **Cycle exists:** Return empty list (no valid order)
- **Disconnected DAG:** Still has valid topological orders
- **Multiple valid orders:** Return any one
- **Self-loop:** Immediately indicates cycle

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Course Schedule | Medium | [LeetCode 207](https://leetcode.com/problems/course-schedule) | Cycle detection only |
| Course Schedule II | Medium | [LeetCode 210](https://leetcode.com/problems/course-schedule-ii) | Return the order |
| Alien Dictionary | Hard | [LeetCode 269](https://leetcode.com/problems/alien-dictionary) | Build graph from strings |
| Parallel Courses | Medium | [LeetCode 1136](https://leetcode.com/problems/parallel-courses) | Min semesters |
| Sequence Reconstruction | Medium | [LeetCode 444](https://leetcode.com/problems/sequence-reconstruction) | Unique topo order |

### Recommended Practice Order
1. Start with "Course Schedule II" for basic implementation
2. Move to "Parallel Courses" for level-based processing
3. Challenge yourself with "Alien Dictionary"

## Related Topics

- [Cycle Detection (Directed)](./07-cycle-detection-directed.md) - Must detect cycles first
- [DFS](./04-dfs.md) - Base for DFS-based approach
- [BFS](./03-bfs.md) - Base for Kahn's algorithm
- [Graph Basics](./01-graph-basics.md) - Understanding DAGs
