# Trees

Welcome to the Trees section! Trees are hierarchical data structures that form the foundation for many advanced algorithms and data structures. They are essential for solving problems involving hierarchical relationships, efficient searching, and recursive patterns.

## What You'll Learn

- **Tree fundamentals** - Terminology, binary trees, N-ary trees
- **Tree traversals** - Inorder, preorder, postorder, level-order (both recursive and iterative)
- **Binary Search Trees** - BST property, search, insert, delete, validation
- **Tree construction** - Building trees from traversals
- **Path and depth problems** - LCA, max depth, diameter, path sums
- **Balanced trees** - AVL trees, Red-Black trees
- **Advanced techniques** - Morris traversal, serialization, tree views

## Prerequisites

- [Fundamentals](../01-fundamentals/README.md) - Recursion is essential for tree algorithms
- [Linked Lists](../05-linked-lists/README.md) - Trees use similar node-based structures
- [Stacks](../06-stacks/README.md) - For iterative traversals
- [Queues](../07-queues/README.md) - For level-order traversal (BFS)

## Topics

| # | Topic | Description | Key Concepts |
|---|-------|-------------|--------------|
| 01 | [Tree Basics](./01-tree-basics.md) | Terminology, binary trees, N-ary trees | Nodes, edges, root, leaves, height, depth |
| 02 | [Tree Traversal: Inorder](./02-tree-traversal-inorder.md) | Inorder traversal (recursive + iterative) | Left-Root-Right, BST sorted order |
| 03 | [Tree Traversal: Preorder](./03-tree-traversal-preorder.md) | Preorder traversal | Root-Left-Right, tree copying |
| 04 | [Tree Traversal: Postorder](./04-tree-traversal-postorder.md) | Postorder traversal | Left-Right-Root, deletion, expression trees |
| 05 | [Level Order Traversal](./05-level-order-traversal.md) | BFS on trees | Queue-based, level-by-level processing |
| 06 | [Binary Search Tree](./06-binary-search-tree.md) | BST property, search, insert, delete | Ordering property, in-place modifications |
| 07 | [BST Validation](./07-bst-validation.md) | Validate BST, inorder approach | Range checking, inorder property |
| 08 | [Tree Construction](./08-tree-construction.md) | Build tree from traversals | Preorder+inorder, postorder+inorder |
| 09 | [Lowest Common Ancestor](./09-lowest-common-ancestor.md) | LCA in binary tree and BST | Recursive approach, BST optimization |
| 10 | [Tree Depth and Height](./10-tree-depth-height.md) | Max depth, min depth, diameter | DFS depth calculation, tree metrics |
| 11 | [Path Problems](./11-path-problems.md) | Root-to-leaf paths, path sum | Backtracking, path tracking |
| 12 | [Subtree Problems](./12-subtree-problems.md) | Same tree, subtree of another | Recursive comparison, serialization |
| 13 | [Balanced Trees Intro](./13-balanced-trees-intro.md) | Balance factor, why balancing matters | Height-balanced, worst-case prevention |
| 14 | [AVL Tree](./14-avl-tree.md) | Rotations, self-balancing | LL, RR, LR, RL rotations |
| 15 | [Red-Black Tree](./15-red-black-tree.md) | Properties, rotations (conceptual) | Color properties, rebalancing |
| 16 | [Tree Serialization](./16-tree-serialization.md) | Serialize and deserialize | String encoding, null markers |
| 17 | [Tree Views](./17-tree-views.md) | Left, right, top, bottom views | Level tracking, horizontal distance |
| 18 | [Morris Traversal](./18-morris-traversal.md) | O(1) space traversal | Threaded binary tree, predecessor links |
| 19 | [Tree Construction Problems](./19-tree-construction-problems.md) | Maximum binary tree, etc. | Divide and conquer, stack optimization |
| 20 | [Binary Tree to Linked List](./20-binary-tree-to-linked-list.md) | Flatten tree | Preorder flattening, in-place modification |

## Learning Path

```
┌─────────────────────────┐
│      Tree Basics        │  ← Start here: terminology and structure
└───────────┬─────────────┘
            ↓
┌─────────────────────────────────────────────┐
│           Tree Traversals                    │
│  Inorder → Preorder → Postorder → Level     │
└───────────────────────┬─────────────────────┘
                        ↓
      ┌─────────────────┼─────────────────┐
      ↓                 ↓                 ↓
┌───────────────┐ ┌───────────────┐ ┌───────────────┐
│      BST      │ │ Construction  │ │  Depth/Height │
│  + Validation │ │               │ │               │
└───────┬───────┘ └───────┬───────┘ └───────┬───────┘
        └─────────────────┼─────────────────┘
                          ↓
      ┌─────────────────────────────────┐
      │       Intermediate Topics        │
      │   LCA, Paths, Subtrees, Views   │
      └─────────────────┬───────────────┘
                        ↓
      ┌─────────────────────────────────┐
      │        Balanced Trees            │
      │     AVL → Red-Black              │
      └─────────────────┬───────────────┘
                        ↓
      ┌─────────────────────────────────┐
      │         Advanced Topics          │
      │  Morris, Serialization, Flatten │
      └─────────────────────────────────┘
```

## Why Trees Matter

Trees are crucial for interviews because:

1. **Ubiquitous** - Trees appear in 20-30% of coding interview questions
2. **Recursive Thinking** - Perfect for demonstrating recursion mastery
3. **Many Variations** - BST, balanced trees, N-ary trees, tries
4. **Real Applications** - File systems, DOM, databases (B-trees), compilers (AST)

## Quick Reference

### TreeNode Definition

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right
```

### Complexity Summary

| Operation (BST) | Average | Worst |
|-----------------|---------|-------|
| Search | O(log n) | O(n) |
| Insert | O(log n) | O(n) |
| Delete | O(log n) | O(n) |
| Traversal | O(n) | O(n) |

*Worst case is O(n) for unbalanced trees (degenerate to linked list)*

## Common Patterns

1. **"Process nodes in sorted order"** → Inorder traversal of BST
2. **"Level by level"** → BFS with queue
3. **"Top-down with state"** → Preorder with parameters
4. **"Bottom-up aggregation"** → Postorder (return values up)
5. **"Find ancestor"** → LCA techniques
6. **"Tree equality"** → Recursive comparison

## Next Steps

After completing this section, you're ready to move on to:
- [Heaps](../09-heaps/README.md) - Complete binary tree with heap property
- [Graphs](../10-graphs/README.md) - Trees are special cases of graphs
- [Tries](../18-tries/README.md) - Specialized tree for string operations
