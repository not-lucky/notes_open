# BST Validation

## Overview

Validating a Binary Search Tree (BST) means checking whether a binary tree satisfies the BST property: for every node, all values in its left subtree are strictly less than the node's value, and all values in its right subtree are strictly greater.

A common mistake is checking only immediate children. This approach fails because a node in the left subtree must be less than all its ancestors, not just its parent. Proper validation requires tracking valid ranges for each node.

In technical interviews, BST validation is a classic problem that tests understanding of the BST property and recursive thinking. It's also foundational for problems involving BST recovery and modification.

## Time and Space Complexity

| Approach | Time | Space |
|----------|------|-------|
| Range Checking (Recursive) | O(n) | O(h) |
| Inorder Traversal | O(n) | O(h) |
| Iterative with Stack | O(n) | O(h) |

*n = number of nodes, h = height of tree*

**Analysis:**
- All approaches visit each node once: O(n) time
- Space is O(h) for recursion stack or explicit stack
- Inorder approach can exit early on invalid

## Key Concepts

### Why Simple Parent Check Fails

```
        5
       / \
      1   7
         / \
        4   8   ← 4 is less than parent 7, but...
                  4 < 5 violates BST (should be > 5)

Simple check: 4 < 7 ✓ (wrong conclusion)
Correct check: 4 must be in range (5, 7), but 4 < 5 ✗
```

### Range-Based Validation

Each node has a valid range:
- Root: (-∞, +∞)
- Left child of node with value V and range (min, max): (min, V)
- Right child: (V, max)

```
        5 (-∞, +∞)
       / \
      1   7
   (-∞,5) (5,+∞)
```

### Inorder Property

For a valid BST, inorder traversal produces strictly increasing values:
```
Valid BST inorder: 1, 3, 4, 6, 7, 8, 10
Invalid BST would have: ..., 6, 4, 8, ...  ← 6 > 4 breaks it
```

## Implementation

```python
from typing import Optional
import math


class TreeNode:
    def __init__(self, val: int = 0, left: 'TreeNode' = None, right: 'TreeNode' = None):
        self.val = val
        self.left = left
        self.right = right


def is_valid_bst_range(root: Optional[TreeNode]) -> bool:
    """
    Validate BST using range checking (recommended approach).

    Each node must be within a valid range based on its ancestors.
    Left child gets upper bound from parent.
    Right child gets lower bound from parent.

    Args:
        root: Root of the binary tree

    Returns:
        True if valid BST, False otherwise

    Time: O(n)
    Space: O(h)
    """
    def validate(node: Optional[TreeNode], min_val: float, max_val: float) -> bool:
        if not node:
            return True

        # Check current node's value is within range
        if node.val <= min_val or node.val >= max_val:
            return False

        # Left subtree: all values must be less than current
        # Right subtree: all values must be greater than current
        return (validate(node.left, min_val, node.val) and
                validate(node.right, node.val, max_val))

    return validate(root, float('-inf'), float('inf'))


def is_valid_bst_inorder(root: Optional[TreeNode]) -> bool:
    """
    Validate BST using inorder traversal.

    Inorder traversal of valid BST is strictly increasing.
    We track the previous value and ensure current > previous.

    Time: O(n)
    Space: O(h)
    """
    prev = float('-inf')

    def inorder(node: Optional[TreeNode]) -> bool:
        nonlocal prev

        if not node:
            return True

        # Check left subtree
        if not inorder(node.left):
            return False

        # Check current node
        if node.val <= prev:
            return False
        prev = node.val

        # Check right subtree
        return inorder(node.right)

    return inorder(root)


def is_valid_bst_iterative(root: Optional[TreeNode]) -> bool:
    """
    Iterative inorder validation using explicit stack.

    Time: O(n)
    Space: O(h)
    """
    stack = []
    current = root
    prev = float('-inf')

    while current or stack:
        # Go to leftmost
        while current:
            stack.append(current)
            current = current.left

        current = stack.pop()

        # Check BST property
        if current.val <= prev:
            return False
        prev = current.val

        current = current.right

    return True


def is_valid_bst_with_parent(root: Optional[TreeNode]) -> bool:
    """
    Alternative: Track both lower and upper bounds explicitly.

    Uses a stack with (node, lower, upper) tuples.
    """
    if not root:
        return True

    stack = [(root, float('-inf'), float('inf'))]

    while stack:
        node, lower, upper = stack.pop()

        if node.val <= lower or node.val >= upper:
            return False

        if node.left:
            stack.append((node.left, lower, node.val))
        if node.right:
            stack.append((node.right, node.val, upper))

    return True


# Example usage
if __name__ == "__main__":
    # Valid BST
    #       5
    #      / \
    #     3   7
    #    / \
    #   1   4
    valid = TreeNode(5)
    valid.left = TreeNode(3)
    valid.right = TreeNode(7)
    valid.left.left = TreeNode(1)
    valid.left.right = TreeNode(4)

    # Invalid BST (4 should be > 5)
    #       5
    #      / \
    #     1   7
    #        / \
    #       4   8
    invalid = TreeNode(5)
    invalid.left = TreeNode(1)
    invalid.right = TreeNode(7)
    invalid.right.left = TreeNode(4)  # Invalid!
    invalid.right.right = TreeNode(8)

    print(is_valid_bst_range(valid))      # True
    print(is_valid_bst_range(invalid))    # False
    print(is_valid_bst_inorder(valid))    # True
    print(is_valid_bst_inorder(invalid))  # False
```

