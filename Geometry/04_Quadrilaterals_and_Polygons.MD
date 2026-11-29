# Geometry 04 — Quadrilaterals and Polygons

## 1. Introduction

Triangles provide the basic building blocks for many plane figures. A polygon can be divided into triangles, and the angle relationships within those triangles lead to general formulas for polygons with any number of sides. Quadrilaterals have additional structure: parallel sides, equal sides, right angles, and diagonals distinguish several important families.

This chapter studies convex polygons, their interior and exterior angles, and the defining properties of common quadrilaterals. Perimeter and area are intentionally reserved for Chapter 05; similarity and scale are developed in Chapter 06.

### Learning objectives

By the end of this chapter, you should be able to:

- identify the vertices, sides, angles, and diagonals of a polygon;
- distinguish convex and concave polygons and recognize regular polygons;
- derive and use the interior-angle-sum formula for a convex polygon;
- calculate each interior and exterior angle of a regular polygon;
- determine the number of diagonals in a convex polygon;
- use the angle sum and diagonal properties of quadrilaterals;
- classify parallelograms, rectangles, rhombi, squares, and trapezoids;
- apply and justify key properties and converses for quadrilaterals;
- distinguish what a diagram marks as given from what must be proved.

### Prerequisites and conventions

You should know the triangle angle-sum theorem, triangle congruence criteria, parallel-line angle relationships, and basic algebra from Chapters 01–03. Unless a section says otherwise, polygons in this chapter are **simple and convex**: their sides do not cross, and every interior angle is less than $180^\circ$. Vertices are named consecutively around the boundary. For example, in quadrilateral $ABCD$, the sides are $AB$, $BC$, $CD$, and $DA$.

**Trapezoid convention.** Textbooks use two definitions. In this chapter, a **trapezoid has exactly one pair of parallel opposite sides**. A parallelogram therefore is not called a trapezoid here. This convention is stated explicitly so that results are not confused across books.

## 2. Polygons and their parts

A **polygon** is a closed plane figure formed by a finite sequence of straight segments. The segments are its **sides**, their endpoints are its **vertices**, and the angles inside the figure are its **interior angles**. A polygon with $n$ sides is an **$n$-gon**. The first few names are triangle (3 sides), quadrilateral (4), pentagon (5), hexagon (6), heptagon (7), and octagon (8).

A **diagonal** joins two nonadjacent vertices. It lies inside a convex polygon, although a diagonal of a concave polygon may partly lie outside the figure. A side joins adjacent vertices and is not a diagonal.

<img src="figures/figure_04_1_polygon_parts.svg" />

*Figure 4.1. A convex pentagon and a concave polygon, with vertices, a side, an interior angle, and a diagonal identified.*

### Example 1 — Count the sides and diagonals from one vertex

A convex heptagon has seven sides. How many diagonals can be drawn from one vertex?

**Solution.** From a chosen vertex, segments to its two adjacent vertices are sides, and a segment to itself is not allowed. The remaining $7-3=4$ vertices are nonadjacent. Therefore four diagonals can be drawn from that vertex.

## 3. Convex, concave, and regular polygons

A **convex polygon** has every interior angle less than $180^\circ$; equivalently, every diagonal lies inside or on the boundary of the polygon. A **concave polygon** has at least one interior angle greater than $180^\circ$, and at least one diagonal lies partly outside it. A self-intersecting star outline is not a simple polygon under the convention used here.

A **regular polygon** is both equilateral (all sides equal) and equiangular (all interior angles equal). Equal side lengths alone do not make a polygon regular. A nonregular polygon may have some, but not all, of its sides or angles equal.

For a regular convex polygon, symmetry makes every interior angle and every exterior turning angle equal. The formulas in Sections 5–7 follow from this fact and the polygon angle-sum theorems.

## 4. Triangulating a convex polygon

Choose one vertex of a convex polygon and draw every diagonal from that vertex to the nonadjacent vertices. These diagonals divide the polygon into triangles that do not overlap in their interiors. An $n$-gon is divided into exactly $n-2$ triangles.

