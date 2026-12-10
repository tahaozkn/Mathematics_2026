### Problem 15. The Difference Quotient as a Check of the Derivative

#### Question

Choose one function from the problem set and a point $x_0$ at which the derivative exists. Compute $f'(x_0)$ exactly, and then calculate

$$
\frac{f(x_0 + h) - f(x_0)}{h}
$$

for $h = 1$, $0.1$, and $0.01$. Compare the values with $f'(x_0)$ and explain why the difference quotient approaching a single number is consistent with the definition of the derivative, while a few computations do not replace a limit argument.

#### Solution

**1. Selection of function and point**

Select $f(x) = x^2 - 3x + 1$ and $x_0 = 2$. Since $f$ is a polynomial, it is differentiable everywhere on $\mathbb{R}$, so $f'(2)$ exists.

**2. Exact value of $f'(2)$**

Differentiating $f(x) = x^2 - 3x + 1$ gives $f'(x) = 2x - 3$. Evaluating at $x_0 = 2$:

$$
f'(2) = 2(2) - 3 = 1
$$

**3. Calculating the difference quotient for $h = 1$, $0.1$, and $0.01$**

First find $f(2)$:

$$
f(2) = 2^2 - 3(2) + 1 = 4 - 6 + 1 = -1
$$

Simplify the difference quotient algebraically for general $h \neq 0$:

$$
\begin{aligned}
\frac{f(2 + h) - f(2)}{h} &= \frac{\left((2 + h)^2 - 3(2 + h) + 1\right) - (-1)}{h} \\
&= \frac{(4 + 4h + h^2 - 6 - 3h + 1) + 1}{h} \\
&= \frac{h + h^2}{h} \\
&= 1 + h
\end{aligned}
$$

Now evaluate $1 + h$ at each specified step size:

- For $h = 1$:

$$
\frac{f(2 + 1) - f(2)}{1} = 1 + 1 = 2
$$

- For $h = 0.1$:

$$
\frac{f(2 + 0.1) - f(2)}{0.1} = 1 + 0.1 = 1.1
$$

- For $h = 0.01$:

$$
\frac{f(2 + 0.01) - f(2)}{0.01} = 1 + 0.01 = 1.01
$$

**4. Comparison with $f'(2) = 1$**

As $h$ decreases through $1$, $0.1$, and $0.01$, the difference quotient takes the values $2$, $1.1$, and $1.01$, moving closer to $1$ with each step:

- At $h = 1$: error is $|2 - 1| = 1$.
- At $h = 0.1$: error is $|1.1 - 1| = 0.1$.
- At $h = 0.01$: error is $|1.01 - 1| = 0.01$.

**5. Why this is consistent with the derivative, yet does not replace a limit proof**

- **Consistency with the definition:** By definition, $f'(2) = \lim_{h \to 0} \frac{f(2 + h) - f(2)}{h}$. Observing the difference quotient approach $1$ as $h$ shrinks toward $0$ matches this limit and serves as a practical numerical check against algebra or differentiation errors.
- **Why finite samples do not replace a limit proof:** Three evaluations only sample specific positive values of $h$. Numerical trends alone cannot establish that the difference quotient stays arbitrarily close to $1$ for *all* sufficiently small $h$ (both $h > 0$ and $h < 0$), nor can they rule out irregular behavior on even smaller scales (such as oscillations, corners, or cusps at scales smaller than $0.01$). A rigorous proof requires evaluating the limit analytically over all $h \to 0$.

#### Verification

**1. Direct evaluation of $f(2 + h)$ without prior simplification:**

- For $h = 1$:

$$
\frac{f(3) - f(2)}{1} = \frac{(3^2 - 3(3) + 1) - (-1)}{1} = \frac{1 - (-1)}{1} = 2
$$

- For $h = 0.1$:

$$
\frac{f(2.1) - f(2)}{0.1} = \frac{(2.1^2 - 3(2.1) + 1) - (-1)}{0.1} = \frac{(4.41 - 6.3 + 1) + 1}{0.1} = \frac{0.11}{0.1} = 1.1
$$

- For $h = 0.01$:

$$
\frac{f(2.01) - f(2)}{0.01} = \frac{(2.01^2 - 3(2.01) + 1) - (-1)}{0.01} = \frac{(4.0401 - 6.03 + 1) + 1}{0.01} = \frac{0.0101}{0.01} = 1.01
$$

**2. Analytical limit confirmation:**

Because the simplified expression $1 + h$ holds for every $h \neq 0$, taking the two-sided limit gives

$$
\lim_{h \to 0} \frac{f(2 + h) - f(2)}{h} = \lim_{h \to 0} (1 + h) = 1
$$

which confirms both the numerical sequence and the exact derivative $f'(2) = 1$.
