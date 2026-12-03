### Exercise 13. Intersection of a Sphere and a Plane

## Question

Given the sphere

$$
x^2 + y^2 + z^2 = 25
$$

and the plane $z = 3$, find the equation of the intersection curve and its radius. Then describe what happens for $z = c$ depending on $c$.

## Solution

### Core Geometric Idea: Slicing a 3D Sphere with a Flat Plane

When a plane slices through a sphere, the intersection is always a circle (or a single point/empty set in degenerate cases). By substituting the plane's constant coordinate into the sphere's equation, we isolate the remaining variables, directly revealing the radius and position of the resulting 2D cross-section.

---

### 1. Intersection for the Plane $z = 3$

1. **Substitute $z = 3$ into the sphere equation:**

$$
x^2 + y^2 + (3)^2 = 25
$$

$$
x^2 + y^2 + 9 = 25
$$

2. **Simplify to find the curve's equation:**

$$
x^2 + y^2 = 16
$$

3. **Identify the Geometry:**
   - **Equation of the intersection curve:** $x^2 + y^2 = 16$ in the parallel plane $z = 3$.
   - **Radius:** $r = \sqrt{16} = 4$. 
   - **Center of the slice:** $(0, 0, 3)$, located $3$ units straight up along the $z$-axis from the sphere's center at $(0, 0, 0)$.

---

### 2. General Behavior for Planes $z = c$

Substitute a general constant height $z = c$ into the sphere equation:

$$
x^2 + y^2 + c^2 = 25 \implies x^2 + y^2 = 25 - c^2
$$

The nature of the intersection depends entirely on the value of the right-hand side $25 - c^2$:

1. **When $|c| < 5$ (The Cutting Plane Intersects the Interior):**
   - The term $25 - c^2$ is strictly positive.
   - **Result:** The intersection is a **circle** with radius $r = \sqrt{25 - c^2}$. As $|c|$ increases from $0$ to $5$, the circle's radius shrinks smoothly from $5$ down to $0$.

2. **When $|c| = 5$ (Tangent Planes at the Poles):**
   - The term $25 - c^2 = 0$, yielding $x^2 + y^2 = 0$.
   - **Result:** The intersection collapses to a **single point**—the north pole $(0, 0, 5)$ or south pole $(0, 0, -5)$ where the plane grazes the sphere.

3. **When $|c| > 5$ (Planes Outside the Sphere):**
   - The term $25 - c^2$ is strictly negative, requiring the sum of squares to equal a negative number ($x^2 + y^2 < 0$).
   - **Result:** The intersection is the **empty set** (no real points), because the plane sits entirely outside the bounds of the sphere.

---

## Verification

1. **Check a Point on the Intersection Circle ($z = 3$):**
   Consider the point $P = (4, 0, 3)$.
   - **On the plane:** $z = 3$ (satisfied).
   - **On the sphere:** $4^2 + 0^2 + 3^2 = 16 + 0 + 9 = 25$ (satisfied).
   - **On the intersection curve:** $4^2 + 0^2 = 16$ (satisfied, radius $r = 4$).

2. **Check Boundary Extreme ($c = 5$):**
   For $z = 5$, the sphere equation gives $x^2 + y^2 + 5^2 = 25 \implies x^2 + y^2 = 0 \implies (x, y) = (0, 0)$, confirming the intersection is strictly the single point $(0, 0, 5)$.
