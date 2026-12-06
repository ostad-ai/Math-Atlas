# Chapter 02 — Trigonometric Ratios in Right Triangles

## Learning objectives

By the end of this chapter, you should be able to:

- Identify the hypotenuse, opposite side, and adjacent side relative to a chosen acute angle.
- Define and interpret sine, cosine, and tangent in a right triangle.
- Select a trigonometric ratio from the sides known and the side sought.
- Find missing side lengths using trigonometric ratios and the Pythagorean theorem.
- Find an acute angle using an inverse trigonometric function.
- Solve a right triangle when sufficient information is given.
- Model angles of elevation and depression in straightforward applications.

## 1. Right triangles and the reference angle

A **right triangle** has one angle equal to $90^\circ$. The side opposite that right angle is the **hypotenuse**; it is always the longest side. The two remaining sides are called the **legs**.

To define the trigonometric ratios, choose one of the two acute angles as the **reference angle**. Relative to that angle:

- The **opposite side** is the leg across from the reference angle.
- The **adjacent side** is the leg that touches the reference angle and is not the hypotenuse.
- The **hypotenuse** is across from the right angle and does not depend on which acute angle is selected.

<img src="figures/figure_02_1_right_triangle_side_names.svg" />

*Figure 2.1. The hypotenuse is opposite the right angle; the other two side names are defined relative to the selected acute angle.*

The words “opposite” and “adjacent” are relational. In the same triangle, a leg that is opposite one acute angle is adjacent to the other. The hypotenuse never changes. Figure 2.2 compares the two choices.

<img src="figures/figure_02_2_relative_side_names.svg" />

*Figure 2.2. The two legs exchange the roles of opposite and adjacent when the reference angle changes.*

### Example 1 — Identify the sides

In right triangle $ABC$, the right angle is at $B$. Relative to angle $A$, identify the hypotenuse, opposite side, and adjacent side.

**Solution.** The hypotenuse is $AC$, because it is opposite the right angle at $B$. The side opposite angle $A$ is $BC$. The remaining leg, $AB$, is adjacent to angle $A$.

### Example 2 — Change the reference angle

Use the same triangle. Identify the opposite and adjacent sides relative to angle $C$.

**Solution.** The hypotenuse remains $AC$. Relative to angle $C$, side $AB$ is opposite and side $BC$ is adjacent. The two legs have exchanged roles.

### Example 3 — Locate the hypotenuse first

A right triangle has side lengths 6, 8, and 10. Which side is the hypotenuse, and why?

**Solution.** The side of length 10 is the hypotenuse. It is opposite the right angle and is the longest side. The other two sides are the legs.

## 2. The three basic trigonometric ratios

For an acute angle $\theta$ in a right triangle, the three basic trigonometric ratios are defined by

$$
\sin\theta=\frac{\text{opposite}}{\text{hypotenuse}},\qquad
\cos\theta=\frac{\text{adjacent}}{\text{hypotenuse}},\qquad
\tan\theta=\frac{\text{opposite}}{\text{adjacent}}.
$$

A common memory aid is **SOH–CAH–TOA**:

- **SOH:** Sine = Opposite / Hypotenuse.
- **CAH:** Cosine = Adjacent / Hypotenuse.
- **TOA:** Tangent = Opposite / Adjacent.

<img src="figures/figure_02_3_soh_cah_toa.svg" />

*Figure 2.3. SOH–CAH–TOA matches each trigonometric ratio to its defining pair of sides.*

All three ratios use the same selected acute angle. Side lengths are positive, so the ratios in this chapter are positive. Since the hypotenuse is longer than either leg, sine and cosine of an acute angle lie between 0 and 1. Tangent can be less than, equal to, or greater than 1.

### Example 4 — Find all three ratios

A right triangle has, relative to angle $\theta$, opposite side 7, adjacent side 24, and hypotenuse 25. Find $\sin\theta$, $\cos\theta$, and $\tan\theta$.

**Solution.** Substitute the side lengths into the definitions:

$$
\sin\theta=\frac{7}{25},\qquad
\cos\theta=\frac{24}{25},\qquad
\tan\theta=\frac{7}{24}.
$$

### Example 5 — Find sine from two side lengths

Relative to an acute angle $\alpha$, the opposite side is 9 cm and the hypotenuse is 15 cm. Find $\sin\alpha$.