For example, drawing three diagonals from one vertex of a convex hexagon creates four triangles. The number of triangles depends on the number of sides, not on the shape or size of the polygon.

<img src="figures/figure_04_2_polygon_triangulation.svg" />

*Figure 4.2. Drawing diagonals from one vertex divides a convex hexagon into four triangles.*

## 5. Interior-angle sum of a convex polygon

**Polygon interior-angle-sum theorem.** The sum of the interior angle measures of a convex $n$-gon is

$$
S_{\mathrm{int}}=(n-2)\cdot180^\circ.
$$

**Reason.** A convex $n$-gon can be divided from one vertex into $n-2$ nonoverlapping triangles. Each triangle has angle sum $180^\circ$. The triangle angles together are exactly the polygon's interior angles, so the total is $(n-2)\cdot180^\circ$.

The formula is for the **sum**, not for each angle separately. It applies to regular and nonregular convex polygons alike.

### Example 2 — Find a pentagon's interior-angle sum

Find the sum of the interior angles of a convex pentagon.

**Solution.** A pentagon has $n=5$ sides:

$$
S_{\mathrm{int}}=(5-2)\cdot180^\circ=540^\circ.
$$

### Example 3 — Find the number of sides from the angle sum

The interior angles of a convex polygon sum to $1{,}260^\circ$. How many sides does it have?

**Solution.** Set the sum equal to the formula:

$$
(n-2)\cdot180=1260.
$$

Dividing by 180 gives $n-2=7$, so $n=9$. The polygon is a nonagon.

## 6. Each interior angle of a regular polygon

Because a regular $n$-gon has $n$ equal interior angles, each angle is the total interior-angle sum divided by $n$:

$$
I=\frac{(n-2)\cdot180^\circ}{n}.
$$

An equivalent form is

$$
I=180^\circ-\frac{360^\circ}{n}.
$$

These formulas apply only when all interior angles are equal. For a nonregular polygon, the sum formula still works, but the individual angles may differ.

<img src="figures/figure_04_3_regular_polygon_angles.svg" />

*Figure 4.3. A regular pentagon has five equal interior angles and equal exterior turning angles.*

### Example 4 — Find each angle of a regular octagon

Find each interior angle of a regular octagon.

**Solution.** Use $n=8$:

$$
I=\frac{(8-2)\cdot180^\circ}{8}=135^\circ.
$$

Each interior angle measures $135^\circ$.

### Example 5 — Find the number of sides from one regular interior angle

Each interior angle of a regular polygon measures $150^\circ$. Find the number of sides.

**Solution.** Use the regular-polygon formula:

$$
150=180-\frac{360}{n}.
$$

Thus $360/n=30$, so $n=12$. The polygon is a regular dodecagon.

## 7. Exterior angles of a convex polygon

At each vertex of a convex polygon, extend one side to form an exterior angle with the next side. Choose the exterior angle consistently as the polygon is traced once around its boundary. Each interior angle and its adjacent exterior angle form a linear pair, so their measures add to $180^\circ$.

**Exterior-angle-sum theorem.** The sum of one exterior angle at each vertex of a convex polygon is

$$
S_{\mathrm{ext}}=360^\circ.
$$

One way to see this is to add the $n$ linear pairs. The total of all interior and selected exterior angles is $n\cdot180^\circ$. Subtract the interior-angle sum $(n-2)\cdot180^\circ$:

$$
n\cdot180^\circ-(n-2)\cdot180^\circ=360^\circ.
$$

For a regular $n$-gon, all exterior angles are equal, so each measures

$$
E=\frac{360^\circ}{n}.
$$

The interior and exterior angle at a vertex are supplementary; they are not equal in general.

### Example 6 — Find each exterior angle of a regular decagon

A regular decagon has ten sides. Find each exterior angle.

**Solution.** The exterior angles sum to $360^\circ$, and all ten are equal:

$$
E=\frac{360^\circ}{10}=36^\circ.
$$

### Example 7 — Find the polygon from an exterior angle

