# DFS Pattern

## Overview

Depth-First Search (DFS) explores a graph or tree by going as deep as possible along each branch before backtracking. It naturally uses a stack (or recursion) to track the path and backtrack when reaching dead ends.

DFS excels at problems requiring exhaustive exploration, path finding, or computing properties that depend on subtree values. Unlike BFS, DFS doesn't guarantee shortest paths but uses less space for deep, narrow structures.

DFS is essential for technical interviews, appearing in tree problems, graph connectivity, backtracking, and problems where you need to explore all possibilities or compute aggregate values over subtrees.

## Time and Space Complexity

| Application | Time | Space | Notes |
|-------------|------|-------|-------|
| Tree traversal | O(n) | O(h) | h = height of tree |
| Graph traversal | O(V + E) | O(V) | Recursion/stack + visited |
| Grid traversal | O(R * C) | O(R * C) | Worst case: entire grid is path |
| Path finding | O(V + E) | O(V) | May explore all paths |

**Analysis:**
- Time is O(V + E) for graphs (each vertex and edge visited once)
- Space is O(h) for trees where h is height, O(V) worst case for graphs
- Recursion uses call stack; iterative version uses explicit stack

## Key Concepts

### Recursive DFS
The natural implementation uses function calls for backtracking. Process current node, recursively process children, return aggregated result. Call stack handles backtracking automatically.

### Iterative DFS
Use an explicit stack instead of recursion. Push start node, pop and process, push neighbors. Useful for avoiding stack overflow on deep structures.

### Pre-order, In-order, Post-order
Different orderings for when you process the current node relative to its children. Pre-order processes before children, post-order after, in-order between left and right (binary trees only).

## Implementation

```python
from collections import defaultdict


def dfs_tree_recursive(root) -> list[int]:
    """
    DFS traversal of binary tree (pre-order).

    Args:
        root: Root of binary tree

    Returns:
        List of values in DFS order

    Example:
        >>> #     1
        >>> #    / \
        >>> #   2   3
        >>> #  / \
        >>> # 4   5
        >>> dfs_tree_recursive(root)
        [1, 2, 4, 5, 3]
    """
    result = []

    def dfs(node):
        if not node:
            return

        result.append(node.val)  # Pre-order: process before children
        dfs(node.left)
        dfs(node.right)

    dfs(root)
    return result


def dfs_graph_iterative(graph: dict, start: int) -> list[int]:
    """
    DFS traversal of graph using iterative approach.

    Args:
        graph: Adjacency list representation
        start: Starting vertex

    Returns:
        List of vertices in DFS order
    """
    visited = set()
    result = []
    stack = [start]

    while stack:
        node = stack.pop()

        if node in visited:
            continue

        visited.add(node)
        result.append(node)

        # Add neighbors in reverse order for consistent ordering
        for neighbor in reversed(graph.get(node, [])):
            if neighbor not in visited:
                stack.append(neighbor)

    return result


def max_depth_binary_tree(root) -> int:
    """
    Find maximum depth of binary tree using DFS.

    Args:
        root: Root of binary tree

    Returns:
        Maximum depth (root is depth 1)
    """
    if not root:
        return 0

    left_depth = max_depth_binary_tree(root.left)
    right_depth = max_depth_binary_tree(root.right)

    return max(left_depth, right_depth) + 1
```

### Variations

```python
def has_path_sum(root, target_sum: int) -> bool:
    """Check if root-to-leaf path exists with given sum."""
    if not root:
        return False

    # Leaf node
    if not root.left and not root.right:
        return root.val == target_sum

    # Check left and right subtrees with reduced target
    remaining = target_sum - root.val
    return (has_path_sum(root.left, remaining) or
            has_path_sum(root.right, remaining))


def num_islands(grid: list[list[str]]) -> int:
    """Count islands in grid. DFS to mark connected land."""
    if not grid:
        return 0

    rows, cols = len(grid), len(grid[0])
    count = 0

    def dfs(r, c):
        if r < 0 or r >= rows or c < 0 or c >= cols or grid[r][c] != '1':
            return

        grid[r][c] = '0'  # Mark visited

        dfs(r + 1, c)
        dfs(r - 1, c)
        dfs(r, c + 1)
        dfs(r, c - 1)

    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == '1':
                count += 1
                dfs(r, c)

    return count


def all_paths_source_target(graph: list[list[int]]) -> list[list[int]]:
    """Find all paths from node 0 to node n-1 in DAG."""
    n = len(graph)
    result = []

    def dfs(node, path):
        if node == n - 1:
            result.append(path[:])
            return

        for neighbor in graph[node]:
            path.append(neighbor)
            dfs(neighbor, path)
            path.pop()  # Backtrack

    dfs(0, [0])
    return result


def lowest_common_ancestor(root, p, q):
    """Find LCA of two nodes using DFS."""
    if not root or root == p or root == q:
        return root

    left = lowest_common_ancestor(root.left, p, q)
    right = lowest_common_ancestor(root.right, p, q)

    if left and right:
        return root  # p and q are in different subtrees

    return left if left else right


def diameter_of_binary_tree(root) -> int:
    """
    Find diameter (longest path) of binary tree.
    Uses post-order DFS to compute depths.
    """
    diameter = 0

    def depth(node):
        nonlocal diameter
        if not node:
            return 0

        left = depth(node.left)
        right = depth(node.right)

        # Update diameter: path through current node
        diameter = max(diameter, left + right)

        # Return depth for parent's calculation
        return max(left, right) + 1

    depth(root)
    return diameter
```

