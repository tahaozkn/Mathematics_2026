### Problem 11. Derivative from the Definition

#### Question

Using only

$$
f'(x) = \lim_{h \to 0} \frac{f(x + h) - f(x)}{h},
$$

find the derivative of $f(x) = x^2$. Compare the result with the power rule and indicate where the limit is used in the calculation.

#### Solution

**1. Setting up the difference quotient**

For $f(x) = x^2$, evaluate $f(x + h)$:

$$
f(x + h) = (x + h)^2 = x^2 + 2xh + h^2
$$

Substitute $f(x + h)$ and $f(x)$ into the definition of the derivative:

$$
f'(x) = \lim_{h \to 0} \frac{(x + h)^2 - x^2}{h}
$$

**2. Algebraic simplification before taking the limit**

Expand the numerator and cancel the $x^2$ terms:

$$
\begin{aligned}
f'(x) &= \lim_{h \to 0} \frac{x^2 + 2xh + h^2 - x^2}{h} \\
&= \lim_{h \to 0} \frac{2xh + h^2}{h} \\
&= \lim_{h \to 0} \frac{h(2x + h)}{h}
\end{aligned}
$$

Since $h \to 0$ implies $h \neq 0$, cancel the common factor $h$ in the numerator and denominator:

$$
f'(x) = \lim_{h \to 0} (2x + h)
$$

**3. Evaluating the limit**

Now apply the limit as $h \to 0$. Because $2x + h$ is a continuous linear function of $h$, substitute $h = 0$:

$$
f'(x) = 2x + 0 = 2x
$$

**4. Where the limit is used and comparison with the power rule**

- **Role of the limit:** In the difference quotient $\frac{(x + h)^2 - x^2}{h}$, we cannot immediately set $h = 0$ because that produces the indeterminate form $\frac{0}{0}$. The condition $h \to 0$ (which guarantees $h \neq 0$) allows us to cancel the factor $h$ algebraically. The limit operation itself is explicitly used in the final step to evaluate $\lim_{h \to 0} (2x + h) = 2x$, capturing the instantaneous rate of change as the secant interval shrinks to zero.
- **Comparison with the power rule:** The power rule states that $\frac{d}{dx}(x^n) = nx^{n-1}$. For $n = 2$, this gives $2x^{2 - 1} = 2x$, which matches the result derived from the limit definition. The limit calculation demonstrates why the exponent $2$ comes down as a coefficient and why the remaining term $h$ vanishes.

#### Verification

**1. Pointwise check at $x = 3$:**

- From the derived formula: $f'(3) = 2(3) = 6$.
- From the difference quotient at $x = 3$:

$$
\begin{aligned}
\lim_{h \to 0} \frac{(3 + h)^2 - 3^2}{h} &= \lim_{h \to 0} \frac{9 + 6h + h^2 - 9}{h} \\
&= \lim_{h \to 0} (6 + h) \\
&= 6
\end{aligned}
$$

**2. Alternative algebraic factorization check:**

Using the difference of squares $a^2 - b^2 = (a - b)(a + b)$ with $a = x + h$ and $b = x$:

$$
\begin{aligned}
\lim_{h \to 0} \frac{(x + h)^2 - x^2}{h} &= \lim_{h \to 0} \frac{((x + h) - x)((x + h) + x)}{h} \\
&= \lim_{h \to 0} \frac{h(2x + h)}{h} \\
&= \lim_{h \to 0} (2x + h) \\
&= 2x
\end{aligned}
$$

Both methods confirm $f'(x) = 2x$.
