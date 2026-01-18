# DP on Trees

## Overview

DP on Trees applies dynamic programming to tree structures, where the answer for a node depends on answers from its children (or parent). This pattern is powerful for problems like finding the maximum independent set, calculating tree diameters, computing subtree sums, and optimizing path selections in trees.

The key insight is that trees have a natural recursive structure: process children first, then combine their results at the parent. This post-order traversal pattern makes trees ideal for DP, as each subtree is an independent subproblem.

Tree DP appears frequently in interviews at top companies because it combines tree traversal with DP thinking. Common problems include House Robber III, Binary Tree Cameras, and tree path problems.

## Time and Space Complexity

| Problem Type | Time | Space | Notes |
|--------------|------|-------|-------|
| Basic subtree DP | O(n) | O(h) | h = tree height |
| DP with k states per node | O(n × k) | O(h × k) | k states stored |
| Re-rooting DP | O(n) | O(n) | Precompute + adjust |

**Analysis:**
- Each node is visited once: O(n)
- Recursion stack depth: O(h), worst case O(n) for skewed trees
- State storage: usually O(1) per node during traversal

## Key Concepts

### Post-order Pattern

Most tree DP follows post-order traversal:
```
1. Recursively solve for all children
2. Combine children's results to get current node's result
3. Return current node's result to parent
```

### Common State Definitions

- `dp[node]` = answer for subtree rooted at node
- `dp[node][0/1]` = answer for subtree with node included/excluded
- `(include_node, exclude_node)` = tuple returned from recursion

### Re-rooting Technique

When we need the answer treating each node as root:
1. Compute initial DP with arbitrary root (say node 0)
2. Use the initial result to derive answers for adjacent nodes
3. Propagate adjustments through the tree

## Implementation

### House Robber III (Include/Exclude Pattern)

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


def rob(root: TreeNode) -> int:
    """
    Maximum money from non-adjacent nodes in binary tree.

    For each node, track two values:
    - include: max if we rob this node
    - exclude: max if we don't rob this node

    Time: O(n)
    Space: O(h)
    """
    def dfs(node: TreeNode) -> tuple[int, int]:
        """Returns (max if rob this node, max if skip this node)."""
        if not node:
            return (0, 0)

        left_rob, left_skip = dfs(node.left)
        right_rob, right_skip = dfs(node.right)

        # If we rob this node, must skip children
        rob_this = node.val + left_skip + right_skip

        # If we skip this node, take best of each child
        skip_this = max(left_rob, left_skip) + max(right_rob, right_skip)

        return (rob_this, skip_this)

    return max(dfs(root))
```

### Binary Tree Maximum Path Sum

```python
def max_path_sum(root: TreeNode) -> int:
    """
    Find path with maximum sum. Path can start/end at any node.

    For each node, track:
    - max_single: max path ending at this node (going up to parent)
    - Update global max with path passing through this node

    Time: O(n)
    Space: O(h)
    """
    max_sum = [float('-inf')]

    def dfs(node: TreeNode) -> int:
        """Returns max path sum ending at this node (single branch up)."""
        if not node:
            return 0

        # Max path from left/right children (0 if negative)
        left = max(0, dfs(node.left))
        right = max(0, dfs(node.right))

        # Path through this node (potential global max)
        path_through = node.val + left + right
        max_sum[0] = max(max_sum[0], path_through)

        # Return max single branch (for parent to use)
        return node.val + max(left, right)

    dfs(root)
    return max_sum[0]
