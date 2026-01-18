# Tree Construction

## Overview

Tree construction involves building a binary tree from given traversal sequences. A binary tree can be uniquely reconstructed from certain combinations of traversals: preorder + inorder, or postorder + inorder. Understanding this process is crucial for serialization/deserialization and tree manipulation problems.

The key insight is that one traversal gives us the root position, and the other helps us partition left and right subtrees. Preorder and postorder identify roots, while inorder separates left from right subtrees.

In technical interviews, tree construction problems test understanding of traversal properties and recursive thinking. These problems are common and often lead to follow-up questions about tree serialization.

## Time and Space Complexity

| Construction | Time | Space |
|--------------|------|-------|
| From Preorder + Inorder | O(n) | O(n) |
| From Postorder + Inorder | O(n) | O(n) |
| From Level Order + Inorder | O(n²) | O(n) |

**Analysis:**
- Time is O(n) with hash map for inorder indices
- Without hash map, searching inorder is O(n²)
- Space is O(n) for hash map + O(h) for recursion

## Key Concepts

### Why Two Traversals Are Needed

A single traversal is not enough to uniquely determine a tree:
```
Preorder: [1, 2, 3]

Could be:    1        1        1
            / \        \      /
           2   3        2    2
                         \    \
                          3    3
```

### Preorder + Inorder Reconstruction

**Preorder** = [Root, Left subtree, Right subtree]
**Inorder** = [Left subtree, Root, Right subtree]

Algorithm:
1. First element of preorder is the root
2. Find root in inorder - elements to left are left subtree
3. Recursively build left and right subtrees

```
Preorder: [3, 9, 20, 15, 7]
Inorder:  [9, 3, 15, 20, 7]

Root = 3 (first in preorder)
Inorder split: [9] | 3 | [15, 20, 7]
Left subtree preorder: [9]
Right subtree preorder: [20, 15, 7]
```

### Postorder + Inorder Reconstruction

**Postorder** = [Left subtree, Right subtree, Root]
**Inorder** = [Left subtree, Root, Right subtree]

Algorithm:
1. Last element of postorder is the root
2. Find root in inorder to split
3. Process right subtree before left (reverse of preorder)

## Implementation

```python
from typing import Optional, List, Dict


class TreeNode:
    def __init__(self, val: int = 0, left: 'TreeNode' = None, right: 'TreeNode' = None):
        self.val = val
        self.left = left
        self.right = right


def build_from_preorder_inorder(preorder: List[int], inorder: List[int]) -> Optional[TreeNode]:
    """
    Construct binary tree from preorder and inorder traversals.

    Args:
        preorder: Preorder traversal values
        inorder: Inorder traversal values

    Returns:
        Root of constructed tree

    Time: O(n) with hash map
    Space: O(n) for hash map + O(h) for recursion

    Example:
        preorder = [3, 9, 20, 15, 7]
        inorder = [9, 3, 15, 20, 7]
        Result:
              3
             / \
            9  20
               / \
              15  7
    """
    if not preorder or not inorder:
        return None

    # Hash map for O(1) inorder index lookup
    inorder_map: Dict[int, int] = {val: idx for idx, val in enumerate(inorder)}
    preorder_idx = [0]  # Use list to allow modification in nested function

    def build(in_left: int, in_right: int) -> Optional[TreeNode]:
        if in_left > in_right:
            return None

        # Root is next element in preorder
        root_val = preorder[preorder_idx[0]]
        preorder_idx[0] += 1

        root = TreeNode(root_val)

        # Find root in inorder to split left/right
        in_root = inorder_map[root_val]

        # Build left subtree first (matches preorder order)
        root.left = build(in_left, in_root - 1)
        root.right = build(in_root + 1, in_right)

        return root

    return build(0, len(inorder) - 1)


def build_from_postorder_inorder(postorder: List[int], inorder: List[int]) -> Optional[TreeNode]:
    """
    Construct binary tree from postorder and inorder traversals.

    Args:
        postorder: Postorder traversal values
        inorder: Inorder traversal values

    Returns:
        Root of constructed tree

    Time: O(n)
    Space: O(n)

    Key difference from preorder: process right subtree before left
    """
    if not postorder or not inorder:
        return None

    inorder_map: Dict[int, int] = {val: idx for idx, val in enumerate(inorder)}
    postorder_idx = [len(postorder) - 1]  # Start from end

    def build(in_left: int, in_right: int) -> Optional[TreeNode]:
        if in_left > in_right:
            return None

        # Root is current element in postorder (going backwards)
        root_val = postorder[postorder_idx[0]]
        postorder_idx[0] -= 1

        root = TreeNode(root_val)

        in_root = inorder_map[root_val]

        # Build right subtree FIRST (reverse of preorder)
        root.right = build(in_root + 1, in_right)
        root.left = build(in_left, in_root - 1)

        return root

    return build(0, len(inorder) - 1)


def build_from_preorder_postorder(preorder: List[int], postorder: List[int]) -> Optional[TreeNode]:
    """
    Construct binary tree from preorder and postorder.

    NOTE: This does NOT uniquely determine the tree unless it's a full binary tree.
    There can be multiple valid trees. This returns one valid tree.

    Time: O(n)
    Space: O(n)
    """
    if not preorder:
        return None

    postorder_map = {val: idx for idx, val in enumerate(postorder)}
    pre_idx = [0]

    def build(post_left: int, post_right: int) -> Optional[TreeNode]:
        if post_left > post_right or pre_idx[0] >= len(preorder):
            return None

        root = TreeNode(preorder[pre_idx[0]])
        pre_idx[0] += 1

        if post_left == post_right:
            return root

        # Next in preorder is left child's root
        left_root_val = preorder[pre_idx[0]]
        left_root_idx = postorder_map[left_root_val]

        root.left = build(post_left, left_root_idx)
        root.right = build(left_root_idx + 1, post_right - 1)

        return root

    return build(0, len(postorder) - 1)


# Example usage
if __name__ == "__main__":
    preorder = [3, 9, 20, 15, 7]
    inorder = [9, 3, 15, 20, 7]
    postorder = [9, 15, 7, 20, 3]

    tree1 = build_from_preorder_inorder(preorder, inorder)
    tree2 = build_from_postorder_inorder(postorder, inorder)

    # Both construct the same tree:
    #       3
    #      / \
    #     9  20
    #        / \
    #       15  7
```

