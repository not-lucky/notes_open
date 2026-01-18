# Tree Construction Problems

## Overview

Tree construction problems involve building binary trees based on specific rules or properties. Unlike reconstruction from traversals, these problems define construction criteria like "root is maximum" or "build from specific patterns." They test divide-and-conquer thinking and understanding of tree properties.

Construction problems often have optimal solutions using stacks or divide-and-conquer. Understanding when to use each approach and optimizing from O(n²) to O(n) is valuable interview knowledge.

In technical interviews, these problems test algorithmic thinking beyond basic tree operations. They often have elegant solutions that demonstrate mastery of data structures like monotonic stacks.

## Time and Space Complexity

| Problem | Naive | Optimized | Space |
|---------|-------|-----------|-------|
| Maximum Binary Tree | O(n²) | O(n) stack | O(n) |
| Build from Descriptions | O(n) | O(n) | O(n) |
| Special BST Construction | O(n log n) | O(n) | O(n) |

**Analysis:**
- Naive divide-and-conquer is O(n²) due to repeated max-finding
- Monotonic stack can optimize to O(n)
- Space is typically O(n) for the result tree

## Key Concepts

### Maximum Binary Tree

Build tree where root is maximum element, left subtree from elements before max, right subtree from elements after.

```
Array: [3, 2, 1, 6, 0, 5]

       6
      / \
     3   5
      \  /
       2 0
        \
         1
```

### Monotonic Stack Optimization

For maximum binary tree, use a decreasing stack:
- When pushing larger element, pop smaller and make them left children
- Remaining stack elements become right path

### Cartesian Tree

A Cartesian tree satisfies:
1. BST property for indices (inorder = original order)
2. Heap property for values (parent ≥ or ≤ children)

Maximum binary tree is a specific Cartesian tree (max-heap).

## Implementation

```python
from typing import Optional, List
from collections import defaultdict


class TreeNode:
    def __init__(self, val: int = 0, left: 'TreeNode' = None, right: 'TreeNode' = None):
        self.val = val
        self.left = left
        self.right = right


def construct_maximum_binary_tree(nums: List[int]) -> Optional[TreeNode]:
    """
    Construct Maximum Binary Tree (naive O(n²) approach).

    Root = maximum element
    Left subtree = elements before max
    Right subtree = elements after max

    Time: O(n²) worst case
    Space: O(n) for recursion
    """
    def build(left: int, right: int) -> Optional[TreeNode]:
        if left > right:
            return None

        # Find maximum in range
        max_idx = left
        for i in range(left + 1, right + 1):
            if nums[i] > nums[max_idx]:
                max_idx = i

        root = TreeNode(nums[max_idx])
        root.left = build(left, max_idx - 1)
        root.right = build(max_idx + 1, right)

        return root

    return build(0, len(nums) - 1)


def construct_maximum_binary_tree_optimized(nums: List[int]) -> Optional[TreeNode]:
    """
    Construct Maximum Binary Tree using monotonic stack - O(n).

    Key insight: Use a decreasing stack.
    When we see a larger number, all smaller numbers in stack
    become left children of the new node.

    Time: O(n)
    Space: O(n)
    """
    if not nums:
        return None

    stack = []  # Decreasing stack of nodes

    for num in nums:
        node = TreeNode(num)

        # Pop all smaller elements - they become left subtree
        while stack and stack[-1].val < num:
            node.left = stack.pop()

        # Current node becomes right child of stack top (if exists)
        if stack:
            stack[-1].right = node

        stack.append(node)

    # First element in stack is the root (largest seen first)
    return stack[0]


# Example usage
if __name__ == "__main__":
    nums = [3, 2, 1, 6, 0, 5]

    tree1 = construct_maximum_binary_tree(nums)
    tree2 = construct_maximum_binary_tree_optimized(nums)

    # Both produce:
    #       6
    #      / \
    #     3   5
    #      \  /
    #       2 0
    #        \
    #         1
    print(f"Root: {tree1.val}")  # 6
```

