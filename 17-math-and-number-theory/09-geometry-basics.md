# Geometry Basics

## Overview

Computational geometry deals with algorithms for solving geometric problems. In interviews, the most common topics include distance calculations, line intersection, convex hull, and area computations. These problems require careful handling of floating-point precision and edge cases.

While many interview problems focus on grid-based geometry (which often reduces to arrays and graphs), pure geometric problems test mathematical reasoning and implementation skills. Understanding concepts like cross products, dot products, and basic vector operations is essential for solving these problems elegantly.

Common interview scenarios include finding if points are collinear, determining if lines intersect, computing polygon areas, and finding closest pairs of points. These problems often appear in system design (e.g., geo-fencing) and graphics applications.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Distance between points | O(1) | O(1) | O(1) | O(1) |
| Line intersection check | O(1) | O(1) | O(1) | O(1) |
| Point in polygon | O(n) | O(n) | O(n) | O(1) |
| Convex hull (Graham scan) | O(n log n) | O(n log n) | O(n log n) | O(n) |
| Closest pair of points | O(n log n) | O(n log n) | O(n log n) | O(n) |

**Analysis:**
- Basic operations (distance, intersection) are constant time
- Convex hull requires sorting: O(n log n)
- Closest pair uses divide and conquer: O(n log n)
- Point in polygon traverses all edges: O(n)

## Key Concepts

### Euclidean Distance
Distance between points (x1, y1) and (x2, y2):
```
d = √((x2-x1)² + (y2-y1)²)
```

For comparison purposes, squared distance avoids the costly sqrt operation.

### Cross Product
For 2D vectors, the cross product gives the signed area of the parallelogram:
```
cross(A, B) = Ax × By - Ay × Bx
```

Sign indicates orientation:
- Positive: counter-clockwise turn
- Negative: clockwise turn
- Zero: collinear points

### Dot Product
```
dot(A, B) = Ax × Bx + Ay × By = |A| × |B| × cos(θ)
```

Used for:
- Checking perpendicularity (dot = 0)
- Projecting one vector onto another
- Finding angles between vectors

### Shoelace Formula
Area of polygon with vertices (x1, y1), (x2, y2), ..., (xn, yn):
```
Area = ½ × |Σ(xi × y(i+1) - x(i+1) × yi)|
```

## Implementation

```python
import math
from typing import List, Tuple

Point = Tuple[float, float]

def distance(p1: Point, p2: Point) -> float:
    """
    Euclidean distance between two points.

    Example:
        >>> distance((0, 0), (3, 4))
        5.0
    """
    return math.sqrt((p2[0] - p1[0])**2 + (p2[1] - p1[1])**2)


def distance_squared(p1: Point, p2: Point) -> float:
    """Squared distance (avoids sqrt for comparisons)."""
    return (p2[0] - p1[0])**2 + (p2[1] - p1[1])**2


def manhattan_distance(p1: Point, p2: Point) -> float:
    """
    Manhattan (taxicab) distance.

    Example:
        >>> manhattan_distance((0, 0), (3, 4))
        7
    """
    return abs(p2[0] - p1[0]) + abs(p2[1] - p1[1])


def cross_product(o: Point, a: Point, b: Point) -> float:
    """
    Cross product of vectors OA and OB.
    Positive if counter-clockwise, negative if clockwise, 0 if collinear.

    Example:
        >>> cross_product((0, 0), (1, 0), (0, 1))
        1  # Counter-clockwise
    """
    return (a[0] - o[0]) * (b[1] - o[1]) - (a[1] - o[1]) * (b[0] - o[0])


def are_collinear(p1: Point, p2: Point, p3: Point, epsilon: float = 1e-9) -> bool:
    """Check if three points are collinear."""
    return abs(cross_product(p1, p2, p3)) < epsilon


def polygon_area(vertices: List[Point]) -> float:
    """
    Calculate area of polygon using shoelace formula.
    Vertices should be in order (clockwise or counter-clockwise).

    Example:
        >>> polygon_area([(0, 0), (4, 0), (4, 3), (0, 3)])
        12.0
    """
    n = len(vertices)
    if n < 3:
        return 0

    area = 0
    for i in range(n):
        j = (i + 1) % n
        area += vertices[i][0] * vertices[j][1]
        area -= vertices[j][0] * vertices[i][1]

    return abs(area) / 2


def triangle_area(p1: Point, p2: Point, p3: Point) -> float:
    """Area of triangle using cross product."""
    return abs(cross_product(p1, p2, p3)) / 2
```

### Variations

