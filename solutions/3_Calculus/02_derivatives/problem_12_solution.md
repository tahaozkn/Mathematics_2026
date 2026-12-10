### Problem 12. Several Rules at Once

#### Question

For

$$
f(x) = (x^2 + 1)^3 e^x
$$

compute the derivative. Before calculating, write down a plan: which rule applies to the whole expression and which rule applies to one of its factors. Finally, organize the result by factoring out common factors.

#### Solution

**1. Differentiation plan**

1. **Overall structure (Product Rule):** The expression $f(x) = (x^2 + 1)^3 e^x$ is a product of two functions, $u(x) = (x^2 + 1)^3$ and $v(x) = e^x$. Therefore, the **product rule** $(uv)' = u'v + uv'$ applies first to the entire expression.
2. **First factor (Chain Rule and Power Rule):** Differentiating $u(x) = (x^2 + 1)^3$ requires the **chain rule** because it is a composite function with outer function $g(w) = w^3$ and inner function $w(x) = x^2 + 1$.
3. **Second factor (Exponential Rule):** Differentiating $v(x) = e^x$ uses the standard derivative $\frac{d}{dx}(e^x) = e^x$.
4. **Simplification:** After combining the terms from the product rule, factor out the greatest common powers of $(x^2 + 1)$ and $e^x$.

**2. Computing the derivatives of the factors**

Differentiate $u(x) = (x^2 + 1)^3$ using the chain rule:

$$
u'(x) = 3(x^2 + 1)^2 \cdot \frac{d}{dx}(x^2 + 1) = 3(x^2 + 1)^2 (2x) = 6x(x^2 + 1)^2
$$

Differentiate $v(x) = e^x$:

$$
v'(x) = e^x
$$

**3. Applying the product rule and factoring**

Substitute $u$, $u'$, $v$, and $v'$ into the product rule:

$$
\begin{aligned}
f'(x) &= u'(x)v(x) + u(x)v'(x) \\
&= 6x(x^2 + 1)^2 e^x + (x^2 + 1)^3 e^x
\end{aligned}
$$

Both terms contain the common factors $(x^2 + 1)^2$ and $e^x$. Factoring out $(x^2 + 1)^2 e^x$ gives

$$
\begin{aligned}
f'(x) &= (x^2 + 1)^2 e^x \left[ 6x + (x^2 + 1) \right] \\
&= (x^2 + 1)^2 (x^2 + 6x + 1) e^x
\end{aligned}
$$

#### Verification

**1. Pointwise check at $x = 0$:**

- From the factored derivative formula:

$$
f'(0) = (0^2 + 1)^2 (0^2 + 6(0) + 1) e^0 = 1^2 \cdot 1 \cdot 1 = 1
$$

- From the limit definition at $x = 0$, using $f(0) = (0^2 + 1)^3 e^0 = 1$ and $f(h) = (h^2 + 1)^3 e^h = (1 + 3h^2 + 3h^4 + h^6)e^h$:

$$
\begin{aligned}
\lim_{h \to 0} \frac{f(h) - f(0)}{h} &= \lim_{h \to 0} \frac{(1 + 3h^2 + 3h^4 + h^6)e^h - 1}{h} \\
&= \lim_{h \to 0} \left( \frac{e^h - 1}{h} + (3h + 3h^3 + h^5)e^h \right) \\
&= 1 + 0 \\
&= 1
\end{aligned}
$$

**2. Verification via logarithmic differentiation:**

Since $f(x) > 0$ for all $x \in \mathbb{R}$, take the natural logarithm of both sides:

$$
\ln f(x) = 3\ln(x^2 + 1) + x
$$

Differentiate both sides with respect to $x$:

$$
\frac{f'(x)}{f(x)} = 3 \cdot \frac{2x}{x^2 + 1} + 1 = \frac{6x + x^2 + 1}{x^2 + 1} = \frac{x^2 + 6x + 1}{x^2 + 1}
$$

Multiply both sides by $f(x) = (x^2 + 1)^3 e^x$:

$$
f'(x) = (x^2 + 1)^3 e^x \cdot \frac{x^2 + 6x + 1}{x^2 + 1} = (x^2 + 1)^2 (x^2 + 6x + 1) e^x
$$

The result matches the factored product-rule calculation.
