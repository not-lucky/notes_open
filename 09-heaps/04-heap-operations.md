# Heap Operations

## Overview

Heap operations are the fundamental building blocks for all heap-based algorithms. The core operations—insert (push), extract (pop), peek, and update—each maintain the heap property through careful element repositioning. Understanding these operations deeply is essential for implementing heaps correctly and explaining your solutions in interviews.

Every heap operation follows a simple principle: temporarily violate the heap property, then restore it. Insert adds at the end and sifts up; extract swaps root with end and sifts down. This symmetry makes heaps elegant and efficient.

For interviews, you'll rarely implement heaps from scratch—Python's heapq handles that. But understanding how operations work internally helps you analyze complexity, debug issues, and answer interviewer questions about tradeoffs.

## Time and Space Complexity

| Operation | Time | Space | Method |
|-----------|------|-------|--------|
| Push (insert) | O(log n) | O(1) | Sift up |
| Pop (extract) | O(log n) | O(1) | Sift down |
| Peek | O(1) | O(1) | Direct access |
| Update (decrease/increase) | O(log n) | O(1) | Sift up or down |
| Delete arbitrary | O(log n) | O(1) | Update + pop |
| Build heap | O(n) | O(1) | Bottom-up heapify |
| Merge two heaps | O(n + m) | O(n + m) | Build from combined |

**Analysis:**
- Push/pop traverse at most log n levels (tree height)
- Peek accesses root directly at index 0
- Update may need to go up or down depending on change direction
- Build heap is O(n) due to mathematical properties (see Heapify Analysis)

## Key Concepts

### Insert (Push) Operation

Insert adds an element while maintaining the heap property:
1. Append element to end of array
2. Sift up: compare with parent, swap if violates property
3. Continue until element is in correct position

```python
def push(heap: list, val: int) -> None:
    """Insert value and restore min heap property."""
    heap.append(val)
    _sift_up(heap, len(heap) - 1)


def _sift_up(heap: list, i: int) -> None:
    """Move element at i up until heap property is satisfied."""
    while i > 0:
        parent = (i - 1) // 2
        if heap[i] < heap[parent]:
            heap[i], heap[parent] = heap[parent], heap[i]
            i = parent
        else:
            break
```

### Extract (Pop) Operation

Extract removes and returns the root (min or max):
1. Save root value to return
2. Move last element to root position
3. Remove last position
4. Sift down: compare with children, swap with smaller/larger child
5. Continue until element is in correct position

```python
def pop(heap: list) -> int:
    """Remove and return minimum value."""
    if not heap:
        raise IndexError("pop from empty heap")

    # Swap root with last element
    heap[0], heap[-1] = heap[-1], heap[0]
    min_val = heap.pop()

    if heap:
        _sift_down(heap, 0)

    return min_val


def _sift_down(heap: list, i: int) -> None:
    """Move element at i down until heap property is satisfied."""
    n = len(heap)
    while True:
        smallest = i
        left = 2 * i + 1
        right = 2 * i + 2

        if left < n and heap[left] < heap[smallest]:
            smallest = left
        if right < n and heap[right] < heap[smallest]:
            smallest = right

        if smallest == i:
            break

        heap[i], heap[smallest] = heap[smallest], heap[i]
        i = smallest
```

### Peek Operation

Peek returns the root without removing it—O(1) since root is at index 0.

```python
def peek(heap: list) -> int:
    """Return minimum without removing."""
    if not heap:
        raise IndexError("peek from empty heap")
    return heap[0]
```

### Update (Decrease/Increase Key) Operation

Updating a value requires knowing its index, then sifting appropriately:
- If value decreased (in min heap): sift up
- If value increased (in min heap): sift down

```python
def update(heap: list, i: int, new_val: int) -> None:
    """Update value at index i and restore heap property."""
    old_val = heap[i]
    heap[i] = new_val

    if new_val < old_val:
        _sift_up(heap, i)
    else:
        _sift_down(heap, i)
```

### Delete Arbitrary Element

Deleting an element at arbitrary position (not just root):
1. Update value to extreme (negative infinity for min heap)
2. Sift up to bring to root
3. Extract root normally

Or more simply: swap with last, remove last, then fix position.

## Implementation