```python
def ccw(a: Point, b: Point, c: Point) -> int:
    """
    Check orientation of ordered triplet (a, b, c).
    Returns:
        1: counter-clockwise
       -1: clockwise
        0: collinear
    """
    val = cross_product(a, b, c)
    if val > 0:
        return 1
    elif val < 0:
        return -1
    return 0


def on_segment(p: Point, q: Point, r: Point) -> bool:
    """Check if point q lies on segment pr (given collinear points)."""
    return (min(p[0], r[0]) <= q[0] <= max(p[0], r[0]) and
            min(p[1], r[1]) <= q[1] <= max(p[1], r[1]))


def segments_intersect(p1: Point, q1: Point, p2: Point, q2: Point) -> bool:
    """
    Check if line segment p1q1 and p2q2 intersect.

    Example:
        >>> segments_intersect((0, 0), (2, 2), (0, 2), (2, 0))
        True
    """
    d1 = ccw(p2, q2, p1)
    d2 = ccw(p2, q2, q1)
    d3 = ccw(p1, q1, p2)
    d4 = ccw(p1, q1, q2)

    if ((d1 > 0 and d2 < 0) or (d1 < 0 and d2 > 0)) and \
       ((d3 > 0 and d4 < 0) or (d3 < 0 and d4 > 0)):
        return True

    # Collinear cases
    if d1 == 0 and on_segment(p2, p1, q2):
        return True
    if d2 == 0 and on_segment(p2, q1, q2):
        return True
    if d3 == 0 and on_segment(p1, p2, q1):
        return True
    if d4 == 0 and on_segment(p1, q2, q1):
        return True

    return False


def point_in_polygon(point: Point, polygon: List[Point]) -> bool:
    """
    Check if point is inside polygon using ray casting.

    Example:
        >>> point_in_polygon((2, 2), [(0, 0), (4, 0), (4, 4), (0, 4)])
        True
    """
    x, y = point
    n = len(polygon)
    inside = False

    j = n - 1
    for i in range(n):
        xi, yi = polygon[i]
        xj, yj = polygon[j]

        if ((yi > y) != (yj > y)) and \
           (x < (xj - xi) * (y - yi) / (yj - yi) + xi):
            inside = not inside

        j = i

    return inside


def convex_hull(points: List[Point]) -> List[Point]:
    """
    Compute convex hull using Graham scan.
    Returns vertices in counter-clockwise order.

    Example:
        >>> convex_hull([(0, 0), (1, 1), (2, 0), (1, 2), (1, 0.5)])
        [(0, 0), (2, 0), (1, 2)]
    """
    points = sorted(set(points))  # Remove duplicates and sort
    if len(points) <= 1:
        return points

    # Build lower hull
    lower = []
    for p in points:
        while len(lower) >= 2 and cross_product(lower[-2], lower[-1], p) <= 0:
            lower.pop()
        lower.append(p)

    # Build upper hull
    upper = []
    for p in reversed(points):
        while len(upper) >= 2 and cross_product(upper[-2], upper[-1], p) <= 0:
            upper.pop()
        upper.append(p)

    return lower[:-1] + upper[:-1]


def closest_pair_points(points: List[Point]) -> Tuple[Point, Point, float]:
    """
    Find closest pair of points using divide and conquer.
    Returns the two points and their distance.
    """
    def brute_force(pts):
        min_dist = float('inf')
        pair = (None, None)
        for i in range(len(pts)):
            for j in range(i + 1, len(pts)):
                d = distance_squared(pts[i], pts[j])
                if d < min_dist:
                    min_dist = d
                    pair = (pts[i], pts[j])
        return (*pair, min_dist)

    def closest_split(pts_y, mid_x, delta):
        strip = [p for p in pts_y if abs(p[0] - mid_x) < delta]
        min_dist = delta
        pair = (None, None)

        for i in range(len(strip)):
            for j in range(i + 1, min(i + 7, len(strip))):
                d = distance_squared(strip[i], strip[j])
                if d < min_dist:
                    min_dist = d
                    pair = (strip[i], strip[j])

        return (*pair, min_dist)

    def closest_rec(pts_x, pts_y):
        if len(pts_x) <= 3:
            return brute_force(pts_x)

        mid = len(pts_x) // 2
        mid_point = pts_x[mid]

        left_x = pts_x[:mid]
        right_x = pts_x[mid:]
        left_y = [p for p in pts_y if p[0] <= mid_point[0]]
        right_y = [p for p in pts_y if p[0] > mid_point[0]]

        p1, p2, d1 = closest_rec(left_x, left_y)
        p3, p4, d2 = closest_rec(right_x, right_y)

        if d1 <= d2:
            best = (p1, p2, d1)
        else:
            best = (p3, p4, d2)

        p5, p6, d3 = closest_split(pts_y, mid_point[0], best[2])
        if p5 and d3 < best[2]:
            return (p5, p6, d3)
        return best

    pts_x = sorted(points)
    pts_y = sorted(points, key=lambda p: p[1])

    p1, p2, d_sq = closest_rec(pts_x, pts_y)
    return (p1, p2, math.sqrt(d_sq))
```

