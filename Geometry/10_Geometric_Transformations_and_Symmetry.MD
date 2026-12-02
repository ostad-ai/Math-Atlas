# Chapter 10 — Geometric Transformations and Symmetry

Geometric transformations describe how figures move, turn, flip, or change size in the plane. They provide a unified way to study congruence, similarity, and symmetry by tracking how points and figures map to images.

## 1. Prerequisites, objectives, and notation

This chapter assumes familiarity with the coordinate plane, ordered pairs, angle measure, congruent figures, similarity, and basic algebra. A **transformation** is a rule that maps every point of a plane to an image point. The original figure is the **preimage**; the result is the **image**. Corresponding points are named with primes, such as $A$ and $A′$.

By the end of this chapter, a learner should be able to describe and perform translations, reflections, rotations, and dilations; use coordinate rules; distinguish rigid motions from size-changing transformations; analyze compositions; and identify line and rotational symmetry. Unless stated otherwise, transformations act on the entire plane and preserve the order of corresponding vertices.

### Example 1 — Translate a point

Translate $P(-2,3)$ by vector $(5,-4)$.

**Solution.** Add the vector components: $P′=(-2+5,3-4)=(3,-1)$.

## 2. Transformations and images

A transformation assigns each point $P$ a unique image $P′$. Applying the same rule to every point of a figure produces its image. A transformation is **one-to-one** when distinct points have distinct images. A geometric transformation can change position, orientation, or size, depending on its type.

A diagram should show corresponding vertices clearly. The image is not a second unrelated figure: it is determined by the transformation rule.

### Example 2 — Identify corresponding vertices

Triangle $ABC$ maps to triangle $DEF$. State the corresponding vertices and sides.

**Solution.** The correspondence is $A\leftrightarrow D$, $B\leftrightarrow E$, and $C\leftrightarrow F$. Thus $AB\leftrightarrow DE$, $BC\leftrightarrow EF$, and $CA\leftrightarrow FD$.

## 3. Preimage, image, and correspondence

If triangle $ABC$ maps to triangle $A′B′C′$, then $A$ corresponds to $A′$, $B$ to $B′$, and $C$ to $C′$. The order in the names records the correspondence. Corresponding sides are $AB$ and $A′B′$, and corresponding angles are $\angle A$ and $\angle A′$.

A useful check is to trace each vertex through the stated rule before comparing lengths or angles.

### Example 3 — Check a rigid motion

A transformation maps a segment of length 7 to a segment of length 7 and an angle of $48^\circ$ to $48^\circ$. What additional property defines a rigid motion?

**Solution.** A rigid motion preserves the distance between every pair of points, not just one segment, and therefore preserves all angle measures. The stated measurements alone are examples of invariants, not a complete proof for an arbitrary mapping.

## 4. Rigid motions and invariants

A **rigid motion** (or isometry) preserves distances between all pairs of points. Therefore it preserves segment lengths, angle measures, collinearity, parallelism, and shape. Translations, rotations, and reflections are rigid motions. A dilation with scale factor other than $1$ is not a rigid motion because it changes lengths.

A rigid motion maps a figure to a congruent figure. Congruence means that all corresponding side lengths and angle measures agree.

### Example 4 — Translate a triangle

Translate $A(-4,-2)$, $B(-2,3)$, and $C(0,-2)$ by $(4,1)$.

**Solution.** Add $(4,1)$ to each vertex: $A′(0,-1)$, $B′(2,4)$, and $C′(4,-1)$.

## 5. Translations

A **translation** slides every point the same distance in the same direction. It is described by a vector, whose components record horizontal and vertical change. No point turns around a center, and the orientation of the figure is unchanged.

For a translation by vector $(a,b)$, every point $(x,y)$ maps to $(x+a,y+b)$.

<img src="figures/figure_10_1_translation_triangle.svg" />

*Figure 10.1. A triangle and its image after translation by vector (4, 1).*

### Example 5 — Write a translation rule

A point moves 3 units left and 6 units up. Write its coordinate rule.

**Solution.** The vector is $(-3,6)$, so $(x,y)\mapsto(x-3,y+6)$.

## 6. Translation rule and coordinates

