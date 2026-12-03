### Exercise 15. Complete Classification of a Line Relative to a Plane

## Question

Let

$$
L : \mathbf{p} + t\mathbf{v}, \quad \Pi : \mathbf{n} \cdot \mathbf{x} = d.
$$

State the conditions distinguishing the three cases: one intersection point, parallel with no common points, and the line contained in the plane. Then illustrate each case with your own simple numerical example.

## Solution

### Core Geometric Idea: Formulating General Criteria via Orientation and Position

Classifying the relative position of a line and a plane universally requires decoupling **orientation** from **position**:
1. **Orientation Test ($\mathbf{n} \cdot \mathbf{v}$):** The dot product between the plane's normal vector $\mathbf{n}$ and the line's direction vector $\mathbf{v}$ determines whether the line cuts across the plane or runs parallel to it.
2. **Position Test ($\mathbf{n} \cdot \mathbf{p} \text{ vs. } d$):** When the line runs parallel ($\mathbf{n} \cdot \mathbf{v} = 0$), evaluating a single base point $\mathbf{p}$ on the plane equation determines whether the entire line floats above/below the plane or rests entirely within it.

---

### General Mathematical Criteria

Let $\mathbf{n}$ be the normal vector of the plane $\Pi$, $\mathbf{v}$ the direction vector of the line $L$, and $\mathbf{p}$ a base point on $L$. The three possible relationships are governed by:

1. **One Intersection Point:**
   - **Condition:** $\mathbf{n} \cdot \mathbf{v} \neq 0$
   - **Geometric Meaning:** The direction vector has a non-zero component along the normal, meaning the line steadily approaches and pierces the plane at a single unique point.

2. **Strictly Parallel (No Common Points):**
   - **Condition:** $\mathbf{n} \cdot \mathbf{v} = 0$ **and** $\mathbf{n} \cdot \mathbf{p} \neq d$
   - **Geometric Meaning:** The line is perpendicular to the normal vector (running parallel to the plane), but its base point fails to satisfy the plane equation, meaning it maintains a constant non-zero offset distance.

3. **Line Contained in the Plane:**
   - **Condition:** $\mathbf{n} \cdot \mathbf{v} = 0$ **and** $\mathbf{n} \cdot \mathbf{p} = d$
   - **Geometric Meaning:** The line runs parallel to the plane *and* its base point satisfies the plane equation, ensuring every point on the line lies entirely within $\Pi$.

---

### Numerical Illustrations

Let the reference plane be $\Pi : x + y + z = 1$, where normal vector $\mathbf{n} = \begin{pmatrix} 1 \\ 1 \\ 1 \end{pmatrix}$ and $d = 1$.

#### 1. Example of One Intersection Point
- **Data:** Let $\mathbf{p} = \begin{pmatrix} 0 \\ 0 \\ 0 \end{pmatrix}$ and $\mathbf{v}_1 = \begin{pmatrix} 1 \\ 0 \\ 0 \end{pmatrix}$.
- **Orientation Test:** $\mathbf{n} \cdot \mathbf{v}_1 = (1)(1) + (1)(0) + (1)(0) = 1 \neq 0$.
- **Conclusion:** Intersects at a single point (solving gives $t = 1$, yielding intersection point $(1, 0, 0)$).

#### 2. Example of Strictly Parallel (No Common Points)
- **Data:** Let $\mathbf{p} = \begin{pmatrix} 2 \\ 0 \\ 0 \end{pmatrix}$ and $\mathbf{v}_2 = \begin{pmatrix} 1 \\ -1 \\ 0 \end{pmatrix}$.
- **Orientation Test:** $\mathbf{n} \cdot \mathbf{v}_2 = (1)(1) + (1)(-1) + (1)(0) = 0$.
- **Position Test:** Evaluate base point $\mathbf{p}$ in the plane equation: $2 + 0 + 0 = 2 \neq 1$.
- **Conclusion:** Strictly parallel with zero intersection points.

#### 3. Example of Line Contained in the Plane
- **Data:** Let $\mathbf{p} = \begin{pmatrix} 1 \\ 0 \\ 0 \end{pmatrix}$ and $\mathbf{v}_3 = \begin{pmatrix} 0 \\ 1 \\ -1 \end{pmatrix}$.
- **Orientation Test:** $\mathbf{n} \cdot \mathbf{v}_3 = (1)(0) + (1)(1) + (1)(-1) = 0$.
- **Position Test:** Evaluate base point $\mathbf{p}$ in the plane equation: $1 + 0 + 0 = 1$ (satisfies $d = 1$).
- **Conclusion:** The line lies entirely within the plane $\Pi$.

---

## Verification

We can verify each illustrative example using parametric substitution:

1. **Case 1 ($L_1: t(1, 0, 0)$):** Substituting into $x + y + z = 1$ yields $(0 + t) + 0 + 0 = 1 \implies t = 1$ (unique solution).
2. **Case 2 ($L_2: (2, 0, 0) + s(1, -1, 0)$):** Substituting yields $(2 + s) + (0 - s) + 0 = 1 \implies 2 = 1$ (contradiction, no solution).
3. **Case 3 ($L_3: (1, 0, 0) + r(0, 1, -1)$):** Substituting yields $1 + (0 + r) + (0 - r) = 1 \implies 1 = 1$ (identity holds for all $r \in \mathbb{R}$).
