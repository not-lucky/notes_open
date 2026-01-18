# AVL Tree

## Overview

An AVL tree is a self-balancing Binary Search Tree where the heights of the two child subtrees of every node differ by at most one. Named after inventors Adelson-Velsky and Landis, AVL trees were the first self-balancing BST data structure invented (1962).

AVL trees maintain strict balance through rotations after insertions and deletions. This ensures O(log n) time complexity for search, insert, and delete operations, even in the worst case. The trade-off is additional overhead for maintaining balance.

In technical interviews, understanding AVL trees demonstrates knowledge of self-balancing data structures. While full implementation is rarely required, explaining the rotation concepts and when to use them is often tested.

## Time and Space Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Search | O(log n) | O(1) |
| Insert | O(log n) | O(1) |
| Delete | O(log n) | O(1) |
| Rotation | O(1) | O(1) |

**Analysis:**
- AVL trees are more strictly balanced than Red-Black trees
- Height is at most 1.44 × log₂(n + 2)
- More rotations than Red-Black on insert/delete
- Better for lookup-heavy workloads

## Key Concepts

### Balance Factor

Balance Factor (BF) = height(left subtree) - height(right subtree)

Valid BF for AVL: {-1, 0, 1}

```
      30(1)        BF = 1: left-heavy
      /  \
   20(0)  40(0)    BF = 0: balanced
   /
 10(0)             BF = 0: balanced
```

### The Four Rotation Cases

When a node becomes unbalanced (|BF| > 1), we apply rotations:

1. **Left-Left (LL)**: BF = +2 and left child BF ≥ 0 → Right rotation
2. **Right-Right (RR)**: BF = -2 and right child BF ≤ 0 → Left rotation
3. **Left-Right (LR)**: BF = +2 and left child BF < 0 → Left then Right rotation
4. **Right-Left (RL)**: BF = -2 and right child BF > 0 → Right then Left rotation

### Right Rotation (for LL case)

```
Before:         After:
    30              20
   /               /  \
  20       →     10    30
 /
10
```

### Left Rotation (for RR case)

```
Before:         After:
10                  20
  \                /  \
   20      →     10    30
     \
      30
```

### Left-Right Rotation (LR case)

```
Before:      After Left:     After Right:
    30           30              20
   /            /               /  \
  10    →     20        →     10    30
    \         /
     20      10
```

### Right-Left Rotation (RL case)

```
Before:      After Right:    After Left:
10              10               20
  \               \             /  \
   30      →       20    →    10    30
  /                  \
 20                   30
```

## Implementation

```python
from typing import Optional


class AVLNode:
    """AVL tree node with height tracking."""

    def __init__(self, val: int):
        self.val = val
        self.left: Optional[AVLNode] = None
        self.right: Optional[AVLNode] = None
        self.height: int = 1  # Height of subtree rooted at this node


class AVLTree:
    """
    AVL Tree implementation with self-balancing.

    Maintains balance factor in {-1, 0, 1} for all nodes.
    """

    def __init__(self):
        self.root: Optional[AVLNode] = None

    def height(self, node: Optional[AVLNode]) -> int:
        """Get height of node (0 for None)."""
        return node.height if node else 0

    def balance_factor(self, node: Optional[AVLNode]) -> int:
        """Calculate balance factor: left_height - right_height."""
        if not node:
            return 0
        return self.height(node.left) - self.height(node.right)

    def update_height(self, node: AVLNode) -> None:
        """Update node's height based on children."""
        node.height = 1 + max(self.height(node.left), self.height(node.right))

    def right_rotate(self, y: AVLNode) -> AVLNode:
        """
        Right rotation for LL case.

             y                x
            / \             /   \
           x   C    →      A     y
          / \                   / \
         A   B                 B   C

        Time: O(1)
        """
        x = y.left
        B = x.right

        # Perform rotation
        x.right = y
        y.left = B

        # Update heights (y first, then x)
        self.update_height(y)
        self.update_height(x)

        return x  # New root

    def left_rotate(self, x: AVLNode) -> AVLNode:
        """
        Left rotation for RR case.

           x                    y
          / \                 /   \
         A   y       →       x     C
            / \             / \
           B   C           A   B

        Time: O(1)
        """
        y = x.right
        B = y.left

        # Perform rotation
        y.left = x
        x.right = B

        # Update heights (x first, then y)
        self.update_height(x)
        self.update_height(y)

        return y  # New root

    def rebalance(self, node: AVLNode) -> AVLNode:
        """
        Rebalance node if necessary.

        Check balance factor and apply appropriate rotation(s).
        """
        self.update_height(node)
        bf = self.balance_factor(node)

        # Left-heavy
        if bf > 1:
            # Left-Right case: first left rotate left child
            if self.balance_factor(node.left) < 0:
                node.left = self.left_rotate(node.left)
            # Left-Left case (or after LR preparation): right rotate
            return self.right_rotate(node)

        # Right-heavy
        if bf < -1:
            # Right-Left case: first right rotate right child
            if self.balance_factor(node.right) > 0:
                node.right = self.right_rotate(node.right)
            # Right-Right case (or after RL preparation): left rotate
            return self.left_rotate(node)

        return node  # Already balanced

    def insert(self, val: int) -> None:
        """Insert value into AVL tree."""
        self.root = self._insert(self.root, val)

    def _insert(self, node: Optional[AVLNode], val: int) -> AVLNode:
        """
        Recursive insert with rebalancing.

        Time: O(log n)
        """
        # Standard BST insert
        if not node:
            return AVLNode(val)

        if val < node.val:
            node.left = self._insert(node.left, val)
        elif val > node.val:
            node.right = self._insert(node.right, val)
        else:
            return node  # Duplicate, no insert

        # Rebalance on the way up
        return self.rebalance(node)

    def delete(self, val: int) -> None:
        """Delete value from AVL tree."""
        self.root = self._delete(self.root, val)

    def _delete(self, node: Optional[AVLNode], val: int) -> Optional[AVLNode]:
        """
        Recursive delete with rebalancing.

        Time: O(log n)
        """
        if not node:
            return None

        # Find node to delete
        if val < node.val:
            node.left = self._delete(node.left, val)
        elif val > node.val:
            node.right = self._delete(node.right, val)
        else:
            # Node found - handle deletion cases
            if not node.left:
                return node.right
            if not node.right:
                return node.left

            # Two children: get inorder successor
            successor = node.right
            while successor.left:
                successor = successor.left

            node.val = successor.val
            node.right = self._delete(node.right, successor.val)

        # Rebalance on the way up
        return self.rebalance(node)

    def search(self, val: int) -> bool:
        """Search for value in tree."""
        current = self.root
        while current:
            if val == current.val:
                return True
            elif val < current.val:
                current = current.left
            else:
                current = current.right
        return False

    def inorder(self) -> list:
        """Get values in sorted order."""
        result = []

        def traverse(node: Optional[AVLNode]) -> None:
            if node:
                traverse(node.left)
                result.append(node.val)
                traverse(node.right)

        traverse(self.root)
        return result


# Example usage
if __name__ == "__main__":
    avl = AVLTree()

    # Insert values that would create imbalance
    for val in [10, 20, 30, 40, 50, 25]:
        avl.insert(val)
        print(f"After inserting {val}: {avl.inorder()}")

    # Tree is balanced despite sequential inserts
    print(f"Root: {avl.root.val}")  # Should be balanced root
    print(f"Search 25: {avl.search(25)}")  # True
    print(f"Search 100: {avl.search(100)}")  # False
```

