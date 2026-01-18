# Tree Traversal: Postorder

## Overview

Postorder traversal visits nodes in the order: **Left → Right → Root**. The root is processed "post" (after) its subtrees. This traversal is essential when the computation for a node depends on the results from its children.

Postorder is the natural choice for bottom-up computations. Since children are processed before parents, you can aggregate information (like heights, sums, or counts) from subtrees before making decisions at the current node.

In technical interviews, postorder appears in tree deletion, expression evaluation (postfix), calculating tree properties that depend on subtree results, and problems requiring bottom-up aggregation.

## Time and Space Complexity

| Approach | Time | Space |
|----------|------|-------|
| Recursive | O(n) | O(h) |
| Iterative (two stacks) | O(n) | O(n) |
| Iterative (one stack) | O(n) | O(h) |

*n = number of nodes, h = height of tree*

**Analysis:**
- Time is O(n) as each node is visited once
- Recursive uses O(h) for call stack
- Two-stack iterative uses O(n) for both stacks
- One-stack iterative with tracking uses O(h)

## Key Concepts

### The Postorder Pattern

```
       1
      / \
     2   3
    / \
   4   5

Postorder: 4 → 5 → 2 → 3 → 1
```

Visit order:
1. Recursively traverse left subtree
2. Recursively traverse right subtree
3. Visit (process) current node

### Why Postorder?

Use postorder when:
- **Deleting a tree**: Delete children before parent
- **Expression evaluation**: Evaluate operands before operator
- **Bottom-up computation**: Need children's results first
- **Tree height/depth**: Height depends on children's heights
- **Freeing memory**: Deallocate children before parent

### Postorder for Expression Trees

```
        *
       / \
      +   3
     / \
    1   2

Postorder: 1, 2, +, 3, *
This gives postfix notation: (1 + 2) * 3 = 9
```

## Implementation

```python
from typing import Optional, List


class TreeNode:
    def __init__(self, val: int = 0, left: 'TreeNode' = None, right: 'TreeNode' = None):
        self.val = val
        self.left = left
        self.right = right


def postorder_recursive(root: Optional[TreeNode]) -> List[int]:
    """
    Postorder traversal using recursion.

    Args:
        root: Root of the binary tree

    Returns:
        List of values in postorder sequence

    Time: O(n)
    Space: O(h) for recursion stack
    """
    result = []

    def traverse(node: Optional[TreeNode]) -> None:
        if not node:
            return

        traverse(node.left)      # Left
        traverse(node.right)     # Right
        result.append(node.val)  # Root

    traverse(root)
    return result


def postorder_two_stacks(root: Optional[TreeNode]) -> List[int]:
    """
    Postorder traversal using two stacks.

    Insight: Postorder is reverse of modified preorder (Root-Right-Left).
    Stack 1: For modified preorder (Root-Right-Left)
    Stack 2: To reverse the order

    Time: O(n)
    Space: O(n) for both stacks
    """
    if not root:
        return []

    result = []
    stack1 = [root]
    stack2 = []

    while stack1:
        node = stack1.pop()
        stack2.append(node.val)

        # Push left first so right is processed first
        if node.left:
            stack1.append(node.left)
        if node.right:
            stack1.append(node.right)

    # Reverse to get postorder
    while stack2:
        result.append(stack2.pop())

    return result


def postorder_one_stack(root: Optional[TreeNode]) -> List[int]:
    """
    Postorder traversal using one stack with tracking.

    Track the last visited node to determine if we should
    process the current node or continue to right subtree.

    Time: O(n)
    Space: O(h) for stack
    """
    if not root:
        return []

    result = []
    stack = []
    current = root
    last_visited = None

    while current or stack:
        # Go to leftmost
        while current:
            stack.append(current)
            current = current.left

        # Peek at top
        peek_node = stack[-1]

        # If right exists and not yet visited, go right
        if peek_node.right and peek_node.right != last_visited:
            current = peek_node.right
        else:
            # Process node
            result.append(peek_node.val)
            last_visited = stack.pop()

    return result


# More intuitive single stack version
def postorder_one_stack_v2(root: Optional[TreeNode]) -> List[int]:
    """
    Alternative: Build result in reverse order using modified preorder.

    Modified preorder: Root-Right-Left
    Reverse of that: Left-Right-Root = Postorder
    """
    if not root:
        return []

    result = []
    stack = [root]

    while stack:
        node = stack.pop()
        result.append(node.val)

        # Push left first (will be processed after right)
        if node.left:
            stack.append(node.left)
        if node.right:
            stack.append(node.right)

    return result[::-1]  # Reverse to get postorder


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

    print(postorder_recursive(root))   # [4, 5, 2, 3, 1]
    print(postorder_two_stacks(root))  # [4, 5, 2, 3, 1]
    print(postorder_one_stack(root))   # [4, 5, 2, 3, 1]
```

### Calculate Tree Height (Bottom-Up)

