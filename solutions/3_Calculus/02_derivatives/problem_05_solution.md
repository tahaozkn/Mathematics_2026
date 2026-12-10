### Problem 5. The Chain Rule as Working Through Layers

#### Question

For

$$
f(x) = (3x^2 - 2x + 1)^5
$$

identify the inner and outer functions, compute their derivatives, and combine the result according to the chain rule. Explain the origin of the additional factor.

#### Solution

**1. Identifying the inner and outer functions**

Write $f(x)$ as a composition $f(x) = g(h(x))$:

- **Inner function:** $u = h(x) = 3x^2 - 2x + 1$
- **Outer function:** $g(u) = u^5$

**2. Computing the derivatives of each layer**

Differentiate the outer function with respect to $u$ and the inner function with respect to $x$:

$$
\begin{aligned}
g'(u) &= 5u^4 \\
h'(x) &= 6x - 2
\end{aligned}
$$

**3. Combining the results via the chain rule**

The chain rule states that $(g \circ h)'(x) = g'(h(x)) \cdot h'(x)$. Substituting $u = 3x^2 - 2x + 1$ gives

$$
\begin{aligned}
f'(x) &= 5(3x^2 - 2x + 1)^4 \cdot (6x - 2) \\
&= 10(3x - 1)(3x^2 - 2x + 1)^4
\end{aligned}
$$

**4. Origin of the additional factor $6x - 2$**

The outer function $g(u) = u^5$ measures how fast the output changes with respect to the intermediate quantity $u$, giving the rate $\frac{df}{du} = 5u^4$. However, $u$ itself is not the independent variable $x$; as $x$ changes, $u = 3x^2 - 2x + 1$ changes at the rate $\frac{du}{dx} = 6x - 2$.

By the chain of rates of change,

$$
\frac{df}{dx} = \frac{df}{du} \cdot \frac{du}{dx}
$$

the derivative of the outer layer must be multiplied by the rate at which the inner layer responds to $x$. Without the factor $6x - 2$, the expression $5(3x^2 - 2x + 1)^4$ would represent the derivative with respect to $u$ rather than with respect to $x$.

#### Verification

**1. Pointwise check at $x = 0$:**

Using the chain-rule formula at $x = 0$:

$$
f'(0) = 10(3(0) - 1)(3(0)^2 - 2(0) + 1)^4 = 10(-1)(1)^4 = -10
$$

Using the limit definition at $x = 0$, where $f(0) = 1^5 = 1$ and $f(h) = (1 + (-2h + 3h^2))^5$:

Expanding $(1 + w)^5 = 1 + 5w + 10w^2 + 10w^3 + 5w^4 + w^5$ with $w = -2h + 3h^2$ gives

$$
f(h) = 1 + 5(-2h + 3h^2) + O(h^2) = 1 - 10h + O(h^2)
$$

Therefore,

$$
\lim_{h \to 0} \frac{f(h) - f(0)}{h} = \lim_{h \to 0} \frac{-10h + O(h^2)}{h} = -10
$$

**2. Derivative check at $x = 1$:**

- Chain-rule formula: $f'(1) = 10(3(1) - 1)(3(1)^2 - 2(1) + 1)^4 = 10(2)(2)^4 = 320$.
- Alternative check via logarithmic differentiation: for $f(x) > 0$, $\ln f(x) = 5\ln(3x^2 - 2x + 1)$, so

$$
\frac{f'(x)}{f(x)} = 5 \cdot \frac{6x - 2}{3x^2 - 2x + 1}
$$

At $x = 1$, $f(1) = 2^5 = 32$, which gives

$$
f'(1) = 32 \cdot 5 \cdot \frac{4}{2} = 320
$$

Both checks confirm $f'(x) = 10(3x - 1)(3x^2 - 2x + 1)^4$.
