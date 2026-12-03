### Exercise 6. Shifted Ellipse

## Question

Reduce

$$
4x^2 + 9y^2 - 16x + 18y - 11 = 0
$$

to canonical form. Give the center and semiaxis lengths. Check that substituting the coordinates of the center into the left-hand side gives a value consistent with the form you obtained.

## Solution

### Core Geometric Idea: Completing the Square for Shifted Conics

When second-degree terms have unequal positive coefficients ($4x^2$ and $9y^2$) accompanied by linear offset terms ($-16x$ and $+18y$), the curve is a shifted ellipse. **Completing the square** independently in both $x$ and $y$ isolates the coordinate shifts $(x - h)^2$ and $(y - k)^2$, transforming a cluttered general equation into the clean canonical form:

$$
\frac{(x - h)^2}{a^2} + \frac{(y - k)^2}{b^2} = 1
$$

---

### 1. Group Variables by Coordinate

Group the $x$-terms and $y$-terms, factoring out the leading coefficients of $x^2$ and $y^2$:

$$
4(x^2 - 4x) + 9(y^2 + 2y) = 11
$$

---

### 2. Complete the Square Inside Each Group

- **For the $x$-group ($x^2 - 4x$):** Half of $-4$ is $-2$, and $(-2)^2 = 4$. Adding $4$ inside the parenthesis adds $4 \times 4 = 16$ to the total left-hand side.
- **For the $y$-group ($y^2 + 2y$):** Half of $2$ is $1$, and $1^2 = 1$. Adding $1$ inside the parenthesis adds $9 \times 1 = 9$ to the total left-hand side.

Balance the equation by adding $16$ and $9$ to the right-hand side as well:

$$
4(x^2 - 4x + 4) + 9(y^2 + 2y + 1) = 11 + 4(4) + 9(1)
$$

$$
4(x - 2)^2 + 9(y + 1)^2 = 11 + 16 + 9
$$

$$
4(x - 2)^2 + 9(y + 1)^2 = 36
$$

---

### 3. Divide by the Constant to Reach Canonical Form

Divide every term by $36$ to set the right-hand side equal to $1$:

$$
\frac{4(x - 2)^2}{36} + \frac{9(y + 1)^2}{36} = \frac{36}{36}
$$

Simplifying the fractions yields the canonical equation:

$$
\frac{(x - 2)^2}{9} + \frac{(y + 1)^2}{4} = 1
$$

---

### 4. Extract Center and Semiaxis Lengths

Comparing $\frac{(x - 2)^2}{9} + \frac{(y + 1)^2}{4} = 1$ with the standard shifted ellipse form $\frac{(x - h)^2}{a^2} + \frac{(y - k)^2}{b^2} = 1$:
- **Center:** $(h, k) = (2, -1)$
- **Horizontal semiaxis length:** $a^2 = 9 \implies a = 3$
- **Vertical semiaxis length:** $b^2 = 4 \implies b = 2$

---

## Verification

1. **Check Center Substitution:**
   Substitute the center coordinates $(x, y) = (2, -1)$ into the left-hand side of our intermediate completed form, $4(x - 2)^2 + 9(y + 1)^2 - 36$:

$$
4(2 - 2)^2 + 9(-1 + 1)^2 - 36 = 4(0) + 9(0) - 36 = -36
$$

   Alternatively, substituting $(2, -1)$ into the original general form $4x^2 + 9y^2 - 16x + 18y - 11$:

$$
4(2)^2 + 9(-1)^2 - 16(2) + 18(-1) - 11 = 16 + 9 - 32 - 18 - 11 = 25 - 61 = -36
$$

   Both evaluations yield $-36$, confirming that the center $(2, -1)$ satisfies the pre-scaled ellipse equation and sits perfectly at the core of the coordinate shift.

2. **Check Intercept Offsets from Center:**
   Stepping outward from the center $(2, -1)$ by the semiaxis lengths $a = 3$ and $b = 2$:
   - **Horizontal extremes:** $(2 \pm 3, -1) = (5, -1)$ and $(-1, -1)$. Plugging $(5, -1)$ into the canonical form: $\frac{(5-2)^2}{9} + \frac{(-1+1)^2}{4} = \frac{9}{9} + 0 = 1$.
   - **Vertical extremes:** $(2, -1 \pm 2) = (2, 1)$ and $(2, -3)$. Plugging $(2, 1)$ into the canonical form: $\frac{(2-2)^2}{9} + \frac{(1+1)^2}{4} = 0 + \frac{4}{4} = 1$.
   
   All extreme points verify correctly.
