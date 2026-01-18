# fn-1.13 Create 12-searching category (8 topics)

## Description
Create the 12-searching category with 8 topics:

**Folder:** `12-searching/`

**Topics:**
1. `01-linear-search.md` - Simple scan, unsorted arrays
2. `02-binary-search.md` - Classic implementation, template
3. `03-binary-search-variants.md` - First/last occurrence, lower/upper bound
4. `04-binary-search-on-answer.md` - Minimize/maximize problems
5. `05-rotated-array-search.md` - Search in rotated sorted array
6. `06-ternary-search.md` - Unimodal functions
7. `07-exponential-search.md` - Unbounded arrays
8. `08-interpolation-search.md` - Uniform distribution
## Acceptance
- [ ] Binary search template with clear boundary handling
- [ ] When to use while left < right vs left <= right
- [ ] Binary search on answer pattern explained
## Done summary
- Created 12-searching category folder with README and 8 topic files
- Topics cover: linear search, binary search, binary search variants, binary search on answer, rotated array search, ternary search, exponential search, interpolation search
- Each topic includes full 7-section template: overview, complexity, key concepts, implementation (Python), patterns, interview tips, and practice problems

Why:
- Searching is a fundamental algorithmic category essential for interview preparation
- Binary search variants and patterns are among the most frequently tested topics

Verification:
- 9 markdown files created in 12-searching folder
- All files follow consistent template structure
## Evidence
- Commits: 4a173a1e6e737dbe1f5fefe2b82ff6452c77dd45
- Tests: find 12-searching -name '*.md' | wc -l
- PRs: