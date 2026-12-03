### Exercise 2. Different Growth Rates

## Question

Compute

$$
\lim_{n \to \infty} \frac{3n + 1}{n^2 + 4}, \qquad \lim_{n \to \infty} \frac{2n^3 - n}{5n^2 + 1}.
$$

Compare the two cases and formulate a general observation about the degrees of the polynomials in the numerator and denominator.

## Solution

### Core Intuition: Comparing Polynomial Growth Rates

When taking the limit of a rational expression as $n \to \infty$, the outcome is governed by a race between the highest-degree term in the numerator and the highest-degree term in the denominator:
1. **Denominator Wins ($\text{deg(num)} < \text{deg(den)}$):** The denominator grows much faster than the numerator, pulling the entire fraction down to $0$.
2. **Numerator Wins ($\text{deg(num)} > \text{deg(den)}$):** The numerator outpaces the denominator without bound, driving the expression toward $+\infty$ or $-\infty$ (depending on the signs of the leading coefficients).

---

### 1. First Limit: $\lim_{n \to \infty} \frac{3n + 1}{n^2 + 4}$

Divide both the numerator and the denominator by $n^2$, the highest power of $n$ in the denominator:

$$
\begin{aligned}
\lim_{n \to \infty} \frac{3n + 1}{n^2 + 4} 
&= \lim_{n \to \infty} \frac{\frac{3n}{n^2} + \frac{1}{n^2}}{\frac{n^2}{n^2} + \frac{4}{n^2}} \\
&= \lim_{n \to \infty} \frac{\frac{3}{n} + \frac{1}{n^2}}{1 + \frac{4}{n^2}}
\end{aligned}
$$

As $n \to \infty$, all terms with positive powers of $n$ in their denominators approach $0$:

$$
\frac{0 + 0}{1 + 0} = \frac{0}{1} = 0
$$

---

### 2. Second Limit: $\lim_{n \to \infty} \frac{2n^3 - n}{5n^2 + 1}$

Divide both the numerator and the denominator by $n^2$, the highest power of $n$ in the denominator:

$$
\begin{aligned}
\lim_{n \to \infty} \frac{2n^3 - n}{5n^2 + 1} 
&= \lim_{n \to \infty} \frac{\frac{2n^3}{n^2} - \frac{n}{n^2}}{\frac{5n^2}{n^2} + \frac{1}{n^2}} \\
&= \lim_{n \to \infty} \frac{2n - \frac{1}{n}}{5 + \frac{1}{n^2}}
\end{aligned}
$$

As $n \to \infty$:
- In the numerator, $2n \to +\infty$ while $\frac{1}{n} \to 0$, so the numerator grows without bound toward $+\infty$.
- In the denominator, $5 + \frac{1}{n^2} \to 5 > 0$.

Dividing a quantity growing toward $+\infty$ by a positive constant ($5$) gives:

$$
\lim_{n \to \infty} \frac{2n^3 - n}{5n^2 + 1} = +\infty
$$

*(Note: Because the sequence increases without bound, it diverges to $+\infty$ and has no finite limit.)*

---

### 3. Comparison and General Observation

- **Comparison of the Two Cases:**
  - In the first expression, the numerator is linear (degree $1$) while the denominator is quadratic (degree $2$). Because $n^2$ grows an order of magnitude faster than $n$, the ratio collapses to $0$.
  - In the second expression, the numerator is cubic (degree $3$) while the denominator is quadratic (degree $2$). Because $2n^3$ outgrows $5n^2$ by a factor proportional to $n$, the ratio diverges to $+\infty$.

- **General Rule for Rational Functions $\frac{P(n)}{Q(n)}$ as $n \to \infty$:**
  Let $P(n) = a_p n^p + \dots + a_0$ (with $a_p \neq 0$) have degree $p$, and $Q(n) = b_q n^q + \dots + b_0$ (with $b_q \neq 0$) have degree $q$:
  1. **If $p < q$:** $\lim_{n \to \infty} \frac{P(n)}{Q(n)} = 0$.
  2. **If $p = q$:** $\lim_{n \to \infty} \frac{P(n)}{Q(n)} = \frac{a_p}{b_q}$ (the ratio of leading coefficients).
  3. **If $p > q$:** $\lim_{n \to \infty} \frac{P(n)}{Q(n)} = +\infty$ if $\frac{a_p}{b_q} > 0$, and $-\infty$ if $\frac{a_p}{b_q} < 0$.

---

## Verification

1. **Numerical Check for Sequence 1 ($a_n = \frac{3n + 1}{n^2 + 4}$):**
   - For $n = 10$: $a_{10} = \frac{31}{104} \approx 0.298$
   - For $n = 100$: $a_{100} = \frac{301}{10\,004} \approx 0.0301$
   - For $n = 1\,000$: $a_{1\,000} = \frac{3\,001}{1\,000\,004} \approx 0.0030$
   The values shrink steadily toward $0$, matching the dominant ratio $\frac{3n}{n^2} = \frac{3}{n}$.

2. **Numerical Check for Sequence 2 ($b_n = \frac{2n^3 - n}{5n^2 + 1}$):**
   - For $n = 10$: $b_{10} = \frac{2\,000 - 10}{501} = \frac{1\,990}{501} \approx 3.972$
   - For $n = 100$: $b_{100} = \frac{2\,000\,000 - 100}{50\,001} \approx 39.997$
   - For $n = 1\,000$: $b_{1\,000} = \frac{2\,000\,000\,000 - 1\,000}{5\,000\,001} \approx 399.9997$
   As $n$ increases tenfold, $b_n$ increases tenfold (closely tracking the asymptotic line $\frac{2}{5}n = 0.4n$), confirming divergence to $+\infty$.