### Build Tree from Descriptions

```python
def create_binary_tree(descriptions: List[List[int]]) -> Optional[TreeNode]:
    """
    Create binary tree from [parent, child, isLeft] descriptions.

    Time: O(n)
    Space: O(n)
    """
    nodes = {}
    children = set()

    for parent_val, child_val, is_left in descriptions:
        # Create nodes if they don't exist
        if parent_val not in nodes:
            nodes[parent_val] = TreeNode(parent_val)
        if child_val not in nodes:
            nodes[child_val] = TreeNode(child_val)

        parent = nodes[parent_val]
        child = nodes[child_val]

        if is_left:
            parent.left = child
        else:
            parent.right = child

        children.add(child_val)

    # Root is the node that's never a child
    for val in nodes:
        if val not in children:
            return nodes[val]

    return None


def create_binary_tree_from_string(s: str) -> Optional[TreeNode]:
    """
    Create binary tree from string like "4(2(3)(1))(6(5))".

    Format: root(left)(right)

    Time: O(n)
    Space: O(n)
    """
    if not s:
        return None

    def build(index: int) -> tuple:
        if index >= len(s):
            return None, index

        # Parse number (may be negative)
        start = index
        if s[index] == '-':
            index += 1
        while index < len(s) and s[index].isdigit():
            index += 1

        node = TreeNode(int(s[start:index]))

        # Parse left child if exists
        if index < len(s) and s[index] == '(':
            index += 1  # Skip '('
            node.left, index = build(index)
            index += 1  # Skip ')'

        # Parse right child if exists
        if index < len(s) and s[index] == '(':
            index += 1
            node.right, index = build(index)
            index += 1

        return node, index

    return build(0)[0]
```

### Maximum Sum BST

```python
def max_sum_bst(root: Optional[TreeNode]) -> int:
    """
    Find maximum sum of a valid BST subtree.

    Time: O(n)
    Space: O(h)
    """
    max_sum = [0]

    def dfs(node: Optional[TreeNode]) -> tuple:
        """
        Returns (is_bst, min_val, max_val, sum) for subtree.
        """
        if not node:
            return True, float('inf'), float('-inf'), 0

        left_bst, left_min, left_max, left_sum = dfs(node.left)
        right_bst, right_min, right_max, right_sum = dfs(node.right)

        # Check if current subtree is valid BST
        if left_bst and right_bst and left_max < node.val < right_min:
            subtree_sum = left_sum + right_sum + node.val
            max_sum[0] = max(max_sum[0], subtree_sum)
            return True, min(left_min, node.val), max(right_max, node.val), subtree_sum

        return False, 0, 0, 0

    dfs(root)
    return max_sum[0]
```

### Insert into Maximum Binary Tree

```python
def insert_into_max_tree(root: Optional[TreeNode], val: int) -> Optional[TreeNode]:
    """
    Insert value into maximum binary tree.

    If val is larger than root, it becomes new root.
    Otherwise, insert into right subtree (maintaining array order).

    Time: O(h)
    Space: O(h)
    """
    if not root or val > root.val:
        new_root = TreeNode(val)
        new_root.left = root
        return new_root

    root.right = insert_into_max_tree(root.right, val)
    return root
```

### Build Complete Binary Tree

