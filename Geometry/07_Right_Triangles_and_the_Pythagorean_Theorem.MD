# Geometry 07 — Right Triangles and the Pythagorean Theorem

## 1. Introduction

Right triangles connect perpendicular lines, lengths, area, and similarity. The Pythagorean theorem gives an exact relationship among the three side lengths of every right triangle. Its converse lets us recognize right triangles from measurements, while special right triangles provide exact side ratios that are useful in geometric calculations.

This chapter works in the Euclidean plane. Diagrams support the reasoning but do not replace the stated conditions or a proof.

### Learning objectives

By the end of this chapter, you should be able to:

- identify the legs and hypotenuse of a right triangle;
- state, explain, and apply the Pythagorean theorem;
- use the converse to test whether a triangle is right;
- recognize and generate Pythagorean triples;
- solve for a missing side and interpret the positive length;
- apply the theorem to rectangles, isosceles triangles, ladders, ramps, and other distance problems;
- use the exact side ratios of 45°–45°–90° and 30°–60°–90° triangles;
- explain the geometric-mean relationships formed by an altitude to the hypotenuse;
- choose a suitable method and check whether an answer is reasonable.

### Prerequisites and notation

You should know perpendicular lines, angle measure, triangle congruence and similarity, square roots, and the area of a square and triangle. In a right triangle, the two sides that meet at the right angle are the **legs**. The side opposite the right angle is the **hypotenuse** and is always the longest side.

Unless stated otherwise, side lengths are positive and all lengths in one equation use the same unit. The variables $a$ and $b$ denote the legs, and $c$ denotes the hypotenuse.

## 2. Anatomy of a right triangle

A **right triangle** is a triangle with one interior angle measuring $90^\circ$. The two sides forming that angle are its legs. The side opposite that angle is its hypotenuse.

<img src="figures/figure_07_1_right_triangle_anatomy.svg" />

*Figure 7.1. The two legs meet at the right angle; the opposite side is the hypotenuse.*

A triangle cannot have two right angles because its interior angles would already sum to at least $180^\circ$, leaving no positive measure for the third angle. Therefore a right triangle has exactly one right angle and two acute angles whose measures add to $90^\circ$.

### Example 1 — Identify the hypotenuse

In $\triangle RST$, $\angle S=90^\circ$. Which side is the hypotenuse?

**Solution.** The hypotenuse is opposite the right angle, so it is $RT$. The legs are $RS$ and $ST$.

## 3. The Pythagorean theorem

**Pythagorean theorem.** If a right triangle has legs of lengths $a$ and $b$ and hypotenuse of length $c$, then

$$
a^2+b^2=c^2.
$$

The theorem applies only when $a$ and $b$ are the perpendicular legs and $c$ is the hypotenuse. It does not say that the sum of the side lengths equals the hypotenuse; it is the **squares** of the lengths that are related.

<img src="figures/figure_07_2_squares_on_sides.svg" />

*Figure 7.2. The area of the square on the hypotenuse equals the sum of the areas of the squares on the legs.*

The equation can be rearranged to find either leg:

$$
c=\sqrt{a^2+b^2},\qquad a=\sqrt{c^2-b^2},\qquad b=\sqrt{c^2-a^2}.
$$

The square root gives the positive length. A negative value is not a possible side length.

## 4. Why the theorem is true: an area argument

The Pythagorean theorem can be proved by comparing areas. Consider a large square whose side is $a+b$. Place four congruent right triangles with legs $a$ and $b$ in its corners so that the unfilled middle region is a square with side $c$.

The area of the large square is $(a+b)^2$. The four triangles have combined area $4\left(\frac12 ab\right)=2ab$, and the central square has area $c^2$. Therefore

$$
(a+b)^2=2ab+c^2.
$$

Expanding and subtracting $2ab$ from both sides gives

$$
a^2+2ab+b^2=2ab+c^2
$$

and hence $a^2+b^2=c^2$.

<img src="figures/figure_07_3_area_proof.svg" />

*Figure 7.3. Four congruent right triangles occupy the corners of a square whose side is the sum of the two leg lengths, leaving a central square whose side is the hypotenuse.*

This proof explains the equation through area. Other proofs use similar triangles, rearrangements, or algebraic identities.

## 5. Pythagorean triples

A **Pythagorean triple** is a set of three positive integers $a,b,c$ satisfying $a^2+b^2=c^2$. Examples include $(3,4,5)$, $(5,12,13)$, and $(8,15,17)$.

