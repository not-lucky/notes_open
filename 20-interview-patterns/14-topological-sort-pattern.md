# Topological Sort Pattern

## Overview

Topological sort orders vertices in a directed acyclic graph (DAG) such that for every directed edge from vertex A to vertex B, A comes before B in the ordering. It's essential for problems involving dependencies, prerequisites, or any sequential ordering constraints.

The two main approaches are Kahn's algorithm (BFS with in-degree tracking) and DFS-based sorting (post-order traversal with reversal). Both achieve O(V + E) time complexity.

Topological sort appears in course scheduling, build systems, task ordering, and anywhere dependencies exist. Interviewers love it because it tests graph understanding, cycle detection, and algorithmic thinking about ordering.

## Time and Space Complexity

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Topological sort | O(V + E) | O(V + E) | V vertices, E edges |
| Cycle detection | O(V + E) | O(V) | As part of sorting |
| Find all orderings | O(V! * V) | O(V! * V) | Exponential combinations |
| Parallel scheduling | O(V + E) | O(V) | Level-based approach |

**Analysis:**
- Each vertex and edge processed once: O(V + E)
- Space for adjacency list and in-degree array: O(V + E)
- If graph has cycle, topological sort is impossible

## Key Concepts

### Kahn's Algorithm (BFS)
Track in-degree (number of incoming edges) for each vertex. Process vertices with in-degree 0 first. When processing a vertex, decrease in-degrees of neighbors. Vertices with in-degree 0 become processable.

### DFS-Based Approach
Perform DFS, adding vertices to result in post-order (after all descendants processed). Reverse the result for topological order. Detect cycles via "being processed" state.

### Cycle Detection
If we can't process all vertices (BFS) or find a back edge to an ancestor (DFS), the graph has a cycle and topological sort is impossible.

## Implementation

```python
from collections import deque, defaultdict


def topological_sort_kahn(num_vertices: int,
                          edges: list[tuple[int, int]]) -> list[int]:
    """
    Topological sort using Kahn's algorithm (BFS).

    Args:
        num_vertices: Number of vertices (0 to n-1)
        edges: List of (from, to) directed edges

    Returns:
        Topological ordering, or empty list if cycle exists

    Example:
        >>> topological_sort_kahn(4, [(0, 1), (0, 2), (1, 3), (2, 3)])
        [0, 1, 2, 3]  # or [0, 2, 1, 3]
    """
    # Build adjacency list and in-degree count
    adj = defaultdict(list)
    in_degree = [0] * num_vertices

    for src, dst in edges:
        adj[src].append(dst)
        in_degree[dst] += 1

    # Start with vertices having no dependencies
    queue = deque([v for v in range(num_vertices) if in_degree[v] == 0])
    result = []

    while queue:
        vertex = queue.popleft()
        result.append(vertex)

        for neighbor in adj[vertex]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)

    # Check for cycle
    if len(result) != num_vertices:
        return []  # Cycle detected

    return result


def topological_sort_dfs(num_vertices: int,
                         edges: list[tuple[int, int]]) -> list[int]:
    """
    Topological sort using DFS (post-order reversal).

    Args:
        num_vertices: Number of vertices
        edges: List of (from, to) directed edges

    Returns:
        Topological ordering, or empty list if cycle exists
    """
    adj = defaultdict(list)
    for src, dst in edges:
        adj[src].append(dst)

    # States: 0 = unvisited, 1 = in progress, 2 = completed
    state = [0] * num_vertices
    result = []
    has_cycle = False

    def dfs(vertex: int):
        nonlocal has_cycle
        if has_cycle:
            return

        state[vertex] = 1  # Mark as in progress

        for neighbor in adj[vertex]:
            if state[neighbor] == 1:  # Back edge - cycle!
                has_cycle = True
                return
            if state[neighbor] == 0:
                dfs(neighbor)

        state[vertex] = 2  # Mark as completed
        result.append(vertex)

    for v in range(num_vertices):
        if state[v] == 0:
            dfs(v)

    if has_cycle:
        return []

    return result[::-1]  # Reverse post-order
```

