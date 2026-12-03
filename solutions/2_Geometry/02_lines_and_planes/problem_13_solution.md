### Exercise 13. Closest Point on a Plane

## Question

Find the point on the plane $x + 2y + 2z = 4$ closest to $P = (3, 0, 0)$. Give the distance and check that the segment joining the two points is perpendicular to the plane.

## Solution

### Core Geometric Idea: Connecting Normal Direction, Projection, and Distance

Finding the closest point $Q$ on a plane $\Pi$ to an external point $P$ brings three foundational ideas together into a single direct construction:
1. **Normal Direction (Shortest Path):** Any detour along the plane increases distance by the Pythagorean theorem. Therefore, the shortest path from $P$ to $\Pi$ travels strictly perpendicular to the plane—along the line $L$ passing through $P$ in the direction of the plane's normal vector $\mathbf{n}$.
2. **Orthogonal Projection (Closest Point $Q$):** The closest point $Q$ on the plane is precisely the orthogonal projection of $P$ onto $\Pi$, found where the normal line $L$ intersects the plane at parameter $t = t^*$.
3. **Distance as Step Length ($d = |t^*|\|\mathbf{n}\|$):** Because the displacement from $P$ to $Q$ is $\overrightarrow{PQ} = t^*\mathbf{n}$, the minimum distance from $P$ to the plane is simply the Euclidean length of this normal step:

$$
d = \|\overrightarrow{PQ}\| = |t^*|\,\|\mathbf{n}\|
$$

---

### 1. Construct the Line Through $P$ Along the Normal Direction

From the plane equation $1x + 2y + 2z = 4$, read off the normal vector:

$$
\mathbf{n} = \begin{pmatrix}
1 \\
2 \\
2 \\
\end{pmatrix}
$$

Construct the parametric line $L$ passing through $P = (3, 0, 0)$ with direction vector $\mathbf{n}$:

$$
L : (x, y, z) = (3, 0, 0) + t(1, 2, 2) \implies \begin{cases}
x = 3 + t \\
y = 2t \\
z = 2t
\end{cases}, \quad t \in \mathbb{R}
$$

---

### 2. Intersect $L$ with the Plane to Find the Closest Point $Q$

Substitute the parametric coordinates of $L$ into the plane equation $x + 2y + 2z = 4$ to find the intersection parameter $t^*$:

$$
\begin{aligned}
(3 + t) + 2(2t) + 2(2t) &= 4 \\
3 + t + 4t + 4t &= 4 \\
3 + 9t &= 4 \\
9t &= 1 \\
t^* &= \frac{1}{9}
\end{aligned}
$$

Substitute $t^* = \frac{1}{9}$ back into the parametric equations of $L$ to obtain the **closest point** $Q$:

$$
\begin{aligned}
Q &= (3, 0, 0) + \frac{1}{9}(1, 2, 2) \\
&= \left(3 + \frac{1}{9}, \, 0 + \frac{2}{9}, \, 0 + \frac{2}{9}\right) \\
&= \left(\frac{28}{9}, \, \frac{2}{9}, \, \frac{2}{9}\right)
\end{aligned}
$$

---

### 3. Compute the Minimum Distance $d$

Using the normal displacement $\overrightarrow{PQ} = t^*\mathbf{n} = \frac{1}{9}\mathbf{n}$:

1. **Compute the norm of $\mathbf{n}$:**

$$
\|\mathbf{n}\| = \sqrt{1^2 + 2^2 + 2^2} = \sqrt{1 + 4 + 4} = \sqrt{9} = 3
$$

2. **Calculate the distance $d$:**

$$
d = |t^*|\,\|\mathbf{n}\| = \left|\frac{1}{9}\right| \cdot 3 = \frac{3}{9} = \frac{1}{3}
$$

---

## Verification

1. **Check That $Q = \left(\frac{28}{9}, \frac{2}{9}, \frac{2}{9}\right)$ Lies on the Plane ($x + 2y + 2z = 4$):**

$$
\begin{aligned}
\frac{28}{9} + 2\left(\frac{2}{9}\right) + 2\left(\frac{2}{9}\right) &= \frac{28}{9} + \frac{4}{9} + \frac{4}{9} \\
&= \frac{36}{9} \\
&= 4
\end{aligned}
$$

   Since $4 = 4$, the point $Q$ lies on the plane.

2. **Check That the Segment $\overline{PQ}$ Is Perpendicular to the Plane:**
   Compute the displacement vector $\overrightarrow{PQ}$ joining $P = (3, 0, 0)$ and $Q = \left(\frac{28}{9}, \frac{2}{9}, \frac{2}{9}\right)$:

$$
\overrightarrow{PQ} = Q - P = \begin{pmatrix}
\frac{28}{9} - 3 \\
\frac{2}{9} - 0 \\
\frac{2}{9} - 0 \\
\end{pmatrix}
= \begin{pmatrix}
\frac{1}{9} \\
\frac{2}{9} \\
\frac{2}{9} \\
\end{pmatrix}
= \frac{1}{9} \begin{pmatrix}
1 \\
2 \\
2 \\
\end{pmatrix}
= \frac{1}{9}\mathbf{n}
$$

   Because $\overrightarrow{PQ}$ is a non-zero scalar multiple of the normal vector $\mathbf{n}$, the segment $\overline{PQ}$ is strictly perpendicular to the plane.

3. **Verify the Distance Independently via the Point-to-Plane Distance Formula:**

$$
d = \frac{|1(3) + 2(0) + 2(0) - 4|}{\sqrt{1^2 + 2^2 + 2^2}} = \frac{|3 - 4|}{3} = \frac{|-1|}{3} = \frac{1}{3}
$$

   The direct formula matches the projection step distance $d = \frac{1}{3}$ identically.
