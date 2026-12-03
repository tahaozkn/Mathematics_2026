### Exercise 9. Ellipsoid and Its Cross-Sections

## Question

Consider

$$
\frac{x^2}{9} + \frac{y^2}{4} + \frac{z^2}{16} = 1.
$$

Give the semiaxis lengths, describe the cross-section $z = 0$, and explain how the cross-sections $z = c$ change for $|c| < 4$.

## Solution

### Core Geometric Idea: Understanding 3D Surfaces Through 2D Slices

Visualizing three-dimensional surfaces from an algebraic equation can be challenging. The most powerful tool for analyzing a quadric surface like an ellipsoid is the method of **planar cross-sections (slices)**. By fixing one coordinate variable (e.g., setting $z = c$), we reduce the 3D equation into a simpler 2D curve in the remaining coordinates, revealing the surface's shape level by level like contours on a topographical map.

---

### 1. Identify the Semiaxis Lengths

Compare the given equation with the canonical ellipsoid equation:

$$
\frac{x^2}{a^2} + \frac{y^2}{b^2} + \frac{z^2}{c^2} = 1
$$

Taking the square roots of the denominators yields the maximum reach (semiaxis lengths) along each coordinate axis:
- **Along the $x$-axis:** $a^2 = 9 \implies a = 3$
- **Along the $y$-axis:** $b^2 = 4 \implies b = 2$
- **Along the $z$-axis:** $c^2 = 16 \implies c = 4$

Thus, the ellipsoid stretches $3$ units horizontally in $x$, $2$ units horizontally in $y$, and $4$ units vertically in $z$.

---

### 2. Describe the Cross-Section $z = 0$

Substitute $z = 0$ into the ellipsoid equation:

$$
\frac{x^2}{9} + \frac{y^2}{4} + \frac{0^2}{16} = 1 \implies \frac{x^2}{9} + \frac{y^2}{4} = 1
$$

- **Geometric Shape:** An **ellipse** lying in the $xy$-plane ($z = 0$) centered at the origin $(0, 0)$.
- **Semiaxes of the Slice:** A horizontal semiaxis of $3$ along the $x$-axis and a vertical semiaxis of $2$ along the $y$-axis.

---

### 3. Describe the Cross-Sections $z = c$ for $|c| < 4$

Substitute a constant height $z = c$ (where $-4 < c < 4$) into the equation:

$$
\frac{x^2}{9} + \frac{y^2}{4} + \frac{c^2}{16} = 1
$$

Rearrange terms by moving $\frac{c^2}{16}$ to the right-hand side:

$$
\frac{x^2}{9} + \frac{y^2}{4} = 1 - \frac{c^2}{16}
$$

Since $|c| < 4$, we know $c^2 < 16$, which means the right-hand side is strictly positive: $1 - \frac{c^2}{16} > 0$. Let $k^2 = 1 - \frac{c^2}{16}$ (where $0 < k \le 1$). Dividing through by $k^2$ yields the standard ellipse form:

$$
\frac{x^2}{9\left(1 - \frac{c^2}{16}\right)} + \frac{y^2}{4\left(1 - \frac{c^2}{16}\right)} = 1
$$

- **Behavior and Shape:** For any fixed height $c$ within the interval $(-4, 4)$, the cross-section is an **ellipse** parallel to the $xy$-plane.
- **How They Change:** As $|c|$ increases from $0$ up toward $4$, the scaling factor $1 - \frac{c^2}{16}$ shrinks smoothly toward $0$. Consequently, the ellipses **shrink in size** while maintaining their proportional aspect ratio ($3:2$), eventually collapsing down to a single point at the poles when $z = \pm 4$.

---

## Verification

1. **Check Boundary Poles ($z = \pm 4$):**
   Substituting $z = 4$ gives $\frac{x^2}{9} + \frac{y^2}{4} + \frac{4^2}{16} = 1 \implies \frac{x^2}{9} + \frac{y^2}{4} = 0$, which has the unique real solution $(x, y) = (0, 0)$, confirming the ellipsoid terminates at the single points $(0, 0, 4)$ and $(0, 0, -4)$.

2. **Check a Specific Intermediate Slice ($c = 2$):**
   For $z = 2$, the equation becomes $\frac{x^2}{9} + \frac{y^2}{4} + \frac{2^2}{16} = 1 \implies \frac{x^2}{9} + \frac{y^2}{4} = 1 - \frac{4}{16} = \frac{3}{4}$. Dividing by $\frac{3}{4}$ yields:
   
   $$
   \frac{x^2}{\frac{27}{4}} + \frac{y^2}{3} = 1
   $$
   
   This describes an ellipse with semiaxes $\sqrt{\frac{27}{4}} = \frac{3\sqrt{3}}{2} \approx 2.598$ and $\sqrt{3} \approx 1.732$, which are scaled down proportionally from the base semiaxes $3$ and $2$ by a factor of $\frac{\sqrt{3}}{2} \approx 0.866$, matching the expected geometric shrinkage.
