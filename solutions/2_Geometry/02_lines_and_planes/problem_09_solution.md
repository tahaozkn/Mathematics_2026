### Exercise 9. Distances

## Question

Compute:
1. the distance from $P = (2, 3)$ to the line $3x + 4y - 10 = 0$,
2. the distance from $Q = (2, -1, 3)$ to the plane $2x - 2y + z - 4 = 0$.

Compare the two formulas and explain their common connection with the normal direction.

## Solution

### One Unifying Geometric Idea: Orthogonal Projection onto the Normal Direction

In both $\mathbb{R}^2$ (for a line) and $\mathbb{R}^3$ (for a plane), a flat geometric object is defined by a single linear equation $\mathbf{n} \cdot \mathbf{x} + c = 0$, where $\mathbf{n}$ is its **normal vector**. 

Because the shortest path from an external point $P_0$ to a line or a plane always arrives perpendicularly—along the normal direction $\mathbf{n}$—the distance $d$ is governed by **one single geometric mechanism**:
- Pick any base point $A$ on the line or plane (so $\mathbf{n} \cdot \mathbf{x}_A + c = 0$, or equivalently $c = -\mathbf{n} \cdot \mathbf{x}_A$).
- Project the displacement vector $\overrightarrow{AP_0} = \mathbf{x}_0 - \mathbf{x}_A$ onto the **unit normal vector** $\hat{\mathbf{n}} = \frac{\mathbf{n}}{\|\mathbf{n}\|}$:

$$
d = \left| \overrightarrow{AP_0} \cdot \hat{\mathbf{n}} \right| = \frac{\left| \mathbf{n} \cdot (\mathbf{x}_0 - \mathbf{x}_A) \right|}{\|\mathbf{n}\|} = \frac{|\mathbf{n} \cdot \mathbf{x}_0 + c|}{\|\mathbf{n}\|}
$$

This single projection formula automatically generates both the 2D point-to-line formula and the 3D point-to-plane formula simply by changing the dimension of $\mathbf{n}$:

---

### 1. Distance from $P = (2, 3)$ to the Line $3x + 4y - 10 = 0$ ($\mathbb{R}^2$)

Applying the unified projection formula in two dimensions with $\mathbf{x}_0 = \begin{pmatrix} x_0 \\ y_0 \end{pmatrix}$ and normal vector $\mathbf{n} = \begin{pmatrix} a \\ b \end{pmatrix}$ gives:

$$
d_1 = \frac{|ax_0 + by_0 + c|}{\sqrt{a^2 + b^2}}
$$

- **Extract the normal vector and constant:** From $3x + 4y - 10 = 0$, we have $\mathbf{n} = \begin{pmatrix} 3 \\ 4 \end{pmatrix}$ and $c = -10$.
- **Compute the numerator (unnormalized normal component):**

$$
|3(2) + 4(3) - 10| = |6 + 12 - 10| = 8
$$

- **Normalize by $\|\mathbf{n}\|$ to measure true Euclidean length:**

$$
\|\mathbf{n}\| = \sqrt{3^2 + 4^2} = \sqrt{9 + 16} = 5
$$

- **Result:**

$$
d_1 = \frac{8}{5} = 1.6
$$

---

### 2. Distance from $Q = (2, -1, 3)$ to the Plane $2x - 2y + z - 4 = 0$ ($\mathbb{R}^3$)

Applying the exact same projection formula in three dimensions with $\mathbf{x}_0 = \begin{pmatrix} x_0 \\ y_0 \\ z_0 \end{pmatrix}$ and normal vector $\mathbf{n} = \begin{pmatrix} a \\ b \\ c \end{pmatrix}$ gives:

$$
d_2 = \frac{|ax_0 + by_0 + cz_0 + d_0|}{\sqrt{a^2 + b^2 + c^2}}
$$

- **Extract the normal vector and constant:** From $2x - 2y + z - 4 = 0$, we have $\mathbf{n} = \begin{pmatrix} 2 \\ -2 \\ 1 \end{pmatrix}$ and $d_0 = -4$.
- **Compute the numerator (unnormalized normal component):**

