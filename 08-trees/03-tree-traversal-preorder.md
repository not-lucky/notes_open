# Tree Traversal: Preorder

## Overview

Preorder traversal visits nodes in the order: **Root → Left → Right**. The root is processed "pre" (before) its subtrees. This traversal is useful for creating a copy of the tree, getting prefix expressions from expression trees, and serializing tree structure.

Preorder is particularly intuitive because it processes the parent before children, similar to how we naturally describe a tree from top to bottom. It's the traversal of choice when you need to explore the tree while passing information from parent to child.

In technical interviews, preorder traversal appears in tree serialization, path problems, and reconstruction algorithms. The preorder sequence combined with inorder can uniquely reconstruct a binary tree.

## Time and Space Complexity

| Approach | Time | Space |
|----------|------|-------|
| Recursive | O(n) | O(h) |
| Iterative (stack) | O(n) | O(h) |
| Morris Traversal | O(n) | O(1) |

*n = number of nodes, h = height of tree*

**Analysis:**
- Time is O(n) as each node is visited exactly once
- Space is O(h) for recursion stack or explicit stack
- In worst case (skewed tree), h = n, so space becomes O(n)

## Key Concepts

### The Preorder Pattern

```
       1
      / \
     2   3
    / \
   4   5

Preorder: 1 → 2 → 4 → 5 → 3
```

Visit order:
1. Visit (process) current node
2. Recursively traverse left subtree
3. Recursively traverse right subtree

### Why Preorder?

Use preorder when:
- **Copying a tree**: Process parent, then create children
- **Serialization**: Captures structure naturally
- **Top-down problems**: Need to pass info from parent to children
- **Prefix notation**: Expression tree to prefix expression

### Preorder for Tree Reconstruction

Preorder + Inorder can uniquely reconstruct a binary tree:
- Preorder tells us the root (first element)
- Inorder tells us left vs right subtree elements

## Implementation

```python
from typing import Optional, List


class TreeNode:
    def __init__(self, val: int = 0, left: 'TreeNode' = None, right: 'TreeNode' = None):
        self.val = val
        self.left = left
        self.right = right


def preorder_recursive(root: Optional[TreeNode]) -> List[int]:
    """
    Preorder traversal using recursion.

    Args:
        root: Root of the binary tree

    Returns:
        List of values in preorder sequence

    Time: O(n)
    Space: O(h) for recursion stack
    """
    result = []

    def traverse(node: Optional[TreeNode]) -> None:
        if not node:
            return

        result.append(node.val)  # Root
        traverse(node.left)      # Left
        traverse(node.right)     # Right

    traverse(root)
    return result


def preorder_iterative(root: Optional[TreeNode]) -> List[int]:
    """
    Preorder traversal using explicit stack (iterative).

    Key insight: Push right child first, then left.
    This ensures left is processed before right (LIFO).

    Args:
        root: Root of the binary tree

    Returns:
        List of values in preorder sequence

    Time: O(n)
    Space: O(h) for stack
    """
    if not root:
        return []

    result = []
    stack = [root]

    while stack:
        node = stack.pop()
        result.append(node.val)

        # Push right first so left is processed first (stack is LIFO)
        if node.right:
            stack.append(node.right)
        if node.left:
            stack.append(node.left)

    return result


def preorder_iterative_v2(root: Optional[TreeNode]) -> List[int]:
    """
    Alternative iterative approach - go left, then right.

    This version mirrors the recursive structure more closely.
    """
    result = []
    stack = []
    current = root

    while current or stack:
        # Process and go left
        while current:
            result.append(current.val)  # Process before going left
            stack.append(current)
            current = current.left

        # Backtrack and go right
        current = stack.pop()
        current = current.right

    return result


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

    print(preorder_recursive(root))   # [1, 2, 4, 5, 3]
    print(preorder_iterative(root))   # [1, 2, 4, 5, 3]
```

### Copy/Clone a Tree

```python
def clone_tree(root: Optional[TreeNode]) -> Optional[TreeNode]:
    """
    Create a deep copy of the tree using preorder logic.

    Time: O(n)
    Space: O(h) for recursion
    """
    if not root:
        return None

    # Preorder: create node first, then its children
    new_node = TreeNode(root.val)
    new_node.left = clone_tree(root.left)
    new_node.right = clone_tree(root.right)

    return new_node
```

### Path Sum (Top-Down with State)

