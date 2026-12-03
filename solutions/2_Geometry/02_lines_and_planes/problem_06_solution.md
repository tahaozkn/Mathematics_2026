### Exercise 6. Angle Between Planes

## Question

Given

$$
\Pi_1 : x + y + z = 1, \quad \Pi_2 : x - y = 2.
$$

First use the normal vectors to decide whether the planes are parallel. If not, compute the angle between them and explain why the normal vectors alone are enough for this calculation.

## Solution

1. **Extract the Normal Vectors and Check for Parallelism:**
   From the coefficients of $x$, $y$, and $z$ in each plane equation $ax + by + cz = d$, read off the normal vectors:

$$
\mathbf{n}_1 = \begin{pmatrix}
1 \\
1 \\
1 \\
\end{pmatrix}, \quad
\mathbf{n}_2 = \begin{pmatrix}
1 \\
-1 \\
0 \\
\end{pmatrix}
$$

   Two planes are parallel if and only if their normal vectors are scalar multiples of each other ($\mathbf{n}_1 = k\mathbf{n}_2$ for some $k \in \mathbb{R}$). Checking the third component:

$$
1 = k(0) \implies 1 = 0 \quad (\text{impossible})
$$

   Since $\mathbf{n}_1$ and $\mathbf{n}_2$ are not proportional, **the planes $\Pi_1$ and $\Pi_2$ are not parallel** (they intersect along a line).

2. **Compute the Angle $\theta$ Between the Planes:**
   The acute (or right) dihedral angle $\theta \in [0, \frac{\pi}{2}]$ between two intersecting planes equals the angle between their normal vectors, given by:

$$
\cos \theta = \frac{|\mathbf{n}_1 \cdot \mathbf{n}_2|}{\|\mathbf{n}_1\| \|\mathbf{n}_2\|}
$$

   - **Compute the dot product $\mathbf{n}_1 \cdot \mathbf{n}_2$:**

$$
\mathbf{n}_1 \cdot \mathbf{n}_2 = 1(1) + 1(-1) + 1(0) = 1 - 1 + 0 = 0
$$

   - **Compute the magnitudes $\|\mathbf{n}_1\|$ and $\|\mathbf{n}_2\|$:**

$$
\|\mathbf{n}_1\| = \sqrt{1^2 + 1^2 + 1^2} = \sqrt{3}, \quad
\|\mathbf{n}_2\| = \sqrt{1^2 + (-1)^2 + 0^2} = \sqrt{2}
$$

   - **Substitute into the cosine formula:**

$$
\cos \theta = \frac{|0|}{\sqrt{3}\sqrt{2}} = 0
$$

   Taking the inverse cosine on $[0, \frac{\pi}{2}]$:

$$
\theta = \arccos(0) = \frac{\pi}{2} \quad (\text{or } 90^\circ)
$$

   Thus, the planes $\Pi_1$ and $\Pi_2$ are **perpendicular (orthogonal)** and intersect at a $90^\circ$ angle.

3. **Explain Why Normal Vectors Alone Are Enough:**
   - **Translation Invariance of Angles:** The constant terms ($1$ and $2$) in the plane equations only shift the planes parallel to themselves without changing their tilt or orientation in $\mathbb{R}^3$. Shifting two planes parallel to themselves leaves the angle between them completely unchanged.
   - **Geometric Rigidity (90° Rotation):** Each normal vector $\mathbf{n}_i$ is locked rigidly at a $90^\circ$ angle to its plane $\Pi_i$. In the two-dimensional cross-sectional plane perpendicular to the line of intersection, rotating both planes by $90^\circ$ turns them directly into their normal vectors. Since a rigid rotation preserves angles, the angle between the planes is identical to the angle between their normal vectors (up to replacing an obtuse angle $\alpha$ with its acute supplement $\pi - \alpha$ via the absolute value $|\mathbf{n}_1 \cdot \mathbf{n}_2|$).

## Verification

We can verify that the planes intersect at a $90^\circ$ angle directly inside the planes by picking a vector along their line of intersection and two vectors lying inside $\Pi_1$ and $\Pi_2$ perpendicular to that intersection line:

1. **Find the Direction Vector $\mathbf{v}$ of the Line of Intersection:**
   The intersection line lies in both planes, so its direction vector $\mathbf{v}$ is orthogonal to both $\mathbf{n}_1$ and $\mathbf{n}_2$:

$$
\mathbf{v} = \mathbf{n}_1 \times \mathbf{n}_2 = \begin{pmatrix}
1 \\
1 \\
1 \\
\end{pmatrix}
\times
\begin{pmatrix}
1 \\
-1 \\
0 \\
\end{pmatrix}
= \begin{pmatrix}
(1)(0) - (1)(-1) \\
(1)(1) - (1)(0) \\
(1)(-1) - (1)(1) \\
\end{pmatrix}
= \begin{pmatrix}
1 \\
1 \\
-2 \\
\end{pmatrix}
$$

2. **Construct In-Plane Vectors $\mathbf{u}_1 \subset \Pi_1$ and $\mathbf{u}_2 \subset \Pi_2$ Perpendicular to $\mathbf{v}$:**
   - A vector in $\Pi_1$ perpendicular to $\mathbf{v}$ is $\mathbf{u}_1 = \mathbf{n}_1 \times \mathbf{v}$:

$$
\mathbf{u}_1 = \begin{pmatrix}
1 \\
1 \\
1 \\
\end{pmatrix}
\times
\begin{pmatrix}
1 \\
1 \\
-2 \\
\end{pmatrix}
= \begin{pmatrix}
-2 - 1 \\
1 - (-2) \\
1 - 1 \\
\end{pmatrix}
= \begin{pmatrix}
-3 \\
3 \\
0 \\
\end{pmatrix}
$$

   - A vector in $\Pi_2$ perpendicular to $\mathbf{v}$ is $\mathbf{u}_2 = \mathbf{n}_2 \times \mathbf{v}$:

$$
\mathbf{u}_2 = \begin{pmatrix}
1 \\
-1 \\
0 \\
\end{pmatrix}
\times
\begin{pmatrix}
1 \\
1 \\
-2 \\
\end{pmatrix}
= \begin{pmatrix}
2 - 0 \\
0 - (-2) \\
1 - (-1) \\
\end{pmatrix}
= \begin{pmatrix}
2 \\
2 \\
2 \\
\end{pmatrix}
$$

3. **Compute the Angle Directly Between $\mathbf{u}_1$ and $\mathbf{u}_2$:**

$$
\mathbf{u}_1 \cdot \mathbf{u}_2 = (-3)(2) + (3)(2) + (0)(2) = -6 + 6 + 0 = 0
$$

Since $\mathbf{u}_1 \cdot \mathbf{u}_2 = 0$, the cross-sectional directions of the two planes meet at a $90^\circ$ ($\frac{\pi}{2}$) angle, confirming the normal-vector calculation.
