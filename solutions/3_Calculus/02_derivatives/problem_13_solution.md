### Problem 13. A Multi-Layer Composition

#### Question

For

$$
f(x) = e^{\sin(x^2)}
$$

compute the derivative. First write the layers

$$
x \longrightarrow x^2 \longrightarrow \sin(x^2) \longrightarrow e^{\sin(x^2)}
$$

and explain why differentiation moves through them in the reverse order.

#### Solution

**1. Layers of the composition**

$$
x \longrightarrow x^2 \longrightarrow \sin(x^2) \longrightarrow e^{\sin(x^2)}
$$

Define the intermediate variables along the chain:

- $u = x^2$
- $v = \sin u = \sin(x^2)$
- $f = e^v = e^{\sin(x^2)}$

**2. Why differentiation proceeds in the reverse order**

Evaluation moves **forward** from $x$ to the final output: first compute $u = x^2$, then apply $\sin$ to get $v = \sin u$, and finally apply the exponential to get $f = e^v$.

Differentiation moves **backward** (outside-in) because the chain rule is a product of local rates of change:

$$
\frac{df}{dx} = \frac{df}{dv} \cdot \frac{dv}{du} \cdot \frac{du}{dx}
$$

To differentiate $f$ with respect to $x$, the outermost operation must be differentiated first while treating its inner argument as a single variable, then multiplied by the derivative of that inner argument, continuing step by step back to $x$.

**3. Computing the derivative**

Compute each derivative along the reverse chain:

$$
\begin{aligned}
\frac{df}{dv} &= e^v = e^{\sin(x^2)} \\
\frac{dv}{du} &= \cos u = \cos(x^2) \\
\frac{du}{dx} &= 2x
\end{aligned}
$$

Multiply these factors together:

$$
\begin{aligned}
f'(x) &= \frac{df}{dv} \cdot \frac{dv}{du} \cdot \frac{du}{dx} \\
&= e^{\sin(x^2)} \cdot \cos(x^2) \cdot 2x \\
&= 2x \cos(x^2) e^{\sin(x^2)}
\end{aligned}
$$

#### Verification

**1. Pointwise check at $x = 0$:**

- From the derived formula:

$$
f'(0) = 2(0) \cos(0^2) e^{\sin(0^2)} = 0 \cdot 1 \cdot e^0 = 0
$$

- From the limit definition at $x = 0$, with $f(0) = e^{\sin 0} = 1$ and $f(h) = e^{\sin(h^2)}$:

$$
\begin{aligned}
\lim_{h \to 0} \frac{f(h) - f(0)}{h} &= \lim_{h \to 0} \frac{e^{\sin(h^2)} - 1}{h} \\
&= \lim_{h \to 0} \left( \frac{e^{\sin(h^2)} - 1}{\sin(h^2)} \cdot \frac{\sin(h^2)}{h^2} \cdot h \right) \\
&= 1 \cdot 1 \cdot 0 \\
&= 0
\end{aligned}
$$

**2. Two-step chain rule check with $w(x) = \sin(x^2)$:**

Let $g(w) = e^w$ and $w(x) = \sin(x^2)$. Using the chain rule once on $w(x)$ gives

$$
w'(x) = \cos(x^2) \cdot 2x = 2x\cos(x^2)
$$

Using the chain rule on $f(x) = e^{w(x)}$ then gives

$$
f'(x) = e^{w(x)} \cdot w'(x) = e^{\sin(x^2)} \cdot 2x\cos(x^2) = 2x\cos(x^2)e^{\sin(x^2)}
$$

Both checks match the three-layer calculation.
