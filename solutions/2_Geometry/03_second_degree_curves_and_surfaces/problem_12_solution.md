### Exercise 12. Recognizing a Surface from Cross-Sections

## Question

A certain surface has the following properties:
- the cross-section $z = 0$ is a point,
- for $z > 0$, the cross-sections $z = \text{const}$ are circles with increasing radius,
- vertical cross-sections through the $Oz$ axis are parabolas.

Propose a simple equation for such a surface and justify your choice.

## Solution

### Core Geometric Idea: Reversing the Reasoning from Geometry to Equation

Analyzing a surface by inspecting its cross-sections allows us to reverse the standard curve-sketching pipeline. Instead of starting with an algebraic equation and deducing its shape, we assemble the equation piece by piece from geometric building blocks:
1. **Vertical Profiles (The Skeletons):** Knowing that vertical slices through the $Oz$ axis form parabolas implies a quadratic relationship between the vertical height $z$ and horizontal coordinates like $x$ or $y$ (e.g., $z = x^2$).
2. **Horizontal Slices (The Contour Levels):** Knowing that horizontal slices $z = c$ form circles of increasing radius as $c$ grows indicates a rotationally symmetric profile in every plane parallel to the $xy$-plane (e.g., $x^2 + y^2 = c$).

---

### 1. Proposed Equation

Based on the geometric properties, the simplest equation describing this surface is:

$$
z = x^2 + y^2
$$

---

### 2. Step-by-Step Justification

We verify that the proposed equation $z = x^2 + y^2$ satisfies each of the three given geometric conditions:

1. **The Cross-Section $z = 0$ is a Point:**
   Setting $z = 0$ in the equation yields:
   
   $$
   0 = x^2 + y^2
   $$
   
   Because squares of real numbers are non-negative, the only real solution is $x = 0$ and $y = 0$. Thus, the cross-section collapses to a **single point** at the origin $(0, 0, 0)$.

2. **For $z > 0$, Cross-Sections are Circles with Increasing Radius:**
   Fixing $z$ to a constant positive value $c$ ($c > 0$) gives:
   
   $$
   x^2 + y^2 = c
   $$
   
   This is the canonical equation of a circle centered at the origin of the slice plane, with radius $r = \sqrt{c}$. As the height $c$ increases, the radius $\sqrt{c}$ grows larger, perfectly matching the description.

3. **Vertical Cross-Sections Through the $Oz$ Axis Are Parabolas:**
   Restricting the surface to any vertical plane passing through the $Oz$ axis—such as setting $x = 0$ (the $yz$-plane)—yields:
   
   $$
   z = 0^2 + y^2 \implies z = y^2
   $$
   
   Similarly, setting $y = 0$ (the $xz$-plane) yields $z = x^2$. Both are standard parabolas opening upward with their vertices at the origin.

---

## Verification

1. **Check Origin Collapse:** At $(x, y, z) = (0, 0, 0)$, $0 = 0^2 + 0^2$ holds identically.
2. **Check Circle Growth:** For $z = 4$, the horizontal cross-section is $x^2 + y^2 = 4$, which forms a circle of radius $r = 2$. Any point on this circle, such as $(2, 0, 4)$ or $(0, 2, 4)$, satisfies the equation $4 = 2^2 + 0^2$, confirming complete geometric consistency.
