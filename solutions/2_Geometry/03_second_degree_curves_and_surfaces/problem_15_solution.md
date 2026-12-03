### Exercise 15. Recognition and Sketch Without a Given Name

## Question

Consider the two equations:

$$
4x^2 + 9y^2 - 8x + 36y + 4 = 0,
$$

$$
4x^2 + y^2 = z^2.
$$

For the first equation, reduce it to canonical form, recognize the curve, give its most important features, and make a sketch.

For the second equation, do not begin by using a ready-made name for the surface. First describe the cross-sections $z = c$ and the cross-sections by the planes $x = 0$ and $y = 0$, paying attention to the different scales along the axes. Only then identify the surface and make a sketch.

## Solution

### Core Geometric Idea: Applying Both Canonical Reduction and Cross-Section Synthesis

This problem pairs the two central tools of analytic geometry:
1. **In 2D (Algebraic Reduction):** Completing the square strips away coordinate translations so that center, orientation, and semiaxis lengths can be read straight from the canonical denominators.
2. **In 3D (Geometric Synthesis):** When a surface has unequal scaling coefficients ($4x^2 + y^2 = z^2$), slicing it horizontally and vertically reveals how elliptical cross-sections expand linearly with height—allowing us to deduce the surface's true identity from first principles rather than memorization.

---

### Part 1: Reducing and Recognizing $4x^2 + 9y^2 - 8x + 36y + 4 = 0$

#### 1. Reduce to Canonical Form
Group the $x$-terms and $y$-terms together, factor out their leading coefficients, and move the constant term to the right-hand side:

$$
4(x^2 - 2x) + 9(y^2 + 4y) = -4
$$

Complete the square inside each parenthesis:
- **For $x^2 - 2x$:** Half of $-2$ is $-1$, and $(-1)^2 = 1$. Adding $1$ inside adds $4(1) = 4$ to the left-hand side.
- **For $y^2 + 4y$:** Half of $4$ is $2$, and $2^2 = 4$. Adding $4$ inside adds $9(4) = 36$ to the left-hand side.

Balance both sides of the equation:

$$
\begin{aligned}
4(x^2 - 2x + 1) + 9(y^2 + 4y + 4) &= -4 + 4 + 36 \\
4(x - 1)^2 + 9(y + 2)^2 &= 36
\end{aligned}
$$

Divide every term by $36$ to obtain the canonical equation:

$$
\frac{(x - 1)^2}{9} + \frac{(y + 2)^2}{4} = 1
$$

#### 2. Curve Recognition and Most Important Features
- **Curve Type:** Shifted **ellipse** with a horizontal major axis.
- **Center:** $(h, k) = (1, -2)$.
- **Semiaxis Lengths:**
  - Horizontal semi-major axis: $a = \sqrt{9} = 3$ (along the $x$-direction).
  - Vertical semi-minor axis: $b = \sqrt{4} = 2$ (along the $y$-direction).
- **Vertices and Co-vertices:**
  - Horizontal endpoints (vertices): $(1 \pm 3, -2) \implies (4, -2)$ and $(-2, -2)$.
  - Vertical endpoints (co-vertices): $(1, -2 \pm 2) \implies (1, 0)$ and $(1, -4)$.
- **Foci:** Located at $(h \pm c, k)$, where $c = \sqrt{a^2 - b^2} = \sqrt{9 - 4} = \sqrt{5}$, giving $(1 \pm \sqrt{5}, -2)$.

#### 3. Qualitative Sketch Description
- **Bounding Box:** Centered at $(1, -2)$ in Quadrant IV, spanning horizontally from $x = -2$ to $x = 4$ (total width $6$) and vertically from $y = -4$ to $y = 0$ (total height $4$).
- **Tangent Contact:** The top of the oval touches the $x$-axis tangentially at $(1, 0)$, while its left end crosses into Quadrant III to reach $(-2, -2)$.

---

### Part 2: Cross-Section Analysis and Identification of $4x^2 + y^2 = z^2$