**Solution.** Sine uses opposite over hypotenuse:

$$
\sin\alpha=\frac{9}{15}=\frac35.
$$

### Example 6 — Find cosine from a diagram description

The adjacent side to angle $\beta$ is 8 m and the hypotenuse is 17 m. Find $\cos\beta$.

**Solution.** Cosine uses adjacent over hypotenuse:

$$
\cos\beta=\frac{8}{17}.
$$

### Example 7 — Find tangent

The opposite and adjacent sides to angle $\theta$ are 11 and 6, respectively. Find $\tan\theta$.

**Solution.**

$$
\tan\theta=\frac{11}{6}.
$$

### Example 8 — Choose the ratio from the side pair

Relative to angle $A$, a problem gives the adjacent side and hypotenuse and asks for the angle's cosine. Which ratio should be used?

**Solution.** Use cosine, because $\cos A$ is adjacent divided by hypotenuse. The selected angle determines which leg is adjacent.

## 3. Choosing a ratio before calculating

A reliable method is to mark the reference angle, label the three sides relative to it, and then compare the known and unknown sides:

- If the opposite side and hypotenuse are involved, use sine.
- If the adjacent side and hypotenuse are involved, use cosine.
- If the opposite side and adjacent side are involved, use tangent.

Do not choose a ratio merely because a side is horizontal or vertical in the drawing. Its role depends on the reference angle, not on the page orientation.

### Example 9 — Decide whether to use sine, cosine, or tangent

A right triangle has an acute angle of $38^\circ$. The hypotenuse is 12 cm, and the side opposite the angle is unknown. Which ratio should be used, and what equation results?

**Solution.** The known side is the hypotenuse and the unknown side is opposite, so use sine:

$$
\sin38^\circ=\frac{x}{12}.
$$

Figure 2.4 illustrates the sine setup. The angle must be matched with the correct side pair before the equation is solved.

<img src="figures/figure_02_4_using_sine_to_find_a_side.svg" />

*Figure 2.4. The opposite side is found from a known hypotenuse and acute angle by multiplying the hypotenuse by the sine of the angle.*

### Example 10 — Use cosine for an adjacent side

An acute angle is $41^\circ$ and the hypotenuse is 20 m. Find the adjacent side $x$.

**Solution.** Cosine relates adjacent side to hypotenuse:

$$
\cos41^\circ=\frac{x}{20},\qquad
x=20\cos41^\circ\approx15.09\text{ m}.
$$

### Example 11 — Use tangent for two legs

An acute angle is $28^\circ$ and the adjacent leg is 18 cm. Find the opposite leg $x$.

**Solution.** Tangent relates opposite and adjacent legs:

$$
\tan28^\circ=\frac{x}{18},\qquad
x=18\tan28^\circ\approx9.57\text{ cm}.
$$

Figure 2.5 uses the same relationship in a height-and-distance model. The angle is measured from the horizontal, so the vertical height is opposite and the ground distance is adjacent.

<img src="figures/figure_02_5_tangent_height_distance.svg" />

*Figure 2.5. Tangent relates the vertical height to the horizontal distance in a right-triangle model.*

### Example 12 — Find a hypotenuse using sine

The side opposite an angle of $63^\circ$ is 11 cm. Find the hypotenuse $h$.

**Solution.**

$$
\sin63^\circ=\frac{11}{h}
\quad\Longrightarrow\quad
h=\frac{11}{\sin63^\circ}\approx12.35\text{ cm}.
$$

### Example 13 — Find an adjacent leg using tangent

The opposite leg is 8 m and the acute angle is $34^\circ$. Find the adjacent leg $a$.

**Solution.**

$$
\tan34^\circ=\frac{8}{a}
\quad\Longrightarrow\quad
a=\frac{8}{\tan34^\circ}\approx11.86\text{ m}.
$$

### Example 14 — Find a hypotenuse using cosine

The adjacent leg is 9 cm and the acute angle is $52^\circ$. Find the hypotenuse $h$.

**Solution.**

$$
\cos52^\circ=\frac{9}{h}
\quad\Longrightarrow\quad
h=\frac{9}{\cos52^\circ}\approx14.62\text{ cm}.
$$

## 4. The Pythagorean theorem as a companion tool

Trigonometric ratios relate two side lengths to an acute angle. The **Pythagorean theorem** relates all three side lengths of a right triangle:

