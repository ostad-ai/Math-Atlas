# Chapter 10 — Geometric Transformations and Symmetry

Geometric transformations describe how a figure moves, turns, flips, or changes size in the plane. They provide a precise language for comparing figures and for understanding symmetry. A transformation sends every point of a figure to an image point according to one rule; the rule, rather than the visual appearance of a sketch, determines the result.

## 1. Prerequisites, objectives, and notation

This chapter assumes familiarity with the coordinate plane, ordered pairs, angle measure, congruent and similar figures, parallel and perpendicular lines, and basic algebra. Coordinate rules use the convention that the first coordinate is horizontal and the second is vertical.

By the end of the chapter, a learner should be able to:

- describe a transformation as a mapping of points and figures;
- distinguish rigid motions from transformations that change lengths;
- identify translations, reflections, rotations, and dilations;
- use coordinate rules for common transformations;
- determine images under rotations about the origin and about another center;
- calculate images under dilations and interpret positive scale factors;
- compose transformations and explain why order can matter;
- determine inverse transformations;
- identify and count lines of symmetry and rotational symmetry;
- use transformations to justify congruence, similarity, and symmetry claims.

A point and its image are named with corresponding letters, such as $A$ and $A'$. A figure and its image use the same order of corresponding vertices: if $ABC$ maps to $A'B'C'$, then $A$ maps to $A'$, $B$ to $B'$, and $C$ to $C'$. The prime symbol is read “prime.” Unless stated otherwise, rotations are counterclockwise when their angle is positive, and dilations use a positive scale factor.

## 2. Transformations as mappings

A **transformation** of the plane assigns each point $P$ to exactly one image point $P'$. A transformation of a figure is obtained by transforming every point of that figure. The original is the **preimage**, and the result is the **image**.

A transformation must act consistently on all points. It is not enough to move only the vertices of a polygon and then draw a shape that looks similar: the same mapping rule applies to every point on every side and inside the figure. For a polygon, transforming its vertices and joining the image vertices in corresponding order determines the image polygon.

A transformation is **one-to-one** if distinct points have distinct images. Translations, rotations, reflections, and dilations with a nonzero scale factor are one-to-one transformations of the plane.

## 3. Rigid motions and preserved properties

A **rigid motion** (or **isometry**) preserves distance. Consequently it also preserves angle measure, collinearity, parallelism, perpendicularity, and the shape and size of every figure. The image of a polygon under a rigid motion is congruent to the original.

Translations, rotations, and reflections are rigid motions. A dilation with scale factor other than $1$ is not a rigid motion because it changes lengths. A dilation nevertheless preserves angle measures and ratios of lengths, so it maps a figure to a similar figure.

A property preserved by a transformation is called an **invariant** of that transformation. For example, side lengths are invariants of rigid motions, whereas the ratio of any two corresponding lengths is preserved by a dilation.

### Example 1 — Identify a rigid motion

A triangle is moved three units left and two units up without changing its orientation or size. Is the transformation rigid?

**Solution.** The same translation is applied to every point, and translations preserve all distances. Therefore it is a rigid motion, and the image triangle is congruent to the original.

## 4. Translations

A **translation** slides every point of a figure the same distance in the same direction. It is described by a vector, whose horizontal and vertical components give the movement. No point rotates around a center, and the figure does not turn over.

If a point moves $a$ units horizontally and $b$ units vertically, its image is obtained by adding these values to its coordinates. The vector is often written $\langle a,b\rangle$.

<img src="figures/figure_10_1_translation.svg" />

*Figure 10.1. A triangle and its image under one common translation vector.*

Every corresponding point moves along a segment parallel and equal to the other point-movement segments. The segments may point in a diagonal direction, but their lengths and directions must agree.

### Example 2 — Translate a point

Translate $P(-3,4)$ by the vector $\langle 5,-2\rangle$.