Each exterior angle of a regular polygon measures $24^\circ$. How many sides does it have?

**Solution.** Since $E=360^\circ/n$,

$$
n=\frac{360}{24}=15.
$$

The polygon is a regular 15-gon.

## 8. Counting the diagonals of a convex polygon

From each vertex of a convex $n$-gon, diagonals can be drawn to $n-3$ vertices: exclude the vertex itself and its two adjacent vertices. Counting from all $n$ vertices gives $n(n-3)$, but this counts every diagonal twice, once from each endpoint. Therefore the total number of distinct diagonals is

$$
D=\frac{n(n-3)}{2}.
$$

This counts diagonals, not sides. It assumes a simple convex polygon with $n\geq3$.

### Example 8 — Count the diagonals of a decagon

How many diagonals does a convex decagon have?

**Solution.** With $n=10$,

$$
D=\frac{10(10-3)}{2}=35.
$$

A convex decagon has 35 diagonals.

## 9. Quadrilaterals and their angle sum

A **quadrilateral** is a four-sided polygon. Its consecutive vertices are named in order, such as $A$, $B$, $C$, and $D$. Its sides are $AB$, $BC$, $CD$, and $DA$; its diagonals are $AC$ and $BD$.

A diagonal divides a convex quadrilateral into two triangles. Therefore the interior-angle sum is

$$
S_{\mathrm{quad}}=2\cdot180^\circ=360^\circ.
$$

This also follows from the general polygon formula with $n=4$. The angle sum alone does not determine the quadrilateral's type; additional parallelism, equal-length, or right-angle information is needed.

<img src="figures/figure_04_4_quadrilateral_angle_sum.svg" />

*Figure 4.4. A diagonal divides a convex quadrilateral into two triangles, establishing the* $360^\circ$ *interior-angle sum.*

### Example 9 — Find a missing quadrilateral angle

Three interior angles of a quadrilateral are $82^\circ$, $96^\circ$, and $104^\circ$. Find the fourth angle.

**Solution.** The four angles sum to $360^\circ$:

$$
360-(82+96+104)=78.
$$

The fourth angle is $78^\circ$.

## 10. Classifying common quadrilaterals

Quadrilaterals are classified by their defining properties. A diagram may suggest a property, but it is established only when it is given, marked, or proved.

- A **parallelogram** has both pairs of opposite sides parallel.
- A **rectangle** is a quadrilateral with four right angles. It is also a parallelogram.
- A **rhombus** is a quadrilateral with four equal sides. It is also a parallelogram.
- A **square** has four equal sides and four right angles; it is both a rectangle and a rhombus.
- A **trapezoid**, under the convention adopted in this chapter, has exactly one pair of parallel opposite sides.
- A **kite** has two pairs of adjacent equal sides. The definition is inclusive here, so a rhombus also satisfies the kite condition; the familiar kite properties below are stated in their applicable form.

A square is not a separate alternative to rectangle and rhombus: it satisfies both definitions. A rectangle need not have four equal sides, and a rhombus need not have four right angles.

<img src="figures/figure_04_5_quadrilateral_family.svg" />

*Figure 4.5. A square satisfies both the rectangle and rhombus conditions; the two families overlap at squares.*

## 11. Parallelograms: sides and angles

A **parallelogram** is a quadrilateral in which both pairs of opposite sides are parallel. If $ABCD$ is a parallelogram, then

- opposite sides are equal: $AB=CD$ and $BC=AD$;
- opposite angles are equal: $\angle A=\angle C$ and $\angle B=\angle D$;
- consecutive angles are supplementary: adjacent angle measures sum to $180^\circ$;
- the diagonals bisect each other.

The first three properties follow from parallel-line angle relationships and triangle congruence. For example, draw diagonal $AC$. Since $AB\parallel CD$ and $BC\parallel AD$, alternate interior angles give two equal angle pairs in triangles $ABC$ and $CDA$. The triangles are congruent by ASA, so corresponding opposite sides are equal and opposite angles match. Consecutive angles are supplementary because same-side interior angles between parallel lines sum to $180^\circ$.

<img src="figures/figure_04_6_parallelogram_properties.svg" />

*Figure 4.6. Opposite sides and opposite angles of a parallelogram are equal; adjacent angles are supplementary.*

### Example 10 — Find angles in a parallelogram

One angle of a parallelogram is $68^\circ$. Find the other three angles.

**Solution.** The opposite angle is also $68^\circ$. Each adjacent angle is supplementary to it:

$$
180^\circ-68^\circ=112^\circ.
$$

The four angles, in order, are $68^\circ$, $112^\circ$, $68^\circ$, and $112^\circ$.

### Example 11 — Use algebra with consecutive angles

Consecutive angles of a parallelogram measure $(3x+12)^\circ$ and $(5x+8)^\circ$. Find $x$ and both angles.

**Solution.** Consecutive angles are supplementary:

$$
(3x+12)+(5x+8)=180.
$$

Thus $8x+20=180$, so $x=20$. The angles are $72^\circ$ and $108^\circ$.

## 12. Parallelograms: diagonals and converses

The diagonals of a parallelogram **bisect each other**: if diagonals $AC$ and $BD$ meet at $M$, then $AM=MC$ and $BM=MD$. The diagonals are not necessarily equal or perpendicular. Those extra properties occur in special cases such as rectangles and rhombi.

There are useful converses for identifying a parallelogram. A quadrilateral is a parallelogram if any one of the following is established:

- both pairs of opposite sides are parallel;
- both pairs of opposite sides are equal;
- one pair of opposite sides is both parallel and equal;
- the diagonals bisect each other;
- both pairs of opposite angles are equal.

Each condition is a sufficient test; it is not necessary to show all of them. For example, if the diagonals bisect each other, the two pairs of triangles formed around their intersection can be shown congruent, giving a pair of parallel opposite sides.

<img src="figures/figure_04_7_parallelogram_diagonals.svg" />

*Figure 4.7. The diagonals of a parallelogram share a midpoint; each diagonal is cut into two equal parts.*

### Example 12 — Identify a parallelogram from its diagonals

The diagonals of quadrilateral $PQRS$ intersect at $M$. If $PM=MR$ and $QM=MS$, what can be concluded?

**Solution.** Each diagonal is divided into two equal parts at their intersection. The diagonals bisect each other, so $PQRS$ is a parallelogram by the converse diagonal test.

## 13. Rectangles

A **rectangle** is a quadrilateral with four right angles. Its opposite sides are parallel and equal, so every rectangle is a parallelogram. Its diagonals have two special properties:

- they bisect each other, because it is a parallelogram;
- they are equal in length: $AC=BD$.

To justify the second property, compare triangles $ABC$ and $DCB$ in rectangle $ABCD$. They have $AB=DC$, the common side $BC$, and equal included right angles at $B$ and $C$. SAS congruence gives $AC=DB$ as corresponding sides.

A rectangle's diagonals are generally **not perpendicular**. They are perpendicular when the rectangle is a square.

<img src="figures/figure_04_8_rectangle_properties.svg" />

*Figure 4.8. Rectangle diagonals are congruent and bisect each other, but are not generally perpendicular.*

### Example 13 — Use rectangle diagonals

The diagonals of rectangle $ABCD$ intersect at $M$. If $AC=18$ cm, find $AM$, $MC$, and $BD$.

**Solution.** Diagonals bisect each other, so $AM=MC=9$ cm. The diagonals of a rectangle are congruent, so $BD=AC=18$ cm.

## 14. Rhombi

A **rhombus** is a quadrilateral with four equal sides. It is a parallelogram, so its opposite sides are parallel, opposite angles are equal, consecutive angles are supplementary, and its diagonals bisect each other.

A rhombus has two additional diagonal properties:

- its diagonals are perpendicular;
- each diagonal bisects a pair of opposite angles.

