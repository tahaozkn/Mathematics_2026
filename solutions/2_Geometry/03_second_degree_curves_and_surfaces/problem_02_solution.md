### Exercise 2. Circle by Completing the Square

## Question

Reduce

$$
x^2 + y^2 - 6x + 4y - 3 = 0
$$

to canonical form. Find the center and radius, then substitute two simple points from the circle into both forms of the equation.

## Solution

### Core Geometric Idea: Completing the Square as Coordinate Translation

A general quadratic equation like $x^2 + y^2 - 6x + 4y - 3 = 0$ disguises a simple circle by shifting its center away from the origin $(0, 0)$. **Completing the square** is the algebraic mechanism that reverses this shift—regrouping linear and quadratic terms into perfect squares $(x - h)^2 + (y - k)^2 = r^2$ so that the circle's geometric center $(h, k)$ and true radius $r$ become immediately visible.

---

### 1. Group Variables and Isolate the Constant

Move the constant term to the right-hand side and group the $x$-terms and $y$-terms separately:

$$
(x^2 - 6x) + (y^2 + 4y) = 3
$$

---

### 2. Complete the Square for Both Variables

To convert $x^2 + bx$ into a perfect square, add $\left(\frac{b}{2}\right)^2$ to both sides of the equation:
- **For the $x$-terms ($x^2 - 6x$):** Half of $-6$ is $-3$, and $(-3)^2 = 9$.
- **For the $y$-terms ($y^2 + 4y$):** Half of $4$ is $2$, and $2^2 = 4$.

Add $9 + 4 = 13$ to both sides to preserve equality:

$$
(x^2 - 6x + 9) + (y^2 + 4y + 4) = 3 + 9 + 4
$$

Factor each trinomial into a squared binomial:

$$
(x - 3)^2 + (y + 2)^2 = 16
$$

---

### 3. Extract the Center and Radius

Comparing $(x - 3)^2 + (y + 2)^2 = 16$ with the canonical circle equation $(x - h)^2 + (y - k)^2 = r^2$:
- **Center:** $(h, k) = (3, -2)$
- **Radius:** $r = \sqrt{16} = 4$

---

## Verification

Pick two simple points on the circle by stepping directly along the horizontal or vertical axes from the center $(3, -2)$ by distance $r = 4$:

1. **Test Point 1 ($4$ units right of center): $P_1 = (3 + 4, -2) = (7, -2)$**
   - **Canonical form:** $(7 - 3)^2 + (-2 + 2)^2 = 4^2 + 0^2 = 16$ (Matches $16$).
   - **General form:** $(7)^2 + (-2)^2 - 6(7) + 4(-2) - 3 = 49 + 4 - 42 - 8 - 3 = 0$ (Matches $0$).

2. **Test Point 2 ($4$ units up from center): $P_2 = (3, -2 + 4) = (3, 2)$**
   - **Canonical form:** $(3 - 3)^2 + (2 + 2)^2 = 0^2 + 4^2 = 16$ (Matches $16$).
   - **General form:** $(3)^2 + (2)^2 - 6(3) + 4(2) - 3 = 9 + 4 - 18 + 8 - 3 = 0$ (Matches $0$).

Both points satisfy both equations identically, confirming the algebraic reduction and geometric parameters.