If $(a,b,c)$ is a triple, then $(ka,kb,kc)$ is also a triple for every positive integer $k$, because

$$
(ka)^2+(kb)^2=k^2(a^2+b^2)=k^2c^2=(kc)^2.
$$

A triple is useful because it gives exact whole-number side lengths without decimal approximations. The order of the entries is usually written from the shorter legs to the hypotenuse.

<img src="figures/figure_07_5_pythagorean_triples.svg" />

*Figure 7.5. Three common Pythagorean triples and the equality that verifies each one.*

### Example 2 — Verify a triple

Determine whether 9, 12, and 15 form a Pythagorean triple.

**Solution.** The largest number is 15. Since $9^2+12^2=81+144=225=15^2$, the three numbers form a Pythagorean triple.

### Example 3 — Scale a triple

A right triangle has side lengths 3, 4, and 5. What are its side lengths after an enlargement by a factor of 4?

**Solution.** Multiply every side by 4. The new lengths are 12, 16, and 20. They satisfy $12^2+16^2=144+256=400=20^2$.

## 6. Finding the hypotenuse

When both legs are known, square each leg, add the squares, and take the positive square root. The result must be at least as long as either leg.

<img src="figures/figure_07_6_find_hypotenuse.svg" />

*Figure 7.6. For legs 6 and 8, the hypotenuse is 10.*

### Example 4 — Find a hypotenuse

A right triangle has legs 6 cm and 8 cm. Find its hypotenuse.

**Solution.** Let the hypotenuse be $c$.

$$
c^2=6^2+8^2=36+64=100.
$$

Since a length is positive, $c=\sqrt{100}=10$. The hypotenuse is 10 cm.

### Example 5 — Find a diagonal from two perpendicular distances

Two streets meet at a right angle. A park entrance is 9 m along one street and 12 m along the other from the intersection. Find the straight-line distance from the intersection to the entrance.

**Solution.** The two street segments are perpendicular, so they are the legs of a right triangle. The straight-line distance is

$$
d=\sqrt{9^2+12^2}=\sqrt{225}=15\text{ m}.
$$

## 7. Finding a missing leg

When the hypotenuse and one leg are known, subtract the square of the known leg from the square of the hypotenuse, then take the positive square root.

$$
a=\sqrt{c^2-b^2}.
$$

The expression under the square root must be positive for a nondegenerate right triangle.

<img src="figures/figure_07_7_find_leg.svg" />

*Figure 7.7. If the hypotenuse is 13 and one leg is 5, the other leg is 12.*

### Example 6 — Find a missing leg

A right triangle has hypotenuse 13 cm and one leg 5 cm. Find the other leg.

**Solution.** Let the unknown leg be $x$.

$$
x^2+5^2=13^2
$$

$$
x^2=169-25=144.
$$

Thus $x=12$ cm. The negative square root is rejected because a side length is positive.

### Example 7 — Work with a non-integer length

A right triangle has hypotenuse 10 units and one leg 7 units. Find the other leg exactly and to the nearest hundredth.

**Solution.**

$$
x=\sqrt{10^2-7^2}=\sqrt{51}.
$$

Therefore $x=\sqrt{51}\approx7.14$ units. The radical form is exact; the decimal is an approximation.

## 8. The converse of the Pythagorean theorem

**Converse.** If a triangle has side lengths $a$, $b$, and $c$, where $c$ is the longest side, and

$$
a^2+b^2=c^2,
$$

then the triangle is a right triangle, with the right angle opposite the side of length $c$.

The converse is a test: arrange the proposed side lengths so the largest is $c$, then compare the square of that side with the sum of the squares of the other two. Merely finding three numbers with some square equality is not enough unless the largest is used as the proposed hypotenuse.

<img src="figures/figure_07_4_converse_test.svg" />

*Figure 7.4. The 3–4–5 triple satisfies the converse; the lengths 3, 4, and 6 do not.*

### Example 8 — Decide whether a triangle is right

A triangle has side lengths 7, 24, and 25. Determine whether it is right.

**Solution.** The longest side is 25. Since $7^2+24^2=49+576=625=25^2$, the triangle is right, and the angle opposite the side of length 25 is $90^\circ$.

### Example 9 — Rule out a right triangle

Could side lengths 6, 8, and 11 form a right triangle?

**Solution.** The longest side is 11, but $6^2+8^2=36+64=100$ while $11^2=121$. The equality fails, so the triangle is not right.

## 9. Diagonals of rectangles and squares