```python
def has_path_sum(root: Optional[TreeNode], target_sum: int) -> bool:
    """
    Check if tree has root-to-leaf path with given sum.
    Uses preorder with running sum passed down.

    Time: O(n)
    Space: O(h)
    """
    def dfs(node: Optional[TreeNode], remaining: int) -> bool:
        if not node:
            return False

        remaining -= node.val

        # Check if leaf with exact sum
        if not node.left and not node.right:
            return remaining == 0

        # Preorder: check left, then right
        return dfs(node.left, remaining) or dfs(node.right, remaining)

    return dfs(root, target_sum)


def all_paths_with_sum(root: Optional[TreeNode], target: int) -> List[List[int]]:
    """
    Find all root-to-leaf paths that sum to target.

    Time: O(n * h) - copying path at each leaf
    Space: O(h) for recursion + O(n) for result
    """
    result = []

    def dfs(node: Optional[TreeNode], remaining: int, path: List[int]) -> None:
        if not node:
            return

        path.append(node.val)
        remaining -= node.val

        if not node.left and not node.right and remaining == 0:
            result.append(path.copy())
        else:
            dfs(node.left, remaining, path)
            dfs(node.right, remaining, path)

        path.pop()  # Backtrack

    dfs(root, target, [])
    return result
```

## Common Patterns

### Pattern 1: Tree Copying/Cloning
**When to use:** Need to create a copy of the tree

**Approach:**
1. If null, return null
2. Create new node with current value
3. Recursively clone left and right

**Example problems:** Clone binary tree, clone graph (DFS)

### Pattern 2: Top-Down Path Tracking
**When to use:** Need to track path from root, accumulate values

**Approach:**
1. Pass state (path, sum) as parameter
2. Process current node
3. Recurse to children with updated state
4. Backtrack if needed

**Example problems:** Path sum, root-to-leaf paths, sum root to leaf numbers

### Pattern 3: Serialization
**When to use:** Convert tree to string/array representation

**Approach:**
1. Process current node value
2. Recurse left, then right
3. Use null markers for missing children

**Example problems:** Serialize binary tree, codec design

### Pattern 4: Tree Flattening
**When to use:** Convert tree to linked list in-place

**Approach:**
1. Remember right subtree
2. Flatten left subtree
3. Attach flattened left as right
4. Attach flattened original right at end

**Example problems:** Flatten binary tree to linked list

## Interview Tips

### Questions to Ask the Interviewer
- Should I modify the tree or keep it unchanged?
- Is the output a list, or can I process in-place?
- Are there memory constraints requiring iterative solution?

### Common Mistakes to Avoid
- Forgetting to push right before left in iterative (stack is LIFO)
- Not handling empty tree
- Modifying the tree when traversal should be read-only
- Forgetting to backtrack in path problems

### Optimization Opportunities
- Early termination when target found
- Use iterative to avoid stack overflow on deep trees
- Morris traversal for O(1) space

### What Interviewers Look For
- Understanding of Root-Left-Right order
- Ability to implement both recursive and iterative
- Clean handling of path state
- Proper backtracking

## Corner Cases

- **Empty tree:** Return empty result
- **Single node:** Just process the root
- **Left-skewed tree:** Deep recursion to left
- **All values same:** Still process in correct order
- **Negative values:** Handle correctly in sum problems

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Binary Tree Preorder Traversal | Easy | [LeetCode 144](https://leetcode.com/problems/binary-tree-preorder-traversal) | Implement both ways |
| Path Sum | Easy | [LeetCode 112](https://leetcode.com/problems/path-sum) | Top-down check |
| Path Sum II | Medium | [LeetCode 113](https://leetcode.com/problems/path-sum-ii) | Track full paths |
| Flatten Binary Tree to Linked List | Medium | [LeetCode 114](https://leetcode.com/problems/flatten-binary-tree-to-linked-list) | In-place modification |
| Sum Root to Leaf Numbers | Medium | [LeetCode 129](https://leetcode.com/problems/sum-root-to-leaf-numbers) | Digit accumulation |

### Recommended Practice Order
1. Start with "Binary Tree Preorder Traversal" for basics
2. Move to "Path Sum" for top-down pattern
3. Practice "Flatten Binary Tree" for in-place modification

## Related Topics

- [Tree Basics](./01-tree-basics.md) - Tree fundamentals
- [Tree Traversal: Inorder](./02-tree-traversal-inorder.md) - Left-Root-Right order
- [Tree Traversal: Postorder](./04-tree-traversal-postorder.md) - Children-first traversal
- [Tree Construction](./08-tree-construction.md) - Build from traversals
- [Tree Serialization](./16-tree-serialization.md) - Encode/decode trees
