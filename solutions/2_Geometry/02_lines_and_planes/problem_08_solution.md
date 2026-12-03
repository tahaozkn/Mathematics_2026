### Exercise 8. Intersection Point of a Line and a Plane

## Question

Find the intersection point of

$$
(x, y, z) = (1, 0, 2) + t(1, 2, -1)
$$

with the plane $x + y + z = 4$. Check the result by substituting it into both descriptions.

## Solution

1. **Confirm That a Unique Intersection Point Exists:**
   Extract the line's direction vector $\mathbf{v}$ and the plane's normal vector $\mathbf{n}$:

$$
\mathbf{v} = \begin{pmatrix}
1 \\
2 \\
-1 \\
\end{pmatrix}, \quad
\mathbf{n} = \begin{pmatrix}
1 \\
1 \\
1 \\
\end{pmatrix}
$$

   Compute their dot product:

$$
\mathbf{n} \cdot \mathbf{v} = (1)(1) + (1)(2) + (1)(-1) = 1 + 2 - 1 = 2 \neq 0
$$

   Since $\mathbf{n} \cdot \mathbf{v} \neq 0$, the line is not parallel to the plane and must pierce it at a single unique point.

2. **Express the Line in Scalar Parametric Form:**
   Write the general coordinates $(x, y, z)$ of any point on the line in terms of the parameter $t \in \mathbb{R}$:

$$
\begin{cases}
x = 1 + t \\
y = 2t \\
z = 2 - t
\end{cases}
$$

3. **Substitute the Parametric Coordinates into the Plane Equation to Solve for $t$:**
   Substitute $x(t)$, $y(t)$, and $z(t)$ into $x + y + z = 4$:

$$
\begin{aligned}
(1 + t) + (2t) + (2 - t) &= 4 \\
(1 + 2) + (t + 2t - t) &= 4 \\
3 + 2t &= 4 \\
2t &= 1 \\
t &= \frac{1}{2}
\end{aligned}
$$

4. **Compute the Intersection Point $P$:**
   Substitute $t = \frac{1}{2}$ back into the parametric equations of the line:

$$
\begin{aligned}
x &= 1 + \frac{1}{2} = \frac{3}{2} \\
y &= 2\left(\frac{1}{2}\right) = 1 \\
z &= 2 - \frac{1}{2} = \frac{3}{2}
\end{aligned}
$$

   Thus, the intersection point is:

$$
P = \left(\frac{3}{2}, \, 1, \, \frac{3}{2}\right)
$$

## Verification

Check that $P = \left(\frac{3}{2}, 1, \frac{3}{2}\right)$ lies on both the plane and the line by substituting its coordinates into both descriptions:

1. **Substitute $P$ into the Plane Equation ($x + y + z = 4$):**

$$
\begin{aligned}
\frac{3}{2} + 1 + \frac{3}{2} &= \frac{3}{2} + \frac{2}{2} + \frac{3}{2} \\
&= \frac{8}{2} \\
&= 4
\end{aligned}
$$

   Since $4 = 4$, the point $P$ lies on the plane.

2. **Substitute $P$ into the Line Description ($(x, y, z) = (1, 0, 2) + t(1, 2, -1)$):**
   Verify that a single consistent parameter $t$ produces all three coordinates of $P$:
   - **$x$-coordinate:** $1 + t = \frac{3}{2} \implies t = \frac{1}{2}$
   - **$y$-coordinate:** $0 + 2t = 1 \implies t = \frac{1}{2}$
   - **$z$-coordinate:** $2 - t = \frac{3}{2} \implies t = \frac{1}{2}$

   All three coordinates yield the exact same parameter $t = \frac{1}{2}$, confirming that $P = \left(\frac{3}{2}, 1, \frac{3}{2}\right)$ lies on the line as well and is indeed the intersection point.
