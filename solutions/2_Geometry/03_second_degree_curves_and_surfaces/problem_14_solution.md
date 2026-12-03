### Exercise 14. Cone and Cylinder

## Question

Compare

$$
x^2 + y^2 = z^2
$$

and

$$
x^2 + y^2 = 4.
$$

For each surface, describe the cross-sections $z = c$, $x = 0$, and $y = 0$, make a sketch, and explain why the radius of the cross-section depends on $z$ in the first case but is constant in the second.

## Solution

### Core Geometric Idea: Coupling vs. Decoupling the Vertical Coordinate

Both surfaces are rotationally symmetric around the $z$-axis because $x$ and $y$ appear only through the radial distance squared, $r^2 = x^2 + y^2$. The difference between a **cone** and a **cylinder** comes down to whether the height $z$ enters the equation:
1. **The Cone ($x^2 + y^2 = z^2$):** The variable $z$ is explicitly coupled to $x^2 + y^2$. As you move away from the origin along the $z$-axis, the radial cross-section scales linearly with $|z|$ ($r = |z|$), pinching to a vertex at $z = 0$.
2. **The Cylinder ($x^2 + y^2 = 4$):** The variable $z$ is completely absent from the equation. Because $z$ is unconstrained, the same circular cross-section of radius $2$ repeats identically at every height, sweeping out a straight vertical tube.

---

### 1. Surface 1: The Circular Cone ($x^2 + y^2 = z^2$)

#### A. Planar Cross-Sections
- **Horizontal Cross-Sections ($z = c$):**
  Substituting $z = c$ gives $x^2 + y^2 = c^2$.
  - If $c = 0$: $x^2 + y^2 = 0$, which collapses to a **single point** (the vertex) at the origin $(0, 0, 0)$.
  - If $c \neq 0$: A **circle** centered on the $z$-axis at height $c$ with radius $r = \sqrt{c^2} = |c|$.
- **Vertical Cross-Section $x = 0$ (The $yz$-plane):**
  Substituting $x = 0$ gives $y^2 = z^2 \implies z = \pm y$. This yields **two intersecting straight lines** passing through the origin at $45^\circ$ angles.
- **Vertical Cross-Section $y = 0$ (The $xz$-plane):**
  Substituting $y = 0$ gives $x^2 = z^2 \implies z = \pm x$. Again, this yields **two intersecting straight lines** through the origin.

#### B. Qualitative Sketch Description
- **Double-Napped Cone:** Two symmetrical cones meeting tip-to-tip at the vertex $(0, 0, 0)$—one opening upward ($z > 0$) and one opening downward ($z < 0$) around the $z$-axis, with straight-line sides inclined at $45^\circ$ to the axes.

---

### 2. Surface 2: The Circular Cylinder ($x^2 + y^2 = 4$)

#### A. Planar Cross-Sections
- **Horizontal Cross-Sections ($z = c$):**
  For any real height $c \in (-\infty, \infty)$, the equation remains $x^2 + y^2 = 4$. This is a **circle** centered at $(0, 0, c)$ with a constant radius $r = \sqrt{4} = 2$.
- **Vertical Cross-Section $x = 0$ (The $yz$-plane):**
  Substituting $x = 0$ gives $y^2 = 4 \implies y = \pm 2$. This yields **two parallel vertical lines** ($y = 2$ and $y = -2$) running parallel to the $z$-axis.
- **Vertical Cross-Section $y = 0$ (The $xz$-plane):**
  Substituting $y = 0$ gives $x^2 = 4 \implies x = \pm 2$. This also yields **two parallel vertical lines** ($x = 2$ and $x = -2$) parallel to the $z$-axis.

#### B. Qualitative Sketch Description
- **Infinite Vertical Tube:** A hollow, straight-walled cylinder centered along the $z$-axis, maintaining a uniform circular profile of radius $2$ from $z = -\infty$ to $z = +\infty$.

---

### 3. Why the Radius Depends on $z$ in the Cone but Is Constant in the Cylinder

In cylindrical coordinates, the distance of any point $(x, y, z)$ from the $z$-axis is given by $r = \sqrt{x^2 + y^2}$:
- **In the Cone ($r^2 = z^2 \implies r = |z|$):** The height $z$ directly governs the right-hand side of the circle equation. Moving up or down in $z$ scales the allowable distance $r$ from the central axis proportionally, forcing the cross-sections to widen linearly as $|z|$ grows and pinch to $r = 0$ at $z = 0$.
- **In the Cylinder ($r^2 = 4 \implies r = 2$):** The variable $z$ does not appear in the equation at all (a "free variable"). Any point $(x, y)$ on the base circle $x^2 + y^2 = 4$ satisfies the surface equation regardless of its $z$-coordinate, translating the exact same circle vertically without any expansion or contraction.

---

## Verification

1. **Cone Boundary & Slice Check:**
   - At $z = 0$: $x^2 + y^2 = 0^2 \implies (x, y) = (0, 0)$, verifying the single vertex point.
   - At $z = -3$: $x^2 + y^2 = (-3)^2 = 9$, giving a circle of radius $r = |-3| = 3$. Points such as $(3, 0, -3)$ satisfy $3^2 + 0^2 = (-3)^2$.

2. **Cylinder Invariance Check:**
   - At $z = 0$ and $z = 100$: Substituting $(2, 0, 0)$ and $(2, 0, 100)$ into $x^2 + y^2 = 4$ yields $2^2 + 0^2 = 4$ in both cases, confirming that radius $r = 2$ is strictly independent of $z$.
