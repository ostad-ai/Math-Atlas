# Chapter 12 — Geometric Constructions and Proof

Euclidean constructions turn geometric conditions into exact operations. A compass transfers a distance and draws circles; an unmarked straightedge draws lines through known points. By locating intersections, we can construct midpoints, perpendiculars, angle bisectors, parallel lines, and triangles from specified data. A proof then explains why the constructed object has the required properties. The drawing is the result to inspect; the reasoning is what establishes correctness.

This chapter works in the Euclidean plane. A construction is understood to use an ideal compass and an unmarked straightedge, with exact intersections and no measurement marks on the straightedge. Diagrams are schematic and are not assumed to be drawn to scale. Construction arcs are often retained as dashed lines to show how the result was obtained; unless stated otherwise, they are not part of the final object.

## 1. Prerequisites, learning objectives, and notation

You should know segment and angle notation, perpendicular and parallel lines, triangle congruence by SSS, SAS, ASA, AAS, and HL, the triangle angle-sum theorem, the isosceles-triangle theorem, and the perpendicular-bisector and angle-bisector ideas introduced earlier in Geometry.

By the end of this chapter, you should be able to:

- use a compass and an unmarked straightedge to copy a segment and an angle;
- construct perpendicular bisectors, angle bisectors, perpendicular lines, parallel lines, and common triangles;
- justify each construction from equal radii, equal chords, congruent triangles, and established theorems;
- describe a locus as the complete set of points satisfying a stated condition;
- identify and intersect loci to solve geometric location problems;
- construct and interpret the circumcenter and incenter of a triangle;
- write multi-step Euclidean proofs with explicit statements and reasons;
- distinguish a theorem from its converse and test claims with counterexamples.

Points are denoted by capital letters, lines by lowercase letters or pairs of points, and segments by two endpoint letters, such as $\overline{AB}$. The symbol $\overline{AB}$ also has length $AB$ when no confusion is possible. A ray is written $\overrightarrow{AB}$. A circle with center $O$ and radius $r$ is denoted by $\odot O$. The distance from a point to a line is the length of the perpendicular segment from the point to the line; write it as $d(P,\ell)$.

## 2. The Euclidean construction tools

A **straightedge** is an ideal tool with no measurement marks. It draws the unique line through two distinct known points. It does not measure a length and it does not draw a line “parallel by eye.”

A **compass** draws a circle with a chosen center and radius. It can also transfer a length: set the compass opening to the distance between two points, then use that unchanged opening from another point. The circle through the new point marks the same distance.

The third basic operation is locating an **intersection**. Two lines, a line and a circle, or two circles may intersect in zero, one, or two points. Each intersection that satisfies the stated construction conditions is an exact new point. Figure 12.1 separates these three operations.

<img src="figures/figure_12_1_compass_straightedge_primitives.svg" />

*Figure 12.1. A straightedge draws a line, a compass draws a circle, and intersections of constructed objects determine new points.*

### Example 1 — Which tool performs each operation?

You are given distinct points $A$ and $B$. State the appropriate construction tool for each task: (a) draw the line through them; (b) draw a circle centered at $A$ with radius $AB$; (c) locate the point where that circle meets a given ray.

**Solution.** Use the straightedge for (a), the compass for (b), and an intersection for (c). A ruler measurement or a protractor is not part of the construction system used in this chapter.

## 3. Exact constructions and construction records

A construction is a finite sequence of permitted operations. Each step should identify the object being drawn and the points that determine it. A useful record has three parts:

1. **Construction:** list the compass and straightedge operations in order.
2. **Result:** state the point, line, angle, or figure obtained.
3. **Justification:** explain why the result satisfies the required condition.

A sketch that merely looks correct is not a construction proof. Two segments that appear equal may not be equal; two lines that appear perpendicular may not meet at a right angle. Equality must come from a shared compass radius, a stated given, a congruence result, or a theorem. Perpendicularity and parallelism must be justified by right-angle or angle relationships, not visual appearance.

Construction arcs are often shown as dashed curves. The dashed style means “auxiliary construction path” in those diagrams; it is not automatically a hidden edge as it would be in a three-dimensional drawing. A final constructed segment may be solid even when the arcs used to locate it remain dashed.

## 4. Copying a segment

To copy a given segment $\overline{AB}$ onto a ray with endpoint $P$:

1. Open the compass to the distance $AB$.
2. Without changing the opening, place the compass point at $P$.
3. Draw an arc or circle that crosses the given ray at $Q$.
4. The segment $\overline{PQ}$ is the required copy.

The reason is immediate from the compass: both $AB$ and $PQ$ are radii of circles drawn with the same opening, so $PQ=AB$. Figure 12.2 shows the original segment and its copy on a new ray.

<img src="figures/figure_12_2_copy_a_segment.svg" />

*Figure 12.2. The same compass opening transfers the length of segment AB to ray PQ.*

### Example 2 — Copy a segment of length 7.4 cm

A construction diagram gives a segment $\overline{AB}$ whose length is 7.4 cm and a ray with endpoint $P$. Describe how to construct a segment on the ray congruent to $\overline{AB}$.

**Solution.** Set the compass width to $AB$. With the compass point at $P$, draw an arc that intersects the ray at $Q$. Then $PQ=AB=7.4$ cm. The numerical value is supplied by the problem; the construction itself transfers the length without reading a ruler.

## 5. Constructing a perpendicular bisector

The **perpendicular bisector** of a segment is the line perpendicular to the segment through its midpoint. To construct it for $\overline{AB}$:

1. Set the compass radius to a value greater than half of $AB$.
2. Draw an arc centered at $A$ above and below the segment.
3. Without changing the radius, draw matching arcs centered at $B$.
4. Name the two intersection points $C$ and $D$.
5. Draw line $\overleftrightarrow{CD}$.

Because $C$ and $D$ are each reached by equal-radius circles centered at $A$ and $B$, we have $CA=CB$ and $DA=DB$. The line through them is the perpendicular bisector of $\overline{AB}$. The radius must be greater than $AB/2$ so that the two circles have two distinct intersections; if it equals $AB/2$, they touch at one point and do not determine a line. Figure 12.3 shows the equal-radius arcs and the resulting perpendicular bisector.

<img src="figures/figure_12_3_perpendicular_bisector_construction.svg" />

*Figure 12.3. Equal-radius arcs meet at C and D; the line through C and D is the perpendicular bisector of AB.*

### Example 3 — Why must the arc radius exceed half the segment?

A segment has length 10 units. Explain why a compass radius of 4 units cannot produce the two intersection points needed for its perpendicular bisector, while a radius of 6 units can.

**Solution.** The centers are 10 units apart. Two circles of equal radius intersect in two points only when the distance between centers is less than twice the radius. With radius 4, the sum of the radii is 8, so the circles do not meet. With radius 6, the sum is 12, which exceeds 10; because the radii are equal, the circles meet at two points. Those two points determine the perpendicular bisector.

## 6. The perpendicular-bisector theorem and its converse

The **perpendicular-bisector theorem** states that every point on the perpendicular bisector of $\overline{AB}$ is equidistant from $A$ and $B$. Its converse states that every point equidistant from $A$ and $B$ lies on the perpendicular bisector of $\overline{AB}$. In set notation, the locus is

$$
\mathcal{L}_{AB}=\lbrace P\mid PA=PB\rbrace.
$$

For the forward direction, let $M$ be the midpoint of $AB$ and let $P$ lie on the perpendicular bisector. Triangles $PMA$ and $PMB$ are right triangles; $PM$ is common and $MA=MB$. They are congruent by SAS (or by the right-triangle leg-leg criterion), so $PA=PB$.

For the converse, suppose $PA=PB$, and let $M$ be the midpoint of $AB$. If $P=M$, it lies on the perpendicular bisector immediately. Otherwise, compare triangles $PMA$ and $PMB$: $PA=PB$ by the condition, $MA=MB$ by the midpoint definition, and $PM$ is common. The triangles are congruent by SSS, so $\angle PMA=\angle PMB$. These angles form a linear pair, so equal supplementary angles are each $90^\circ$. Therefore $PM\perp AB$, and $P$ lies on the perpendicular bisector. Thus the locus of points equidistant from two fixed points is exactly their perpendicular bisector.

### Example 4 — Test whether a point lies on a perpendicular bisector

The perpendicular bisector of $\overline{AB}$ is line $m$. A point $P$ lies on $m$, and $PA=8.6$ cm. Find $PB$ and explain why.

**Solution.** Since every point on the perpendicular bisector is equidistant from the endpoints, $PB=PA=8.6$ cm.

## 7. Copying an angle

To copy an angle such as $\angle DAE$ at a new vertex $P$ on a given initial ray:

1. With center $A$, draw an arc that crosses the two sides of the original angle at $D$ and $E$.
2. With the same radius and center $P$, draw an arc that crosses the new initial ray at $D'$. The two arc radii are equal, so $AD=PD'$.
3. Set the compass width to the chord $DE$.
4. With center $D'$, mark that chord on the new arc at $E'$ on the chosen side of the initial ray.
5. Draw ray $\overrightarrow{PE'}$.

The triangles $ADE$ and $PD'E'$ have three pairs of equal sides: $AD=PD'$, $AE=PE'$, and $DE=D'E'$. They are congruent by SSS, so the copied angle equals the original angle. Figure 12.4 illustrates the equal arc radii and the transferred chord.

<img src="figures/figure_12_4_copy_an_angle.svg" />

*Figure 12.4. The compass transfers the arc radius and the chord between the arc intersections to copy an angle.*

### Example 5 — Copy a 68° angle

A given angle measures $68^\circ$. A new ray begins at $P$. After copying the angle by compass and straightedge, what is the measure of the new angle?

**Solution.** The construction produces a congruent angle, so the new angle also measures $68^\circ$. No protractor is needed to transfer it.

## 8. Constructing an angle bisector

To bisect $\angle XOY$:

1. With center $O$, draw an arc crossing the two sides at $U$ and $V$.
2. Use one fixed compass radius, greater than half of $UV$, to draw arcs centered at $U$ and $V$.
3. Let the arcs intersect at $W$ inside the angle.
4. Draw ray $\overrightarrow{OW}$.

The construction gives $OU=OV$ because both are radii of the first arc, $UW=VW$ because the second two arcs have the same radius, and $OW$ is common. Thus triangles $OUW$ and $OVW$ are congruent by SSS. Corresponding angles at $O$ are equal, so $OW$ bisects $\angle XOY$. Figure 12.5 shows the construction arcs and the bisector ray.

<img src="figures/figure_12_5_angle_bisector_construction.svg" />

*Figure 12.5. Equal-radius arcs from U and V meet at W; ray OW bisects the angle.*

### Example 6 — Bisect a 74° angle

An angle measures $74^\circ$. It is bisected by a constructed ray. Find the measure of each smaller angle.

**Solution.** The two angles are congruent and their measures sum to $74^\circ$. Each measures $74^\circ/2=37^\circ$.

## 9. The angle-bisector locus theorem

A point inside an angle lies on its internal angle bisector if and only if its perpendicular distances to the two side lines are equal. The perpendicular distance is measured along a segment that meets the side line at a right angle; a slanted segment is not the distance from a point to a line.

For the forward direction, let $P$ lie on the internal bisector of $\angle A$. Drop perpendiculars from $P$ to the two side lines, meeting them at $M$ and $N$. The right triangles $APM$ and $APN$ have common hypotenuse $AP$ and equal acute angles at $A$, so they are congruent; therefore $PM=PN$.

For the converse, suppose $P$ is inside the angle and $PM=PN$. The right triangles $APM$ and $APN$ have equal hypotenuses $AP$ and an equal leg $PM=PN$. They are congruent by HL, so the angles at $A$ are equal and $AP$ is the angle bisector. For two intersecting full lines, the complete locus of points equidistant from both lines consists of both angle bisectors, internal and external. If $P$ is restricted to the interior of a particular angle, only that angle’s internal bisector is relevant:

### Example 7 — Equal distances from the sides of an angle

A point $P$ lies inside $\angle ABC$. The perpendicular distance from $P$ to ray $BA$ is 3.2 cm and its perpendicular distance to ray $BC$ is also 3.2 cm. What can be concluded?

**Solution.** Since $P$ is inside the angle and has equal perpendicular distances to its two sides, it lies on the internal angle bisector of $\angle ABC$.

## 10. Constructing a perpendicular at a point on a line

Let $P$ lie on line $\ell$. Choose points $A$ and $B$ on $\ell$, one on each side of $P$, so that $PA=PB$. Draw equal-radius arcs centered at $A$ and $B$, with radius greater than $AP$. Let their intersections be $C$ and $D$, and draw line $CD$.

The line $CD$ is the perpendicular bisector of $AB$. Because $P$ is the midpoint of $AB$, it lies on that perpendicular bisector. Thus $CD$ passes through $P$ and is perpendicular to $\ell$. Figure 12.6 shows the construction.

<img src="figures/figure_12_6_perpendicular_at_point.svg" />

*Figure 12.6. A perpendicular bisector of AB passes through P because P is the midpoint of AB.*

### Example 8 — Construct a right angle at a marked point

A point $P$ lies on line $\ell$. State how to construct a line through $P$ perpendicular to $\ell$, and name the fact that guarantees it passes through $P$.

**Solution.** Mark equal points $A$ and $B$ on $\ell$ on opposite sides of $P$. Construct the perpendicular bisector of $AB$. It passes through $P$ because $PA=PB$, so $P$ is the midpoint.

## 11. Constructing a perpendicular from an external point

Let $P$ be outside line $\ell$:

1. Draw a circle centered at $P$ large enough to intersect $\ell$ at two points, $A$ and $B$.
2. Since $A$ and $B$ lie on the circle, $PA=PB$.
3. Construct the perpendicular bisector of $AB$ using equal-radius arcs centered at $A$ and $B$.
4. The resulting line passes through $P$, because $P$ is equidistant from $A$ and $B$, and it is perpendicular to $\ell$ because it is the perpendicular bisector of segment $AB$.

The foot $F$ of the perpendicular is the closest point on line $\ell$ to $P$. Figure 12.7 shows the circle that creates $A$ and $B$, followed by the perpendicular-bisector construction.

<img src="figures/figure_12_7_perpendicular_from_external_point.svg" />

*Figure 12.7. The perpendicular bisector of AB passes through external point P and meets line ℓ at the foot F.*

### Example 9 — Why does the constructed perpendicular pass through P?

A circle centered at $P$ meets line $\ell$ at $A$ and $B$. Explain why constructing the perpendicular bisector of $AB$ produces a line through $P$.

**Solution.** $PA$ and $PB$ are radii of the same circle, so $PA=PB$. By the converse of the perpendicular-bisector theorem, $P$ lies on the perpendicular bisector of $AB$. Therefore the constructed line passes through $P$.

## 12. Constructing a parallel through an external point

Given a line $\ell$ and a point $P$ not on it:

1. Choose a point $A$ on $\ell$ and draw transversal $AP$.
2. At $A$, identify the angle formed by $\ell$ and transversal $AP$ in the region between the intended parallel and $\ell$.
3. At $P$, use the angle-copy construction with ray $PA$ as one side. Copy the alternate-interior angle on the side that places the new ray in the same interior region.
4. Draw the new line through $P$ along that copied ray.

The alternate-interior angles are congruent by construction. By the converse of the alternate-interior-angle theorem, the two lines are parallel. The placement of the copied angle matters: copying the supplementary angle on the wrong side can produce a line in the wrong direction. Figure 12.8 shows the intended placement.

<img src="figures/figure_12_8_parallel_through_point.svg" />

*Figure 12.8. Copying an alternate-interior angle at P constructs a line parallel to the original line.*

### Example 10 — Justify a constructed parallel

A line through $P$ is constructed so that a pair of alternate-interior angles formed by a transversal are congruent. What theorem proves that the two lines are parallel?

**Solution.** The converse of the alternate-interior-angle theorem states that if a pair of alternate-interior angles are congruent, then the two lines are parallel.

## 13. Constructing standard angles

An equilateral triangle can be constructed from a segment $\overline{AB}$ by drawing one circle centered at $A$ with radius $AB$ and another centered at $B$ with the same radius. Let an intersection be $C$. Then $AB=AC=BC$, so triangle $ABC$ is equilateral. Each angle measures $60^\circ$ by the triangle angle-sum theorem.

A $30^\circ$ angle can be constructed by bisecting a constructed $60^\circ$ angle. A $90^\circ$ angle is constructed by making a perpendicular. A $45^\circ$ angle is obtained by bisecting a right angle. These constructions use no protractor. Figure 12.9 shows the equilateral-triangle construction that produces a $60^\circ$ angle.

<img src="figures/figure_12_9_equilateral_triangle.svg" />

*Figure 12.9. Two circles with radius AB meet at C, producing an equilateral triangle and three 60° angles.*

### Example 11 — Construct a 15° angle

Describe one sequence of standard constructions that produces a $15^\circ$ angle.

**Solution.** Construct a $60^\circ$ angle, bisect it to get $30^\circ$, then bisect the $30^\circ$ angle to get $15^\circ$.

## 14. Constructing a triangle from SSS data

To construct a triangle with three given side lengths $a$, $b$, and $c$:

1. Draw the base side of length $c$ as segment $AB$.
2. Draw a circle centered at $A$ with radius $b$.
3. Draw a circle centered at $B$ with radius $a$.
4. Choose an intersection $C$ of the two circles and join $AC$ and $BC$.

The radii guarantee $AC=b$ and $BC=a$, while the base gives $AB=c$. The two possible circle intersections, when there are two, produce mirror-image triangles on opposite sides of $AB$; they are congruent. A nondegenerate triangle exists exactly when the triangle inequalities hold: each side length is less than the sum of the other two and greater than their difference. Figure 12.10 shows the SSS construction beside an SAS construction.

<img src="figures/figure_12_10_triangle_constructions_sss_sas.svg" />

*Figure 12.10. SSS locates the third vertex by two circle intersections; SAS fixes the included angle and the two adjacent side lengths.*

### Example 12 — Test SSS feasibility

Can a triangle with side lengths 4 cm, 5 cm, and 10 cm be constructed? Can a triangle with side lengths 5 cm, 6 cm, and 7 cm be constructed?

**Solution.** The first set is impossible because $4+5<10$. The second is possible because $5+6>7$, $5+7>6$, and $6+7>5$. For the second, draw a base of length 6 cm, a circle of radius 5 cm from one endpoint, and a circle of radius 7 cm from the other endpoint; their intersection determines the third vertex.

## 15. Constructing a triangle from SAS data

When two side lengths and their **included angle** are given, draw the included angle first. On one ray mark the first side length with the compass; on the other ray mark the second side length. Join the two marked endpoints. The included angle is the angle between the two known sides.

SAS determines a unique triangle up to congruence. If the given angle is not between the two given sides, the data are not SAS; they may instead be SSA and can be ambiguous. Do not call a construction SAS unless the included angle is actually specified.

### Example 13 — Construct a triangle with sides 6 cm and 4 cm and included angle 60°

Describe the construction and state why the data determine one triangle up to congruence.

**Solution.** Construct a $60^\circ$ angle at $A$ (for example, from an equilateral-triangle construction). Mark $AB=6$ cm on one ray and $AC=4$ cm on the other. Join $B$ to $C$. The two side lengths and their included angle determine the triangle by SAS, so any other triangle with the same data is congruent to it.

## 16. Constructing a triangle from ASA or AAS data

If two angles and one side are given, draw the known side first. At its endpoints, construct the two given angles so that their rays meet on the same side of the base. Their intersection is the third vertex. If the known side is not between the two known angles, the data are AAS; the same construction works after the two angles are placed at the correct vertices.

For a nondegenerate triangle, the two given angles must be positive and their sum must be less than $180^\circ$. The third angle is then fixed by the triangle angle-sum theorem. ASA and AAS each determine one triangle up to congruence. Figure 12.11 contrasts the two arrangements.

<img src="figures/figure_12_11_triangle_constructions_asa_aas.svg" />

*Figure 12.11. Two angles and a known side determine a triangle by ASA or AAS.*

### Example 14 — Find the third angle before constructing

A triangle is to be constructed with two angles measuring $52^\circ$ and $68^\circ$, and a specified side length. Find the third angle and state whether the angle data are feasible.

**Solution.** The third angle is $180^\circ-52^\circ-68^\circ=60^\circ$. Both given angles are positive and their sum is less than $180^\circ$, so a nondegenerate triangle can be constructed.

## 17. Feasibility, uniqueness, and the SSA ambiguity

The triangle inequality decides whether SSS data can produce a nondegenerate triangle. For side lengths $a$, $b$, and $c$, the required inequalities are

$$
a+b>c,\qquad a+c>b,\qquad b+c>a.
$$

SAS, ASA, and AAS determine a triangle uniquely up to congruence when their lengths and angles are feasible. AAA determines shape but not size: many similar triangles can have the same three angles and different side lengths.

SSA—two sides and a non-included angle—is not a general triangle-congruence criterion. Depending on the lengths and angle, the given data can produce no triangle, one triangle, or two noncongruent triangles. Geometrically, a ray at the known angle may meet a circle centered at the opposite known vertex zero, one, or two times. Figure 12.10 illustrates valid SSS and SAS constructions; SSA requires a separate feasibility check and does not guarantee uniqueness.

### Example 15 — An ambiguous SSA case

Let $AB=8$, let $\angle ABC=30^\circ$, and let $AC=5$. Explain why two different locations for $C$ can satisfy the data.

**Solution.** Draw the ray from $B$ that makes a $30^\circ$ angle with $BA$. The condition $AC=5$ requires $C$ to lie on the circle centered at $A$ with radius 5. In this case the ray crosses that circle twice, so there are two possible points $C$. They produce two noncongruent triangles with the same stated SSA data. Thus SSA does not guarantee a unique triangle.

## 18. What is a locus?

A **locus** is the complete set of all points that satisfy a stated geometric condition. The word “complete” matters: a locus is not just one example point, nor is it only the visible piece in a sketch. A locus statement has two directions:

- every point on the locus satisfies the condition;
- every point satisfying the condition lies on the locus.

A locus is the complete set of points that satisfy a stated condition, not just one example point. Distance conditions produce several familiar loci: all points a fixed distance from a point form a circle; all points equally distant from two points lie on the perpendicular bisector of the segment joining them; and all points equally distant from two intersecting lines lie on their angle bisectors. In the right-hand panel of Figure 12.12, the two blue lines are labeled $\ell_1$ and $\ell_2$, their intersection is $O$, and the sample point $P$ lies on a dashed angle bisector. The purple segments show the perpendicular distances from $P$ to the two blue lines; both distances are equal. The two dashed angle bisectors together form the complete locus.

<img src="figures/figure_12_12_three_basic_loci.svg" />

*Figure 12.12. The circle is the locus of points at distance d from O, and the perpendicular bisector of AB is the locus of points satisfying PA = PB. In the right panel, ℓ₁ and ℓ₂ are the intersecting blue lines, O is their intersection, and the sample point P lies on a dashed angle bisector; its perpendicular distances to ℓ₁ and ℓ₂ are equal.*

## 19. Locus of points at a fixed distance from a point

The locus of all points a fixed distance $d$ from a fixed point $O$ is a circle with center $O$ and radius $d$. Every point on the circle is exactly $d$ from $O$, and every point exactly $d$ from $O$ lies on the circle. In set notation,

$$
\mathcal{L}_{O}(d)=\lbrace P\mid OP=d\rbrace.
$$

The phrase “at most $d$” describes a disk, not a circle. “Less than $d$” describes the interior of the disk without its boundary. Distinguish exact distance from a maximum or minimum distance condition.

### Example 16 — Points 4 cm from a fixed point

Describe the locus of all points exactly 4 cm from point $O$.

**Solution.** It is the circle centered at $O$ with radius 4 cm. The disk inside the circle is not part of the locus because its points are closer than 4 cm to $O$.

## 20. Locus of points equidistant from two fixed points

For distinct fixed points $A$ and $B$, the locus of all points $P$ satisfying $PA=PB$ is the perpendicular bisector of $\overline{AB}$. This is precisely the perpendicular-bisector theorem and its converse from Section 6.

If a point is required to be equidistant from three noncollinear points $A$, $B$, and $C$, it must lie at the intersection of the perpendicular bisectors of $AB$ and $AC$. If those lines intersect, the intersection is the circumcenter of triangle $ABC$.

### Example 17 — Find the equal-distance locus

Two radio towers are at points $A$ and $B$. Describe the set of locations that are equally far from both towers.

**Solution.** The set is the perpendicular bisector of segment $AB$. A location on one side of that line is closer to one tower; a location on the other side is closer to the other tower.

## 21. Locus of points equidistant from two intersecting lines

For two intersecting lines, a point is equidistant from the lines when its perpendicular distances to them are equal. The complete locus consists of the two angle bisectors of the four angles formed by the lines: the internal bisector of one pair of vertical angles and the internal bisector of the other pair. These are the two perpendicular angle-bisector lines.

If the point is restricted to the interior of a particular angle, only that angle's internal bisector is relevant. The restriction must be stated; otherwise both bisectors belong to the full locus. If the side lines are $\ell_1$ and $\ell_2$, the distance condition is

$$
\mathcal{L}=\lbrace P\text{ inside }\angle A\mid d(P,\ell_1)=d(P,\ell_2)\rbrace.
$$

### Example 18 — Equal distance from two crossing roads

Two straight roads cross. A site must be equally far from both roads, measured by perpendicular distance. Describe the complete locus of possible sites.

**Solution.** The locus is the union of the two angle bisectors of the crossing lines. If the site must also lie in one specified quadrant, keep only the ray of the appropriate angle bisector in that quadrant.

## 22. Locus at a fixed distance from a line

For a fixed line $\ell$ and positive distance $d$, the set of points at perpendicular distance exactly $d$ from $\ell$ consists of two lines parallel to $\ell$, one on each side. Each is an offset line at distance $d$. In set notation,

$$
\mathcal{L}_{\ell}(d)=\lbrace P\mid d(P,\ell)=d\rbrace.
$$

If the problem restricts points to one side of $\ell$, only one of the two parallel lines is used. This differs from the set of points whose distance from $\ell$ is **at most** $d$, which is the strip between the two parallel lines, including their boundaries.

### Example 19 — A path 3 km from a straight boundary

A survey team must follow a path exactly 3 km from a straight property boundary, without crossing it. Describe the geometric locus for the path.

**Solution.** Construct the parallel line on the chosen side of the boundary at perpendicular distance 3 km. The other offset line is the locus on the opposite side and is excluded by the “without crossing” condition.

## 23. Intersections of loci solve combined conditions

When a point must satisfy two conditions, construct the locus of each condition and find their intersection. The number of solutions depends on the way the loci meet:

- no intersection means no solution;
- one intersection means one solution (for example, a tangent line and circle);
- two intersections mean two solutions.

For example, “equidistant from $A$ and $B$” gives the perpendicular bisector of $AB$, while “exactly $d$ from $C$” gives a circle centered at $C$ with radius $d$. The required point or points are their intersections. Figure 12.13 shows two solutions.

<img src="figures/figure_12_13_intersection_of_loci.svg" />

*Figure 12.13. The required points satisfy both loci: they lie on the perpendicular bisector of AB and on a circle centered at C.*

### Example 20 — Equidistant from two points and 5 units from a third

Construct all points $P$ such that $PA=PB$ and $PC=5$ units.

**Solution.** First construct the perpendicular bisector of $AB$. Then draw a circle centered at $C$ with radius 5. In the illustrated configuration, the circle intersects the perpendicular bisector twice, so there are two solutions. If the circle were tangent to the line there would be one, and if it missed the line there would be none.

## 24. Circumcenter and incenter as loci intersections

The **circumcenter** of a triangle is the point equidistant from all three vertices. Construct the perpendicular bisectors of two sides; their intersection is the circumcenter $O$. The third perpendicular bisector passes through the same point. A circle centered at $O$ through one vertex passes through all three vertices and is the **circumcircle**.

The **incenter** is the point equidistant from all three side lines. Construct the internal angle bisectors of two angles; their intersection is the incenter $I$. The third internal angle bisector passes through $I$. A circle centered at $I$ and tangent to one side is tangent to all three sides; it is the **incircle**.

For an acute triangle, the circumcenter lies inside the triangle. For an obtuse triangle it lies outside; for a right triangle it is the midpoint of the hypotenuse. The incenter of every nondegenerate triangle lies inside the triangle. Figure 12.14 contrasts the two centers and the loci that define them.

<img src="figures/figure_12_14_circumcenter_incenter_as_loci.svg" />

*Figure 12.14. All three perpendicular bisectors meet at circumcenter O; all three internal angle bisectors run from a vertex to the opposite side and meet at incenter I.*

### Example 21 — Construct the circumcenter

Describe a construction for the circumcenter of a nondegenerate triangle $ABC$ and explain why the result is equidistant from all three vertices.

**Solution.** Construct the perpendicular bisectors of $AB$ and $BC$; let them meet at $O$. Since $O$ lies on the perpendicular bisector of $AB$, $OA=OB$. Since it lies on the perpendicular bisector of $BC$, $OB=OC$. Therefore $OA=OB=OC$, so $O$ is the circumcenter.

### Example 22 — Construct the incenter

Describe a construction for the incenter and explain why a circle centered there is tangent to all three side lines.

**Solution.** Construct the internal angle bisectors of two angles of the triangle and let them meet at $I$. A point on an angle bisector is equidistant from its two side lines, so $I$ has equal perpendicular distances from all three sides. A circle centered at $I$ with radius equal to that common distance is tangent to each side line; it is the incircle.

## 25. What a Euclidean proof must contain

A **proof** is a logical chain showing that a conclusion follows from given information, definitions, postulates, and previously proved theorems. A diagram helps identify relationships, but a picture alone does not prove that segments are equal, lines are parallel, or angles are right angles.

A statement-and-reason proof has two columns:

| Statement | Reason |
|---|---|
| A fact or conclusion | Given, definition, construction, postulate, or theorem that justifies it |

A proof should be complete enough that every step can be checked. Do not write “obvious from the diagram.” Name the property: common side, radius of the same circle, midpoint definition, linear pair, corresponding parts of congruent triangles, or a specific theorem.

### Example 23 — Organize a short proof

Given that $M$ is the midpoint of $\overline{AB}$, show that $AM=MB$.

**Solution.**

| Statement | Reason |
|---|---|
| $M$ is the midpoint of $AB$. | Given |
| $M$ lies on $AB$. | Definition of midpoint |
| $AM=MB$. | Definition of midpoint |

The conclusion is part of the definition; no measurement from the sketch is needed.

## 26. Proving that a construction works

A construction proof connects the operations to the required result. For an angle bisector, the equal compass radii create $OU=OV$ and $UW=VW$; the common segment is $OW$. SSS congruence then gives equal angles at $O$. For a perpendicular bisector, the intersection points of equal-radius circles are equidistant from the two endpoints; the perpendicular-bisector locus theorem places both points on the same perpendicular bisector.

The proof is not “the lines look symmetric.” It is the chain of equalities that the compass operations guarantee, followed by a theorem that converts those equalities into the desired geometric property.

### Example 24 — Prove the constructed ray bisects the angle

In the construction of Section 8, $OU=OV$, $UW=VW$, and $OW$ is common. Prove that $OW$ bisects $\angle UOV$.

**Solution.** Triangles $OUW$ and $OVW$ are congruent by SSS. Therefore their corresponding angles at $O$ are equal: $\angle UOW=\angle WOV$. By definition, ray $OW$ bisects $\angle UOV$.

### Example 25 — Prove that the equal-arc construction gives a perpendicular bisector

Equal-radius circles centered at $A$ and $B$ meet at distinct points $C$ and $D$. Explain why line $CD$ is the perpendicular bisector of $AB$.

**Solution.** Since $C$ lies on both circles, $CA=CB$. Similarly, $DA=DB$. By the converse of the perpendicular-bisector theorem, both $C$ and $D$ lie on the perpendicular bisector of $AB$. Two distinct points determine a unique line, so line $CD$ is that perpendicular bisector.

## 27. Multi-step Euclidean proof: the median of an isosceles triangle

A **median** of a triangle joins a vertex to the midpoint of the opposite side. In an isosceles triangle, the median from the vertex between the equal sides is also an altitude and an angle bisector. The proof uses triangle congruence and a linear-pair argument, not the appearance of the diagram.

Let $AB=AC$ and let $M$ be the midpoint of $BC$. Compare triangles $ABM$ and $ACM$:

- $AB=AC$ by the given information;
- $BM=CM$ because $M$ is the midpoint;
- $AM=AM$ by the reflexive property.

The triangles are congruent by SSS. Therefore $\angle AMB=\angle AMC$. These angles form a linear pair because $B$, $M$, and $C$ are collinear. Equal supplementary angles are each $90^\circ$, so $AM\perp BC$. The same triangle congruence also gives $\angle BAM=\angle MAC$, so $AM$ bisects the vertex angle. Figure 12.15 marks the equal sides, equal base halves, and right angle.

<img src="figures/figure_12_15_isosceles_median_altitude_proof.svg" />

*Figure 12.15. In an isosceles triangle, the median from the apex is perpendicular to the base and bisects the apex angle.*

### Example 26 — Complete the proof that $AM$ is an altitude

Given $AB=AC$ and $BM=MC$, prove $AM\perp BC$.

**Solution.**

| Statement | Reason |
|---|---|
| $AB=AC$ | Given |
| $BM=MC$ | Given; M is the midpoint of BC |
| $AM=AM$ | Reflexive property |
| $\triangle ABM\cong\triangle ACM$ | SSS |
| $\angle AMB=\angle AMC$ | Corresponding parts of congruent triangles |
| $\angle AMB$ and $\angle AMC$ are supplementary | Linear pair; B, M, and C are collinear |
| Each angle is $90^\circ$ | Equal supplementary angles are right angles |
| $AM\perp BC$ | Definition of perpendicular lines |

## 28. The converse and why the direction of a theorem matters

The converse of the isosceles-median result is also true: if $M$ is the midpoint of $BC$ and $AM\perp BC$, then $AB=AC$. Triangles $ABM$ and $ACM$ are right triangles with $AM$ common and $BM=CM$, so they are congruent by SAS (or by the right-triangle leg-leg criterion). Corresponding hypotenuses are equal, giving $AB=AC$.

A theorem and its converse are separate statements. If “$P$ is on the perpendicular bisector, then $PA=PB$” is true, the reverse statement must still be justified by the converse theorem. Do not reverse an implication simply because the diagram appears symmetric.

### Example 27 — Use the converse

In triangle $ABC$, point $M$ is the midpoint of $BC$ and $AM\perp BC$. What can be concluded about $AB$ and $AC$?

**Solution.** The right triangles $ABM$ and $ACM$ have $AM$ common, $BM=CM$, and equal right angles at $M$. They are congruent, so the corresponding hypotenuses are equal: $AB=AC$. Therefore $ABC$ is isosceles.

## 29. A strategy for synthesis problems and common errors

A synthesis problem combines more than one construction, locus, or theorem. Use the conditions one at a time:

1. Translate each verbal condition into a locus or a known geometric relationship.
2. Construct each locus with the appropriate compass-and-straightedge operations.
3. Mark every intersection that satisfies all conditions; do not assume there is always exactly one.
4. Prove that each candidate satisfies every condition and explain why no other candidates exist.

Common errors include using a ruler measurement instead of transferring a length, using a compass opening that produces no two intersections, copying the wrong side of an angle, calling SSA a unique triangle criterion, treating a sketch as proof, and confusing “at distance $d$” with “at most distance $d$.” When a construction has two possible intersections, state whether both are valid or whether a condition selects one.

### Example 28 — A point in a park with two distance conditions

Point $P$ must be exactly 4 units from a fountain $C$ and equally far from two gates $A$ and $B$. Give a construction and explain how many candidate locations are possible in the illustrated case.

**Solution.** Construct the perpendicular bisector of $AB$. Draw a circle centered at $C$ with radius 4. The intersection points satisfy both conditions. In a secant configuration there are two candidate locations; if the circle is tangent to the perpendicular bisector there is one, and if it does not meet the line there are none. Each candidate must be checked against any additional restrictions such as lying inside the park.

## 30. Chapter summary

- A compass transfers distances and draws circles; an unmarked straightedge draws lines; exact intersections create new points.
- Copying a segment preserves its compass width. Copying an angle uses equal arc radii and an equal chord.
- Equal-radius arc intersections construct perpendicular bisectors; equal-distance points form the perpendicular-bisector locus.
- Equal-radius arcs from points on the sides construct an angle bisector; points on an internal angle bisector are equidistant from the side lines.
- Perpendiculars and parallels are constructed and justified by perpendicular-bisector, angle-copy, and alternate-interior-angle theorems.
- SSS, SAS, ASA, and AAS determine triangles up to congruence under their feasibility conditions. SSA is not a general uniqueness criterion; AAA fixes shape but not size.
- A locus is the complete set of points satisfying a condition. Intersections of loci solve combined geometric conditions.
- The circumcenter is the intersection of perpendicular bisectors; the incenter is the intersection of internal angle bisectors.
- A proof must cite givens, definitions, postulates, and theorems. A diagram supports reasoning but does not replace it.

---

## Exercises

Use an unmarked straightedge and compass for construction questions. Show the construction marks or describe each operation in order. For proof questions, state the given information and justify every step. Unless stated otherwise, work in the Euclidean plane and consider nondegenerate figures.

1. A segment $AB$ and a ray with endpoint $P$ are given. Describe how to construct $PQ=AB$ and name the compass fact that guarantees equality.
2. A segment $AB$ is 12 cm long. What condition must the compass radius satisfy to produce two distinct intersections in the standard perpendicular-bisector construction? Explain what happens when the radius is exactly 6 cm.
3. Equal-radius circles centered at $A$ and $B$ meet at $C$ and $D$. State two equalities guaranteed by the construction and identify the locus containing $C$ and $D$.
4. A point $P$ lies on the perpendicular bisector of $AB$. If $PA=9.3$ cm, find $PB$ and justify the answer.
5. Describe how to copy an angle at a new vertex. Explain why the resulting angle is congruent to the original.
6. An angle measures $116^\circ$. It is bisected. Find the measure of each half-angle.
7. A point $P$ lies on line $\ell$. Describe how to construct a perpendicular to $\ell$ through $P$ using two equal points on the line.
8. A point $P$ is outside line $\ell$. Explain how a circle centered at $P$ helps construct the perpendicular from $P$ to $\ell$.
9. A constructed line through $P$ makes an alternate-interior angle congruent to the angle made by a transversal with line $\ell$. What conclusion follows?
10. Describe how to construct an equilateral triangle on a given segment $AB$. Why are all three sides equal?
11. Determine whether a triangle with side lengths 4, 6, and 11 exists. Justify your answer.
12. A triangle has side lengths 5, 6, and 8. Describe an SSS construction and state how many intersection choices may occur.
13. Two sides and their included angle are given. Name the construction criterion and explain why the angle must be included.
14. Two angles of a triangle are $47^\circ$ and $73^\circ$. Find the third angle and state whether ASA/AAS data with any positive specified side are feasible.
15. Explain why three angle measures alone do not determine one unique triangle up to congruence.
16. In an SSA construction, a ray intersects the required circle twice. How many triangles are possible, and why does this show that SSA is not a general congruence criterion?
17. Describe the locus of all points exactly 6 cm from a fixed point $O$.
18. Describe the locus of all points equidistant from distinct fixed points $A$ and $B$.
19. Two full lines intersect. Describe the complete locus of points equidistant from both lines.
20. Describe the locus of points exactly 2 km from a straight road. How does the answer change if sites are restricted to one side of the road?
21. A circle intersects the perpendicular bisector of $AB$ in two points. What two conditions does each intersection satisfy?
22. If two perpendicular bisectors of a nondegenerate triangle meet at $O$, explain why $O$ is equidistant from all three vertices.
23. Describe how to construct the incenter and explain why the incircle is tangent to all three side lines.
24. A point is inside an angle and has equal perpendicular distances to its two side lines. What can be concluded about its position?
25. Given that $M$ is the midpoint of $AB$, write a short statement-and-reason proof that $AM=MB$.
26. Given $AB=AC$ and $M$ is the midpoint of $BC$, list the three side equalities used to prove $\triangle ABM\cong\triangle ACM$ by SSS.
27. Complete the reasoning: congruent triangles give $\angle AMB=\angle AMC$; the angles form a linear pair. What follows about each angle and about $AM$?
28. Given that $M$ is the midpoint of $BC$ and $AM\perp BC$, prove that $AB=AC$.
29. A student says, “If $PA=PB$, then $P$ is on the perpendicular bisector of $AB$ because the diagram looks symmetric.” Rewrite the justification using a theorem.
30. Explain why the converse of a theorem must be proved separately and give one example from this chapter.
31. A student copies an angle but chooses the wrong intersection of the chord-transfer circle and the new arc. What should be checked before joining the new vertex to that point?
32. A line is drawn through the intersection of two equal-radius circles. Explain why the two circle intersections, not just one of them, are needed to determine the perpendicular bisector.
33. A point must be at distance 5 from $C$ and equidistant from $A$ and $B$. State the two loci to construct.
34. In Exercise 33, the circle is tangent to the perpendicular bisector. How many candidate points are there? What if the circle does not meet the line?
35. In an isosceles triangle, $AB=AC$ and $M$ is the midpoint of $BC$. Besides being perpendicular to $BC$, what other property of $AM$ follows from the SSS proof?
36. A student describes the set of points “within 4 units of a line” as two parallel lines. Correct the statement and distinguish it from the locus “exactly 4 units from the line.”

## Selected answers

1. Set the compass to $AB$; with center $P$, draw an arc crossing the ray at $Q$. Both lengths are radii with the same opening, so $PQ=AB$.
2. The radius must be greater than 6 cm. At exactly 6 cm the two circles touch at the midpoint of the segment; greater than 6 cm gives two distinct intersections.
3. $CA=CB$ and $DA=DB$. Both $C$ and $D$ lie on the perpendicular bisector of $AB$.
4. $PB=9.3$ cm by the perpendicular-bisector theorem.
5. Draw equal-radius arcs at the original and new vertices, then transfer the chord between the original arc intersections. SSS makes the two angle-defining triangles congruent.
6. $58^\circ$.
7. Choose $A$ and $B$ on the line with $PA=PB$; construct the perpendicular bisector of $AB$. It passes through midpoint $P$.
8. A circle centered at $P$ meets the line at $A,B$, so $PA=PB$. The perpendicular bisector of $AB$ therefore passes through $P$ and is perpendicular to the line.
9. The two lines are parallel by the converse of the alternate-interior-angle theorem.
10. Draw circles centered at $A$ and $B$, both radius $AB$; choose an intersection $C$. Then $AB=AC=BC$.
11. No. $4+6=10<11$, so the triangle inequality fails.
12. Draw base 6; circles with radii 5 and 8 from its endpoints meet in two points in the nondegenerate case. The two choices are mirror images and congruent.
13. SAS. The angle must be between the two given sides; otherwise the data are SSA and can be ambiguous.
14. The third angle is $60^\circ$. The two given angles sum to $120^\circ<180^\circ$, so the angle data are feasible with any positive given side.
15. AAA determines shape but not scale; similar triangles of different sizes share the same angle measures.
16. Two triangles are possible because each of the two circle-ray intersections is a valid location for the third vertex. SSA does not guarantee uniqueness.
17. A circle centered at $O$ with radius 6 cm.
18. The perpendicular bisector of $AB$.
19. The two angle bisectors of the intersecting lines.
20. Two parallel lines, one on each side; with a one-side restriction, keep only the parallel on that side.
21. Each point is equidistant from $A$ and $B$, and exactly the specified radius from the circle's center.
22. $OA=OB$ and $OB=OC$ by the perpendicular-bisector theorem, so $OA=OB=OC$.
23. Construct two internal angle bisectors; their intersection $I$ is equidistant from all three side lines. A circle centered at $I$ with that common perpendicular distance is tangent to each side.
24. It lies on the internal angle bisector.
25. $M$ is the midpoint (given); by definition of midpoint, $AM=MB$.
26. $AB=AC$ (given), $BM=CM$ (midpoint), and $AM=AM$ (reflexive property).
27. Equal angles in a linear pair are each $90^\circ$; therefore $AM\perp BC$.
28. Triangles $ABM$ and $ACM$ are right, have $AM$ common and $BM=CM$. They are congruent by SAS (or leg-leg right-triangle congruence), so $AB=AC$.
29. Since $PA=PB$, the converse of the perpendicular-bisector theorem places $P$ on the perpendicular bisector of $AB$.
30. A statement and its reverse are different logical claims. Example: points on a perpendicular bisector are equidistant from endpoints, and the converse must be justified separately.
31. Choose the intersection on the specified side of the new initial ray so that the copied angle has the intended orientation.
32. One intersection only gives one equidistant point; two distinct equidistant points determine the entire perpendicular-bisector line.
33. The circle centered at $C$ with radius 5 and the perpendicular bisector of $AB$.
34. One candidate point for tangency; zero if the circle misses the line.
35. $AM$ also bisects the vertex angle, because corresponding angles in the SSS-congruent triangles are equal.
36. “Within 4 units” is the strip between two parallel lines (including boundaries). “Exactly 4 units” is only the two boundary parallels.
