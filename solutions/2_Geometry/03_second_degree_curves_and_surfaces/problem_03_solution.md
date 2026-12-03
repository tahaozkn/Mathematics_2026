### Exercise 3. Ellipse

## Question

For

$$
\frac{x^2}{25} + \frac{y^2}{9} = 1,
$$

find the semiaxis lengths, the intercepts with the coordinate axes, and make a sketch. Explain along which axis the ellipse is more stretched and how this is visible in the equation.

## Solution

### Core Geometric Idea: Reading Size and Orientation Directly from Canonical Denominators

In the canonical equation of an ellipse centered at the origin,

$$
\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1,
$$

each variable is scaled by the square of its maximum reach from the center. Because the sum of the two non-negative fractions equals $1$, neither term can exceed $1$:
- When $y = 0$, $x$ reaches its maximum magnitude $|x| = a$.
- When $x = 0$, $y$ reaches its maximum magnitude $|y| = b$.

Therefore, **size** and **orientation** are read straight off the denominators without extra machinery: the square roots give the semiaxis lengths, and the variable sitting over the larger denominator identifies the direction of greater stretch.

---

### 1. Identify the Semiaxis Lengths

Compare $\frac{x^2}{25} + \frac{y^2}{9} = 1$ with the standard form $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$:
- **Horizontal semiaxis length ($x$-direction):**

$$
a^2 = 25 \implies a = \sqrt{25} = 5
$$

- **Vertical semiaxis length ($y$-direction):**

$$
b^2 = 9 \implies b = \sqrt{9} = 3
$$

Thus, the semiaxis lengths are **$5$** (semi-major axis) and **$3$** (semi-minor axis).

---

### 2. Find the Intercepts with the Coordinate Axes

1. **$x$-intercepts (set $y = 0$):**

$$
\frac{x^2}{25} + \frac{0^2}{9} = 1 \implies x^2 = 25 \implies x = \pm 5
$$

   The $x$-intercepts are **$(5, 0)$** and **$(-5, 0)$**.

2. **$y$-intercepts (set $x = 0$):**

$$
\frac{0^2}{25} + \frac{y^2}{9} = 1 \implies y^2 = 9 \implies y = \pm 3
$$

   The $y$-intercepts are **$(0, 3)$** and **$(0, -3)$**.

---

### 3. Determine Stretch Direction and How It Appears in the Equation

- **Direction of Greater Stretch:** The ellipse is more stretched **along the $x$-axis** (horizontally), spanning a total width of $2a = 10$ units compared to a total height of $2b = 6$ units.
- **How This Is Visible in the Equation:**
  1. **Direct Denominator Comparison:** The denominator under $x^2$ ($25$) is larger than the denominator under $y^2$ ($9$). Since $25 > 9 \implies 5 > 3$, the horizontal semiaxis $a$ is longer than the vertical semiaxis $b$.
  2. **Scaling Intuition:** Dividing $x^2$ by $25$ requires $x$ to grow larger (up to $\pm 5$) to contribute the same fraction toward the total sum of $1$ as $y$ does when divided by $9$ (where $y$ only needs to reach $\pm 3$).

---

### 4. Qualitative Sketch Description

- **Bounding Box:** The entire curve fits tightly inside the rectangle bounded by $x = \pm 5$ and $y = \pm 3$.
- **Shape and Symmetry:** A smooth, closed oval centered at $(0, 0)$, symmetric across both the $x$-axis and $y$-axis, widest horizontally between $(-5, 0)$ and $(5, 0)$ and narrowest vertically between $(0, -3)$ and $(0, 3)$.

---

## Verification

1. **Check All Four Intercepts in the Original Equation:**
   - At $(\pm 5, 0)$: $\frac{(\pm 5)^2}{25} + \frac{0^2}{9} = \frac{25}{25} + 0 = 1$.
   - At $(0, \pm 3)$: $\frac{0^2}{25} + \frac{(\pm 3)^2}{9} = 0 + \frac{9}{9} = 1$.

2. **Check Domain and Range Bounds:**
   Rearranging the equation gives $y^2 = 9\left(1 - \frac{x^2}{25}\right)$. Since $y^2 \geq 0$, we must have $1 - \frac{x^2}{25} \geq 0 \implies -5 \leq x \leq 5$. Similarly, $x^2 = 25\left(1 - \frac{y^2}{9}\right) \geq 0 \implies -3 \leq y \leq 3$, confirming the exact extent and horizontal orientation of the ellipse.
