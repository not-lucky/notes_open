# Tree Traversal: Inorder

## Overview

Inorder traversal visits nodes in the order: **Left → Root → Right**. For a Binary Search Tree (BST), inorder traversal visits nodes in ascending sorted order, making it one of the most important traversal methods for BST-related problems.

This traversal gets its name because the root is visited "in" between the left and right subtrees. It's particularly useful when you need sorted data from a BST, want to validate BST properties, or need to process nodes in a specific order.

In technical interviews, inorder traversal appears in BST validation, finding kth smallest element, converting BST to sorted list, and many more problems. Both recursive and iterative implementations are commonly tested.

## Time and Space Complexity

| Approach | Time | Space |
|----------|------|-------|
| Recursive | O(n) | O(h) |
| Iterative (stack) | O(n) | O(h) |
| Morris Traversal | O(n) | O(1) |

*n = number of nodes, h = height of tree*

**Analysis:**
- Time is O(n) because we visit each node exactly once
- Recursive space is O(h) for call stack depth
- Iterative uses explicit stack, also O(h) space
- Morris traversal achieves O(1) space by temporarily modifying the tree

## Key Concepts

### The Inorder Pattern

```
       4
      / \
     2   6
    / \ / \
   1  3 5  7

Inorder: 1 → 2 → 3 → 4 → 5 → 6 → 7  (sorted!)
```

Visit order:
1. Recursively traverse left subtree
2. Visit (process) current node
3. Recursively traverse right subtree

### BST Sorted Property

For any BST, inorder traversal produces nodes in sorted order. This property is used to:
- Validate if a tree is a valid BST
- Find kth smallest/largest element
- Convert BST to sorted array/list

### Iterative Approach with Stack

The iterative version mimics the call stack using an explicit stack:
1. Push all left children onto stack
2. Pop and process node
3. Move to right child and repeat

## Implementation

```python
from typing import Optional, List


class TreeNode:
    def __init__(self, val: int = 0, left: 'TreeNode' = None, right: 'TreeNode' = None):
        self.val = val
        self.left = left
        self.right = right


def inorder_recursive(root: Optional[TreeNode]) -> List[int]:
    """
    Inorder traversal using recursion.

    Args:
        root: Root of the binary tree

    Returns:
        List of values in inorder sequence

    Time: O(n)
    Space: O(h) for recursion stack
    """
    result = []

    def traverse(node: Optional[TreeNode]) -> None:
        if not node:
            return

        traverse(node.left)      # Left
        result.append(node.val)  # Root
        traverse(node.right)     # Right

    traverse(root)
    return result


def inorder_iterative(root: Optional[TreeNode]) -> List[int]:
    """
    Inorder traversal using explicit stack (iterative).

    The stack simulates the recursive call stack.
    We go as left as possible, then process and go right.

    Args:
        root: Root of the binary tree

    Returns:
        List of values in inorder sequence

    Time: O(n)
    Space: O(h) for stack
    """
    result = []
    stack = []
    current = root

    while current or stack:
        # Go to the leftmost node
        while current:
            stack.append(current)
            current = current.left

        # Process the node
        current = stack.pop()
        result.append(current.val)

        # Move to right subtree
        current = current.right

    return result


def inorder_generator(root: Optional[TreeNode]):
    """
    Generator version for memory-efficient iteration.

    Useful when you don't need all values at once,
    or want to stop early (e.g., find kth element).

    Yields:
        Node values in inorder sequence
    """
    stack = []
    current = root

    while current or stack:
        while current:
            stack.append(current)
            current = current.left

        current = stack.pop()
        yield current.val

        current = current.right


# Example usage
if __name__ == "__main__":
    #       4
    #      / \
    #     2   6
    #    / \
    #   1   3
    root = TreeNode(4)
    root.left = TreeNode(2)
    root.right = TreeNode(6)
    root.left.left = TreeNode(1)
    root.left.right = TreeNode(3)

    print(inorder_recursive(root))   # [1, 2, 3, 4, 6]
    print(inorder_iterative(root))   # [1, 2, 3, 4, 6]
    print(list(inorder_generator(root)))  # [1, 2, 3, 4, 6]
```

### Kth Smallest Element in BST

