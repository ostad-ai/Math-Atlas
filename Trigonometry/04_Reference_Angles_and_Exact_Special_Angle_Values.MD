# Chapter 04 — Reference Angles and Exact Special-Angle Values

## Learning objectives

By the end of this chapter, you should be able to:

- define a reference angle and identify it for a terminal side in any quadrant;
- use the quadrant formulas to calculate a reference angle in radians or degrees;
- derive the exact side ratios of 30°–60°–90° and 45°–45°–90° triangles;
- build the exact sine, cosine, and tangent values for the standard special angles;
- determine the sign of a trigonometric value from the quadrant;
- evaluate exact trigonometric values for angles in every quadrant;
- reduce negative angles and angles beyond one revolution to coterminal angles before evaluating them;
- distinguish a quadrantal angle from an angle with an acute reference angle.

## 1. Reference angles: the acute angle that carries the value

A **reference angle** is the positive acute angle formed by the terminal side of an angle in standard position and the nearest part of the $x$-axis. It is always between $0$ and $\frac{\pi}{2}$ radians, or between $0^\circ$ and $90^\circ$. A reference angle is a small positive angle, even when the original angle is negative or lies in a different quadrant.

The reason reference angles are useful is that the magnitudes of sine, cosine, and tangent repeat from one quadrant to another. The reference angle supplies the familiar first-quadrant magnitude; the quadrant determines the sign.

For example, $\frac{5\pi}{6}$ lies in Quadrant II. Its terminal side is $\frac{\pi}{6}$ above the negative $x$-axis, so its reference angle is $\frac{\pi}{6}$. The sine magnitude matches $\sin\frac{\pi}{6}$, while the quadrant determines whether the result is positive or negative.

<img src="figures/figure_04_1_reference_angle_definition.svg" />

*Figure 4.1. The reference angle is the acute angle between a terminal side in Quadrant II and the negative x-axis.*

### Example 1 — Find a reference angle in Quadrant II

Find the reference angle for $\theta=\frac{5\pi}{6}$.

**Solution.** The angle lies between $\frac{\pi}{2}$ and $\pi$, so it is in Quadrant II. Subtract it from $\pi$:

$$
\alpha=\pi-\theta=\pi-\frac{5\pi}{6}=\frac{\pi}{6}.
$$

### Example 2 — Find a reference angle in Quadrant III

Find the reference angle for $\theta=225^\circ$.

**Solution.** Since $180^\circ<225^\circ<270^\circ$, the terminal side is in Quadrant III. The reference angle is the excess beyond $180^\circ$:

$$
\alpha=225^\circ-180^\circ=45^\circ.
$$

### Example 3 — Find a reference angle in Quadrant IV

Find the reference angle for $\theta=\frac{11\pi}{6}$.

**Solution.** This angle lies between $\frac{3\pi}{2}$ and $2\pi$, so it is in Quadrant IV. Measure back from $2\pi$:

$$
\alpha=2\pi-\frac{11\pi}{6}=\frac{\pi}{6}.
$$

## 2. Reference-angle formulas in the four quadrants

First assume the angle has been represented in the interval $0\leq\theta<2\pi$. The reference-angle formula depends on the quadrant:

$$
\begin{aligned}
\text{Quadrant I:}\quad&\alpha=\theta,\\
\text{Quadrant II:}\quad&\alpha=\pi-\theta,\\
\text{Quadrant III:}\quad&\alpha=\theta-\pi,\\
\text{Quadrant IV:}\quad&\alpha=2\pi-\theta.
\end{aligned}
$$

In degree measure, replace $\pi$ with $180^\circ$ and $2\pi$ with $360^\circ$:

$$
\alpha=\theta,\quad 180^\circ-\theta,\quad \theta-180^\circ,\quad 360^\circ-\theta
$$

for Quadrants I, II, III, and IV, respectively.

The angle must be located in the correct quadrant before applying a formula. Do not use the Quadrant II formula for a Quadrant IV angle, for example. Also, an angle whose terminal side lies exactly on an axis is **quadrantal**; it does not have an acute reference angle. Its trigonometric values are read directly from the axis coordinates studied in Chapter 03.

<img src="figures/figure_04_2_reference_angle_four_quadrants.svg" />

*Figure 4.2. Purple θ is measured counterclockwise from the positive x-axis; each panel formula gives the corresponding reference angle α.*

### Example 4 — Apply the Quadrant II formula

Find the reference angle for $\theta=\frac{2\pi}{3}$.

