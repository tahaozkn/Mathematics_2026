### Problem 3. The Product Rule — Why Is It Needed?

#### Question

For

$$
f(x) = (x^2 + 1)e^x
$$

compute the derivative. Then compare the correct result with the incorrect idea

$$
f'(x) \stackrel{?}{=} (2x)e^x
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

The incorrect formula $f'(x) = (2x)e^x$ comes from taking the product of the individual derivatives, $u'(x)v'(x) = (2x)(e^x)$, instead of applying the product rule $u'(x)v(x) + u(x)v'(x)$.

Comparing the correct derivative with the incorrect expression:

$$
\underbrace{(2x)e^x + (x^2 + 1)e^x}_{\text{correct}} - \underbrace{(2x)e^x}_{\text{incorrect}} = (x^2 + 1)e^x
$$
