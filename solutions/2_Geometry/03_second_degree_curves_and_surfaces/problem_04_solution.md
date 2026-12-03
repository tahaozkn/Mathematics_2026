### Exercise 4. Parabola

## Question

For

$$
y^2 = 12x,
$$

identify the vertex, axis of symmetry, and opening direction. Find points on the parabola for $x = 3$ and use them to make a sketch.

## Solution

### Core Geometric Idea: Moving from the Equation of a Parabola to Its Basic Geometry

In the canonical equation of a parabola with vertex at the origin, one variable is squared while the other appears to the first power. Reading the geometry directly from $y^2 = 4px$ rests on three simple visual cues:
1. **Vertex (Origin Anchor):** Because neither $x$ nor $y$ has a linear shift term, the turning point sits at the origin $(0, 0)$.
2. **Axis of Symmetry (The Squared Variable):** Because $y$ is squared ($y^2 = (-y)^2$), replacing $y$ with $-y$ leaves the equation unchanged—meaning the curve is symmetric across the **$x$-axis** ($y = 0$).
3. **Opening Direction (Sign and Domain):** Because $y^2 \geq 0$ for all real $y$, the right-hand side $12x$ must also be non-negative ($x \geq 0$), forcing the parabola to open toward the **positive $x$-direction (to the right)**.

---

### 1. Identify Vertex, Axis of Symmetry, and Opening Direction

Compare $y^2 = 12x$ with the canonical horizontal parabola equation $y^2 = 4px$:
- **Vertex:** $(0, 0)$
- **Axis of Symmetry:** The $x$-axis, given by the equation $y = 0$
- **Opening Direction:** Opens **to the right** (toward $+x$), because the coefficient $4p = 12 > 0$ (specifically $p = 3$, placing the focus at $(3, 0)$ and directrix at $x = -3$)

---

### 2. Find Points on the Parabola for $x = 3$

Substitute $x = 3$ into $y^2 = 12x$:

$$
\begin{aligned}
y^2 &= 12(3) \\
y^2 &= 36 \\
y &= \pm \sqrt{36} \\
y &= \pm 6
\end{aligned}
$$

This gives two symmetric anchor points on the parabola:

$$
P_1 = (3, 6), \qquad P_2 = (3, -6)
$$

*(Geometrically, because $p = 3$, the vertical line $x = 3$ passes directly through the focus $(3, 0)$, making the segment between $(3, 6)$ and $(3, -6)$ the **latus rectum** of total width $12$.)*

---

### 3. Qualitative Sketch Description

- **Anchor at the Vertex:** Start at $(0, 0)$, where the curve has a vertical tangent (touching the $y$-axis smoothly without crossing into $x < 0$).
- **Plot the Guide Points:** Mark $(3, 6)$ in Quadrant I and $(3, -6)$ in Quadrant IV.
- **Draw the Curve:** Sketch a smooth, symmetric U-shaped branch opening to the right from $(0, 0)$, passing upward through $(3, 6)$ and downward through $(3, -6)$, widening steadily as $x$ increases.

---

## Verification

1. **Check the Vertex $(0, 0)$ in $y^2 = 12x$:**

$$
0^2 = 12(0) \implies 0 = 0
$$

2. **Check Both Anchor Points $(3, 6)$ and $(3, -6)$ in $y^2 = 12x$:**
   - **At $(3, 6)$:** $6^2 = 36$ and $12(3) = 36 \implies 36 = 36$.
   - **At $(3, -6)$:** $(-6)^2 = 36$ and $12(3) = 36 \implies 36 = 36$.

3. **Check Symmetry and Domain:**
   Replacing $y$ with $-y$ gives $(-y)^2 = 12x \implies y^2 = 12x$, confirming symmetry about $y = 0$, while $x = \frac{y^2}{12} \geq 0$ confirms the curve lies entirely in the right half-plane $x \geq 0$.
