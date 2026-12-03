### Exercise 5. Hyperbola and Asymptotes

## Question

For

$$
\frac{x^2}{16} - \frac{y^2}{9} = 1,
$$

find the intercepts with the $x$-axis, the asymptotes, and make a sketch. Explain why the asymptotes describe the behavior of the curve far from the center.

## Solution

### Core Geometric Idea: Asymptotes as the Global Skeleton of a Hyperbola

Unlike a closed ellipse, a hyperbola extends infinitely far from its center $(0, 0)$ in two separate branches. The **asymptotes** act as a straight-line "skeleton" that governs the global shape of the curve at large distances:
1. **Local Vertices (Near the Center):** The minus sign creates a forbidden zone in the middle ($|x| < a$) where no real points exist, anchoring the two branches at vertices $(\pm a, 0)$.
2. **Global Linearization (Far from the Center):** As $|x|$ and $|y|$ grow huge, the constant $1$ on the right-hand side becomes negligible compared to $\frac{x^2}{16}$ and $\frac{y^2}{9}$. Dropping the $1$ turns the hyperbola equation into $\frac{x^2}{16} - \frac{y^2}{9} \approx 0$, which factors directly into the two intersecting asymptote lines.

---

### 1. Identify the Parameters and $x$-Axis Intercepts (Vertices)

Compare $\frac{x^2}{16} - \frac{y^2}{9} = 1$ with the canonical horizontal hyperbola $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$:
- **Parameters:** $a^2 = 16 \implies a = 4$ and $b^2 = 9 \implies b = 3$.
- **$x$-intercepts (set $y = 0$):**

$$
\frac{x^2}{16} - \frac{0^2}{9} = 1 \implies x^2 = 16 \implies x = \pm 4
$$

  The $x$-intercepts (the **vertices** of the hyperbola) are **$(4, 0)$** and **$(-4, 0)$**.

*(Note: Setting $x = 0$ yields $-\frac{y^2}{9} = 1 \implies y^2 = -9$, which has no real solutions—confirming that the curve never crosses the $y$-axis.)*

---

### 2. Find the Asymptotes

Replace the $1$ on the right-hand side with $0$ and solve for $y$:

$$
\begin{aligned}
\frac{x^2}{16} - \frac{y^2}{9} &= 0 \\
\frac{y^2}{9} &= \frac{x^2}{16} \\
y^2 &= \frac{9}{16}x^2 \\
y &= \pm \frac{3}{4}x
\end{aligned}
$$

Thus, the two asymptotes are the lines:

$$
y = \frac{3}{4}x \quad \text{and} \quad y = -\frac{3}{4}x
$$

---

### 3. Explain Why Asymptotes Describe the Curve Far from the Center

Solve the hyperbola equation explicitly for $y$ in terms of $x$ (for $|x| \geq 4$):

$$
\begin{aligned}
\frac{y^2}{9} &= \frac{x^2}{16} - 1 = \frac{x^2}{16}\left(1 - \frac{16}{x^2}\right) \\
y &= \pm \frac{3}{4}|x|\sqrt{1 - \frac{16}{x^2}}
\end{aligned}
$$

- **Vanishing Correction Term:** When $|x|$ is very large (far from the center), the fraction $\frac{16}{x^2}$ approaches $0$. Consequently, $\sqrt{1 - \frac{16}{x^2}} \approx \sqrt{1} = 1$, so $y \approx \pm\frac{3}{4}x$.
- **Tightening Gap:** Even more precisely, the vertical gap between the upper-right branch $y = \frac{3}{4}\sqrt{x^2 - 16}$ and the asymptote $y = \frac{3}{4}x$ is:

$$
\frac{3}{4}x - \frac{3}{4}\sqrt{x^2 - 16} = \frac{3}{4}\left(\frac{x^2 - (x^2 - 16)}{x + \sqrt{x^2 - 16}}\right) = \frac{12}{x + \sqrt{x^2 - 16}} \xrightarrow{x \to \infty} 0
$$

  Because this vertical distance shrinks monotonically to $0$ as $|x| \to \infty$ (while staying strictly below the asymptote since $\sqrt{x^2 - 16} < |x|$), the hyperbola hugs its asymptotes arbitrarily closely at large distances.

---

### 4. Qualitative Sketch Description

- **Central Guide Box & Diagonals:** Draw a dashed rectangle centered at $(0, 0)$ spanning $x \in [-4, 4]$ and $y \in [-3, 3]$, then extend its two diagonals to draw the asymptotes $y = \pm\frac{3}{4}x$.
- **Right Branch:** Start at the vertex $(4, 0)$ with a vertical tangent, then curve upward and downward toward the right, approaching $y = \frac{3}{4}x$ from below in Quadrant I and $y = -\frac{3}{4}x$ from above in Quadrant IV.
- **Left Branch:** Mirror the shape across the $y$-axis starting from the vertex $(-4, 0)$, approaching $y = -\frac{3}{4}x$ in Quadrant II and $y = \frac{3}{4}x$ in Quadrant III.

---

## Verification

1. **Check Both Vertices in $\frac{x^2}{16} - \frac{y^2}{9} = 1$:**
   - At $(4, 0)$: $\frac{4^2}{16} - \frac{0^2}{9} = \frac{16}{16} - 0 = 1$.
   - At $(-4, 0)$: $\frac{(-4)^2}{16} - \frac{0^2}{9} = \frac{16}{16} - 0 = 1$.

2. **Numerical Asymptotic Check at a Large $x$-Value ($x = 20$):**
   - **Asymptote height:** $y_{\text{asym}} = \frac{3}{4}(20) = 15$.
   - **Hyperbola height:** From $\frac{20^2}{16} - \frac{y^2}{9} = 1 \implies 25 - \frac{y^2}{9} = 1 \implies y^2 = 216 \implies y = \sqrt{216} \approx 14.697$.
   - At $x = 20$, the hyperbola is already within $0.303$ units of the asymptote line, confirming that the curve approaches $y = \pm\frac{3}{4}x$ strictly from the interior side.
