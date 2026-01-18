# Tree Basics

## Overview

A tree is a hierarchical data structure consisting of nodes connected by edges. Unlike linear structures (arrays, linked lists), trees represent hierarchical relationships where each node can have multiple children but only one parent. The topmost node is called the root, and nodes with no children are called leaves.

Trees are fundamental to computer science and appear everywhere: file systems, HTML/DOM, organization charts, decision trees in ML, and database indexing. Understanding tree terminology and structure is essential before diving into tree algorithms.

In technical interviews, tree problems are extremely common, making up 20-30% of coding questions at top companies. Mastering tree basics is the foundation for tackling traversals, BST operations, and advanced tree algorithms.

## Time and Space Complexity

| Operation | Average | Worst | Space |
|-----------|---------|-------|-------|
| Access (by value) | O(n) | O(n) | O(1) |
| Search (BST) | O(log n) | O(n) | O(1) |
| Insert (BST) | O(log n) | O(n) | O(1) |
| Traversal | O(n) | O(n) | O(h)* |

*h = height of tree. Space is for recursion stack.

**Analysis:**
- General tree access requires visiting nodes until found: O(n)
- BST provides O(log n) average due to halving search space
- Worst case O(n) occurs when tree degenerates to linked list
- Traversal space depends on tree height (recursion depth)

## Key Concepts

### Terminology

```
        1        ← Root (level 0)
       / \
      2   3      ← Internal nodes (level 1)
     / \   \
    4   5   6    ← Leaves (level 2)
       /
      7          ← Leaf (level 3)
```

- **Node**: Element containing data and references to children
- **Root**: Topmost node with no parent
- **Parent/Child**: Node directly above/below in hierarchy
- **Leaf**: Node with no children
- **Internal Node**: Node with at least one child
- **Siblings**: Nodes sharing the same parent
- **Edge**: Connection between parent and child

### Height, Depth, and Level

- **Depth of node**: Number of edges from root to node (root has depth 0)
- **Height of node**: Number of edges on longest path from node to leaf
- **Height of tree**: Height of root = maximum depth of any leaf
- **Level**: Set of nodes at same depth (level = depth)

```python
# Height of tree above: 3
# Depth of node 7: 3
# Height of node 2: 2
```

### Binary Trees

A binary tree is a tree where each node has at most 2 children (left and right).

**Types of Binary Trees:**
- **Full**: Every node has 0 or 2 children
- **Complete**: All levels filled except possibly last, which fills left-to-right
- **Perfect**: All internal nodes have 2 children, all leaves at same level
- **Balanced**: Height is O(log n)
- **Degenerate/Skewed**: Each node has only one child (essentially a linked list)

```
Full:         Complete:      Perfect:       Degenerate:
    1            1              1              1
   / \          / \            / \              \
  2   3        2   3          2   3              2
 / \          / \   \        / \ / \              \
4   5        4   5   6      4  5 6  7              3
```

### N-ary Trees

Trees where nodes can have more than 2 children.

```python
class NaryNode:
    def __init__(self, val=0, children=None):
        self.val = val
        self.children = children if children else []
```

## Implementation

```python
from typing import Optional, List, Any


class TreeNode:
    """
    Binary tree node implementation.

    This is the standard definition used in most interview problems
    and matches LeetCode's TreeNode definition.
    """

    def __init__(self, val: int = 0, left: 'TreeNode' = None, right: 'TreeNode' = None):
        self.val = val
        self.left = left
        self.right = right

    def __repr__(self) -> str:
        return f"TreeNode({self.val})"


class NaryTreeNode:
    """N-ary tree node where each node can have multiple children."""

    def __init__(self, val: int = 0, children: List['NaryTreeNode'] = None):
        self.val = val
        self.children = children if children else []


def build_tree_from_list(values: List[Optional[int]]) -> Optional[TreeNode]:
    """
    Build a binary tree from level-order list representation.

    Args:
        values: Level-order values, None for missing nodes

    Returns:
        Root of the constructed tree

    Example:
        >>> build_tree_from_list([1, 2, 3, None, 4])
        #      1
        #     / \
        #    2   3
        #     \
        #      4
    """
    if not values or values[0] is None:
        return None

    root = TreeNode(values[0])
    queue = [root]
    i = 1

    while queue and i < len(values):
        node = queue.pop(0)

        # Left child
        if i < len(values) and values[i] is not None:
            node.left = TreeNode(values[i])
            queue.append(node.left)
        i += 1

        # Right child
        if i < len(values) and values[i] is not None:
            node.right = TreeNode(values[i])
            queue.append(node.right)
        i += 1

    return root


def count_nodes(root: Optional[TreeNode]) -> int:
    """Count total nodes in the tree. Time: O(n), Space: O(h)"""
    if not root:
        return 0
    return 1 + count_nodes(root.left) + count_nodes(root.right)


def count_leaves(root: Optional[TreeNode]) -> int:
    """Count leaf nodes in the tree."""
    if not root:
        return 0
    if not root.left and not root.right:
        return 1
    return count_leaves(root.left) + count_leaves(root.right)


# Example usage
if __name__ == "__main__":
    # Build tree:    1
    #               / \
    #              2   3
    #             / \
    #            4   5
    root = TreeNode(1)
    root.left = TreeNode(2)
    root.right = TreeNode(3)
    root.left.left = TreeNode(4)
    root.left.right = TreeNode(5)

    print(f"Total nodes: {count_nodes(root)}")  # 5
    print(f"Leaf nodes: {count_leaves(root)}")  # 3
```