For the perpendicular property, let diagonals $AC$ and $BD$ meet at $M$. A parallelogram's diagonals bisect each other, so $BM=MD$. In a rhombus, $AB=AD$, and $AM$ is common. Thus triangles $ABM$ and $ADM$ are congruent by SSS. Their adjacent angles at $M$ are equal and form a straight angle, so each is $90^\circ$. The same congruence also shows that diagonal $AC$ bisects angle $A$; an analogous argument applies to the other diagonal.

The diagonals of a rhombus are not generally equal. They are equal when the rhombus is a square.

<img src="figures/figure_04_9_rhombus_diagonals.svg" />

*Figure 4.9. Rhombus diagonals are perpendicular, bisect each other, and bisect opposite vertex angles.*

### Example 14 — Find the angles made by a rhombus diagonal

A diagonal of a rhombus bisects a vertex angle measuring $74^\circ$. Find the two angles it creates.

**Solution.** An angle bisector divides an angle into equal parts:

$$
74^\circ\div2=37^\circ.
$$

Each smaller angle is $37^\circ$.

## 15. Squares

A **square** is both a rectangle and a rhombus. It has four equal sides and four right angles. It therefore has all the properties of both families:

- opposite sides are parallel;
- all sides are equal and all angles are $90^\circ$;
- the diagonals are equal and bisect each other;
- the diagonals are perpendicular;
- each diagonal bisects a pair of opposite angles.

The diagonals of a square divide it into four congruent isosceles right triangles. This observation will be useful in later work with right triangles and area.

<img src="figures/figure_04_10_square_properties.svg" />

*Figure 4.10. A square combines the side and angle conditions of a rhombus and a rectangle.*

### Example 15 — Classify a quadrilateral from its properties

A quadrilateral has four equal sides and four right angles. Give the most specific classification.

**Solution.** Four equal sides make it a rhombus, and four right angles make it a rectangle. A quadrilateral with both sets of properties is a square.

## 16. Trapezoids and isosceles trapezoids

Under this chapter's convention, a **trapezoid** has exactly one pair of parallel opposite sides. The parallel sides are the **bases**; the other two sides are the **legs**. Consecutive interior angles along either leg are supplementary, because the bases are parallel.

An **isosceles trapezoid** has equal legs. It has these additional properties:

- each pair of base angles is equal;
- its diagonals are equal;
- the two bases are parallel by definition.

An isosceles trapezoid is symmetric across the perpendicular bisector of its bases. Its diagonals are equal, but they do not generally bisect each other. Do not use the parallelogram diagonal test for a trapezoid.

<img src="figures/figure_04_11_isosceles_trapezoid.svg" />

*Figure 4.11. An isosceles trapezoid has one pair of parallel bases, equal legs, equal base angles, and congruent diagonals.*

### Example 16 — Find base angles of an isosceles trapezoid

The upper-left base angle of an isosceles trapezoid is $72^\circ$. Find the other three interior angles.

**Solution.** The two angles on the same base are equal, so the upper-right angle is $72^\circ$. Each lower angle is supplementary to the adjacent upper angle:

$$
180^\circ-72^\circ=108^\circ.
$$

The lower two angles are both $108^\circ$.

## 17. Kites

A **kite** is a quadrilateral with two pairs of adjacent equal sides. In the inclusive convention used here, a rhombus satisfies this definition as well. For a kite with two distinct adjacent-side pairs, one diagonal joins the vertices where the equal sides meet. This diagonal is an axis of symmetry: it bisects the other diagonal at a right angle and bisects the two vertex angles at its endpoints.

The other pair of opposite angles are equal when the kite is symmetric in this usual non-rhombus configuration. The diagonals are not generally equal, and the kite is not generally a parallelogram.

<img src="figures/figure_04_12_kite_properties.svg" />

*Figure 4.12. A kite has two pairs of adjacent equal sides; its symmetry diagonal bisects the other diagonal at a right angle.*

## 18. Choosing a useful quadrilateral test

The most efficient classification test depends on the information provided:

