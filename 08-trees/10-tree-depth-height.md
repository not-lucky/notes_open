# Tree Depth and Height

## Overview

Tree depth and height are fundamental metrics for analyzing tree structure. **Depth** refers to the distance from the root to a node, while **height** refers to the longest path from a node to a leaf. These concepts are essential for understanding tree balance, complexity analysis, and solving many tree problems.

Understanding depth and height is crucial for problems involving tree balance, level-based processing, and complexity analysis of tree algorithms. Many interview problems require calculating or using these metrics.

In technical interviews, problems involving maximum depth, minimum depth, and diameter are extremely common. These problems test bottom-up recursive thinking and the ability to aggregate information from subtrees.

## Time and Space Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Max Depth | O(n) | O(h) |
| Min Depth | O(n) | O(h) |
| Diameter | O(n) | O(h) |
| Level of Node | O(n) | O(h) |

*n = number of nodes, h = height of tree*

**Analysis:**
- All operations visit nodes at most once: O(n)
- Space is recursion stack depth: O(h)
- Min depth can be optimized with BFS (stop at first leaf)

## Key Concepts

### Depth vs Height

```
        1        depth 0, height 3
       / \
      2   3      depth 1, heights 1, 2
     /   / \
    4   5   6    depth 2, heights 0, 0, 1
             \
              7  depth 3, height 0
```

- **Depth of node**: Number of edges from root to node
- **Height of node**: Number of edges from node to deepest leaf in subtree
- **Height of tree** = Height of root = Max depth of any node

### Maximum vs Minimum Depth

- **Maximum depth**: Longest path from root to any leaf
- **Minimum depth**: Shortest path from root to any leaf

```
        1        max depth = 3 (1→3→6→7)
       / \       min depth = 2 (1→2→4)
      2   3
     /   / \
    4   5   6
             \
              7
```

### Diameter

The **diameter** of a tree is the longest path between any two nodes. This path may or may not pass through the root.

```
Diameter = 5 (path: 4→2→1→3→6→7)

        1
       / \
      2   3
     /   / \
    4   5   6
             \
              7
```

## Implementation

```python
from typing import Optional
from collections import deque


class TreeNode:
    def __init__(self, val: int = 0, left: 'TreeNode' = None, right: 'TreeNode' = None):
        self.val = val
        self.left = left
        self.right = right


def max_depth(root: Optional[TreeNode]) -> int:
    """
    Calculate maximum depth of binary tree.

    Maximum depth is the number of nodes along the longest path
    from root to the farthest leaf node.

    Args:
        root: Root of binary tree

    Returns:
        Maximum depth (number of nodes, not edges)

    Time: O(n)
    Space: O(h)

    Example:
        >>> max_depth(root)  # depth 3: root → child → grandchild
        3
    """
    if not root:
        return 0

    left_depth = max_depth(root.left)
    right_depth = max_depth(root.right)

    return 1 + max(left_depth, right_depth)


def max_depth_iterative(root: Optional[TreeNode]) -> int:
    """
    Iterative max depth using level order traversal.

    Time: O(n)
    Space: O(w) where w is max width
    """
    if not root:
        return 0

    queue = deque([root])
    depth = 0

    while queue:
        depth += 1
        level_size = len(queue)

        for _ in range(level_size):
            node = queue.popleft()
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)

    return depth


def min_depth(root: Optional[TreeNode]) -> int:
    """
    Calculate minimum depth of binary tree.

    Minimum depth is the number of nodes along the shortest path
    from root to the nearest leaf node.

    Note: A leaf is a node with no children. A path must end at a leaf.

    Time: O(n) worst case
    Space: O(h)
    """
    if not root:
        return 0

    # If one child is missing, we must go to the other side
    if not root.left:
        return 1 + min_depth(root.right)
    if not root.right:
        return 1 + min_depth(root.left)

    return 1 + min(min_depth(root.left), min_depth(root.right))


def min_depth_bfs(root: Optional[TreeNode]) -> int:
    """
    BFS approach for minimum depth - often faster.

    BFS finds the first leaf, which is at minimum depth.

    Time: O(n) worst, but often O(first_leaf_level * width)
    Space: O(w)
    """
    if not root:
        return 0

    queue = deque([(root, 1)])

    while queue:
        node, depth = queue.popleft()

        # First leaf found is at minimum depth
        if not node.left and not node.right:
            return depth

        if node.left:
            queue.append((node.left, depth + 1))
        if node.right:
            queue.append((node.right, depth + 1))

    return 0


def diameter_of_binary_tree(root: Optional[TreeNode]) -> int:
    """
    Calculate diameter of binary tree (longest path between any two nodes).

    The path may or may not pass through the root.
    Diameter through a node = left_height + right_height.

    Returns:
        Number of edges in longest path

    Time: O(n)
    Space: O(h)
    """
    diameter = [0]  # Use list to allow modification in nested function

    def height(node: Optional[TreeNode]) -> int:
        if not node:
            return 0

        left_h = height(node.left)
        right_h = height(node.right)

        # Update diameter if path through this node is longer
        diameter[0] = max(diameter[0], left_h + right_h)

        return 1 + max(left_h, right_h)

    height(root)
    return diameter[0]


# Example usage
if __name__ == "__main__":
    #       1
    #      / \
    #     2   3
    #    / \
    #   4   5
    root = TreeNode(1)
    root.left = TreeNode(2)
    root.right = TreeNode(3)
    root.left.left = TreeNode(4)
    root.left.right = TreeNode(5)

    print(f"Max depth: {max_depth(root)}")  # 3
    print(f"Min depth: {min_depth(root)}")  # 2
    print(f"Diameter: {diameter_of_binary_tree(root)}")  # 3
```

