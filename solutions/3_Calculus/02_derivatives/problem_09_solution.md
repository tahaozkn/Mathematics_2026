### Problem 9. A Logarithm and the Chain Rule

#### Question

For

$$
f(x) = \ln(x^2 + 1)
$$

compute the derivative. Then determine the sign of $f'(x)$ for $x < 0$, $x = 0$, and $x > 0$, and describe qualitatively how the function behaves around zero.

#### Solution

**1. Domain and computing the derivative $f'(x)$**

Since $x^2 + 1 \ge 1 > 0$ for all $x \in \mathbb{R}$, the function $f(x) = \ln(x^2 + 1)$ is defined and differentiable on the entire real line $(-\infty, \infty)$.

Apply the chain rule with outer function $g(u) = \ln u$ and inner function $u(x) = x^2 + 1$:

$$
\begin{aligned}
f'(x) &= \frac{1}{x^2 + 1} \cdot \frac{d}{dx}(x^2 + 1) \\
&= \frac{2x}{x^2 + 1}
\end{aligned}
$$

**2. Sign analysis of $f'(x)$**

In the expression $f'(x) = \frac{2x}{x^2 + 1}$, the denominator $x^2 + 1$ is strictly positive for every $x \in \mathbb{R}$. Therefore, the sign of $f'(x)$ is determined entirely by the numerator $2x$:

- **For $x < 0$:** $2x < 0$ and $x^2 + 1 > 0$, so $f'(x) < 0$ (negative).
- **For $x = 0$:** $f'(0) = \frac{2(0)}{0^2 + 1} = 0$ (zero).
- **For $x > 0$:** $2x > 0$ and $x^2 + 1 > 0$, so $f'(x) > 0$ (positive).

**3. Qualitative behavior of $f(x)$ around $x = 0$**

- **Decreasing on $(-\infty, 0)$:** Because $f'(x) < 0$ for all $x < 0$, the function decreases as $x$ approaches $0$ from the left.
- **Global minimum at $x = 0$:** At $x = 0$, the tangent line is horizontal ($f'(0) = 0$) and the function reaches the value $f(0) = \ln(0^2 + 1) = \ln 1 = 0$. Since $f'(x)$ changes sign from negative to positive at $x = 0$, $f$ has a local (and global) minimum at $(0, 0)$.
- **Increasing on $(0, \infty)$:** Because $f'(x) > 0$ for all $x > 0$, the function increases as $x$ moves away from $0$ to the right.
- **Symmetry:** Because $f(-x) = \ln((-x)^2 + 1) = f(x)$, the graph is symmetric about the $y$-axis, forming a smooth valley centered at the origin $(0, 0)$.

#### Verification

**1. Limit definition check at $x = 0$:**

Using $f(0) = \ln 1 = 0$ and the standard limit $\lim_{u \to 0} \frac{\ln(1 + u)}{u} = 1$:

$$
\begin{aligned}
\lim_{h \to 0} \frac{f(h) - f(0)}{h} &= \lim_{h \to 0} \frac{\ln(h^2 + 1)}{h} \\
&= \lim_{h \to 0} \left(h \cdot \frac{\ln(1 + h^2)}{h^2}\right) \\
&= 0 \cdot 1 \\
&= 0
\end{aligned}
$$

This confirms $f'(0) = 0$.

**2. Pointwise sign and value checks at $x = -1$ and $x = 1$:**

- At $x = -1$: $f'(-1) = \frac{2(-1)}{(-1)^2 + 1} = \frac{-2}{2} = -1 < 0$, consistent with $f(-1) = \ln 2 > f(0) = 0$ (decreasing toward $0$).
- At $x = 1$: $f'(1) = \frac{2(1)}{1^2 + 1} = \frac{2}{2} = 1 > 0$, consistent with $f(1) = \ln 2 > f(0) = 0$ (increasing away from $0$).