## Common Patterns

### Pattern 1: Tree Property Computation
**When to use:** Compute value based on subtree properties (depth, sum, diameter)

**Approach:**
1. Recursively compute property for left and right subtrees
2. Combine results with current node
3. Return aggregated value to parent

**Example problems:** Maximum Depth, Diameter, Balanced Tree, Subtree Sum

### Pattern 2: Path Finding
**When to use:** Find path(s) satisfying conditions

**Approach:**
1. Track current path during traversal
2. At decision points (leaves, target), check if path is valid
3. Backtrack by removing current node after exploring

**Example problems:** Path Sum, All Paths Source to Target, Root to Leaf Paths

### Pattern 3: Connected Components
**When to use:** Count or process connected regions in graph/grid

**Approach:**
1. For each unvisited node, start DFS
2. Mark all reachable nodes as visited
3. Each DFS from fresh node = new component

**Example problems:** Number of Islands, Number of Provinces, Flood Fill

### Pattern 4: Graph Cycle Detection
**When to use:** Detect cycles in directed or undirected graphs

**Approach:**
1. Track nodes in current recursion path (on stack)
2. If neighbor is on current path, cycle found
3. Different from just "visited" - need recursion stack state

**Example problems:** Course Schedule, Detect Cycle in Directed Graph

## Interview Tips

### Questions to Ask the Interviewer
- Do I need all paths or just check if one exists?
- For graphs, is it directed or undirected?
- Can I modify the input (for visited tracking)?
- What should I return if no valid path/result exists?

### Common Mistakes to Avoid
- Stack overflow on very deep trees - consider iterative
- Forgetting to backtrack in path-finding problems
- Using visited set incorrectly for cycle detection (need recursion stack)
- Not handling disconnected components

### Optimization Opportunities
- Memoization when subproblems repeat (tree DP)
- Early termination when answer found
- Iterative for extremely deep structures
- Bottom-up DP instead of recursive DFS for some problems

### What Interviewers Look For
- Understanding of recursion and call stack
- Correct backtracking implementation
- Distinguishing when DFS vs BFS is appropriate
- Clean, readable recursive code

## Corner Cases

- **Empty tree/graph:** Return appropriate default (0, [], null)
- **Single node:** Often the answer itself
- **Disconnected components:** May need to start DFS from multiple nodes
- **Very deep tree:** Risk of stack overflow
- **Cycles in undirected graph:** Need careful visited handling
- **Self-loops:** May need special handling depending on problem

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Maximum Depth of Binary Tree | Easy | [LeetCode 104](https://leetcode.com/problems/maximum-depth-of-binary-tree) | Basic recursion |
| Path Sum | Easy | [LeetCode 112](https://leetcode.com/problems/path-sum) | Root to leaf path |
| Number of Islands | Medium | [LeetCode 200](https://leetcode.com/problems/number-of-islands) | Connected components |
| All Paths Source to Target | Medium | [LeetCode 797](https://leetcode.com/problems/all-paths-from-source-to-target) | Path enumeration |
| Lowest Common Ancestor | Medium | [LeetCode 236](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree) | Classic tree DFS |
| Diameter of Binary Tree | Easy | [LeetCode 543](https://leetcode.com/problems/diameter-of-binary-tree) | Post-order computation |
| Course Schedule | Medium | [LeetCode 207](https://leetcode.com/problems/course-schedule) | Cycle detection |

### Recommended Practice Order
1. Start with Maximum Depth for basic recursion
2. Practice Path Sum for path tracking
3. Master Number of Islands for graph DFS
4. Challenge with Course Schedule for cycle detection

## Related Topics

- [BFS Pattern](./07-bfs-pattern.md) - Alternative traversal
- [Trees](../08-trees/README.md) - Tree fundamentals
- [Graphs](../10-graphs/README.md) - Graph fundamentals
- [Backtracking](../15-backtracking/README.md) - Extension of DFS pattern
- [Recursion](../01-fundamentals/04-recursion-basics.md) - Foundation for DFS
