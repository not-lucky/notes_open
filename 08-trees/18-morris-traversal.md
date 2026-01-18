# Morris Traversal

## Overview

Morris traversal is an algorithm to traverse a binary tree with O(1) extra space (no stack or recursion). It temporarily modifies the tree by creating threaded links, then restores the original structure. Named after J.H. Morris who discovered it in 1979.

Standard tree traversals use O(h) space for recursion or an explicit stack. Morris traversal achieves the same result with constant space by using the tree's null pointers to create temporary links back to predecessor nodes.

In technical interviews, Morris traversal is considered an advanced technique. It's asked when space optimization is critical or to test deep understanding of tree algorithms. Understanding the threading concept is valuable even if full implementation isn't required.

## Time and Space Complexity

| Traversal | Time | Space |
|-----------|------|-------|
| Morris Inorder | O(n) | O(1) |
| Morris Preorder | O(n) | O(1) |
| Morris Postorder | O(n) | O(1) |

**Analysis:**
- Time is O(n) despite appearing to have nested loops
- Each edge is traversed at most twice (creating and removing thread)
- O(1) space - no recursion, no stack
- Tree is temporarily modified but restored

## Key Concepts

### Threading Concept

Morris traversal creates temporary "threads" using null right pointers of predecessors:

```
Before:                 After threading:
      4                       4 ←─┐
     / \                     / \  │
    2   6                   2   6 │
   / \                     / \    │
  1   3                   1   3 ──┘

Node 3's right points to 4 (its inorder successor)
```

### Inorder Predecessor

For Morris inorder, we find the **inorder predecessor** of each node:
- Go left once, then go right until null
- The predecessor's right child will point back to current

### The Algorithm Steps (Inorder)

1. If left child is null: process current, go right
2. If left child exists:
   - Find inorder predecessor
   - If predecessor's right is null: create thread, go left
   - If predecessor's right is current: remove thread, process, go right

### Visualizing Morris Inorder

```
Start at 4:
- Has left child 2
- Predecessor of 4 is 3 (rightmost in left subtree)
- 3's right is null → create thread 3→4
- Move to 2

At 2:
- Has left child 1
- Predecessor of 2 is 1
- 1's right is null → create thread 1→2
- Move to 1

At 1:
- No left child
- Process 1
- Move right (thread takes us to 2)

At 2:
- Predecessor 1's right points to 2 → thread exists
- Remove thread, process 2
- Move right to 3

At 3:
- No left child
- Process 3
- Move right (thread takes us to 4)

At 4:
- Predecessor 3's right points to 4 → thread exists
- Remove thread, process 4
- Move right to 6

Output: 1, 2, 3, 4, 6
```

## Implementation

```python
from typing import Optional, List


class TreeNode:
    def __init__(self, val: int = 0, left: 'TreeNode' = None, right: 'TreeNode' = None):
        self.val = val
        self.left = left
        self.right = right


def morris_inorder(root: Optional[TreeNode]) -> List[int]:
    """
    Morris inorder traversal - O(1) space.

    Uses temporary threading to avoid recursion/stack.

    Args:
        root: Root of binary tree

    Returns:
        List of values in inorder sequence

    Time: O(n) - each node visited at most twice
    Space: O(1) - only constant extra variables
    """
    result = []
    current = root

    while current:
        if not current.left:
            # No left subtree: process current, go right
            result.append(current.val)
            current = current.right
        else:
            # Find inorder predecessor
            predecessor = current.left
            while predecessor.right and predecessor.right != current:
                predecessor = predecessor.right

            if not predecessor.right:
                # Create thread: predecessor -> current
                predecessor.right = current
                current = current.left
            else:
                # Thread exists: remove it, process current
                predecessor.right = None
                result.append(current.val)
                current = current.right

    return result


def morris_preorder(root: Optional[TreeNode]) -> List[int]:
    """
    Morris preorder traversal - O(1) space.

    Difference from inorder: process current when creating thread.

    Time: O(n)
    Space: O(1)
    """
    result = []
    current = root

    while current:
        if not current.left:
            # Process current, go right
            result.append(current.val)
            current = current.right
        else:
            # Find predecessor
            predecessor = current.left
            while predecessor.right and predecessor.right != current:
                predecessor = predecessor.right

            if not predecessor.right:
                # Process BEFORE going left (preorder difference)
                result.append(current.val)
                predecessor.right = current
                current = current.left
            else:
                # Remove thread, go right
                predecessor.right = None
                current = current.right

    return result


def morris_postorder(root: Optional[TreeNode]) -> List[int]:
    """
    Morris postorder traversal - O(1) space.

    More complex: uses reverse of modified preorder concept.

    Time: O(n)
    Space: O(1) excluding output
    """
    result = []

    def reverse_add(from_node: TreeNode, to_node: TreeNode) -> None:
        """Add nodes from from_node to to_node in reverse."""
        if from_node == to_node:
            result.append(from_node.val)
            return

        # Reverse the right links temporarily
        prev = None
        current = from_node
        while current != to_node:
            next_node = current.right
            current.right = prev
            prev = current
            current = next_node
        current.right = prev

        # Traverse reversed and add
        node = to_node
        while node != from_node:
            result.append(node.val)
            node = node.right
        result.append(from_node.val)

        # Restore original links
        prev = None
        current = to_node
        while current != from_node:
            next_node = current.right
            current.right = prev
            prev = current
            current = next_node
        current.right = prev

    # Create a dummy node
    dummy = TreeNode(0)
    dummy.left = root
    current = dummy

    while current:
        if not current.left:
            current = current.right
        else:
            predecessor = current.left
            while predecessor.right and predecessor.right != current:
                predecessor = predecessor.right

            if not predecessor.right:
                predecessor.right = current
                current = current.left
            else:
                reverse_add(current.left, predecessor)
                predecessor.right = None
                current = current.right

    return result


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

    print(f"Morris Inorder:  {morris_inorder(root)}")   # [1, 2, 3, 4, 6]
    print(f"Morris Preorder: {morris_preorder(root)}")  # [4, 2, 1, 3, 6]
```

### BST Kth Smallest with Morris

```python
def kth_smallest_morris(root: Optional[TreeNode], k: int) -> int:
    """
    Find kth smallest in BST using Morris traversal.

    O(H + k) time where H is height to reach leftmost,
    O(1) space.
    """
    current = root
    count = 0

    while current:
        if not current.left:
            count += 1
            if count == k:
                return current.val
            current = current.right
        else:
            predecessor = current.left
            while predecessor.right and predecessor.right != current:
                predecessor = predecessor.right

            if not predecessor.right:
                predecessor.right = current
                current = current.left
            else:
                predecessor.right = None
                count += 1
                if count == k:
                    return current.val
                current = current.right

    return -1  # k is larger than tree size
```

### Recover BST with Morris

```python
def recover_tree_morris(root: Optional[TreeNode]) -> None:
    """
    Recover BST with two swapped nodes using O(1) space.

    Find two nodes where inorder is violated, then swap.
    """
    first = second = prev = None
    current = root

    while current:
        if not current.left:
            # Process current
            if prev and prev.val > current.val:
                if not first:
                    first = prev
                second = current
            prev = current
            current = current.right
        else:
            predecessor = current.left
            while predecessor.right and predecessor.right != current:
                predecessor = predecessor.right

            if not predecessor.right:
                predecessor.right = current
                current = current.left
            else:
                predecessor.right = None
                # Process current
                if prev and prev.val > current.val:
                    if not first:
                        first = prev
                    second = current
                prev = current
                current = current.right

    # Swap values to recover
    if first and second:
        first.val, second.val = second.val, first.val
```

## Common Patterns

### Pattern 1: Inorder Operations
**When to use:** BST operations needing sorted order

**Approach:**
1. Use Morris inorder template
2. Process at appropriate point
3. Can exit early if needed

**Example problems:** Kth smallest, validate BST, recover BST

### Pattern 2: Space-Constrained Traversal
**When to use:** Strict O(1) space requirement

**Approach:**
1. Use Morris instead of recursive/iterative
2. Ensure tree is restored properly
3. Be careful with modifications

**Example problems:** Any traversal with space constraint

### Pattern 3: Flatten to Linked List
**When to use:** Convert tree to linked list in-place

**Approach:**
1. Modified Morris traversal
2. Rearrange links during traversal
3. O(1) extra space

**Example problems:** Flatten BST, convert to linked list

## Interview Tips

### Questions to Ask the Interviewer
- Is O(1) space specifically required?
- Can I modify the tree temporarily?
- Is it acceptable to use simpler O(h) approach?

### Common Mistakes to Avoid
- Infinite loop if thread not removed properly
- Forgetting to check predecessor.right != current
- Not restoring tree structure
- Processing at wrong point (inorder vs preorder)

### Key Trade-offs

| Aspect | Morris | Stack/Recursion |
|--------|--------|-----------------|
| Space | O(1) | O(h) |
| Code complexity | Higher | Lower |
| Tree modification | Yes (temporary) | No |
| Speed (practical) | Slightly slower | Slightly faster |

### When to Use Morris
- Strict space constraints
- Large trees where stack might overflow
- When demonstrating advanced knowledge

### When NOT to Use Morris
- Normal interviews (simpler approach preferred)
- Need to preserve tree structure strictly
- Code clarity is priority

## Corner Cases

- **Empty tree:** Current is null, returns empty
- **Single node:** No left, processes immediately
- **Left-skewed tree:** Many threads created
- **Right-skewed tree:** No threads needed (degenerates to simple loop)

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Binary Tree Inorder Traversal | Easy | [LeetCode 94](https://leetcode.com/problems/binary-tree-inorder-traversal) | Implement Morris |
| Recover BST | Medium | [LeetCode 99](https://leetcode.com/problems/recover-binary-search-tree) | O(1) space version |
| Kth Smallest Element in BST | Medium | [LeetCode 230](https://leetcode.com/problems/kth-smallest-element-in-a-bst) | O(1) space |
| Flatten BST to Sorted List | Medium | [LeetCode 897](https://leetcode.com/problems/increasing-order-search-tree) | In-place flattening |

### Recommended Practice Order
1. Understand and trace Morris inorder first
2. Implement basic inorder traversal
3. Apply to BST problems like kth smallest

## Related Topics

- [Tree Traversal: Inorder](./02-tree-traversal-inorder.md) - Standard inorder
- [Tree Traversal: Preorder](./03-tree-traversal-preorder.md) - Standard preorder
- [Binary Search Tree](./06-binary-search-tree.md) - BST applications
- [BST Validation](./07-bst-validation.md) - O(1) validation