**Solution.** Add 5 to the x-coordinate and subtract 2 from the y-coordinate:

$$
P'=(-3+5,\ 4-2)=(2,2).
$$

### Example 3 — Translate a triangle

Triangle $ABC$ has vertices $A(-4,1)$, $B(0,3)$, and $C(-2,5)$. Translate it by $\langle 3,-2\rangle$. Find the image vertices.

**Solution.** Apply the same rule to every vertex:

$$
A'=(-1,-1),\qquad B'=(3,1),\qquad C'=(1,3).
$$

The image is congruent to $ABC$ because a translation preserves distances and angles.

## 5. The coordinate rule for a translation

The coordinate rule for a translation by vector $\langle a,b\rangle$ is

$$
(x,y)\longrightarrow(x+a,\ y+b).
$$

A positive $a$ moves a point right; a negative $a$ moves it left. A positive $b$ moves a point up; a negative $b$ moves it down. The signs must be applied to the coordinates, not interpreted as a change in the direction of the whole rule midway through the figure.

<img src="figures/figure_10_2_translation_vector.svg" />

*Figure 10.2. The vector components determine the change from a point to its image.*

To recover a translation vector from a point and its image, subtract the original coordinates from the image coordinates. The same vector must be obtained from every corresponding pair.

### Example 4 — Find the translation vector

Point $A(-2,5)$ maps to $A'(3,1)$. Find the translation vector and the image of $B(4,-1)$ under the same translation.

**Solution.** The coordinate changes are $3-(-2)=5$ and $1-5=-4$. Thus the vector is $\langle5,-4\rangle$, and

$$
B'=(4+5,-1-4)=(9,-5).
$$

### Example 5 — Check whether two pairs define the same translation

Does $A(1,2)\mapsto A'(4,0)$ and $B(-2,5)\mapsto B'(1,3)$ describe one translation?

**Solution.** Both pairs have change $(+3,-2)$. Therefore they define the same translation.

## 6. Reflections

A **reflection** flips a figure across a fixed line called the **line of reflection** or **mirror line**. Each point and its image lie on a line perpendicular to the mirror line, on opposite sides of it, and at equal distances from it. A point on the mirror line remains fixed.

A reflection is a rigid motion. It preserves side lengths and angle measures, but it reverses orientation: a clockwise order of vertices becomes counterclockwise, or vice versa. A reflected figure is congruent to its preimage, but it may appear as a mirror image rather than as the same orientation.

<img src="figures/figure_10_3_reflection_x_axis.svg" />

*Figure 10.3. Reflection across the x-axis places each image point the same distance on the opposite side of the axis.*

The mirror line is not a segment that is moved with the figure. It is the fixed reference line that determines where every point goes.

### Example 6 — Reflect a point across the x-axis

Reflect $P(-4,3)$ across the x-axis.

**Solution.** The x-coordinate stays the same and the y-coordinate changes sign, so $P'=(-4,-3)$.

### Example 7 — Reflect a triangle across the y-axis

Triangle $ABC$ has vertices $A(2,1)$, $B(5,1)$, and $C(3,4)$. Find the image after reflection across the y-axis.

**Solution.** A reflection across the y-axis changes the sign of the x-coordinate:

$$
A'=(-2,1),\quad B'=(-5,1),\quad C'=(-3,4).
$$

The reflected triangle has the same side lengths and angle measures as the original.

## 7. Coordinate rules for common reflections

The most common coordinate reflections are:

- across the x-axis: $(x,y)\mapsto(x,-y)$;
- across the y-axis: $(x,y)\mapsto(-x,y)$;
- across the line $y=x$: $(x,y)\mapsto(y,x)$;
- across the line $y=-x$: $(x,y)\mapsto(-y,-x)$.

The last two rules exchange the coordinates, with the appropriate sign changes. They can be checked geometrically: a perpendicular from a point to the mirror line is bisected by that line, so the point and its image are equally far from it.