The coordinate rule for a translation by $(a,b)$ is

$$
(x,y)\longrightarrow(x+a,y+b).
$$

A positive $a$ moves right and a negative $a$ moves left. A positive $b$ moves up and a negative $b$ moves down. The same vector must be applied to every vertex; otherwise the result is not a translation.

<img src="figures/figure_10_2_translation_coordinates.svg" />

*Figure 10.2. A point translated five units right and one unit down.*

### Example 6 — Reflect across the x-axis

Find the image of $P(4,-7)$ under reflection across the x-axis.

**Solution.** Change the sign of the y-coordinate: $P′(4,7)$.

## 7. Reflections

A **reflection** flips a figure across a fixed line called the **line of reflection**. Each point and its image lie on a line perpendicular to the mirror line, and the mirror line bisects the segment joining them. Points on the mirror line remain fixed.

A reflection preserves lengths and angle measures but reverses orientation: a clockwise order of vertices becomes counterclockwise, or vice versa.

### Example 7 — Reflect across the y-axis

Reflect $Q(-5,2)$ across the y-axis.

**Solution.** Change the sign of the x-coordinate: $Q′(5,2)$.

## 8. Reflection across the coordinate axes

Reflection across the x-axis changes the sign of the y-coordinate: $(x,y)\mapsto(x,-y)$. Reflection across the y-axis changes the sign of the x-coordinate: $(x,y)\mapsto(-x,y)$. A point on the reflecting axis is unchanged.

These rules can be checked by noting that the point and its image have equal perpendicular distances from the axis.

<img src="figures/figure_10_3_reflection_x_axis.svg" />

*Figure 10.3. A quadrilateral and its reflection across the x-axis.*

### Example 8 — Reflect across y = x

Find the reflection of $R(-3,6)$ across $y=x$.

**Solution.** Swap the coordinates: $R′(6,-3)$.

## 9. Reflection across y = x and y = −x

Reflection across $y=x$ swaps the coordinates: $(x,y)\mapsto(y,x)$. Reflection across $y=-x$ swaps the coordinates and changes both signs: $(x,y)\mapsto(-y,-x)$. These rules follow from perpendicular projection onto the mirror line and equal distance on opposite sides.

For a reflection across a line other than the axes, do not use an axis rule without first translating or rotating the coordinate system appropriately.

<img src="figures/figure_10_4_reflection_y_axis.svg" />

*Figure 10.4. A quadrilateral and its reflection across the y-axis.*

### Example 9 — Rotate 90 degrees counterclockwise

Rotate $P(2,-5)$ by $90^\circ$ counterclockwise about the origin.

**Solution.** Use $(x,y)\mapsto(-y,x)$. Thus $P′=(5,2)$.

## 10. Rotations

A **rotation** turns every point around a fixed point called the **center of rotation** by a specified angle and direction. The center remains fixed. Each point and its image are the same distance from the center, and the angle from the original ray to the image ray is the rotation angle.

A positive angle is conventionally counterclockwise; a negative angle is clockwise.

<img src="figures/figure_10_5_reflection_y_equals_x.svg" />

*Figure 10.5. A quadrilateral reflected across the line y = x.*

### Example 10 — Rotate 180 degrees

Rotate $Q(-4,3)$ by $180^\circ$ about the origin.

**Solution.** Use $(x,y)\mapsto(-x,-y)$. Thus $Q′=(4,-3)$.

## 11. Quarter-turns and half-turns about the origin

For a $90^\circ$ counterclockwise rotation about the origin, $(x,y)\mapsto(-y,x)$. For a $90^\circ$ clockwise rotation, $(x,y)\mapsto(y,-x)$. A $180^\circ$ rotation maps $(x,y)\mapsto(-x,-y)$.

A half-turn is equivalent to a point reflection through the center: the center is the midpoint of the segment joining each point to its image.

<img src="figures/figure_10_6_rotation_90_counterclockwise.svg" />

*Figure 10.6. A quadrilateral rotated 90° counterclockwise about the origin.*

### Example 11 — Rotate about a non-origin center

Rotate $P(5,2)$ by $180^\circ$ about $C(1,-1)$.

**Solution.** Use $(2h-x,2k-y)$: $P′=(2-5,-2-2)=(-3,-4)$. The midpoint of $(5,2)$ and $(-3,-4)$ is $(1,-1)$, the center.

## 12. Rotations about a point other than the origin

To rotate a point about $C(h,k)$, first translate the center to the origin, apply the origin-centered rotation, and translate back. For a $180^\circ$ turn, the rule is especially simple:

$$
(x,y)\longrightarrow(2h-x,\,2k-y).
$$

The center is the midpoint of the original and image points. For a quarter-turn, the same translate–rotate–translate method avoids memorizing a long formula.

<img src="figures/figure_10_7_rotation_180_center.svg" />

*Figure 10.7. A rectangle rotated 180° about the center K(1, −1).*

### Example 12 — Identify a dilation

A dilation centered at the origin has scale factor 3. Find the image of $A(-2,4)$.

**Solution.** Multiply both coordinates by 3: $A′(-6,12)$.

## 13. Dilations and scale factors

A **dilation** changes the size of a figure from a fixed center. The **scale factor** $k$ tells how each distance from the center is multiplied. If $k>1$, the image is an enlargement; if $0<k<1$, it is a reduction. If $k=1$, every point stays where it is.

For a positive scale factor, the image lies on the same ray from the center as the original point. A negative scale factor, when included, places the image on the opposite ray and combines scaling with a half-turn.

### Example 13 — Enlarge a triangle

A triangle has vertices $(1,1)$, $(3,1)$, and $(2,2)$. Find the image under a dilation centered at the origin with scale factor 2.

**Solution.** Multiply every coordinate by 2. The image vertices are $(2,2)$, $(6,2)$, and $(4,6)$. Each side length doubles and each angle is unchanged.

## 14. Dilation centered at the origin

A dilation centered at the origin with scale factor $k$ follows

$$
(x,y)\longrightarrow(kx,ky).
$$

Every length is multiplied by $|k|$, every angle measure is preserved, and corresponding sides remain parallel. The image is similar to the preimage. Area is multiplied by $k^2$ when $k$ is positive (more generally by $k^2$ for any real nonzero $k$).

<img src="figures/figure_10_8_dilation_enlargement.svg" />

*Figure 10.8. A triangle enlarged by a dilation centered at the origin with scale factor 2.*

### Example 14 — Reduce a point

Find the image of $P(8,-6)$ under a dilation centered at the origin with scale factor $\frac14$.

**Solution.** Multiply both coordinates by $\frac14$: $P′(2,-\frac32)$.

## 15. Dilation centered at any point

For a dilation with center $C(h,k)$ and scale factor $r$, the image of $P(x,y)$ is

$$
P′\bigl(h+r(x-h),\ k+r(y-k)\bigr).
$$

This formula measures the vector from the center to the point and multiplies that vector by $r$. The center itself is fixed. For $r>0$, the center, point, and image lie on the same ray, with $CP′=r\,CP$.

<img src="figures/figure_10_9_dilation_reduction.svg" />

*Figure 10.9. A triangle reduced by a dilation centered at the origin with scale factor 1/2.*

### Example 15 — Dilate from a different center

Dilate $P(6,5)$ by scale factor $\frac12$ about $C(2,1)$.

**Solution.** The vector from $C$ to $P$ is $(4,4)$. Half is $(2,2)$, so $P′=C+(2,2)=(4,3)$.

## 16. Similarity and congruence under transformations

A composition of a dilation and rigid motions produces a similarity transformation: corresponding angles are equal and corresponding lengths have one common scale factor. If the overall scale factor is $1$, the result is congruent; otherwise it is similar but not congruent.

A dilation does not generally preserve lengths, but it does preserve angle measures, collinearity, and ratios of lengths along corresponding segments.

### Example 16 — Compare similarity and congruence

A dilation maps a triangle's side lengths 4, 5, and 6 to 8, 10, and 12. Are the triangles congruent or merely similar?

**Solution.** All side lengths are multiplied by 2, so the triangles are similar. They are not congruent because their corresponding side lengths are not equal.

## 17. Orientation and transformation type

