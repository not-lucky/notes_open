# Balanced Trees Introduction

## Overview

A balanced tree is a tree where the heights of subtrees are kept relatively equal, ensuring operations like search, insert, and delete remain efficient at O(log n). Without balancing, trees can degenerate into linked lists with O(n) operations.

Understanding why balance matters is crucial for appreciating self-balancing tree structures like AVL trees and Red-Black trees. The concept of balance factor and height-balanced trees forms the foundation for these more advanced data structures.

In technical interviews, checking if a tree is balanced is a common problem. Additionally, understanding balanced trees is essential for system design discussions involving databases (B-trees) and in-memory data structures.

## Time and Space Complexity

| Tree Type | Search | Insert | Delete |
|-----------|--------|--------|--------|
| Balanced BST | O(log n) | O(log n) | O(log n) |
| Unbalanced BST (worst) | O(n) | O(n) | O(n) |
| Perfect Binary Tree | O(log n) | O(log n) | O(log n) |

**Analysis:**
- Balanced tree height h = O(log n)
- All operations depend on height
- Unbalanced (skewed) tree has h = O(n)

## Key Concepts

### What is Balance?

A tree is **height-balanced** if, for every node, the heights of left and right subtrees differ by at most 1.

```
Balanced:           Unbalanced:
       4                 1
      / \                 \
     2   6                 2
    / \ / \                 \
   1  3 5  7                 3
                              \
                               4

Height = 2           Height = 3
log₂(7) ≈ 2.8       log₂(4) = 2
```

### Balance Factor

The **balance factor** of a node is: height(left subtree) - height(right subtree)

For a balanced tree, every node's balance factor is in {-1, 0, 1}.

```
      10 (bf=0)
     /  \
    5    15 (bf=1)
   / \     \
  3   7     20
 (bf=0)(bf=0) (bf=0)

Balance factors shown in parentheses
```

### Why Balance Matters

Insert sequence: 1, 2, 3, 4, 5, 6, 7

**Without balancing:**
```
1
 \
  2
   \
    3
     \
      4  ... (linked list!)
```

**With balancing (AVL):**
```
       4
      / \
     2   6
    / \ / \
   1  3 5  7
```

### Types of Balanced Trees

1. **AVL Tree**: Strict balance (|bf| ≤ 1), more rotations
2. **Red-Black Tree**: Relaxed balance, fewer rotations
3. **B-Tree**: Multi-way balanced, used in databases
4. **2-3 Tree**: Special case of B-tree

## Implementation

```python
from typing import Optional, Tuple


class TreeNode:
    def __init__(self, val: int = 0, left: 'TreeNode' = None, right: 'TreeNode' = None):
        self.val = val
        self.left = left
        self.right = right


def is_balanced(root: Optional[TreeNode]) -> bool:
    """
    Check if binary tree is height-balanced.

    A tree is balanced if for every node, the heights of
    left and right subtrees differ by at most 1.

    Args:
        root: Root of binary tree

    Returns:
        True if tree is balanced

    Time: O(n)
    Space: O(h)
    """
    def check_height(node: Optional[TreeNode]) -> int:
        """
        Returns height if balanced, -1 if unbalanced.
        """
        if not node:
            return 0

        left_height = check_height(node.left)
        if left_height == -1:
            return -1  # Left subtree unbalanced

        right_height = check_height(node.right)
        if right_height == -1:
            return -1  # Right subtree unbalanced

        # Check balance at current node
        if abs(left_height - right_height) > 1:
            return -1

        return 1 + max(left_height, right_height)

    return check_height(root) != -1


def is_balanced_naive(root: Optional[TreeNode]) -> bool:
    """
    Naive O(n²) approach - for comparison.

    Calculates height at each node, leading to redundant work.
    """
    def height(node: Optional[TreeNode]) -> int:
        if not node:
            return 0
        return 1 + max(height(node.left), height(node.right))

    if not root:
        return True

    left_height = height(root.left)
    right_height = height(root.right)

    return (abs(left_height - right_height) <= 1 and
            is_balanced_naive(root.left) and
            is_balanced_naive(root.right))


def get_balance_factor(node: Optional[TreeNode]) -> int:
    """
    Calculate balance factor of a node.

    Balance factor = height(left) - height(right)
    """
    def height(node: Optional[TreeNode]) -> int:
        if not node:
            return 0
        return 1 + max(height(node.left), height(node.right))

    if not node:
        return 0
    return height(node.left) - height(node.right)


def get_all_balance_factors(root: Optional[TreeNode]) -> dict:
    """
    Get balance factors for all nodes.

    Useful for visualizing tree balance.
    """
    factors = {}

    def height_and_factor(node: Optional[TreeNode]) -> int:
        if not node:
            return 0

        left_h = height_and_factor(node.left)
        right_h = height_and_factor(node.right)

        factors[node.val] = left_h - right_h
        return 1 + max(left_h, right_h)

    height_and_factor(root)
    return factors


# Example usage
if __name__ == "__main__":
    # Balanced tree
    balanced = TreeNode(4)
    balanced.left = TreeNode(2, TreeNode(1), TreeNode(3))
    balanced.right = TreeNode(6, TreeNode(5), TreeNode(7))

    # Unbalanced tree
    unbalanced = TreeNode(1)
    unbalanced.right = TreeNode(2)
    unbalanced.right.right = TreeNode(3)
    unbalanced.right.right.right = TreeNode(4)

    print(f"Balanced tree is balanced: {is_balanced(balanced)}")  # True
    print(f"Unbalanced tree is balanced: {is_balanced(unbalanced)}")  # False
    print(f"Balance factors: {get_all_balance_factors(balanced)}")
```