<img src="figures/figure_10_4_reflection_y_equals_x.svg" />

*Figure 10.4. Reflection across the line y = x exchanges the coordinates of each point.*

For reflection across a horizontal line $y=c$, the x-coordinate remains unchanged and the y-coordinate is the same distance on the other side of $c$:

$$
(x,y)\longmapsto(x,\ 2c-y).
$$

For reflection across a vertical line $x=c$:

$$
(x,y)\longmapsto(2c-x,\ y).
$$

### Example 8 — Reflect across y = x

Reflect $P(-2,5)$ across the line $y=x$.

**Solution.** Exchange the coordinates: $P'=(5,-2)$.

### Example 9 — Reflect across y = 2

Reflect $Q(4,-1)$ across the horizontal line $y=2$.

**Solution.** The image has the same x-coordinate. Its y-coordinate is $2(2)-(-1)=5$, so $Q'=(4,5)$. Both points are three units from the mirror line.

## 8. Rotations

A **rotation** turns every point around a fixed point called the **center of rotation**. Every point keeps the same distance from that center and turns through the same directed angle. A positive angle indicates a counterclockwise turn; a negative angle indicates a clockwise turn.

A rotation is a rigid motion. It preserves distances, angle measures, parallelism, and orientation. The center of rotation is fixed. A full turn of $360^\circ$ returns every point to its original position, so it is the identity transformation.

A rotation is named by its center, its angle, and its direction. Saying only “rotate 90 degrees” is incomplete when the center or direction is not otherwise specified.

## 9. Rotations about the origin

For rotations about the origin, the most common coordinate rules are particularly simple:

$$
90^\circ\text{ counterclockwise: }(x,y)\longmapsto(-y,x)
$$

$$
180^\circ:(x,y)\longmapsto(-x,-y)
$$

$$
270^\circ\text{ counterclockwise: }(x,y)\longmapsto(y,-x)
$$

A 270° counterclockwise rotation is equivalent to a 90° clockwise rotation. These rules assume that the center is the origin; they must not be used unchanged for a rotation about another point.

<img src="figures/figure_10_5_rotation_90_ccw.svg" />

*Figure 10.5. A 90° counterclockwise rotation about the origin moves a first-quadrant triangle into the second quadrant.*

### Example 10 — Rotate a point 90° counterclockwise

Rotate $P(3,-2)$ by $90^\circ$ counterclockwise about the origin.

**Solution.** Apply $(x,y)\mapsto(-y,x)$:

$$
P'=(2,3).
$$

### Example 11 — Rotate a point 180°

Rotate $Q(-5,2)$ by $180^\circ$ about the origin.

**Solution.** Change the signs of both coordinates: $Q'=(5,-2)$.

### Example 12 — Rotate a point 270° counterclockwise

Rotate $R(4,1)$ by $270^\circ$ counterclockwise about the origin.

**Solution.** Apply $(x,y)\mapsto(y,-x)$ to get $R'=(1,-4)$.

## 10. Why the rotation rules work

A quarter-turn counterclockwise sends the positive x-direction to the positive y-direction and the positive y-direction to the negative x-direction. Thus the original horizontal coordinate becomes the image's vertical coordinate, while the original vertical coordinate becomes the negative image's horizontal coordinate. This gives $(-y,x)$.

A half-turn sends each point to the point directly opposite the origin, which changes both coordinate signs. A three-quarter turn counterclockwise is the reverse quarter-turn, giving $(y,-x)$.

<img src="figures/figure_10_6_rotation_180.svg" />

*Figure 10.6. A half-turn sends every point to the opposite side of the center while preserving its distance from the origin.*

The coordinate rules preserve the squared distance from the origin. For example, under a quarter-turn,

$$
(-y)^2+x^2=x^2+y^2.
$$

Therefore the distance of each point from the origin is unchanged, as required for a rotation.

### Example 13 — Rotate every vertex of a triangle

Triangle $ABC$ has vertices $A(1,2)$, $B(4,2)$, and $C(2,5)$. Find its image after a 90° counterclockwise rotation about the origin.

**Solution.** Apply $(x,y)\mapsto(-y,x)$ to each vertex:

$$
A'=(-2,1),\quad B'=(-2,4),\quad C'=(-5,2).
$$

The image triangle is congruent to the original.

## 11. Rotations about a center other than the origin

A rotation may use any point $K(a,b)$ as its center. To apply a coordinate rule about $K$, first translate the center to the origin, rotate, and then translate back. For a 90° counterclockwise rotation, the rule is

$$
(x,y)\longmapsto\bigl(a-(y-b),\ b+(x-a)\bigr).
$$

Equivalently, the image coordinates are $(a+b-y,\ b+x-a)$. This special formula is derived from the origin rule, not a separate geometric principle.

<img src="figures/figure_10_7_rotation_other_center.svg" />

*Figure 10.7. A triangle is rotated about a center K that is not the origin.*

For a general angle $\theta$, rotate the displacement from the center and then add the center coordinates back. The coordinate rule is

$$
x'=a+(x-a)\cos\theta-(y-b)\sin\theta,\qquad y'=b+(x-a)\sin\theta+(y-b)\cos\theta.
$$

This formula uses the counterclockwise-positive convention. The exact quarter-turn rules above follow by substituting $90^\circ$, $180^\circ$, or $270^\circ$.

### Example 14 — Rotate 90° about K(1,2)

Rotate $P(4,3)$ by 90° counterclockwise about $K(1,2)$.

**Solution.** Relative to $K$, the displacement is $(3,1)$. A quarter-turn sends it to $(-1,3)$. Add the center back: $P'=(1-1,2+3)=(0,5)$.

### Example 15 — Find the center's role

Point $A(5,1)$ is rotated about $K(2,1)$. Explain why its image must remain three units from $K$.

**Solution.** A rotation preserves the distance from the center. Since $KA=3$, the image point $A'$ must also satisfy $KA'=3$.

## 12. Dilations

A **dilation** changes the size of a figure relative to a fixed point called the **center of dilation**. A positive number $k$ is the **scale factor**. If $k>1$, the dilation is an enlargement. If $0<k<1$, it is a reduction. If $k=1$, every point remains fixed.

For a dilation centered at the origin, the coordinate rule is

$$
(x,y)\longmapsto(kx,ky).
$$

Every image point lies on the ray from the center through its original point, and its distance from the center is multiplied by $k$.

<img src="figures/figure_10_8_dilation_enlargement.svg" />

*Figure 10.8. A dilation with scale factor 2 doubles every distance from the origin.*

For a positive scale factor, a dilation preserves angle measures, collinearity, and parallelism. It preserves shape but not generally size, so the image is similar to the preimage. A scale factor of 1 is the special case that leaves the figure unchanged.

### Example 16 — Enlarge a point

Dilate $P(-2,3)$ by scale factor $k=3$ centered at the origin.

**Solution.** Multiply both coordinates by 3: $P'=(-6,9)$.

### Example 17 — Reduce a triangle

Triangle $ABC$ has vertices $A(2,0)$, $B(6,0)$, and $C(2,4)$. Dilate it by $k=\frac12$ about the origin.

**Solution.** Halve both coordinates of each vertex:

$$
A'=(1,0),\quad B'=(3,0),\quad C'=(1,2).
$$

Every side length is half its original length, and the angles are unchanged.

## 13. Dilations about a center other than the origin

For center $K(a,b)$ and positive scale factor $k$, the dilation rule is

$$
(x,y)\longmapsto\bigl(a+k(x-a),\ b+k(y-b)\bigr).
$$