### Variations

```python
def can_finish_courses(num_courses: int,
                       prerequisites: list[list[int]]) -> bool:
    """
    Determine if all courses can be finished (no cycles).
    Classic topological sort feasibility check.
    """
    adj = defaultdict(list)
    in_degree = [0] * num_courses

    for course, prereq in prerequisites:
        adj[prereq].append(course)
        in_degree[course] += 1

    queue = deque([c for c in range(num_courses) if in_degree[c] == 0])
    completed = 0

    while queue:
        course = queue.popleft()
        completed += 1

        for next_course in adj[course]:
            in_degree[next_course] -= 1
            if in_degree[next_course] == 0:
                queue.append(next_course)

    return completed == num_courses


def find_course_order(num_courses: int,
                      prerequisites: list[list[int]]) -> list[int]:
    """
    Find valid order to take all courses.
    """
    adj = defaultdict(list)
    in_degree = [0] * num_courses

    for course, prereq in prerequisites:
        adj[prereq].append(course)
        in_degree[course] += 1

    queue = deque([c for c in range(num_courses) if in_degree[c] == 0])
    order = []

    while queue:
        course = queue.popleft()
        order.append(course)

        for next_course in adj[course]:
            in_degree[next_course] -= 1
            if in_degree[next_course] == 0:
                queue.append(next_course)

    return order if len(order) == num_courses else []


def parallel_courses(n: int, relations: list[list[int]]) -> int:
    """
    Find minimum semesters to complete all courses.
    Courses with no dependencies can be taken in parallel.
    """
    adj = defaultdict(list)
    in_degree = [0] * (n + 1)

    for prereq, course in relations:
        adj[prereq].append(course)
        in_degree[course] += 1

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

            for next_course in adj[course]:
                in_degree[next_course] -= 1
                if in_degree[next_course] == 0:
                    queue.append(next_course)

    return semesters if completed == n else -1


def alien_dictionary(words: list[str]) -> str:
    """
    Determine order of characters in alien language.
    Build graph from word ordering, then topological sort.
    """
    # Build graph
    adj = defaultdict(set)
    in_degree = {c: 0 for word in words for c in word}

    for i in range(len(words) - 1):
        w1, w2 = words[i], words[i + 1]
        min_len = min(len(w1), len(w2))

        # Check for invalid case: "abc" before "ab"
        if len(w1) > len(w2) and w1[:min_len] == w2[:min_len]:
            return ""

        for j in range(min_len):
            if w1[j] != w2[j]:
                if w2[j] not in adj[w1[j]]:
                    adj[w1[j]].add(w2[j])
                    in_degree[w2[j]] += 1
                break

    # Topological sort
    queue = deque([c for c in in_degree if in_degree[c] == 0])
    result = []

    while queue:
        c = queue.popleft()
        result.append(c)

        for next_c in adj[c]:
            in_degree[next_c] -= 1
            if in_degree[next_c] == 0:
                queue.append(next_c)

    if len(result) != len(in_degree):
        return ""  # Cycle

    return ''.join(result)


def all_topological_orderings(num_vertices: int,
                               edges: list[tuple[int, int]]) -> list[list[int]]:
    """
    Find all valid topological orderings (backtracking).
    """
    adj = defaultdict(list)
    in_degree = [0] * num_vertices

    for src, dst in edges:
        adj[src].append(dst)
        in_degree[dst] += 1

    result = []

    def backtrack(current: list[int], visited: set[int]):
        if len(current) == num_vertices:
            result.append(current[:])
            return

        for v in range(num_vertices):
            if v not in visited and in_degree[v] == 0:
                # Choose v
                visited.add(v)
                current.append(v)
                for neighbor in adj[v]:
                    in_degree[neighbor] -= 1

                backtrack(current, visited)

                # Unchoose v
                visited.remove(v)
                current.pop()
                for neighbor in adj[v]:
                    in_degree[neighbor] += 1

    backtrack([], set())
    return result
```