### Converting to Balanced BST

```python
def sorted_array_to_balanced_bst(nums: list) -> Optional[TreeNode]:
    """
    Convert sorted array to height-balanced BST.

    Uses middle element as root for balance.

    Time: O(n)
    Space: O(log n) for recursion
    """
    def build(left: int, right: int) -> Optional[TreeNode]:
        if left > right:
            return None

        mid = (left + right) // 2
        node = TreeNode(nums[mid])
        node.left = build(left, mid - 1)
        node.right = build(mid + 1, right)
        return node

    return build(0, len(nums) - 1)


def bst_to_sorted_list(root: Optional[TreeNode]) -> list:
    """Helper: Convert BST to sorted list via inorder."""
    result = []

    def inorder(node: Optional[TreeNode]) -> None:
        if node:
            inorder(node.left)
            result.append(node.val)
            inorder(node.right)

    inorder(root)
    return result


def balance_bst(root: Optional[TreeNode]) -> Optional[TreeNode]:
    """
    Balance an unbalanced BST.

    Approach: Flatten to sorted array, rebuild balanced.

    Time: O(n)
    Space: O(n)
    """
    sorted_vals = bst_to_sorted_list(root)
    return sorted_array_to_balanced_bst(sorted_vals)
```

### Finding Minimum Nodes for Height

```python
def min_nodes_for_height(h: int) -> int:
    """
    Minimum nodes needed for height-balanced tree of height h.

    This follows the Fibonacci-like recurrence:
    N(h) = N(h-1) + N(h-2) + 1

    Time: O(h)
    Space: O(1)
    """
    if h <= 0:
        return 0
    if h == 1:
        return 1

    prev2, prev1 = 0, 1
    for _ in range(2, h + 1):
        current = prev1 + prev2 + 1
        prev2, prev1 = prev1, current

    return prev1


def max_height_for_nodes(n: int) -> int:
    """
    Maximum height of balanced tree with n nodes.

    This is approximately 1.44 * log2(n).
    """
    import math
    if n <= 0:
        return 0
    return int(1.44 * math.log2(n + 2))
```

## Common Patterns

### Pattern 1: Bottom-Up Balance Check
**When to use:** Check if tree is balanced

**Approach:**
1. Recursively get height from children
2. Check balance at current node
3. Return -1 to signal imbalance (early termination)

**Example problems:** Balanced binary tree

### Pattern 2: Rebuild Balanced
**When to use:** Create balanced tree from elements

**Approach:**
1. Get sorted elements (inorder for BST)
2. Pick middle as root
3. Recursively build left and right

**Example problems:** Sorted array to BST, balance BST

### Pattern 3: Balance Factor Tracking
**When to use:** Self-balancing tree operations

**Approach:**
1. Store height or balance factor in node
2. Update on insert/delete
3. Rebalance when factor exceeds threshold

**Example problems:** AVL operations, Red-Black operations

### Pattern 4: Height Comparison
**When to use:** Compare subtree properties

**Approach:**
1. Calculate heights during traversal
2. Compare left vs right at each node
3. Aggregate results

**Example problems:** Check balance, find imbalanced nodes

## Interview Tips

### Questions to Ask the Interviewer
- Is this a BST or general binary tree?
- Do I need to balance it or just check if balanced?
- What's the expected size (affects approach)?

### Common Mistakes to Avoid
- Using O(n²) naive approach instead of O(n)
- Confusing "balanced" definitions (height vs weight)
- Forgetting to handle empty tree
- Off-by-one in height calculations

### Optimization Opportunities
- Early termination on finding imbalance
- Store heights in nodes for O(1) lookup
- DSW algorithm for in-place O(n) balancing

### What Interviewers Look For
- Understanding of why balance matters
- O(n) solution for balance check
- Knowledge of self-balancing trees conceptually
- Clean recursive implementation

## Corner Cases

- **Empty tree:** Balanced (return true)
- **Single node:** Balanced
- **Two nodes:** Balanced (heights 0 and 1)
- **Perfectly balanced:** All leaves at same level
- **Nearly balanced:** One subtree one level deeper

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Balanced Binary Tree | Easy | [LeetCode 110](https://leetcode.com/problems/balanced-binary-tree) | Classic balance check |
| Convert Sorted Array to BST | Easy | [LeetCode 108](https://leetcode.com/problems/convert-sorted-array-to-binary-search-tree) | Build balanced |
| Balance a BST | Medium | [LeetCode 1382](https://leetcode.com/problems/balance-a-binary-search-tree) | Flatten + rebuild |
| Convert Sorted List to BST | Medium | [LeetCode 109](https://leetcode.com/problems/convert-sorted-list-to-binary-search-tree) | Linked list variant |
| Minimum Height Trees | Medium | [LeetCode 310](https://leetcode.com/problems/minimum-height-trees) | Graph-based |

### Recommended Practice Order
1. Start with "Balanced Binary Tree" for basic check
2. Move to "Sorted Array to BST" for construction
3. Practice "Balance a BST" for full workflow

## Related Topics

- [Tree Basics](./01-tree-basics.md) - Tree fundamentals
- [Binary Search Tree](./06-binary-search-tree.md) - BST operations
- [AVL Tree](./14-avl-tree.md) - Self-balancing with rotations
- [Red-Black Tree](./15-red-black-tree.md) - Another self-balancing tree
- [Tree Depth and Height](./10-tree-depth-height.md) - Height calculations