### BST Construction from Preorder Only

```python
def bst_from_preorder(preorder: List[int]) -> Optional[TreeNode]:
    """
    Construct BST from preorder traversal only.

    For BST, preorder alone is sufficient because BST property
    determines structure.

    Time: O(n)
    Space: O(h)
    """
    if not preorder:
        return None

    idx = [0]

    def build(min_val: float, max_val: float) -> Optional[TreeNode]:
        if idx[0] >= len(preorder):
            return None

        val = preorder[idx[0]]
        if val < min_val or val > max_val:
            return None

        idx[0] += 1
        root = TreeNode(val)
        root.left = build(min_val, val)
        root.right = build(val, max_val)

        return root

    return build(float('-inf'), float('inf'))
```

### Maximum Binary Tree

```python
def construct_maximum_binary_tree(nums: List[int]) -> Optional[TreeNode]:
    """
    Construct Maximum Binary Tree:
    - Root is the maximum in array
    - Left subtree from elements before max
    - Right subtree from elements after max

    Time: O(n²) naive, O(n) with monotonic stack
    Space: O(n)
    """
    def build(left: int, right: int) -> Optional[TreeNode]:
        if left > right:
            return None

        # Find max and its index
        max_idx = left
        for i in range(left + 1, right + 1):
            if nums[i] > nums[max_idx]:
                max_idx = i

        root = TreeNode(nums[max_idx])
        root.left = build(left, max_idx - 1)
        root.right = build(max_idx + 1, right)

        return root

    return build(0, len(nums) - 1)
```

## Common Patterns

### Pattern 1: Preorder/Postorder + Inorder
**When to use:** Standard tree reconstruction

**Approach:**
1. Use preorder/postorder to identify root
2. Use inorder to split left/right
3. Recursively build subtrees

**Example problems:** Build tree from traversals, clone with traversals

### Pattern 2: BST from Single Traversal
**When to use:** Reconstruct BST from preorder

**Approach:**
1. BST property provides structure constraints
2. Use bounds to determine valid placement
3. Process in traversal order

**Example problems:** BST from preorder, BST from postorder

### Pattern 3: Divide and Conquer Construction
**When to use:** Build tree with specific property

**Approach:**
1. Find root by some criteria (max, median, etc.)
2. Partition remaining elements
3. Recursively build subtrees

**Example problems:** Maximum binary tree, sorted array to BST

### Pattern 4: Iterative with Stack
**When to use:** When recursion depth is concern

**Approach:**
1. Use stack to track potential parent nodes
2. Process elements maintaining tree invariant
3. Link nodes appropriately

**Example problems:** Maximum binary tree (O(n) solution)

## Interview Tips

### Questions to Ask the Interviewer
- Are values unique? (required for reconstruction)
- Is it a BST or general binary tree?
- Which traversals are given?

### Common Mistakes to Avoid
- Forgetting to use hash map (O(n²) instead of O(n))
- Wrong order for postorder (right before left)
- Not handling empty arrays
- Off-by-one errors in indices

### Optimization Opportunities
- Hash map for O(1) inorder lookup
- Avoid creating subarrays (use indices)
- Iterative for very deep trees

### What Interviewers Look For
- Understanding of traversal properties
- Clean recursive solution
- Proper use of hash map optimization
- Handling edge cases

## Corner Cases

- **Empty arrays:** Return None
- **Single element:** Return single node
- **Left-only or right-only tree:** Handle partition correctly
- **Duplicate values:** Usually not allowed (ask clarification)
- **Large input:** Consider iterative approach

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Construct Binary Tree from Preorder and Inorder | Medium | [LeetCode 105](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal) | Classic problem |
| Construct Binary Tree from Inorder and Postorder | Medium | [LeetCode 106](https://leetcode.com/problems/construct-binary-tree-from-inorder-and-postorder-traversal) | Reverse order |
| Construct BST from Preorder | Medium | [LeetCode 1008](https://leetcode.com/problems/construct-binary-search-tree-from-preorder-traversal) | BST property |
| Maximum Binary Tree | Medium | [LeetCode 654](https://leetcode.com/problems/maximum-binary-tree) | Divide and conquer |
| Convert Sorted Array to BST | Easy | [LeetCode 108](https://leetcode.com/problems/convert-sorted-array-to-binary-search-tree) | Middle as root |

### Recommended Practice Order
1. Start with "Preorder and Inorder" for classic approach
2. Move to "BST from Preorder" for BST-specific
3. Practice "Maximum Binary Tree" for variations

## Related Topics

- [Tree Basics](./01-tree-basics.md) - Tree fundamentals
- [Tree Traversal: Preorder](./03-tree-traversal-preorder.md) - Preorder details
- [Tree Traversal: Postorder](./04-tree-traversal-postorder.md) - Postorder details
- [Tree Serialization](./16-tree-serialization.md) - Encode/decode trees
- [Binary Search Tree](./06-binary-search-tree.md) - BST operations
