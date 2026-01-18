# Subtree Problems

## Overview

Subtree problems involve comparing, finding, or manipulating portions of trees. Common problems include checking if two trees are identical, finding if one tree is a subtree of another, and checking tree symmetry. These problems test recursive thinking and tree comparison techniques.

Subtree problems often require comparing tree structures recursively, handling null cases carefully, and understanding when serialization approaches might be more efficient.

In technical interviews, subtree problems are common because they test fundamental understanding of tree structure and recursive comparison. They range from simple (same tree) to more complex (subtree matching).

## Time and Space Complexity

| Problem | Time | Space |
|---------|------|-------|
| Same Tree | O(min(n, m)) | O(min(h₁, h₂)) |
| Subtree of Another | O(n × m) | O(h₁ + h₂) |
| Symmetric Tree | O(n) | O(h) |
| Serialization Approach | O(n + m) | O(n + m) |

*n, m = nodes in trees; h₁, h₂ = heights*

**Analysis:**
- Same tree: Visit corresponding nodes until mismatch
- Subtree naive: At each node of main tree, check match
- Serialization: Convert to strings, use string matching

## Key Concepts

### Same Tree vs Subtree

**Same Tree**: Trees have identical structure and values
**Subtree**: One tree appears as a complete subtree in another

```
Is T2 same as T1? No (different structure)
Is T2 a subtree of T1? Yes (matches at node 4)

T1:         T2:
    3         4
   / \       / \
  4   5     1   2
 / \
1   2
```

### Symmetric Tree

A tree is symmetric if it's a mirror of itself around its center.

```
Symmetric:         Not Symmetric:
    1                  1
   / \                / \
  2   2              2   2
 / \ / \              \   \
3  4 4  3              3   3
```

### Comparison Strategies

1. **Recursive**: Compare node by node
2. **Iterative**: Use queues/stacks for BFS/DFS
3. **Serialization**: Convert to string, compare strings
4. **Merkle Hashing**: Hash subtrees for efficient comparison

## Implementation

```python
from typing import Optional, List
from collections import deque


class TreeNode:
    def __init__(self, val: int = 0, left: 'TreeNode' = None, right: 'TreeNode' = None):
        self.val = val
        self.left = left
        self.right = right


def is_same_tree(p: Optional[TreeNode], q: Optional[TreeNode]) -> bool:
    """
    Check if two binary trees are identical.

    Two trees are identical if they have the same structure
    and all corresponding nodes have the same values.

    Args:
        p: Root of first tree
        q: Root of second tree

    Returns:
        True if trees are identical

    Time: O(min(n, m))
    Space: O(min(h1, h2))
    """
    # Both null: equal
    if not p and not q:
        return True

    # One null, one not: not equal
    if not p or not q:
        return False

    # Values must match, and both subtrees must match
    return (p.val == q.val and
            is_same_tree(p.left, q.left) and
            is_same_tree(p.right, q.right))


def is_same_tree_iterative(p: Optional[TreeNode], q: Optional[TreeNode]) -> bool:
    """
    Iterative version using queue.

    Time: O(min(n, m))
    Space: O(min(w1, w2)) where w is width
    """
    queue = deque([(p, q)])

    while queue:
        node1, node2 = queue.popleft()

        if not node1 and not node2:
            continue
        if not node1 or not node2:
            return False
        if node1.val != node2.val:
            return False

        queue.append((node1.left, node2.left))
        queue.append((node1.right, node2.right))

    return True


def is_subtree(root: Optional[TreeNode], subRoot: Optional[TreeNode]) -> bool:
    """
    Check if subRoot is a subtree of root.

    A subtree of root is a tree that consists of a node in root
    and all of that node's descendants.

    Args:
        root: Root of main tree
        subRoot: Root of potential subtree

    Returns:
        True if subRoot is a subtree of root

    Time: O(n × m)
    Space: O(h1 + h2)
    """
    if not subRoot:
        return True  # Empty tree is subtree of any tree
    if not root:
        return False  # Non-empty can't be subtree of empty

    # Check if trees match at current position
    if is_same_tree(root, subRoot):
        return True

    # Check in left and right subtrees
    return is_subtree(root.left, subRoot) or is_subtree(root.right, subRoot)


def is_symmetric(root: Optional[TreeNode]) -> bool:
    """
    Check if tree is symmetric around its center.

    A tree is symmetric if left and right subtrees are mirrors.

    Time: O(n)
    Space: O(h)
    """
    def is_mirror(t1: Optional[TreeNode], t2: Optional[TreeNode]) -> bool:
        if not t1 and not t2:
            return True
        if not t1 or not t2:
            return False

        return (t1.val == t2.val and
                is_mirror(t1.left, t2.right) and
                is_mirror(t1.right, t2.left))

    return is_mirror(root, root)


def is_symmetric_iterative(root: Optional[TreeNode]) -> bool:
    """
    Iterative symmetry check using queue.

    Time: O(n)
    Space: O(w)
    """
    if not root:
        return True

    queue = deque([(root.left, root.right)])

    while queue:
        left, right = queue.popleft()

        if not left and not right:
            continue
        if not left or not right:
            return False
        if left.val != right.val:
            return False

        queue.append((left.left, right.right))
        queue.append((left.right, right.left))

    return True


# Example usage
if __name__ == "__main__":
    # Same trees
    t1 = TreeNode(1, TreeNode(2), TreeNode(3))
    t2 = TreeNode(1, TreeNode(2), TreeNode(3))
    print(f"Same tree: {is_same_tree(t1, t2)}")  # True

    # Symmetric tree
    sym = TreeNode(1)
    sym.left = TreeNode(2, TreeNode(3), TreeNode(4))
    sym.right = TreeNode(2, TreeNode(4), TreeNode(3))
    print(f"Symmetric: {is_symmetric(sym)}")  # True
```