### Finding Invalid Nodes

```python
def find_invalid_nodes(root: Optional[TreeNode]) -> list:
    """
    Find nodes that violate BST property.
    Useful for debugging or recovering BST.

    Returns list of (node, expected_range) tuples.
    """
    invalid = []

    def validate(node: Optional[TreeNode], min_val: float, max_val: float) -> None:
        if not node:
            return

        if node.val <= min_val or node.val >= max_val:
            invalid.append((node.val, (min_val, max_val)))

        validate(node.left, min_val, node.val)
        validate(node.right, node.val, max_val)

    validate(root, float('-inf'), float('inf'))
    return invalid


def recover_bst(root: Optional[TreeNode]) -> None:
    """
    Recover BST where exactly two nodes are swapped.

    Uses inorder to find the two swapped nodes:
    - First swap: prev > current (first time)
    - Second swap: prev > current (second time, if exists)

    Time: O(n)
    Space: O(h)
    """
    first = second = prev = None

    def inorder(node: Optional[TreeNode]) -> None:
        nonlocal first, second, prev

        if not node:
            return

        inorder(node.left)

        if prev and prev.val > node.val:
            if not first:
                first = prev
            second = node

        prev = node
        inorder(node.right)

    inorder(root)

    # Swap values to fix
    if first and second:
        first.val, second.val = second.val, first.val
```

## Common Patterns

### Pattern 1: Range Validation
**When to use:** Standard BST validation

**Approach:**
1. Pass valid range to each node
2. Check node value is within range
3. Update range for children

**Example problems:** Validate BST, largest BST subtree

### Pattern 2: Inorder Verification
**When to use:** When BST property equals sorted order

**Approach:**
1. Perform inorder traversal
2. Track previous value
3. Ensure strictly increasing

**Example problems:** Validate BST, recover BST

### Pattern 3: Finding Violations
**When to use:** Need to identify or fix invalid nodes

**Approach:**
1. Track expected ranges
2. Record nodes outside range
3. Use for recovery

**Example problems:** Recover BST, find swapped nodes

### Pattern 4: Subtree Validation
**When to use:** Find largest valid BST subtree

**Approach:**
1. For each node, check if subtree is valid BST
2. If valid, count nodes
3. Track maximum

**Example problems:** Largest BST subtree, count BST nodes

## Interview Tips

### Questions to Ask the Interviewer
- Are all values unique, or can there be duplicates?
- What should I return - boolean or the invalid nodes?
- Are values bounded (int range vs arbitrary)?

### Common Mistakes to Avoid
- Only checking immediate children (missing ancestor constraints)
- Using <= instead of < for range check (depends on duplicates policy)
- Not handling integer overflow when using int bounds
- Forgetting empty tree is a valid BST

### Optimization Opportunities
- Early exit on first violation
- Use iterative to avoid stack overflow
- For recovery, Morris traversal gives O(1) space

### What Interviewers Look For
- Understanding that BST property is global, not local
- Clean recursive solution with range passing
- Ability to explain why simple check fails
- Handling of edge cases

## Corner Cases

- **Empty tree:** Valid BST (return True)
- **Single node:** Valid BST
- **All same values:** Depends on duplicate policy (usually invalid)
- **Integer limits:** Use float('-inf')/float('inf') or handle carefully
- **Two adjacent swapped nodes:** Appears once in inorder violations

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Validate BST | Medium | [LeetCode 98](https://leetcode.com/problems/validate-binary-search-tree) | Classic problem |
| Recover BST | Medium | [LeetCode 99](https://leetcode.com/problems/recover-binary-search-tree) | Find swapped nodes |
| Largest BST Subtree | Medium | [LeetCode 333](https://leetcode.com/problems/largest-bst-subtree) | Combine validation + counting |
| Trim a BST | Medium | [LeetCode 669](https://leetcode.com/problems/trim-a-binary-search-tree) | Remove out-of-range |
| Two Sum IV - BST | Easy | [LeetCode 653](https://leetcode.com/problems/two-sum-iv-input-is-a-bst) | Use BST property |

### Recommended Practice Order
1. Start with "Validate BST" for basic understanding
2. Move to "Recover BST" for finding violations
3. Practice "Largest BST Subtree" for subtree analysis

## Related Topics

- [Binary Search Tree](./06-binary-search-tree.md) - BST operations
- [Tree Traversal: Inorder](./02-tree-traversal-inorder.md) - Inorder gives sorted
- [Tree Basics](./01-tree-basics.md) - Tree fundamentals
- [Balanced Trees Intro](./13-balanced-trees-intro.md) - Balanced BST variants
