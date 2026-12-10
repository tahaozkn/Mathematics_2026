### Problem 10. The Tangent Line as an Application of the Derivative

#### Question

For

$$
f(x) = x^2 - 3x + 1
$$

find the equation of the tangent line at the point with $x = 2$. Give the point of tangency, the value $f'(2)$, the equation of the line, and verify that the point lies on the obtained tangent line.

#### Solution

**1. Finding the point of tangency**

Evaluate $f(x)$ at $x = 2$ to find the $y$-coordinate of the point of tangency:

$$
f(2) = 2^2 - 3(2) + 1 = 4 - 6 + 1 = -1
$$

The point of tangency is

$$
(2, -1)
$$

**2. Computing the derivative $f'(x)$ and the slope $f'(2)$**

Differentiate $f(x) = x^2 - 3x + 1$ using the power rule:

$$
f'(x) = 2x - 3
$$

Evaluate $f'(x)$ at $x = 2$ to obtain the slope $m$ of the tangent line:

$$
f'(2) = 2(2) - 3 = 4 - 3 = 1
$$

**3. Finding the equation of the tangent line**

Use the point-slope form $y - y_0 = m(x - x_0)$ with $(x_0, y_0) = (2, -1)$ and $m = f'(2) = 1$:

$$
\begin{aligned}
y - (-1) &= 1(x - 2) \\
y + 1 &= x - 2 \\
y &= x - 3
\end{aligned}
$$

The equation of the tangent line is

$$
y = x - 3
$$

**4. Checking that the point of tangency lies on the tangent line**

Substitute $x = 2$ into the tangent line equation $y = x - 3$:

$$
y = 2 - 3 = -1
$$

Since this matches $f(2) = -1$, the point $(2, -1)$ lies on the line $y = x - 3$.

#### Verification

**1. Limit definition check for $f'(2)$:**

Using $f(2) = -1$ and $f(2 + h) = (2 + h)^2 - 3(2 + h) + 1 = 4 + 4h + h^2 - 6 - 3h + 1 = -1 + h + h^2$:

$$
\begin{aligned}
\lim_{h \to 0} \frac{f(2 + h) - f(2)}{h} &= \lim_{h \to 0} \frac{(-1 + h + h^2) - (-1)}{h} \\
&= \lim_{h \to 0} \frac{h + h^2}{h} \\
&= \lim_{h \to 0} (1 + h) \\
&= 1
\end{aligned}
$$

This confirms $f'(2) = 1$.

**2. Tangency intersection check:**

Solve the system formed by the parabola $y = x^2 - 3x + 1$ and the line $y = x - 3$ to verify they meet at a double root at $x = 2$:

$$
\begin{aligned}
x^2 - 3x + 1 &= x - 3 \\
x^2 - 4x + 4 &= 0 \\
(x - 2)^2 &= 0
\end{aligned}
$$

The unique repeated solution $x = 2$ (with $y = 2 - 3 = -1$) confirms that $y = x - 3$ is tangent to the graph of $f$ at $(2, -1)$.
