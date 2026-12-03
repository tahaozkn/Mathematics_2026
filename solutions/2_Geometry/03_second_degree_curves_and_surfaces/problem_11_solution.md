### Exercise 11. Two Similar Surfaces

## Question

Compare

$$
x^2 + y^2 - z^2 = 1
$$

and

$$
x^2 + y^2 - z^2 = -1.
$$

For several values $z = c$, check whether the cross-section exists and what its radius is. Based on this, describe qualitatively the difference between the surfaces and make sketches.

## Solution

### Core Geometric Idea: How a Single Sign Constant Flips Surface Topology

Quadric surfaces involving two positive squares and one negative square ($x^2 + y^2 - z^2 = \pm 1$) are hyperboloids. Shifting the right-hand side constant from $1$ to $-1$ radically alters the global geometry:
1. **Hyperboloid of One Sheet ($x^2 + y^2 - z^2 = 1$):** Because the right-hand side is positive ($1$), horizontal cross-sections exist for *every* real height $c$, forming a single, continuous, tunnel-like surface that narrows to a waist at $z = 0$ and flares outward infinitely.
2. **Hyperboloid of Two Sheets ($x^2 + y^2 - z^2 = -1$):** Because the right-hand side is negative, horizontal cross-sections are forbidden in the central band ($|c| < 1$), splitting the surface into two completely disconnected, mirrored upper and lower bowls.

---

### 1. Surface 1: $x^2 + y^2 - z^2 = 1$ (Hyperboloid of One Sheet)

Rearrange the equation to isolate the $xy$-plane slices at height $z = c$:

$$
x^2 + y^2 = 1 + c^2
$$

#### A. Cross-Section Analysis for Various Heights $c$
- **At $c = 0$ (The Waist):** $x^2 + y^2 = 1$, yielding a circle of **radius $r = 1$**. This is the narrowest point of the surface.
- **At $c = \pm 1$:** $x^2 + y^2 = 1 + (\pm 1)^2 = 2$, yielding a circle of **radius $r = \sqrt{2} \approx 1.414$**.
- **At $c = \pm 3$:** $x^2 + y^2 = 1 + (\pm 3)^2 = 10$, yielding a circle of **radius $r = \sqrt{10} \approx 3.162$**.

#### B. Qualitative Characteristics and Sketch Description
- **Existence:** Cross-sections exist for **all** real numbers $c \in (-\infty, \infty)$.
- **Shape:** A single connected, hourglass- or nuclear-cooling-tower-shaped tube that is narrowest at the origin's waist and expands outward symmetrically as $|z|$ increases.

---

### 2. Surface 2: $x^2 + y^2 - z^2 = -1$ (Hyperboloid of Two Sheets)

Rearrange the equation for horizontal slices $z = c$:

$$
x^2 + y^2 = c^2 - 1
$$

#### A. Cross-Section Analysis for Various Heights $c$
- **At $c = 0$:** $x^2 + y^2 = 0 - 1 = -1$. Because the sum of squares cannot be negative, **no cross-section exists**.
- **At $c = \pm 1$ (The Vertices):** $x^2 + y^2 = 1^2 - 1 = 0$, yielding **a single point** at $(0, 0, 1)$ and $(0, 0, -1)$.
- **At $c = \pm 2$:** $x^2 + y^2 = 2^2 - 1 = 3$, yielding a circle of **radius $r = \sqrt{3} \approx 1.732$**.
- **At $|c| < 1$ (The Forbidden Zone):** $c^2 - 1 < 0$, meaning **no real cross-sections exist** in the vertical interval $(-1, 1)$.

#### B. Qualitative Characteristics and Sketch Description
- **Existence:** Cross-sections exist **only** for $|c| \geq 1$.
- **Shape:** Two completely separate, mirrored bowl-like domes opening upward and downward along the $z$-axis, anchored at their vertex tips $(0, 0, 1)$ and $(0, 0, -1)$ with an empty gap between them.

---

## Verification

1. **Check the Intersecting Boundaries:**
   - For Surface 1, setting $z = 0$ gives $x^2 + y^2 = 1$ (radius $1$ circle).
   - For Surface 2, setting $z = \pm 1$ gives $x^2 + y^2 = 0$, yielding the exact vertex points $(0, 0, \pm 1)$.
2. **Asymptotic Alignment:** Both surfaces share the exact same asymptotic cone equation ($x^2 + y^2 - z^2 = 0 \implies z = \pm\sqrt{x^2 + y^2}$), meaning Surface 1 fits entirely inside the cone's interior while Surface 2 sits outside the cone's tips, both hugging the same linear boundary at infinity.