## Common Patterns

### Pattern 1: Grid-Based Geometry
**When to use:** Problems on integer coordinates or grids

**Approach:**
1. Use integer arithmetic where possible
2. Manhattan distance for grid movement
3. Check boundaries carefully

**Example problems:** Valid square, rectangle area

```python
def is_valid_square(p1, p2, p3, p4):
    """Check if four points form a valid square."""
    def dist_sq(a, b):
        return (a[0] - b[0])**2 + (a[1] - b[1])**2

    dists = sorted([
        dist_sq(p1, p2), dist_sq(p1, p3), dist_sq(p1, p4),
        dist_sq(p2, p3), dist_sq(p2, p4), dist_sq(p3, p4)
    ])

    # 4 equal sides, 2 equal diagonals, sides > 0
    return dists[0] > 0 and \
           dists[0] == dists[1] == dists[2] == dists[3] and \
           dists[4] == dists[5] and \
           dists[4] == 2 * dists[0]
```

### Pattern 2: Vector-Based Solutions
**When to use:** Direction, angle, or rotation problems

**Approach:**
1. Represent as vectors from origin
2. Use dot/cross product properties
3. Normalize for unit vectors if needed

**Example problems:** Angle between lines, rotation

```python
def angle_between_vectors(v1: Point, v2: Point) -> float:
    """Angle in radians between two vectors."""
    dot = v1[0] * v2[0] + v1[1] * v2[1]
    mag1 = math.sqrt(v1[0]**2 + v1[1]**2)
    mag2 = math.sqrt(v2[0]**2 + v2[1]**2)

    cos_angle = dot / (mag1 * mag2)
    cos_angle = max(-1, min(1, cos_angle))  # Clamp for floating point

    return math.acos(cos_angle)
```

### Pattern 3: Orientation Tests
**When to use:** Determining left/right turns, inside/outside

**Approach:**
1. Use cross product sign
2. Handle collinear case separately

**Example problems:** Convex hull, line intersection

### Pattern 4: Sweep Line
**When to use:** Finding intersections, closest pair

**Approach:**
1. Sort events by x-coordinate
2. Process events left to right
3. Maintain active set of objects

**Example problems:** Rectangle intersection, skyline

## Interview Tips

### Questions to Ask the Interviewer
- Are coordinates integers or floating-point?
- What precision is required?
- Should I handle degenerate cases (collinear points, etc.)?
- Is the polygon convex or can it be concave?

### Common Mistakes to Avoid
- Floating-point comparison with == (use epsilon)
- Forgetting to handle collinear/edge cases
- Off-by-one in polygon vertex indices
- Wrong direction in cross product (affects sign)

### Optimization Opportunities
- Use squared distance for comparisons (avoid sqrt)
- Precompute prefix sums for polygon area queries
- Use spatial data structures (KD-tree) for many points

### What Interviewers Look For
- Understanding of basic vector operations
- Careful handling of edge cases
- Clean implementation without errors
- Knowledge of complexity tradeoffs

## Corner Cases

- **Collinear points:** Cross product is 0; handle separately
- **Overlapping points:** May cause division by zero
- **Vertical lines:** Infinite slope; use parametric form
- **Floating-point precision:** Use epsilon for comparisons
- **Single point / two points:** Degenerate polygon/line
- **Concave polygon:** More complex point-in-polygon

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Valid Square | Medium | [LeetCode 593](https://leetcode.com/problems/valid-square) | Distance comparisons |
| Max Points on a Line | Hard | [LeetCode 149](https://leetcode.com/problems/max-points-on-a-line) | Collinearity check |
| Minimum Area Rectangle | Medium | [LeetCode 939](https://leetcode.com/problems/minimum-area-rectangle) | Coordinate geometry |
| Rectangle Area | Medium | [LeetCode 223](https://leetcode.com/problems/rectangle-area) | Intersection area |
| Erect the Fence | Hard | [LeetCode 587](https://leetcode.com/problems/erect-the-fence) | Convex hull |
| K Closest Points to Origin | Medium | [LeetCode 973](https://leetcode.com/problems/k-closest-points-to-origin) | Distance + heap |

### Recommended Practice Order
1. Start with Valid Square for basic distance calculations
2. Move to K Closest Points for practical application
3. Challenge yourself with Max Points on a Line for collinearity

## Related Topics

- [Arrays](../02-arrays/README.md) - Coordinate storage
- [Sorting](../11-sorting/README.md) - Convex hull preprocessing
- [Heaps](../09-heaps/README.md) - K closest points
- [Searching](../12-searching/README.md) - Binary search for geometric queries
