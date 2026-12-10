### Exercise 6. From a Sequence to a Function — Limit at Infinity

## Question

Compute

$$
\lim_{x \to \infty} \frac{3x^2 - x + 1}{5x^2 + 4x - 2}.
$$

Compare the method with Exercise 1. Explain what changes when moving from $n$ to a real variable $x$, and what stays the same.

## Solution

### Core Intuition: Discrete Steps vs. Continuous Flow at Infinity

Moving from a sequence limit ($n \to \infty$, where $n \in \mathbb{N}$) to a function limit ($x \to \infty$, where $x \in \mathbb{R}$) bridges discrete and continuous analysis. Even though $x$ sweeps smoothly across every real number rather than jumping from integer to integer, the large-scale hierarchy of powers ($x^2 \gg x \gg 1$) behaves identically. The exact same algebraic isolation of the dominant term resolves the limit.

---

### 1. Step-by-Step Computation

For $x > 0$, factor out the highest power $x^2$ from both the numerator and the denominator (equivalently, divide every term by $x^2$):

$$
\begin{aligned}
\lim_{x \to \infty} \frac{3x^2 - x + 1}{5x^2 + 4x - 2} 
&= \lim_{x \to \infty} \frac{x^2 \left(3 - \frac{1}{x} + \frac{1}{x^2}\right)}{x^2 \left(5 + \frac{4}{x} - \frac{2}{x^2}\right)} \\
&= \lim_{x \to \infty} \frac{3 - \frac{1}{x} + \frac{1}{x^2}}{5 + \frac{4}{x} - \frac{2}{x^2}}
\end{aligned}
$$

As $x \to \infty$, any fraction with a constant numerator and a positive power of $x$ in the denominator approaches $0$:

$$
\lim_{x \to \infty} \frac{1}{x} = 0, \qquad \lim_{x \to \infty} \frac{1}{x^2} = 0, \qquad \lim_{x \to \infty} \frac{4}{x} = 0, \qquad \lim_{x \to \infty} \frac{2}{x^2} = 0
$$

Applying the quotient and sum rules for function limits yields:

$$
\lim_{x \to \infty} \frac{3 - \frac{1}{x} + \frac{1}{x^2}}{5 + \frac{4}{x} - \frac{2}{x^2}} = \frac{3 - 0 + 0}{5 + 0 - 0} = \frac{3}{5}
$$

---

### 2. Comparison with Exercise 1: What Stays the Same vs. What Changes

#### What Stays the Same
1. **Algebraic Technique:** Factoring out the highest-degree term ($x^2$ here, $n^2$ in Exercise 1) and canceling it from numerator and denominator is identical.
2. **Dominant-Term Principle:** In both settings, lower-degree terms ($-x + 1$ and $4x - 2$) become negligible relative to $x^2$ as the argument grows large, leaving only the ratio of the leading coefficients ($\frac{3}{5}$).
3. **Arithmetic Limit Laws:** Sum, difference, product, and quotient rules for limits apply in the exact same way once individual terms converge to finite constants.

#### What Changes When Moving from $n$ to $x$
1. **Domain of the Argument (Discrete vs. Continuous):**
   - In Exercise 1, $n \in \mathbb{N} = \{1, 2, 3, \dots\}$ takes only positive integer values; the limit describes a discrete list of points approaching a horizontal line.
   - Here, $x \in \mathbb{R}$ varies continuously over all real numbers (sufficiently large); the limit describes a smooth curve approaching a **horizontal asymptote** $y = \frac{3}{5}$.
2. **Domain Restrictions and Vertical Asymptotes:**
   - Because $x$ takes all real values, the denominator $5x^2 + 4x - 2$ could potentially equal zero at real roots $x = \frac{-2 \pm \sqrt{14}}{5} \approx 0.348$ and $-1.148$. However, since we take $x \to \infty$, we only care about $x > 1$, where the denominator is strictly positive and non-zero.
3. **Direction of Infinity ($x \to +\infty$ vs. $x \to -\infty$):**
   - For sequences, $n \to \infty$ always means $n \to +\infty$ because natural numbers are bounded below by $1$.
   - For real functions, $x$ can also tend to $-\infty$. (In this rational function, because $x^2$ is an even power, $\lim_{x \to -\infty} \frac{3x^2 - x + 1}{5x^2 + 4x - 2}$ also equals $\frac{3}{5}$, though for odd-degree expressions or radicals like $\sqrt{x^2} = |x|$, the sign of $x$ matters critically.)
4. **Relationship via Sequential Characterization (Heine's Definition):**
   - If $\lim_{x \to \infty} f(x) = L$, then for *every* sequence $x_n \to \infty$ (including $x_n = n$), we automatically have $\lim_{n \to \infty} f(x_n) = L$. The converse, however, is false: a function like $\sin(\pi x)$ equals $0$ at every integer $x = n$, yet $\lim_{x \to \infty} \sin(\pi x)$ does not exist because the function oscillates between $-1$ and $1$ at non-integer values of $x$.

---

## Verification

1. **Test Non-Integer Real Inputs:**
   Evaluate $f(x) = \frac{3x^2 - x + 1}{5x^2 + 4x - 2}$ at large non-integer values of $x$ to verify continuous convergence toward $\frac{3}{5} = 0.6$:
   - **For $x = 50.5$:**
     $$
     f(50.5) = \frac{3(2550.25) - 50.5 + 1}{5(2550.25) + 4(50.5) - 2} = \frac{7601.25}{12951.25} \approx 0.5869
     $$
   - **For $x = 1\,000.25$:**
     $$
     f(1\,000.25) \approx \frac{3\,001\,500.19 - 999.25}{5\,002\,500.31 + 3\,999.00} = \frac{3\,000\,500.94}{5\,006\,499.31} \approx 0.59932
     $$

2. **Asymptotic Remainder Check:**
   Perform polynomial division to separate the horizontal asymptote from the decaying remainder:
   $$
   \frac{3x^2 - x + 1}{5x^2 + 4x - 2} = \frac{3}{5} + \frac{-\frac{17}{5}x + \frac{11}{5}}{5x^2 + 4x - 2}
   $$
   As $x \to \infty$, the remainder fraction has degree $1$ in the numerator and degree $2$ in the denominator, so it vanishes to $0$, confirming the exact limit $\frac{3}{5}$.
