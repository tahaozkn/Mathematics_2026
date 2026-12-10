### Problem 3. The Product Rule — Why Is It Needed?

#### Question

For

$$
f(x) = (x^2 + 1)e^x
$$

compute the derivative. Then compare the correct result with the incorrect idea

$$
f'(x) = (2x)e^x
$$

and explain which term is missing.

#### Solution

**1. Computing the derivative using the product rule**

Let $u(x) = x^2 + 1$ and $v(x) = e^x$. Their derivatives are

$$
\begin{aligned}
u'(x) &= 2x \\
v'(x) &= e^x
\end{aligned}
$$

Apply the product rule $(uv)' = u'v + uv'$:

$$
\begin{aligned}
f'(x) &= (2x)e^x + (x^2 + 1)e^x \\
&= (x^2 + 2x + 1)e^x \\
&= (x + 1)^2 e^x
\end{aligned}
$$

**2. Comparison with the incorrect formula and identification of the missing term**

The incorrect guess $(2x)e^x$ attempts to differentiate a product by multiplying the separate derivatives $u'(x)v'(x) = (2x)(e^x)$ rather than summing the two contributions $u'(x)v(x) + u(x)v'(x)$.

Subtracting the incorrect expression from the correct derivative isolates the missing piece:

$$
\left((2x)e^x + (x^2 + 1)e^x\right) - (2x)e^x = (x^2 + 1)e^x
$$

The missing term is

$$
(x^2 + 1)e^x
$$

which accounts for the rate of change caused by the second factor $e^x$ varying while the first factor $x^2 + 1$ is held fixed.

#### Verification

**1. Pointwise check at $x = 0$:**

- Using the correct derivative: $f'(0) = (0 + 1)^2 e^0 = 1$.
- Using the incorrect formula: $2(0)e^0 = 0$.

Using the limit definition at $x = 0$, where $f(0) = (0^2 + 1)e^0 = 1$:

$$
\begin{aligned}
\lim_{h \to 0} \frac{f(h) - f(0)}{h} &= \lim_{h \to 0} \frac{(h^2 + 1)e^h - 1}{h} \\
&= \lim_{h \to 0} \left(h e^h + \frac{e^h - 1}{h}\right) \\
&= 0 \cdot 1 + 1 \\
&= 1
\end{aligned}
$$

This confirms $f'(0) = 1$ and shows that the missing term $(0^2 + 1)e^0 = 1$ is essential.

**2. Derivative check by expanding $f(x) = x^2 e^x + e^x$:**

Differentiating term by term gives

$$
\frac{d}{dx}(x^2 e^x) + \frac{d}{dx}(e^x) = (2x e^x + x^2 e^x) + e^x = (x^2 + 2x + 1)e^x = (x + 1)^2 e^x
$$

which matches the product-rule result.
