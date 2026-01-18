# fn-1.2 Create 01-fundamentals category (4 topics)

## Description
Create the 01-fundamentals category with 4 topics covering DSA basics:

**Folder:** `01-fundamentals/`

**Topics:**
1. `01-big-o-notation.md` - What is Big-O, common complexities (O(1), O(log n), O(n), O(n log n), O(n²), O(2^n)), how to analyze
2. `02-time-complexity.md` - Analyzing time complexity, best/average/worst cases, amortized analysis
3. `03-space-complexity.md` - Memory usage analysis, auxiliary vs total space, stack space in recursion
4. `04-recursion-basics.md` - Base cases, recursive calls, call stack, memoization intro, converting to iteration

**Category README.md:**
- Overview of fundamentals
- Links to all 4 topics in order
- Prerequisites: None (this is the starting point)
- What you'll learn section
## Acceptance
- [ ] `01-fundamentals/` folder exists
- [ ] `01-fundamentals/README.md` links to all 4 topics
- [ ] All 4 topic files follow TEMPLATE.md structure
- [ ] Each topic has Python code examples
- [ ] Complexity tables are properly formatted
- [ ] Practice problems reference LeetCode problem numbers
## Done summary
- Created 01-fundamentals/ folder with README.md and 4 topic files
- Each topic follows TEMPLATE.md 7-section structure with Python code examples
- Topics cover Big-O notation, time complexity, space complexity, and recursion basics
- All files include complexity tables, interview tips, practice problems, and cross-links

Why:
- Establishes foundation for all other DSA topics
- Provides essential complexity analysis knowledge for interviews

Verification:
- Verified 5 markdown files in 01-fundamentals/
- All internal links properly formatted
- Python code examples included in each topic
## Evidence
- Commits: b8949445e6aaca9e9cb93dc9afcfe428b3175814
- Tests: find 01-fundamentals -name *.md | wc -l = 5
- PRs: