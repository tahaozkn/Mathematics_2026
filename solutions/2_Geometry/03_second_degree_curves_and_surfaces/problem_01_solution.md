### Exercise 1. Recognizing Curves from Canonical Form

## Question

Recognize the curves

$$
x^2 + y^2 = 9, \quad \frac{x^2}{16} + \frac{y^2}{9} = 1, \quad y^2 = 8x, \quad \frac{x^2}{9} - \frac{y^2}{4} = 1.
$$

For each one, identify the most important features and make a sketch. Explain which parts of the equation let you recognize the type of curve.

## Solution

### Core Geometric Idea: Building the Conic Section Dictionary

Every quadratic equation in two variables ($x$ and $y$) corresponds to a specific conic section. Recognizing these curves from their canonical (standard) equations requires inspecting three algebraic features:
1. **The Degrees and Powers:** Whether both variables are squared or only one.
2. **The Signs Between Terms:** Whether squared terms are added (yielding circles or ellipses) or subtracted (yielding hyperbolas).
3. **The Coefficients and Denominators:** Whether coefficients of squared terms are equal (circles), unequal and positive (ellipses), or mismatched in sign (hyperbolas).

---

### 1. The Circle: $x^2 + y^2 = 9$

- **Equation Cues:** Both $x$ and $y$ are squared, their coefficients are equal ($1$), and they are added together with a positive sign on the right-hand side.
- **Key Features:**
  - **Type:** Circle centered at the origin $(0, 0)$.
  - **Radius:** $r = \sqrt{9} = 3$.
  - **Symmetry:** Highly symmetric with respect to both coordinate axes and the origin.
- **Qualitative Sketch Description:** A symmetric round loop centered at $(0, 0)$ passing through the intercepts $(\pm 3, 0)$ and $(0, \pm 3)$.

---

### 2. The Ellipse: $\frac{x^2}{16} + \frac{y^2}{9} = 1$

- **Equation Cues:** Both $x$ and $y$ are squared, added together, and equated to $1$, but divided by *unequal* positive denominators ($16$ and $9$).
- **Key Features:**
  - **Type:** Ellipse centered at $(0, 0)$ with a horizontal major axis.
  - **Semi-axes:** $a = \sqrt{16} = 4$ along the $x$-axis; $b = \sqrt{9} = 3$ along the $y$-axis.
  - **Foci:** Located at $(\pm c, 0)$, where $c = \sqrt{a^2 - b^2} = \sqrt{16 - 9} = \sqrt{7}$.
- **Qualitative Sketch Description:** An oval stretched horizontally along the $x$-axis, intersecting the axes at $(\pm 4, 0)$ and $(0, \pm 3)$.

---

### 3. The Parabola: $y^2 = 8x$

- **Equation Cues:** Exactly one variable is squared ($y^2$) while the other is linear ($x$), with no constant offset.
- **Key Features:**
  - **Type:** Parabola opening to the right with vertex at $(0, 0)$.
  - **Focal Parameter:** $4p = 8 \implies p = 2$, meaning the focus is at $(2, 0)$ and the directrix is the vertical line $x = -2$.
  - **Symmetry:** Symmetric about the $x$-axis.
- **Qualitative Sketch Description:** A smooth U-shaped curve opening horizontally toward the positive $x$-direction, passing through the origin $(0, 0)$ and expanding symmetrically above and below the $x$-axis.

---

### 4. The Hyperbola: $\frac{x^2}{9} - \frac{y^2}{4} = 1$

- **Equation Cues:** Both variables are squared, equated to $1$, but separated by a **minus sign** (difference of squares).
- **Key Features:**
  - **Type:** Hyperbola centered at $(0, 0)$ with a horizontal transverse axis.
  - **Vertices:** $(\pm 3, 0)$ along the $x$-axis (notice that $y$ cannot equal $0$ when $|x| < 3$).
  - **Asymptotes:** The diagonal bounding lines $y = \pm \frac{b}{a}x = \pm \frac{2}{3}x$.
- **Qualitative Sketch Description:** Two opposing open branches opening left and right, anchored at vertices $(\pm 3, 0)$ and flattening out asymptotically toward the lines $y = \pm \frac{2}{3}x$.

---

## Verification

1. **Circle ($x^2 + y^2 = 9$):** Setting $x = 0$ gives $y^2 = 9 \implies y = \pm 3$; setting $y = 0$ gives $x^2 = 9 \implies x = \pm 3$. All points satisfy $\sqrt{x^2 + y^2} = 3$, confirming a constant radius.
2. **Ellipse ($\frac{x^2}{16} + \frac{y^2}{9} = 1$):** Substituting the extreme points $(\pm 4, 0)$ and $(0, \pm 3)$ yields exact identities ($1 + 0 = 1$ and $0 + 1 = 1$).
3. **Parabola ($y^2 = 8x$):** For any $x \geq 0$, $y = \pm\sqrt{8x}$, confirming horizontal symmetry and validity only for non-negative $x$.
4. **Hyperbola ($\frac{x^2}{9} - \frac{y^2}{4} = 1$):** As $x$ grows large, $\frac{y^2}{4} \approx \frac{x^2}{9} \implies y \approx \pm\frac{2}{3}x$, verifying the linear asymptote behavior.