Translations and rotations preserve orientation. Reflections reverse orientation. A positive dilation preserves orientation; a negative dilation reverses it because it includes a half-turn through the center. Orientation can be tracked by the clockwise or counterclockwise order of three noncollinear vertices.

This distinction helps identify a transformation from a diagram, but the coordinate rule or geometric definition should provide the proof.

### Example 17 — Determine orientation

Which of a translation, rotation, and reflection reverses orientation?

**Solution.** A reflection reverses orientation. Translations and rotations preserve it.

## 18. Compositions of transformations

A **composition** applies one transformation after another. The notation $T_2\circ T_1$ means apply $T_1$ first and then $T_2$. The intermediate image after the first step becomes the preimage for the second.

Compositions of rigid motions are rigid motions. A composition involving dilations has an overall scale factor equal to the product of the scale factors, provided the transformations are defined in the plane.

### Example 18 — Compose a translation and reflection

Apply translation $(3,2)$ to $P(1,-4)$, then reflect the result across the x-axis.

**Solution.** After translation, $P_1=(4,-2)$. Reflecting gives $P′=(4,2)$.

## 19. Order in a composition

The order of transformations can matter. For example, translating a point and then reflecting it across the x-axis generally gives a different result from reflecting first and then translating by the same vector. In symbols, transformations need not commute: $R\circ T$ may differ from $T\circ R$.

To avoid ambiguity, write each intermediate coordinate pair and apply the next rule to that result, not to the original point.

<img src="figures/figure_10_10_composition_translation_reflection.svg" />

*Figure 10.10. A translation followed by a reflection, with the intermediate image shown.*

### Example 19 — Show order matters

Start with $P(1,2)$. Compare: translate by $(3,0)$ then reflect across x-axis, versus reflect first then translate by $(3,0)$.

**Solution.** Translation then reflection: $(1,2)\to(4,2)\to(4,-2)$. Reflection then translation: $(1,2)\to(1,-2)\to(4,-2)$. For this vector, the results coincide because the translation is parallel to the mirror line; a vertical translation would show the order difference.

## 20. Symmetry and invariant figures

A figure has **symmetry** when a non-identity transformation maps it onto itself. A line of symmetry is a reflection axis. Rotational symmetry occurs when a rotation by an angle strictly between $0^\circ$ and $360^\circ$ maps the figure onto itself.

The identity transformation maps every figure to itself, but it is not counted as a nontrivial symmetry when identifying symmetry axes or rotational order.

### Example 20 — Find a line of symmetry

How many lines of symmetry does a non-equilateral isosceles triangle have?

**Solution.** It has exactly one: the perpendicular bisector of the base through the apex.

## 21. Line symmetry

A line is a **line of symmetry** when reflection across it leaves the entire figure unchanged. Every point on the line stays fixed, and points on opposite sides occur in matching pairs. A figure may have no line of symmetry, one line, or several lines.

A regular polygon with $n$ sides has $n$ lines of symmetry. Some nonregular figures also have reflection symmetry, so regularity is sufficient but not necessary.

### Example 21 — Test rotational symmetry

What is the smallest positive angle of rotational symmetry of a regular pentagon?

**Solution.** A regular pentagon has order 5, so the smallest angle is $360^\circ/5=72^\circ$.

## 22. Rotational symmetry and order

A figure has rotational symmetry of order $n$ if it maps onto itself exactly $n$ times during a full $360^\circ$ turn, counting the starting position. The smallest positive angle that maps it onto itself is $360^\circ/n$.

A regular $n$-gon has rotational symmetry of order $n$. For example, a regular hexagon has order $6$ and a smallest positive symmetry angle of $60^\circ$.

<img src="figures/figure_10_11_line_symmetry_triangle.svg" />

*Figure 10.11. An isosceles triangle with its line of reflection symmetry.*

### Example 22 — Symmetry order

A regular octagon is rotated by $45^\circ$. Does it map onto itself, and what is its rotational order?

**Solution.** Yes. Its order is 8 because $360^\circ/45^\circ=8$.

## 23. Classifying regular polygons by symmetry

A regular polygon has all sides and all interior angles congruent. Its rotational symmetry order equals its number of sides, and it has the same number of reflection axes. The axes pass through opposite vertices, opposite side midpoints, or both, depending on whether the number of sides is odd or even.

For an odd-sided regular polygon, each reflection axis passes through one vertex and the midpoint of the opposite side. For an even-sided regular polygon, half the axes pass through opposite vertices and half through opposite side midpoints.

<img src="figures/figure_10_12_rotational_symmetry_hexagon.svg" />

*Figure 10.12. A regular hexagon with rotational symmetry of order 6.*

### Example 23 — Use symmetry of a regular polygon

How many reflection axes does a regular decagon have?

**Solution.** A regular decagon has 10 lines of symmetry, one associated with each vertex/opposite-vertex or side-midpoint pairing.

## 24. Using transformations to establish congruence

Two figures are congruent if a sequence of rigid motions maps one exactly onto the other. Such a sequence may include translations, rotations, and reflections. A dilation with scale factor different from $1$ cannot be part of a congruence mapping unless later scaling reverses it so that the overall scale factor is $1$.

This transformation viewpoint gives a precise meaning to “same shape and same size,” independent of where the figures are drawn.

### Example 24 — Rigid-motion congruence

Explain why a triangle and its image under two successive reflections are congruent.

**Solution.** Each reflection preserves all distances and angle measures. Their composition is therefore a rigid motion, so corresponding sides and angles remain equal; the triangles are congruent.

## 25. Problem-solving strategy and common errors

For a coordinate transformation problem: (1) identify the transformation and its parameters; (2) write the coordinate rule; (3) apply it to every vertex; (4) label the image consistently; and (5) check an invariant such as distance, angle, center, or scale factor. For a composition, show each intermediate step.

Common errors include reversing clockwise and counterclockwise rules, applying a translation vector with inconsistent signs, using an axis-reflection rule for a different mirror line, and confusing a dilation's scale factor with its area factor.

### Example 25 — Check a multi-step transformation

Point $A(2,1)$ is reflected across the y-axis and then dilated by scale factor 2 about the origin. Find the final image.

**Solution.** Reflection gives $(-2,1)$. The dilation gives $(-4,2)$. The final image is $A′(-4,2)$.

## Exercises

Solve each problem. Give exact coordinates and include a brief justification when a question asks you to explain.

1. Translate $A(-3,2)$ by $(4,-5)$. Give the image coordinates.
2. A point moves 7 units right and 2 units down. Write the translation rule.
3. Under a translation by $(-2,3)$, find the image of $P(5,-1)$.
4. A figure is translated. State three measurements or relationships that remain unchanged.
5. Reflect $A(6,-4)$ across the x-axis.
6. Reflect $B(-3,7)$ across the y-axis.
7. Reflect $C(2,-5)$ across $y=x$.
8. Reflect $D(-4,1)$ across $y=-x$.
9. A point lies on the line of reflection. Where does its image lie? Explain.
10. Rotate $P(3,4)$ by $90^\circ$ counterclockwise about the origin.
11. Rotate $Q(-2,6)$ by $90^\circ$ clockwise about the origin.
12. Rotate $R(5,-3)$ by $180^\circ$ about the origin.
13. Rotate $A(4,1)$ by $180^\circ$ about $C(2,-2)$.
14. Describe how to rotate a point $90^\circ$ counterclockwise about a center other than the origin.
15. Dilate $P(-3,5)$ by scale factor 2 about the origin.
16. Dilate $Q(10,-8)$ by scale factor $\frac12$ about the origin.
17. A segment of length 9 is dilated by scale factor $\frac23$. Find the image length.
18. A figure's area is 20 square units. Find the image area under a dilation of scale factor 3.
19. Dilate $P(7,5)$ by scale factor $\frac12$ about $C(3,1)$.
20. A triangle has side lengths 3, 4, and 5. Its image has side lengths 6, 8, and 10. State the relationship and scale factor.
21. Which transformations among translation, rotation, reflection, and dilation are always rigid motions?
22. Does a reflection preserve orientation? Explain briefly.
23. Translate $P(2,-1)$ by $(1,4)$, then reflect across the x-axis. Find the final image.
24. Reflect $Q(-1,3)$ across the y-axis, then translate by $(2,-2)$. Find the final image.
25. Give an example showing that a translation and reflection may produce different results when their order is reversed.
26. How many lines of symmetry does a non-equilateral isosceles triangle have?
27. How many lines of symmetry does a square have?
28. Find the smallest positive rotational symmetry angle of a regular hexagon.
29. A regular polygon has rotational symmetry order 9. Find its smallest positive symmetry angle.
30. A regular 12-gon has how many reflection axes?
31. A rectangle that is not a square has how many lines of symmetry?
32. Explain why a regular pentagon has rotational symmetry of order 5.
33. Two figures are related by a sequence of three reflections. Must they be congruent? Explain.
34. A dilation with scale factor 4 is followed by a dilation with scale factor $\frac14$, both centered at the origin. Describe the composition.
35. Point $A(2,3)$ is reflected across the x-axis and then rotated $180^\circ$ about the origin. Find the final image.
36. A figure is enlarged by a dilation with scale factor 3. By what factor does its perimeter change, and by what factor does its area change?

