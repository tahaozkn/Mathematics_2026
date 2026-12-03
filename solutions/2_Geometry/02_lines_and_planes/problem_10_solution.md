### Exercise 10. Projection of a Point onto a Plane

## Question

Find the orthogonal projection of $P = (2, 1, 3)$ onto the plane $x + y + z = 3$, and then find the reflection of $P$ across this plane. Check that the midpoint of the segment joining the point and its reflection lies on the plane.

## Solution

### Unified Geometric Construction: Combining Normal, Intersection, and Distance

Finding the orthogonal projection $P_{\text{proj}}$ and reflection $P_{\text{refl}}$ of an external point $P$ across a plane $\Pi$ links three foundational tools into a single geometric chain:

1. **Normal Direction (The Perpendicular Path):** The shortest path from $P$ to $\Pi$ travels directly along a line $L$ passing through $P$ in the direction of the plane's normal vector $\mathbf{n}$.
2. **Intersection (The Projection Point $P_{\text{proj}}$):** The orthogonal projection $P_{\text{proj}}$ is precisely the unique intersection point where this normal line $L$ pierces the plane $\Pi$ at parameter $t = t^*$.
3. **Signed Distance Step (The Reflection Point $P_{\text{refl}}$):** Moving from $P$ to $P_{\text{proj}}$ covers the signed perpendicular displacement $t^*\mathbf{n}$ (of length $d = |t^*|\|\mathbf{n}\|$) to reach the mirror surface. Continuing for one **more** identical step $t^*\mathbf{n}$ past the plane lands directly on the reflection $P_{\text{refl}}$ at parameter $t = 2t^*$:

$$
P_{\text{proj}} = P + t^*\mathbf{n}, \qquad P_{\text{refl}} = P + 2t^*\mathbf{n}
$$

---

### Step 1: Construct the Normal Line $L$ Through $P$

From the plane equation $1x + 1y + 1z = 3$, read off the normal vector:

$$
\mathbf{n} = \begin{pmatrix}
1 \\
1 \\
1 \\
\end{pmatrix}
$$

Construct the line $L$ passing through $P = (2, 1, 3)$ parallel to $\mathbf{n}$:

$$
L : (x, y, z) = (2, 1, 3) + t(1, 1, 1) \implies \begin{cases}
x = 2 + t \\
y = 1 + t \\
z = 3 + t
\end{cases}, \quad t \in \mathbb{R}
$$

---

### Step 2: Intersect $L$ with the Plane $\Pi$ to Find $P_{\text{proj}}$

Substitute the parametric coordinates of $L$ into the plane equation $x + y + z = 3$ to find the parameter $t^*$ where the line pierces the plane:

$$
\begin{aligned}
(2 + t) + (1 + t) + (3 + t) &= 3 \\
6 + 3t &= 3 \\
3t &= -3 \\
t^* &= -1
\end{aligned}
$$

*(Note: The parameter $t^* = -1$ tells us that $P$ lies a perpendicular distance $d = |t^*|\|\mathbf{n}\| = |-1|\sqrt{1^2 + 1^2 + 1^2} = \sqrt{3}$ away from the plane, on the side opposite to $+\mathbf{n}$.)*

Substitute $t^* = -1$ back into the parametric equations of $L$ to obtain the **orthogonal projection** $P_{\text{proj}}$:

$$
\begin{aligned}
P_{\text{proj}} &= (2, 1, 3) + (-1)(1, 1, 1) \\
&= (2 - 1, \, 1 - 1, \, 3 - 1) \\
&= (1, 0, 2)
\end{aligned}
$$

---

### Step 3: Double the Normal Step ($t = 2t^*$) to Find $P_{\text{refl}}$

Because $P_{\text{proj}}$ is the mirror point halfway between $P$ and its reflection $P_{\text{refl}}$, stepping from $P$ by $2t^* = 2(-1) = -2$ along $\mathbf{n}$ carries the point to the opposite side of the plane at the exact same distance $d = \sqrt{3}$:

$$
\begin{aligned}
P_{\text{refl}} &= P + 2t^*\mathbf{n} \\
&= (2, 1, 3) + (-2)(1, 1, 1) \\
&= (2 - 2, \, 1 - 2, \, 3 - 2) \\
&= (0, -1, 1)
\end{aligned}
$$

*(Equivalently, using the midpoint relation $P_{\text{proj}} = \frac{1}{2}(P + P_{\text{refl}})$ gives $P_{\text{refl}} = 2P_{\text{proj}} - P = 2(1, 0, 2) - (2, 1, 3) = (0, -1, 1)$.)*

---

## Verification

1. **Check That the Midpoint $M$ of $\overline{PP_{\text{refl}}}$ Lies on the Plane (and Equals $P_{\text{proj}}$):**
   Compute the midpoint $M$ of the segment joining $P = (2, 1, 3)$ and $P_{\text{refl}} = (0, -1, 1)$:

$$
M = \left(\frac{2 + 0}{2}, \, \frac{1 + (-1)}{2}, \, \frac{3 + 1}{2}\right) = (1, 0, 2) = P_{\text{proj}}
$$

   Substitute $M = (1, 0, 2)$ into the plane equation $x + y + z = 3$:

$$
1 + 0 + 2 = 3 \implies 3 = 3
$$

   The midpoint lies on the plane and coincides identically with $P_{\text{proj}}$.

2. **Check Perpendicularity and Equal Distance ($d(P, \Pi) = d(P_{\text{refl}}, \Pi)$):**
   - **Perpendicularity:** The vector connecting $P_{\text{refl}}$ to $P$ is:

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

     Since $\overrightarrow{P_{\text{refl}}P}$ is a scalar multiple of $\mathbf{n}$, the segment joining $P$ and $P_{\text{refl}}$ is strictly perpendicular to the plane.
   - **Equal Distance via the Point-to-Plane Formula:**

$$
d(P, \Pi) = \frac{|2 + 1 + 3 - 3|}{\sqrt{1^2 + 1^2 + 1^2}} = \frac{3}{\sqrt{3}} = \sqrt{3}
$$

$$
d(P_{\text{refl}}, \Pi) = \frac{|0 + (-1) + 1 - 3|}{\sqrt{1^2 + 1^2 + 1^2}} = \frac{|-3|}{\sqrt{3}} = \sqrt{3}
$$

   Both points sit at the exact same perpendicular distance $\sqrt{3}$ on opposite sides of the plane, confirming both $P_{\text{proj}} = (1, 0, 2)$ and $P_{\text{refl}} = (0, -1, 1)$.