$$
|2(2) - 2(-1) + 1(3) - 4| = |4 + 2 + 3 - 4| = 5
$$

- **Normalize by $\|\mathbf{n}\|$ to measure true Euclidean length:**

$$
\|\mathbf{n}\| = \sqrt{2^2 + (-2)^2 + 1^2} = \sqrt{4 + 4 + 1} = 3
$$

- **Result:**

$$
d_2 = \frac{5}{3}
$$

---

### Comparison of the Two Formulas

| Feature | Point-to-Line ($\mathbb{R}^2$) | Point-to-Plane ($\mathbb{R}^3$) | Unified Vector Form |
| :--- | :--- | :--- | :--- |
| **Defining Equation** | $ax + by + c = 0$ | $ax + by + cz + d_0 = 0$ | $\mathbf{n} \cdot \mathbf{x} + c = 0$ |
| **Normal Vector** | $\mathbf{n} = (a, b)$ | $\mathbf{n} = (a, b, c)$ | $\mathbf{n}$ |
| **Distance Formula** | $\dfrac{|ax_0 + by_0 + c|}{\sqrt{a^2 + b^2}}$ | $\dfrac{|ax_0 + by_0 + cz_0 + d_0|}{\sqrt{a^2 + b^2 + c^2}}$ | $\dfrac{|\mathbf{n} \cdot \mathbf{x}_0 + c|}{\|\mathbf{n}\|}$ |

- **Why Both Formulas Share the Exact Same Structure:** Both objects are *hyperplanes* (codimension-1 flat subspaces)—a line cuts $\mathbb{R}^2$ in half, just as a plane cuts $\mathbb{R}^3$ in half. In both cases, all directions orthogonal to the object collapse onto a single 1-dimensional line spanned by $\mathbf{n}$. Evaluating the equation at the external point measures how far off the object the point sits in units of $\|\mathbf{n}\|$, and dividing by $\|\mathbf{n}\|$ converts that measurement into true perpendicular distance along the unit normal $\hat{\mathbf{n}}$.

## Verification

We can verify both results directly from the geometric definition of projection—picking a concrete point on each object and projecting the connecting vector onto $\mathbf{n}$ without using the coordinate distance formulas:

1. **Direct Vector Projection in $\mathbb{R}^2$:**
   - Choose a point on $3x + 4y - 10 = 0$, such as $A = (2, 1)$ (since $3(2) + 4(1) - 10 = 0$).
   - Displacement vector: $\overrightarrow{AP} = P - A = \begin{pmatrix} 2 - 2 \\ 3 - 1 \end{pmatrix} = \begin{pmatrix} 0 \\ 2 \end{pmatrix}$.
   - Scalar projection onto $\mathbf{n} = \begin{pmatrix} 3 \\ 4 \end{pmatrix}$:

$$
d_1 = \frac{|\overrightarrow{AP} \cdot \mathbf{n}|}{\|\mathbf{n}\|} = \frac{|(0)(3) + (2)(4)|}{5} = \frac{8}{5}
$$

2. **Direct Vector Projection in $\mathbb{R}^3$:**
   - Choose a point on $2x - 2y + z - 4 = 0$, such as $B = (2, 0, 0)$ (since $2(2) - 2(0) + 0 - 4 = 0$).
   - Displacement vector: $\overrightarrow{BQ} = Q - B = \begin{pmatrix} 2 - 2 \\ -1 - 0 \\ 3 - 0 \end{pmatrix} = \begin{pmatrix} 0 \\ -1 \\ 3 \end{pmatrix}$.
   - Scalar projection onto $\mathbf{n} = \begin{pmatrix} 2 \\ -2 \\ 1 \end{pmatrix}$:

$$
d_2 = \frac{|\overrightarrow{BQ} \cdot \mathbf{n}|}{\|\mathbf{n}\|} = \frac{|(0)(2) + (-1)(-2) + (3)(1)|}{3} = \frac{5}{3}
$$

Both direct projections match the organized coordinate formulas identically.
