### Exercise 14. Contrast: Intersection and Parallelism

## Question

From the point $P = (0, 0, 1)$, two lines are drawn with direction vectors

$$
\mathbf{v}_1 = \begin{pmatrix} 2 \\ 1 \\ -1 \end{pmatrix}, \quad \mathbf{v}_2 = \begin{pmatrix} 2 \\ 1 \\ 0 \end{pmatrix}.
$$

For each line, analyze its position relative to the plane $z = 0$. For the line that intersects the plane, find the intersection point. For the other line, explain how you can recognize parallelism without solving an equation.

## Solution

### Core Geometric Idea: Recognizing Geometric Conditions Before Calculation

Comparing two nearly identical data sets highlights why inspecting vector components geometrically is faster and more insightful than blindly setting up equations:
1. **The Plane's Orientation:** The plane $\Pi : z = 0$ is the $xy$-plane, whose normal vector points straight up along the $z$-axis: $\mathbf{n} = \begin{pmatrix} 0 \\ 0 \\ 1 \end{pmatrix}$.
2. **The Dot Product Test ($\mathbf{n} \cdot \mathbf{v}$):** The $z$-component of a direction vector measures its rate of ascent or descent relative to horizontal planes like $z = 0$. 
   - If a direction vector has a non-zero $z$-component ($\mathbf{n} \cdot \mathbf{v} \neq 0$), the line steadily crosses heights and must intersect the plane.
   - If a direction vector has a zero $z$-component ($\mathbf{n} \cdot \mathbf{v} = 0$), the line moves entirely horizontally (parallel to the plane), so intersection depends entirely on whether its starting point already lies on the plane.

---

### 1. Analysis of Line $L_1$ (Direction $\mathbf{v}_1 = \begin{pmatrix} 2 \\ 1 \\ -1 \end{pmatrix}$)

1. **Test Position via the Normal Test:**
   Compute the dot product with the plane's normal vector $\mathbf{n} = \begin{pmatrix} 0 \\ 0 \\ 1 \end{pmatrix}$:

$$
\mathbf{n} \cdot \mathbf{v}_1 = (0)(2) + (0)(1) + (1)(-1) = -1 \neq 0
$$

   Since $\mathbf{n} \cdot \mathbf{v}_1 \neq 0$, the line is not parallel to the plane and **intersects the plane at a single unique point**.

2. **Find the Intersection Point:**
   Write $L_1$ in parametric form starting from $P_0 = (0, 0, 1)$:

$$
L_1 : \begin{cases}
x = 2t \\
y = t \\
z = 1 - t
\end{cases}, \quad t \in \mathbb{R}
$$

   Substitute the $z$-coordinate into the plane equation $z = 0$:

$$
1 - t = 0 \implies t = 1
$$

   Substitute $t = 1$ back into the parametric equations:

$$
x = 2(1) = 2, \quad y = 1, \quad z = 0
$$

   Thus, the intersection point is **$Q_1 = (2, 1, 0)$**.

---

### 2. Analysis of Line $L_2$ (Direction $\mathbf{v}_2 = \begin{pmatrix} 2 \\ 1 \\ 0 \end{pmatrix}$)

1. **Test Position via the Normal Test:**
   Compute the dot product with $\mathbf{n} = \begin{pmatrix} 0 \\ 0 \\ 1 \end{pmatrix}$:

$$
\mathbf{n} \cdot \mathbf{v}_2 = (0)(2) + (0)(1) + (1)(0) = 0
$$

   Since $\mathbf{n} \cdot \mathbf{v}_2 = 0$, the direction vector $\mathbf{v}_2$ is perpendicular to the normal vector $\mathbf{n}$, meaning the line runs **strictly parallel** to the plane or lies inside it.

2. **Recognizing Parallelism Without Solving an Equation:**
   - **Visual/Geometric Inspection:** The plane $z = 0$ is defined by a fixed height ($z = 0$). The direction vector $\mathbf{v}_2 = \begin{pmatrix} 2 \\ 1 \\ 0 \end{pmatrix}$ has a $z$-component of $0$, meaning movement along this vector produces **zero change in height** ($z$ remains constant).
   - **Base Point Check:** Because the starting point $P = (0, 0, 1)$ sits at height $z = 1$ (above the plane), and moving along $\mathbf{v}_2$ keeps $z$ permanently fixed at $1$ for all $s$, the line maintains a constant perpendicular distance of $1$ from the plane. Thus, it is **strictly parallel** with zero intersection points.

---

## Verification

1. **Verify Intersection Point $Q_1 = (2, 1, 0)$ for $L_1$:**
   - **On the plane:** The $z$-coordinate of $Q_1$ is $0$, satisfying $z = 0$.
   - **On the line:** For $L_1$, at $t = 1$, we get $(2(1), 1, 1 - 1) = (2, 1, 0)$, confirming $Q_1$ lies on $L_1$.

2. **Verify Parallelism for $L_2$:**
   Write $L_2$ in parametric form:

$$
L_2 : \begin{cases}
x = 2s \\
y = s \\
z = 1
\end{cases}, \quad s \in \mathbb{R}
$$

   Substituting $z$ into the plane equation $z = 0$ yields:

$$
1 = 0 \quad (\text{impossible})
$$

   The contradiction confirms that no parameter $s$ can satisfy the equation, proving the line has no points in common with the plane and is strictly parallel.
