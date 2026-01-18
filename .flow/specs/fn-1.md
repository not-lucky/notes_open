# DSA Interview Preparation Guide

## Overview

Create a comprehensive markdown-based study guide with 200+ data structures and algorithms for technical interview preparation. The guide follows a hierarchical structure optimized for learning progression.

**Key Decisions (User-confirmed):**
- Language: Python only
- Depth: Detailed tutorial (3-5 pages per topic)
- Ordering: Numbered folders/files for learning path

## Scope

### In Scope
- Main README.md as entry point linking to all categories
- 20 category folders with individual READMEs
- 200+ individual topic markdown files
- Each topic includes: Overview, Complexity, Key Concepts, Patterns, Interview Tips, Corner Cases, Practice Problems
- Cross-linking between related topics
- TEMPLATE.md for consistent topic structure

### Out of Scope
- Interactive code examples (Replit embeds)
- Multiple programming languages (Java, JavaScript)
- CI/CD for link validation
- Solutions to practice problems
- i18n/translations

## Folder Structure

```
/home/lucky/stuff/notes_open/
├── README.md                              # Main entry point
├── TEMPLATE.md                            # Topic template
├── 01-fundamentals/
│   ├── README.md
│   ├── 01-big-o-notation.md
│   ├── 02-time-complexity.md
│   ├── 03-space-complexity.md
│   └── 04-recursion-basics.md
├── 02-arrays/
│   ├── README.md
│   ├── 01-array-basics.md
│   ├── 02-dynamic-arrays.md
│   ├── 03-two-pointers.md
│   ├── 04-sliding-window.md
│   ├── 05-prefix-sum.md
│   ├── 06-kadanes-algorithm.md
│   └── ... (10-15 topics)
├── 03-strings/
│   ├── README.md
│   └── ... (10-12 topics)
├── 04-hashing/
│   ├── README.md
│   └── ... (8-10 topics)
├── 05-linked-lists/
│   ├── README.md
│   └── ... (10-12 topics)
├── 06-stacks/
│   ├── README.md
│   └── ... (8-10 topics)
├── 07-queues/
│   ├── README.md
│   └── ... (8-10 topics)
├── 08-trees/
│   ├── README.md
│   └── ... (18-22 topics)
├── 09-heaps/
│   ├── README.md
│   └── ... (8-10 topics)
├── 10-graphs/
│   ├── README.md
│   └── ... (18-22 topics)
├── 11-sorting/
│   ├── README.md
│   └── ... (12-15 topics)
├── 12-searching/
│   ├── README.md
│   └── ... (8-10 topics)
├── 13-dynamic-programming/
│   ├── README.md
│   └── ... (20-25 topics)
├── 14-greedy/
│   ├── README.md
│   └── ... (8-10 topics)
├── 15-backtracking/
│   ├── README.md
│   └── ... (8-10 topics)
├── 16-bit-manipulation/
│   ├── README.md
│   └── ... (8-10 topics)
├── 17-math-and-number-theory/
│   ├── README.md
│   └── ... (10-12 topics)
├── 18-tries/
│   ├── README.md
│   └── ... (5-6 topics)
├── 19-advanced-data-structures/
│   ├── README.md
│   └── ... (10-12 topics)
└── 20-interview-patterns/
    ├── README.md
    └── ... (15-18 topics)
```

## Topic Template Structure

Each topic markdown file will follow this 7-section structure:

```markdown
# [Topic Name]

## Overview
2-3 paragraphs explaining what it is, when to use it, and why it matters for interviews.

## Time and Space Complexity
| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| ...       | O(?) | O(?)    | O(?)  | O(?)  |

## Key Concepts
- Concept 1 with explanation
- Concept 2 with explanation
- (3-5 key concepts)

## Implementation

```python
# Clean, well-commented Python implementation
```

## Common Patterns
1. Pattern name - when to recognize and apply
2. (3-5 patterns)

## Interview Tips
- What to clarify with interviewer
- Common mistakes to avoid
- Optimization opportunities

## Corner Cases
- Empty input
- Single element
- (List specific edge cases)

## Practice Problems
| Problem | Difficulty | Link |
|---------|------------|------|
| Two Sum | Easy | LeetCode 1 |
| (5-10 problems per topic)

## Related Topics
- [Related Topic 1](../path/to/topic.md)
```

## Quick Commands

```bash
# Verify structure after creation
find . -name "*.md" | wc -l   # Should be 200+

# Check for broken links (manual spot check)
grep -r "\[.*\](.*\.md)" --include="*.md" | head -20
```

## Approach

Split into 20 tasks, one per category. Each task:
1. Creates category folder
2. Creates category README with links to topics
3. Creates all topic files with full content
4. Updates main README with category link

## Acceptance Criteria

- [ ] Main README.md exists with links to all 20 categories
- [ ] All 20 category folders exist with README.md files
- [ ] 200+ topic files created with detailed content
- [ ] Each topic follows the 7-section template
- [ ] All Python code examples are syntactically correct
- [ ] Internal links use correct relative paths
- [ ] Files use kebab-case naming (e.g., `binary-search.md`)
- [ ] Numbered ordering (01-, 02-) for learning progression

## References

- [NeetCode Roadmap](https://neetcode.io/roadmap) - Category organization
- [Tech Interview Handbook](https://www.techinterviewhandbook.org) - Topic structure
- [Big-O Cheat Sheet](https://bigocheatsheet.com) - Complexity reference
- [LeetCode](https://leetcode.com) - Practice problems