Subtract the center coordinates first, multiply the displacement by $k$, and then add the center coordinates back. The center itself is fixed. If $k=\frac12$, each image point is halfway between $K$ and its original point; if $k=2$, the image is twice as far from $K$ along the same ray.

<img src="figures/figure_10_9_dilation_other_center.svg" />

*Figure 10.9. A reduction with scale factor one half moves each vertex halfway toward a non-origin center.*

### Example 18 — Dilate about K(1,−1)

Dilate $P(5,3)$ by scale factor $k=\frac12$ centered at $K(1,-1)$.

**Solution.** The displacement from the center is $(4,4)$. Halving it gives $(2,2)$; adding it back to the center gives $P'=(3,1)$.

### Example 19 — Find an unknown scale factor

A point is 6 units from the center of a dilation. Its image is 15 units from the same center. Find the positive scale factor.

**Solution.** Since image distances equal $k$ times original distances, $15=6k$. Therefore $k=\frac52$.

## 14. How a dilation changes lengths and areas

If a dilation has positive scale factor $k$, every corresponding length is multiplied by $k$. Thus a perimeter is multiplied by $k$. Every area is multiplied by $k^2$, because two perpendicular dimensions each scale by $k$.

$$
\text{length factor}=k,\qquad \text{perimeter factor}=k,\qquad \text{area factor}=k^2.
$$

These are consequences of the dilation, not separate transformation rules. The angles remain equal, and ratios of corresponding lengths remain the same.

### Example 20 — Compare perimeters and areas

A rectangle is dilated by scale factor 3. Its original perimeter is 18 cm and its original area is 8 cm². Find the image perimeter and area.

**Solution.** The perimeter factor is 3, so the image perimeter is 54 cm. The area factor is $3^2=9$, so the image area is 72 cm².

## 15. Similarity and congruence under transformations

A sequence of rigid motions maps a figure to a congruent figure. A dilation followed or preceded by rigid motions maps a figure to a similar figure. Therefore a dilation is useful when the shape is preserved but the size changes, while a rigid motion is appropriate when both shape and size are unchanged.

Congruence can be understood as the existence of a rigid motion that maps one figure exactly onto the other. Similarity can be understood as the existence of a dilation together with rigid motions that maps one figure onto the other. This gives a transformation-based interpretation of the congruence and similarity relations developed earlier.

### Example 21 — Decide congruence or similarity

A square of side 4 cm is mapped to a square of side 10 cm by a dilation. Are the squares congruent or similar?

**Solution.** The scale factor is $10/4=5/2$. Corresponding angles are equal and corresponding side lengths are proportional, so the squares are similar. They are not congruent because their side lengths differ.

## 16. Compositions of transformations

A **composition** applies two or more transformations in sequence. The image produced by the first transformation becomes the input to the second. In function notation, $S\circ T$ means apply $T$ first and then apply $S$.

For example, $R\circ T$ means translate by $T$ and then reflect by $R$. The rightmost transformation is applied first. A composition of rigid motions is again a rigid motion. A composition that includes a dilation is generally a similarity transformation rather than a rigid motion.

## 17. The order of transformations

The order of transformations matters in general. A translation followed by a reflection may produce a different image from the same reflection followed by the same translation. Some special pairs commute, but this must be established from their rules rather than assumed.

<img src="figures/figure_10_10_composition_order.svg" />

*Figure 10.10. Reversing the order of a translation and a reflection gives different final images.*

To compare two orders, write the coordinate rule for each transformation and substitute the output of the first into the second. Do not rely only on a mental picture when the transformations are composed.

### Example 22 — Compare two orders

Let $T(x,y)=(x,y+2)$ and $R(x,y)=(x,-y)$. Find $R(T(P))$ and $T(R(P))$ for $P(1,1)$.

**Solution.** First translate: $T(P)=(1,3)$, then reflect: $R(T(P))=(1,-3)$. In the reverse order, $R(P)=(1,-1)$ and $T(R(P))=(1,1)$. The results differ, so the transformations do not commute.