A diagonal of a rectangle divides it into two right triangles. The rectangle's length and width are the legs, and the diagonal is the hypotenuse. If the side lengths are $l$ and $w$, then its diagonal $d$ satisfies

$$
d^2=l^2+w^2.
$$

<img src="figures/figure_07_8_rectangle_diagonal.svg" />

*Figure 7.8. The diagonal of a rectangle is the hypotenuse of a right triangle whose legs are its width and height.*

For a square with side length $s$, the diagonal is $s\sqrt2$. This also follows from the 45°–45°–90° triangle ratio developed later in the chapter.

### Example 10 — Find a rectangle's diagonal

A rectangle is 9 cm wide and 12 cm long. Find its diagonal.

**Solution.**

$$
d=\sqrt{9^2+12^2}=\sqrt{81+144}=\sqrt{225}=15\text{ cm}.
$$

### Example 11 — Find a square's side

A square has diagonal $10\sqrt2$ cm. Find its side length.

**Solution.** Since $d=s\sqrt2$, we have $s=d/\sqrt2=10$ cm.

## 10. Heights and distances in geometric figures

A perpendicular segment often creates a right triangle inside a larger figure. Identify the right angle first, then decide which distances are the legs and which is the hypotenuse.

In an isosceles triangle, the altitude from the vertex between the equal sides meets the base at its midpoint. This follows because the two right triangles have equal hypotenuses and a shared altitude; they are congruent by the hypotenuse-leg criterion. Thus the altitude divides the base into two equal parts.

<img src="figures/figure_07_9_isosceles_height.svg" />

*Figure 7.9. The altitude of an isosceles triangle bisects its base and creates two right triangles.*

### Example 12 — Find the height of an isosceles triangle

An isosceles triangle has equal sides of 13 cm and a base of 10 cm. Find its altitude.

**Solution.** The altitude bisects the base into two segments of 5 cm. Each half forms a right triangle with hypotenuse 13 and one leg 5. The altitude $h$ is

$$
h=\sqrt{13^2-5^2}=\sqrt{169-25}=12\text{ cm}.
$$

### Example 13 — A ladder against a wall

A 10 m ladder rests with its foot 6 m from a vertical wall. How high does it reach, assuming the wall and ground are perpendicular?

**Solution.** The ladder is the hypotenuse. If the height is $h$, then

$$
h=\sqrt{10^2-6^2}=\sqrt{64}=8\text{ m}.
$$

### Example 14 — A ramp

A ramp rises 1.5 m over a horizontal distance of 2 m. Find the length of the straight ramp, to the nearest hundredth of a metre.

**Solution.** The rise and horizontal run are the perpendicular legs. The ramp length is

$$
r=\sqrt{1.5^2+2^2}=\sqrt{6.25}=2.5\text{ m}.
$$

## 11. The 45°–45°–90° triangle

A right triangle whose two legs are equal is an isosceles right triangle. Its two acute angles are equal, and because they sum to $90^\circ$, each measures $45^\circ$.

Let each leg have length $x$. Applying the Pythagorean theorem gives

$$
x^2+x^2=c^2\quad\Rightarrow\quad c=x\sqrt2.
$$

Therefore the side-length ratio is

$$
1:1:\sqrt2.
$$

<img src="figures/figure_07_10_45_45_90.svg" />

*Figure 7.10. In a 45°–45°–90° triangle, the legs are equal and the hypotenuse is √2 times either leg.*

### Example 15 — Find the hypotenuse in a 45°–45°–90° triangle

Each leg of an isosceles right triangle is 7 cm. Find its hypotenuse.

**Solution.** Multiply a leg by $\sqrt2$. The hypotenuse is $7\sqrt2$ cm, approximately 9.90 cm.

### Example 16 — Find a leg in a 45°–45°–90° triangle

The hypotenuse of a 45°–45°–90° triangle is 12 cm. Find each leg.

**Solution.** If a leg is $x$, then $x\sqrt2=12$. Therefore

$$
x=\frac{12}{\sqrt2}=6\sqrt2\text{ cm}.
$$

## 12. The 30°–60°–90° triangle

An equilateral triangle has three $60^\circ$ angles. Drawing an altitude from one vertex to the opposite side divides it into two right triangles. They have equal hypotenuses and a shared leg, so they are congruent by the hypotenuse-leg criterion. The altitude therefore bisects the base, and each smaller triangle has angles $30^\circ$, $60^\circ$, and $90^\circ$.

Let the equilateral triangle's side length be $2x$. Each half has hypotenuse $2x$ and shorter leg $x$. By the Pythagorean theorem, the longer leg is