```

### Binary Tree Cameras

```python
def min_camera_cover(root: TreeNode) -> int:
    """
    Minimum cameras to monitor all nodes.
    Camera at node monitors parent, self, and children.

    States for each node:
    0: Node needs to be covered (has no camera, not watched)
    1: Node has a camera
    2: Node is covered (by child's camera, no camera here)

    Time: O(n)
    Space: O(h)
    """
    cameras = [0]

    def dfs(node: TreeNode) -> int:
        """
        Returns state of this node after processing subtree.
        0 = needs cover, 1 = has camera, 2 = covered
        """
        if not node:
            return 2  # Null nodes are "covered"

        left = dfs(node.left)
        right = dfs(node.right)

        # If any child needs cover, must place camera here
        if left == 0 or right == 0:
            cameras[0] += 1
            return 1

        # If any child has camera, this node is covered
        if left == 1 or right == 1:
            return 2

        # Both children are covered (state 2), this node needs cover
        return 0

    # Handle root separately
    if dfs(root) == 0:
        cameras[0] += 1

    return cameras[0]
```

### Tree Diameter

```python
def diameter_of_binary_tree(root: TreeNode) -> int:
    """
    Find longest path between any two nodes (number of edges).

    For each node, diameter passing through it = left_depth + right_depth.

    Time: O(n)
    Space: O(h)
    """
    diameter = [0]

    def depth(node: TreeNode) -> int:
        """Returns depth of deepest node in subtree."""
        if not node:
            return 0

        left_depth = depth(node.left)
        right_depth = depth(node.right)

        # Update diameter (path through this node)
        diameter[0] = max(diameter[0], left_depth + right_depth)

        return 1 + max(left_depth, right_depth)

    depth(root)
    return diameter[0]
```

### Sum of Distances in Tree (Re-rooting)

```python
def sum_of_distances_in_tree(n: int, edges: list[list[int]]) -> list[int]:
    """
    For each node, find sum of distances to all other nodes.

    Step 1: Root at 0, compute subtree sizes and distance sum
    Step 2: Re-root to compute answer for all nodes

    Time: O(n)
    Space: O(n)
    """
    from collections import defaultdict

    # Build adjacency list
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    count = [1] * n  # Subtree sizes
    result = [0] * n

    def post_order(node: int, parent: int):
        """Compute subtree sizes and initial distance sum rooted at 0."""
        for child in graph[node]:
            if child == parent:
                continue
            post_order(child, node)
            count[node] += count[child]
            result[node] += result[child] + count[child]

    def pre_order(node: int, parent: int):
        """Re-root to compute answer for each node."""
        for child in graph[node]:
            if child == parent:
                continue
            # When moving root from node to child:
            # - nodes in child's subtree get 1 closer (count[child] nodes)
            # - nodes outside get 1 farther (n - count[child] nodes)
            result[child] = result[node] - count[child] + (n - count[child])
            pre_order(child, node)

    post_order(0, -1)
    pre_order(0, -1)

    return result
```

### Longest Path in Tree (with Values)

```python
def longest_path(parent: list[int], s: str) -> int:
    """
    Find longest path where no two adjacent nodes have same character.

    Time: O(n)
    Space: O(n)
    """
    from collections import defaultdict

    n = len(parent)
    children = defaultdict(list)
    for i in range(1, n):
        children[parent[i]].append(i)

    longest = [0]

    def dfs(node: int) -> int:
        """Returns longest valid path starting from this node going down."""
        max1 = max2 = 0  # Two longest paths from children

        for child in children[node]:
            child_len = dfs(child)

            if s[child] != s[node]:
                # Can extend path through this child
                if child_len > max1:
                    max2 = max1
                    max1 = child_len
                elif child_len > max2:
                    max2 = child_len

        # Path through this node: max1 + max2 + 1
        longest[0] = max(longest[0], max1 + max2 + 1)

        return max1 + 1

    dfs(0)
    return longest[0]