### Subtree Using Serialization

```python
def is_subtree_serialization(root: Optional[TreeNode],
                              subRoot: Optional[TreeNode]) -> bool:
    """
    Check subtree using serialization approach.

    Convert both trees to strings and check if one is substring of other.
    Important: Use markers for null to avoid false positives.

    Time: O(n + m) with KMP
    Space: O(n + m)
    """
    def serialize(node: Optional[TreeNode]) -> str:
        if not node:
            return "#"

        # Use delimiters to avoid false matches (e.g., 12 vs 1,2)
        return f",{node.val},{serialize(node.left)},{serialize(node.right)}"

    root_str = serialize(root)
    sub_str = serialize(subRoot)

    return sub_str in root_str


def merkle_hash(node: Optional[TreeNode], memo: dict) -> str:
    """
    Create Merkle-style hash for efficient subtree comparison.

    Each node's hash includes its value and children's hashes.
    Identical subtrees will have identical hashes.

    Time: O(n)
    Space: O(n) for memo
    """
    if not node:
        return "#"

    key = (node.val,
           merkle_hash(node.left, memo),
           merkle_hash(node.right, memo))

    if key not in memo:
        memo[key] = str(hash(key))

    return memo[key]
```

### Finding Duplicate Subtrees

```python
def find_duplicate_subtrees(root: Optional[TreeNode]) -> List[Optional[TreeNode]]:
    """
    Find all duplicate subtrees in a tree.

    Return one node from each group of duplicates.

    Time: O(n)
    Space: O(n)
    """
    from collections import defaultdict

    result = []
    subtree_count = defaultdict(int)

    def serialize(node: Optional[TreeNode]) -> str:
        if not node:
            return "#"

        # Create unique identifier for this subtree
        key = f"{node.val},{serialize(node.left)},{serialize(node.right)}"

        subtree_count[key] += 1
        if subtree_count[key] == 2:  # First duplicate found
            result.append(node)

        return key

    serialize(root)
    return result


def count_univalue_subtrees(root: Optional[TreeNode]) -> int:
    """
    Count subtrees where all nodes have the same value.

    Time: O(n)
    Space: O(h)
    """
    count = [0]

    def is_univalue(node: Optional[TreeNode]) -> bool:
        if not node:
            return True

        left_uni = is_univalue(node.left)
        right_uni = is_univalue(node.right)

        if left_uni and right_uni:
            # Check if children match current value
            if node.left and node.left.val != node.val:
                return False
            if node.right and node.right.val != node.val:
                return False

            count[0] += 1
            return True

        return False

    is_univalue(root)
    return count[0]
```

## Common Patterns

### Pattern 1: Recursive Comparison
**When to use:** Compare two trees or parts of trees

**Approach:**
1. Handle base cases (both null, one null)
2. Compare current nodes
3. Recursively compare children

**Example problems:** Same tree, symmetric tree

### Pattern 2: Subtree Search
**When to use:** Find if one tree is contained in another

**Approach:**
1. At each node, check if trees match
2. If not, search in left and right subtrees
3. Combine with same-tree check

**Example problems:** Subtree of another tree

### Pattern 3: Serialization Matching
**When to use:** Efficient subtree matching

**Approach:**
1. Serialize both trees to strings
2. Use string matching algorithms
3. Use markers for null nodes

**Example problems:** Subtree check, duplicate subtrees

### Pattern 4: Bottom-Up Aggregation
**When to use:** Check property of all subtrees

**Approach:**
1. Recursively get result from children
2. Check current subtree's property
3. Aggregate and return

**Example problems:** Univalue subtrees, balanced check

## Interview Tips

### Questions to Ask the Interviewer
- Can either tree be empty?
- What about duplicate values?
- Is serialization approach acceptable?

### Common Mistakes to Avoid
- Not handling null cases properly
- Missing the subtree vs same-tree distinction
- Serialization without null markers (false positives)
- Incorrect mirror comparison (swapping wrong children)

### Optimization Opportunities
- Serialization for O(n + m) subtree check
- Merkle hashing for multiple comparisons
- Early termination on mismatch

### What Interviewers Look For
- Clean recursive solution
- Proper null handling
- Understanding of subtree vs equality
- Consideration of edge cases

## Corner Cases

- **Both trees null:** Usually true (equal)
- **One tree null:** Depends on problem
- **Single-node trees:** Simple comparison
- **Trees with same values, different structure:** Not equal
- **Subtree at leaf level:** Still valid subtree

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Same Tree | Easy | [LeetCode 100](https://leetcode.com/problems/same-tree) | Basic comparison |
| Symmetric Tree | Easy | [LeetCode 101](https://leetcode.com/problems/symmetric-tree) | Mirror comparison |
| Subtree of Another Tree | Easy | [LeetCode 572](https://leetcode.com/problems/subtree-of-another-tree) | Combine patterns |
| Find Duplicate Subtrees | Medium | [LeetCode 652](https://leetcode.com/problems/find-duplicate-subtrees) | Serialization |
| Count Univalue Subtrees | Medium | [LeetCode 250](https://leetcode.com/problems/count-univalue-subtrees) | Bottom-up |

### Recommended Practice Order
1. Start with "Same Tree" for basic comparison
2. Move to "Symmetric Tree" for mirror logic
3. Practice "Subtree of Another" for combination
4. Try "Duplicate Subtrees" for serialization

## Related Topics

- [Tree Basics](./01-tree-basics.md) - Tree fundamentals
- [Tree Traversal: Preorder](./03-tree-traversal-preorder.md) - For serialization
- [Tree Serialization](./16-tree-serialization.md) - Encoding/decoding
- [Hashing](../04-hashing/README.md) - For Merkle hashing
