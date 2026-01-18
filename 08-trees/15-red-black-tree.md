# Red-Black Tree

## Overview

A Red-Black tree is a self-balancing Binary Search Tree where each node has an extra bit for color (red or black). The tree maintains balance through a set of properties that ensure no path is more than twice as long as any other, guaranteeing O(log n) operations.

Red-Black trees offer a more relaxed balance than AVL trees, resulting in fewer rotations during insertions and deletions. They're widely used in practice, including in Java's TreeMap, C++ STL map, and Linux kernel's scheduler.

In technical interviews, you're rarely asked to implement a full Red-Black tree, but understanding the properties, when to use them, and how they compare to AVL trees is often tested in system design and data structure discussions.

## Time and Space Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Search | O(log n) | O(1) |
| Insert | O(log n) | O(1) |
| Delete | O(log n) | O(1) |
| Rotation | O(1) | O(1) |
| Recoloring | O(1) | O(1) |

**Analysis:**
- Height is at most 2 × log₂(n + 1)
- Fewer rotations than AVL (at most 2 per insert, 3 per delete)
- Better for insert/delete-heavy workloads
- Slightly worse lookup than AVL

## Key Concepts

### Red-Black Properties

A valid Red-Black tree satisfies all five properties:

1. **Node Color**: Every node is either red or black
2. **Root Property**: The root is always black
3. **Leaf Property**: All NIL leaves are black
4. **Red Property**: Red nodes cannot have red children (no two reds in a row)
5. **Black Property**: Every path from root to NIL has the same number of black nodes (black-height)

```
        B:8                 B = Black, R = Red
       /   \
     R:3    R:10
    /   \      \
  B:1   B:6    B:14
       /  \    /
     R:4  R:7 R:12
```

### Black-Height

The **black-height** of a node is the number of black nodes on any path from that node to a leaf (not counting the node itself).

- Guarantees balance: longest path ≤ 2 × shortest path
- This is because red nodes must have black children

### Rotations and Recoloring

Balancing uses two operations:
1. **Rotations**: Same as AVL (left and right)
2. **Recoloring**: Changing node colors to maintain properties

Often recoloring alone is sufficient, reducing rotation count.

### Insert Cases

After BST insertion (new node is RED):

1. **Uncle is RED**: Recolor parent, uncle, grandparent
2. **Uncle is BLACK, triangle**: Rotate to line, then case 3
3. **Uncle is BLACK, line**: Rotate grandparent, recolor

### Delete Cases

More complex than insert, involving "double-black" concept when removing a black node.

## Implementation

```python
from typing import Optional
from enum import Enum


class Color(Enum):
    RED = 0
    BLACK = 1


class RBNode:
    """Red-Black tree node."""

    def __init__(self, val: int, color: Color = Color.RED):
        self.val = val
        self.color = color
        self.left: Optional[RBNode] = None
        self.right: Optional[RBNode] = None
        self.parent: Optional[RBNode] = None


class RedBlackTree:
    """
    Red-Black Tree implementation.

    Conceptual implementation focusing on insert with rebalancing.
    """

    def __init__(self):
        # Sentinel NIL node (all leaves point to this)
        self.NIL = RBNode(0, Color.BLACK)
        self.root = self.NIL

    def insert(self, val: int) -> None:
        """Insert value into Red-Black tree."""
        new_node = RBNode(val)
        new_node.left = self.NIL
        new_node.right = self.NIL

        # Standard BST insert
        parent = None
        current = self.root

        while current != self.NIL:
            parent = current
            if val < current.val:
                current = current.left
            else:
                current = current.right

        new_node.parent = parent

        if parent is None:
            self.root = new_node
        elif val < parent.val:
            parent.left = new_node
        else:
            parent.right = new_node

        # New node is RED by default
        new_node.color = Color.RED

        # Fix Red-Black properties
        self._fix_insert(new_node)

    def _fix_insert(self, node: RBNode) -> None:
        """
        Fix Red-Black tree after insertion.

        Handle violations where parent is also red.
        """
        while node.parent and node.parent.color == Color.RED:
            if node.parent == node.parent.parent.left:
                # Parent is left child
                uncle = node.parent.parent.right

                if uncle.color == Color.RED:
                    # Case 1: Uncle is red - recolor
                    node.parent.color = Color.BLACK
                    uncle.color = Color.BLACK
                    node.parent.parent.color = Color.RED
                    node = node.parent.parent
                else:
                    # Uncle is black
                    if node == node.parent.right:
                        # Case 2: Triangle - rotate to line
                        node = node.parent
                        self._left_rotate(node)

                    # Case 3: Line - rotate and recolor
                    node.parent.color = Color.BLACK
                    node.parent.parent.color = Color.RED
                    self._right_rotate(node.parent.parent)
            else:
                # Mirror: Parent is right child
                uncle = node.parent.parent.left

                if uncle.color == Color.RED:
                    node.parent.color = Color.BLACK
                    uncle.color = Color.BLACK
                    node.parent.parent.color = Color.RED
                    node = node.parent.parent
                else:
                    if node == node.parent.left:
                        node = node.parent
                        self._right_rotate(node)

                    node.parent.color = Color.BLACK
                    node.parent.parent.color = Color.RED
                    self._left_rotate(node.parent.parent)

        # Ensure root is black
        self.root.color = Color.BLACK

    def _left_rotate(self, x: RBNode) -> None:
        """
        Left rotation.

            x                y
           / \              / \
          a   y    →       x   c
             / \          / \
            b   c        a   b
        """
        y = x.right
        x.right = y.left

        if y.left != self.NIL:
            y.left.parent = x

        y.parent = x.parent

        if x.parent is None:
            self.root = y
        elif x == x.parent.left:
            x.parent.left = y
        else:
            x.parent.right = y

        y.left = x
        x.parent = y

    def _right_rotate(self, y: RBNode) -> None:
        """
        Right rotation.

              y              x
             / \            / \
            x   c   →      a   y
           / \                / \
          a   b              b   c
        """
        x = y.left
        y.left = x.right

        if x.right != self.NIL:
            x.right.parent = y

        x.parent = y.parent

        if y.parent is None:
            self.root = x
        elif y == y.parent.right:
            y.parent.right = x
        else:
            y.parent.left = x

        x.right = y
        y.parent = x

    def search(self, val: int) -> bool:
        """Search for value in tree."""
        current = self.root
        while current != self.NIL:
            if val == current.val:
                return True
            elif val < current.val:
                current = current.left
            else:
                current = current.right
        return False

    def inorder(self) -> list:
        """Return values in sorted order."""
        result = []

        def traverse(node: RBNode) -> None:
            if node != self.NIL:
                traverse(node.left)
                result.append((node.val, 'R' if node.color == Color.RED else 'B'))
                traverse(node.right)

        traverse(self.root)
        return result


# Example usage
if __name__ == "__main__":
    rbt = RedBlackTree()

    for val in [7, 3, 18, 10, 22, 8, 11, 26, 2, 6]:
        rbt.insert(val)

    print("Inorder (value, color):", rbt.inorder())
    print(f"Root: {rbt.root.val} ({rbt.root.color.name})")
    print(f"Search 10: {rbt.search(10)}")
    print(f"Search 15: {rbt.search(15)}")
```