### Visualization Helper

```python
def print_avl_tree(root: Optional[AVLNode], level: int = 0, prefix: str = "Root: ") -> None:
    """
    Print AVL tree structure with heights and balance factors.
    """
    if root:
        bf = (root.left.height if root.left else 0) - (root.right.height if root.right else 0)
        print(" " * (level * 4) + prefix + f"{root.val} (h={root.height}, bf={bf})")
        if root.left or root.right:
            if root.left:
                print_avl_tree(root.left, level + 1, "L--- ")
            else:
                print(" " * ((level + 1) * 4) + "L--- None")
            if root.right:
                print_avl_tree(root.right, level + 1, "R--- ")
            else:
                print(" " * ((level + 1) * 4) + "R--- None")
```

## Common Patterns

### Pattern 1: Identify Rotation Type
**When to use:** After insert/delete causes imbalance

**Approach:**
1. Calculate balance factor of unbalanced node
2. Check balance factor of heavy child
3. Apply single or double rotation

**Decision table:**
| Node BF | Child BF | Rotation |
|---------|----------|----------|
| +2 | ≥ 0 | Right (LL) |
| +2 | < 0 | Left-Right (LR) |
| -2 | ≤ 0 | Left (RR) |
| -2 | > 0 | Right-Left (RL) |

### Pattern 2: Bottom-Up Rebalancing
**When to use:** Standard AVL insert/delete

**Approach:**
1. Perform standard BST operation
2. Recursively rebalance on way up
3. Update heights after rotations

### Pattern 3: Height Caching
**When to use:** Optimizing balance checks

**Approach:**
1. Store height in each node
2. Update only affected nodes
3. O(1) balance factor calculation

## Interview Tips

### Questions to Ask the Interviewer
- Should I implement full AVL or just explain rotations?
- Is duplicate handling required?
- Should I use recursive or iterative approach?

### Common Mistakes to Avoid
- Updating height before rotation (wrong order)
- Forgetting to return new root after rotation
- Not handling all four rotation cases
- Incorrect balance factor calculation

### Optimization Opportunities
- Use iterative with parent pointers (less stack usage)
- Store balance factor instead of height
- Lazy deletion for some use cases

### What Interviewers Look For
- Understanding of balance factor concept
- Knowledge of four rotation cases
- Ability to trace through rotations
- Understanding of trade-offs vs Red-Black

## Corner Cases

- **Empty tree:** Insert creates root
- **Single node:** No balancing needed
- **Already balanced:** Just insert, no rotation
- **Delete causing rebalance:** May need multiple rotations
- **Sequential inserts:** Tests rotation logic

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Balanced Binary Tree | Easy | [LeetCode 110](https://leetcode.com/problems/balanced-binary-tree) | Check balance |
| Convert Sorted Array to BST | Easy | [LeetCode 108](https://leetcode.com/problems/convert-sorted-array-to-binary-search-tree) | Builds balanced |
| Balance a BST | Medium | [LeetCode 1382](https://leetcode.com/problems/balance-a-binary-search-tree) | Rebalance tree |
| Count of Smaller Numbers After Self | Hard | [LeetCode 315](https://leetcode.com/problems/count-of-smaller-numbers-after-self) | BST with count |

### Recommended Practice Order
1. Understand balance checking first
2. Trace through rotations on paper
3. Implement insert with single rotation
4. Add double rotation cases

## Related Topics

- [Binary Search Tree](./06-binary-search-tree.md) - Base structure
- [Balanced Trees Intro](./13-balanced-trees-intro.md) - Balance concepts
- [Red-Black Tree](./15-red-black-tree.md) - Alternative self-balancing
- [Tree Basics](./01-tree-basics.md) - Tree fundamentals