### Example 23 — Compose two translations

Translate a point by $\langle 3,-1\rangle$, then by $\langle -2,4\rangle$. Find the single equivalent translation.

**Solution.** Add the vectors: $\langle3,-1\rangle+\langle-2,4\rangle=\langle1,3\rangle$. The composition is one translation by $\langle1,3\rangle$.

## 18. Inverse transformations

The **inverse** of a transformation reverses its effect. Applying a transformation and then its inverse returns every point to its starting position.

- The inverse of a translation by $\langle a,b\rangle$ is a translation by $\langle-a,-b\rangle$.
- The inverse of a rotation by $\theta$ about a given center is a rotation by $-\theta$ about the same center.
- A reflection is its own inverse: reflecting twice across the same line returns the original figure.
- The inverse of a dilation with positive scale factor $k$ about the same center is a dilation with scale factor $1/k$.

### Example 24 — Find an inverse translation

A point is translated by $\langle -4,6\rangle$. What transformation returns it to its original location?

**Solution.** Use the opposite vector, $\langle4,-6\rangle$.

## 19. Line symmetry

A figure has **line symmetry** if a reflection across a line maps the figure onto itself. The line is called a **line of symmetry** or **axis of symmetry**. Each point on the axis is fixed, and points away from the axis pair with mirror-image points.

A figure may have no line of symmetry, one line, several lines, or infinitely many lines. A non-square rectangle has two lines of symmetry through the midpoints of opposite sides. A square has four. A circle has infinitely many because every diameter is a line of symmetry.

<img src="figures/figure_10_11_line_symmetry.svg" />

*Figure 10.11. An isosceles triangle, a rectangle, and a scalene triangle have one, two, and zero lines of symmetry, respectively.*

A sketch that appears balanced is not sufficient proof. The reflection must map every point of the complete figure to another point of that same figure.

## 20. Rotational symmetry

A figure has **rotational symmetry** if a rotation by some angle strictly between $0^\circ$ and $360^\circ$ maps it onto itself. The **order** is the number of times the figure coincides with itself during one full turn, counting the starting position. For a figure with rotational symmetry of order $n$, the smallest positive angle is

$$
\theta=\frac{360^\circ}{n}.
$$

A square has rotational symmetry of order 4 and smallest angle $90^\circ$. A regular equilateral triangle has order 3 and smallest angle $120^\circ$. A regular hexagon has order 6 and smallest angle $60^\circ$.

<img src="figures/figure_10_12_rotational_symmetry.svg" />

*Figure 10.12. Regular polygons have rotational symmetry whose order equals the number of sides.*

A non-square rectangle has rotational symmetry of order 2, because a half-turn maps it onto itself. A non-equilateral isosceles triangle has no nontrivial rotational symmetry. Reflection symmetry and rotational symmetry are different properties; one does not automatically imply the other.

### Example 25 — Find the order and smallest angle

A regular decagon is rotated about its center. Find its rotational-symmetry order and smallest positive angle.

**Solution.** A regular decagon has ten sides, so its order is 10 and its smallest positive angle is $360^\circ/10=36^\circ$.

## 21. Symmetry of regular polygons

A regular $n$-gon has $n$ reflection axes and rotational symmetry of order $n$. Each reflection axis passes through a vertex and the midpoint of the opposite side when $n$ is odd; when $n$ is even, axes either pass through opposite vertices or through midpoints of opposite sides.

These statements assume a regular polygon: all sides and all interior angles are equal. An irregular polygon may have fewer symmetries, even if it has several equal sides or angles.

## 22. Using transformations in geometric reasoning

Transformations can support proofs by moving a figure into a convenient position while preserving the relationships being studied. A translation or rotation can place a point or side on an axis without changing lengths or angles. A reflection can create a matching copy across a line. A dilation can compare figures at different scales.