```python
import heapq
from typing import List, Optional, Tuple, Dict


class IndexedMinHeap:
    """
    Min heap with value-to-index tracking for O(log n) updates.

    Useful when you need to update priorities of existing elements.
    """

    def __init__(self):
        self.heap: List[Tuple[int, any]] = []  # (priority, item)
        self.item_to_index: Dict[any, int] = {}

    def push(self, priority: int, item: any) -> None:
        """
        Insert item with given priority.

        Time: O(log n)
        """
        if item in self.item_to_index:
            raise ValueError(f"Item {item} already in heap")

        index = len(self.heap)
        self.heap.append((priority, item))
        self.item_to_index[item] = index
        self._sift_up(index)

    def pop(self) -> Tuple[int, any]:
        """
        Remove and return (priority, item) with minimum priority.

        Time: O(log n)
        """
        if not self.heap:
            raise IndexError("pop from empty heap")

        self._swap(0, len(self.heap) - 1)
        priority, item = self.heap.pop()
        del self.item_to_index[item]

        if self.heap:
            self._sift_down(0)

        return priority, item

    def peek(self) -> Tuple[int, any]:
        """Return (priority, item) with minimum priority without removing."""
        if not self.heap:
            raise IndexError("peek from empty heap")
        return self.heap[0]

    def update_priority(self, item: any, new_priority: int) -> None:
        """
        Update priority of existing item.

        Time: O(log n)
        """
        if item not in self.item_to_index:
            raise KeyError(f"Item {item} not in heap")

        index = self.item_to_index[item]
        old_priority = self.heap[index][0]
        self.heap[index] = (new_priority, item)

        if new_priority < old_priority:
            self._sift_up(index)
        else:
            self._sift_down(index)

    def contains(self, item: any) -> bool:
        """Check if item is in heap."""
        return item in self.item_to_index

    def _swap(self, i: int, j: int) -> None:
        """Swap elements and update index mapping."""
        self.item_to_index[self.heap[i][1]] = j
        self.item_to_index[self.heap[j][1]] = i
        self.heap[i], self.heap[j] = self.heap[j], self.heap[i]

    def _sift_up(self, i: int) -> None:
        """Move element at i up until heap property satisfied."""
        while i > 0:
            parent = (i - 1) // 2
            if self.heap[i][0] < self.heap[parent][0]:
                self._swap(i, parent)
                i = parent
            else:
                break

    def _sift_down(self, i: int) -> None:
        """Move element at i down until heap property satisfied."""
        n = len(self.heap)
        while True:
            smallest = i
            left = 2 * i + 1
            right = 2 * i + 2

            if left < n and self.heap[left][0] < self.heap[smallest][0]:
                smallest = left
            if right < n and self.heap[right][0] < self.heap[smallest][0]:
                smallest = right

            if smallest == i:
                break

            self._swap(i, smallest)
            i = smallest

    def __len__(self) -> int:
        return len(self.heap)

    def __bool__(self) -> bool:
        return bool(self.heap)


def heap_sort(nums: List[int]) -> List[int]:
    """
    Sort array using heap operations.

    Args:
        nums: Unsorted list

    Returns:
        New sorted list

    Time: O(n log n)
    Space: O(n) for result (O(1) if in-place variant)

    Example:
        >>> heap_sort([3, 1, 4, 1, 5, 9, 2, 6])
        [1, 1, 2, 3, 4, 5, 6, 9]
    """
    # Build heap
    heap = nums.copy()
    heapq.heapify(heap)

    # Extract elements in sorted order
    result = []
    while heap:
        result.append(heapq.heappop(heap))

    return result


def heap_replace_demo():
    """
    Demonstrate heapreplace vs heappushpop.

    heapreplace: pop first, then push (can return value smaller than pushed)
    heappushpop: push first, then pop (pushed value might come right back out)
    """
    import heapq

    # heapreplace example
    heap1 = [1, 3, 5]
    # Pop 1, push 0 -> returns 1, heap becomes [0, 3, 5]
    result1 = heapq.heapreplace(heap1, 0)
    print(f"heapreplace returned {result1}, heap is {heap1}")

    # heappushpop example
    heap2 = [1, 3, 5]
    # Push 0, pop min -> returns 0, heap stays [1, 3, 5]
    result2 = heapq.heappushpop(heap2, 0)
    print(f"heappushpop returned {result2}, heap is {heap2}")


def priority_queue_operations():
    """
    Demonstrate priority queue using heapq with entries.

    For robust priority queue that handles duplicates and updates:
    - Use (priority, counter, item) tuples
    - Counter ensures FIFO order for equal priorities
    - Mark items as removed instead of deleting
    """
    import heapq
    import itertools

    class PriorityQueue:
        REMOVED = "<removed>"

        def __init__(self):
            self.heap = []
            self.entry_finder = {}
            self.counter = itertools.count()

        def add(self, item: any, priority: int = 0) -> None:
            """Add item or update priority of existing item."""
            if item in self.entry_finder:
                self.remove(item)
            count = next(self.counter)
            entry = [priority, count, item]
            self.entry_finder[item] = entry
            heapq.heappush(self.heap, entry)

        def remove(self, item: any) -> None:
            """Mark existing item as removed."""
            entry = self.entry_finder.pop(item)
            entry[-1] = self.REMOVED

        def pop(self) -> any:
            """Remove and return lowest priority item."""
            while self.heap:
                priority, count, item = heapq.heappop(self.heap)
                if item is not self.REMOVED:
                    del self.entry_finder[item]
                    return item
            raise KeyError("pop from empty queue")

    return PriorityQueue


# Example usage
if __name__ == "__main__":
    # Indexed min heap demo
    print("=== Indexed Min Heap ===")
    heap = IndexedMinHeap()

    heap.push(5, "task_a")
    heap.push(3, "task_b")
    heap.push(8, "task_c")
    heap.push(1, "task_d")

    print(f"Min: {heap.peek()}")  # (1, 'task_d')

    # Update priority
    heap.update_priority("task_c", 0)  # task_c now highest priority
    print(f"After update: {heap.peek()}")  # (0, 'task_c')

    # Pop all
    while heap:
        print(f"Pop: {heap.pop()}")

    # Heap sort
    print("\n=== Heap Sort ===")
    nums = [3, 1, 4, 1, 5, 9, 2, 6]
    print(f"Sorted: {heap_sort(nums)}")

    # Replace vs pushpop
    print("\n=== Replace vs PushPop ===")
    heap_replace_demo()
```

