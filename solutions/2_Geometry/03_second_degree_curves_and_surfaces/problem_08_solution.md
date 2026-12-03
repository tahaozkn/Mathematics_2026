### Exercise 8. Sphere

## Question

Reduce

$$
x^2 + y^2 + z^2 - 4x + 2y - 6z - 2 = 0
$$

to canonical form. Find the center and radius. Give two points on the sphere and check them in the equation.

## Solution

### Core Geometric Idea: Extending Completing the Square from Circles to Spheres

Just as completing the square transforms a general quadratic equation in two variables into a circle's canonical form $(x - h)^2 + (y - k)^2 = r^2$, expanding to three variables introduces a $z$-coordinate. By completing the square independently across all three spatial dimensions ($x$, $y$, and $z$), we isolate the spherical center $(h, k, l)$ and the squared radius $r^2$ in the 3D canonical equation:

$$
(x - h)^2 + (y - k)^2 + (z - l)^2 = r^2
$$

---

### 1. Group Variables by Coordinate and Isolate the Constant

Rearrange terms by grouping the $x$-, $y$-, and $z$-variables together and moving the constant to the right-hand side:

$$
(x^2 - 4x) + (y^2 + 2y) + (z^2 - 6z) = 2
$$

---

### 2. Complete the Square for All Three Variables

Add the appropriate squared terms inside each group and balance the equation by adding them to the right-hand side:
- **For the $x$-group ($x^2 - 4x$):** Half of $-4$ is $-2$, and $(-2)^2 = 4$. (Add $4$)
- **For the $y$-group ($y^2 + 2y$):** Half of $2$ is $1$, and $1^2 = 1$. (Add $1$)
- **For the $z$-group ($z^2 - 6z$):** Half of $-6$ is $-3$, and $(-3)^2 = 9$. (Add $9$)

Add $4 + 1 + 9 = 14$ to both sides:

$$
(x^2 - 4x + 4) + (y^2 + 2y + 1) + (z^2 - 6z + 9) = 2 + 4 + 1 + 9
$$

Factor each trinomial into a squared binomial:

$$
(x - 2)^2 + (y + 1)^2 + (z - 3)^2 = 16
$$

---

### 3. Extract the Center and Radius

Comparing $(x - 2)^2 + (y + 1)^2 + (z - 3)^2 = 16$ with the canonical sphere equation $(x - h)^2 + (y - k)^2 + (z - l)^2 = r^2$:
- **Center:** $(h, k, l) = (2, -1, 3)$
- **Radius:** $r = \sqrt{16} = 4$

---

## Verification

Pick two simple points on the sphere by stepping outward from the center $(2, -1, 3)$ along the coordinate axes by the radius distance $r = 4$:

1. **Test Point 1 ($4$ units in the $+x$ direction): $P_1 = (2 + 4, -1, 3) = (6, -1, 3)$**
   - **Canonical form check:** 
     $$
     (6 - 2)^2 + (-1 + 1)^2 + (3 - 3)^2 = 4^2 + 0^2 + 0^2 = 16 \quad (\text{Matches } 16)
     $$
   - **General form check:** 
     $$
     6^2 + (-1)^2 + 3^2 - 4(6) + 2(-1) - 6(3) - 2 = 36 + 1 + 9 - 24 - 2 - 18 - 2 = 46 - 46 = 0 \quad (\text{Matches } 0)
     $$

2. **Test Point 2 ($4$ units in the $+z$ direction): $P_2 = (2, -1, 3 + 4) = (2, -1, 7)$**
   - **Canonical form check:** 
     $$
     (2 - 2)^2 + (-1 + 1)^2 + (7 - 3)^2 = 0^2 + 0^2 + 4^2 = 16 \quad (\text{Matches } 16)
     $$
   - **General form check:** 
     $$
     2^2 + (-1)^2 + 7^2 - 4(2) + 2(-1) - 6(7) - 2 = 4 + 1 + 49 - 8 - 2 - 42 - 2 = 54 - 54 = 0 \quad (\text{Matches } 0)
     $$

Both points satisfy both the canonical and general equations identically, confirming the center, radius, and completion of the square.