#### 1. Horizontal Cross-Sections ($z = c$)
Fix the height at $z = c$:

$$
4x^2 + y^2 = c^2
$$

- **When $c = 0$:** $4x^2 + y^2 = 0$. Since both $4x^2 \ge 0$ and $y^2 \ge 0$, the only real solution is $(x, y) = (0, 0)$. The cross-section is a **single point** at the origin $(0, 0, 0)$.
- **When $c \neq 0$:** Divide both sides by $c^2$ to put the slice into canonical 2D form:

$$
\frac{x^2}{(c/2)^2} + \frac{y^2}{c^2} = 1
$$

  - **Shape:** For every nonzero height $c$, the cross-section is an **ellipse** centered on the $z$-axis at $(0, 0, c)$.
  - **Scale Comparison Along Axes:** The semiaxis along the $x$-direction is $a_x = \frac{|c|}{2}$, whereas the semiaxis along the $y$-direction is $a_y = |c|$. Thus, every horizontal slice is **twice as wide along the $y$-axis as it is along the $x$-axis** ($1:2$ aspect ratio), and both semiaxes grow linearly with $|c|$.

#### 2. Vertical Cross-Sections ($x = 0$ and $y = 0$)
- **Plane $x = 0$ (The $yz$-plane):**

$$
4(0)^2 + y^2 = z^2 \implies z^2 = y^2 \implies z = \pm y
$$

  This yields **two intersecting straight lines** passing through the origin at a $45^\circ$ angle to the $y$- and $z$-axes (slope $\frac{\Delta z}{\Delta y} = \pm 1$).

- **Plane $y = 0$ (The $xz$-plane):**

$$
4x^2 + (0)^2 = z^2 \implies z^2 = 4x^2 \implies z = \pm 2x
$$

  This yields **two steeper intersecting straight lines** passing through the origin with slope $\frac{\Delta z}{\Delta x} = \pm 2$ (rising twice as fast per unit of $x$ as the lines in the $yz$-plane).

#### 3. Surface Identification
Because the surface is formed by straight lines passing through a single apex at $(0, 0, 0)$ while its horizontal cross-sections are ellipses that scale linearly with $|z|$, the surface is an **elliptic cone** (specifically, a double-napped elliptic cone opening along the $z$-axis).

#### 4. Qualitative Sketch Description
- **Apex & Double Nappes:** Two symmetrical cones meeting tip-to-tip at $(0, 0, 0)$—one opening upward ($z > 0$) and one downward ($z < 0$) around the $z$-axis.
- **Asymmetric Profile:** Viewed from the side along the $x$-axis (showing the $yz$-plane), the cone flares out widely at $45^\circ$; viewed from the side along the $y$-axis (showing the $xz$-plane), the cone appears narrower and steeper, compressed to half the width in the $x$-direction.

---

## Verification

1. **Part 1 (Shifted Ellipse) Endpoint Checks:**
   - Substituting the top vertex $(1, 0)$ into the original general equation:
     $$4(1)^2 + 9(0)^2 - 8(1) + 36(0) + 4 = 4 + 0 - 8 + 0 + 4 = 0 \quad (\text{Verified})$$
   - Substituting the right vertex $(4, -2)$ into the original general equation:
     $$4(4)^2 + 9(-2)^2 - 8(4) + 36(-2) + 4 = 64 + 36 - 32 - 72 + 4 = 104 - 104 = 0 \quad (\text{Verified})$$

2. **Part 2 (Elliptic Cone) Scaling & Line Checks:**
   - At height $z = 2$, the horizontal slice is $4x^2 + y^2 = 4 \implies x^2 + \frac{y^2}{4} = 1$.
   - The $x$-intercept on this slice is $(1, 0, 2)$, which lies on the $xz$-plane generator line $z = 2x$ ($2 = 2(1)$).
   - The $y$-intercept on this slice is $(0, 2, 2)$, which lies on the $yz$-plane generator line $z = y$ ($2 = 2$), confirming both the $1:2$ elliptical aspect ratio and the linear conical boundary.
