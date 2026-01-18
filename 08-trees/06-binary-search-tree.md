# Binary Search Tree

## Overview

A Binary Search Tree (BST) is a binary tree where each node follows the ordering property: all values in the left subtree are less than the node's value, and all values in the right subtree are greater. This property enables efficient search, insertion, and deletion operations.

BSTs combine the fast insertion of linked lists with the fast search of sorted arrays. They provide O(log n) average-case operations, making them fundamental for implementing ordered maps, sets, and various database indexing structures.

In technical interviews, BST problems are extremely common. They test understanding of the BST property, ability to leverage it for efficient algorithms, and handling of edge cases like duplicate values and tree balancing.

## Time and Space Complexity

| Operation | Average | Worst | Space |
|-----------|---------|-------|-------|
| Search | O(log n) | O(n) | O(1) iterative, O(h) recursive |
| Insert | O(log n) | O(n) | O(1) iterative, O(h) recursive |
| Delete | O(log n) | O(n) | O(1) iterative, O(h) recursive |
| Min/Max | O(log n) | O(n) | O(1) |
| Inorder Traversal | O(n) | O(n) | O(h) |

**Analysis:**
- Average case assumes balanced tree (height h = log n)
- Worst case occurs with skewed tree (degenerates to linked list, h = n)
- This is why balanced BSTs (AVL, Red-Black) were invented

## Key Concepts

### The BST Property

For every node N:
- All values in N's left subtree < N's value
- All values in N's right subtree > N's value

```
        8
       / \
      3   10
     / \    \
    1   6    14
       / \   /
      4   7 13

Valid BST: Each node satisfies the property.
```

### Search Strategy

The BST property enables binary search:
1. Compare target with current node
2. If less, go left; if greater, go right
3. Repeat until found or hit null

```
Search for 6:
8 → 3 (6 > 3, go right) → 6 (found!)
```

### Inorder Gives Sorted Order

Inorder traversal of a BST visits nodes in ascending order:
```
Inorder of above tree: 1, 3, 4, 6, 7, 8, 10, 13, 14
```

### Predecessor and Successor

- **Inorder Predecessor**: Largest value smaller than current
- **Inorder Successor**: Smallest value larger than current

For deletion, we often replace node with predecessor or successor.

## Implementation

```python
from typing import Optional, Tuple


class TreeNode:
    def __init__(self, val: int = 0, left: 'TreeNode' = None, right: 'TreeNode' = None):
        self.val = val
        self.left = left
        self.right = right


class BST:
    """Binary Search Tree implementation with core operations."""

    def __init__(self):
        self.root: Optional[TreeNode] = None

    def search(self, val: int) -> Optional[TreeNode]:
        """
        Search for a value in BST.

        Time: O(log n) average, O(n) worst
        Space: O(1)
        """
        current = self.root
        while current:
            if val == current.val:
                return current
            elif val < current.val:
                current = current.left
            else:
                current = current.right
        return None

    def search_recursive(self, val: int) -> Optional[TreeNode]:
        """Recursive search implementation."""
        def helper(node: Optional[TreeNode], val: int) -> Optional[TreeNode]:
            if not node or node.val == val:
                return node
            if val < node.val:
                return helper(node.left, val)
            return helper(node.right, val)

        return helper(self.root, val)

    def insert(self, val: int) -> TreeNode:
        """
        Insert a value into BST.

        Time: O(log n) average, O(n) worst
        Space: O(1)

        Returns:
            The root node (may be new if tree was empty)
        """
        new_node = TreeNode(val)

        if not self.root:
            self.root = new_node
            return self.root

        current = self.root
        while True:
            if val < current.val:
                if not current.left:
                    current.left = new_node
                    break
                current = current.left
            else:  # val >= current.val (duplicates go right)
                if not current.right:
                    current.right = new_node
                    break
                current = current.right

        return self.root

    def insert_recursive(self, val: int) -> TreeNode:
        """Recursive insert - cleaner but uses O(h) space."""
        def helper(node: Optional[TreeNode], val: int) -> TreeNode:
            if not node:
                return TreeNode(val)
            if val < node.val:
                node.left = helper(node.left, val)
            else:
                node.right = helper(node.right, val)
            return node

        self.root = helper(self.root, val)
        return self.root

    def find_min(self, node: TreeNode) -> TreeNode:
        """Find minimum value node in subtree (leftmost)."""
        while node.left:
            node = node.left
        return node

    def find_max(self, node: TreeNode) -> TreeNode:
        """Find maximum value node in subtree (rightmost)."""
        while node.right:
            node = node.right
        return node

    def delete(self, val: int) -> Optional[TreeNode]:
        """
        Delete a value from BST.

        Three cases:
        1. Node is leaf: simply remove
        2. Node has one child: replace with child
        3. Node has two children: replace with successor, delete successor

        Time: O(log n) average, O(n) worst
        Space: O(h) for recursion
        """
        def helper(node: Optional[TreeNode], val: int) -> Optional[TreeNode]:
            if not node:
                return None

            if val < node.val:
                node.left = helper(node.left, val)
            elif val > node.val:
                node.right = helper(node.right, val)
            else:
                # Found node to delete
                # Case 1 & 2: No child or one child
                if not node.left:
                    return node.right
                if not node.right:
                    return node.left

                # Case 3: Two children
                # Find inorder successor (smallest in right subtree)
                successor = self.find_min(node.right)
                node.val = successor.val
                # Delete successor from right subtree
                node.right = helper(node.right, successor.val)

            return node

        self.root = helper(self.root, val)
        return self.root


# Standalone functions (common in interview problems)

def insert_into_bst(root: Optional[TreeNode], val: int) -> TreeNode:
    """Insert value into BST, return root."""
    if not root:
        return TreeNode(val)

    if val < root.val:
        root.left = insert_into_bst(root.left, val)
    else:
        root.right = insert_into_bst(root.right, val)

    return root


def delete_node(root: Optional[TreeNode], key: int) -> Optional[TreeNode]:
    """Delete node with key from BST, return root."""
    if not root:
        return None

    if key < root.val:
        root.left = delete_node(root.left, key)
    elif key > root.val:
        root.right = delete_node(root.right, key)
    else:
        # Node to delete found
        if not root.left:
            return root.right
        if not root.right:
            return root.left

        # Two children: find min in right subtree
        min_node = root.right
        while min_node.left:
            min_node = min_node.left

        root.val = min_node.val
        root.right = delete_node(root.right, min_node.val)

    return root


def search_bst(root: Optional[TreeNode], val: int) -> Optional[TreeNode]:
    """Search for value in BST."""
    while root and root.val != val:
        root = root.left if val < root.val else root.right
    return root


# Example usage
if __name__ == "__main__":
    bst = BST()
    for val in [8, 3, 10, 1, 6, 14, 4, 7, 13]:
        bst.insert(val)

    print(bst.search(6))   # TreeNode(6)
    print(bst.search(100)) # None

    bst.delete(3)  # Delete node with two children
```