$$
\sqrt{(2x)^2-x^2}=\sqrt{3x^2}=x\sqrt3.
$$

Thus, in a 30°–60°–90° triangle, the side opposite $30^\circ$, the side opposite $60^\circ$, and the hypotenuse have ratio

$$
1:\sqrt3:2.
$$

<img src="figures/figure_07_11_30_60_90.svg" />

*Figure 7.11. From shortest to longest, the sides are in the ratio 1 : √3 : 2.*

### Example 17 — Find all sides from the short leg

The shorter leg of a 30°–60°–90° triangle is 5 cm. Find the longer leg and hypotenuse.

**Solution.** Multiply the shorter leg by $\sqrt3$ to obtain the longer leg, and by 2 to obtain the hypotenuse. The lengths are $5\sqrt3$ cm and 10 cm.

### Example 18 — Find the short leg from the hypotenuse

The hypotenuse of a 30°–60°–90° triangle is 18 cm. Find the other two sides.

**Solution.** The shorter leg is half the hypotenuse, or 9 cm. The longer leg is $9\sqrt3$ cm.

### Example 19 — Find the short leg from the longer leg

The longer leg of a 30°–60°–90° triangle is $8\sqrt3$ cm. Find the shorter leg and the hypotenuse.

**Solution.** The longer leg is $x\sqrt3$, so $x=8$. The shorter leg is 8 cm and the hypotenuse is 16 cm.

## 13. Altitude to the hypotenuse and similarity

In a right triangle, draw the altitude from the right-angle vertex to the hypotenuse. It divides the original triangle into two smaller right triangles. Each smaller triangle is similar to the original and to the other smaller triangle by AA similarity: each has a right angle, and each shares one acute angle with the original.

Let $D$ be the foot of the altitude from $C$ to hypotenuse $AB$ in right triangle $ABC$. Use the notation $AD=m$, $DB=n$, $CD=h$, $AB=c$, $AC=b$, and $BC=a$.

<img src="figures/figure_07_12_altitude_hypotenuse.svg" />

*Figure 7.12. The altitude to the hypotenuse creates three similar right triangles and two hypotenuse segments.*

## 14. Geometric-mean relationships

The similarity in the previous section gives three useful equations:

$$
h^2=m\cdot n,\qquad b^2=c\cdot m,\qquad a^2=c\cdot n.
$$

The altitude is the geometric mean of the two hypotenuse segments. Each leg is the geometric mean of the whole hypotenuse and the adjacent segment of the hypotenuse. A further relation is

$$
ab=ch.
$$

These equations follow from proportions in the similar triangles. For example, comparing the original triangle and the smaller triangle adjacent to $A$ gives $AB/AC=AC/AD$, hence $c/b=b/m$ and $b^2=c\cdot m$. Multiplying $a^2=c\cdot n$ and $b^2=c\cdot m$ gives $a^2b^2=c^2\cdot m\cdot n=c^2h^2$. Since all lengths are positive, taking square roots gives $ab=ch$.

### Example 20 — Find the altitude and hypotenuse

The altitude to the hypotenuse divides it into segments of 9 cm and 16 cm. Find the altitude and the whole hypotenuse.

**Solution.** Since $h^2=m\cdot n$, the altitude is $h=\sqrt{9\cdot16}=12$ cm. The hypotenuse is $c=9+16=25$ cm.

### Example 21 — Find a leg using a projection

A right triangle has hypotenuse 25 cm. The projection of one leg onto the hypotenuse is 9 cm. Find that leg.

**Solution.** The leg theorem gives $b^2=c\cdot m=25\cdot9=225$. Therefore $b=15$ cm.

### Example 22 — Recover a hypotenuse segment

A leg has length 12 cm and the whole hypotenuse is 20 cm. Find the projection of that leg onto the hypotenuse.

**Solution.** Let the projection be $m$. From $b^2=c\cdot m$, we obtain $m=b^2/c=144/20=7.2$ cm.

## 15. Choosing a method in a multi-step problem

Some problems require more than one right triangle. First identify every perpendicular relationship. Then label the known and unknown lengths, apply the theorem to one triangle, and use that result in the next triangle. Keep exact values until the final step unless the question requests a decimal.

### Example 23 — A two-stage distance

A rectangular field is 24 m long and 10 m wide. Starting at one corner, a person walks diagonally to the opposite corner, then continues 7 m along the extension of a 10 m side. Find the straight-line distance from the starting corner to the person's final position.

**Solution.** The person's final displacement from the starting corner is 24 m along the field and 17 m perpendicular to it (the field's 10 m width plus the additional 7 m). The final straight-line distance is

$$
d=\sqrt{24^2+17^2}=\sqrt{865}\text{ m}.
$$

This example illustrates why a diagram and a clear statement of the path are important; walking distance and straight-line distance are not the same quantity.

### Example 24 — Compare a route and a direct path

Two perpendicular corridors are 5 m and 12 m long between their endpoints. A person can walk along both corridors or take a straight diagonal route. Compare the two distances.

**Solution.** The corridor route is $5+12=17$ m. The diagonal is $\sqrt{5^2+12^2}=13$ m. The direct path is 4 m shorter.

## 16. Units, estimates, and reasonableness

A square of a length has square units: if a side is measured in centimetres, its square is in square centimetres. The final square root returns to a length unit. Do not add a length directly to an area or compare quantities with incompatible units.

Before calculating, estimate the answer. The hypotenuse must be longer than either leg. A missing leg must be shorter than the hypotenuse. For a rectangle, the diagonal must be longer than both side lengths. These checks often reveal arithmetic or labeling mistakes.

### Example 25 — Check a proposed answer

A right triangle has legs 8 cm and 15 cm. A student says the hypotenuse is 16 cm. Is the answer reasonable?

**Solution.** The hypotenuse must be longer than both legs, so 16 cm passes that quick check. But verification is still necessary: $8^2+15^2=64+225=289=17^2$, so the correct hypotenuse is 17 cm, not 16 cm.

## 17. Common errors and careful reasoning

- **Using the wrong side as the hypotenuse:** the hypotenuse is opposite the right angle, not whichever side is drawn longest on the page.
- **Adding lengths instead of squares:** use $a^2+b^2=c^2$, not $a+b=c$.
- **Adding when finding a leg:** subtract the known leg's square from the hypotenuse's square.
- **Forgetting the square root:** the equation first gives a squared length; take the positive square root to obtain a length.
- **Keeping a negative root:** a side length cannot be negative.
- **Applying the theorem to a non-right triangle:** the theorem requires perpendicular legs; use the converse only when testing measured side lengths.
- **Misusing a special-triangle ratio:** in a 30°–60°–90° triangle, the shortest side is opposite 30°; in a 45°–45°–90° triangle, the two legs are equal.
- **Rounding too early:** retain exact radicals or fractions until the final requested approximation.
- **Mixing units:** convert all lengths to one unit before squaring and combining them.

## 18. Exercises

### A. Right-triangle structure and the theorem

1. In right triangle $PQR$, $\angle Q=90^\circ$. Identify the hypotenuse and the two legs.
2. A right triangle has legs 9 and 12. Find the hypotenuse.
3. A right triangle has hypotenuse 17 and one leg 8. Find the other leg.
4. A right triangle has legs 7 and 10. Find the hypotenuse in exact form.
5. A right triangle has hypotenuse 25 and one leg 24. Find the other leg.
6. Explain why the hypotenuse is longer than either leg.
7. Can a right triangle have legs 5 and 5 and hypotenuse 10? Justify your answer.
8. A right triangle has leg lengths $x$ and $x+7$ and hypotenuse 17. Find $x$.

### B. Triples and the converse

9. Verify that 8, 15, and 17 form a Pythagorean triple.
10. Determine whether 10, 24, and 26 form a Pythagorean triple.
11. Determine whether 7, 10, and 12 form a right triangle.
12. Could 9, 12, and 16 be the side lengths of a right triangle? Explain.
13. Write a Pythagorean triple obtained by multiplying 3, 4, and 5 by 6.
14. A triangle has side lengths 20, 21, and 29. Determine whether it is right.

### C. Geometric applications

15. Find the diagonal of a rectangle with side lengths 8 cm and 15 cm.
16. A square has side length 6 cm. Find its diagonal exactly.
17. An isosceles triangle has equal sides 10 cm and base 12 cm. Find its altitude.
18. A 15 m ladder rests 9 m from a wall. How high does it reach?
19. A ramp is 13 m long and rises 5 m. Find its horizontal run.
20. Two points are 7 m east and 24 m north of a starting point. Find their straight-line displacement from the start.
21. A rectangle has diagonal 25 cm and one side 7 cm. Find the other side.
22. A rectangular screen is 16 cm high and 30 cm wide. Find its diagonal.

### D. Special right triangles