### Depth of a Specific Node

```python
def find_depth(root: Optional[TreeNode], target: int) -> int:
    """
    Find depth of a specific node (0-indexed from root).

    Returns -1 if node not found.

    Time: O(n)
    Space: O(h)
    """
    def dfs(node: Optional[TreeNode], depth: int) -> int:
        if not node:
            return -1

        if node.val == target:
            return depth

        left_result = dfs(node.left, depth + 1)
        if left_result != -1:
            return left_result

        return dfs(node.right, depth + 1)

    return dfs(root, 0)


def nodes_at_depth(root: Optional[TreeNode], target_depth: int) -> list:
    """
    Find all nodes at a specific depth.

    Time: O(n)
    Space: O(w) for result, O(h) for recursion
    """
    result = []

    def dfs(node: Optional[TreeNode], depth: int) -> None:
        if not node:
            return

        if depth == target_depth:
            result.append(node.val)
            return

        dfs(node.left, depth + 1)
        dfs(node.right, depth + 1)

    dfs(root, 0)
    return result
```

### Height of Subtree

```python
def height_of_subtree(root: Optional[TreeNode], target: int) -> int:
    """
    Find height of subtree rooted at target node.

    Time: O(n)
    Space: O(h)
    """
    def find_node(node: Optional[TreeNode]) -> Optional[TreeNode]:
        if not node or node.val == target:
            return node
        left = find_node(node.left)
        return left if left else find_node(node.right)

    def height(node: Optional[TreeNode]) -> int:
        if not node:
            return -1  # Height of empty tree
        return 1 + max(height(node.left), height(node.right))

    target_node = find_node(root)
    return height(target_node) if target_node else -1
```

## Common Patterns

### Pattern 1: Bottom-Up Height Calculation
**When to use:** Most depth/height problems

**Approach:**
1. Recursively get heights of subtrees
2. Current height = 1 + max(left, right)
3. Return to parent

**Example problems:** Max depth, balanced tree check

### Pattern 2: Diameter Calculation
**When to use:** Find longest path in tree

**Approach:**
1. Track global maximum
2. At each node, check left_height + right_height
3. Return height for parent's calculation

**Example problems:** Diameter, longest path

### Pattern 3: BFS for Minimum Depth
**When to use:** Find shortest path to leaf

**Approach:**
1. Use level-order traversal
2. Return depth of first leaf found
3. Often faster than DFS

**Example problems:** Minimum depth, closest leaf

### Pattern 4: Depth Tracking
**When to use:** Need to know current depth during traversal

**Approach:**
1. Pass depth as parameter
2. Increment when going down
3. Use for comparison or collection

**Example problems:** Nodes at depth k, sum at level

## Interview Tips

### Questions to Ask the Interviewer
- Is depth measured in nodes or edges?
- Should I return 0 or -1 for empty tree?
- Is the tree guaranteed to be non-empty?

### Common Mistakes to Avoid
- Confusing depth (from root) with height (to leaf)
- Not handling single-child nodes in min depth
- Off-by-one: is depth 0-indexed or 1-indexed?
- Calculating diameter incorrectly (it's edges, not nodes)

### Optimization Opportunities
- BFS for minimum depth (stop at first leaf)
- Early termination when possible
- Combine multiple calculations in single traversal

### What Interviewers Look For
- Clear understanding of depth vs height
- Clean recursive solution
- Proper handling of edge cases
- Ability to explain complexity

## Corner Cases

- **Empty tree:** Return 0 (or -1 for height convention)
- **Single node:** Depth 1 (or 0), height 0
- **Skewed tree:** Height equals number of nodes - 1
- **Min depth with single child:** Must continue to other side

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Maximum Depth of Binary Tree | Easy | [LeetCode 104](https://leetcode.com/problems/maximum-depth-of-binary-tree) | Classic recursion |
| Minimum Depth of Binary Tree | Easy | [LeetCode 111](https://leetcode.com/problems/minimum-depth-of-binary-tree) | Handle single child |
| Diameter of Binary Tree | Easy | [LeetCode 543](https://leetcode.com/problems/diameter-of-binary-tree) | Global max tracking |
| Balanced Binary Tree | Easy | [LeetCode 110](https://leetcode.com/problems/balanced-binary-tree) | Height + balance check |
| Maximum Width of Binary Tree | Medium | [LeetCode 662](https://leetcode.com/problems/maximum-width-of-binary-tree) | Level width |

### Recommended Practice Order
1. Start with "Maximum Depth" for basic recursion
2. Move to "Minimum Depth" for edge case handling
3. Practice "Diameter" for global tracking pattern

## Related Topics

- [Tree Basics](./01-tree-basics.md) - Tree fundamentals
- [Tree Traversal: Postorder](./04-tree-traversal-postorder.md) - Bottom-up traversal
- [Level Order Traversal](./05-level-order-traversal.md) - BFS approach
- [Balanced Trees Intro](./13-balanced-trees-intro.md) - Uses height for balance
- [Path Problems](./11-path-problems.md) - Related path calculations
