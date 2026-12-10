### Problem 7. A Trigonometric Composition

#### Question

For

$$
f(x) = \sin(x^2 + 1)
$$

compute the derivative. Explicitly identify the outer function, the inner function, and the derivative of the inner function. Finally, determine the sign of $f'(0)$.

#### Solution

**1. Identifying the outer and inner functions**

Write $f(x)$ as a composition $f(x) = g(h(x))$:

- **Outer function:** $g(u) = \sin u$
- **Inner function:** $u = h(x) = x^2 + 1$

**2. Computing the derivatives of each layer**

Differentiate the outer function with respect to $u$ and the inner function with respect to $x$:

$$
\begin{aligned}
g'(u) &= \cos u \\
h'(x) &= 2x
\end{aligned}
$$

**3. Computing the derivative $f'(x)$ via the chain rule**

Apply the chain rule $(g \circ h)'(x) = g'(h(x)) \cdot h'(x)$ and substitute $u = x^2 + 1$:

$$
\begin{aligned}
f'(x) &= \cos(x^2 + 1) \cdot 2x \\
&= 2x \cos(x^2 + 1)
\end{aligned}
$$

**4. Determining the sign of $f'(0)$**

Evaluate $f'(x)$ at $x = 0$:

$$
f'(0) = 2(0)\cos(0^2 + 1) = 0 \cdot \cos 1 = 0
$$

Since $f'(0) = 0$, the value is **neither positive nor negative** (it is zero).

#### Verification

**1. Limit definition check at $x = 0$:**

Using $f(0) = \sin(0^2 + 1) = \sin 1$ and $f(h) = \sin(h^2 + 1)$, compute the difference quotient limit:

$$
\lim_{h \to 0} \frac{f(h) - f(0)}{h} = \lim_{h \to 0} \frac{\sin(h^2 + 1) - \sin 1}{h}
$$

Apply the trigonometric sum-to-product identity $\sin \alpha - \sin \beta = 2\sin\left(\frac{\alpha - \beta}{2}\right)\cos\left(\frac{\alpha + \beta}{2}\right)$ with $\alpha = h^2 + 1$ and $\beta = 1$:

$$
\begin{aligned}
\lim_{h \to 0} \frac{\sin(h^2 + 1) - \sin 1}{h} &= \lim_{h \to 0} \frac{2\sin\left(\frac{h^2}{2}\right)\cos\left(1 + \frac{h^2}{2}\right)}{h} \\
&= \lim_{h \to 0} \left[ h \cdot \frac{\sin\left(\frac{h^2}{2}\right)}{\frac{h^2}{2}} \cdot \cos\left(1 + \frac{h^2}{2}\right) \right] \\
&= 0 \cdot 1 \cdot \cos 1 \\
&= 0
\end{aligned}
$$

This confirms $f'(0) = 0$.

**2. Symmetry check:**

Since $f(-x) = \sin((-x)^2 + 1) = \sin(x^2 + 1) = f(x)$, the function $f$ is even and differentiable everywhere. The derivative of a differentiable even function is odd ($f'(-x) = -f'(x)$), which requires $f'(0) = 0$ and agrees with $f'(x) = 2x\cos(x^2 + 1)$.
