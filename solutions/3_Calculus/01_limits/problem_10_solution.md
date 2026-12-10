### Exercise 10. Continuity of a Piecewise Function

#### Question

Find $a$ so that

$$
f(x) =
\begin{cases}
ax + 1, & x < 2, \\
x^2 - 1, & x \ge 2
\end{cases}
$$

is continuous at $x = 2$. Explicitly compare the left-hand limit, right-hand limit, and function value.

#### Solution

**1. Conditions for continuity at $x = 2$**

A function $f$ is continuous at $x = 2$ if and only if:

1. $f(2)$ is defined,
2. $\lim_{x \to 2} f(x)$ exists (meaning the left-hand and right-hand limits exist and are equal),
3. $\lim_{x \to 2} f(x) = f(2)$.

**2. Function value at $x = 2$**

Since $x = 2$ satisfies $x \ge 2$, use the second branch $f(x) = x^2 - 1$:

$$
f(2) = 2^2 - 1 = 3
$$

**3. Left-hand limit ($x \to 2^-$)**

For $x < 2$, $f(x) = ax + 1$:

$$
\lim_{x \to 2^-} f(x) = \lim_{x \to 2^-} (ax + 1) = 2a + 1
$$

**4. Right-hand limit ($x \to 2^+$)**

For $x > 2$, $f(x) = x^2 - 1$:

$$
\lim_{x \to 2^+} f(x) = \lim_{x \to 2^+} (x^2 - 1) = 2^2 - 1 = 3
$$

**5. Matching the three quantities to solve for $a$**

For continuity at $x = 2$, the left-hand limit, right-hand limit, and function value must all be equal:

$$
\lim_{x \to 2^-} f(x) = \lim_{x \to 2^+} f(x) = f(2)
$$

Substituting the expressions found above gives:

$$
2a + 1 = 3
$$

Solving for $a$:

$$
\begin{aligned}
2a &= 2 \\
a &= 1
\end{aligned}
$$

#### Verification

Substitute $a = 1$ back into the piecewise definition:

$$
f(x) =
\begin{cases}
x + 1, & x < 2, \\
x^2 - 1, & x \ge 2
\end{cases}
$$

Compare the three required quantities at $x = 2$:

- **Left-hand limit:** $\lim_{x \to 2^-} (x + 1) = 2 + 1 = 3$
- **Right-hand limit:** $\lim_{x \to 2^+} (x^2 - 1) = 2^2 - 1 = 3$
- **Function value:** $f(2) = 2^2 - 1 = 3$

Since

$$
\lim_{x \to 2^-} f(x) = \lim_{x \to 2^+} f(x) = f(2) = 3
$$

all three quantities agree, confirming that $f(x)$ is continuous at $x = 2$ when $a = 1$.
