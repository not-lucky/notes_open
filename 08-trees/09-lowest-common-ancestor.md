# Lowest Common Ancestor

## Overview

The Lowest Common Ancestor (LCA) of two nodes p and q in a tree is the deepest node that is an ancestor of both p and q. An ancestor of a node is any node on the path from the root to that node, including the node itself.

LCA problems are fundamental in tree algorithms and have applications in finding distances between nodes, understanding tree structure, and solving path-related problems. The approach differs significantly between general binary trees and Binary Search Trees.

In technical interviews, LCA is a classic problem that tests understanding of tree properties, recursive thinking, and optimization using tree-specific properties like BST ordering.

## Time and Space Complexity

| Tree Type | Time | Space |
|-----------|------|-------|
| Binary Tree (Recursive) | O(n) | O(h) |
| BST (Optimized) | O(h) | O(1) iterative, O(h) recursive |
| With Parent Pointers | O(h) | O(h) or O(1) |

*n = number of nodes, h = height of tree*

**Analysis:**
- General binary tree requires visiting all nodes in worst case
- BST can use ordering property to prune search
- With parent pointers, treat as intersection of linked lists

## Key Concepts

### What is LCA?

```
        3
       / \
      5   1
     / \ / \
    6  2 0  8
      / \
     7   4

LCA(5, 1) = 3  (root is ancestor of both)
LCA(5, 4) = 5  (5 is ancestor of 4, and ancestor of itself)
LCA(6, 4) = 5  (5 is deepest common ancestor)
LCA(7, 8) = 3  (must go up to root)
```

### General Binary Tree Approach

For a general binary tree:
1. If current node is p or q, return it
2. Recursively find LCA in left and right subtrees
3. If both subtrees return non-null, current is LCA
4. Otherwise, return the non-null result (or null)

### BST Optimization

For a BST:
1. If both p and q are smaller than current, go left
2. If both are larger, go right
3. Otherwise, current is the LCA (split point)

## Implementation

```python
from typing import Optional


class TreeNode:
    def __init__(self, val: int = 0, left: 'TreeNode' = None, right: 'TreeNode' = None):
        self.val = val
        self.left = left
        self.right = right


def lowest_common_ancestor(root: Optional[TreeNode],
                           p: TreeNode,
                           q: TreeNode) -> Optional[TreeNode]:
    """
    Find LCA in a general binary tree.

    The key insight: If we find p in one subtree and q in another,
    the current node is the LCA. If both are in one subtree,
    the LCA is in that subtree.

    Args:
        root: Root of binary tree
        p: First node
        q: Second node (guaranteed to exist in tree)

    Returns:
        LCA node

    Time: O(n)
    Space: O(h)
    """
    # Base case: null node or found p or q
    if not root or root == p or root == q:
        return root

    # Search in both subtrees
    left = lowest_common_ancestor(root.left, p, q)
    right = lowest_common_ancestor(root.right, p, q)

    # If both subtrees return non-null, current is LCA
    if left and right:
        return root

    # Otherwise, return the non-null one (or null if both null)
    return left if left else right


def lowest_common_ancestor_bst(root: Optional[TreeNode],
                               p: TreeNode,
                               q: TreeNode) -> Optional[TreeNode]:
    """
    Find LCA in a BST (optimized using BST property).

    Uses the BST ordering: if both values are less, go left;
    if both greater, go right; otherwise current is LCA.

    Time: O(h)
    Space: O(1)
    """
    # Ensure p.val <= q.val for simpler comparisons
    small, large = (p.val, q.val) if p.val < q.val else (q.val, p.val)

    current = root
    while current:
        if current.val > large:
            # Both values in left subtree
            current = current.left
        elif current.val < small:
            # Both values in right subtree
            current = current.right
        else:
            # Split point - current is LCA
            return current

    return None


def lowest_common_ancestor_bst_recursive(root: Optional[TreeNode],
                                          p: TreeNode,
                                          q: TreeNode) -> Optional[TreeNode]:
    """Recursive BST LCA (for comparison)."""
    if not root:
        return None

    if p.val < root.val and q.val < root.val:
        return lowest_common_ancestor_bst_recursive(root.left, p, q)
    elif p.val > root.val and q.val > root.val:
        return lowest_common_ancestor_bst_recursive(root.right, p, q)
    else:
        return root


# Example usage
if __name__ == "__main__":
    #       3
    #      / \
    #     5   1
    #    / \ / \
    #   6  2 0  8
    #     / \
    #    7   4
    root = TreeNode(3)
    root.left = TreeNode(5)
    root.right = TreeNode(1)
    root.left.left = TreeNode(6)
    root.left.right = TreeNode(2)
    root.right.left = TreeNode(0)
    root.right.right = TreeNode(8)
    root.left.right.left = TreeNode(7)
    root.left.right.right = TreeNode(4)

    p = root.left  # 5
    q = root.left.right.right  # 4
    lca = lowest_common_ancestor(root, p, q)
    print(f"LCA(5, 4) = {lca.val}")  # 5
```

