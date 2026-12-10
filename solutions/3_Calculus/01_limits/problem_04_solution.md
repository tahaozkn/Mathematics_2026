### Exercise 4. Powers and Oscillation

## Question

Analyze

$$
\left(\frac{2}{3}\right)^n, \qquad \left(\frac{3}{2}\right)^n, \qquad (-1)^n, \qquad \frac{(-1)^n}{n}.
$$

For each sequence, describe the type of behavior and justify your answer.

## Solution

### Core Intuition: Magnitude Controls Convergence, Sign Controls Oscillation

When analyzing sequences involving powers $r^n$ or alternating signs $(-1)^n$, separate the **magnitude** (distance from zero) from the **sign** (direction):
1. **Exponential Scaling ($r^n$):** Repeated multiplication by a constant ratio $r$ either shrinks terms toward $0$ (if $|r| < 1$) or explodes them without bound (if $|r| > 1$).
2. **Oscillation vs. Convergence:** Alternating signs $(-1)^n$ force a sequence to bounce back and forth across zero. However, oscillation alone does not prevent convergence—if the amplitude of the bounces shrinks to $0$, the sequence is squeezed onto a single limit.

---

### 1. Geometric Decay: $a_n = \left(\frac{2}{3}\right)^n$

- **Type of Behavior:** **Monotonically decreasing and convergent** to $0$.
- **Justification:**
  - Because the base satisfies $0 < \frac{2}{3} < 1$, each successive term multiplies the previous term by $\frac{2}{3}$, reducing its value by one-third at every step ($a_{n+1} = \frac{2}{3}a_n < a_n$).
  - Since $\left|\frac{2}{3}\right| < 1$, raising it to higher powers drives the magnitude toward zero:
    $$
    \lim_{n \to \infty} \left(\frac{2}{3}\right)^n = 0
    $$

---

### 2. Geometric Growth: $b_n = \left(\frac{3}{2}\right)^n$

- **Type of Behavior:** **Monotonically increasing and divergent** to $+\infty$.
- **Justification:**
  - Because the base satisfies $\frac{3}{2} = 1.5 > 1$, each successive term grows by $50\%$ over the previous term ($b_{n+1} = \frac{3}{2}b_n > b_n$).
  - Writing $\frac{3}{2} = 1 + \frac{1}{2}$ and applying Bernoulli's inequality gives $\left(1 + \frac{1}{2}\right)^n \ge 1 + \frac{n}{2}$ for all $n \ge 1$. Since $1 + \frac{n}{2} \to +\infty$ as $n \to \infty$, the sequence grows without bound:
    $$
    \lim_{n \to \infty} \left(\frac{3}{2}\right)^n = +\infty
    $$

---

### 3. Bounded Oscillation: $c_n = (-1)^n$

- **Type of Behavior:** **Bounded, non-convergent (divergent by oscillation)**.
- **Justification:**
  - The terms alternate endlessly between two fixed values:
    $$
    c_n = \begin{cases} 1, & \text{if } n \text{ is even,} \\ -1, & \text{if } n \text{ is odd.} \end{cases}
    $$
  - Although the sequence is bounded ($|c_n| = 1$ for all $n$), it has two distinct subsequential limits: the even subsequence $(c_{2k})$ converges to $1$, while the odd subsequence $(c_{2k+1})$ converges to $-1$. Because a convergent sequence must have a unique limit for all subsequences, $\lim_{n \to \infty} (-1)^n$ **does not exist**.

---

### 4. Damped Oscillation: $d_n = \frac{(-1)^n}{n}$

- **Type of Behavior:** **Oscillating and convergent** to $0$.
- **Justification:**
  - The numerator $(-1)^n$ makes the terms alternate in sign (positive for even $n$, negative for odd $n$), while the denominator $n$ shrinks the magnitude toward zero.
  - For every $n \ge 1$, the sequence is trapped between two bounding sequences:
    $$
    -\frac{1}{n} \le \frac{(-1)^n}{n} \le \frac{1}{n}
    $$
  - Since $\lim_{n \to \infty} \left(-\frac{1}{n}\right) = 0$ and $\lim_{n \to \infty} \frac{1}{n} = 0$, the **Squeeze Theorem** forces the oscillating sequence to converge to the same limit:
    $$
    \lim_{n \to \infty} \frac{(-1)^n}{n} = 0
    $$

---

## Summary Comparison

| Sequence | Monotonic? | Bounded? | Oscillating? | Limit as $n \to \infty$ |
| :--- | :---: | :---: | :---: | :---: |
| $\left(\frac{2}{3}\right)^n$ | Yes (decreasing) | Yes | No | $0$ |
| $\left(\frac{3}{2}\right)^n$ | Yes (increasing) | No | No | $+\infty$ (diverges) |
| $(-1)^n$ | No | Yes | Yes (constant amplitude) | Does not exist (diverges) |
| $\frac{(-1)^n}{n}$ | No | Yes | Yes (damped amplitude) | $0$ |

---

## Verification

Evaluate the first few terms of each sequence ($n = 1, 2, 3, 4$) alongside a large index ($n = 10$) to confirm the qualitative behavior:

1. **$a_n = \left(\frac{2}{3}\right)^n$:** $\frac{2}{3} \approx 0.667, \ \frac{4}{9} \approx 0.444, \ \frac{8}{27} \approx 0.296, \ \frac{16}{81} \approx 0.198 \implies a_{10} \approx 0.0173$ (shrinks steadily to $0$).
2. **$b_n = \left(\frac{3}{2}\right)^n$:** $1.5, \ 2.25, \ 3.375, \ 5.0625 \implies b_{10} \approx 57.67$ (grows rapidly without bound).
3. **$c_n = (-1)^n$:** $-1, \ 1, \ -1, \ 1 \implies c_{10} = 1, \ c_{11} = -1$ (never settles near a single value).
4. **$d_n = \frac{(-1)^n}{n}$:** $-1, \ 0.5, \ -0.333, \ 0.25 \implies d_{10} = 0.1, \ d_{11} \approx -0.0909$ (bounces across $0$ with vanishing amplitude).