**Solution.** Since $\frac{\pi}{2}<\frac{2\pi}{3}<\pi$, the angle is in Quadrant II:

$$
\alpha=\pi-\frac{2\pi}{3}=\frac{\pi}{3}.
$$

### Example 5 — Apply the Quadrant III formula

Find the reference angle for $\theta=\frac{5\pi}{4}$.

**Solution.** Since $\pi<\frac{5\pi}{4}<\frac{3\pi}{2}$, the angle is in Quadrant III:

$$
\alpha=\frac{5\pi}{4}-\pi=\frac{\pi}{4}.
$$

### Example 6 — Apply the Quadrant III formula in degrees

Find the reference angle for $\theta=240^\circ$.

**Solution.** The angle is in Quadrant III, so subtract $180^\circ$:

$$
\alpha=240^\circ-180^\circ=60^\circ.
$$

### Example 7 — Apply the Quadrant IV formula in degrees

Find the reference angle for $\theta=315^\circ$.

**Solution.** The angle is in Quadrant IV, so subtract it from a full turn:

$$
\alpha=360^\circ-315^\circ=45^\circ.
$$

## 3. The 30°–60°–90° triangle

The first exact-value triangle comes from cutting an equilateral triangle in half. Begin with an equilateral triangle of side length $2$. Its three angles are $60^\circ$. An altitude from one vertex bisects the opposite side and creates two congruent right triangles. Each right triangle has:

- hypotenuse $2$;
- shorter leg $1$, opposite the $30^\circ$ angle;
- longer leg $\sqrt{3}$, opposite the $60^\circ$ angle.

Therefore, the side-length ratio is

$$
1:\sqrt{3}:2.
$$

For any 30°–60°–90° triangle, if the shorter leg is $a$, then the longer leg is $a\sqrt{3}$ and the hypotenuse is $2a$. These ratios are exact and do not depend on the triangle's size.

<img src="figures/figure_04_3_thirty_sixty_ninety_triangle.svg" />

*Figure 4.3. Halving an equilateral triangle produces the exact side ratio 1 to square root of 3 to 2.*

### Example 8 — State the exact side ratio

A 30°–60°–90° triangle has a shorter leg of length $1$. Find its longer leg and hypotenuse.

**Solution.** The fixed side ratio is $1:\sqrt{3}:2$. Thus the longer leg is $\sqrt{3}$ and the hypotenuse is $2$.

### Example 9 — Scale the triangle from its hypotenuse

A 30°–60°–90° triangle has hypotenuse $10$ cm. Find both legs.

**Solution.** The hypotenuse is twice the shorter leg, so the shorter leg is $5$ cm. The longer leg is $5\sqrt{3}$ cm.

### Example 10 — Scale the triangle from its shorter leg

The shorter leg of a 30°–60°–90° triangle is $7$ m. Find the longer leg and hypotenuse.

**Solution.** Multiply the shorter leg by $\sqrt{3}$ to get the longer leg, and by $2$ to get the hypotenuse:

$$
\text{longer leg}=7\sqrt{3}\text{ m},\qquad
\text{hypotenuse}=14\text{ m}.
$$

### Example 11 — Work backward from the longer leg

The longer leg of a 30°–60°–90° triangle is $12$ cm. Find the shorter leg and hypotenuse.

**Solution.** If the shorter leg is $a$, then $a\sqrt{3}=12$. Hence $a=\frac{12}{\sqrt{3}}=4\sqrt{3}$. The hypotenuse is $2a=8\sqrt{3}$ cm.

## 4. The 45°–45°–90° triangle

A 45°–45°–90° triangle is an isosceles right triangle. Its two legs are equal. If each leg has length $1$, the Pythagorean theorem gives the hypotenuse:

$$
1^2+1^2=c^2
\quad\Longrightarrow\quad
c=\sqrt{2}.
$$

The exact side-length ratio is therefore

$$
1:1:\sqrt{2}.
$$

If each leg has length $a$, the hypotenuse is $a\sqrt{2}$. Conversely, if the hypotenuse is $h$, each leg is $h/\sqrt{2}=h\sqrt{2}/2$.

<img src="figures/figure_04_4_fortyfive_fortyfive_ninety_triangle.svg" />

*Figure 4.4. Equal legs in a 45°–45°–90° triangle produce a hypotenuse of square root of 2 times either leg.*

### Example 12 — Find the hypotenuse

Each leg of a 45°–45°–90° triangle is $9$ cm. Find the hypotenuse.

