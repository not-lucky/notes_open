# fn-1.21 Create 20-interview-patterns category (15 topics)

## Description
Create the 20-interview-patterns category with 15 topics:

**Folder:** `20-interview-patterns/`

**Topics:**
1. `01-two-pointers-pattern.md` - Master pattern consolidation
2. `02-sliding-window-pattern.md` - Fixed and variable windows
3. `03-fast-slow-pointers.md` - Cycle detection, middle finding
4. `04-merge-intervals-pattern.md` - Overlapping interval problems
5. `05-cyclic-sort-pattern.md` - Numbers in range [1,n]
6. `06-in-place-reversal.md` - Linked list reversal patterns
7. `07-bfs-pattern.md` - Level-order, shortest path unweighted
8. `08-dfs-pattern.md` - Recursive exploration patterns
9. `09-two-heaps-pattern.md` - Median, scheduling
10. `10-subsets-pattern.md` - Generating all subsets
11. `11-modified-binary-search.md` - Search space reduction
12. `12-top-k-elements-pattern.md` - Heap-based selection
13. `13-k-way-merge-pattern.md` - Multiple sorted sources
14. `14-topological-sort-pattern.md` - Dependency ordering
15. `15-recognize-patterns.md` - How to identify which pattern to use
## Acceptance
- [ ] Each pattern has recognition criteria
- [ ] Template code for each pattern
- [ ] Cross-references to detailed implementations
- [ ] Pattern recognition guide comprehensive
## Done summary
- Created 20-interview-patterns category with README and 15 topic files
- Topics cover: Two Pointers, Sliding Window, Fast/Slow Pointers, Merge Intervals, Cyclic Sort, In-Place Reversal, BFS, DFS, Two Heaps, Subsets, Modified Binary Search, Top K Elements, K-Way Merge, Topological Sort, and Pattern Recognition Guide
- Each topic includes full implementation, common patterns, interview tips, corner cases, and practice problems

Why:
- Completes the Interview Patterns category per task specification
- Pattern recognition guide helps identify which pattern to apply

Verification:
- find command shows 262 markdown files (200+ required)
- All 16 files created in 20-interview-patterns directory
- grep confirms internal cross-links working
## Evidence
- Commits: f96c73f2562b0f930976b3c43605a715cdae8450
- Tests: find . -name '*.md' | wc -l # 262 files
- PRs: