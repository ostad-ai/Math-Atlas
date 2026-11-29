# Geometry 03 — Triangle Relationships and Special Segments

## 1. Introduction

Chapter 02 established the angle-sum and congruence principles for triangles. This chapter develops the relationships that follow from those foundations: equal sides and equal angles, restrictions on possible side lengths, and the special segments and concurrency points that organize a triangle.

The setting is **Euclidean plane geometry**. A diagram is an aid to reasoning; it does not establish a theorem merely because two parts look equal or perpendicular.

### Learning objectives

By the end of this chapter, you should be able to:

- apply the isosceles-triangle theorem and its converse;
- use the equilateral-triangle properties;
- test whether three positive lengths can form a triangle;
- compare side lengths and opposite angle measures;
- identify medians, altitudes, angle bisectors, and perpendicular bisectors;
- distinguish the centroid, incenter, circumcenter, and orthocenter;
- use the centroid's $2:1$ median ratio;
- construct short proofs using triangle congruence and established theorems.

### Prerequisites and notation

You should know the triangle angle-sum theorem, exterior-angle theorem, and triangle congruence criteria from Chapter 02. In $\triangle ABC$, side lengths opposite $A$, $B$, and $C$ are denoted $a$, $b$, and $c$, respectively. A segment from a vertex to the line containing the opposite side is called a **cevian**.

## 2. Isosceles and equilateral triangles

An **isosceles triangle** has at least two equal sides. Math-Atlas uses the inclusive convention: an equilateral triangle is also isosceles. An **equilateral triangle** has all three sides equal.

If $AB=AC$, then $BC$ is the base, $A$ is the vertex angle, and $B$ and $C$ are the base angles.

<img src="figures/figure_03_1_isosceles_equilateral.svg" />

*Figure 3.1. An isosceles triangle has at least two equal sides; an equilateral triangle has three.*

## 3. The isosceles-triangle theorem and converse

**Isosceles-triangle theorem.** If two sides of a triangle are equal, then the angles opposite those sides are equal. Thus, if $AB=AC$, then $\angle B=\angle C$.

**Converse.** If two angles of a triangle are equal, then the sides opposite those angles are equal. If $\angle B=\angle C$, then $AB=AC$.

One proof of the forward statement draws the angle bisector from $A$ to $BC$. The two smaller triangles have a common side, equal sides $AB$ and $AC$, and equal included angles. SAS congruence gives equal corresponding base angles. The converse can be proved by drawing the angle bisector and applying ASA (or by using the congruence criteria established in Chapter 02).

<img src="figures/figure_03_2_base_angles_theorem.svg" />

*Figure 3.2. Equal sides and equal opposite angles correspond in an isosceles triangle.*

### Example 1 — Find the base angles

An isosceles triangle has vertex angle $A=38^\circ$ and equal sides $AB=AC$. Find the base angles.

**Solution.** The base angles are equal. Let each be $x$. The angle-sum theorem gives

$$
38+ x+x=180.
$$

Therefore $2x=142$ and $x=71$. Hence $\angle B=\angle C=71^\circ$.

### Example 2 — Use the converse

In $\triangle PQR$, $\angle P=52^\circ$ and $\angle Q=52^\circ$. What can be concluded about the sides?

**Solution.** Equal angles have equal opposite sides. The side opposite $\angle P$ is $QR$, and the side opposite $\angle Q$ is $PR$. Thus $QR=PR$, so the triangle is isosceles with vertex at $R$.

## 4. Equilateral triangles and their angles

In an equilateral triangle, all three sides are equal. By the isosceles-triangle theorem, all three interior angles are equal. Since their sum is $180^\circ$, each angle measures $60^\circ$.

Conversely, if all three angles of a triangle are equal, each is $60^\circ$ and the converse isosceles theorem shows that all three opposite sides are equal. Therefore the triangle is equilateral.

### Example 3 — Determine an equilateral side

The perimeter of an equilateral triangle is 27 cm. Find its side length and each interior angle.

**Solution.** Its three sides have the same length, so each is $27/3=9$ cm. Every angle is $60^\circ$.

## 5. Triangle inequality

For three positive lengths to form a nondegenerate triangle, the sum of any two must be greater than the third. For side lengths $a$, $b$, and $c$:

$$
a+b>c,\qquad a+c>b,\qquad b+c>a.
$$

These are the **triangle inequalities**. Equality would produce a degenerate, straight configuration rather than a triangle. A useful equivalent test is that the longest proposed side must be shorter than the sum of the other two.

<img src="figures/figure_03_3_triangle_inequality.svg" />

*Figure 3.3. Each pair of side lengths must have a sum greater than the remaining side.*

### Example 4 — Can the lengths form a triangle?

Can lengths 5, 7, and 11 form a triangle?

**Solution.** The two shorter lengths sum to $5+7=12$, which is greater than 11. The other two inequalities are automatically satisfied because all lengths are positive and 11 is the largest. Therefore the lengths can form a triangle.

### Example 5 — Find the possible range

Two sides of a triangle are 6 and 10. If the third side has length $x$, state the possible values of $x$.

**Solution.** The triangle inequalities require

$$
6+10>x,\qquad 6+x>10,\qquad 10+x>6.
$$

These reduce to $x<16$, $x>4$, and $x>-4$. Since a side length is positive, the combined condition is

$$
4<x<16.
$$

## 6. Comparing sides and opposite angles

In any triangle, the longer side lies opposite the larger angle, and the larger angle lies opposite the longer side.

For example, if $a>b$, then $\angle A>\angle B$. If $\angle C$ is the largest angle, then side $c$ is the longest side. Equal sides are opposite equal angles, as established by the isosceles-triangle theorem.

These comparisons are strict when the corresponding sides or angles are unequal. They do not say that a particular side is “long” without comparing it with another side in the same triangle.

### Example 6 — Order the angles

A triangle has side lengths $5$, $7$, and $9$. Order its angles from smallest to largest.

**Solution.** Each angle is opposite the side with the corresponding length. The smallest side is 5 and the largest is 9. Therefore the angles, from smallest to largest, are the angles opposite sides 5, 7, and 9, respectively.

## 7. Medians

A **median** of a triangle is a segment joining a vertex to the midpoint of the opposite side. If $M$ is the midpoint of $BC$, then $AM$ is a median of $\triangle ABC$ and $BM=MC$.

Every triangle has three medians, one from each vertex. A median need not be perpendicular to the opposite side and need not bisect the vertex angle.

<img src="figures/figure_03_4_median.svg" />

*Figure 3.4. A median joins a vertex to the midpoint of the opposite side.*

## 8. Altitudes

An **altitude** is a perpendicular segment from a vertex to the line containing the opposite side. If $D$ lies on line $BC$ and $AD\perp BC$, then $AD$ is an altitude from $A$.

The foot $D$ may lie on the side segment or on its extension. Consequently, in an obtuse triangle, some altitudes lie partly outside the triangle. Every triangle has three altitudes.

<img src="figures/figure_03_5_altitude.svg" />

*Figure 3.5. An altitude meets the line containing the opposite side at a right angle.*

## 9. Angle bisectors

An **internal angle bisector** divides an interior angle into two equal angles. If ray $AD$ bisects $\angle A$, then $\angle BAD=\angle DAC$.

A triangle has three internal angle bisectors. Each is a cevian, but an angle bisector is not generally a median or an altitude.

<img src="figures/figure_03_6_angle_bisector.svg" />

*Figure 3.6. An angle bisector divides a vertex angle into two congruent angles.*

## 10. Perpendicular bisectors

The **perpendicular bisector** of a segment is the line perpendicular to the segment through its midpoint. Every point on this line is equidistant from the segment's two endpoints; conversely, every point equidistant from the endpoints lies on the perpendicular bisector.

The perpendicular bisector of a side is not generally a median or an altitude: it passes through the side's midpoint and is perpendicular to the side, but it does not usually pass through the opposite vertex.

<img src="figures/figure_03_7_perpendicular_bisector.svg" />

*Figure 3.7. Points on a segment's perpendicular bisector are equidistant from its endpoints.*

### Example 7 — Locus reasoning

Point $P$ satisfies $PA=PB$. What can be said about its location?

**Solution.** By the perpendicular-bisector theorem, $P$ lies on the perpendicular bisector of segment $AB$. This describes a line of possible locations, not a single point.

## 11. The four principal triangle centers

Several important lines associated with a triangle meet at special points. The four principal centers are defined by different families of lines:

- **Centroid:** the common intersection of the three medians.
- **Incenter:** the common intersection of the three internal angle bisectors.
- **Circumcenter:** the common intersection of the three perpendicular bisectors of the sides.
- **Orthocenter:** the common intersection of the three altitudes.

The three medians are concurrent, as are the three internal angle bisectors, the three perpendicular bisectors, and the three altitudes. “Concurrent” means that all lines in the family pass through one point.

<img src="figures/figure_03_8_triangle_centers.svg" />

*Figure 3.8. The four principal centers arise from four different families of triangle lines.*

Their locations depend on the triangle:

- In an **acute** triangle, all four centers lie inside the triangle.
- In a **right** triangle, the circumcenter is the midpoint of the hypotenuse and the orthocenter is the right-angle vertex.
- In an **obtuse** triangle, the circumcenter and orthocenter lie outside the triangle; the centroid and incenter remain inside.

The incenter is equidistant from the three side-lines and is the center of the inscribed circle. The circumcenter is equidistant from the three vertices and is the center of the circle through all three vertices (the circumcircle).

## 12. The centroid and its 2:1 property

The **centroid** $G$ is the common intersection of the three medians. It always lies inside the triangle. On each median, the centroid divides the median in a fixed ratio: the segment from the vertex to the centroid is twice the segment from the centroid to the midpoint of the opposite side.

If $M$ is the midpoint of $BC$ and $G$ lies on median $AM$, then

$$
AG:GM=2:1.
$$

Equivalently, $AG=\frac{2}{3}AM$ and $GM=\frac{1}{3}AM$.

<img src="figures/figure_03_9_centroid_ratio.svg" />

*Figure 3.9. The centroid divides each median in a 2:1 ratio, measured from the vertex.*

### Example 8 — Divide a median

A median has length 18 cm. Find the distances from the vertex to the centroid and from the centroid to the midpoint.

**Solution.** The median is divided in the ratio $2:1$, so its three equal ratio-parts each have length $18/3=6$ cm. The vertex-to-centroid portion is two parts, or 12 cm; the remaining portion is 6 cm.

### Example 9 — Recover the median length

On median $AM$, the centroid satisfies $GM=4$ cm. Find $AG$ and $AM$.

**Solution.** Since $AG:GM=2:1$, $AG=8$ cm. Therefore $AM=AG+GM=12$ cm.

## 13. Distinguishing the special segments

A segment can have more than one special property in a particular triangle, but the definitions are different:

| Segment or line | Defining property |
|---|---|
| Median | Vertex to midpoint of opposite side |
| Altitude | Vertex perpendicular to opposite side-line |
| Internal angle bisector | Divides a vertex angle into equal angles |
| Perpendicular bisector | Perpendicular to a side through its midpoint |

In an equilateral triangle, the median from a vertex is also an altitude, an angle bisector, and the perpendicular bisector of the opposite side. This coincidence is special; it is not true for every triangle.

### Example 10 — Identify a segment

In $\triangle ABC$, $M$ is the midpoint of $BC$ and $AM\perp BC$. Identify $AM$.

**Solution.** Since $M$ is the midpoint, $AM$ is a median. Since it is perpendicular to $BC$, it is also an altitude. Both descriptions apply.

## 14. Proof example: equal base angles

**Given:** In $\triangle ABC$, $AB=AC$.

**Prove:** $\angle ABC=\angle BCA$.

**Construction:** Draw the internal angle bisector $AD$ of $\angle A$, meeting $BC$ at $D$.

**Proof.** In triangles $ABD$ and $ACD$, $AB=AC$ (given), $\angle BAD=\angle DAC$ (angle-bisector definition), and $AD=AD$ (common side). Thus $\triangle ABD\cong\triangle ACD$ by SAS. Corresponding angles are equal, so $\angle ABD=\angle ACD$. Since $D$ lies on $BC$, these are the original base angles. Therefore $\angle ABC=\angle BCA$.

## 15. Proof example: perpendicular-bisector locus

**Given:** $M$ is the midpoint of $AB$, and line $\ell$ is perpendicular to $AB$ at $M$. Point $P$ lies on $\ell$.

**Prove:** $PA=PB$.

**Proof.** Since $M$ is the midpoint, $AM=BM$. Since $\ell\perp AB$, angles $PMA$ and $PMB$ are right angles and therefore equal. Also $PM=PM$. Thus triangles $PMA$ and $PMB$ are congruent by SAS. Corresponding sides give $PA=PB$.

## 16. Worked examples: mixed applications

### Example 11 — Triangle inequality with an integer side

Two sides of a triangle are 8 and 13. The third side is an integer $n$. Find the smallest and largest possible values of $n$.

**Solution.** The triangle inequality gives $13-8<n<13+8$, so $5<n<21$. The integer values range from 6 through 20. The smallest is 6 and the largest is 20.

### Example 12 — Use side-angle order

In a triangle, $\angle A=40^\circ$ and $\angle B=65^\circ$. Which of sides $a$ and $b$ is longer?

**Solution.** Side $a$ is opposite $\angle A$, and side $b$ is opposite $\angle B$. Since $65^\circ>40^\circ$, the side opposite the larger angle is longer. Therefore $b>a$.

## 17. Common errors and careful reasoning

- **Confusing a median with an altitude:** a median uses a midpoint; an altitude uses perpendicularity. A segment is both only when both conditions hold.
- **Assuming every cevian is a median:** a cevian only joins a vertex to a point on the opposite side-line.
- **Assuming an altitude always lies inside:** this fails for two altitudes of an obtuse triangle.
- **Mixing up the centers:** the centroid comes from medians, the incenter from angle bisectors, the circumcenter from perpendicular bisectors, and the orthocenter from altitudes.
- **Reversing the centroid ratio:** the vertex-to-centroid part is the longer part; the ratio is $2:1$, not $1:2$.
- **Using a non-strict triangle inequality:** a sum equal to the third length gives a degenerate configuration, not a triangle.

## 18. Exercises

### A. Isosceles and equilateral triangles

1. An isosceles triangle has vertex angle $44^\circ$. Find each base angle.
2. In $\triangle XYZ$, $\angle X=\angle Y$. Identify the equal sides.
3. An equilateral triangle has perimeter 42 cm. Find its side length and angle measures.
4. Can a triangle have angles $60^\circ$, $60^\circ$, and $60^\circ$ but unequal sides? Explain.

### B. Triangle inequality and side-angle order

5. Determine whether 4, 6, and 9 can form a triangle.
6. Determine whether 3, 5, and 8 can form a nondegenerate triangle.
7. Two sides are 7 and 12. State the possible range for the third side $x$.
8. A triangle has side lengths 6, 8, and 10. Order its angles from smallest to largest.
9. If $\angle A>\angle C$, compare the opposite side lengths $a$ and $c$.

### C. Special segments and centers

10. In $\triangle ABC$, $M$ is the midpoint of $AC$. What special segment is $BM$?
11. Segment $AD$ is perpendicular to line $BC$. What special segment is $AD$?
12. A point is equidistant from $A$ and $B$. What locus contains it?
13. Which three lines meet at the centroid?
14. Which three lines meet at the incenter?
15. Where is the circumcenter of a right triangle?
16. Where is the orthocenter of an obtuse triangle?
17. A median is 21 cm long. Find the two parts formed by the centroid.
18. The shorter centroid portion of a median is 5 cm. Find the full median length.
19. In an equilateral triangle, name four roles played by each segment from a vertex to the opposite side's midpoint.
20. Explain why a median is not necessarily an altitude.

### D. Proof and explanation

21. Prove that if two angles of a triangle are equal, then the opposite sides are equal.
22. Explain why a triangle cannot have side lengths 2, 3, and 6.
23. A triangle has sides 5, 5, and 8. Explain why the angles opposite the two sides of length 5 are equal.
24. Explain the difference between the incenter and circumcenter in terms of what each is equidistant from.

## 19. Selected answers

1. Each base angle is $68^\circ$.
2. $XZ=YZ$.
3. Each side is 14 cm; each angle is $60^\circ$.
4. No. Equal angles imply equal opposite sides, so the triangle is equilateral.
5. Yes: $4+6>9$ and the other inequalities hold.
6. No: $3+5=8$, so the configuration is degenerate.
7. $5<x<19$.
8. Opposite sides 6, 8, and 10, in that order.
9. $a>c$.
10. A median.
11. An altitude from $A$.
12. The perpendicular bisector of $AB$.
13. The three medians.
14. The three internal angle bisectors.
15. At the midpoint of the hypotenuse.
16. Outside the triangle.
17. Vertex-to-centroid: 14 cm; centroid-to-midpoint: 7 cm.
18. 15 cm.
19. Median, altitude, internal angle bisector, and perpendicular bisector.
20. A median is defined by reaching the midpoint; an altitude is defined by perpendicularity. The midpoint connection need not be perpendicular.
21. One valid proof uses an angle bisector and ASA congruence, or an equivalent congruence argument.
22. The two shorter sides sum to 5, which is less than 6.
23. Equal sides are opposite equal angles by the isosceles-triangle theorem.
24. The incenter is equidistant from the three side-lines; the circumcenter is equidistant from the three vertices.

## 20. Chapter summary

- Equal sides in a triangle are opposite equal angles, and the converse also holds.
- An equilateral triangle has three $60^\circ$ angles.
- The sum of any two side lengths of a triangle must exceed the third.
- Longer sides are opposite larger angles.
- A median joins a vertex to the opposite side's midpoint.
- An altitude is perpendicular to the line containing the opposite side.
- An internal angle bisector divides a vertex angle into two equal angles.
- A perpendicular bisector is the locus of points equidistant from a segment's endpoints.
- The centroid, incenter, circumcenter, and orthocenter are the concurrency points of medians, internal angle bisectors, perpendicular bisectors, and altitudes, respectively.
- The centroid divides every median in a $2:1$ ratio measured from the vertex.

## Further study

Chapter 04 develops quadrilaterals and polygons. The triangle relationships in this chapter will support later work on area, similarity, right-triangle geometry, and geometric constructions.