**Solution.** Multiply a leg by $\sqrt{2}$:

$$
c=9\sqrt{2}\text{ cm}.
$$

### Example 13 — Find the legs from the hypotenuse

The hypotenuse of a 45°–45°–90° triangle is $10$ m. Find each leg.

**Solution.** Divide the hypotenuse by $\sqrt{2}$:

$$
a=\frac{10}{\sqrt{2}}=5\sqrt{2}\text{ m}.
$$

### Example 14 — Find a square's diagonal

A square has side length $6$ cm. Find the exact length of its diagonal.

**Solution.** The diagonal forms a 45°–45°–90° triangle with the two sides of the square as legs. Thus

$$
d=6\sqrt{2}\text{ cm}.
$$

## 5. Exact sine and cosine values in the first quadrant

The two special triangles provide the exact coordinates of the standard first-quadrant points on the unit circle. The endpoint values at $0$ and $\frac{\pi}{2}$ come directly from the axis coordinates established in Chapter 03. For a terminal point $P=(x,y)$ on the unit circle, Chapter 03 defined $\cos\theta=x$ and $\sin\theta=y$. The special triangles therefore give the interior first-quadrant values below without a decimal approximation.

| Angle | Radian measure | $\sin\theta$ | $\cos\theta$ |
|---:|---:|---:|---:|
| $0^\circ$ | $0$ | $0$ | $1$ |
| $30^\circ$ | $\frac{\pi}{6}$ | $\frac12$ | $\frac{\sqrt3}{2}$ |
| $45^\circ$ | $\frac{\pi}{4}$ | $\frac{\sqrt2}{2}$ | $\frac{\sqrt2}{2}$ |
| $60^\circ$ | $\frac{\pi}{3}$ | $\frac{\sqrt3}{2}$ | $\frac12$ |
| $90^\circ$ | $\frac{\pi}{2}$ | $1$ | $0$ |

As the first-quadrant angle increases from $0$ to $\frac{\pi}{2}$, the terminal point moves from $(1,0)$ to $(0,1)$. The horizontal coordinate decreases while the vertical coordinate increases. This coordinate interpretation is a useful check on the table.

<img src="figures/figure_04_5_first_quadrant_special_angles.svg" />

*Figure 4.5. The 30°, 45°, and 60° rays mark the exact first-quadrant coordinates on the unit circle.*

### Example 15 — Evaluate sine at 30 degrees

Find $\sin\frac{\pi}{6}$ exactly.

**Solution.** The side opposite $30^\circ$ is half the hypotenuse, so

$$
\sin\frac{\pi}{6}=\frac12.
$$

### Example 16 — Evaluate cosine at 60 degrees

Find $\cos\frac{\pi}{3}$ exactly.

**Solution.** The side adjacent to $60^\circ$ is the shorter leg, which is half the hypotenuse:

$$
\cos\frac{\pi}{3}=\frac12.
$$

### Example 17 — Evaluate sine at 45 degrees

Find $\sin\frac{\pi}{4}$ exactly.

**Solution.** In a 45°–45°–90° triangle, the opposite leg is $1$ and the hypotenuse is $\sqrt{2}$, so

$$
\sin\frac{\pi}{4}=\frac{1}{\sqrt{2}}=\frac{\sqrt{2}}{2}.
$$

### Example 18 — Evaluate cosine at 30 degrees

Find $\cos\frac{\pi}{6}$ exactly.

**Solution.** The adjacent leg is $\sqrt{3}$ and the hypotenuse is $2$:

$$
\cos\frac{\pi}{6}=\frac{\sqrt{3}}{2}.
$$

## 6. Exact tangent values and the special-angle table

Tangent is the ratio of sine to cosine wherever cosine is nonzero. Thus, for the special angles,

$$
\tan\theta=\frac{\sin\theta}{\cos\theta}.
$$

Using the exact sine and cosine values gives

| Angle | $\tan\theta$ |
|---:|---:|
| $0^\circ$ | $0$ |
| $30^\circ$ | $\frac{\sqrt3}{3}$ |
| $45^\circ$ | $1$ |
| $60^\circ$ | $\sqrt3$ |
| $90^\circ$ | undefined |

At $90^\circ$, cosine is zero, so the quotient defining tangent has a zero denominator. This is not a large finite number; tangent is undefined there. The same issue occurs at any angle whose terminal side lies on the vertical axis.

<img src="figures/figure_04_6_exact_value_table.svg" />

