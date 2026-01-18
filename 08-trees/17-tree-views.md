# Tree Views

## Overview

Tree views are different perspectives of a binary tree when viewed from various directions: left, right, top, and bottom. Each view shows specific nodes that would be visible from that vantage point. These problems combine traversal techniques with position tracking.

Tree view problems test understanding of level-order traversal, horizontal distance concepts, and careful tracking of which nodes are "visible" from each perspective. They're practical in scenarios like visualization and user interface design.

In technical interviews, tree view problems are moderately common and often appear as follow-ups to basic traversal questions. They require combining BFS/DFS with additional state management.

## Time and Space Complexity

| View Type | Time | Space |
|-----------|------|-------|
| Left View | O(n) | O(h) DFS, O(w) BFS |
| Right View | O(n) | O(h) DFS, O(w) BFS |
| Top View | O(n) | O(w) |
| Bottom View | O(n) | O(w) |

*n = nodes, h = height, w = width*

**Analysis:**
- All views require visiting nodes
- Horizontal distance tracking needs O(w) space
- DFS uses O(h) for recursion, BFS uses O(w) for queue

## Key Concepts

### Left and Right Views

**Left View**: First node visible at each level (leftmost)
**Right View**: Last node visible at each level (rightmost)

```
        1
       / \
      2   3
     /   / \
    4   5   6

Left View:  [1, 2, 4]
Right View: [1, 3, 6]
```

### Horizontal Distance

For top and bottom views, we track **horizontal distance (HD)** from root:
- Root has HD = 0
- Left child: parent's HD - 1
- Right child: parent's HD + 1

```
HD:   -2  -1   0   1   2
           1 (HD=0)
          / \
    (HD=-1)2   3(HD=1)
        /   / \
  (HD=-2)4  5   6(HD=2)
           (HD=0)
```

### Top and Bottom Views

**Top View**: First node seen at each horizontal distance
**Bottom View**: Last node seen at each horizontal distance

```
Top View:    [4, 2, 1, 3, 6]
Bottom View: [4, 2, 5, 3, 6]
             (5 replaces 1 at HD=0)
```

## Implementation

```python
from typing import Optional, List
from collections import deque, defaultdict


class TreeNode:
    def __init__(self, val: int = 0, left: 'TreeNode' = None, right: 'TreeNode' = None):
        self.val = val
        self.left = left
        self.right = right


def left_view(root: Optional[TreeNode]) -> List[int]:
    """
    Return nodes visible from the left side.

    First node at each level is visible.

    Time: O(n)
    Space: O(h) for DFS recursion
    """
    result = []
    max_level = [-1]  # Track deepest level seen

    def dfs(node: Optional[TreeNode], level: int) -> None:
        if not node:
            return

        # First node at this level
        if level > max_level[0]:
            result.append(node.val)
            max_level[0] = level

        # Visit left first for left view
        dfs(node.left, level + 1)
        dfs(node.right, level + 1)

    dfs(root, 0)
    return result


def left_view_bfs(root: Optional[TreeNode]) -> List[int]:
    """
    Left view using BFS - first node of each level.

    Time: O(n)
    Space: O(w)
    """
    if not root:
        return []

    result = []
    queue = deque([root])

    while queue:
        level_size = len(queue)

        for i in range(level_size):
            node = queue.popleft()

            # First node of level is visible from left
            if i == 0:
                result.append(node.val)

            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)

    return result


def right_view(root: Optional[TreeNode]) -> List[int]:
    """
    Return nodes visible from the right side.

    Last node at each level is visible.

    Time: O(n)
    Space: O(h) for DFS
    """
    result = []
    max_level = [-1]

    def dfs(node: Optional[TreeNode], level: int) -> None:
        if not node:
            return

        # First node at this level (visiting right first)
        if level > max_level[0]:
            result.append(node.val)
            max_level[0] = level

        # Visit right first for right view
        dfs(node.right, level + 1)
        dfs(node.left, level + 1)

    dfs(root, 0)
    return result


def right_view_bfs(root: Optional[TreeNode]) -> List[int]:
    """
    Right view using BFS - last node of each level.

    Time: O(n)
    Space: O(w)
    """
    if not root:
        return []

    result = []
    queue = deque([root])

    while queue:
        level_size = len(queue)

        for i in range(level_size):
            node = queue.popleft()

            # Last node of level is visible from right
            if i == level_size - 1:
                result.append(node.val)

            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)

    return result


# Example usage
if __name__ == "__main__":
    #       1
    #      / \
    #     2   3
    #    /   / \
    #   4   5   6
    root = TreeNode(1)
    root.left = TreeNode(2)
    root.right = TreeNode(3)
    root.left.left = TreeNode(4)
    root.right.left = TreeNode(5)
    root.right.right = TreeNode(6)

    print(f"Left view: {left_view(root)}")    # [1, 2, 4]
    print(f"Right view: {right_view(root)}")  # [1, 3, 6]
```

