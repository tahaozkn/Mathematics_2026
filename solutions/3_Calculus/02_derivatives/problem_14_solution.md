### Problem 14. Continuity and Differentiability of a Piecewise Function

#### Question

Investigate the behavior at $x = 0$ of

$$
f(x) =
\begin{cases}
x^2, & x \ge 0, \\
ax, & x < 0.
\end{cases}
$$

For which values of $a$ is the function continuous? For which values do the one-sided derivatives exist and agree? For which value of $a$ is the function differentiable? Explain why continuity alone is not sufficient.

#### Solution

**1. Continuity at $x = 0$**

Check the three quantities required for continuity at $x = 0$:

- **Function value:** Since $0 \ge 0$, use the first branch $f(x) = x^2$:

$$
f(0) = 0^2 = 0
$$

- **Right-hand limit ($x \to 0^+$):**

$$
\lim_{x \to 0^+} f(x) = \lim_{x \to 0^+} x^2 = 0
$$

- **Left-hand limit ($x \to 0^-$):**

$$
\lim_{x \to 0^-} f(x) = \lim_{x \to 0^-} (ax) = a \cdot 0 = 0
$$

Since $\lim_{x \to 0^-} f(x) = \lim_{x \to 0^+} f(x) = f(0) = 0$ for every real number $a$, the function $f$ is continuous at $x = 0$ for **all $a \in \mathbb{R}$**.

**2. One-sided derivatives at $x = 0$**

Compute the right-hand derivative $f'_+(0)$ and left-hand derivative $f'_-(0)$ directly from the difference quotient definition using $f(0) = 0$:

- **Right-hand derivative ($h \to 0^+$):** For $h > 0$, $f(h) = h^2$, so

$$
f'_+(0) = \lim_{h \to 0^+} \frac{f(h) - f(0)}{h} = \lim_{h \to 0^+} \frac{h^2 - 0}{h} = \lim_{h \to 0^+} h = 0
$$

- **Left-hand derivative ($h \to 0^-$):** For $h < 0$, $f(h) = ah$, so

$$
f'_-(0) = \lim_{h \to 0^-} \frac{f(h) - f(0)}{h} = \lim_{h \to 0^-} \frac{ah - 0}{h} = \lim_{h \to 0^-} a = a
$$

Both one-sided derivatives exist for all $a \in \mathbb{R}$, with $f'_+(0) = 0$ and $f'_-(0) = a$. They agree if and only if

$$
f'_-(0) = f'_+(0) \iff a = 0
$$

**3. Differentiability at $x = 0$**

A function is differentiable at $x = 0$ if and only if the two-sided limit $\lim_{h \to 0} \frac{f(h) - f(0)}{h}$ exists as a finite number, which requires both one-sided derivatives to exist and be equal.

Therefore, $f$ is differentiable at $x = 0$ only for

$$
a = 0
$$

with $f'(0) = 0$.

**4. Why continuity alone is not sufficient**

Continuity at $x = 0$ guarantees only that the two pieces of the graph meet at the point $(0, 0)$ without a jump or gap. However, meeting at a single point does not control the **slopes** at which the two branches enter $(0, 0)$:

- For $a \neq 0$, the left branch $y = ax$ approaches $(0, 0)$ with nonzero slope $a$, whereas the right branch $y = x^2$ approaches $(0, 0)$ horizontally with slope $0$. This creates a sharp corner (kink) at $(0, 0)$, so there is no unique tangent line.
- Only when $a = 0$ do both branches share the same horizontal slope $0$ at $(0, 0)$, producing a smooth transition and a well-defined tangent line $y = 0$.

#### Verification

**1. Case $a = 0$:**

When $a = 0$, the piecewise function becomes

$$
f(x) =
\begin{cases}
x^2, & x \ge 0, \\
0, & x < 0.
\end{cases}
$$

For all $h \neq 0$, the difference quotient satisfies

$$
\left| \frac{f(h) - f(0)}{h} \right| =
\begin{cases}
|h|, & h > 0, \\
0, & h < 0,
\end{cases}
$$

so $0 \le \left| \frac{f(h) - f(0)}{h} \right| \le |h|$. By the squeeze theorem, $\lim_{h \to 0} \frac{f(h) - f(0)}{h} = 0$, confirming $f'(0) = 0$.

**2. Counterexample case $a = 2$:**

When $a = 2$, $f$ is continuous at $x = 0$ since $\lim_{x \to 0^-} (2x) = 0 = f(0) = \lim_{x \to 0^+} x^2$, yet the difference quotient gives

$$
\lim_{h \to 0^-} \frac{2h - 0}{h} = 2 \neq 0 = \lim_{h \to 0^+} \frac{h^2 - 0}{h}
$$

confirming that continuity holds while differentiability fails whenever $a \neq 0$.
```
