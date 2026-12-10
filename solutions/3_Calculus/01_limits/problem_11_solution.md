### Exercise 11. An n-th Root

#### Question

Compute

$$\lim_{n \to \infty} \sqrt[n]{5^n + 2^n}$$

Explain which term dominates and why the transformation looks different from the case of a quotient of polynomials.

#### Solution

**1. Identifying the dominant term**

As $n \to \infty$, both $5^n$ and $2^n$ grow without bound, but $5^n$ dominates $2^n$ because the base $5$ is strictly larger than the base $2$. Rewriting $2^n$ relative to $5^n$ gives

$$\frac{2^n}{5^n} = \left(\frac{2}{5}\right)^n \to 0 \quad \text{as } n \to \infty$$

Wait—avoid `\text` per `hints.md` rule 7. Let's keep all explanatory words outside math blocks.

Rewriting $2^n$ relative to $5^n$ gives

$$\frac{2^n}{5^n} = \left(\frac{2}{5}\right)^n$$

Since $0 < \frac{2}{5} < 1$, we have $\left(\frac{2}{5}\right)^n \to 0$ as $n \to \infty$. Thus, $5^n$ is the dominant term inside the radical.

**2. Factoring out the dominant term and computing the limit**

Factor $5^n$ out of the sum inside the $n$-th root:

$$\begin{aligned} \sqrt[n]{5^n + 2^n} &= \sqrt[n]{5^n\left(1 + \frac{2^n}{5^n}\right)} \\ &= \sqrt[n]{5^n}\,\sqrt[n]{1 + \left(\frac{2}{5}\right)^n} \\ &= 5\left(1 + \left(\frac{2}{5}\right)^n\right)^{\frac{1}{n}} \end{aligned}$$

Now take the limit as $n \to \infty$. Since $\left(\frac{2}{5}\right)^n \to 0$, the expression inside the parentheses approaches $1$, and the exponent $\frac{1}{n}$ approaches $0$:

$$\lim_{n \to \infty} \sqrt[n]{5^n + 2^n} = 5 \cdot 1^0 = 5$$

**3. Comparison with a quotient of polynomials**

For a quotient of polynomials as $n \to \infty$, the standard algebraic move is to divide both the numerator and the denominator by $n^k$, where $k$ is the highest power of $n$ in the denominator. This turns each polynomial term into a constant times a negative power of $n$, such as $\frac{c}{n^m} \to 0$.

Here, the expression is an $n$-th root of a sum of exponentials rather than a rational function of powers of $n$:

- **Factoring instead of dividing numerator and denominator:** There is no fraction with a denominator to divide through; instead, the largest exponential base