## Selected answers

1. $A′(1,-3)$. 
2. $(x,y)\mapsto(x+7,y-2)$. 
3. $P′(3,2)$. 
4. Distances, angle measures, collinearity/parallelism are preserved. 
5. $(6,4)$. 
6. $(3,7)$. 
7. $(-5,2)$. 
8. $(-1,4)$. 
9. It remains fixed because it lies on the mirror line. 
10. $(-4,3)$. 
11. $(6,2)$. 
12. $(-5,3)$. 
13. $A′=(0,-5)$. 
14. Translate the center to the origin, apply $(x,y)\mapsto(-y,x)$, then translate back. 
15. $(-6,10)$. 
16. $(5,-4)$. 
17. $6$ units. 
18. $180$ square units. 
19. $P′=(5,3)$. 
20. Similar, scale factor 2. 
21. Translations, rotations, and reflections. 
22. No; reflection reverses orientation. 
23. $(3,-3)$. 
24. $(3,1)$. 
25. For $P(1,2)$ with vertical translation $(0,1)$: translate then reflect gives $(1,-3)$; reflect then translate gives $(1,-1)$. 
26. One. 
27. Four. 
28. $60^\circ$. 
29. $40^\circ$. 
30. Twelve. 
31. Two. 
32. It maps onto itself every $72^\circ$, giving five positions in a full turn. 
33. Yes; each reflection is a rigid motion, so their composition preserves distances and angles. 
34. The identity transformation; overall scale factor $1$. 
35. $(-2,3)$. 
36. Perimeter factor $3$; area factor $9$.

## Chapter summary

- Translations add a fixed vector to every point; reflections mirror points across a line; rotations turn points about a center; dilations multiply distances from a center by a scale factor.
- Translations, rotations, and reflections are rigid motions and preserve lengths and angle measures. Dilations preserve angle measures and proportional lengths, but generally change size.
- Coordinate rules make transformations systematic. For a composition, apply each rule in the stated order and track intermediate images.
- A line of symmetry is a reflection axis. Rotational symmetry is described by its order and smallest positive angle.

## Key formulas and coordinate rules

| Transformation | Coordinate rule |
|---|---|
| Translation by $(a,b)$ | $(x,y)\mapsto(x+a,y+b)$ |
| Reflection in x-axis | $(x,y)\mapsto(x,-y)$ |
| Reflection in y-axis | $(x,y)\mapsto(-x,y)$ |
| Reflection in $y=x$ | $(x,y)\mapsto(y,x)$ |
| Reflection in $y=-x$ | $(x,y)\mapsto(-y,-x)$ |
| Rotation $90^\circ$ counterclockwise about origin | $(x,y)\mapsto(-y,x)$ |
| Rotation $90^\circ$ clockwise about origin | $(x,y)\mapsto(y,-x)$ |
| Rotation $180^\circ$ about origin | $(x,y)\mapsto(-x,-y)$ |
| Dilation by $k$ about origin | $(x,y)\mapsto(kx,ky)$ |

For a regular $n$-gon, the rotational symmetry order is $n$ and the smallest positive rotational symmetry angle is $360^\circ/n$.
