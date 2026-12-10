### Exercise 9. One-Sided Limits and an Asymptote

#### Question

Analyze the left-hand and right-hand limits of

$$f(x) = \frac{1}{x - 2}$$

as $x \to 2$. Does the two-sided limit exist? Interpret the result on a sketch of the graph and identify the vertical asymptote.

#### Solution

**1. Left-hand limit ($x \to 2^-$)**

When $x$ approaches $2$ from the left, $x < 2$, which implies $x - 2 < 0$. As $x - 2 \to 0^-$, the reciprocal takes arbitrarily large negative values:

$$\lim_{x \to 2^-} \frac{1}{x - 2} = -\infty$$

**2. Right-hand limit ($x \to 2^+$)**

When $x$ approaches $2$ from the right, $x > 2$, which implies $x - 2 > 0$. As $x - 2 \to 0^+$, the reciprocal takes arbitrarily large positive values:

$$\lim_{x \to 2^+} \frac{1}{x - 2} = +\infty$$

**3. Two-sided limit**

A two-sided limit exists only if both one-sided limits exist as finite numbers and are equal. Since neither one-sided limit is finite and they diverge in opposite directions:

$$\lim_{x \to 2^-} f(x) \neq \lim_{x \to 2^+} f(x)$$

Therefore, $\lim_{x \to 2} f(x)$ does not exist.

**4. Geometric interpretation and vertical asymptote**

The graph of $f(x) = \frac{1}{x - 2}$ is obtained by shifting the standard hyperbola $y = \frac{1}{x}$ to the right by $2$ units:

- For $x < 2$, the curve lies in the region $y < 0$ and drops downward without bound as $x$ approaches $2$ from the left.
- For $x > 2$, the curve lies in the region $y > 0$ and rises upward without bound as $x$ approaches $2$ from the right.
- As $x \to \pm\infty$, $f(x) \to 0$, giving a horizontal asymptote at $y = 0$.

Because at least one one-sided limit at $x = 2$ is infinite, the line

$$x = 2$$

is a vertical asymptote of the graph.

```text
          y
          ^
          |      :   |
          |      :  /
          |      : /
----------+------:/---------> x
         0|     /2
          |    / :
          |   /  :
          |  |   :
                 x = 2
```

#### Verification

Evaluate $f(x) = \frac{1}{x - 2}$ at sample points approaching $x = 2$ from both sides:

**Approach from the left ($x < 2$)**

$$
\begin{aligned}
f(1.9) &= \frac{1}{1.9 - 2} = -10 \\
f(1.99) &= \frac{1}{1.99 - 2} = -100 \\
f(1.999) &= \frac{1}{1.999 - 2} = -1000
\end{aligned}
$$

The outputs decrease without bound, confirming $\lim_{x \to 2^-} f(x) = -\infty$.

**Approach from the right ($x > 2$)**

$$
\begin{aligned}
f(2.1) &= \frac{1}{2.1 - 2} = 10 \\
f(2.01) &= \frac{1}{2.01 - 2} = 100 \\
f(2.001) &= \frac{1}{2.001 - 2} = 1000
\end{aligned}
$$

The outputs increase without bound, confirming $\lim_{x \to 2^+} f(x) = +\infty$.
