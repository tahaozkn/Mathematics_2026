### Exercise 10. Projection of a Point onto a Plane

## Question

Find the orthogonal projection of $P = (2, 1, 3)$ onto the plane $x + y + z = 3$, and then find the reflection of $P$ across this plane. Check that the midpoint of the segment joining the point and its reflection lies on the plane.

## Solution

### Core Geometric Idea: Linking Normal, Intersection, and Distance

To project and reflect a point $P$ across a plane $\Pi$, three concepts work together sequentially:
1. **Normal Direction:** The shortest path from $P$ to $\Pi$ moves along the line $L$ through $P$ in the direction of the plane's normal vector $\mathbf{n}$.
2. **Intersection ($P_{\text{proj}}$):** The orthogonal projection is the exact point where this normal line $L$ intersects the plane $\Pi$ at parameter $t = t^*$.
3. **Signed Distance Step ($P_{\text{refl}}$):** Stepping by $t^*\mathbf{n}$ carries $P$ across the perpendicular distance $d = |t^*|\|\mathbf{n}\|$ onto the plane. Stepping by the exact same displacement $t^*\mathbf{n}$ a second time ($t = 2t^*$) lands on the reflection $P_{\text{refl}}$ on the opposite side.

---

### 1. Construct the Line Through $P$ Along the Normal Direction

From the plane equation $1x + 1y + 1z = 3$, read off the normal vector:

$$
\mathbf{n} = \begin{pmatrix}
1 \\
1 \\
1 \\
\end{pmatrix}
$$

Write the parametric equation of the line $L$ passing through $P = (2, 1, 3)$ with direction vector $\mathbf{n}$:

$$
L : (x, y, z) = (2, 1, 3) + t(1, 1, 1) \implies \begin{cases}
x = 2 + t \\
y = 1 + t \\
z = 3 + t
\end{cases}, \quad t \in \mathbb{R}
$$

---

### 2. Find the Orthogonal Projection $P_{\text{proj}}$ via Intersection

Substitute the parametric coordinates of $L$ into the plane equation $x + y + z = 3$ to find the intersection parameter $t^*$:

$$
\begin{aligned}
(2 + t) + (1 + t) + (3 + t) &= 3 \\
6 + 3t &= 3 \\
3t &= -3 \\
t^* &= -1
\end{aligned}
$$

Substitute $t^* = -1$ back into the equations of $L$ to obtain the **orthogonal projection** $P_{\text{proj}}$:

$$
\begin{aligned}
P_{\text{proj}} &= (2, 1, 3) + (-1)(1, 1, 1) \\
&= (2 - 1, \, 1 - 1, \, 3 - 1) \\
&= (1, 0, 2)
\end{aligned}
$$

*(Here, the perpendicular distance from $P$ to the plane is $d = \|\overrightarrow{PP_{\text{proj}}}\| = \|-\mathbf{n}\| = \sqrt{1^2 + 1^2 + 1^2} = \sqrt{3}$.)*

---

### 3. Find the Reflection $P_{\text{refl}}$ by Doubling the Normal Step

Because $P_{\text{proj}}$ is the midpoint between $P$ and its mirror image $P_{\text{refl}}$, doubling the step along the normal direction ($t = 2t^* = -2$) gives $P_{\text{refl}}$:

$$
\begin{aligned}
P_{\text{refl}} &= P + 2t^*\mathbf{n} \\
&= (2, 1, 3) + (-2)(1, 1, 1) \\
&= (2 - 2, \, 1 - 2, \, 3 - 2) \\
&= (0, -1, 1)
\end{aligned}
$$

*(Equivalently, from $P_{\text{proj}} = \frac{1}{2}(P + P_{\text{refl}})$, we obtain $P_{\text{refl}} = 2P_{\text{proj}} - P = 2(1, 0, 2) - (2, 1, 3) = (0, -1, 1)$.)*

---

## Verification

1. **Check That the Midpoint Lies on the Plane:**
   Compute the midpoint $M$ of the line segment joining $P = (2, 1, 3)$ and $P_{\text{refl}} = (0, -1, 1)$:

$$
M = \left(\frac{2 + 0}{2}, \, \frac{1 + (-1)}{2}, \, \frac{3 + 1}{2}\right) = (1, 0, 2)
$$

   Notice that $M = P_{\text{proj}}$. Substituting $M = (1, 0, 2)$ into the plane equation $x + y + z = 3$ gives:

$$
1 + 0 + 2 = 3 \implies 3 = 3
$$

   The midpoint satisfies the plane equation and therefore lies directly on the plane.

2. **Check Perpendicularity and Equal Distance to the Plane:**
   - **Perpendicularity:** The vector from $P_{\text{refl}}$ to $P$ is parallel to $\mathbf{n}$:

$$
\overrightarrow{P_{\text{refl}}P} = P - P_{\text{refl}} = \begin{pmatrix}
2 - 0 \\
1 - (-1) \\
3 - 1 \\
\end{pmatrix}
= \begin{pmatrix}
2 \\
2 \\
2 \\
\end{pmatrix}
= 2\mathbf{n}
$$

   - **Equal Distance:** Using the point-to-plane distance formula $d = \frac{|x_0 + y_0 + z_0 - 3|}{\sqrt{1^2 + 1^2 + 1^2}}$:

$$
d(P, \Pi) = \frac{|2 + 1 + 3 - 3|}{\sqrt{3}} = \frac{3}{\sqrt{3}} = \sqrt{3}, \qquad
d(P_{\text{refl}}, \Pi) = \frac{|0 + (-1) + 1 - 3|}{\sqrt{3}} = \frac{|-3|}{\sqrt{3}} = \sqrt{3}
$$

   Both points lie at the exact same distance $\sqrt{3}$ on opposite sides of the plane along the normal direction, confirming $P_{\text{proj}} = (1, 0, 2)$ and $P_{\text{refl}} = (0, -1, 1)$.
