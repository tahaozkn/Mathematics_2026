### Exercise 7. Classifying a Second-Degree Equation

## Question

Determine the type of object described by:
1. $4x^2 + 9y^2 = 36$,
2. $x^2 - y^2 = 1$,
3. $x^2 - 4y = 0$,
4. $x^2 + y^2 + 1 = 0$.

In the last case, explain why there are no real points.

## Solution

### Core Geometric Idea: Algebraic Signatures and Real Solutions

Classifying quadratic equations in two variables relies on inspecting the **algebraic signature**—the powers, signs, and structural arrangement of the variables:
1. **The Elliptic Sign ($+$):** When both $x$ and $y$ are squared and added with positive coefficients, the curve is bounded (an ellipse or circle). If the right-hand side is negative, no real solutions exist.
2. **The Hyperbolic Sign ($-$):** When both variables are squared but separated by a minus sign, the curve opens infinitely in opposite directions (a hyperbola).
3. **The Parabolic Power ($1$ squared, $1$ linear):** When exactly one variable is squared and the other appears only to the first power, the curve is unbounded and opens in a single direction (a parabola).

---

### Step-by-Step Classification

#### 1. $4x^2 + 9y^2 = 36$
- **Algebraic Reduction:** Divide every term by $36$:

$$
\frac{4x^2}{36} + \frac{9y^2}{36} = 1 \implies \frac{x^2}{9} + \frac{y^2}{4} = 1
$$

- **Classification:** **Ellipse** centered at $(0, 0)$ with horizontal semiaxis $a = 3$ and vertical semiaxis $b = 2$.

#### 2. $x^2 - y^2 = 1$
- **Algebraic Structure:** Both variables are squared and separated by a difference (minus sign) with a positive constant on the right.
- **Classification:** **Hyperbola** centered at $(0, 0)$ with vertices at $(\pm 1, 0)$ and asymptotes $y = \pm x$.

#### 3. $x^2 - 4y = 0$
- **Algebraic Structure:** Rearranges to $x^2 = 4y$, where $x$ is squared and $y$ is linear ($1$st power).
- **Classification:** **Parabola** with vertex at $(0, 0)$ opening upward (toward the positive $y$-axis), with focal parameter $4p = 4 \implies p = 1$.

#### 4. $x^2 + y^2 + 1 = 0$
- **Algebraic Reduction:** Move the constant to the right-hand side:

$$
x^2 + y^2 = -1
$$

- **Classification:** **Empty Set (No Real Locus / Imaginary Circle)**.
- **Why There Are No Real Points:** For any real numbers $x, y \in \mathbb{R}$, their squares are non-negative ($x^2 \geq 0$ and $y^2 \geq 0$). Therefore, their sum must also be non-negative:

$$
x^2 + y^2 \geq 0
$$

  Because the equation demands that their sum equals $-1$—a strictly negative number—no real coordinate pair $(x, y)$ can ever satisfy the equality.

---

## Verification

1. **Ellipse ($4x^2 + 9y^2 = 36$):** Testing intercepts gives $(\pm 3, 0)$ and $(0, \pm 2)$, both satisfying the equation perfectly.
2. **Hyperbola ($x^2 - y^2 = 1$):** Testing vertices $(\pm 1, 0)$ yields $1^2 - 0^2 = 1$, which is valid.
3. **Parabola ($x^2 = 4y$):** Testing points like $(2, 1)$ or $(-2, 1)$ yields $2^2 = 4(1)$, confirming they lie on the curve.
4. **Empty Set ($x^2 + y^2 = -1$):** Since squares of real numbers cannot be negative, the left-hand side has a minimum value of $0$ (at the origin $(0, 0)$), making $-1$ completely unattainable in the real plane.
