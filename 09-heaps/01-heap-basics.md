# Heap Basics

## Overview

A heap is a specialized tree-based data structure that satisfies the **heap property**: in a max heap, each parent node is greater than or equal to its children; in a min heap, each parent is less than or equal to its children. Heaps are implemented as **complete binary trees**, meaning every level is fully filled except possibly the last level, which is filled from left to right.

The genius of heaps lies in their array representation. Because heaps are complete binary trees, they can be stored efficiently in a contiguous array without needing explicit pointers. This makes them cache-friendly and space-efficient. The parent-child relationships are computed using simple arithmetic on array indices.

Heaps are fundamental to interviews because they power priority queues, enable efficient "top K" solutions, and appear in graph algorithms like Dijkstra's shortest path. Understanding heaps demonstrates your grasp of tree structures, array manipulation, and algorithmic tradeoffs.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Insert (push) | O(1) | O(log n) | O(log n) | O(1) |
| Extract (pop) | O(log n) | O(log n) | O(log n) | O(1) |
| Peek (get min/max) | O(1) | O(1) | O(1) | O(1) |
| Build heap | O(n) | O(n) | O(n) | O(1) |
| Search | O(n) | O(n) | O(n) | O(1) |

**Analysis:**
- Insert and extract are O(log n) because elements may need to bubble up or down through log n levels
- Build heap is O(n), not O(n log n), due to the mathematical properties of complete binary trees
- Search is O(n) because heaps don't maintain sorted order—only the heap property

## Key Concepts

### Complete Binary Tree

A complete binary tree is a binary tree where:
1. All levels except possibly the last are completely filled
2. The last level is filled from left to right

This property is crucial because it guarantees:
- The tree is balanced (height is always log n)
- We can represent the tree as an array with no wasted space

```
Complete binary tree:      Not complete:
       1                        1
      / \                      / \
     2   3                    2   3
    / \  /                   /     \
   4  5 6                   4       5
```

### Array Representation

A heap stored in an array uses index arithmetic to find parent and children:

For 0-indexed arrays:
- **Parent of node at index i**: `(i - 1) // 2`
- **Left child of node at index i**: `2 * i + 1`
- **Right child of node at index i**: `2 * i + 2`

```
Array: [10, 8, 9, 4, 5, 6, 7]
         0  1  2  3  4  5  6

Tree representation:
           10 (index 0)
          /  \
     8 (1)    9 (2)
     /  \    /  \
   4(3) 5(4) 6(5) 7(6)
```

### Heap Property

**Min Heap Property**: Every parent node is less than or equal to its children.
- Root contains the minimum element
- Used when you need quick access to the smallest element

**Max Heap Property**: Every parent node is greater than or equal to its children.
- Root contains the maximum element
- Used when you need quick access to the largest element

```
Min Heap:           Max Heap:
     1                  9
    / \                / \
   3   2              7   8
  / \                / \
 5   4              3   4
```

### Heap vs BST

| Property | Heap | BST |
|----------|------|-----|
| Structure | Complete binary tree | Any binary tree |
| Ordering | Parent vs children only | Left < Parent < Right |
| Access min/max | O(1) | O(log n) for balanced |
| Search | O(n) | O(log n) for balanced |
| Insert/Delete | O(log n) | O(log n) for balanced |
| In-order traversal | Not sorted | Sorted |

Use a heap when you only need the min or max; use a BST when you need ordered access.

## Implementation

```python
class MinHeap:
    """
    Min heap implementation using array storage.

    The heap property: parent <= children
    Array indexing: parent at i has children at 2i+1 and 2i+2
    """

    def __init__(self):
        """Initialize an empty heap."""
        self.heap = []

    def __len__(self) -> int:
        """Return the number of elements in the heap."""
        return len(self.heap)

    def _parent(self, i: int) -> int:
        """Get parent index of node at index i."""
        return (i - 1) // 2

    def _left_child(self, i: int) -> int:
        """Get left child index of node at index i."""
        return 2 * i + 1

    def _right_child(self, i: int) -> int:
        """Get right child index of node at index i."""
        return 2 * i + 2

    def _swap(self, i: int, j: int) -> None:
        """Swap elements at indices i and j."""
        self.heap[i], self.heap[j] = self.heap[j], self.heap[i]

    def _sift_up(self, i: int) -> None:
        """
        Move element at index i up to restore heap property.
        Used after insertion.
        """
        parent = self._parent(i)
        # While not at root and parent is larger
        while i > 0 and self.heap[i] < self.heap[parent]:
            self._swap(i, parent)
            i = parent
            parent = self._parent(i)

    def _sift_down(self, i: int) -> None:
        """
        Move element at index i down to restore heap property.
        Used after extraction.
        """
        n = len(self.heap)
        while True:
            smallest = i
            left = self._left_child(i)
            right = self._right_child(i)

            # Check if left child is smaller
            if left < n and self.heap[left] < self.heap[smallest]:
                smallest = left

            # Check if right child is smaller
            if right < n and self.heap[right] < self.heap[smallest]:
                smallest = right

            # If smallest is still i, heap property is satisfied
            if smallest == i:
                break

            self._swap(i, smallest)
            i = smallest

    def push(self, val: int) -> None:
        """
        Insert a value into the heap.

        Time: O(log n)
        """
        self.heap.append(val)  # Add to end
        self._sift_up(len(self.heap) - 1)  # Restore heap property

    def pop(self) -> int:
        """
        Remove and return the minimum element.

        Time: O(log n)
        Raises: IndexError if heap is empty
        """
        if not self.heap:
            raise IndexError("pop from empty heap")

        # Swap root with last element
        self._swap(0, len(self.heap) - 1)
        min_val = self.heap.pop()  # Remove last (was root)

        if self.heap:
            self._sift_down(0)  # Restore heap property

        return min_val

    def peek(self) -> int:
        """
        Return the minimum element without removing it.

        Time: O(1)
        Raises: IndexError if heap is empty
        """
        if not self.heap:
            raise IndexError("peek from empty heap")
        return self.heap[0]


# Example usage
if __name__ == "__main__":
    heap = MinHeap()

    # Insert elements
    for val in [5, 3, 8, 1, 2]:
        heap.push(val)

    print(f"Heap: {heap.heap}")  # [1, 2, 8, 5, 3]
    print(f"Min: {heap.peek()}")  # 1

    # Extract all elements (sorted order)
    sorted_vals = []
    while len(heap) > 0:
        sorted_vals.append(heap.pop())
    print(f"Sorted: {sorted_vals}")  # [1, 2, 3, 5, 8]
```