$$
a^2+b^2=c^2,
$$

where $a$ and $b$ are the legs and $c$ is the hypotenuse. Use this theorem when two sides are known and the third side is needed. It is often efficient to combine it with a trigonometric ratio: first find a missing side with one method, then find an angle or another side with the other.

<img src="figures/figure_02_6_pythagorean_theorem.svg" />

*Figure 2.6. The Pythagorean theorem finds a missing hypotenuse from the two legs of a right triangle.*

### Example 15 — Find a missing hypotenuse

The legs of a right triangle are 5 cm and 12 cm. Find the hypotenuse.

**Solution.**

$$
c^2=5^2+12^2=25+144=169,
\qquad c=13\text{ cm}.
$$

### Example 16 — Find a missing leg

The hypotenuse is 17 m and one leg is 8 m. Find the other leg $b$.

**Solution.**

$$
b^2=17^2-8^2=289-64=225,
\qquad b=15\text{ m}.
$$

### Example 17 — Use Pythagoras before a ratio

A right triangle has legs 9 and 12. Find the sine of the acute angle opposite the leg of length 9.

**Solution.** First find the hypotenuse:

$$
c=\sqrt{9^2+12^2}=\sqrt{225}=15.
$$

Then use opposite over hypotenuse:

$$
\sin\theta=\frac{9}{15}=\frac35.
$$

## 5. Finding an acute angle: inverse trigonometric functions

If a side ratio is known and the acute angle is unknown, use an **inverse trigonometric function**. The inverse functions undo sine, cosine, and tangent on their acute-angle domains:

$$
\theta=\sin^{-1}(r),\qquad
\theta=\cos^{-1}(r),\qquad
\theta=\tan^{-1}(r),
$$

where $r$ is the corresponding side ratio. The notation $\sin^{-1}$ means inverse sine, not the reciprocal $1/\sin$. Some calculators display inverse sine as `asin` or `arcsin`.

<img src="figures/figure_02_7_inverse_sine_angle.svg" />

*Figure 2.7. Inverse sine recovers an acute angle from the ratio of the opposite side to the hypotenuse.*

### Example 18 — Find an angle using inverse sine

The opposite side is 7 and the hypotenuse is 12. Find the acute angle $\theta$ to the nearest tenth of a degree.

**Solution.**

$$
\sin\theta=\frac{7}{12}
\quad\Longrightarrow\quad
\theta=\sin^{-1}\left(\frac{7}{12}\right)\approx35.7^\circ.
$$

### Example 19 — Find an angle using inverse cosine

The adjacent side is 9 and the hypotenuse is 15. Find the acute angle $\alpha$.

**Solution.**

$$
\cos\alpha=\frac{9}{15}=0.6
\quad\Longrightarrow\quad
\alpha=\cos^{-1}(0.6)\approx53.1^\circ.
$$

### Example 20 — Find an angle using inverse tangent

The opposite leg is 6 and the adjacent leg is 9. Find the acute angle $\beta$.

**Solution.**

$$
\tan\beta=\frac69=\frac23
\quad\Longrightarrow\quad
\beta=\tan^{-1}\left(\frac23\right)\approx33.7^\circ.
$$

### Example 21 — Check the complementary angle

One acute angle in a right triangle is $36.8^\circ$. Find the other acute angle.

**Solution.** The two acute angles are complementary:

$$
90^\circ-36.8^\circ=53.2^\circ.
$$

The small difference from a separately rounded inverse-trigonometric calculation may be due to rounding.

## 6. Solving a complete right triangle

To **solve a right triangle** means to find all its missing side lengths and angle measures. The right angle is already known, and the other two angles add to $90^\circ$. A complete solution typically uses:

1. The Pythagorean theorem if two side lengths are known.
2. A trigonometric ratio if one acute angle and one side are known.
3. An inverse trigonometric function if two side lengths are known and an acute angle is required.
4. The complementary-angle relationship to find the final acute angle.

Keep exact values during the calculation and round only at the end, unless the question specifies another precision.

### Example 22 — Solve the triangle from one angle and the hypotenuse

A right triangle has hypotenuse 14 cm and acute angle $37^\circ$. Find both legs and the other acute angle.

**Solution.** Relative to the given angle,

$$
\text{opposite}=14\sin37^\circ\approx8.43\text{ cm},
$$