```python
def kth_smallest(root: Optional[TreeNode], k: int) -> int:
    """
    Find kth smallest element in BST using inorder traversal.

    Time: O(H + k) where H is height
    Space: O(H) for stack
    """
    stack = []
    current = root
    count = 0

    while current or stack:
        while current:
            stack.append(current)
            current = current.left

        current = stack.pop()
        count += 1
        if count == k:
            return current.val

        current = current.right

    return -1  # k is larger than tree size
```

### Validate BST using Inorder

```python
def is_valid_bst_inorder(root: Optional[TreeNode]) -> bool:
    """
    Validate BST by checking if inorder traversal is strictly increasing.

    Time: O(n)
    Space: O(h)
    """
    stack = []
    current = root
    prev_val = float('-inf')

    while current or stack:
        while current:
            stack.append(current)
            current = current.left

        current = stack.pop()

        # Inorder should be strictly increasing for valid BST
        if current.val <= prev_val:
            return False
        prev_val = current.val

        current = current.right

    return True
```

## Common Patterns

### Pattern 1: BST to Sorted Array
**When to use:** Need sorted elements from BST

**Approach:**
1. Perform inorder traversal
2. Collect values in array
3. Result is automatically sorted

**Example problems:** Convert BST to sorted array, merge two BSTs

### Pattern 2: Kth Element Finding
**When to use:** Find kth smallest/largest in BST

**Approach:**
1. Use iterative inorder with counter
2. Stop when counter reaches k
3. For kth largest, use reverse inorder (Right → Root → Left)

**Example problems:** Kth smallest in BST, kth largest

### Pattern 3: BST Validation
**When to use:** Check if tree satisfies BST property

**Approach:**
1. Track previous value during inorder
2. Current must be greater than previous
3. If not, tree is invalid

**Example problems:** Validate BST, recover BST

### Pattern 4: Inorder Successor/Predecessor
**When to use:** Find next/previous element in sorted order

**Approach:**
1. If node has right child: go right, then all the way left
2. Otherwise: traverse from root, track potential successor

**Example problems:** Inorder successor in BST, BST iterator

## Interview Tips

### Questions to Ask the Interviewer
- Is this a BST or general binary tree?
- Should I use recursive or iterative approach?
- Are there memory constraints (might need Morris traversal)?

### Common Mistakes to Avoid
- Forgetting to handle empty tree
- Processing node before finishing left subtree
- Not tracking previous value correctly in validation
- Modifying the tree when not allowed

### Optimization Opportunities
- For kth element, stop early instead of full traversal
- Use generator for memory efficiency
- Consider Morris traversal for O(1) space

### What Interviewers Look For
- Understanding of Left-Root-Right order
- Ability to implement both recursive and iterative
- Recognition of BST sorted property
- Clean, bug-free code

## Corner Cases

- **Empty tree:** Return empty list or appropriate default
- **Single node:** Just return that node's value
- **Left-skewed tree:** Deep recursion, consider iterative
- **Right-skewed tree:** Stack grows on first node, then processes
- **Duplicate values:** Clarify handling (typically not in BST)

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Binary Tree Inorder Traversal | Easy | [LeetCode 94](https://leetcode.com/problems/binary-tree-inorder-traversal) | Implement both ways |
| Kth Smallest Element in BST | Medium | [LeetCode 230](https://leetcode.com/problems/kth-smallest-element-in-a-bst) | Early termination |
| Validate BST | Medium | [LeetCode 98](https://leetcode.com/problems/validate-binary-search-tree) | Track prev value |
| Binary Search Tree Iterator | Medium | [LeetCode 173](https://leetcode.com/problems/binary-search-tree-iterator) | Controlled traversal |
| Recover BST | Medium | [LeetCode 99](https://leetcode.com/problems/recover-binary-search-tree) | Find swapped nodes |

### Recommended Practice Order
1. Start with "Binary Tree Inorder Traversal" for basic implementation
2. Move to "Validate BST" to apply inorder property
3. Practice "Kth Smallest" for early termination

## Related Topics

- [Tree Basics](./01-tree-basics.md) - Tree fundamentals
- [Tree Traversal: Preorder](./03-tree-traversal-preorder.md) - Root-first traversal
- [Tree Traversal: Postorder](./04-tree-traversal-postorder.md) - Children-first traversal
- [Binary Search Tree](./06-binary-search-tree.md) - BST operations
- [Morris Traversal](./18-morris-traversal.md) - O(1) space inorder