A transformation argument must state what is preserved. Rigid motions preserve all distances and angle measures. Dilations preserve angle measures and ratios of corresponding lengths but generally change individual lengths. These facts allow a proof to connect the image to the original without assuming that a drawing looks correct.

### Example 26 — Use a rigid motion to justify congruence

Two triangles have the same three side lengths. A rigid motion maps one triangle onto the other. What does this tell us about their corresponding angles?

**Solution.** Rigid motions preserve angle measures. Thus all corresponding angles are equal, and the triangles are congruent.

## 23. Choosing a transformation

Identify what changes and what stays fixed before selecting a transformation:

- If every point moves by the same vector, use a translation.
- If points lie at equal perpendicular distances on opposite sides of a fixed line, use a reflection.
- If points turn through the same angle around a fixed point, use a rotation.
- If points move along rays from a fixed center and their distances from it are multiplied by one positive factor, use a dilation.

A sequence may combine these transformations. To describe it completely, specify each transformation, its parameters, and the order in which the transformations are applied.

## 24. Common errors and checks

- Do not confuse a reflection with a 180° rotation. A reflection reverses orientation across a line; a half-turn rotates around a point.
- Do not use the origin rotation formulas when the center is somewhere else. Translate to and from the actual center.
- Do not add a translation vector to only one vertex. Apply it to every point.
- Do not multiply coordinates by a dilation factor unless the center is the origin. For another center, scale the displacement from that center.
- Do not assume the order of two transformations can be reversed. Write both compositions and compare them.
- Do not count the identity turn of 0° as the smallest positive rotational-symmetry angle.
- Do not infer symmetry from appearance alone. Test whether the complete figure maps onto itself.

## 25. Chapter summary

- A transformation maps every point of a figure to a unique image point.
- Translations, rotations, and reflections are rigid motions; they preserve distances and angle measures.
- A translation adds one fixed vector to every point.
- A reflection places each point and its image at equal perpendicular distances from a mirror line.
- A rotation turns every point through one angle around a fixed center.
- A dilation multiplies each distance from its center by a positive scale factor; lengths and perimeters scale by $k$, and areas scale by $k^2$.
- A composition applies transformations in sequence; the rightmost map is applied first, and order can matter.
- Inverse transformations undo the original transformation.
- Line symmetry is reflection symmetry; rotational symmetry is coincidence under a nontrivial rotation.
- A regular $n$-gon has $n$ lines of symmetry, rotational order $n$, and smallest positive rotational angle $360^\circ/n$.
- Diagrams illustrate transformations, but coordinate rules and preserved properties justify their mathematical claims.

## 26. Exercises

Use exact coordinates and degrees. Unless stated otherwise, rotations are counterclockwise for positive angles and dilations are centered at the origin when the center is not specified.

