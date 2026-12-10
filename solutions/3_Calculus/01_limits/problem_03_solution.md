### Exercise 3. A Square Root and Removing an Indeterminate Form

## Question

Compute

$$
\lim_{n \to \infty} \left(\sqrt{n^2 + 5n} - n\right).
$$

Use the conjugate expression and explain why this transformation removes the difficulty.

## Solution

### Core Intuition: Resolving the $\infty - \infty$ Tug-of-War via Conjugation

As $n \to \infty$, both $\sqrt{n^2 + 5n}$ and $n$ grow without bound toward $+\infty$. This produces the indeterminate form $\infty - \infty$—a delicate tug-of-war where two infinite quantities subtract, making it impossible to tell by inspection whether their difference settles to a finite number, shrinks to $0$, or explodes to $\infty$.

Multiplying and dividing by the **conjugate expression** $\left(\sqrt{n^2 + 5n} + n\right)$ leverages the difference-of-squares identity $(A - B)(A + B) = A^2 - B^2$. This algebraic move eliminates the square root and cancels out the leading $n^2$ terms, converting an unstable difference of infinities ($\infty - \infty$) into a stable ratio of infinities ($\frac{\infty}{\infty}$) governed by standard dominant-term rules.

---

### 1. Step-by-Step Computation Using the Conjugate

Multiply the expression by $1$ written in the form $\frac{\sqrt{n^2 + 5n} + n}{\sqrt{n^2 + 5n} + n}$:

$$
\begin{aligned}
\lim_{n \to \infty} \left(\sqrt{n^2 + 5n} - n\right) 
&= \lim_{n \to \infty} \frac{\left(\sqrt{n^2 + 5n} - n\right)\left(\sqrt{n^2 + 5n} + n\right)}{\sqrt{n^2 + 5n} + n} \\
&= \lim_{n \to \infty} \frac{\left(\sqrt{n^2 + 5n}\right)^2 - n^2}{\sqrt{n^2 + 5n} + n} \\
&= \lim_{n \to \infty} \frac{(n^2 + 5n) - n^2}{\sqrt{n^2 + 5n} + n} \\
&= \lim_{n \to \infty} \frac{5n}{\sqrt{n^2 + 5n} + n}
\end{aligned}
$$

Next, factor out $n$ from the radical in the denominator (noting that since $n > 0$ as $n \to \infty$, $\sqrt{n^2} = n$):

$$
\sqrt{n^2 + 5n} = \sqrt{n^2\left(1 + \frac{5}{n}\right)} = n\sqrt{1 + \frac{5}{n}}
$$

Substitute this back into the limit and divide the numerator and denominator by the dominant power $n$:

$$
\begin{aligned}
\lim_{n \to \infty} \frac{5n}{n\sqrt{1 + \frac{5}{n}} + n} 
&= \lim_{n \to \infty} \frac{5n}{n\left(\sqrt{1 + \frac{5}{n}} + 1\right)} \\
&= \lim_{n \to \infty} \frac{5}{\sqrt{1 + \frac{5}{n}} + 1}
\end{aligned}
$$

As $n \to \infty$, $\frac{5}{n} \to 0$, so:

$$
\frac{5}{\sqrt{1 + 0} + 1} = \frac{5}{1 + 1} = \frac{5}{2}
$$

---

### 2. Why This Transformation Removes the Difficulty

1. **Eliminates Subtraction of Infinities:** In the original form $\sqrt{n^2 + 5n} - n$, the two leading growth terms ($\sqrt{n^2} = n$ and $-n$) are hidden inside a subtraction. Conjugation expands $(A - B)(A + B) = A^2 - B^2$, allowing $n^2$ and $-n^2$ to cancel cleanly and leaving only the true residual growth term $5n$ in the numerator.
2. **Converts Subtraction into Addition in the Denominator:** Moving the conjugate $\sqrt{n^2 + 5n} + n$ into the denominator replaces subtraction with **addition** of positive quantities. Adding two positive terms growing like $n$ produces a well-behaved denominator growing like $2n$, completely removing any risk of division by zero or indeterminate cancellation.

---

## Verification

1. **Asymptotic Completion of the Square (Intuitive Check):**
   Rewrite the expression inside the square root by completing the square:
   $$
   n^2 + 5n = \left(n + \frac{5}{2}\right)^2 - \frac{25}{4}
   $$
   For very large $n$, the constant $-\frac{25}{4}$ is negligible compared to $\left(n + \frac{5}{2}\right)^2$, so:
   $$
   \sqrt{n^2 + 5n} \approx \sqrt{\left(n + \frac{5}{2}\right)^2} = n + \frac{5}{2}
   $$
   Subtracting $n$ immediately yields $\left(n + \frac{5}{2}\right) - n = \frac{5}{2} = 2.5$.

2. **Numerical Check for Large $n$:**
   Evaluate $a_n = \sqrt{n^2 + 5n} - n$ for $n = 100$ and $n = 10\,000$:
   - **For $n = 100$:**
     $$
     a_{100} = \sqrt{10\,500} - 100 \approx 102.4695 - 100 = 2.4695
     $$
   - **For $n = 10\,000$:**
     $$
     a_{10\,000} = \sqrt{100\,050\,000} - 10\,000 \approx 10\,002.4997 - 10\,000 = 2.4997
     $$
   The sequence converges rapidly toward $\frac{5}{2} = 2.5$, confirming the result.
