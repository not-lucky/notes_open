# fn-1.8 Create 07-queues category (8 topics)

## Description
Create the 07-queues category with 8 topics:

**Folder:** `07-queues/`

**Topics:**
1. `01-queue-basics.md` - FIFO, enqueue/dequeue operations
2. `02-queue-implementation.md` - Array-based vs linked list
3. `03-circular-queue.md` - Fixed-size circular buffer
4. `04-deque.md` - Double-ended queue, sliding window max
5. `05-priority-queue-intro.md` - Concept, interface (detailed in heaps)
6. `06-monotonic-queue.md` - Sliding window problems
7. `07-queue-using-stacks.md` - Implement queue with two stacks
8. `08-bfs-with-queues.md` - Level-order traversal, shortest path
## Acceptance
- [ ] Circular queue wrap-around logic explained
- [ ] Deque applications cover sliding window maximum
- [ ] Cross-links to graphs (BFS) and trees (level order)
## Done summary
- Created 07-queues category with 8 comprehensive topics
- Covered queue basics, implementations (array, linked list, circular), deque operations
- Added priority queue intro with cross-links to heaps section
- Documented monotonic queue for O(n) sliding window max/min
- Included queue-using-stacks with amortized analysis explanation
- Created BFS with queues covering level-order traversal, shortest path, and multi-source BFS

Why:
- Provides foundation for tree level-order traversal and graph BFS algorithms
- Cross-links established to graphs (BFS), trees (level order), heaps, and stacks

Verification:
- 9 markdown files created in 07-queues/ (README + 8 topics)
- All internal links use correct relative paths
- Each topic follows 7-section template structure
## Evidence
- Commits: 8201f2a1065d7e8fc243ed84c8b814a382f55ecb
- Tests: find . -name '*.md' | wc -l, ls 07-queues/
- PRs: