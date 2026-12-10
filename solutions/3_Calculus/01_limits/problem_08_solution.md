### Exercise 8. A Square Root in a Function Limit

## Question

Compute

$$
\lim_{x \to 4} \frac{\sqrt{x} - 2}{x - 4}
$$

by rationalizing the numerator. Compare the idea with Exercise 3 involving a sequence.

## Solution

### Core Intuition: Uncovering Hidden Common Factors via Conjugation

Direct substitution of $x = 4$ yields $\frac{\sqrt{4} - 2}{4 - 4} = \frac{0}{0}$, an indeterminate form that hides a common factor of $(x - 4)$ trapped inside the square-root expression $\sqrt{x} - 2$.

Multiplying the numerator and denominator by the **conjugate** $(\sqrt{x} + 2)$ uses the difference-of-squares identity $(A - B)(A + B) = A^2 - B^2$ to clear the radical in the numerator. Once the square root disappears, the hidden factor $(x - 4)$ emerges openly and cancels out, transforming an indeterminate $\frac{0}{0}$ ratio into a continuous expression that can be evaluated directly at $x = 4$.

---

### 1. Step-by-Step Computation by Rationalizing the Numerator

Multiply the numerator and denominator by the conjugate expression $\sqrt{x} + 2$ (valid for all $x \ge 0$, and in particular near $x = 4$):

$$
\begin{aligned}
\lim_{x \to 4} \frac{\sqrt{x} - 2}{x - 4} 
&= \lim_{x \to 4} \frac{(\sqrt{x} - 2)(\sqrt{x} + 2)}{(x - 4)(\sqrt{x} + 2)} \\
&= \lim_{x \to 4} \frac{(\sqrt{x})^2 - 2^2}{(x - 4)(\sqrt{x} + 2)} \\
&= \lim_{x \to 4} \frac{x - 4}{(x - 4)(\sqrt{x} + 2)}
\end{aligned}
$$

Because the limit as $x \to 4$ considers values arbitrarily close to $4$ with $x \neq 4$, the factor $x - 4$ is nonzero and cancels cleanly:

$$
\lim_{x \to 4} \frac{1}{\sqrt{x} + 2}
$$

Since $\sqrt{x} + 2$ is continuous and nonzero at $x = 4$, substitute $x = 4$ directly:

$$
\frac{1}{\sqrt{4} + 2} = \frac{1}{2 + 2} = \frac{1}{4}
$$

---

### 2. Comparison with Exercise 3 (Sequence Conjugation)

| Aspect | Exercise 3: $\lim_{n \to \infty} (\sqrt{n^2 + 5n} - n)$ | Exercise 8: $\lim_{x \to 4} \frac{\sqrt{x} - 2}{x - 4}$ |
| :--- | :--- | :--- |
| **Type of Indeterminate Form** | $\infty - \infty$ (difference of two diverging terms at infinity) | $\frac{0}{0}$ (ratio of two vanishing terms at a finite point) |
| **Role of the Conjugate** | Multiplies by $\frac{\sqrt{n^2 + 5n} + n}{\sqrt{n^2 + 5n} + n}$ to cancel the leading quadratic terms ($n^2 - n^2$) in the numerator. | Multiplies by $\frac{\sqrt{x} + 2}{\sqrt{x} + 2}$ to generate the linear factor $(x - 4)$ in the numerator so it cancels with the denominator. |
| **What Remains After Conjugation** | A ratio of positive infinities ($\frac{5n}{\sqrt{n^2 + 5n} + n}$) resolved by dominant-term division. | A continuous non-zero fraction ($\frac{1}{\sqrt{x} + 2}$) resolved by direct substitution at $x = 4$. |
| **Core Unifying Principle** | In both cases, $(A - B)(A + B) = A^2 - B^2$ removes a square root from a subtraction, trading an unstable difference ($A - B$) for a strictly positive, well-behaved sum ($A + B$) in the denominator. |

---

## Verification

1. **Alternative Factorization of the Denominator:**
   Notice that for $x \ge 0$, the denominator itself is a difference of squares: $x - 4 = (\sqrt{x})^2 - 2^2 = (\sqrt{x} - 2)(\sqrt{x} + 2)$. Substituting this directly gives:
   $$
   \lim_{x \to 4} \frac{\sqrt{x} - 2}{(\sqrt{x} - 2)(\sqrt{x} + 2)} = \lim_{x \to 4} \frac{1}{\sqrt{x} + 2} = \frac{1}{4}
   $$

2. **Derivative Recognition Check:**
   By the limit definition of the derivative, $\lim_{x \to 4} \frac{\sqrt{x} - \sqrt{4}}{x - 4}$ is precisely $f'(4)$ for $f(x) = \sqrt{x}$. Since $f'(x) = \frac{1}{2\sqrt{x}}$, evaluating at $x = 4$ gives $f'(4) = \frac{1}{2\sqrt{4}} = \frac{1}{4}$.

3. **Numerical Approach Check:**
   - **From the left ($x = 3.96$):** $\frac{\sqrt{3.96} - 2}{3.96 - 4} \approx \frac{1.989975 - 2}{-0.04} = \frac{-0.010025}{-0.04} \approx 0.2506$
   - **From the right ($x = 4.04$):** $\frac{\sqrt{4.04} - 2}{4.04 - 4} \approx \frac{2.009975 - 2}{0.04} = \frac{0.009975}{0.04} \approx 0.2494$
   Both sides converge tightly to $\frac{1}{4} = 0.25$.