```

### Count Valid Paths in Tree

```python
def count_paths(n: int, edges: list[list[int]]) -> int:
    """
    Count paths where exactly one node has a prime label.

    For each prime node, count paths passing through it.

    Time: O(n)
    Space: O(n)
    """
    from collections import defaultdict

    def is_prime(num):
        if num < 2:
            return False
        for i in range(2, int(num**0.5) + 1):
            if num % i == 0:
                return False
        return True

    primes = [is_prime(i) for i in range(n + 1)]

    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    result = 0

    def dfs(node: int, parent: int) -> int:
        """
        Returns count of paths from node going down with NO primes.
        Updates result with paths having exactly one prime.
        """
        nonlocal result

        # Paths from each subtree with no primes
        subtree_counts = []

        for child in graph[node]:
            if child == parent:
                continue

            child_count = dfs(child, node)

            if primes[node]:
                # This node is prime; child paths have 0 primes
                # Paths ending here have exactly 1 prime
                result += child_count
            subtree_counts.append(child_count)

        if primes[node]:
            # Combine paths from different subtrees
            total_before = 0
            for count in subtree_counts:
                result += total_before * count
                total_before += count
            result += 1  # Path of just this node
            return 0  # Can't extend past prime
        else:
            return sum(subtree_counts) + 1

    dfs(1, -1)
    return result
```

## Common Patterns

### Pattern 1: Include/Exclude State

**When to use:** Decision at each node affects what children can do

**Approach:**
1. Return tuple (answer if include, answer if exclude)
2. Parent combines based on its decision

**Example problems:** House Robber III, Max Independent Set

### Pattern 2: Path Through Node

**When to use:** Find optimal path in tree

**Approach:**
1. For each node, compute best path through it
2. Track global maximum
3. Return best single-direction path for parent

**Example problems:** Binary Tree Max Path Sum, Tree Diameter

### Pattern 3: Re-rooting

**When to use:** Need answer for each node as root

**Approach:**
1. Initial DFS from arbitrary root
2. Second DFS to adjust answer when changing root
3. Use relationship: new_answer = old_answer + delta

**Example problems:** Sum of Distances, Tree DP with All Roots

## Interview Tips

### Questions to Ask the Interviewer
- Is the tree binary or n-ary?
- Is the tree rooted or can I choose the root?
- What's returned at leaves (base case)?
- Can path go through root or must start from it?

### Common Mistakes to Avoid
- **Forgetting null checks:** Always handle None/null nodes
- **Wrong state transitions:** Carefully define what each state means
- **Path vs subtree confusion:** Path can go through node; subtree is rooted at node
- **Not considering single-node paths:** Include the node itself

### Optimization Opportunities
- Iterative post-order if stack depth is a concern
- Memoization usually not needed (tree structure is DAG)
- Re-rooting avoids O(n²) when naive approach recomputes

### What Interviewers Look For
- Clean recursive structure
- Correct state definition
- Handling of edge cases (empty tree, single node)
- Understanding of post-order pattern

## Corner Cases

- **Empty tree (null root):** Return 0 or handle specially
- **Single node:** Often base case
- **Linear tree (linked list):** Tests stack depth
- **Complete binary tree:** Tests general case
- **Negative values:** May affect max/min logic

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| House Robber III | Medium | [LeetCode 337](https://leetcode.com/problems/house-robber-iii) | Include/Exclude |
| Binary Tree Maximum Path Sum | Hard | [LeetCode 124](https://leetcode.com/problems/binary-tree-maximum-path-sum) | Path DP |
| Binary Tree Cameras | Hard | [LeetCode 968](https://leetcode.com/problems/binary-tree-cameras) | 3-state DP |
| Sum of Distances in Tree | Hard | [LeetCode 834](https://leetcode.com/problems/sum-of-distances-in-tree) | Re-rooting |
| Longest Path With Different Adjacent Characters | Hard | [LeetCode 2246](https://leetcode.com/problems/longest-path-with-different-adjacent-characters) | Constrained path |

### Recommended Practice Order
1. House Robber III - basic include/exclude
2. Binary Tree Maximum Path Sum - path DP
3. Binary Tree Cameras - multi-state DP
4. Sum of Distances in Tree - re-rooting

## Related Topics

- [House Robber](./05-house-robber.md) - Linear version
- [DP Introduction](./01-dp-introduction.md) - DP fundamentals
- [Trees](../08-trees/README.md) - Tree traversal basics