```python
def max_depth(root: Optional[TreeNode]) -> int:
    """
    Calculate maximum depth using postorder (bottom-up).

    Time: O(n)
    Space: O(h)
    """
    if not root:
        return 0

    left_depth = max_depth(root.left)    # Left
    right_depth = max_depth(root.right)  # Right
    return 1 + max(left_depth, right_depth)  # Root


def tree_diameter(root: Optional[TreeNode]) -> int:
    """
    Calculate tree diameter (longest path between any two nodes).
    Uses postorder to get heights and calculate diameter at each node.

    Time: O(n)
    Space: O(h)
    """
    diameter = 0

    def height(node: Optional[TreeNode]) -> int:
        nonlocal diameter
        if not node:
            return 0

        left_h = height(node.left)    # Postorder: left first
        right_h = height(node.right)  # then right

        # Diameter through this node
        diameter = max(diameter, left_h + right_h)

        return 1 + max(left_h, right_h)  # Return height

    height(root)
    return diameter
```

### Delete a Tree

```python
def delete_tree(root: Optional[TreeNode]) -> None:
    """
    Delete all nodes in a tree (postorder deletion).

    In languages with manual memory management, delete children
    before parent to avoid memory leaks.

    Time: O(n)
    Space: O(h)
    """
    if not root:
        return

    delete_tree(root.left)   # Delete left subtree
    delete_tree(root.right)  # Delete right subtree

    # Now safe to delete this node
    # In Python: root = None (garbage collected)
    print(f"Deleting node: {root.val}")
```

## Common Patterns

### Pattern 1: Bottom-Up Aggregation
**When to use:** Result at node depends on children's results

**Approach:**
1. Recursively get results from both subtrees
2. Combine results at current node
3. Return combined result to parent

**Example problems:** Tree height, diameter, subtree sum, balanced check

### Pattern 2: Tree Deletion/Cleanup
**When to use:** Need to deallocate or clean up tree

**Approach:**
1. Process children first (clean up subtrees)
2. Then clean up current node
3. Ensures no dangling references

**Example problems:** Delete tree, prune tree, remove nodes

### Pattern 3: Expression Tree Evaluation
**When to use:** Evaluate arithmetic expression trees

**Approach:**
1. Evaluate left operand (recursive)
2. Evaluate right operand (recursive)
3. Apply operator to results

**Example problems:** Evaluate expression tree, expression to postfix

### Pattern 4: Subtree Property Check
**When to use:** Check property that requires subtree information

**Approach:**
1. Get property from left subtree
2. Get property from right subtree
3. Combine to check/compute for current node

**Example problems:** Is balanced, is symmetric, count good nodes

## Interview Tips

### Questions to Ask the Interviewer
- Do I need to process children before parent?
- Is this a bottom-up aggregation problem?
- Should I delete/modify the tree in-place?

### Common Mistakes to Avoid
- Processing root before children (that's preorder!)
- Not returning values properly in bottom-up recursion
- Forgetting that iterative postorder is trickier than preorder
- Off-by-one in height calculations

### Optimization Opportunities
- Early termination when result is determined
- Use the modified preorder + reverse trick for simpler iterative
- Combine multiple computations in single traversal

### What Interviewers Look For
- Understanding of Left-Right-Root order
- Recognition of bottom-up patterns
- Proper return value handling in recursion
- Clean iterative implementation

## Corner Cases

- **Empty tree:** Return 0/null as appropriate
- **Single node:** Leaf is both first and last visited
- **Left-only tree:** Right subtree always empty
- **Expression tree:** Operators vs operands handling

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Binary Tree Postorder Traversal | Easy | [LeetCode 145](https://leetcode.com/problems/binary-tree-postorder-traversal) | Implement iteratively |
| Maximum Depth of Binary Tree | Easy | [LeetCode 104](https://leetcode.com/problems/maximum-depth-of-binary-tree) | Classic bottom-up |
| Diameter of Binary Tree | Easy | [LeetCode 543](https://leetcode.com/problems/diameter-of-binary-tree) | Height + diameter |
| Balanced Binary Tree | Easy | [LeetCode 110](https://leetcode.com/problems/balanced-binary-tree) | Check while computing height |
| Binary Tree Maximum Path Sum | Hard | [LeetCode 124](https://leetcode.com/problems/binary-tree-maximum-path-sum) | Tricky bottom-up |

### Recommended Practice Order
1. Start with "Binary Tree Postorder Traversal" for basic implementation
2. Move to "Maximum Depth" for bottom-up pattern
3. Practice "Diameter" for combining results at nodes

## Related Topics

- [Tree Basics](./01-tree-basics.md) - Tree fundamentals
- [Tree Traversal: Inorder](./02-tree-traversal-inorder.md) - Left-Root-Right order
- [Tree Traversal: Preorder](./03-tree-traversal-preorder.md) - Root-first traversal
- [Tree Depth and Height](./10-tree-depth-height.md) - Depth calculations
- [Balanced Trees Intro](./13-balanced-trees-intro.md) - Height-balanced trees
