### Exercise 1. Dominant Terms in a Sequence

## Question

Compute

$$
\lim_{n \to \infty} \frac{4n^2 - 3n + 1}{2n^2 + 5n - 7}.
$$

Explain why the highest-degree terms determine the result.

## Solution

### Core Intuition: Growth Rates and Dominant Terms

When $n$ becomes very large, different powers of $n$ grow at vastly different speeds. A quadratic term like $n^2$ grows infinitely faster than a linear term like $n$ or a constant like $1$. Consequently, for large $n$, the lower-degree terms become negligible—like adding a few grains of sand to a mountain—leaving the **highest-degree (dominant) terms** in the numerator and denominator to dictate the overall ratio.

---

### 1. Step-by-Step Computation

To isolate the behavior of the highest-degree terms algebraically, factor out the dominant power $n^2$ from both the numerator and the denominator (equivalently, divide every term by $n^2$):

$$
\begin{aligned}
\lim_{n \to \infty} \frac{4n^2 - 3n + 1}{2n^2 + 5n - 7} 
&= \lim_{n \to \infty} \frac{n^2 \left(4 - \frac{3}{n} + \frac{1}{n^2}\right)}{n^2 \left(2 + \frac{5}{n} - \frac{7}{n^2}\right)} \\
&= \lim_{n \to \infty} \frac{4 - \frac{3}{n} + \frac{1}{n^2}}{2 + \frac{5}{n} - \frac{7}{n^2}}
\end{aligned}
$$

As $n \to \infty$, any fraction with a constant numerator and a positive power of $n$ in the denominator vanishes to zero:

$$
\lim_{n \to \infty} \frac{3}{n} = 0, \quad \lim_{n \to \infty} \frac{1}{n^2} = 0, \quad \lim_{n \to \infty} \frac{5}{n} = 0, \quad \lim_{n \to \infty} \frac{7}{n^2} = 0
$$

Applying standard limit laws (quotient and sum rules):

$$
\lim_{n \to \infty} \frac{4 - \frac{3}{n} + \frac{1}{n^2}}{2 + \frac{5}{n} - \frac{7}{n^2}} = \frac{4 - 0 + 0}{2 + 0 - 0} = \frac{4}{2} = 2
$$

---

### 2. Why the Highest-Degree Terms Determine the Result

1. **Relative Scale:** Expressing the numerator as $4n^2 \left(1 - \frac{3}{4n} + \frac{1}{4n^2}\right)$ shows that the lower-order terms act only as a tiny relative perturbation $\left(-\frac{3}{4n} + \frac{1}{4n^2}\right)$ around $1$. As $n \to \infty$, this relative correction shrinks to $0$, meaning $4n^2 - 3n + 1$ behaves asymptotically identically to $4n^2$.
2. **Matching Degrees:** Because both the numerator and the denominator are degree-$2$ polynomials, their dominant growth factors ($n^2$) cancel out completely in the ratio, leaving strictly the ratio of their leading coefficients ($\frac{4}{2} = 2$).

---

## Verification

Evaluate the sequence $a_n = \frac{4n^2 - 3n + 1}{2n^2 + 5n - 7}$ for increasingly large values of $n$ to confirm numerical convergence toward $2$:

- **For $n = 10$:**
  $$
  a_{10} = \frac{4(100) - 3(10) + 1}{2(100) + 5(10) - 7} = \frac{371}{243} \approx 1.527
  $$

- **For $n = 100$:**
  $$
  a_{100} = \frac{4(10\,000) - 3(100) + 1}{2(10\,000) + 5(100) - 7} = \frac{39\,701}{20\,493} \approx 1.937
  $$

- **For $n = 1\,000$:**
  $$
  a_{1\,000} = \frac{4(1\,000\,000) - 3(1\,000) + 1}{2(1\,000\,000) + 5(1\,000) - 7} = \frac{3\,997\,001}{2\,004\,993} \approx 1.9935
  $$

As $n$ increases by orders of magnitude, the lower-degree terms lose influence and $a_n$ approaches $2$ steadily, confirming the exact limit.
