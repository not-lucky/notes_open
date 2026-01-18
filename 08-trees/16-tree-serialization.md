# Tree Serialization

## Overview

Tree serialization is the process of converting a tree data structure into a format (usually a string or array) that can be stored or transmitted. Deserialization reconstructs the original tree from this format. This is essential for persisting trees, sending them over networks, or comparing tree structures.

Serialization must encode both the structure and values of the tree. Common approaches use special markers for null nodes to preserve the tree's shape. The choice of traversal order and encoding format affects simplicity and efficiency.

In technical interviews, tree serialization is a popular medium-to-hard problem that tests understanding of tree traversals, recursive thinking, and careful handling of edge cases.

## Time and Space Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Serialize | O(n) | O(n) |
| Deserialize | O(n) | O(n) |

**Analysis:**
- Must visit all n nodes during serialization
- String/array output is O(n) size
- Deserialization rebuilds n nodes
- BFS approach uses O(w) queue space where w is max width

## Key Concepts

### Serialization Requirements

A valid serialization must:
1. Encode all node values
2. Preserve tree structure
3. Handle null children explicitly
4. Be uniquely deserializable

### Common Formats

**Preorder with null markers:**
```
    1
   / \
  2   3
     / \
    4   5

Serialized: "1,2,#,#,3,4,#,#,5,#,#"
```

**Level-order (BFS):**
```
Serialized: "1,2,3,#,#,4,5"
(nulls at end often omitted)
```

**Parenthesis notation:**
```
Serialized: "1(2()())(3(4()())(5()()))"
```

### Why Preorder Works Well

Preorder (Root-Left-Right) with null markers is popular because:
1. Root comes first, making reconstruction natural
2. Left subtree is completely described before right
3. Null markers precisely define structure

### Handling Edge Cases

- **Negative values**: Use delimiter to separate values
- **Multi-digit values**: Use comma or space delimiter
- **Special characters in values**: Consider escaping

## Implementation

```python
from typing import Optional, List
from collections import deque


class TreeNode:
    def __init__(self, val: int = 0, left: 'TreeNode' = None, right: 'TreeNode' = None):
        self.val = val
        self.left = left
        self.right = right


class Codec:
    """
    Codec for serializing and deserializing binary trees.

    Uses preorder traversal with '#' as null marker.
    """

    def serialize(self, root: Optional[TreeNode]) -> str:
        """
        Encode tree to a single string.

        Uses preorder (Root-Left-Right) with '#' for null nodes.

        Args:
            root: Root of binary tree

        Returns:
            Serialized string representation

        Time: O(n)
        Space: O(n)

        Example:
            >>> codec.serialize(root)
            "1,2,#,#,3,4,#,#,5,#,#"
        """
        result = []

        def preorder(node: Optional[TreeNode]) -> None:
            if not node:
                result.append('#')
                return

            result.append(str(node.val))
            preorder(node.left)
            preorder(node.right)

        preorder(root)
        return ','.join(result)

    def deserialize(self, data: str) -> Optional[TreeNode]:
        """
        Decode string back to tree.

        Args:
            data: Serialized string from serialize()

        Returns:
            Root of reconstructed tree

        Time: O(n)
        Space: O(n)
        """
        if not data:
            return None

        values = iter(data.split(','))

        def build() -> Optional[TreeNode]:
            val = next(values)
            if val == '#':
                return None

            node = TreeNode(int(val))
            node.left = build()
            node.right = build()
            return node

        return build()


class CodecBFS:
    """
    Alternative codec using level-order (BFS) serialization.
    """

    def serialize(self, root: Optional[TreeNode]) -> str:
        """
        Serialize using level-order traversal.

        Example:
            >>> codec.serialize(root)
            "1,2,3,#,#,4,5"
        """
        if not root:
            return ""

        result = []
        queue = deque([root])

        while queue:
            node = queue.popleft()
            if node:
                result.append(str(node.val))
                queue.append(node.left)
                queue.append(node.right)
            else:
                result.append('#')

        # Remove trailing nulls (optional optimization)
        while result and result[-1] == '#':
            result.pop()

        return ','.join(result)

    def deserialize(self, data: str) -> Optional[TreeNode]:
        """
        Deserialize level-order format.
        """
        if not data:
            return None

        values = data.split(',')
        root = TreeNode(int(values[0]))
        queue = deque([root])
        i = 1

        while queue and i < len(values):
            node = queue.popleft()

            # Left child
            if i < len(values) and values[i] != '#':
                node.left = TreeNode(int(values[i]))
                queue.append(node.left)
            i += 1

            # Right child
            if i < len(values) and values[i] != '#':
                node.right = TreeNode(int(values[i]))
                queue.append(node.right)
            i += 1

        return root


# Example usage
if __name__ == "__main__":
    #       1
    #      / \
    #     2   3
    #        / \
    #       4   5
    root = TreeNode(1)
    root.left = TreeNode(2)
    root.right = TreeNode(3)
    root.right.left = TreeNode(4)
    root.right.right = TreeNode(5)

    codec = Codec()
    serialized = codec.serialize(root)
    print(f"Serialized (preorder): {serialized}")
    # "1,2,#,#,3,4,#,#,5,#,#"

    deserialized = codec.deserialize(serialized)
    # Tree is reconstructed

    codec_bfs = CodecBFS()
    serialized_bfs = codec_bfs.serialize(root)
    print(f"Serialized (BFS): {serialized_bfs}")
    # "1,2,3,#,#,4,5"
```