$$
\text{adjacent}=14\cos37^\circ\approx11.18\text{ cm}.
$$

The remaining acute angle is

$$
90^\circ-37^\circ=53^\circ.
$$

### Example 23 — Solve the triangle from two legs

The legs are 6 cm and 9 cm. Find the hypotenuse and both acute angles.

**Solution.** The hypotenuse is

$$
c=\sqrt{6^2+9^2}=\sqrt{117}=3\sqrt{13}\approx10.82\text{ cm}.
$$

For the angle opposite the shorter leg,

$$
\theta=\tan^{-1}\left(\frac69\right)\approx33.7^\circ.
$$

The other acute angle is approximately $56.3^\circ$.

### Example 24 — Solve the triangle from a leg and an acute angle

A right triangle has an adjacent leg of 10 m and an acute angle of $42^\circ$. Find the opposite leg, the hypotenuse, and the other acute angle.

**Solution.**

$$
\text{opposite}=10\tan42^\circ\approx9.00\text{ m},
$$

$$
\text{hypotenuse}=\frac{10}{\cos42^\circ}\approx13.46\text{ m}.
$$

The remaining acute angle is $48^\circ$.

## 7. Angles of elevation and depression

A line of sight is the straight line from an observer to the object being viewed. A horizontal reference line passes through the observer and is parallel to level ground.

- An **angle of elevation** is measured upward from the horizontal line of sight to an object above the observer.
- An **angle of depression** is measured downward from the horizontal line of sight to an object below the observer.

These are not measured from the vertical. In a right-triangle model, the horizontal distance and vertical height form the legs, while the line of sight is the hypotenuse. Parallel horizontal lines also explain why an angle of depression equals the corresponding angle of elevation at the target.

<img src="figures/figure_02_8_angle_of_elevation.svg" />

*Figure 2.8. An angle of elevation is measured upward from the observer's horizontal line of sight.*

<img src="figures/figure_02_9_angle_of_depression.svg" />

*Figure 2.9. An angle of depression is measured downward from the observer's horizontal line of sight.*

### Example 25 — Find the height of a tower

A person stands 40 m from the base of a tower. The angle of elevation from the person's eye level to the top is $25^\circ$. Find the height above eye level.

**Solution.** The height is opposite the angle and the ground distance is adjacent, so use tangent:

$$
\tan25^\circ=\frac{h}{40}
\quad\Longrightarrow\quad
h=40\tan25^\circ\approx18.7\text{ m}.
$$

### Example 26 — Find the horizontal distance from an angle of depression

A lookout point is 30 m above level ground. The angle of depression to a point on the ground is $18^\circ$. Find the horizontal distance $d$ from the point directly below the lookout to the target.

**Solution.** The vertical height is opposite the corresponding angle of elevation, and the horizontal distance is adjacent:

$$
\tan18^\circ=\frac{30}{d}
\quad\Longrightarrow\quad
d=\frac{30}{\tan18^\circ}\approx92.3\text{ m}.
$$

### Example 27 — Find the length of a ladder

A 13-ft ladder rests against a vertical wall. Its foot is 5 ft from the wall. How high up the wall does it reach?

**Solution.** The ladder is the hypotenuse. If $h$ is the vertical height,

$$
h^2+5^2=13^2
\quad\Longrightarrow\quad
h=\sqrt{169-25}=12\text{ ft}.
$$

### Example 28 — Include the observer's eye height

An observer's eyes are 1.6 m above the ground. The horizontal distance to a building is 24 m, and the angle of elevation from eye level to the top is $32^\circ$. Find the building height.

**Solution.** First find the height above eye level:

$$
h=24\tan32^\circ\approx15.0\text{ m}.
$$

Add the observer's eye height:

$$
H=15.0+1.6\approx16.6\text{ m}.
$$

## 8. Calculator settings, rounding, and reasonableness

A calculator must interpret the angle using the correct unit. If the problem gives $35^\circ$, use **degree mode**. If the angle is given in radians, use **radian mode**. The result can be dramatically wrong if the calculator is in the wrong mode.

Use these checks:

- A hypotenuse must be longer than either leg.
- For an acute angle, sine and cosine are between 0 and 1; tangent is positive.
- The two acute angles in a right triangle must add to $90^\circ$.
- The sum of the squares of the legs must equal the square of the hypotenuse.
- A computed height should fit the situation and be positive.
- Keep full calculator precision until the final line, then round to the requested place.

