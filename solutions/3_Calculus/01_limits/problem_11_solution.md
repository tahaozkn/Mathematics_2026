### Exercise 11. An n-th Root

#### Question

Compute

$$
\lim_{n \to \infty} \sqrt[n]{5^n + 2^n}
$$

Explain which term dominates and why the transformation looks different from the case of a quotient of polynomials.

#### Solution

**1. Identifying the dominant term**

As $n \to \infty$, both $5^n$ and $2^n$ grow without bound, but $5^n$ dominates $2^n$ because the base $5$ is strictly larger than the base $2$. Rewriting $2^n$ relative to $5^n$ gives

$$
\frac{2^n}{5^n} = \left(\frac{2}{5}\right)^n
$$

Since $0 < \frac{2}{5} < 1$, we have $\left(\frac{2}{5}\right)^n \to 0$ as $n \to \infty$. Thus, $5^n$ is the dominant term inside the radical.

**2. Factoring out the dominant term and computing the limit**

Factor $5^n$ out of the sum inside the $n$-th root:

$$
\begin{aligned}
\sqrt[n]{5^n + 2^n} &= \sqrt[n]{5^n\left(1 + \frac{2^n}{5^n}\right)} \\
&= \sqrt[n]{5^n}\,\sqrt[n]{1 + \left(\frac{2}{5}\right)^n} \\
&= 5\left(1 + \left(\frac{2}{5}\right)^n\right)^{\frac{1}{n}}
\end{aligned}
$$

Now take the limit as $n \to \infty$. Since $\left(\frac{2}{5}\right)^n \to 0$, the expression inside the parentheses approaches $1$, and the exponent $\frac{1}{n}$ approaches $0$:

$$
\lim_{n \to \infty} \sqrt[n]{5^n + 2^n} = 5 \cdot 1^0 = 5
$$

**3. Comparison with a quotient of polynomials**

For a quotient of polynomials as $n \to \infty$, the standard algebraic move is to divide both the numerator and the denominator by $n^k$, where $k$ is the highest power of $n$ in the denominator. This turns each polynomial term into a constant times a negative power of $n$, such as $\frac{c}{n^m} \to 0$.

Here, the expression is an $n$-th root of a sum of exponentials rather than a rational function of powers of $n$:

- **Factoring instead of dividing numerator and denominator:** There is no fraction with a denominator to divide through; instead, the largest exponential base $5^n$ is factored out of the sum so the $n$-th root can pull out $\sqrt[n]{5^n} = 5$.
- **Exponential ratios instead of power decay:** Factoring $5^n$ produces a geometric ratio $\left(\frac{2}{5}\right)^n$ whose base is a constant fraction rather than a negative power of $n$.
- **Vanishing exponent on a bounded base:** Unlike a polynomial limit where the power of $n$ stays fixed and forces $\frac{1}{n} \to 0$, here the root index grows so the outer exponent $\frac{1}{n}$ goes to $0$ while the inner factor approaches $1$.

#### Verification

Evaluate $\sqrt[n]{5^n + 2^n}$ for increasing values of $n$:

- For $n = 1$: $\sqrt[1]{5^1 + 2^1} = 7$
- For $n = 2$: $\sqrt[2]{5^2 + 2^2} = \sqrt{29} \approx 5.385$
- For $n = 5$: $\sqrt[5]{5^5 + 2^5} = \sqrt[5]{3125 + 32} = \sqrt[5]{3157} \approx 5.002$

As $n$ increases, $\left(\frac{2}{5}\right)^n$ shrinks rapidly toward $0$ and $\left(1 + \left(\frac{2}{5}\right)^n\right)^{\frac{1}{n}}$ approaches $1$, confirming that the limit is $5$.