### Top and Bottom Views

```python
def top_view(root: Optional[TreeNode]) -> List[int]:
    """
    Return nodes visible from the top.

    First node seen at each horizontal distance.

    Time: O(n)
    Space: O(w)
    """
    if not root:
        return []

    # Map: horizontal distance -> (first node value)
    hd_map = {}
    min_hd = max_hd = 0

    # BFS with (node, horizontal_distance)
    queue = deque([(root, 0)])

    while queue:
        node, hd = queue.popleft()

        # First node at this HD
        if hd not in hd_map:
            hd_map[hd] = node.val
            min_hd = min(min_hd, hd)
            max_hd = max(max_hd, hd)

        if node.left:
            queue.append((node.left, hd - 1))
        if node.right:
            queue.append((node.right, hd + 1))

    # Return in order from left to right
    return [hd_map[hd] for hd in range(min_hd, max_hd + 1)]


def bottom_view(root: Optional[TreeNode]) -> List[int]:
    """
    Return nodes visible from the bottom.

    Last node seen at each horizontal distance.

    Time: O(n)
    Space: O(w)
    """
    if not root:
        return []

    # Map: horizontal distance -> last node value
    hd_map = {}
    min_hd = max_hd = 0

    queue = deque([(root, 0)])

    while queue:
        node, hd = queue.popleft()

        # Always update (last node wins)
        hd_map[hd] = node.val
        min_hd = min(min_hd, hd)
        max_hd = max(max_hd, hd)

        if node.left:
            queue.append((node.left, hd - 1))
        if node.right:
            queue.append((node.right, hd + 1))

    return [hd_map[hd] for hd in range(min_hd, max_hd + 1)]


def vertical_order(root: Optional[TreeNode]) -> List[List[int]]:
    """
    Return nodes in vertical order (column by column).

    Useful for both top/bottom view and general column traversal.

    Time: O(n)
    Space: O(n)
    """
    if not root:
        return []

    # Map: horizontal distance -> list of (level, value)
    columns = defaultdict(list)
    min_hd = max_hd = 0

    queue = deque([(root, 0, 0)])  # (node, hd, level)

    while queue:
        node, hd, level = queue.popleft()

        columns[hd].append((level, node.val))
        min_hd = min(min_hd, hd)
        max_hd = max(max_hd, hd)

        if node.left:
            queue.append((node.left, hd - 1, level + 1))
        if node.right:
            queue.append((node.right, hd + 1, level + 1))

    result = []
    for hd in range(min_hd, max_hd + 1):
        # Sort by level, then by value if same level
        column = columns[hd]
        column.sort(key=lambda x: (x[0], x[1]))
        result.append([val for _, val in column])

    return result
```

### Boundary Traversal