## Common Patterns

### Pattern 1: Task/Course Scheduling
**When to use:** Determine if tasks can be ordered or find valid ordering

**Approach:**
1. Model as graph: task -> dependencies
2. Run topological sort
3. If all vertices processed, valid ordering exists

**Example problems:** Course Schedule I/II, Task Scheduler with Dependencies

### Pattern 2: Minimum Time for Parallel Execution
**When to use:** Tasks can run in parallel if dependencies satisfied

**Approach:**
1. Use Kahn's algorithm with level tracking
2. Each "level" of BFS is one time unit
3. Count levels needed to process all

**Example problems:** Parallel Courses, Minimum Height Trees

### Pattern 3: Order Determination from Constraints
**When to use:** Determine ordering from pairwise comparisons

**Approach:**
1. Build graph from comparison constraints
2. Topological sort gives valid ordering
3. Handle cycles and insufficient information

**Example problems:** Alien Dictionary, Sequence Reconstruction

### Pattern 4: All Valid Orderings
**When to use:** Enumerate all possible valid orderings

**Approach:**
1. Backtracking with in-degree tracking
2. At each step, try all vertices with in-degree 0
3. Recursively build and backtrack

**Example problems:** All Topological Sorts, Task Scheduling Variants

## Interview Tips

### Questions to Ask the Interviewer
- Can there be cycles? (If yes, need cycle detection)
- Is there guaranteed to be a valid ordering?
- Should I return one ordering or check if possible?
- What if multiple valid orderings exist?

### Common Mistakes to Avoid
- Forgetting to check for cycles (result.length != vertices)
- Wrong edge direction (A depends on B vs B depends on A)
- Not handling disconnected components in DFS
- Off-by-one with 0-indexed vs 1-indexed vertices

### Optimization Opportunities
- Early termination once cycle detected
- Use set instead of list for adjacency if duplicate edges possible
- For multiple queries, precompute and cache

### What Interviewers Look For
- Understanding of when topological sort applies
- Ability to model problem as directed graph
- Correct cycle detection
- Clean implementation of BFS or DFS approach

## Corner Cases

- **Empty graph:** Return empty list
- **Single vertex:** Return [0]
- **No edges:** Any ordering works
- **Self-loop:** Cycle, return empty
- **Disconnected components:** All must be processed
- **Multiple valid orderings:** Return any valid one (unless all required)

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Course Schedule | Medium | [LeetCode 207](https://leetcode.com/problems/course-schedule) | Cycle detection |
| Course Schedule II | Medium | [LeetCode 210](https://leetcode.com/problems/course-schedule-ii) | Find ordering |
| Alien Dictionary | Hard | [LeetCode 269](https://leetcode.com/problems/alien-dictionary) | Build graph from words |
| Parallel Courses | Medium | [LeetCode 1136](https://leetcode.com/problems/parallel-courses) | Level-based scheduling |
| Sequence Reconstruction | Medium | [LeetCode 444](https://leetcode.com/problems/sequence-reconstruction) | Unique ordering check |
| Minimum Height Trees | Medium | [LeetCode 310](https://leetcode.com/problems/minimum-height-trees) | Related graph problem |

### Recommended Practice Order
1. Start with Course Schedule for cycle detection
2. Practice Course Schedule II for ordering
3. Master Parallel Courses for level tracking
4. Challenge with Alien Dictionary

## Related Topics

- [Graphs](../10-graphs/README.md) - Graph fundamentals
- [BFS Pattern](./07-bfs-pattern.md) - Kahn's algorithm base
- [DFS Pattern](./08-dfs-pattern.md) - DFS-based approach
- [Cycle Detection](../10-graphs/10-detect-cycle.md) - Related concept
