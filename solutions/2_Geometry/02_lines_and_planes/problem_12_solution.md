### Exercise 12. Intersection Line of Two Planes

## Question

Find a parametric equation of the line that is the intersection of

$$
x + y + z = 3, \quad x - y + z = 1.
$$

Find its direction vector in two ways: from the system of equations and from the cross product of the normal vectors. Compare the results.

## Solution

### Core Idea: Equivalence of Algebraic and Geometric Constructions

The intersection of two non-parallel planes in $\mathbb{R}^3$ is a single straight line $L$. We can construct $L$ from two complementary viewpoints that yield the exact same geometric object:
1. **Algebraic Approach (Solving the Linear System):** Points on both planes satisfy both equations simultaneously. Solving this system of two equations in three unknowns leaves one free parameter $t$, which naturally parametrizes the line in the form $\mathbf{r}(t) = \mathbf{r}_0 + t\mathbf{v}_{\text{alg}}$.
2. **Geometric Approach (Normal Orthogonality via Cross Product):** Because the intersection line $L$ lies inside *both* planes simultaneously, its direction vector $\mathbf{v}_{\text{geo}}$ must be perpendicular to *both* normal vectors $\mathbf{n}_1$ and $\mathbf{n}_2$. The cross product $\mathbf{n}_1 \times \mathbf{n}_2$ directly produces this shared perpendicular direction.

---

### Method 1: Algebraic Approach (From the System of Equations)

1. **Set Up the System of Two Plane Equations:**

$$
\begin{cases}
x + y + z = 3 & \text{(Equation 1)} \\
x - y + z = 1 & \text{(Equation 2)}
\end{cases}
$$

2. **Solve for Two Variables in Terms of One Free Parameter:**
   - **Add Equation 1 and Equation 2** to eliminate $y$:

$$
\begin{aligned}
(x + y + z) + (x - y + z) &= 3 + 1 \\
2x + 2z &= 4 \\
x + z &= 2 \implies x = 2 - z
\end{aligned}
$$

   - **Subtract Equation 2 from Equation 1** to eliminate $x$ and $z$:

$$
\begin{aligned}
(x + y + z) - (x - y + z) &= 3 - 1 \\
2y &= 2 \\
y &= 1
\end{aligned}
$$

3. **Assign the Free Parameter and Write the Parametric Equation:**
   Let $z = t$ ($t \in \mathbb{R}$) be the free parameter. The coordinates of every point on the intersection line are:

$$
\begin{cases}
x = 2 - t \\
y = 1 \\
z = t
\end{cases}, \quad t \in \mathbb{R}
$$

   In vector parametric form, this is:

$$
L : (x, y, z) = (2, 1, 0) + t(-1, 0, 1)
$$

   From the coefficient vector of $t$, we read off the **algebraic direction vector**:

$$
\mathbf{v}_{\text{alg}} = \begin{pmatrix}
-1 \\
0 \\
1 \\
\end{pmatrix}
$$

---

### Method 2: Geometric Approach (Cross Product of the Normal Vectors)

1. **Extract the Normal Vectors of Both Planes:**
   - From $\Pi_1 : x + y + z = 3$, the normal vector is $\mathbf{n}_1 = \begin{pmatrix} 1 \\ 1 \\ 1 \end{pmatrix}$.
   - From $\Pi_2 : x - y + z = 1$, the normal vector is $\mathbf{n}_2 = \begin{pmatrix} 1 \\ -1 \\ 1 \end{pmatrix}$.

   *(Since $\mathbf{n}_1$ and $\mathbf{n}_2$ are not scalar multiples of each other, the planes are not parallel and intersect along a line.)*

2. **Compute the Cross Product $\mathbf{v}_{\text{geo}} = \mathbf{n}_1 \times \mathbf{n}_2$:**

$$
\begin{aligned}
\mathbf{v}_{\text{geo}} = \mathbf{n}_1 \times \mathbf{n}_2 &= \begin{pmatrix}
1 \\
1 \\
1 \\
\end{pmatrix}
\times
\begin{pmatrix}
1 \\
-1 \\
1 \\
\end{pmatrix} \\
&= \begin{pmatrix}
(1)(1) - (1)(-1) \\
(1)(1) - (1)(1) \\
(1)(-1) - (1)(1) \\
\end{pmatrix} \\
&= \begin{pmatrix}
1 + 1 \\
1 - 1 \\
-1 - 1 \\
\end{pmatrix} \\
&= \begin{pmatrix}
2 \\
0 \\
-2 \\
\end{pmatrix}
\end{aligned}
$$

3. **Combine with a Shared Base Point:**
   Using any common point satisfying both planes—such as $P_0 = (2, 1, 0)$ (found by setting $z = 0$ in the system: $x + y = 3$ and $x - y = 1 \implies x = 2, y = 1$)—gives the geometric parametric form:

$$
L : (x, y, z) = (2, 1, 0) + s(2, 0, -2), \quad s \in \mathbb{R}
$$

---

### Comparison of the Two Results

| Feature | Algebraic Method (System) | Geometric Method (Cross Product) |
| :--- | :--- | :--- |
| **Direction Vector** | $\mathbf{v}_{\text{alg}} = \begin{pmatrix} -1 \\ 0 \\ 1 \end{pmatrix}$ | $\mathbf{v}_{\text{geo}} = \begin{pmatrix} 2 \\ 0 \\ -2 \end{pmatrix}$ |
| **Relationship** | $\mathbf{v}_{\text{geo}} = -2\,\mathbf{v}_{\text{alg}}$ | Parallel, opposite orientation, twice the length |

- **Why Both Describe the Exact Same Line:** A line's direction vector is unique only up to non-zero scalar multiplication. Because $\mathbf{v}_{\text{geo}} = -2\,\mathbf{v}_{\text{alg}}$, both vectors span the exact same 1-dimensional direction in space (every point on $L$ has constant coordinate $y = 1$ and moves equally and oppositely in $x$ and $z$).
- **Methodological Trade-Off:** Solving the linear system produces both a base point and a simplified direction vector in one unified calculation, whereas the cross product isolates the direction vector purely from the plane orientations without needing to solve equations—requiring only one quick substitution to pick a starting point.

## Verification

1. **Verify That the Parametric Line $(x, y, z) = (2 - t, \, 1, \, t)$ Lies in Both Planes for All $t \in \mathbb{R}$:**
   - **Substitute into Plane 1 ($x + y + z = 3$):**

$$
(2 - t) + 1 + t = 3 \implies 3 = 3
$$

   - **Substitute into Plane 2 ($x - y + z = 1$):**

$$
(2 - t) - 1 + t = 1 \implies 1 = 1
$$

   Both identities hold for every real number $t \in \mathbb{R}$.

2. **Verify That $\mathbf{v}_{\text{geo}}$ Is Orthogonal to Both Normal Vectors:**

$$
\mathbf{n}_1 \cdot \mathbf{v}_{\text{geo}} = 1(2) + 1(0) + 1(-2) = 2 + 0 - 2 = 0
$$

$$
\mathbf{n}_2 \cdot \mathbf{v}_{\text{geo}} = 1(2) + (-1)(0) + 1(-2) = 2 + 0 - 2 = 0
$$

Both algebraic and geometric descriptions are confirmed accurate.
