### Problem 1. Derivative of a Polynomial and the Slope of a Tangent Line

#### Question

For

$$
f(x) = 3x^5 - 2x^3 + 7x - 4
$$

find $f'(x)$. Then compute $f'(0)$ and $f'(1)$, determine the signs of the obtained values, and explain what they say about the slope of the tangent line to the graph at these two points.

#### Solution

**1. Computing the derivative $f'(x)$**

Apply linearity of differentiation and the power rule $\frac{d}{dx}(x^n) = nx^{n-1}$ term by term:

$$
\begin{aligned}
f'(x) &= \frac{d}{dx}\left(3x^5 - 2x^3 + 7x - 4\right) \\
&= 3 \cdot 5x^4 - 2 \cdot 3x^2 + 7 \cdot 1 - 0 \\
&= 15x^4 - 6x^2 + 7
\end{aligned}
$$

**2. Evaluating $f'(0)$ and $f'(1)$**

Substitute $x = 0$ into $f'(x)$:

$$
f'(0) = 15(0)^4 - 6(0)^2 + 7 = 7
$$

Substitute $x = 1$ into $f'(x)$:

$$
f'(1) = 15(1)^4 - 6(1)^2 + 7 = 15 - 6 + 7 = 16
$$

**3. Signs and geometric interpretation of the tangent slope**

- **At $x = 0$:** The derivative is $f'(0) = 7 > 0$ (positive). The tangent line to the graph of $f$ at $(0, -4)$ has a positive slope of $7$, meaning the curve is rising from left to right at this point.
- **At $x = 1$:** The derivative is $f'(1) = 16 > 0$ (positive). The tangent line to the graph of $f$ at $(1, 4)$ has a positive slope of $16$, meaning the curve is also rising at $x = 1$, and more steeply than at $x = 0$ since $16 > 7$.

#### Verification

Verify the values $f'(0)$ and $f'(1)$ using the limit definition of the derivative:

$$
f'(a) = \lim_{h \to 0} \frac{f(a + h) - f(a)}{h}
$$

**At $a = 0$:**

Since $f(0) = -4$ and $f(h) = 3h^5 - 2h^3 + 7h - 4$,

$$
\begin{aligned}
\lim_{h \to 0} \frac{f(h) - f(0)}{h} &= \lim_{h \to 0} \frac{3h^5 - 2h^3 + 7h}{h} \\
&= \lim_{h \to 0} \left(3h^4 - 2h^2 + 7\right) \\
&= 7
\end{aligned}
$$

**At $a = 1$:**

First compute $f(1)$:

$$
f(1) = 3(1)^5 - 2(1)^3 + 7(1) - 4 = 4
$$

Expanding $f(1 + h)$ using the binomial theorem gives

$$
\begin{aligned}
f(1 + h) &= 3(1 + 5h + 10h^2 + 10h^3 + 5h^4 + h^5) - 2(1 + 3h + 3h^2 + h^3) + 7(1 + h) - 4 \\
&= (3 - 2 + 7 - 4) + (15 - 6 + 7)h + (30 - 6)h^2 + (30 - 2)h^3 + 15h^4 + 3h^5 \\
&= 4 + 16h + 24h^2 + 28h^3 + 15h^4 + 3h^5
\end{aligned}
$$

Taking the difference quotient limit:

$$
\begin{aligned}
\lim_{h \to 0} \frac{f(1 + h) - f(1)}{h} &= \lim_{h \to 0} \left(16 + 24h + 28h^2 + 15h^3 + 3h^4\right) \\
&= 16
\end{aligned}
$$

Both results match $f'(0) = 7$ and $f'(1) = 16$.
