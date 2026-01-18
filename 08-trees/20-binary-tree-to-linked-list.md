# Binary Tree to Linked List

## Overview

Flattening a binary tree to a linked list means converting the tree into a linear structure using the existing tree nodes. The flattened structure follows preorder traversal, where each node's right pointer points to the next node and left pointer is set to null.

This problem is a classic interview question that tests understanding of tree traversal, in-place modification, and space optimization. There are multiple approaches with different trade-offs between simplicity and space efficiency.

In technical interviews, this problem appears frequently as it combines traversal knowledge with in-place transformation. The O(1) space solution using predecessor links is considered elegant and demonstrates deep understanding.

## Time and Space Complexity

| Approach | Time | Space |
|----------|------|-------|
| Recursive with list | O(n) | O(n) |
| Recursive (preorder) | O(n) | O(h) |
| Iterative (O(1) space) | O(n) | O(1) |
| Morris-like | O(n) | O(1) |

**Analysis:**
- All approaches visit each node once: O(n)
- Recursive uses O(h) stack space
- Morris-like achieves O(1) by finding predecessors

## Key Concepts

### What "Flatten" Means

```
Before:
        1
       / \
      2   5
     / \   \
    3   4   6

After:
1 → 2 → 3 → 4 → 5 → 6

Where → means right pointer, left pointers are all null
```

### Preorder = Flattened Order

The flattened order is exactly preorder traversal:
- Root (1)
- Left subtree (2, 3, 4)
- Right subtree (5, 6)

### The Challenge

Simple preorder gives us the order, but we need to:
1. Modify nodes in-place
2. Not lose access to right subtree when we move left
3. Minimize extra space

### Key Insight for O(1) Space

For each node with a left child:
- Find the rightmost node in left subtree
- That node's next in preorder is the right child
- We can "thread" the right child there

## Implementation

```python
from typing import Optional, List


class TreeNode:
    def __init__(self, val: int = 0, left: 'TreeNode' = None, right: 'TreeNode' = None):
        self.val = val
        self.left = left
        self.right = right


def flatten_with_list(root: Optional[TreeNode]) -> None:
    """
    Flatten tree using preorder list - simplest approach.

    Time: O(n)
    Space: O(n) for the list
    """
    if not root:
        return

    # Collect nodes in preorder
    nodes = []

    def preorder(node: Optional[TreeNode]) -> None:
        if node:
            nodes.append(node)
            preorder(node.left)
            preorder(node.right)

    preorder(root)

    # Link nodes
    for i in range(len(nodes) - 1):
        nodes[i].left = None
        nodes[i].right = nodes[i + 1]
    nodes[-1].left = None
    nodes[-1].right = None


def flatten_recursive(root: Optional[TreeNode]) -> None:
    """
    Flatten tree using reverse preorder (right-left-root).

    Key insight: Process in reverse order so we can link backwards.

    Time: O(n)
    Space: O(h) for recursion
    """
    prev = [None]  # Track previously processed node

    def helper(node: Optional[TreeNode]) -> None:
        if not node:
            return

        # Process right subtree first
        helper(node.right)
        # Then left subtree
        helper(node.left)
        # Now process current node
        node.right = prev[0]
        node.left = None
        prev[0] = node

    helper(root)


def flatten_iterative_stack(root: Optional[TreeNode]) -> None:
    """
    Flatten using iterative preorder with stack.

    Time: O(n)
    Space: O(h) for stack
    """
    if not root:
        return

    stack = [root]

    while stack:
        node = stack.pop()

        # Push right first so left is processed first
        if node.right:
            stack.append(node.right)
        if node.left:
            stack.append(node.left)

        # Link to next node in stack (if exists)
        if stack:
            node.right = stack[-1]
        node.left = None


def flatten_o1_space(root: Optional[TreeNode]) -> None:
    """
    Flatten with O(1) space using predecessor links.

    For each node with left child:
    1. Find rightmost node in left subtree (predecessor)
    2. Link predecessor's right to current's right
    3. Move left subtree to right
    4. Set left to null

    This is a Morris-like approach.

    Time: O(n)
    Space: O(1)
    """
    current = root

    while current:
        if current.left:
            # Find rightmost node in left subtree
            predecessor = current.left
            while predecessor.right:
                predecessor = predecessor.right

            # Link predecessor to right subtree
            predecessor.right = current.right

            # Move left subtree to right
            current.right = current.left
            current.left = None

        # Move to next node
        current = current.right


# Example usage
if __name__ == "__main__":
    #       1
    #      / \
    #     2   5
    #    / \   \
    #   3   4   6

    def build_tree():
        root = TreeNode(1)
        root.left = TreeNode(2)
        root.right = TreeNode(5)
        root.left.left = TreeNode(3)
        root.left.right = TreeNode(4)
        root.right.right = TreeNode(6)
        return root

    def print_flattened(root):
        result = []
        while root:
            result.append(root.val)
            root = root.right
        return result

    tree = build_tree()
    flatten_o1_space(tree)
    print(f"Flattened: {print_flattened(tree)}")  # [1, 2, 3, 4, 5, 6]
```

### Visualizing O(1) Space Approach

