### Exercise 5. The Classical Limit Leading to the Number $e$

## Question

Compute

$$
\lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^n.
$$

Calculate several values for increasing $n$ and compare the observed behavior with the value of the limit. Explain why a few values do not constitute a proof.

## Solution

### Core Intuition: Balancing a Shrinking Base Against a Growing Exponent

The expression $\left(1 + \frac{1}{n}\right)^n$ represents a classic $1^\infty$ indeterminate form—a tug-of-war between two competing forces:
1. **The Base $\left(1 + \frac{1}{n}\right)$:** As $n$ grows, $\frac{1}{n}$ shrinks toward $0$, pulling the base ever closer to $1$. If the exponent were fixed, the result would collapse to $1$.
2. **The Exponent $(n)$:** Simultaneously, the exponent grows without bound toward $+\infty$. If the base were any fixed number strictly greater than $1$, the result would explode to $+\infty$.

Because these two opposing effects balance out at the exact same rate, the sequence neither collapses to $1$ nor diverges to $+\infty$; instead, it converges monotonically to Euler's number, $e \approx 2.718281828\dots$.

---

### 1. Value of the Limit

By definition (and provable via the Binomial Theorem and the Monotone Convergence Theorem), the limit is the fundamental mathematical constant $e$:

$$
\lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^n = e \approx 2.718281828459\dots
$$

---

### 2. Numerical Values for Increasing $n$

Let $a_n = \left(1 + \frac{1}{n}\right)^n$. Evaluating $a_n$ across several orders of magnitude reveals how the sequence approaches $e$ from below:

| $n$ | Expression $\left(1 + \frac{1}{n}\right)^n$ | Approximate Value of $a_n$ | Distance from $e$ ($e - a_n$) |
| :--- | :--- | :--- | :--- |
| $1$ | $(1 + 1)^1$ | $2.000000$ | $0.718282$ |
| $2$ | $(1 + 0.5)^2$ | $2.250000$ | $0.468282$ |
| $10$ | $(1 + 0.1)^{10}$ | $2.593742$ | $0.124539$ |
| $100$ | $(1 + 0.01)^{100}$ | $2.704814$ | $0.013468$ |
| $1\,000$ | $(1 + 0.001)^{1\,000}$ | $2.716924$ | $0.001358$ |
| $10\,000$ | $(1 + 0.0001)^{10\,000}$ | $2.718146$ | $0.000136$ |

- **Comparison with the Limit:**
  - Every computed term $a_n$ is strictly less than $e$ and increases steadily with $n$.
  - Notice the rate of convergence: multiplying $n$ by $10$ reduces the error $(e - a_n)$ by roughly a factor of $10$ (moving from $\approx 0.125$ at $n=10$, to $\approx 0.0135$ at $n=100$, to $\approx 0.00136$ at $n=1\,000$). By $n = 10\,000$, the sequence matches $e$ to three decimal places ($2.718$).

---

### 3. Why a Few Values Do Not Constitute a Proof

Computing finitely many terms—even for very large values of $n$—provides strong intuition, but it never proves convergence or the exact value of a limit for three fundamental reasons:

1. **A Limit Depends on *All* Tail Terms ($n > N$):**
   The formal definition of $\lim_{n \to \infty} a_n = L$ requires $|a_n - L| < \varepsilon$ to hold for *every* integer $n$ beyond some threshold $N$, extending infinitely far. Checking $10$ or even $10^9$ terms still leaves infinitely many terms unchecked.
2. **Delayed Divergence or Drift:**
   A sequence can appear to stabilize for millions of terms before diverging or shifting to a completely different value. For instance, the sequence $b_n = \left(1 + \frac{1}{n}\right)^n + \frac{n}{10^{100}}$ produces the exact same numerical values as $a_n$ for $n \le 10^{90}$ (to $10$ decimal places), yet $\lim_{n \to \infty} b_n = +\infty$.
3. **Finite Precision Cannot Identify Irrational Constants:**
   Decimal approximations like $2.718146$ only show that the sequence is near $2.718$; they cannot distinguish between $e$, the rational number $2.71828$, or $e + 10^{-12}$. Only an analytical proof—showing that $a_n$ is strictly increasing and bounded above (e.g., $a_n < 3$ via binomial expansion)—guarantees that a finite limit exists and equals $e$.

---

## Verification

1. **Exact Fractional Verification for Small $n$:**
   - For $n = 2$: $\left(1 + \frac{1}{2}\right)^2 = \left(\frac{3}{2}\right)^2 = \frac{9}{4} = 2.25$ (exact).
   - For $n = 3$: $\left(1 + \frac{1}{3}\right)^3 = \left(\frac{4}{3}\right)^3 = \frac{64}{27} \approx 2.37037$, confirming the upward progression $2 < 2.25 < 2.37037 < \dots < e$.

2. **Binomial Upper-Bound Check:**
   Expanding $a_n = \left(1 + \frac{1}{n}\right)^n$ via the Binomial Theorem gives:
   $$
   a_n = 1 + n\left(\frac{1}{n}\right) + \frac{n(n-1)}{2!}\frac{1}{n^2} + \dots + \frac{1}{n^n} < 1 + 1 + \frac{1}{2!} + \frac{1}{3!} + \dots + \frac{1}{n!}
   $$
   Since $k! \ge 2^{k-1}$ for all $k \ge 1$, this sum is bounded above by the geometric series:
   $$
   a_n < 1 + \left(1 + \frac{1}{2} + \frac{1}{4} + \dots + \frac{1}{2^{n-1}}\right) < 1 + 2 = 3
   $$
   This confirms analytically that $a_n$ is bounded above by $3$ for all $n \ge 1$, ensuring convergence.