### BST Serialization (Optimized)

```python
class CodecBST:
    """
    Optimized codec for Binary Search Trees.

    BST property allows reconstruction without null markers,
    using bounds to determine structure.
    """

    def serialize(self, root: Optional[TreeNode]) -> str:
        """
        Serialize BST using preorder (no null markers needed).

        Time: O(n)
        Space: O(n)
        """
        result = []

        def preorder(node: Optional[TreeNode]) -> None:
            if node:
                result.append(str(node.val))
                preorder(node.left)
                preorder(node.right)

        preorder(root)
        return ','.join(result)

    def deserialize(self, data: str) -> Optional[TreeNode]:
        """
        Deserialize BST using bounds to determine structure.

        Time: O(n)
        Space: O(n)
        """
        if not data:
            return None

        values = [int(x) for x in data.split(',')]
        self.index = 0

        def build(min_val: float, max_val: float) -> Optional[TreeNode]:
            if self.index >= len(values):
                return None

            val = values[self.index]
            if val < min_val or val > max_val:
                return None

            self.index += 1
            node = TreeNode(val)
            node.left = build(min_val, val)
            node.right = build(val, max_val)
            return node

        return build(float('-inf'), float('inf'))
```

### N-ary Tree Serialization

```python
class NaryNode:
    def __init__(self, val: int = 0, children: list = None):
        self.val = val
        self.children = children if children else []


class CodecNary:
    """
    Codec for N-ary trees.
    """

    def serialize(self, root: Optional[NaryNode]) -> str:
        """
        Format: val,num_children,child1,child2,...

        Example: 1 with children [3,2,4] where 3 has children [5,6]
        "1,3,3,2,5,0,6,0,2,0,4,0"
        """
        if not root:
            return ""

        result = []

        def preorder(node: NaryNode) -> None:
            result.append(str(node.val))
            result.append(str(len(node.children)))
            for child in node.children:
                preorder(child)

        preorder(root)
        return ','.join(result)

    def deserialize(self, data: str) -> Optional[NaryNode]:
        if not data:
            return None

        values = iter(data.split(','))

        def build() -> NaryNode:
            val = int(next(values))
            num_children = int(next(values))

            node = NaryNode(val)
            for _ in range(num_children):
                node.children.append(build())

            return node

        return build()
```

## Common Patterns

### Pattern 1: Preorder with Null Markers
**When to use:** General binary tree serialization

**Approach:**
1. Traverse preorder
2. Append value or '#' for null
3. Deserialize by consuming in order

**Example problems:** Serialize/deserialize binary tree

### Pattern 2: Level Order (BFS)
**When to use:** When level structure matters

**Approach:**
1. BFS traversal with queue
2. Include nulls for missing children
3. Reconstruct level by level

**Example problems:** Serialize with level info

### Pattern 3: BST Optimized
**When to use:** Serializing BSTs

**Approach:**
1. Preorder without null markers
2. Use BST property for reconstruction
3. Bounds determine where values go

**Example problems:** Serialize BST

### Pattern 4: Parenthesis Encoding
**When to use:** When human readability matters

**Approach:**
1. Format: "val(left)(right)"
2. Parse matching parentheses
3. Recursive reconstruction

**Example problems:** Construct from string

## Interview Tips

### Questions to Ask the Interviewer
- Is it a BST or general binary tree?
- What format should the serialized data be?
- Are there constraints on node values?

### Common Mistakes to Avoid
- Forgetting null markers (can't reconstruct)
- Not handling negative numbers with delimiter
- Using space as delimiter with string values
- Not handling empty tree case

### Optimization Opportunities
- BST: skip null markers
- Trim trailing nulls in BFS
- Use binary encoding instead of string for space

### What Interviewers Look For
- Understanding of why null markers are needed
- Clean recursive solution
- Proper use of iterator for deserialization
- Handling of edge cases

## Corner Cases

- **Empty tree:** Return "" or "null"
- **Single node:** "1,#,#" or "1"
- **All left children:** Many trailing '#' in BFS
- **Negative values:** Ensure delimiter doesn't confuse
- **Large values:** Multi-digit handling

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Serialize and Deserialize Binary Tree | Hard | [LeetCode 297](https://leetcode.com/problems/serialize-and-deserialize-binary-tree) | Classic problem |
| Serialize and Deserialize BST | Medium | [LeetCode 449](https://leetcode.com/problems/serialize-and-deserialize-bst) | Use BST property |
| Serialize and Deserialize N-ary Tree | Hard | [LeetCode 428](https://leetcode.com/problems/serialize-and-deserialize-n-ary-tree) | Variable children |
| Construct Binary Tree from String | Medium | [LeetCode 536](https://leetcode.com/problems/construct-binary-tree-from-string) | Parenthesis format |
| Verify Preorder Serialization | Medium | [LeetCode 331](https://leetcode.com/problems/verify-preorder-serialization-of-a-binary-tree) | Validate without building |

### Recommended Practice Order
1. Start with general "Serialize Binary Tree"
2. Move to BST variant for optimization
3. Practice N-ary for extension

## Related Topics

- [Tree Basics](./01-tree-basics.md) - Tree fundamentals
- [Tree Traversal: Preorder](./03-tree-traversal-preorder.md) - Preorder for serialization
- [Level Order Traversal](./05-level-order-traversal.md) - BFS approach
- [Tree Construction](./08-tree-construction.md) - Related reconstruction
- [Subtree Problems](./12-subtree-problems.md) - Uses serialization