*Figure 4.6. Exact sine, cosine, and tangent values for the standard first-quadrant angles and the two bounding axis angles.*

### Example 19 — Evaluate tangent at 45 degrees

Find $\tan\frac{\pi}{4}$ exactly.

**Solution.** Sine and cosine are both $\frac{\sqrt{2}}{2}$, so

$$
\tan\frac{\pi}{4}=\frac{\sqrt{2}/2}{\sqrt{2}/2}=1.
$$

### Example 20 — Evaluate tangent at 60 degrees

Find $\tan\frac{\pi}{3}$ exactly.

**Solution.**

$$
\tan\frac{\pi}{3}=\frac{\sqrt{3}/2}{1/2}=\sqrt{3}.
$$

### Example 21 — Evaluate tangent at 30 degrees

Find $\tan\frac{\pi}{6}$ exactly.

**Solution.**

$$
\tan\frac{\pi}{6}=\frac{1/2}{\sqrt{3}/2}=\frac{1}{\sqrt{3}}=\frac{\sqrt{3}}{3}.
$$

### Example 22 — Evaluate a bounding-axis value

Find $\sin\frac{\pi}{2}$ and $\cos\frac{\pi}{2}$.

**Solution.** The terminal point at $\frac{\pi}{2}$ is $(0,1)$. Therefore

$$
\sin\frac{\pi}{2}=1,\qquad \cos\frac{\pi}{2}=0.
$$

### Example 23 — Explain why tangent is undefined at 90 degrees

Why is $\tan\frac{\pi}{2}$ undefined?

**Solution.** Its denominator is cosine, and $\cos\frac{\pi}{2}=0$. Division by zero is undefined, so tangent has no value at this angle.

## 7. Signs in the four quadrants

The reference angle determines the magnitude of the trigonometric value, but the quadrant determines its sign. The signs follow directly from the unit-circle coordinates:

- In Quadrant I, both $x$ and $y$ are positive, so sine, cosine, and tangent are positive.
- In Quadrant II, $x$ is negative and $y$ is positive, so cosine is negative while sine is positive; tangent is negative.
- In Quadrant III, both coordinates are negative, so sine and cosine are negative while tangent is positive.
- In Quadrant IV, $x$ is positive and $y$ is negative, so cosine is positive, sine is negative, and tangent is negative.

<img src="figures/figure_04_7_signs_by_quadrant.svg" />

*Figure 4.7. The signs of sine, cosine, and tangent are determined by the coordinate signs in each quadrant.*

A reliable evaluation method is therefore: locate the angle, find its reference angle, evaluate the first-quadrant special-angle value, and then apply the sign from the original quadrant. For tangent, the sign is positive when sine and cosine have the same sign and negative when their signs differ.

### Example 24 — Evaluate sine in Quadrant II

Find $\sin\frac{5\pi}{6}$ exactly.

**Solution.** The reference angle is $\frac{\pi}{6}$. Sine is positive in Quadrant II, so

$$
\sin\frac{5\pi}{6}=+\sin\frac{\pi}{6}=\frac12.
$$

### Example 25 — Evaluate cosine in Quadrant II

Find $\cos\frac{3\pi}{4}$ exactly.

**Solution.** The reference angle is $\frac{\pi}{4}$. Cosine is negative in Quadrant II:

$$
\cos\frac{3\pi}{4}=-\cos\frac{\pi}{4}=-\frac{\sqrt{2}}{2}.
$$

### Example 26 — Evaluate tangent in Quadrant IV

Find $\tan\frac{5\pi}{3}$ exactly.

**Solution.** The reference angle is $\frac{\pi}{3}$. Tangent is negative in Quadrant IV:

$$
\tan\frac{5\pi}{3}=-\tan\frac{\pi}{3}=-\sqrt{3}.
$$

### Example 27 — Evaluate sine in Quadrant III

Find $\sin\frac{4\pi}{3}$ exactly.

**Solution.** The reference angle is $\frac{\pi}{3}$. Sine is negative in Quadrant III:

$$
\sin\frac{4\pi}{3}=-\sin\frac{\pi}{3}=-\frac{\sqrt{3}}{2}.
$$

## 8. Exact values for angles in degree measure

The same special-angle relationships work in degrees. Match each degree measure with its radian equivalent, determine the quadrant, and use the same reference-angle and sign process. Degree notation does not change the exact value.

