### Exercise 7. Limit at a Point and Canceling a Factor

## Question

Compute

$$
\lim_{x \to 3} \frac{x^2 - 4x + 3}{x - 3}.
$$

Explain why the value of the function at $x = 3$ is not needed to compute the limit.

## Solution

### Core Intuition: Approaching a Point vs. Standing at the Point

Direct substitution of $x = 3$ into the rational expression yields $\frac{3^2 - 4(3) + 3}{3 - 3} = \frac{0}{0}$. This $\frac{0}{0}$ indeterminate form signals that both the numerator and denominator share a common root at $x = 3$, meaning $(x - 3)$ is a common factor creating a "removable hole" in the graph.

Because a limit as $x \to 3$ investigates how the function behaves for values of $x$ arbitrarily close to $3$—**strictly excluding $x = 3$ itself** ($x \neq 3$)—we are permitted to divide out the nonzero quantity $(x - 3)$, revealing the underlying continuous line that guides the function right up to the hole.

---

### 1. Step-by-Step Computation

1. **Factor the Numerator:**
   Look for two numbers that multiply to $+3$ and add to $-4$ (namely $-1$ and $-3$):
   $$
   x^2 - 4x + 3 = (x - 1)(x - 3)
   $$

2. **Cancel the Common Factor for $x \neq 3$:**
   Substitute the factored form into the limit:
   $$
   \lim_{x \to 3} \frac{x^2 - 4x + 3}{x - 3} = \lim_{x \to 3} \frac{(x - 1)(x - 3)}{x - 3}
   $$
   Since the limit process considers only points with $x \neq 3$, we have $x - 3 \neq 0$, allowing us to cancel the common factor cleanly:
   $$
   \lim_{x \to 3} (x - 1)
   $$

3. **Evaluate the Simplified Polynomial Limit:**
   Because $g(x) = x - 1$ is a continuous linear function everywhere on $\mathbb{R}$, we evaluate its limit by direct substitution:
   $$
   \lim_{x \to 3} (x - 1) = 3 - 1 = 2
   $$

---

### 2. Why the Function Value at $x = 3$ Is Not Needed

1. **Deleted Neighborhood Definition:**
   By definition, $\lim_{x \to c} f(x) = L$ depends exclusively on the values of $f(x)$ in a *punctured (deleted) neighborhood* $0 < |x - c| < \delta$. The condition $0 < |x - 3|$ explicitly forbids $x$ from equaling $3$. Whether $f(3)$ is undefined (as here, where division by zero occurs) or redefined to be any arbitrary number (e.g., $f(3) = 99$), the surrounding values for $x \neq 3$ remain completely unchanged.
2. **Agreement Almost Everywhere:**
   The original function $f(x) = \frac{x^2 - 4x + 3}{x - 3}$ and the simplified line $g(x) = x - 1$ produce identical outputs at every single real number except $x = 3$. Since limits depend only on nearby points ($x \neq 3$), two functions that agree everywhere around $c$ must share the exact same limit as $x \to c$.
3. **Geometric Meaning:**
   Geometrically, the graph of $f(x)$ is the straight line $y = x - 1$ with a single missing point (an open circle) at $(3, 2)$. As a point moves along the line toward $x = 3$ from either the left or the right, its $y$-coordinate approaches $2$, regardless of the missing dot at $(3, 2)$.

---

## Verification

1. **Left- and Right-Hand Numerical Approaches:**
   Evaluate $f(x) = \frac{x^2 - 4x + 3}{x - 3}$ at points just below and just above $x = 3$:
   - **From the left ($x = 2.99$):**
     $$
     f(2.99) = \frac{(2.99)^2 - 4(2.99) + 3}{2.99 - 3} = \frac{8.9401 - 11.96 + 3}{-0.01} = \frac{-0.0199}{-0.01} = 1.99
     $$
   - **From the right ($x = 3.01$):**
     $$
     f(3.01) = \frac{(3.01)^2 - 4(3.01) + 3}{3.01 - 3} = \frac{9.0601 - 12.04 + 3}{0.01} = \frac{0.0201}{0.01} = 2.01
     $$
   Both sides converge directly toward $2$.

2. **Algebraic Re-expansion Check:**
   Multiplying the simplified quotient $(x - 1)$ back by the canceled divisor $(x - 3)$ yields:
   $$
   (x - 1)(x - 3) = x^2 - 3x - x + 3 = x^2 - 4x + 3
   $$
   This confirms that the factorization is exact and that $f(x) = x - 1$ for all $x \neq 3$.