```
Step 1: At node 1
- Left subtree exists (2)
- Find predecessor: 2 → 4 (rightmost in left)
- Link 4's right to 5 (current's right)
- Move left subtree (2) to right
- Set left to null

After:
1 → 2 → 3
    └→ 4 → 5 → 6

Step 2: At node 2
- Left subtree exists (3)
- Predecessor: 3
- Link 3's right to 4
- Move 3 to right

After:
1 → 2 → 3 → 4 → 5 → 6

Step 3-6: No left children, just move right
Done!
```

### Flatten to Doubly Linked List

```python
def tree_to_doubly_list(root: Optional[TreeNode]) -> Optional[TreeNode]:
    """
    Convert BST to sorted circular doubly linked list in-place.

    Left pointer = previous, Right pointer = next
    Returns head of the list.

    Time: O(n)
    Space: O(h)
    """
    if not root:
        return None

    head = [None]
    prev = [None]

    def inorder(node: Optional[TreeNode]) -> None:
        if not node:
            return

        inorder(node.left)

        # Process current
        if prev[0]:
            prev[0].right = node
            node.left = prev[0]
        else:
            head[0] = node  # First node is head

        prev[0] = node

        inorder(node.right)

    inorder(root)

    # Make it circular
    head[0].left = prev[0]
    prev[0].right = head[0]

    return head[0]
```

### Flatten with Different Orders

```python
def flatten_inorder(root: Optional[TreeNode]) -> None:
    """
    Flatten to inorder sequence (for BST, gives sorted order).

    Time: O(n)
    Space: O(h)
    """
    if not root:
        return

    nodes = []

    def inorder(node: Optional[TreeNode]) -> None:
        if node:
            inorder(node.left)
            nodes.append(node)
            inorder(node.right)

    inorder(root)

    for i in range(len(nodes) - 1):
        nodes[i].left = None
        nodes[i].right = nodes[i + 1]
    nodes[-1].left = nodes[-1].right = None


def flatten_postorder(root: Optional[TreeNode]) -> None:
    """
    Flatten to postorder sequence.

    Time: O(n)
    Space: O(h)
    """
    if not root:
        return

    nodes = []

    def postorder(node: Optional[TreeNode]) -> None:
        if node:
            postorder(node.left)
            postorder(node.right)
            nodes.append(node)

    postorder(root)

    for i in range(len(nodes) - 1):
        nodes[i].left = None
        nodes[i].right = nodes[i + 1]
    nodes[-1].left = nodes[-1].right = None
```

## Common Patterns

### Pattern 1: Reverse Order Processing
**When to use:** Want to link forwards without saving nodes

**Approach:**
1. Process in reverse order (right-left-root for preorder result)
2. Each node points to previously processed
3. No extra storage needed

**Example problems:** Flatten preorder

### Pattern 2: Predecessor Linking
**When to use:** O(1) space requirement

**Approach:**
1. Find rightmost in left subtree (predecessor)
2. Link predecessor to right subtree
3. Restructure and move forward

**Example problems:** Flatten to linked list, Morris traversal

### Pattern 3: Collect and Link
**When to use:** Simple implementation, space not critical

**Approach:**
1. Traverse in desired order, collect nodes
2. Link nodes linearly
3. Clear unused pointers

**Example problems:** Any flatten variant

### Pattern 4: In-Place Modification
**When to use:** Need to maintain structure properties

**Approach:**
1. Modify pointers during traversal
2. Careful handling of subtree references
3. Often uses dummy head

**Example problems:** BST to DLL

## Interview Tips

### Questions to Ask the Interviewer
- What order for flattening (preorder, inorder)?
- Is O(1) space required or just preferred?
- Should it be singly or doubly linked?

### Common Mistakes to Avoid
- Losing reference to right subtree
- Not setting left pointer to null
- Incorrect predecessor finding
- Off-by-one at end of list

### Optimization Opportunities
- Reverse order processing avoids extra storage
- Morris-like approach for O(1) space
- Tail recursion for stack optimization

### What Interviewers Look For
- Understanding of why we need to save right subtree
- Clean O(1) space solution
- Correct pointer manipulation
- Handling edge cases

## Corner Cases

- **Empty tree:** Return immediately
- **Single node:** No changes needed
- **Left-only tree:** Each node moves right
- **Right-only tree:** Already flattened
- **Two nodes:** Simple link

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Flatten Binary Tree to Linked List | Medium | [LeetCode 114](https://leetcode.com/problems/flatten-binary-tree-to-linked-list) | Classic problem |
| Convert BST to Sorted Doubly Linked List | Medium | [LeetCode 426](https://leetcode.com/problems/convert-binary-search-tree-to-sorted-doubly-linked-list) | Inorder + circular |
| Increasing Order Search Tree | Easy | [LeetCode 897](https://leetcode.com/problems/increasing-order-search-tree) | BST inorder flatten |
| Convert Binary Tree to Linked List | Medium | N/A | Various orders |

### Recommended Practice Order
1. Start with "Flatten Binary Tree" (basic approach)
2. Implement O(1) space solution
3. Practice BST to DLL for variation

## Related Topics

- [Tree Traversal: Preorder](./03-tree-traversal-preorder.md) - Preorder for flatten order
- [Morris Traversal](./18-morris-traversal.md) - O(1) space inspiration
- [Binary Search Tree](./06-binary-search-tree.md) - BST to DLL
- [Linked Lists](../05-linked-lists/README.md) - Target structure
