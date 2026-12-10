### Problem 6. Product Rule and Trigonometry

#### Question

For

$$
f(x) = x \sin x + \cos x
$$

compute the derivative and simplify the result. Then compute $f'(0)$ and interpret the direction of the tangent line at that point.

#### Solution

**1. Computing and simplifying the derivative $f'(x)$**

Apply linearity of differentiation to separate the two terms:

$$
f'(x) = \frac{d}{dx}(x \sin x) + \frac{d}{dx}(\cos x)
$$

Use the product rule $(uv)' = u'v + uv'$ on the first term with $u(x) = x$ and $v(x) = \sin x$, and use $\frac{d}{dx}(\cos x) = -\sin x$ on the second term:

$$
\begin{aligned}
f'(x) &= (1 \cdot \sin x + x \cdot \cos x) + (-\sin x) \\
&= \sin x + x \cos x - \sin x \\
&= x \cos x
\end{aligned}
$$

**2. Evaluating $f'(0)$**

Substitute $x = 0$ into the simplified derivative:

$$
f'(0) = 0 \cdot \cos 0 = 0 \cdot 1 = 0
$$

**3. Geometric interpretation of the tangent line at $x = 0$**

At $x = 0$, the function value is $f(0) = 0 \cdot \sin 0 + \cos 0 = 1$, so the point of tangency is $(0, 1)$.

Because $f'(0) = 0$, the tangent line to the graph of $f$ at $(0, 1)$ has slope $0$:

- The tangent line is **horizontal**, with equation $y = 1$.
- The curve neither rises nor falls instantaneously at $x = 0$; $(0, 1)$ is a stationary point of the graph.

#### Verification

**1. Limit definition check at $x = 0$:**

Using $f(0) = 1$, compute the difference quotient limit:

$$
\begin{aligned}
\lim_{h \to 0} \frac{f(h) - f(0)}{h} &= \lim_{h \to 0} \frac{h \sin h + \cos h - 1}{h} \\
&= \lim_{h \to 0} \left(\sin h + \frac{\cos h - 1}{h}\right)
\end{aligned}
$$

Since $\lim_{h \to 0} \sin h = 0$ and $\lim_{h \to 0} \frac{\cos h - 1}{h} = 0$, the limit evaluates to

$$
0 + 0 = 0
$$

confirming $f'(0) = 0$.

**2. Pointwise check at $x = \frac{\pi}{2}$:**

- From the derived formula: $f'\left(\frac{\pi}{2}\right) = \frac{\pi}{2} \cos\left(\frac{\pi}{2}\right) = \frac{\pi}{2} \cdot 0 = 0$.
- From the unsimplified sum: $\sin\left(\frac{\pi}{2}\right) + \frac{\pi}{2}\cos\left(\frac{\pi}{2}\right) - \sin\left(\frac{\pi}{2}\right) = 1 + 0 - 1 = 0$.

Both evaluations agree.