## Common Patterns

### Pattern 1: Priority Queue
**When to use:** Need to process elements in priority order (not insertion order).

**Approach:**
1. Insert elements with their priority
2. Always extract the highest/lowest priority element
3. Use tuples `(priority, value)` for custom priorities

**Example problems:** Task scheduler, CPU scheduling, event-driven simulation

### Pattern 2: Heap as Streaming Processor
**When to use:** Processing elements one at a time, maintaining some running statistic.

**Approach:**
1. For each element in stream, push to heap
2. Pop when heap exceeds size limit
3. Extract answer from heap state

**Example problems:** Running median, sliding window maximum

### Pattern 3: Greedy with Heap
**When to use:** Greedy algorithms requiring repeated access to min/max.

**Approach:**
1. Initialize heap with starting elements
2. Repeatedly extract min/max and make greedy choice
3. Push new elements as discovered

**Example problems:** Minimum cost to connect sticks, meeting rooms II

## Interview Tips

### Questions to Ask the Interviewer
- "Should I implement the heap myself or can I use heapq?"
- "For K largest elements, should K be much smaller than n?"
- "Is the input a stream or is all data available upfront?"

### Common Mistakes to Avoid
- Forgetting Python's heapq is a min heap (need negation for max heap)
- Off-by-one errors in parent/child index calculations
- Not handling empty heap cases
- Using heaps when sorting would be simpler

### Optimization Opportunities
- Use heapq.heapify() for O(n) heap construction vs n × O(log n) pushes
- Use heapreplace/heappushpop for combined operations
- For K largest among n elements, keep heap size at K for O(n log K)

### What Interviewers Look For
- Understanding of when heaps are the right tool
- Knowledge of heap vs BST tradeoffs
- Ability to use Python's heapq correctly
- Handling edge cases (empty, single element)

## Corner Cases

- **Empty heap:** Handle gracefully for peek/pop operations
- **Single element:** Heap is trivially valid
- **Duplicate values:** Heaps handle duplicates naturally
- **All same values:** Valid heap, operations still O(log n)
- **Negative numbers:** Work correctly with standard comparison
- **Large values:** No overflow issues in Python

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Kth Largest Element in a Stream | Easy | [LeetCode 703](https://leetcode.com/problems/kth-largest-element-in-a-stream) | Min heap of size K |
| Last Stone Weight | Easy | [LeetCode 1046](https://leetcode.com/problems/last-stone-weight) | Max heap simulation |
| Kth Largest Element in an Array | Medium | [LeetCode 215](https://leetcode.com/problems/kth-largest-element-in-an-array) | Heap or quickselect |
| Top K Frequent Elements | Medium | [LeetCode 347](https://leetcode.com/problems/top-k-frequent-elements) | Count + heap |
| Sort an Almost Sorted Array | Medium | [GeeksforGeeks](https://www.geeksforgeeks.org/nearly-sorted-algorithm/) | Sliding window heap |

### Recommended Practice Order
1. Start with "Kth Largest in Stream" to understand heap size management
2. Move to "Last Stone Weight" to practice max heap in Python
3. Challenge yourself with "Top K Frequent Elements"

## Related Topics

- [Min Heap](./02-min-heap.md) - Detailed min heap implementation
- [Max Heap](./03-max-heap.md) - Max heap and negation trick
- [Trees](../08-trees/README.md) - Heaps are complete binary trees
- [Arrays](../02-arrays/README.md) - Heaps use array storage
