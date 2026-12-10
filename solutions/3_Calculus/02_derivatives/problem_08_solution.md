### Problem 8. Two Exponential Functions

#### Question

For

$$
f(x) = e^{2x - 3} + 5^x
$$

compute the derivative. Explain why the factor $2$ appears in the first term and why $\ln 5$ appears in the second.

#### Solution

**1. Computing the derivative $f'(x)$**

Differentiate each term separately using linearity:

$$
f'(x) = \frac{d}{dx}\left(e^{2x - 3}\right) + \frac{d}{dx}\left(5^x\right)
$$

- For the first term, apply the chain rule with outer function $g(u) = e^u$ and inner function $u(x) = 2x - 3$:

$$
\frac{d}{dx}\left(e^{2x - 3}\right) = e^{2x - 3} \cdot \frac{d}{dx}(2x - 3) = 2e^{2x - 3}
$$

- For the second term, apply the general exponential differentiation rule $\frac{d}{dx}(a^x) = a^x \ln a$ with $a = 5$:

$$
\frac{d}{dx}\left(5^x\right) = 5^x \ln 5
$$

Combining both results gives

$$
f'(x) = 2e^{2x - 3} + 5^x \ln 5
$$

**2. Origin of the factor $2$ in the first term**

The first term $e^{2x - 3}$ is a **composition** of the natural exponential function $e^u$ with the linear inner function $u = 2x - 3$. Because $\frac{d}{du}(e^u) = e^u$, differentiating with respect to $x$ requires multiplying by the rate of change of the exponent $\frac{du}{dx} = 2$ via the chain rule. Thus, the factor $2$ comes from differentiating the inner linear expression $2x - 3$.

**3. Origin of the factor $\ln 5$ in the second term**

The second term $5^x$ has a **non-natural base** ($5 \neq e$). Rewriting $5^x$ in base $e$ using the identity $5 = e^{\ln 5}$ transforms the function into a composition with base $e$:

$$
5^x = \left(e^{\ln 5}\right)^x = e^{x \ln 5}
$$

Applying the chain rule with inner function $v(x) = x \ln 5$ yields

$$
\frac{d}{dx}\left(e^{x \ln 5}\right) = e^{x \ln 5} \cdot \frac{d}{dx}(x \ln 5) = e^{x \ln 5} \ln 5 = 5^x \ln 5
$$

Thus, $\ln 5$ is the scaling factor required to convert growth in base $5$ into natural exponential growth in base $e$.

#### Verification

**1. Pointwise check at $x = 0$ using the limit definition:**

First evaluate $f(0) = e^{-3} + 5^0 = e^{-3} + 1$. Using the difference quotient limit at $x = 0$:

$$
\begin{aligned}
\lim_{h \to 0} \frac{f(h) - f(0)}{h} &= \lim_{h \to 0} \frac{\left(e^{2h - 3} + 5^h\right) - \left(e^{-3} + 1\right)}{h} \\
&= e^{-3} \lim_{h \to 0} \frac{e^{2h} - 1}{h} + \lim_{h \to 0} \frac{5^h - 1}{h} \\
&= e^{-3} \left(2 \lim_{h \to 0} \frac{e^{2h} - 1}{2h}\right) + \ln 5 \\
&= 2e^{-3} + \ln 5
\end{aligned}
$$

Evaluating the derived formula at $x = 0$ gives

$$
f'(0) = 2e^{2(0) - 3} + 5^0 \ln 5 = 2e^{-3} + \ln 5
$$

**2. Verification via logarithmic differentiation on each term:**

- Let $y_1 = e^{2x - 3}$. Taking natural logarithms gives $\ln y_1 = 2x - 3$. Differentiating both sides with respect to $x$ yields $\frac{y_1'}{y_1} = 2$, so $y_1' = 2e^{2x - 3}$.
- Let $y_2 = 5^x$. Taking natural logarithms gives $\ln y_2 = x \ln 5$. Differentiating both sides with respect to $x$ yields $\frac{y_2'}{y_2} = \ln 5$, so $y_2' = 5^x \ln 5$.

Adding $y_1' + y_2'$ confirms $f'(x) = 2e^{2x - 3} + 5^x \ln 5$.
