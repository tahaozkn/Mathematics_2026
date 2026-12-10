### Problem 4. A Quotient and Domain Control

#### Question

For

$$
f(x) = \frac{x^2 + 1}{x - 1}
$$

determine the domain, compute the derivative, simplify the result, and explain why the restriction $x \neq 1$ remains important.

#### Solution

**1. Determining the domain**

The function $f$ is a rational function whose denominator is $x - 1$. Division by zero is undefined, so we require $x - 1 \neq 0$, which gives $x \neq 1$.

The domain of $f$ is

$$
D_f = (-\infty, 1) \cup (1, \infty)
$$

**2. Computing and simplifying the derivative**

Let $u(x) = x^2 + 1$ and $v(x) = x - 1$, so that $u'(x) = 2x$ and $v'(x) = 1$. Apply the quotient rule

$$
\left(\frac{u}{v}\right)' = \frac{u'v - uv'}{v^2}
$$

for $x \neq 1$:

$$
\begin{aligned}
f'(x) &= \frac{(2x)(x - 1) - (x^2 + 1)(1)}{(x - 1)^2} \\
&= \frac{2x^2 - 2x - x^2 - 1}{(x - 1)^2} \\
&= \frac{x^2 - 2x - 1}{(x - 1)^2}
\end{aligned}
$$

**3. Why the restriction $x \neq 1$ remains important**

- **In the derivative formula:** The denominator $(x - 1)^2$ vanishes at $x = 1$, so $f'(1)$ is undefined and the domain of $f'$ is also $(-\infty, 1) \cup (1, \infty)$.
- **Relation to the original function:** A derivative can only exist at points in the domain of $f$. Because $f(1)$ is undefined (the graph has a vertical asymptote at $x = 1$), $f$ cannot be differentiable at $x = 1$.
- **Preventing invalid conclusions:** Even in cases where an algebraic expression simplifies or appears well-behaved, keeping track of $x \neq 1$ ensures we never substitute $x = 1$ into $f'(x)$ or treat the graph as smooth across the vertical asymptote $x = 1$.

#### Verification

Rewrite $f(x)$ using polynomial division:

$$
\frac{x^2 + 1}{x - 1} = \frac{(x^2 - 1) + 2}{x - 1} = x + 1 + \frac{2}{x - 1}, \quad x \neq 1
$$

Differentiate this decomposed form term by term for $x \neq 1$:

$$
\begin{aligned}
f'(x) &= \frac{d}{dx}(x + 1) + \frac{d}{dx}\left(2(x - 1)^{-1}\right) \\
&= 1 - \frac{2}{(x - 1)^2} \\
&= \frac{(x - 1)^2 - 2}{(x - 1)^2} \\
&= \frac{x^2 - 2x - 1}{(x - 1)^2}
\end{aligned}
$$

The result matches the quotient-rule calculation and explicitly shows the singular term $-\frac{2}{(x - 1)^2}$ at $x = 1$.