### LCA with Parent Pointers

```python
class NodeWithParent:
    def __init__(self, val: int):
        self.val = val
        self.left = None
        self.right = None
        self.parent = None


def lca_with_parent(p: NodeWithParent, q: NodeWithParent) -> NodeWithParent:
    """
    Find LCA when nodes have parent pointers.
    Similar to finding intersection of two linked lists.

    Time: O(h)
    Space: O(h) for set approach, O(1) for two-pointer
    """
    # Approach 1: Use set to track ancestors of p
    ancestors = set()
    current = p
    while current:
        ancestors.add(current)
        current = current.parent

    # Find first common ancestor in q's path
    current = q
    while current:
        if current in ancestors:
            return current
        current = current.parent

    return None


def lca_with_parent_optimal(p: NodeWithParent, q: NodeWithParent) -> NodeWithParent:
    """
    O(1) space LCA with parent pointers using two-pointer technique.

    Similar to finding cycle start in linked list.
    """
    # Find depths
    def get_depth(node: NodeWithParent) -> int:
        depth = 0
        while node:
            depth += 1
            node = node.parent
        return depth

    depth_p, depth_q = get_depth(p), get_depth(q)

    # Make p the deeper node
    if depth_p < depth_q:
        p, q = q, p
        depth_p, depth_q = depth_q, depth_p

    # Move p up to same level
    for _ in range(depth_p - depth_q):
        p = p.parent

    # Move up together until meeting
    while p != q:
        p = p.parent
        q = q.parent

    return p
```

### LCA of Multiple Nodes

```python
def lca_of_nodes(root: Optional[TreeNode],
                 nodes: list) -> Optional[TreeNode]:
    """
    Find LCA of multiple nodes.

    Time: O(n)
    Space: O(h)
    """
    target_set = set(nodes)

    def helper(node: Optional[TreeNode]) -> Optional[TreeNode]:
        if not node or node in target_set:
            return node

        left = helper(node.left)
        right = helper(node.right)

        if left and right:
            return node
        return left if left else right

    return helper(root)
```

## Common Patterns

### Pattern 1: Binary Tree LCA
**When to use:** General binary tree with no special properties

**Approach:**
1. Recursively search both subtrees
2. If node is p or q, return it
3. If both subtrees return non-null, current is LCA

**Example problems:** LCA of binary tree, distance between nodes

### Pattern 2: BST LCA
**When to use:** Binary Search Tree

**Approach:**
1. Compare values with current node
2. Both smaller → go left
3. Both larger → go right
4. Split → found LCA

**Example problems:** LCA of BST, closest node in BST

### Pattern 3: LCA with Parent Pointers
**When to use:** Nodes have parent references

**Approach:**
1. Collect ancestors of one node
2. Traverse ancestors of other until intersection
3. Or use two-pointer technique

**Example problems:** LCA with parent, distance between nodes

### Pattern 4: LCA for Queries
**When to use:** Multiple LCA queries on same tree

**Approach:**
1. Precompute ancestors using Binary Lifting
2. Answer each query in O(log n)
3. Preprocessing O(n log n)

**Example problems:** LCA with queries, tree distance queries

## Interview Tips

### Questions to Ask the Interviewer
- Is it a BST or general binary tree?
- Are the nodes guaranteed to exist in the tree?
- Do nodes have parent pointers?

### Common Mistakes to Avoid
- Not handling case where one node is ancestor of other
- Not using BST property when available
- Forgetting that a node can be its own ancestor

### Optimization Opportunities
- Use BST property for O(h) instead of O(n)
- Iterative BST solution for O(1) space
- Binary Lifting for multiple queries

### What Interviewers Look For
- Recognition of different tree types
- Clean recursive solution
- Understanding of split point concept
- Proper edge case handling

## Corner Cases

- **One node is ancestor of other:** Return the ancestor
- **Same node (p == q):** Return that node
- **Root is answer:** When nodes are in different subtrees
- **Deepest possible LCA:** When searching for adjacent nodes

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| LCA of Binary Tree | Medium | [LeetCode 236](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree) | Classic recursive |
| LCA of BST | Medium | [LeetCode 235](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree) | Use BST property |
| LCA of Deepest Leaves | Medium | [LeetCode 1123](https://leetcode.com/problems/lowest-common-ancestor-of-deepest-leaves) | Combine depth + LCA |
| LCA of Binary Tree III | Medium | [LeetCode 1650](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree-iii) | With parent pointers |
| Distance Between Nodes | Medium | N/A | LCA + depths |

### Recommended Practice Order
1. Start with "LCA of Binary Tree" for general approach
2. Move to "LCA of BST" for optimization
3. Practice "LCA with parent pointers" for variation

## Related Topics

- [Tree Basics](./01-tree-basics.md) - Tree fundamentals
- [Binary Search Tree](./06-binary-search-tree.md) - BST properties
- [Path Problems](./11-path-problems.md) - Paths use LCA concepts
- [Tree Depth and Height](./10-tree-depth-height.md) - Depth calculations
