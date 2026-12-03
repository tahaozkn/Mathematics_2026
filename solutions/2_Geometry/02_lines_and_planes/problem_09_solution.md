### Exercise 9. Distances

## Question

Compute:
1. the distance from $P = (2, 3)$ to the line $3x + 4y - 10 = 0$,
2. the distance from $Q = (2, -1, 3)$ to the plane $2x - 2y + z - 4 = 0$.

Compare the two formulas and explain their common connection with the normal direction.

## Solution

1. **Distance from $P = (2, 3)$ to the Line $3x + 4y - 10 = 0$ in $\mathbb{R}^2$:**
   The perpendicular distance $d$ from a point $P = (x_0, y_0)$ to a line $ax + by + c = 0$ with normal vector $\mathbf{n} = \begin{pmatrix} a \\ b \end{pmatrix}$ is given by:

$$
d = \frac{|ax_0 + by_0 + c|}{\sqrt{a^2 + b^2}}
$$

   - **Identify the components:** Here $a = 3$, $b = 4$, $c = -10$, and $(x_0, y_0) = (2, 3)$.
   - **Compute the numerator (signed algebraic residual):**

$$
|3(2) + 4(3) - 10| = |6 + 12 - 10| = |8| = 8
$$

   - **Compute the denominator (norm of the normal vector $\mathbf{n}$):**

$$
\|\mathbf{n}\| = \sqrt{3^2 + 4^2} = \sqrt{9 + 16} = \sqrt{25} = 5
$$

   - **Calculate the distance:**

$$
d_1 = \frac{8}{5} = 1.6
$$

2. **Distance from $Q = (2, -1, 3)$ to the Plane $2x - 2y + z - 4 = 0$ in $\mathbb{R}^3$:**
   The perpendicular distance $d$ from a point $Q = (x_0, y_0, z_0)$ to a plane $ax + by + cz + d_0 = 0$ with normal vector $\mathbf{n} = \begin{pmatrix} a \\ b \\ c \end{pmatrix}$ is given by:

$$
d = \frac{|ax_0 + by_0 + cz_0 + d_0|}{\sqrt{a^2 + b^2 + c^2}}
$$

   - **Identify the components:** Here $a = 2$, $b = -2$, $c = 1$, $d_0 = -4$, and $(x_0, y_0, z_0) = (2, -1, 3)$.
   - **Compute the numerator (signed algebraic residual):**

$$
|2(2) - 2(-1) + 1(3) - 4| = |4 + 2 + 3 - 4| = |5| = 5
$$

   - **Compute the denominator (norm of the normal vector $\mathbf{n}$):**

$$
\|\mathbf{n}\| = \sqrt{2^2 + (-2)^2 + 1^2} = \sqrt{4 + 4 + 1} = \sqrt{9} = 3
$$

   - **Calculate the distance:**

$$
d_2 = \frac{5}{3}
$$

3. **Comparison of the Two Formulas and Their Common Connection with the Normal Direction:**
   - **Structural Comparison:** Both formulas have the exact same algebraic structure:

$$
d = \frac{|\mathbf{n} \cdot \mathbf{x}_0 + c|}{\|\mathbf{n}\|}
$$

     The only difference is the dimension of the ambient space: in $\mathbb{R}^2$ (for a line), $\mathbf{n} = \begin{pmatrix} a \\ b \end{pmatrix}$ has two components, whereas in $\mathbb{R}^3$ (for a plane), $\mathbf{n} = \begin{pmatrix} a \\ b \\ c \end{pmatrix}$ has three components.
   - **Common Geometric Connection (Orthogonal Projection onto the Normal):**
     - The shortest path from an external point $P_0$ to any flat object (a line in 2D or a plane in 3D) always meets that object at a $90^\circ$ angle—that is, **along the normal direction $\mathbf{n}$**.
     - Let $A$ be *any* point lying on the line or plane, so that $\mathbf{n} \cdot \mathbf{x}_A + c = 0$ (meaning $c = -\mathbf{n} \cdot \mathbf{x}_A$).
     - The shortest distance $d$ is simply the length of the **orthogonal projection** of the displacement vector $\overrightarrow{AP_0} = \mathbf{x}_0 - \mathbf{x}_A$ onto the unit normal vector $\hat{\mathbf{n}} = \frac{\mathbf{n}}{\|\mathbf{n}\|}$:

$$
d = \left| \overrightarrow{AP_0} \cdot \hat{\mathbf{n}} \right| = \frac{|\mathbf{n} \cdot (\mathbf{x}_0 - \mathbf{x}_A)|}{\|\mathbf{n}\|} = \frac{|\mathbf{n} \cdot \mathbf{x}_0 - \mathbf{n} \cdot \mathbf{x}_A|}{\|\mathbf{n}\|} = \frac{|\mathbf{n} \cdot \mathbf{x}_0 + c|}{\|\mathbf{n}\|}
$$

     - Dividing by $\|\mathbf{n}\|$ normalizes the scale of the equation (since multiplying an equation by $10$ scales the numerator by $10$ without moving the line or plane), ensuring we measure true Euclidean length along the unit normal direction.

## Verification

We can verify both distances geometrically by explicitly constructing the perpendicular foot $F$ on the line/plane (moving from the external point along the normal direction $\mathbf{n}$) and computing the Euclidean distance $\|\overrightarrow{FP}\|$ and $\|\overrightarrow{FQ}\|$:

1. **Verify $d_1 = \frac{8}{5}$ via Orthogonal Projection onto the Line $3x + 4y - 10 = 0$:**
   - Pick a known point on the line, such as $A = (2, 1)$ (since $3(2) + 4(1) - 10 = 0$).
   - Form the displacement vector $\overrightarrow{AP}$:

$$
\overrightarrow{AP} = P - A = \begin{pmatrix}
2 - 2 \\
3 - 1 \\
\end{pmatrix}
= \begin{pmatrix}
0 \\
2 \\
\end{pmatrix}
$$

   - Compute the length of the projection of $\overrightarrow{AP}$ onto $\mathbf{n} = \begin{pmatrix} 3 \\ 4 \end{pmatrix}$:

$$
d_1 = \frac{|\overrightarrow{AP} \cdot \mathbf{n}|}{\|\mathbf{n}\|} = \frac{|(0)(3) + (2)(4)|}{\sqrt{3^2 + 4^2}} = \frac{8}{5}
$$

2. **Verify $d_2 = \frac{5}{3}$ via Orthogonal Projection onto the Plane $2x - 2y + z - 4 = 0$:**
   - Pick a known point on the plane, such as $B = (2, 0, 0)$ (since $2(2) - 2(0) + 0 - 4 = 0$).
   - Form the displacement vector $\overrightarrow{BQ}$:

$$
\overrightarrow{BQ} = Q - B = \begin{pmatrix}
2 - 2 \\
-1 - 0 \\
3 - 0 \\
\end{pmatrix}
= \begin{pmatrix}
0 \\
-1 \\
3 \\
\end{pmatrix}
$$

   - Compute the length of the projection of $\overrightarrow{BQ}$ onto $\mathbf{n} = \begin{pmatrix} 2 \\ -2 \\ 1 \end{pmatrix}$:

$$
d_2 = \frac{|\overrightarrow{BQ} \cdot \mathbf{n}|}{\|\mathbf{n}\|} = \frac{|(0)(2) + (-1)(-2) + (3)(1)|}{\sqrt{2^2 + (-2)^2 + 1^2}} = \frac{|0 + 2 + 3|}{3} = \frac{5}{3}
$$

Both direct vector projections match the formula results identically.
