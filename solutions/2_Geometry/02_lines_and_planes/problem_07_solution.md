### Exercise 7. A Line Relative to a Plane

## Question

For

$$
L : (x, y, z) = (1, 1, 0) + t(1, -1, 0), \quad \Pi : x + y + z = 2,
$$

determine whether the line intersects the plane at one point, is parallel to it, or lies in it. Explain the role of the dot product of the direction vector and the normal vector.

## Solution

1. **Extract the Key Geometric Vectors and Base Point:**
   - **From the line $L$:**
     - Base point ($t = 0$): $P_0 = (1, 1, 0)$
     - Direction vector: $\mathbf{v} = \begin{pmatrix} 1 \\ -1 \\ 0 \end{pmatrix}$
   - **From the plane $\Pi$ ($1x + 1y + 1z = 2$):**
     - Normal vector: $\mathbf{n} = \begin{pmatrix} 1 \\ 1 \\ 1 \end{pmatrix}$

2. **Test the Dot Product $\mathbf{n} \cdot \mathbf{v}$ (Orientation Test):**
   Compute the dot product between the plane's normal vector $\mathbf{n}$ and the line's direction vector $\mathbf{v}$:

$$
\begin{aligned}
\mathbf{n} \cdot \mathbf{v} &= \begin{pmatrix}
1 \\
1 \\
1 \\
\end{pmatrix}
\cdot
\begin{pmatrix}
1 \\
-1 \\
0 \\
\end{pmatrix} \\
&= (1)(1) + (1)(-1) + (1)(0) \\
&= 1 - 1 + 0 \\
&= 0
\end{aligned}
$$

   Because $\mathbf{n} \cdot \mathbf{v} = 0$, the direction vector $\mathbf{v}$ is **orthogonal (perpendicular)** to the normal vector $\mathbf{n}$. Since the plane $\Pi$ consists of all directions perpendicular to $\mathbf{n}$, the line $L$ runs parallel to the plane's surface—ruling out a single-point intersection. Thus, $L$ is either **strictly parallel** to $\Pi$ (no points in common) or **lies entirely inside** $\Pi$ (infinitely many points in common).

3. **Check Whether the Base Point $P_0 = (1, 1, 0)$ Lies in $\Pi$ (Position Test):**
   Because the line runs parallel to the plane, every point on $L$ maintains the exact same distance from $\Pi$. Therefore, checking a single point $P_0$ determines the fate of the entire line. Substitute $P_0 = (1, 1, 0)$ into the equation of $\Pi$:

$$
\begin{aligned}
x + y + z &= 1 + 1 + 0 \\
&= 2
\end{aligned}
$$

   Since $2 = 2$, the base point $P_0$ satisfies the plane equation and lies on $\Pi$. Combining $\mathbf{n} \cdot \mathbf{v} = 0$ with $P_0 \in \Pi$, we conclude that **the line $L$ lies entirely in the plane $\Pi$**.

4. **Explain the Role of the Dot Product $\mathbf{n} \cdot \mathbf{v}$ in the Universal Test:**
   The dot product $\mathbf{n} \cdot \mathbf{v}$ measures how much the line moves in the direction perpendicular to the plane:
   - **Case 1 ($\mathbf{n} \cdot \mathbf{v} \neq 0$):** The direction vector $\mathbf{v}$ has a non-zero component along $\mathbf{n}$, meaning the line cuts across the plane at a non-zero angle. Because it steadily approaches and crosses the plane, $L$ must **intersect $\Pi$ at exactly one unique point**.
   - **Case 2 ($\mathbf{n} \cdot \mathbf{v} = 0$):** The direction vector $\mathbf{v}$ has zero component along $\mathbf{n}$ ($\mathbf{v} \perp \mathbf{n}$), meaning moving along the line never changes height relative to the plane. This splits into two subcases resolved by testing the base point $P_0$:
     - If **$P_0 \notin \Pi$**, the line stays at a constant non-zero distance from the plane and is **strictly parallel** to $\Pi$ (0 intersection points).
     - If **$P_0 \in \Pi$**, the line starts in the plane and never leaves it, so **$L$ lies completely inside $\Pi$** (infinitely many intersection points).

## Verification

We can verify this algebraically by substituting the general parametric coordinates of $L$ directly into the equation of $\Pi$ to solve for $t$:

1. **Write $L$ in Scalar Parametric Form:**

$$
\begin{cases}
x = 1 + t \\
y = 1 - t \\
z = 0
\end{cases}, \quad t \in \mathbb{R}
$$

2. **Substitute $(x(t), y(t), z(t))$ into $\Pi : x + y + z = 2$:**

$$
\begin{aligned}
(1 + t) + (1 - t) + 0 &= 2 \\
2 + (1 - 1)t &= 2 \\
2 + 0 \cdot t &= 2 \\
2 &= 2
\end{aligned}
$$

Notice that the coefficient of $t$ is precisely $\mathbf{n} \cdot \mathbf{v} = 0$, while the constant term is $P_0$'s evaluation in the plane equation ($2 = 2$). Because the identity $2 = 2$ holds for **every real number $t \in \mathbb{R}$**, every point on $L$ satisfies the equation of $\Pi$, confirming that $L$ lies completely in $\Pi$.