### Tree Properties

```python
def get_height(root: Optional[TreeNode]) -> int:
    """
    Calculate tree height (max depth from root to leaf).

    Time: O(n) - visit every node
    Space: O(h) - recursion stack
    """
    if not root:
        return -1  # Convention: empty tree has height -1
    return 1 + max(get_height(root.left), get_height(root.right))


def is_balanced(root: Optional[TreeNode]) -> bool:
    """
    Check if tree is height-balanced.
    A balanced tree has left and right subtree heights differing by at most 1.
    """
    def check(node: Optional[TreeNode]) -> int:
        if not node:
            return 0

        left_height = check(node.left)
        if left_height == -1:
            return -1

        right_height = check(node.right)
        if right_height == -1:
            return -1

        if abs(left_height - right_height) > 1:
            return -1

        return 1 + max(left_height, right_height)

    return check(root) != -1
```

## Common Patterns

### Pattern 1: Recursive Structure
**When to use:** Most tree problems leverage the recursive nature of trees

**Approach:**
1. Define base case (null node or leaf)
2. Recursively process left and right subtrees
3. Combine results

**Example problems:** Count nodes, max depth, sum of nodes

### Pattern 2: Top-Down (Preorder) with State
**When to use:** When you need to pass information from parent to children

**Approach:**
1. Process current node with received state
2. Pass updated state to children
3. Often uses additional parameters

**Example problems:** Path sum, root-to-leaf paths, max path

### Pattern 3: Bottom-Up (Postorder) Aggregation
**When to use:** When answer depends on children's results

**Approach:**
1. Recursively get results from children
2. Compute current node's result from children's results
3. Return result to parent

**Example problems:** Height, diameter, subtree sum

## Interview Tips

### Questions to Ask the Interviewer
- Is it a binary tree or N-ary tree?
- Can the tree be empty (null root)?
- Are node values unique?
- What are the value constraints (can they be negative)?

### Common Mistakes to Avoid
- Forgetting to handle null/empty tree
- Off-by-one errors in height calculation (clarify if height is edges or nodes)
- Not considering single-node trees
- Mutating tree when not allowed

### Optimization Opportunities
- Use iterative instead of recursive to avoid stack overflow
- Early termination when answer is found
- Caching/memoization for overlapping subproblems

### What Interviewers Look For
- Clear recursive thinking
- Proper base case handling
- Understanding of tree terminology
- Ability to trace through examples

## Corner Cases

- **Empty tree:** Return appropriate default (0, None, empty list)
- **Single node:** Root is also a leaf
- **Skewed tree:** All nodes on one side (degenerates to linked list)
- **Very deep tree:** May cause stack overflow with recursion
- **Negative values:** Handle if doing sum/comparison operations

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Maximum Depth of Binary Tree | Easy | [LeetCode 104](https://leetcode.com/problems/maximum-depth-of-binary-tree) | Basic recursion |
| Count Complete Tree Nodes | Medium | [LeetCode 222](https://leetcode.com/problems/count-complete-tree-nodes) | O(log²n) solution |
| Invert Binary Tree | Easy | [LeetCode 226](https://leetcode.com/problems/invert-binary-tree) | Swap children recursively |
| Same Tree | Easy | [LeetCode 100](https://leetcode.com/problems/same-tree) | Compare structure and values |
| Balanced Binary Tree | Easy | [LeetCode 110](https://leetcode.com/problems/balanced-binary-tree) | Check height balance |

### Recommended Practice Order
1. Start with "Maximum Depth" to understand basic recursion
2. Move to "Invert Binary Tree" for simple tree modification
3. Practice "Same Tree" for comparison logic

## Related Topics

- [Tree Traversal: Inorder](./02-tree-traversal-inorder.md) - First traversal technique
- [Binary Search Tree](./06-binary-search-tree.md) - Trees with ordering property
- [Tree Depth and Height](./10-tree-depth-height.md) - Detailed depth/height problems
- [Recursion Basics](../01-fundamentals/04-recursion-basics.md) - Foundation for tree algorithms