### Verification Functions

```python
def verify_red_black(tree: RedBlackTree) -> bool:
    """
    Verify all Red-Black properties hold.
    """
    # Property 2: Root is black
    if tree.root != tree.NIL and tree.root.color != Color.BLACK:
        return False

    def check_properties(node: RBNode) -> int:
        """
        Check properties 4 and 5, return black-height or -1 if invalid.
        """
        if node == tree.NIL:
            return 1  # NIL nodes are black

        # Property 4: Red nodes have black children
        if node.color == Color.RED:
            if (node.left != tree.NIL and node.left.color == Color.RED) or \
               (node.right != tree.NIL and node.right.color == Color.RED):
                return -1

        left_bh = check_properties(node.left)
        right_bh = check_properties(node.right)

        if left_bh == -1 or right_bh == -1:
            return -1

        # Property 5: Equal black-height
        if left_bh != right_bh:
            return -1

        return left_bh + (1 if node.color == Color.BLACK else 0)

    return check_properties(tree.root) != -1


def get_black_height(tree: RedBlackTree) -> int:
    """Get black-height of the tree."""
    height = 0
    node = tree.root
    while node != tree.NIL:
        if node.color == Color.BLACK:
            height += 1
        node = node.left
    return height
```

## Common Patterns

### Pattern 1: Color Flip (Recoloring)
**When to use:** Uncle is red

**Approach:**
1. Change parent and uncle to black
2. Change grandparent to red
3. Move up to grandparent and repeat

### Pattern 2: Single Rotation
**When to use:** Uncle is black, nodes form a line

**Approach:**
1. Rotate grandparent
2. Swap colors of parent and grandparent

### Pattern 3: Double Rotation
**When to use:** Uncle is black, nodes form a triangle

**Approach:**
1. First rotate to form a line
2. Then apply single rotation case

## Interview Tips

### Questions to Ask the Interviewer
- Should I implement full Red-Black or explain conceptually?
- Is this about choosing data structure for a use case?
- Do I need to handle deletions?

### Common Mistakes to Avoid
- Forgetting to recolor root to black
- Not handling NIL sentinel correctly
- Mixing up uncle on left vs right side
- Incorrect parent pointer updates

### Key Comparisons: AVL vs Red-Black

| Aspect | AVL | Red-Black |
|--------|-----|-----------|
| Balance strictness | Strict (|BF| ≤ 1) | Relaxed |
| Max height | 1.44 log n | 2 log n |
| Rotations per insert | Up to 2 | Up to 2 |
| Rotations per delete | Up to log n | Up to 3 |
| Lookup speed | Slightly faster | Slightly slower |
| Best for | Lookup-heavy | Insert/delete-heavy |

### Real-World Usage

- **Java TreeMap/TreeSet**: Red-Black tree
- **C++ std::map/set**: Red-Black tree
- **Linux kernel**: Scheduler, memory management
- **Databases**: PostgreSQL uses Red-Black for some indexes

## Corner Cases

- **Empty tree:** First insert becomes black root
- **Root becomes red:** Must recolor to black
- **Consecutive insertions:** May cascade recoloring
- **Delete black leaf:** Triggers complex fixup

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Balanced Binary Tree | Easy | [LeetCode 110](https://leetcode.com/problems/balanced-binary-tree) | Balance concept |
| My Calendar I | Medium | [LeetCode 729](https://leetcode.com/problems/my-calendar-i) | Interval BST |
| Data Stream as Disjoint Intervals | Hard | [LeetCode 352](https://leetcode.com/problems/data-stream-as-disjoint-intervals) | Ordered structure |

### Study Approach
1. Understand the 5 properties thoroughly
2. Trace insert cases on paper
3. Implement insert with fixup
4. Study delete conceptually (complex)

## Related Topics

- [Binary Search Tree](./06-binary-search-tree.md) - Base structure
- [AVL Tree](./14-avl-tree.md) - Alternative self-balancing
- [Balanced Trees Intro](./13-balanced-trees-intro.md) - Balance concepts
- [Tree Basics](./01-tree-basics.md) - Tree fundamentals