- **Parallel sides:** two pairs of opposite parallel sides establish a parallelogram; exactly one pair establishes a trapezoid under this chapter's convention.
- **Equal sides:** four equal sides establish a rhombus; four equal sides plus four right angles establish a square.
- **Angles:** four right angles establish a rectangle; opposite equal angles in both pairs establish a parallelogram.
- **Diagonals:** diagonals that bisect each other establish a parallelogram; congruent diagonals plus a parallelogram establish a rectangle; perpendicular diagonals plus a parallelogram establish a rhombus.
- **Both diagonal conditions:** a parallelogram with congruent and perpendicular diagonals is a square.

Do not infer a classification from just one property unless the corresponding test above guarantees it. For example, equal diagonals alone do not prove that an arbitrary quadrilateral is a rectangle, and perpendicular diagonals alone do not prove that an arbitrary quadrilateral is a rhombus.

## 19. Worked example: combine polygon and quadrilateral facts

### Example 17 — Solve an algebraic angle problem in a quadrilateral

The angles of a quadrilateral are $(x+5)^\circ$, $(2x+15)^\circ$, $(x+35)^\circ$, and $(2x+65)^\circ$. Find $x$ and the four angles.

**Solution.** Their sum is $360^\circ$:

$$
(x+12)+(2x-4)+(x+28)+(2x+4)=360.
$$

Combining terms gives $6x+120=360$, so $x=40$. The angles are $45^\circ$, $95^\circ$, $75^\circ$, and $145^\circ$. They sum to $360^\circ$.

### Example 18 — Find a regular polygon from its interior angle

A regular polygon has each interior angle equal to $168^\circ$. Find its number of sides.

**Solution.**

$$
168=180-\frac{360}{n}
$$

so $360/n=12$ and $n=30$. The polygon is a regular 30-gon.

### Example 19 — Use diagonal count to find the number of sides

A convex polygon has 20 diagonals. Find its number of sides.

**Solution.**

$$
\frac{n(n-3)}{2}=20.
$$

Multiplying by 2 gives $n^2-3n-40=0$, which factors as $(n-8)(n+5)=0$. Since $n$ must be at least 3, $n=8$. The polygon is an octagon.

### Example 20 — Distinguish a rectangle from a square

A parallelogram has one right angle. What is its most specific classification?

**Solution.** In a parallelogram, consecutive angles are supplementary and opposite angles are equal. If one angle is $90^\circ$, each adjacent angle is also $90^\circ$, and the opposite angle is $90^\circ$. It has four right angles, so it is a rectangle. No information says all four sides are equal, so it need not be a square.

## 20. Proof examples

### Example 21 — Prove opposite sides of a parallelogram are equal

**Given:** $ABCD$ is a parallelogram.

**Prove:** $AB=CD$ and $BC=DA$.

**Construction:** Draw diagonal $AC$.

**Proof.** Since $AB\parallel CD$, alternate interior angles give $\angle BAC=\angle DCA$. Since $BC\parallel AD$, $\angle BCA=\angle DAC$. Also $AC=CA$. Thus $\triangle BAC\cong\triangle DCA$ by ASA. Corresponding sides are equal, so $AB=CD$ and $BC=DA$.

### Example 22 — Prove a quadrilateral is a parallelogram from its diagonals

**Given:** Diagonals $AC$ and $BD$ of quadrilateral $ABCD$ meet at $M$, with $AM=MC$ and $BM=MD$.

**Prove:** $ABCD$ is a parallelogram.

**Proof.** Consider triangles $AMB$ and $CMD$. We have $AM=CM$, $BM=DM$, and $\angle AMB=\angle CMD$ because they are vertical angles. Therefore the triangles are congruent by SAS, and corresponding angles imply $AB\parallel CD$. Similarly, triangles $AMD$ and $CMB$ are congruent by SAS, giving $AD\parallel BC$. Both pairs of opposite sides are parallel, so $ABCD$ is a parallelogram.

### Example 23 — Prove the diagonals of a rectangle are equal

**Given:** $ABCD$ is a rectangle.

**Prove:** $AC=BD$.

