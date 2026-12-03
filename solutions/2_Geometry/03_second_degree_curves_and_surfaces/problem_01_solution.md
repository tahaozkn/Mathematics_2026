### Exercise 1. Recognizing Curves from Canonical Form

## Question

Recognize the curves

1. $x^2 + y^2 = 9$,
2. $\frac{x^2}{16} + \frac{y^2}{9} = 1$,
3. $y^2 = 8x$,
4. $\frac{x^2}{9} - \frac{y^2}{4} = 1$.

For each one, identify the most important features and make a sketch. Explain which parts of the equation let you recognize the type of curve.

## Hints

- **Inspect Powers and Signs:** Check whether both $x$ and $y$ are squared (circle, ellipse, hyperbola) or if only one variable is squared while the other is linear (parabola).
- **Compare Coefficients and Connecting Signs:**
  - Equal positive coefficients with a $+$ sign $\implies$ **Circle** ($x^2 + y^2 = r^2$).
  - Unequal positive coefficients with a $+$ sign $\implies$ **Ellipse** ($\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$).
  - Opposite signs ($+$ and $-$) between squared terms $\implies$ **Hyperbola** ($\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$).
- **Find Key Anchor Points Before Sketching:** Always mark the center/vertex and the axis intercepts first. For the hyperbola, draw the central guide rectangle $[-a, a] \times [-b, b]$ and its diagonals (the asymptotes) before drawing the branches.

## Solution

### Core Geometric Idea: Building the Dictionary of Canonical Equations

Analytic geometry translates algebraic structures directly into geometric shapes. In two dimensions, second-degree equations centered at the origin simplify into four canonical forms, each governed by the powers and signs of $x$ and $y$:
- **Circle:** $x^2 + y^2 = r^2$ (both variables squared, added with equal positive coefficients)
- **Ellipse:** $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$ (both variables squared, added with unequal positive coefficients)
- **Parabola:** $y^2 = 4px$ or $x^2 = 4py$ (one variable squared, one variable linear)
- **Hyperbola:** $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$ (both variables squared, separated by a minus sign)

---

### 1. Circle: $x^2 + y^2 = 9$

- **How to Recognize It:** Both $x$ and $y$ are squared and summed with identical positive coefficients ($+1$), matching $x^2 + y^2 = r^2$.
- **Most Important Features:**
  - **Center:** $(0, 0)$ (no linear shift terms)
  - **Radius:** $r = \sqrt{9} = 3$
  - **Intercepts:** $(\pm 3, 0)$ and $(0, \pm 3)$

```text
               y
               ^
           (0,3) *
           .-' | '-.
         .'    |    '.
  (-3,0)*------+------*(3,0) ---> x
         '.  (0,0)  .'
           '-. | .-'
          (0,-3) *