```python
def boundary_of_binary_tree(root: Optional[TreeNode]) -> List[int]:
    """
    Return boundary of tree (left boundary + leaves + right boundary).

    Time: O(n)
    Space: O(n)
    """
    if not root:
        return []

    result = [root.val]

    def add_left_boundary(node: Optional[TreeNode]) -> None:
        """Add left boundary (excluding leaves)."""
        if not node or (not node.left and not node.right):
            return

        result.append(node.val)

        if node.left:
            add_left_boundary(node.left)
        else:
            add_left_boundary(node.right)

    def add_leaves(node: Optional[TreeNode]) -> None:
        """Add all leaves."""
        if not node:
            return

        if not node.left and not node.right:
            result.append(node.val)
            return

        add_leaves(node.left)
        add_leaves(node.right)

    def add_right_boundary(node: Optional[TreeNode]) -> None:
        """Add right boundary in reverse (excluding leaves)."""
        if not node or (not node.left and not node.right):
            return

        if node.right:
            add_right_boundary(node.right)
        else:
            add_right_boundary(node.left)

        result.append(node.val)  # Add after recursion for reverse order

    if root.left or root.right:  # Root is not the only node
        add_left_boundary(root.left)
        add_leaves(root.left)
        add_leaves(root.right)
        add_right_boundary(root.right)

    return result
```

## Common Patterns

### Pattern 1: Level-Based Selection
**When to use:** Left or right view

**Approach:**
1. Track level during traversal
2. Take first (left) or last (right) at each level
3. DFS or BFS both work

**Example problems:** Right side view, left side view

### Pattern 2: Horizontal Distance Tracking
**When to use:** Top or bottom view

**Approach:**
1. Assign HD to each node
2. Track first (top) or last (bottom) at each HD
3. BFS ensures level order for ties

**Example problems:** Top view, bottom view, vertical order

### Pattern 3: Vertical Order Traversal
**When to use:** Need all nodes by column

**Approach:**
1. Group nodes by HD
2. Sort within each column by level
3. Handle same (row, column) appropriately

**Example problems:** Vertical order, print columns

### Pattern 4: Boundary Collection
**When to use:** Tree boundary/perimeter

**Approach:**
1. Left boundary (top to bottom)
2. Leaves (left to right)
3. Right boundary (bottom to top)

**Example problems:** Boundary traversal

## Interview Tips

### Questions to Ask the Interviewer
- For same horizontal distance, which node wins (level order)?
- Should output be in any particular order?
- How to handle single-node trees?

### Common Mistakes to Avoid
- Confusing left/right view with top/bottom view
- Not handling HD for top/bottom correctly
- Including leaves in boundary twice
- Wrong order in right boundary

### Optimization Opportunities
- Use BFS for natural level ordering
- Track min/max HD to avoid sorting
- Single pass for related views

### What Interviewers Look For
- Understanding of view concepts
- Proper HD calculation
- Clean level/DFS traversal
- Edge case handling

## Corner Cases

- **Empty tree:** Return empty list
- **Single node:** Appears in all views
- **Skewed tree:** Special handling for boundary
- **Same HD, same level:** Clarify ordering
- **Root only visible:** When no other nodes at that HD

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Binary Tree Right Side View | Medium | [LeetCode 199](https://leetcode.com/problems/binary-tree-right-side-view) | Last per level |
| Vertical Order Traversal | Hard | [LeetCode 987](https://leetcode.com/problems/vertical-order-traversal-of-a-binary-tree) | HD + level sorting |
| Boundary of Binary Tree | Medium | [LeetCode 545](https://leetcode.com/problems/boundary-of-binary-tree) | Combine patterns |
| Find Leaves of Binary Tree | Medium | [LeetCode 366](https://leetcode.com/problems/find-leaves-of-binary-tree) | Height-based layers |

### Recommended Practice Order
1. Start with "Right Side View" for basics
2. Move to "Vertical Order" for HD tracking
3. Practice "Boundary" for combination

## Related Topics

- [Level Order Traversal](./05-level-order-traversal.md) - BFS foundation
- [Tree Basics](./01-tree-basics.md) - Tree fundamentals
- [Tree Depth and Height](./10-tree-depth-height.md) - Level concepts
