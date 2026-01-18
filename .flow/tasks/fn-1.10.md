# fn-1.10 Create 09-heaps category (8 topics)

## Description
Create the 09-heaps category with 8 topics:

**Folder:** `09-heaps/`

**Topics:**
1. `01-heap-basics.md` - Complete binary tree, heap property
2. `02-min-heap.md` - Implementation, heapify, operations
3. `03-max-heap.md` - Implementation, negation trick in Python
4. `04-heap-operations.md` - Insert, extract, build heap
5. `05-heapify-analysis.md` - O(n) build heap, sift-down
6. `06-top-k-elements.md` - Top K largest, K closest points
7. `07-two-heaps-pattern.md` - Median finder, sliding window median
8. `08-k-way-merge.md` - Merge K sorted lists/arrays
## Acceptance
- [ ] Python heapq module explained
- [ ] Two heaps pattern fully implemented
- [ ] Time complexity for all operations clear
## Done summary
- Created 09-heaps category folder with README and 8 topic files
- Each topic follows the 7-section template (Overview, Complexity, Key Concepts, Implementation, Patterns, Interview Tips, Practice Problems)
- Topics cover: heap basics, min/max heaps, operations, heapify analysis, top-k, two heaps pattern, k-way merge

Why:
- Heaps are fundamental for priority queues and interview questions
- Python heapq module fully documented including negation trick for max heap

Verification:
- find command shows 9 markdown files in 09-heaps/
- Total markdown files now at 125
- Internal links verified with grep
## Evidence
- Commits: 8c81da000fcc1bf945a9d0ca7cca9cfee1b47a01
- Tests: find . -name '*.md' | wc -l
- PRs: