### Exercise 9. One-Sided Limits and an Asymptote

## Question

Analyze the left-hand and right-hand limits of

$$f(x) = \frac{1}{x - 2}$$

as $x \to 2$. Does the two-sided limit exist? Interpret the result on a sketch of the graph and identify the vertical asymptote.

## Solution

### Core Intuition: Dividing a Nonzero Constant by a Vanishing Quantity

At $x = 2$, the denominator of $f(x) = \frac{1}{x - 2}$ becomes zero while the numerator remains fixed at $1$. Unlike a $\frac{0}{0}$ indeterminate form (which hides a cancelable hole), a $\frac{1}{0}$ form means the fraction's magnitude explodes without bound.

Crucially, the **sign** of the explosion depends on which side of $x = 2$ we approach from:
1. Approaching from the **left** ($x < 2$) makes $x - 2$ tiny and **negative**, driving $f(x)$ toward $-\infty$.
2. Approaching from the **right** ($x > 2$) makes $x - 2$ tiny and **positive**, driving $f(x)$ toward $+\infty$.

---

### 1. One-Sided Limit Analysis as $x \to 2$

#### Left-Hand Limit ($x \to 2^-$)
When $x$ approaches $2$ from values strictly less than $2$ ($x < 2$):
- The difference $x - 2$ is strictly negative ($x - 2 < 0$) and approaches $0$ ($x - 2 \to 0^-$).
- Dividing the positive constant $1$ by an arbitrarily small negative number produces an arbitrarily large negative number:

$$\lim_{x \to 2^-} \frac{1}{x - 2} = -\infty$$

#### Right-Hand Limit ($x \to 2^+$)
When $x$ approaches $2$ from values strictly greater than $2$ ($x > 2$):
- The difference $x - 2$ is strictly positive ($x - 2 > 0$) and approaches $0$ ($x - 2 \to 0^+$).
- Dividing the positive constant $1$ by an arbitrarily small positive number produces an arbitrarily large positive number:

$$\lim_{x \to 2^+} \frac{1}{x - 2} = +\infty$$

---

### 2. Existence of the Two-Sided Limit

A two-sided limit $\lim_{x \to c} f(x)$ exists (as a finite number, or even as an infinite limit) only when the left-hand and right-hand behaviors agree. Here:

$$\lim_{x \to 2^-} \frac{1}{x - 2} = -\infty \neq +\infty = \lim_{x \to 2^+} \frac{1}{x - 2}$$

Because the two one-sided limits diverge in opposite directions (and neither approaches a finite real number), **the two-sided limit $\lim_{x \to 2} \frac{1}{x - 2}$ does not exist**.

---

### 3. Vertical Asymptote and Geometric Sketch

- **Vertical Asymptote:** Because at least one one-sided limit is infinite as $x \to 2$, the vertical line **$x = 2$** is a **vertical asymptote** of the graph.
- **Geometric Interpretation:**
  - The graph of $f(x) = \frac{1}{x - 2}$ is the standard reciprocal hyperbola $y = \frac{1}{x}$ shifted $2$ units to the right.
  - To the left of the dashed boundary line $x = 2$, the curve plunges downward along the line toward $-\infty$ (passing through $(1, -1)$ and crossing the $y$-axis at $(0, -\frac{1}{2})$).
  - To the right of $x = 2$, the curve shoots upward along the line toward $+\infty$ (passing through $(3, 1)$).
  - Both branches flatten out toward the horizontal asymptote $y = 0$ as $x \to \pm\infty$.

```text
                       y   | (x = 2: Vertical Asymptote)
                       ^   :  |
                       |   :  |
                       |   :  |  (3, 1)
                       |   :   \ *
                       |   :    '-.
  ---------------------+---:-------'--------> x
               (0,-0.5)*   :  2
                    .-'    :
            (1, -1)*       :
                  /        :
                 |         :
                 |         :