```python
def build_complete_tree(values: List[int]) -> Optional[TreeNode]:
    """
    Build complete binary tree from array (level-order).

    Time: O(n)
    Space: O(n)
    """
    if not values:
        return None

    nodes = [TreeNode(val) if val is not None else None for val in values]

    for i in range(len(nodes)):
        if nodes[i]:
            left_idx = 2 * i + 1
            right_idx = 2 * i + 2

            if left_idx < len(nodes):
                nodes[i].left = nodes[left_idx]
            if right_idx < len(nodes):
                nodes[i].right = nodes[right_idx]

    return nodes[0]


def count_complete_tree_nodes(root: Optional[TreeNode]) -> int:
    """
    Count nodes in complete binary tree - O(log²n).

    Uses the property that one subtree is always perfect.

    Time: O(log²n)
    Space: O(log n)
    """
    if not root:
        return 0

    def get_height(node: TreeNode, go_left: bool) -> int:
        height = 0
        while node:
            height += 1
            node = node.left if go_left else node.right
        return height

    left_height = get_height(root, True)
    right_height = get_height(root, False)

    if left_height == right_height:
        # Perfect tree
        return (1 << left_height) - 1

    # One side is perfect, recurse on the other
    return 1 + count_complete_tree_nodes(root.left) + count_complete_tree_nodes(root.right)
```

## Common Patterns

### Pattern 1: Divide and Conquer
**When to use:** Build tree with some "pivot" element

**Approach:**
1. Find pivot (max, median, etc.)
2. Build left subtree from left portion
3. Build right subtree from right portion

**Example problems:** Maximum binary tree, BST from sorted array

### Pattern 2: Monotonic Stack
**When to use:** Optimize divide-and-conquer when looking for next greater/smaller

**Approach:**
1. Maintain stack with ordering property
2. Pop and link when property violated
3. Push new element

**Example problems:** Maximum binary tree, Cartesian tree

### Pattern 3: Parent-Child Linking
**When to use:** Build from edge descriptions

**Approach:**
1. Create all nodes first
2. Link parent-child relationships
3. Find root (node with no parent)

**Example problems:** Build from descriptions

### Pattern 4: Sequential Construction
**When to use:** Build tree while processing sequence

**Approach:**
1. Process elements one by one
2. Insert maintaining property
3. Use stack/pointer for efficiency

**Example problems:** Insert into max tree, build BST

## Interview Tips

### Questions to Ask the Interviewer
- What property should the tree satisfy?
- Is the input guaranteed to be valid?
- What's the expected size (affects approach)?

### Common Mistakes to Avoid
- Not considering O(n) stack optimization
- Incorrect indexing in divide-and-conquer
- Forgetting edge cases (empty input, single element)
- Not handling negative numbers

### Optimization Opportunities
- Monotonic stack for max/min finding
- Precompute sparse table for range queries
- Use height properties for complete trees

### What Interviewers Look For
- Recognition of divide-and-conquer pattern
- Knowledge of stack optimization
- Clean recursive implementation
- Complexity analysis

## Corner Cases

- **Empty input:** Return None
- **Single element:** Return single node
- **All same values:** Depends on tie-breaking
- **Sorted input:** May create skewed tree
- **Negative values:** Handle in comparisons

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Maximum Binary Tree | Medium | [LeetCode 654](https://leetcode.com/problems/maximum-binary-tree) | Classic construction |
| Maximum Binary Tree II | Medium | [LeetCode 998](https://leetcode.com/problems/maximum-binary-tree-ii) | Insert into existing |
| Create Binary Tree From Descriptions | Medium | [LeetCode 2196](https://leetcode.com/problems/create-binary-tree-from-descriptions) | From edges |
| Construct String from Binary Tree | Easy | [LeetCode 606](https://leetcode.com/problems/construct-string-from-binary-tree) | Reverse of construction |
| Maximum Sum BST in Binary Tree | Hard | [LeetCode 1373](https://leetcode.com/problems/maximum-sum-bst-in-binary-tree) | Combine BST check + sum |

### Recommended Practice Order
1. Start with "Maximum Binary Tree" (naive approach)
2. Learn stack optimization
3. Practice variations like insert and descriptions

## Related Topics

- [Tree Construction](./08-tree-construction.md) - From traversals
- [Binary Search Tree](./06-binary-search-tree.md) - BST construction
- [Stacks](../06-stacks/README.md) - Monotonic stack
- [Tree Basics](./01-tree-basics.md) - Tree fundamentals