### BST from Sorted Array

```python
def sorted_array_to_bst(nums: list) -> Optional[TreeNode]:
    """
    Convert sorted array to height-balanced BST.

    Time: O(n)
    Space: O(log n) for recursion
    """
    def helper(left: int, right: int) -> Optional[TreeNode]:
        if left > right:
            return None

        mid = (left + right) // 2
        node = TreeNode(nums[mid])
        node.left = helper(left, mid - 1)
        node.right = helper(mid + 1, right)
        return node

    return helper(0, len(nums) - 1)
```

## Common Patterns

### Pattern 1: BST Search with Modification
**When to use:** Need to find and update/insert

**Approach:**
1. Search using BST property
2. On match, perform operation
3. Return result

**Example problems:** Search in BST, insert into BST, delete from BST

### Pattern 2: Range Queries
**When to use:** Find all values in a range

**Approach:**
1. If current < low, only search right
2. If current > high, only search left
3. Otherwise, search both and include current if in range

**Example problems:** Range sum of BST, count nodes in range

### Pattern 3: BST to Sorted Collection
**When to use:** Need sorted data from BST

**Approach:**
1. Perform inorder traversal
2. Collect values in array/list

**Example problems:** BST to sorted array, kth smallest, BST iterator

### Pattern 4: Build Balanced BST
**When to use:** Create BST from sorted data

**Approach:**
1. Pick middle element as root
2. Recursively build left from left half
3. Recursively build right from right half

**Example problems:** Sorted array to BST, sorted list to BST

## Interview Tips

### Questions to Ask the Interviewer
- Are there duplicate values? How should they be handled?
- Should I use iterative or recursive approach?
- Is the tree guaranteed to be balanced?

### Common Mistakes to Avoid
- Not handling empty tree
- Incorrect comparison (< vs <=)
- Forgetting to update parent's reference on delete
- Not considering all three delete cases

### Optimization Opportunities
- Use iterative for space efficiency
- Early termination in range queries
- Consider self-balancing BST for guaranteed O(log n)

### What Interviewers Look For
- Clear understanding of BST property
- Proper handling of all edge cases
- Clean code structure
- Ability to explain complexity

## Corner Cases

- **Empty tree:** Return null/empty for search, create root for insert
- **Single node:** Root is also leaf
- **Duplicate values:** Clarify handling (usually go right or reject)
- **Delete root:** Handle specially
- **Skewed tree:** O(n) operations

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Search in a BST | Easy | [LeetCode 700](https://leetcode.com/problems/search-in-a-binary-search-tree) | Basic search |
| Insert into a BST | Medium | [LeetCode 701](https://leetcode.com/problems/insert-into-a-binary-search-tree) | Find insertion point |
| Delete Node in a BST | Medium | [LeetCode 450](https://leetcode.com/problems/delete-node-in-a-bst) | Three cases |
| Convert Sorted Array to BST | Easy | [LeetCode 108](https://leetcode.com/problems/convert-sorted-array-to-binary-search-tree) | Divide and conquer |
| Range Sum of BST | Easy | [LeetCode 938](https://leetcode.com/problems/range-sum-of-bst) | Prune search |

### Recommended Practice Order
1. Start with "Search in BST" to understand BST property
2. Move to "Insert into BST" for modification
3. Practice "Delete Node" for complex case handling

## Related Topics

- [Tree Basics](./01-tree-basics.md) - Tree fundamentals
- [BST Validation](./07-bst-validation.md) - Validate BST property
- [Tree Traversal: Inorder](./02-tree-traversal-inorder.md) - Sorted order from BST
- [AVL Tree](./14-avl-tree.md) - Self-balancing BST
- [Red-Black Tree](./15-red-black-tree.md) - Another balanced BST
