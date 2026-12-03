### Exercise 11. Plane Containing a Line and a Point

## Question

Find the equation of the plane containing

$$
(x, y, z) = (1, 0, 2) + t(1, 1, -1)
$$

and the point $P = (0, 2, 1)$. Check that both the entire line and the point lie in the plane you obtain.

## Solution

### Core Geometric Idea: Constructing Two Linearly Independent In-Plane Directions

To determine the unique orientation of a plane in $\mathbb{R}^3$, we need a normal vector $\mathbf{n}$ perpendicular to the plane. Because the cross product of two non-parallel vectors lying in the plane produces such a normal vector, the key task is to independently construct **two linearly independent direction vectors** inside the plane:
1. **First Direction ($\mathbf{v}_1$):** Taken directly from the direction vector of the line lying in the plane.
2. **Second Direction ($\mathbf{v}_2$):** Constructed by connecting the base point $P_0$ of the line to the external point $P$ (provided $P$ does not already lie on the line).

---

### 1. Extract the First Direction Vector and Base Point from the Line

From the parametric equation of the line $L : (x, y, z) = (1, 0, 2) + t(1, 1, -1)$:
- **Base point on the line ($t = 0$):** $P_0 = (1, 0, 2)$
- **First in-plane direction vector:**

$$
\mathbf{v}_1 = \begin{pmatrix}
1 \\
1 \\
-1 \\
\end{pmatrix}
$$

---

### 2. Construct the Second Direction Vector Using Point $P$

Since both $P_0 = (1, 0, 2)$ and $P = (0, 2, 1)$ lie in the plane, the displacement vector $\overrightarrow{P_0P}$ lies completely inside the plane:

$$
\mathbf{v}_2 = \overrightarrow{P_0P} = P - P_0 = \begin{pmatrix}
0 - 1 \\
2 - 0 \\
1 - 2 \\
\end{pmatrix}
= \begin{pmatrix}
-1 \\
2 \\
-1 \\
\end{pmatrix}
$$

- **Check Linear Independence:** Compare the components of $\mathbf{v}_1 = \begin{pmatrix} 1 \\ 1 \\ -1 \end{pmatrix}$ and $\mathbf{v}_2 = \begin{pmatrix} -1 \\ 2 \\ -1 \end{pmatrix}$. Because the first and third components would require a scalar multiplier of $k = -1$ and $k = 1$ simultaneously, $\mathbf{v}_1$ and $\mathbf{v}_2$ are **not scalar multiples** of one another. Thus, $\mathbf{v}_1$ and $\mathbf{v}_2$ are linearly independent (which also confirms $P$ does not lie on $L$, so a unique plane is determined).

---

### 3. Compute the Normal Vector via the Cross Product

Take the cross product $\mathbf{n} = \mathbf{v}_1 \times \mathbf{v}_2$ to find a vector perpendicular to both in-plane directions:

$$
\begin{aligned}
\mathbf{n} = \mathbf{v}_1 \times \mathbf{v}_2 &= \begin{pmatrix}
1 \\
1 \\
-1 \\
\end{pmatrix}
\times
\begin{pmatrix}
-1 \\
2 \\
-1 \\
\end{pmatrix} \\
&= \begin{pmatrix}
(1)(-1) - (-1)(2) \\
(-1)(-1) - (1)(-1) \\
(1)(2) - (1)(-1) \\
\end{pmatrix} \\
&= \begin{pmatrix}
-1 + 2 \\
1 + 1 \\
2 + 1 \\
\end{pmatrix} \\
&= \begin{pmatrix}
1 \\
2 \\
3 \\
\end{pmatrix}
\end{aligned}
$$

---

### 4. Write the Equation of the Plane

Using the normal vector $\mathbf{n} = \begin{pmatrix} 1 \\ 2 \\ 3 \end{pmatrix}$ and the point $P_0 = (1, 0, 2)$ in the point-normal form $a(x - x_0) + b(y - y_0) + c(z - z_0) = 0$:

$$
\begin{aligned}
1(x - 1) + 2(y - 0) + 3(z - 2) &= 0 \\
x - 1 + 2y + 3z - 6 &= 0 \\
x + 2y + 3z - 7 &= 0
\end{aligned}
$$

Thus, the equation of the plane is:

$$
x + 2y + 3z - 7 = 0 \quad (\text{or } x + 2y + 3z = 7)
$$

---

## Verification

1. **Check That Point $P = (0, 2, 1)$ Lies in the Plane:**
   Substitute $P = (0, 2, 1)$ into $x + 2y + 3z - 7 = 0$:

$$
0 + 2(2) + 3(1) - 7 = 0 + 4 + 3 - 7 = 0
$$

   Since $0 = 0$, the point $P$ lies in the plane.

2. **Check That the Entire Line $(x, y, z) = (1 + t, \, t, \, 2 - t)$ Lies in the Plane:**
   Substitute the general parametric coordinates of the line for **all** $t \in \mathbb{R}$ into $x + 2y + 3z - 7 = 0$:

$$
\begin{aligned}
(1 + t) + 2(t) + 3(2 - t) - 7 &= (1 + 6 - 7) + (1 + 2 - 3)t \\
&= 0 + 0 \cdot t \\
&= 0
\end{aligned}
$$

   Because the identity $0 = 0$ holds identically for every real parameter $t \in \mathbb{R}$, every single point on the line lies in the plane.