The four quadrants can be compared using the same $30^\circ$ reference angle. The corresponding angles are $30^\circ$, $150^\circ$, $210^\circ$, and $330^\circ$. Their terminal points have coordinate pairs with the same absolute values and the signs required by their quadrants.

<img src="figures/figure_04_8_same_reference_angle_four_quadrants.svg" />

*Figure 4.8. Each full angle is measured counterclockwise from the positive x-axis; the common 30° reference angle is retained in the formulas only.*

### Example 28 — Evaluate cosine at 150 degrees

Find $\cos150^\circ$ exactly.

**Solution.** The reference angle is $30^\circ$. Cosine is negative in Quadrant II:

$$
\cos150^\circ=-\cos30^\circ=-\frac{\sqrt{3}}{2}.
$$

### Example 29 — Evaluate tangent at 315 degrees

Find $\tan315^\circ$ exactly.

**Solution.** The reference angle is $45^\circ$. Tangent is negative in Quadrant IV:

$$
\tan315^\circ=-\tan45^\circ=-1.
$$

### Example 30 — Evaluate sine at 240 degrees

Find $\sin240^\circ$ exactly.

**Solution.** The reference angle is $240^\circ-180^\circ=60^\circ$. Sine is negative in Quadrant III:

$$
\sin240^\circ=-\sin60^\circ=-\frac{\sqrt{3}}{2}.
$$

## 9. Negative angles and angles beyond one revolution

An angle outside $[0,2\pi)$ must first be replaced by a coterminal angle in that interval. Add or subtract an integer multiple of $2\pi$ (or $360^\circ$) until the representative lies in the standard interval. Then identify the quadrant, find the reference angle, and apply the sign.

This reduction does not change the terminal side or the trigonometric value. It only replaces a complicated rotation count with an equivalent angle that is easier to locate. Keep the original angle in the final expression when the question asks for its trigonometric value.

<img src="figures/figure_04_9_angle_reduction_workflow.svg" />

*Figure 4.9. Reduce an angle to one revolution, locate its quadrant, find the reference angle, and then determine the exact value and sign.*

### Example 31 — Evaluate an angle beyond one revolution

Find $\sin\frac{13\pi}{6}$ exactly.

**Solution.** Subtract one full turn:

$$
\frac{13\pi}{6}-2\pi=\frac{13\pi}{6}-\frac{12\pi}{6}=\frac{\pi}{6}.
$$

The angles are coterminal, so their sine values are equal:

$$
\sin\frac{13\pi}{6}=\sin\frac{\pi}{6}=\frac12.
$$

### Example 32 — Evaluate a negative angle

Find $\cos\left(-\frac{\pi}{4}\right)$ exactly.

**Solution.** Add $2\pi$ to obtain a coterminal angle in the standard interval:

$$
-\frac{\pi}{4}+2\pi=\frac{7\pi}{4}.
$$

This angle is in Quadrant IV, has reference angle $\frac{\pi}{4}$, and cosine is positive there:

$$
\cos\left(-\frac{\pi}{4}\right)=\cos\frac{7\pi}{4}=\frac{\sqrt{2}}{2}.
$$

## 10. Strategy summary and common errors

For an exact trigonometric value, use this sequence:

1. Convert to a consistent angle unit if necessary.
2. Reduce the angle to a coterminal angle in $[0,2\pi)$ or $[0^\circ,360^\circ)$.
3. Identify its quadrant, or recognize that it is quadrantal.
4. Find the acute reference angle using the correct quadrant formula.
5. Read the exact first-quadrant magnitude from the special-angle triangles or table.
6. Apply the sign of the original quadrant.
7. For tangent, check that cosine is not zero.

Common errors include subtracting from the wrong axis; using $\pi-\theta$ in Quadrant III; forgetting the negative sign for sine in Quadrants III and IV or for cosine in Quadrants II and III; confusing $\frac{\sqrt{3}}{3}$ with $\sqrt{3}$ for tangent at $30^\circ$ and $60^\circ$; and assigning an acute reference angle to an angle that lies on an axis. Keep the exact radicals and fractions until the problem explicitly asks for a decimal approximation.

## Chapter summary

- A reference angle is the positive acute angle between a nonquadrantal terminal side and the $x$-axis.
- For angles in $[0,2\pi)$, the reference-angle formulas are $\theta$, $\pi-\theta$, $\theta-\pi$, and $2\pi-\theta$ in Quadrants I–IV.
- The 30°–60°–90° side ratio is $1:\sqrt{3}:2$.
- The 45°–45°–90° side ratio is $1:1:\sqrt{2}$.
- The exact special-angle values follow from these two triangles and the unit-circle coordinate definitions.
- The reference angle determines the magnitude; the quadrant determines the sign.
- Reduce negative angles and angles greater than one revolution to coterminal angles before locating the reference angle.
- An angle on a coordinate axis is quadrantal and has no acute reference angle.
- Tangent is undefined when cosine is zero, including at the vertical-axis angles.