### Example 29 — Detect an impossible result

A calculator gives a hypotenuse of 8 cm when one leg is 10 cm. Explain why this cannot be correct.

**Solution.** The hypotenuse is the longest side of a right triangle. It cannot be shorter than a leg. Recheck the side labels, ratio, and calculator input.

### Example 30 — Detect a calculator mode error

A student evaluates $\sin30^\circ$ but obtains approximately $-0.988$. What should be checked first?

**Solution.** Check the calculator's angle mode. In degree mode the value is $0.5$. The displayed value is consistent with entering 30 while the calculator interprets it as radians.

## 9. Strategy summary and common errors

For each problem, mark the right angle and the chosen acute angle before naming any side. Write a short side-role table, select SOH, CAH, or TOA, substitute the known values, and solve algebraically. If the unknown is an angle, use the matching inverse function. For an application, translate the wording into a right-triangle sketch before calculating.

Common errors include calling the hypotenuse “adjacent” because it touches the angle; failing to change opposite/adjacent when the reference angle changes; using tangent with the hypotenuse; using an ordinary trigonometric function when an inverse function is required; measuring elevation from the vertical; and rounding too early.

### Example 31 — Explain why tangent is not the correct ratio

A right triangle has a known opposite leg and hypotenuse. A student writes $\tan\theta=\text{opposite}/\text{hypotenuse}$. Correct the statement.

**Solution.** The student has written the sine ratio, not tangent. The correct statements are

$$
\sin\theta=\frac{\text{opposite}}{\text{hypotenuse}},\qquad
\tan\theta=\frac{\text{opposite}}{\text{adjacent}}.
$$

### Example 32 — Explain why the reference angle must be marked

Why can the same leg be called opposite in one ratio calculation and adjacent in another calculation for the same right triangle?

**Solution.** “Opposite” and “adjacent” are relative to the selected acute angle. Switching to the other acute angle swaps the two legs' roles; the hypotenuse remains unchanged.

## 10. Chapter summary

- The hypotenuse is opposite the right angle and is always the longest side.
- Opposite and adjacent are named relative to a selected acute reference angle.
- Sine is opposite over hypotenuse; cosine is adjacent over hypotenuse; tangent is opposite over adjacent.
- SOH–CAH–TOA is a memory aid for matching each ratio to its two sides.
- Use the Pythagorean theorem, $a^2+b^2=c^2$, to relate the three side lengths.
- Use sine, cosine, or tangent to find a missing side when an acute angle and another side are known.
- Use inverse sine, inverse cosine, or inverse tangent to find an acute angle from the corresponding side ratio.
- The two acute angles in a right triangle are complementary.
- An angle of elevation is measured upward from a horizontal line; an angle of depression is measured downward from a horizontal line.
- Calculator angle mode must match the unit supplied in the problem. Keep precision until the final rounding step.

---

## Exercises

Unless otherwise stated, angles are acute and all triangles are right triangles. Give exact ratios where possible and round decimal results to the nearest tenth when an approximation is requested. State the reference angle used in every trigonometric ratio calculation.