**Proof.** Opposite sides of a parallelogram are equal, so $AB=DC$. Also $BC=CB$, and $\angle ABC=\angle DCB=90^\circ$. Therefore $\triangle ABC\cong\triangle DCB$ by SAS. Corresponding sides give $AC=DB$.

## 21. Common errors and careful reasoning

- **Using the triangle formula for a quadrilateral:** a quadrilateral has angle sum $360^\circ$, not $180^\circ$.
- **Confusing an angle sum with one angle:** divide by $n$ only when the polygon is equiangular.
- **Calling a polygon regular because its sides are equal:** regular means both equilateral and equiangular.
- **Counting each diagonal twice:** the formula $n(n-3)$ counts each diagonal from both endpoints; divide by 2.
- **Assuming every pair of diagonals is perpendicular:** parallelogram and rectangle diagonals are not generally perpendicular.
- **Assuming every quadrilateral with equal diagonals is a rectangle:** additional information, such as being a parallelogram, is needed.
- **Assuming perpendicular diagonals prove a rhombus:** additional information is needed, such as the quadrilateral being a parallelogram.
- **Treating a square as separate from rectangles and rhombi:** a square belongs to both families.
- **Ignoring the trapezoid convention:** this chapter uses exactly one pair of parallel opposite sides.
- **Trusting an unmarked sketch:** equal lengths, parallelism, and right angles must be given, marked, or proved.

## 22. Exercises

Give angle measures in degrees. For classification questions, name the most specific class justified by the information. Show equations and reasons for multi-step problems.

### A. Polygon vocabulary and angle sums

1. How many diagonals can be drawn from one vertex of a convex nonagon?
2. How many triangles are formed by triangulating a convex decagon from one vertex?
3. Find the interior-angle sum of a convex heptagon.
4. A convex polygon has interior-angle sum $1{,}440^\circ$. How many sides does it have?
5. Find each interior angle of a regular hexagon.
6. Find each interior angle of a regular 15-gon.
7. Each exterior angle of a regular polygon is $30^\circ$. Find the number of sides.
8. A regular polygon has 18 sides. Find each exterior angle.
9. Find the number of diagonals in a convex hexagon.
10. A convex polygon has 44 diagonals. Find its number of sides.
11. Explain why equal side lengths alone do not guarantee that a polygon is regular.

### B. Quadrilateral angle relationships

12. Three angles of a quadrilateral are $73^\circ$, $98^\circ$, and $121^\circ$. Find the fourth angle.
13. The angles of a quadrilateral are $x^\circ$, $(x+20)^\circ$, $(2x-10)^\circ$, and $(x+30)^\circ$. Find $x$ and all angles.
14. One angle of a parallelogram is $124^\circ$. Find the other three angles.
15. Consecutive angles of a parallelogram are $(4x-6)^\circ$ and $(2x+12)^\circ$. Find $x$ and the angles.
16. In rectangle $ABCD$, diagonal $AC=26$ cm. Find $AM$ and $MC$ if the diagonals meet at $M$, and find $BD$.
17. A rhombus has one interior angle of $116^\circ$. Find its other three interior angles.
18. A diagonal of a rhombus bisects a $64^\circ$ vertex angle. Find the two parts.
19. An isosceles trapezoid has one upper base angle of $67^\circ$. Find the other three interior angles.
20. A quadrilateral has four right angles. What can it be called? What extra condition makes it a square?

### C. Classification and diagonals

21. A quadrilateral has both pairs of opposite sides parallel. Classify it at least as specifically as the information allows.
22. A parallelogram has congruent diagonals. What is its most specific classification guaranteed by this fact?
23. A parallelogram has perpendicular diagonals. What is its most specific classification guaranteed by this fact?
24. A parallelogram has both congruent and perpendicular diagonals. Classify it.
25. A quadrilateral has four equal sides but no right-angle information. What classification is guaranteed?
26. A quadrilateral has exactly one pair of parallel opposite sides. Classify it using this chapter's convention.
27. Explain why congruent diagonals alone do not prove that an arbitrary quadrilateral is a rectangle.
28. Explain why perpendicular diagonals alone do not prove that an arbitrary quadrilateral is a rhombus.