---

## Exercises

Give exact answers. Use radicals and fractions rather than decimal approximations. For each nonquadrantal angle, state its quadrant and reference angle before evaluating the trigonometric function.

1. Find the reference angle for $\frac{7\pi}{6}$.
2. Find the reference angle for $\frac{5\pi}{4}$.
3. Find the reference angle for $\frac{11\pi}{6}$.
4. Find the reference angle for $135^\circ$.
5. Find the reference angle for $240^\circ$.
6. Find the reference angle for $300^\circ$.
7. Write the reference-angle formula for Quadrant II.
8. Write the reference-angle formula for Quadrant III.
9. Write the reference-angle formula for Quadrant IV.
10. A 30°–60°–90° triangle has hypotenuse $14$. Find its shorter and longer legs.
11. A 30°–60°–90° triangle has shorter leg $9$. Find its longer leg and hypotenuse.
12. A 30°–60°–90° triangle has longer leg $12$. Find its shorter leg and hypotenuse.
13. Each leg of a 45°–45°–90° triangle is $6$. Find the hypotenuse.
14. A 45°–45°–90° triangle has hypotenuse $10$. Find each leg.
15. A square has side length $3$. Find its diagonal.
16. Evaluate $\sin\frac{\pi}{6}$ exactly.
17. Evaluate $\cos\frac{\pi}{3}$ exactly.
18. Evaluate $\tan\frac{\pi}{4}$ exactly.
19. Evaluate $\sin\frac{\pi}{3}$ exactly.
20. Evaluate $\cos\frac{\pi}{4}$ exactly.
21. Evaluate $\tan\frac{\pi}{6}$ exactly.
22. State whether $\tan\frac{\pi}{2}$ is defined and explain why.
23. Evaluate $\sin\frac{5\pi}{6}$ exactly.
24. Evaluate $\cos\frac{3\pi}{4}$ exactly.
25. Evaluate $\tan\frac{5\pi}{4}$ exactly.
26. Evaluate $\sin\frac{11\pi}{6}$ exactly.
27. Evaluate $\cos210^\circ$ exactly.
28. Evaluate $\tan315^\circ$ exactly.
29. Evaluate $\sin\left(-\frac{\pi}{6}\right)$ exactly.
30. Evaluate $\cos\frac{7\pi}{4}$ exactly.
31. Evaluate $\sin\frac{17\pi}{6}$ exactly.
32. Evaluate $\cos\left(-\frac{3\pi}{4}\right)$ exactly.

## Selected answers

1. $\frac{\pi}{6}$ (Quadrant III).
2. $\frac{\pi}{4}$ (Quadrant III).
3. $\frac{\pi}{6}$ (Quadrant IV).
4. $45^\circ$ (Quadrant II).
5. $60^\circ$ (Quadrant III).
6. $60^\circ$ (Quadrant IV).
7. $\alpha=\pi-\theta$.
8. $\alpha=\theta-\pi$.
9. $\alpha=2\pi-\theta$.
10. Shorter leg $7$; longer leg $7\sqrt{3}$.
11. Longer leg $9\sqrt{3}$; hypotenuse $18$.
12. Shorter leg $4\sqrt{3}$; hypotenuse $8\sqrt{3}$.
13. $6\sqrt{2}$.
14. Each leg is $5\sqrt{2}$.
15. $3\sqrt{2}$.
16. $\frac12$.
17. $\frac12$.
18. $1$.
19. $\frac{\sqrt{3}}{2}$.
20. $\frac{\sqrt{2}}{2}$.
21. $\frac{\sqrt{3}}{3}$.
22. Undefined, because $\cos\frac{\pi}{2}=0$ and tangent divides by cosine.
23. $\frac12$.
24. $-\frac{\sqrt{2}}{2}$.
25. $1$.
26. $-\frac12$.
27. $-\frac{\sqrt{3}}{2}$.
28. $-1$.
29. $-\frac12$.
30. $\frac{\sqrt{2}}{2}$.
31. $\frac12$.
32. $-\frac{\sqrt{2}}{2}$.