23. A 45°–45°–90° triangle has leg 9 cm. Find the hypotenuse.
24. A 45°–45°–90° triangle has hypotenuse $14\sqrt2$ cm. Find each leg.
25. The short leg of a 30°–60°–90° triangle is 6 cm. Find the other two sides.
26. The hypotenuse of a 30°–60°–90° triangle is 20 cm. Find the shorter and longer legs.
27. The longer leg of a 30°–60°–90° triangle is $12\sqrt3$ cm. Find the short leg and hypotenuse.
28. Explain how an equilateral triangle produces a 30°–60°–90° triangle when an altitude is drawn.

### E. Altitude and geometric means

29. An altitude to the hypotenuse creates segments of 4 cm and 9 cm. Find the altitude.
30. The hypotenuse segments are 5 cm and 20 cm. Find the altitude and the hypotenuse.
31. A right triangle has hypotenuse 18 cm. One leg's projection onto the hypotenuse is 8 cm. Find that leg.
32. A right triangle has hypotenuse 25 cm and one leg 20 cm. Find the projection of that leg onto the hypotenuse.
33. If the altitude to the hypotenuse is 6 cm and one hypotenuse segment is 4 cm, find the other segment.
34. Explain why the three triangles formed by the altitude to the hypotenuse are similar.

### F. Proof and mathematical communication

35. Prove the converse of the Pythagorean theorem using a right triangle with the same two shorter side lengths and triangle congruence or the side-length uniqueness of a triangle.
36. A student calculates a missing leg using $x=\sqrt{5^2-13^2}$. Explain the mistake and state what should be checked first.

## 19. Selected answers

1. Hypotenuse $PR$; legs $PQ$ and $QR$.
2. 15.
3. 15.
4. $\sqrt{149}$.
5. 7.
6. Because $c^2=a^2+b^2$ with both leg squares positive, so $c^2>a^2$ and $c^2>b^2$.
7. No; $5^2+5^2=50$, while $10^2=100$.
8. $x=8$; the legs are 8 and 15 and the hypotenuse is 17.
9. $8^2+15^2=64+225=289=17^2$.
10. Yes; divide the triple 10, 24, 26 by 2 to obtain 5, 12, 13.
11. No; $7^2+10^2=149\ne144=12^2$.
12. No; $9^2+12^2=225\ne256=16^2$.
13. 18, 24, 30.
14. Yes; $20^2+21^2=400+441=841=29^2$.
15. 17 cm.
16. $6\sqrt2$ cm.
17. 8 cm.
18. 12 m.
19. 12 m.
20. 25 m.
21. 24 cm.
22. 34 cm.
23. $9\sqrt2$ cm.
24. 14 cm each.
25. Longer leg $6\sqrt3$ cm; hypotenuse 12 cm.
26. Shorter leg 10 cm; longer leg $10\sqrt3$ cm.
27. Shorter leg 12 cm; hypotenuse 24 cm.
28. The altitude bisects the base and creates two right triangles with angles 30°, 60°, and 90°.
29. 6 cm.
30. Altitude 10 cm; hypotenuse 25 cm.
31. 12 cm.
32. 16 cm.
33. 9 cm.
34. Each smaller triangle has a right angle and shares an acute angle with the original; AA gives similarity.
35. Construct a right triangle with legs equal to the proposed two shorter sides. Its hypotenuse has square equal to the sum of their squares, so it equals the proposed longest side; SSS congruence gives a right angle in the original triangle.
36. The hypotenuse must be at least as long as each leg. Here 13 is larger than 5, so use $x=\sqrt{13^2-5^2}=12$.

## 20. Chapter summary

- A right triangle has two perpendicular legs and one hypotenuse opposite the right angle.
- The Pythagorean theorem is $a^2+b^2=c^2$.
- The hypotenuse is always the longest side.
- The converse identifies a right triangle when the longest side satisfies the square equality.
- Pythagorean triples provide integer examples; any positive integer multiple of a triple is also a triple.
- A rectangle diagonal forms a right triangle with the rectangle's side lengths.
- The 45°–45°–90° side ratio is $1:1:\sqrt2$.
- The 30°–60°–90° side ratio is $1:\sqrt3:2$, in order from the shortest side to the hypotenuse.
- An altitude to the hypotenuse creates three similar right triangles and geometric-mean relationships.
- Units, exact values, and reasonableness checks are part of a complete solution.

## Further study

Chapter 08 develops circles, including chords, arcs, tangents, and angle relationships. Chapter 09 develops coordinate geometry and the distance formula, which extends the right-triangle distance idea to points in the coordinate plane.
