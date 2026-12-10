### Problem 2. Powers, Roots, and the Domain

#### Question

For

$$
f(x) = 2\sqrt{x} - \frac{3}{x^2} + x^{3/2}
$$

1. rewrite the function using powers,
2. determine the domain,
3. compute the derivative,
4. compare the domain of the function with the domain of its derivative.

#### Solution

**1. Rewriting the function using powers**

Convert the radical $\sqrt{x}$ to $x^{1/2}$ and the reciprocal $\frac{1}{x^2}$ to $x^{-2}$:

$$
f(x) = 2x^{1/2} - 3x^{-2} + x^{3/2}
$$

**2. Determining the domain of $f$**

Inspect the domain requirements of each term in the original expression:

- $2\sqrt{x} = 2x^{1/2}$ requires $x \ge 0$,
- $-\frac{3}{x^2} = -3x^{-2}$ requires $x \neq 0$,
- $x^{3/2} = (\sqrt{x})^3$ requires $x \ge 0$.

Taking the intersection of $x \ge 0$ and $x \neq 0$ gives the domain of $f$:

$$
D_f = (0, \infty)
$$

**3. Computing the derivative $f'(x)$**

Apply the power rule $\frac{d}{dx}(x^n) = nx^{n-1}$ to each term on $D_f = (0, \infty)$:

$$
\begin{aligned}
f'(x) &= 2 \cdot \frac{1}{2}x^{\frac{1}{2} - 1} - 3 \cdot (-2)x^{-2 - 1} + \frac{3}{2}x^{\frac{3}{2} - 1} \\
&= x^{-1/2} + 6x^{-3} + \frac{3}{2}x^{1/2} \\
&= \frac{1}{\sqrt{x}} + \frac{6}{x^3} + \frac{3}{2}\sqrt{x}
\end{aligned}
$$

**4. Comparing the domain of $f$ and the domain of $f'$**

Inspect each term of $f'(x) = \frac{1}{\sqrt{x}} + \frac{6}{x^3} + \frac{3}{2}\sqrt{x}$:

- $\frac{1}{\sqrt{x}}$ requires $x > 0$,
- $\frac{6}{x^3}$ requires $x \neq 0$,
- $\frac{3}{2}\sqrt{x}$ requires $x \ge 0$.

Intersecting these conditions yields the domain of $f'$:

$$
D_{f'} = (0, \infty)
$$

**Comparison:** Both $f$ and $f'$ have the exact same domain, $(0, \infty)$. Although differentiating $x^{1/2}$ produces $x^{-1/2} = \frac{1}{\sqrt{x}}$ (which eliminates $x = 0$), the point $x = 0$ was already excluded from $D_f$ due to the $-\frac{3}{x^2}$ term. Therefore, differentiation does not shrink the domain in this case.

#### Verification

**1. Domain boundary check at $x = 0$:**

- In $f(x)$, substituting $x = 0$ causes division by zero in $-\frac{3}{0^2}$, confirming $0 \notin D_f$.
- In $f'(x)$, substituting $x = 0$ causes division by zero in both $\frac{1}{\sqrt{0}}$ and $\frac{6}{0^3}$, confirming $0 \notin D_{f'}$.

**2. Derivative check at $x = 1$ using the product and quotient rules:**

Differentiating each term of $f(x) = 2\sqrt{x} - \frac{3}{x^2} + x\sqrt{x}$ separately:

- $\frac{d}{dx}(2\sqrt{x}) = 2 \cdot \frac{1}{2\sqrt{x}} = \frac{1}{\sqrt{x}}$
- $\frac{d}{dx}\left(-\frac{3}{x^2}\right) = -3 \cdot \frac{-2x}{x^4} = \frac{6}{x^3}$
- $\frac{d}{dx}(x\sqrt{x}) = 1 \cdot \sqrt{x} + x \cdot \frac{1}{2\sqrt{x}} = \sqrt{x} + \frac{1}{2}\sqrt{x} = \frac{3}{2}\sqrt{x}$

Evaluating at $x = 1$ gives

$$
f'(1) = \frac{1}{\sqrt{1}} + \frac{6}{1^3} + \frac{3}{2}\sqrt{1} = 1 + 6 + \frac{3}{2} = \frac{17}{2}
$$

which matches the power-rule formula $1^{-1/2} + 6(1)^{-3} + \frac{3}{2}(1)^{1/2} = \frac{17}{2}$.
```