## Common Patterns

### Pattern 1: Maintain Top K
**When to use:** Keep track of K best elements as more arrive.

**Approach:**
1. Use heap of size K
2. Push until heap has K elements
3. After that, use heapreplace when new element is better

**Example problems:** K largest in stream, K frequent elements

### Pattern 2: Lazy Deletion
**When to use:** Need to remove elements but don't have index.

**Approach:**
1. Maintain a "deleted" set
2. When popping, check if element is deleted
3. If deleted, pop again

**Example problems:** Sliding window median, event processing

### Pattern 3: Priority Queue with Updates
**When to use:** Need to change priority of existing elements.

**Approach:**
1. Use dictionary to track entries
2. Mark old entries as removed
3. Push new entries with updated priority

**Example problems:** Dijkstra's algorithm, task scheduling with priorities

## Interview Tips

### Questions to Ask the Interviewer
- "Can I use Python's heapq module?"
- "Do I need to update priorities of existing elements?"
- "Is the input stream or batch?"

### Common Mistakes to Avoid
- Forgetting to check for empty heap
- Off-by-one errors in parent/child calculations
- Not handling duplicate values properly
- Using push+pop instead of heapreplace

### Optimization Opportunities
- Use heapify instead of n pushes: O(n) vs O(n log n)
- Use heapreplace instead of pop+push
- Use heappushpop instead of push+pop
- Lazy deletion instead of immediate removal

### What Interviewers Look For
- Understanding of when each operation is O(log n) vs O(1)
- Knowledge of heapq functions and their differences
- Ability to implement updates when needed
- Clean handling of edge cases

## Corner Cases

- **Empty heap:** Operations should raise IndexError
- **Single element:** All operations work correctly
- **Duplicate values:** Heap handles naturally
- **Update to same value:** Should work (no-op)
- **Update to infinity:** For delete pattern
- **Large heap:** Operations remain O(log n)

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Kth Largest Element in a Stream | Easy | [LeetCode 703](https://leetcode.com/problems/kth-largest-element-in-a-stream) | Maintain K-sized heap |
| Design Twitter | Medium | [LeetCode 355](https://leetcode.com/problems/design-twitter) | Priority queue operations |
| Task Scheduler | Medium | [LeetCode 621](https://leetcode.com/problems/task-scheduler) | Greedy with heap |
| Reorganize String | Medium | [LeetCode 767](https://leetcode.com/problems/reorganize-string) | Pop two, push back |
| Single-Threaded CPU | Medium | [LeetCode 1834](https://leetcode.com/problems/single-threaded-cpu) | Priority queue simulation |

### Recommended Practice Order
1. Start with "Kth Largest in Stream" for basic operations
2. Move to "Task Scheduler" for pop and push back pattern
3. Practice "Design Twitter" for complex heap usage

## Related Topics

- [Heap Basics](./01-heap-basics.md) - Fundamental concepts
- [Heapify Analysis](./05-heapify-analysis.md) - Build heap complexity
- [Min Heap](./02-min-heap.md) - Python heapq module
- [Max Heap](./03-max-heap.md) - Negation trick
