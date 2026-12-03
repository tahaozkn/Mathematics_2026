### Exercise 10. Paraboloids

## Question

Compare

$$
z = x^2 + y^2
$$

and

$$
z = x^2 - y^2.
$$

For each surface, describe the cross-sections $x = 0$, $y = 0$, and $z = c$, then make a qualitative sketch.

## Solution

### Core Geometric Idea: Distinguishing Surface Types via Planar Slices

Quadric surfaces with linear terms in one variable and quadratic terms in the others are called paraboloids. While both surfaces are unbounded, the **signs between their quadratic terms** entirely dictate their curvature:
1. **Elliptic Paraboloid ($z = x^2 + y^2$):** Like signs ($+$) mean the surface curves upward in all directions from its vertex, forming a rotationally symmetric cup or bowl.
2. **Hyperbolic Paraboloid ($z = x^2 - y^2$):** Opposite signs ($+$ and $-$) mean the surface curves upward along one principal axis and downward along the other, forming a saddle-like shape with a minimax center.

---

### 1. Surface 1: The Elliptic Paraboloid ($z = x^2 + y^2$)

#### A. Planar Cross-Sections
- **Cross-section $x = 0$ (Plane $yz$):**
  Substituting $x = 0$ yields $z = y^2$. This is a **parabola** opening upward in the vertical $yz$-plane, with its vertex at the origin $(0, 0, 0)$.
- **Cross-section $y = 0$ (Plane $xz$):**
  Substituting $y = 0$ yields $z = x^2$. This is a **parabola** opening upward in the vertical $xz$-plane, also with its vertex at the origin.
- **Cross-section $z = c$ (Horizontal Planes):**
  - If $c < 0$: $x^2 + y^2 = c$, which has **no real solutions** (the plane sits below the vertex).
  - If $c = 0$: $x^2 + y^2 = 0$, representing a **single point** at the origin $(0, 0, 0)$.
  - If $c > 0$: $x^2 + y^2 = c$, which forms a **circle** of radius $r = \sqrt{c}$ centered on the $z$-axis. As $c$ increases, the circles grow larger.

#### B. Qualitative Sketch Description
- **Vertex & Orientation:** A smooth, continuous cup-like bowl resting its lowest point (vertex) at the origin $(0, 0, 0)$ and opening infinitely upward around the $z$-axis.
- **Symmetry:** Rotationally symmetric about the $z$-axis.

---

### 2. Surface 2: The Hyperbolic Paraboloid / Saddle ($z = x^2 - y^2$)

#### A. Planar Cross-Sections
- **Cross-section $x = 0$ (Plane $yz$):**
  Substituting $x = 0$ yields $z = -y^2$. This is a **parabola** opening downward in the vertical $yz$-plane, with its vertex at the origin.
- **Cross-section $y = 0$ (Plane $xz$):**
  Substituting $y = 0$ yields $z = x^2$. This is a **parabola** opening upward in the vertical $xz$-plane, with its vertex at the origin.
- **Cross-section $z = c$ (Horizontal Planes):**
  - If $c > 0$: $x^2 - y^2 = c$, which forms a **hyperbola** opening along the $x$-axis (vertices at $(\pm\sqrt{c}, 0, c)$).
  - If $c = 0$: $x^2 - y^2 = 0 \implies y = \pm x$, representing **two intersecting diagonal lines** through the origin ($y = x$ and $y = -x$ in the plane $z = 0$).
  - If $c < 0$: $y^2 - x^2 = -c$, which forms a **hyperbola** opening along the $y$-axis.

#### B. Qualitative Sketch Description
- **Saddle Point & Orientation:** Shaped like a horse's saddle (or a Pringle chip). It dips downward along the $y$-axis (toward negative $z$) and curves upward along the $x$-axis (toward positive $z$), intersecting at a saddle point (minimax) at the origin $(0, 0, 0)$.
- **Asymptotic Behavior:** Flanked by diagonal linear asymptotes in horizontal planes that spread outward.

---

## Verification

1. **Verify the Origin for Both Surfaces:**
   At $(x, y) = (0, 0)$, both $z = 0^2 + 0^2 = 0$ and $z = 0^2 - 0^2 = 0$, confirming that both surfaces pass cleanly through the origin $(0, 0, 0)$.
2. **Verify Cross-Section Consistency (Elliptic Paraboloid):**
   For $z = 4$, the horizontal cross-section is $x^2 + y^2 = 4$, yielding a circle of radius $2$. Any point on this circle, such as $(2, 0, 4)$, satisfies the equation $4 = 2^2 + 0^2$, which holds true.
3. **Verify Cross-Section Consistency (Hyperbolic Paraboloid):**
   For $z = 4$, the cross-section is $x^2 - y^2 = 4$. Testing the point $(3, \sqrt{5}, 4)$ yields $4 = 3^2 - (\sqrt{5})^2 = 9 - 5 = 4$, confirming it lies correctly on the hyperbolic contour.