### D. Proof and reasoning

29. Prove the interior-angle-sum formula for a convex $n$-gon by triangulation.
30. Prove that opposite angles of a parallelogram are equal.
31. Prove that the diagonals of a parallelogram bisect each other.
32. Prove that a square is both a rectangle and a rhombus.
33. A quadrilateral's diagonals bisect each other. What can be concluded? State the converse test that justifies your answer.
34. In your own words, distinguish a rectangle's diagonal properties from a rhombus's diagonal properties.

## 23. Selected answers

1. 6.
2. 8 triangles.
3. $900^\circ$.
4. $n=10$; a decagon.
5. $120^\circ$.
6. $156^\circ$.
7. 12 sides.
8. $20^\circ$.
9. 9 diagonals.
10. $n=11$.
11. Equal sides do not force equal angles; a rhombus that is not a square is a counterexample.
12. $68^\circ$.
13. $x=64$; angles $64^\circ$, $84^\circ$, $118^\circ$, and $94^\circ$.
14. $124^\circ$, $56^\circ$, $124^\circ$, and $56^\circ$ in order.
15. $x=29$; angles $110^\circ$ and $70^\circ$.
16. $AM=MC=13$ cm and $BD=26$ cm.
17. $116^\circ$, $64^\circ$, $116^\circ$, and $64^\circ$ in order.
18. $32^\circ$ and $32^\circ$.
19. $67^\circ$, $113^\circ$, $113^\circ$, and $67^\circ$ in order.
20. Rectangle; four equal sides as well makes it a square.
21. Parallelogram.
22. Rectangle (possibly a square).
23. Rhombus (possibly a square).
24. Square.
25. Rhombus (possibly a square).
26. Trapezoid.
27. An isosceles trapezoid can have congruent diagonals without being a rectangle.
28. A kite can have perpendicular diagonals without being a rhombus.
29. Draw diagonals from one vertex to the $n-3$ nonadjacent vertices. This creates $n-2$ triangles, so the angle sum is $(n-2)\cdot180^\circ$.
30. Draw diagonal $AC$. Parallel sides give two pairs of alternate interior angles; with common side $AC$, triangles $ABC$ and $CDA$ are congruent by ASA. Corresponding opposite angles are equal.
31. Let the diagonals meet at $M$. Since opposite sides are parallel, alternate interior angles are equal. Triangles $ABM$ and $CDM$ are congruent by ASA, so $AM=CM$ and $BM=DM$.
32. Four right angles make the quadrilateral a rectangle; four equal sides make it a rhombus. Having both properties makes it a square.
33. It is a parallelogram, by the converse of the parallelogram diagonal-bisection theorem.
34. Rectangle diagonals are congruent and bisect each other, but are not usually perpendicular. Rhombus diagonals are perpendicular and bisect each other, but are not usually congruent. A square has both sets of diagonal properties.

## 24. Chapter summary

- A convex $n$-gon can be divided from one vertex into $n-2$ triangles.
- The interior-angle sum of a convex $n$-gon is $(n-2)\cdot180^\circ$.
- Each interior angle of a regular $n$-gon is $\frac{(n-2)\cdot180^\circ}{n}$; each exterior angle is $\frac{360^\circ}{n}$.
- The sum of one consistently chosen exterior angle at each vertex is $360^\circ$.
- A convex $n$-gon has $\frac{n(n-3)}{2}$ diagonals.
- A quadrilateral's interior angles sum to $360^\circ$.
- Parallelogram diagonals bisect each other; rectangle diagonals are also equal; rhombus diagonals are also perpendicular and bisect opposite angles.
- A square is both a rectangle and a rhombus.
- Under this chapter's explicit convention, a trapezoid has exactly one pair of parallel opposite sides.
- Classification and proof depend on marked or established properties, not visual appearance alone.

## Further study

Chapter 05 develops perimeter and area of plane figures, including composite figures and algebraic measurement problems. The polygon and quadrilateral relationships in this chapter will provide the structural facts needed for those measurement formulas.