1. Translate $A(-2,5)$ by $\langle4,-3\rangle$. Find $A'$.
2. A translation sends $P(1,-4)$ to $P'(6,2)$. Find its vector.
3. Translate triangle $ABC$ with $A(0,1)$, $B(2,1)$, and $C(1,3)$ by $\langle-3,2\rangle$. Give all image vertices.
4. Does $A(-1,2)\mapsto A'(2,0)$ and $B(4,-3)\mapsto B'(7,-5)$ describe the same translation? State the vector if it does.
5. Reflect $P(6,-2)$ across the x-axis.
6. Reflect $Q(-3,7)$ across the y-axis.
7. Reflect $R(4,-1)$ across $y=x$.
8. Reflect $S(-2,5)$ across $y=-x$.
9. Reflect $T(3,-4)$ across the horizontal line $y=1$.
10. Reflect $U(-5,2)$ across the vertical line $x=-1$.
11. Rotate $A(2,5)$ by 90° counterclockwise about the origin.
12. Rotate $B(-4,3)$ by 180° about the origin.
13. Rotate $C(6,-2)$ by 270° counterclockwise about the origin.
14. Rotate $P(4,5)$ by 90° counterclockwise about $K(1,2)$.
15. A point is 7 units from a rotation center. How far is its image from that center?
16. Dilate $P(-3,4)$ by $k=2$ about the origin.
17. Dilate $Q(8,-6)$ by $k=\frac14$ about the origin.
18. Dilate $R(5,1)$ by $k=\frac12$ about $K(1,-1)$.
19. A dilation changes a length of 12 cm to 30 cm. Find the positive scale factor.
20. A figure is dilated by $k=\frac32$. By what factor does its area change?
21. Let $T(x,y)=(x+2,y-1)$. Find $T^{-1}$.
22. Reflecting a point twice across the same line gives what result?
23. Find $R(T(P))$ for $P(2,1)$, $T(x,y)=(x,y+3)$, and $R(x,y)=(x,-y)$.
24. Find $T(R(P))$ using the transformations in Exercise 23. Are the results equal?
25. What is the inverse of a 60° counterclockwise rotation about a fixed center?
26. A rectangle has side lengths 8 and 3. It is dilated by $k=2$. Find the image side lengths and perimeter factor.
27. How many lines of symmetry does a non-square rectangle have?
28. How many lines of symmetry does a regular pentagon have?
29. What is the rotational-symmetry order of a regular octagon?
30. What is the smallest positive rotational angle of a regular octagon?
31. A regular polygon has smallest rotational angle 45°. How many sides does it have?
32. Does a scalene triangle have a line of symmetry? Explain briefly.
33. Does a non-square rectangle have rotational symmetry? Give its order and smallest angle.
34. A square is reflected across a diagonal. Is the image congruent to the original? Does the square map onto itself?
35. A triangle is translated and then rotated. Is its final image congruent to the original? Explain.
36. A triangle is dilated by $k=3$ and then reflected. Is the final image congruent or similar to the original? State the length scale factor.

## 27. Selected answers

1. $A'=(2,2)$.
2. $\langle5,6\rangle$.
3. $A'=(-3,3)$, $B'=(-1,3)$, $C'=(-2,5)$.
4. Yes; vector $\langle3,-2\rangle$.
5. $(6,2)$.
6. $(3,7)$.
7. $(-1,4)$.
8. $(-5,2)$.
9. $(3,6)$.
10. $(3,2)$.
11. $(-5,2)$.
12. $(4,-3)$.
13. $(-2,-6)$.
14. $(-2,5)$.
15. 7 units.
16. $(-6,8)$.
17. $(2,-\frac32)$.
18. $(3,0)$.
19. $k=\frac52$.
20. $k^2=\frac94$.
21. $T^{-1}(x,y)=(x-2,y+1)$.
22. The original point; the composition is the identity.
23. $R(T(P))=(2,-4)$.
24. $T(R(P))=(2,2)$; no, the results differ.
25. A 60° clockwise rotation about the same center.
26. Side lengths 16 and 6; perimeter factor 2.
27. 2.
28. 5.
29. 8.
30. $45^\circ$.
31. 8 sides.
32. No; a scalene triangle has three unequal sides and no mirror line.
33. Yes; order 2, smallest angle $180^\circ$.
34. Yes; the image is congruent and the square maps onto itself.
35. Yes; both transformations are rigid motions, so the image is congruent.
36. Similar; corresponding lengths are multiplied by 3.

## 28. References and connections

- Math-Atlas Geometry, Chapter 06 — Similarity and Scale (scale factors and corresponding lengths).
- Math-Atlas Geometry, Chapter 09 — Coordinate Geometry (ordered pairs and coordinate rules).
- Math-Atlas Geometry, `README.md` — volume roadmap and figure-authoring conventions.
- Math-Atlas Graph Design System v1.0 — SVG palette, layout, watermark, footer, and quality checks.

**Next chapter:** Chapter 11 — Surface Area and Volume.