1. In right triangle $ABC$, the right angle is at $C$. Identify the hypotenuse and the two legs.
2. In the same triangle, name the opposite and adjacent sides relative to angle $A$.
3. A right triangle has legs 9 and 12 and hypotenuse 15. Relative to the angle opposite the side of length 9, find sine, cosine, and tangent.
4. Relative to angle $\theta$, the opposite side is 12 and the hypotenuse is 13. Find $\sin\theta$.
5. Relative to angle $\alpha$, the adjacent side is 20 and the hypotenuse is 29. Find $\cos\alpha$.
6. Relative to angle $\beta$, the opposite side is 7 and adjacent side is 24. Find $\tan\beta$.
7. A right triangle has hypotenuse 18 cm and an acute angle of $32^\circ$. Find the side opposite the angle.
8. A right triangle has hypotenuse 25 m and an acute angle of $48^\circ$. Find the adjacent leg.
9. The adjacent leg is 14 cm and the acute angle is $35^\circ$. Find the opposite leg.
10. The opposite leg is 9 m and the acute angle is $27^\circ$. Find the adjacent leg.
11. The adjacent leg is 12 cm and the acute angle is $56^\circ$. Find the hypotenuse.
12. The opposite leg is 10 m and the acute angle is $42^\circ$. Find the hypotenuse.
13. The legs of a right triangle are 7 and 24. Find the hypotenuse.
14. The hypotenuse is 26 and one leg is 10. Find the other leg.
15. Find the acute angle whose opposite and hypotenuse are 5 and 13, respectively.
16. Find the acute angle whose adjacent and hypotenuse are 12 and 13, respectively.
17. Find the acute angle whose opposite and adjacent sides are 8 and 15, respectively.
18. One acute angle is $64^\circ$. Find the other acute angle.
19. A right triangle has hypotenuse 16 cm and acute angle $29^\circ$. Find both legs.
20. The legs of a right triangle are 5 cm and 12 cm. Find the hypotenuse and both acute angles.
21. A ramp is 8 m long and rises at an angle of $12^\circ$ above the horizontal. Find its vertical rise.
22. A support cable runs from the ground to the top of a 9-m pole. The cable makes an angle of $58^\circ$ with the ground. Find the cable length.
23. A person stands 32 m from a building. The angle of elevation to the roof is $37^\circ$. Find the roof height above the person's eye level.
24. A drone is 45 m above level ground. The angle of depression to a marker is $26^\circ$. Find the horizontal distance to the marker.
25. A 15-ft ladder rests against a wall with its foot 9 ft from the wall. Find the height reached.
26. A tree casts a 7.5-m shadow when the angle of elevation of the sun is $41^\circ$. Find the tree's height.
27. From a point 50 m from a tower, the angle of elevation to its top is $33^\circ$. If the observer's eye height is 1.7 m, estimate the total tower height.
28. A ship is observed from a cliff 28 m above sea level. The angle of depression to the ship is $14^\circ$. Find the horizontal distance to the ship.
29. A student says the hypotenuse is the adjacent side because it touches the reference angle. Explain the mistake.
30. A calculator is in radian mode. What angle-mode change is needed before evaluating a trigonometric expression containing $42^\circ$?
31. Explain why inverse sine is needed when the side ratio is known but the acute angle is not.
32. A student uses $\tan\theta=\text{opposite}/\text{hypotenuse}$. Identify the ratio actually written and give the correct tangent definition.

## Selected answers

1. $AB$ is the hypotenuse; $AC$ and $BC$ are the legs.
2. Opposite $A$: $BC$; adjacent to $A$: $AC$.
3. $\sin\theta=3/5$, $\cos\theta=4/5$, $\tan\theta=3/4$.
4. $12/13$.
5. $20/29$.
6. $7/24$.
7. $18\sin32^\circ\approx9.5$ cm.
8. $25\cos48^\circ\approx16.7$ m.
9. $14\tan35^\circ\approx9.8$ cm.
10. $9/\tan27^\circ\approx17.7$ m.
11. $12/\cos56^\circ\approx21.5$ cm.
12. $10/\sin42^\circ\approx14.9$ m.
13. $25$.
14. $24$.
15. $\sin^{-1}(5/13)\approx22.6^\circ$.
16. $\cos^{-1}(12/13)\approx22.6^\circ$.
17. $\tan^{-1}(8/15)\approx28.1^\circ$.
18. $26^\circ$.
19. Opposite $=16\sin29^\circ\approx7.8$ cm; adjacent $=16\cos29^\circ\approx14.0$ cm.
20. Hypotenuse $=13$ cm; acute angles are approximately $22.6^\circ$ and $67.4^\circ$.
21. $8\sin12^\circ\approx1.7$ m.
22. Cable length $=9/\sin58^\circ\approx10.6$ m.
23. $32\tan37^\circ\approx24.1$ m.
24. $45/\tan26^\circ\approx92.3$ m.
25. $\sqrt{15^2-9^2}=12$ ft.
26. $7.5\tan41^\circ\approx6.5$ m.
27. $50\tan33^\circ+1.7\approx34.2$ m.
28. $28/\tan14^\circ\approx112.3$ m.
29. The hypotenuse touches the angle but is excluded from the definition of adjacent; adjacent is the leg next to the reference angle.
30. Switch to degree mode.
31. Inverse sine undoes sine: it returns the acute angle whose sine equals the known opposite-to-hypotenuse ratio.
32. The expression is sine. Tangent is opposite divided by adjacent.
