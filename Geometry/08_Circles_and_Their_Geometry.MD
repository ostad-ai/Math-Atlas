# Geometry 08 — Circles and Their Geometry

## 1. Introduction

A circle is more than a round boundary. Its radii, chords, arcs, tangents, and secants form a rich system of relationships. Some of these relationships connect lengths; others connect angles and arcs. The same geometry also leads to practical formulas for circumference, area, arc length, and sector area.

This chapter works in the Euclidean plane. A diagram supports the reasoning but does not replace a stated condition or a proof. Unless a problem says otherwise, circles are ordinary nondegenerate circles, lengths are positive, and angle measures are in degrees.

### Learning objectives

By the end of this chapter, you should be able to:

- identify a circle's center, radius, diameter, chord, secant, and tangent;
- use perpendicular-radius and equal-chord relationships;
- distinguish minor arcs, major arcs, and semicircles;
- relate central angles, inscribed angles, and intercepted arcs;
- use the angle relationships of cyclic quadrilaterals;
- recognize tangent lines and apply tangent-radius and equal-tangent-segment theorems;
- solve angle and length problems involving intersecting chords and secants;
- use the circumference and area formulas;
- calculate arc lengths and sector areas from a central angle;
- check units, intercepted arcs, and segment conventions in multi-step problems.

### Prerequisites and notation

You should know angle measure, triangle congruence and similarity, the Pythagorean theorem, proportions, and area formulas for plane figures. A **circle** is the set of all points in a plane at a fixed distance from one point. Its interior together with its boundary is called the **disk**.

A circle with center $O$ and radius $r$ may be named circle $O$. Points on the circle are written with capital letters. An arc is named by placing a curved arc symbol above its endpoint letters, as in $\widehat{AB}$; an angle is named with the angle symbol, as in $\angle AOB$. In this chapter, these symbols also stand for the numerical measures used in equations, so no $m$ prefix is written. A degree symbol ($^\circ$) indicates degree measure.

Unless stated otherwise, an arc measure is in degrees, a central angle is between $0^\circ$ and $360^\circ$, and a minor arc has measure less than $180^\circ$.

## 2. A circle and its basic parts

A **circle** with center $O$ and radius $r$ consists of all points $P$ satisfying $OP=r$. Every radius of one circle has the same length. The **interior** of the circle is the set of points whose distance from $O$ is less than $r$; the **disk** includes this interior and the circle itself.

<img src="figures/figure_08_1_circle_parts.svg" />

*Figure 8.1. A radius joins the center to the circle, a diameter passes through the center, and a chord joins two points on the circle.*

A **radius** is a segment from the center to a point on the circle. A **diameter** is a chord that passes through the center. A **chord** is a segment whose endpoints lie on the circle. A **secant line** intersects the circle at two points, while a **tangent line** touches the circle at exactly one point.

### Example 1 — Identify basic parts

A circle has center $O$ and radius 6 cm. Segment $AB$ passes through $O$ with endpoints on the circle, and segment $CD$ joins two other points on the circle without passing through $O$. Find the diameter and identify the type of segment $CD$.

**Solution.** The diameter is twice the radius, so $AB=2\cdot6=12$ cm. Segment $CD$ is a chord. It is not a diameter because it does not pass through the center.

## 3. Radii, diameters, and chords

Every diameter is a chord, but not every chord is a diameter. The diameter is the longest chord of a circle. If a circle has radius $r$ and diameter $d$, then

$$
d=2r,\qquad r=\frac{d}{2}.
$$

The diameter is the greatest possible distance between two points on the circle. A chord that is not a diameter lies entirely to one side of the center or passes near it without going through it.

### Example 2 — Convert between radius and diameter

A bicycle wheel is modeled by a circle with diameter 18 inches. Find its radius.

**Solution.** The radius is half the diameter:

$$
r=\frac{18}{2}=9\text{ in.}
$$

The radius is 9 inches.

## 4. A perpendicular from the center to a chord

A perpendicular segment from the center of a circle to a chord bisects the chord. In other words, if $OM\perp AB$ and $A$ and $B$ lie on a circle centered at $O$, then $AM=MB$.

<img src="figures/figure_08_2_perpendicular_bisects_chord.svg" />

*Figure 8.2. The perpendicular from the center to a chord meets it at its midpoint.*

The result follows by comparing right triangles $OMA$ and $OMB$. Their hypotenuses $OA$ and $OB$ are radii, and they share leg $OM$. The triangles are congruent by the hypotenuse–leg criterion, so their corresponding chord halves are equal.

The converse is also useful: the line from the center to the midpoint of a chord is perpendicular to that chord.

### Example 3 — Find a chord using its distance from the center

A circle has radius 13 cm. A chord is 5 cm from the center, measured along the perpendicular from the center to the chord. Find the chord length.

**Solution.** The perpendicular bisects the chord. Let half the chord be $x$. A right triangle has hypotenuse 13 and legs 5 and $x$:

$$
x^2+5^2=13^2.
$$

Thus $x^2=144$, so $x=12$ cm. The full chord is $2\cdot12=24$ cm.

### Example 4 — Find the radius from a chord

A chord is 10 cm long, and its perpendicular distance from the center is 12 cm. Find the radius.

**Solution.** Half the chord is 5 cm. The radius is the hypotenuse of a right triangle with legs 5 and 12:

$$
r=\sqrt{5^2+12^2}=\sqrt{169}=13\text{ cm}.
$$

## 5. Equal chords and their distances from the center

In the same circle, or in congruent circles:

- equal chords are equidistant from the center;
- chords equidistant from the center are equal;
- equal chords intercept equal minor arcs and equal central angles;
- equal minor arcs have equal corresponding chords.

<img src="figures/figure_08_3_equal_chords.svg" />

*Figure 8.3. Equal chords lie at equal perpendicular distances from the center.*

The distance from a point to a line is measured along a perpendicular. Comparing ordinary slanted segments from the center to two chords does not establish that the chords are equally distant.

### Example 5 — Compare two chords

Two chords of the same circle have equal lengths. The perpendicular distance from the center to the first chord is 7 cm. How far is the second chord from the center?

**Solution.** Equal chords in the same circle are equidistant from the center. The second chord is also 7 cm from the center.

## 6. Arcs and arc measure

An **arc** is a connected part of a circle's circumference between two endpoints. A **minor arc** is shorter than a semicircle and has measure less than $180^\circ$. A **major arc** is longer than a semicircle and has measure greater than $180^\circ$. A **semicircle** is half a circle and has measure $180^\circ$; its endpoints are the endpoints of a diameter.

A two-letter arc name, such as $\widehat{AB}$, normally denotes the minor arc. When an arc must be distinguished from the other arc with the same endpoints, use a three-letter name. The middle letter identifies a point on the arc. For example, the arc from $A$ to $B$ that passes through $C$ is named:

$$
\widehat{ACB}
$$

A complete circle measures $360^\circ$. Therefore, when a minor arc and its corresponding major arc share the same endpoints, their measures add to $360^\circ$.

### Example 6 — Find a minor arc

The central angle $\angle AOB$ measures $84^\circ$. Find the measure of minor arc $\widehat{AB}$.

**Solution.** A central angle and its intercepted minor arc have the same measure. Therefore $\widehat{AB}=84^\circ$.

### Example 7 — Find a major arc

The minor arc $\widehat{AB}$ measures $110^\circ$. Let $C$ be a point on the major arc from $A$ to $B$. Find the measure of the major arc from $A$ to $B$ through $C$.

**Solution.** The two arcs make a complete circle:

$$
\widehat{ACB}=360^\circ-110^\circ=250^\circ.
$$

The major arc measures $250^\circ$.

## 7. Central angles

A **central angle** has its vertex at the center of a circle. Its sides are radii. The measure of a central angle equals the measure of its intercepted arc.

<img src="figures/figure_08_4_central_angle_and_arc.svg" />

*Figure 8.4. The central angle and its intercepted minor arc have equal measures.*

If a central angle measures $\theta$, the corresponding minor arc measures $\theta$ degrees. Central angles around one point add to $360^\circ$. This makes it possible to find a missing arc by subtracting the known central angles from $360^\circ$.

An arc's degree measure is an angle measure, not a length. The physical length of an arc also depends on the circle's radius; arc length is developed later in the chapter.

## 8. Inscribed angles

An **inscribed angle** has its vertex on the circle and its sides are chords. Its **intercepted arc** is the arc between the chord endpoints that does not contain the angle's vertex.

**Inscribed-angle theorem.** The measure of an inscribed angle is half the measure of its intercepted arc:

$$
\angle ACB=\frac{1}{2}\widehat{AB}.
$$

<img src="figures/figure_08_5_inscribed_angle.svg" />

*Figure 8.5. An inscribed angle measures half the degree measure of its intercepted arc.*

The intercepted arc must be identified carefully. It is the arc between the chord endpoints on the side opposite the angle's vertex, not the arc that passes through the vertex.

### Example 8 — Find an inscribed angle

An inscribed angle intercepts an arc measuring $124^\circ$. Find the angle measure.

**Solution.** An inscribed angle is half its intercepted arc:

$$
\angle=\frac{124^\circ}{2}=62^\circ.
$$

### Example 9 — Find an intercepted arc

The inscribed angle $\angle ACB$ measures $38^\circ$. Find the measure of the intercepted minor arc from $A$ to $B$ that does not contain $C$. Let $D$ be a point on this minor arc; use $D$ as the middle letter when naming the arc.

**Solution.** The measure of an intercepted arc is twice the inscribed angle:

$$
\widehat{ADB}=2\cdot38^\circ=76^\circ.
$$

## 9. Angles that intercept the same arc

Inscribed angles that intercept the same arc are equal. Their vertices may be at different points on the circle, but the angle measures depend on the same intercepted arc.

A particularly important case occurs when an inscribed angle intercepts a semicircle. Its intercepted arc measures $180^\circ$, so the angle measures $90^\circ$. Thus an angle subtended by a diameter at a point on the circle is a right angle.

<img src="figures/figure_08_6_angles_in_same_segment.svg" />

*Figure 8.6. Inscribed angles that intercept the same arc are equal; an angle subtended by a diameter is a right angle.*

### Example 10 — Use the same-arc relationship

Two inscribed angles intercept the same arc. One measures $43^\circ$. Find the other angle.

**Solution.** Inscribed angles intercepting the same arc are equal, so the other angle is also $43^\circ$.

## 10. Cyclic quadrilaterals

A **cyclic quadrilateral** is a quadrilateral whose four vertices lie on one circle. Its opposite angles are supplementary:

$$
\angle A+\angle C=180^\circ,\qquad \angle B+\angle D=180^\circ.
$$

<img src="figures/figure_08_7_cyclic_quadrilateral.svg" />

*Figure 8.7. Opposite angles of a cyclic quadrilateral are supplementary.*

This follows from the inscribed-angle theorem: opposite angles intercept the two arcs between the same pair of opposite vertices, and those arcs together make $360^\circ$. Half of their sum is therefore $180^\circ$.

The converse is also useful: a **convex quadrilateral** is cyclic if a pair of its opposite interior angles is supplementary.

### Example 11 — Find an opposite angle

A cyclic quadrilateral has one interior angle measuring $112^\circ$. Find the angle opposite it.

**Solution.** Opposite angles of a cyclic quadrilateral add to $180^\circ$:

$$
180^\circ-112^\circ=68^\circ.
$$

The opposite angle is $68^\circ$.

## 11. Tangents and radii

A **tangent line** touches a circle at exactly one point, called the **point of tangency**. A **secant line** passes through the circle and intersects it at two points.

A radius drawn to a point of tangency is perpendicular to the tangent line. Conversely, if a line is perpendicular to a radius at the point where the radius meets the circle, the line is tangent to the circle there.

<img src="figures/figure_08_8_tangent_radius.svg" />

*Figure 8.8. The radius to a point of tangency is perpendicular to the tangent line.*

A line that merely looks as though it touches a circle in a sketch is not enough to prove tangency. Use the one-point condition or the perpendicular-radius theorem.

### Example 12 — Test a proposed tangent

A circle has center $O$, and $T$ lies on the circle. A line through $T$ is perpendicular to radius $OT$. What can be concluded?

**Solution.** By the converse of the tangent-radius theorem, the line is tangent to the circle at $T$.

## 12. Tangent segments and tangent–chord angles

Two tangent segments drawn from the same external point to a circle have equal lengths. If $P$ is outside a circle and $PA$ and $PB$ are tangent segments, then

$$
PA=PB.
$$

<img src="figures/figure_08_9_tangent_segments_and_chord_angle.svg" />

*Figure 8.9. Tangent segments from one external point are equal, and a tangent–chord angle is related to its intercepted arc.*

A second relationship connects a tangent and a chord. The angle formed by a tangent and a chord through the point of tangency has measure equal to half the measure of its intercepted arc. The angle must be paired with the arc on the side of the angle; do not automatically use the other arc between the chord endpoints.

### Example 13 — Find two tangent lengths

From an external point $P$, two tangent segments have lengths $x+2$ and $3x-6$. Find $x$ and the tangent length.

**Solution.** Tangent segments from the same external point are equal:

$$
x+2=3x-6.
$$

Thus $8=2x$, so $x=4$. Each tangent segment has length $x+2=6$ units.

### Example 14 — Find a tangent–chord angle

A tangent–chord angle intercepts an arc measuring $96^\circ$. Find the angle measure.

**Solution.** The angle is half its intercepted arc:

$$
\frac{96^\circ}{2}=48^\circ.
$$

## 13. Angles formed by intersecting chords inside a circle

When two chords intersect inside a circle, each of the angles formed has measure equal to half the sum of the measures of the arcs intercepted by that angle and its vertical angle.

For chords $AB$ and $CD$ intersecting at $P$, one pair of vertical angles satisfies

$$
\angle APC=\frac{1}{2}\left(\widehat{AC}+\widehat{BD}\right).
$$

<img src="figures/figure_08_10_intersecting_chords.svg" />

*Figure 8.10. An angle formed by two intersecting chords inside a circle is half the sum of the two opposite intercepted arcs.*

The two arcs in the sum are not necessarily equal. They are the arcs intercepted by the chosen angle and its vertical angle.

### Example 15 — Find an angle inside a circle

Two chords intersect inside a circle. The intercepted arcs for an angle and its vertical angle measure $110^\circ$ and $50^\circ$. Find the angle.

**Solution.**

$$
\angle=\frac{110^\circ+50^\circ}{2}=80^\circ.
$$

### Example 16 — Use the intersecting-chords length relationship

Two chords intersect at $P$. The segments of one chord have lengths 3 cm and 8 cm. The segments of the other chord have lengths 4 cm and $x$ cm. Find $x$.

**Solution.** The products of the two segments of each chord are equal:

$$
3\cdot8=4\cdot x.
$$

Thus $24=4x$ and $x=6$ cm.

## 14. Secants and angles outside a circle

A **secant** is a line that intersects a circle at two points. From an external point, two secants form an exterior angle. Its measure is half the difference of the measures of the intercepted arcs: the larger, farther arc minus the smaller, nearer arc.

<img src="figures/figure_08_11_secants_and_external_angle.svg" />

*Figure 8.11. An exterior angle formed by two secants is half the difference of the far and near intercepted arcs.*

For a tangent and a secant, or for two tangents, the corresponding exterior-angle relationship also uses half the difference of the intercepted arcs. Keep the order clear: subtract the near arc from the far arc, then divide by 2.

### Example 17 — Find an exterior secant angle

Two secants from an external point intercept a far arc of $154^\circ$ and a near arc of $66^\circ$. Find the exterior angle.

**Solution.**

$$
\angle=\frac{154^\circ-66^\circ}{2}=44^\circ.
$$

## 15. Segment products: the power-of-a-point relationships

The same external point can produce important length relationships.

**Intersecting chords inside the circle:** if two chords intersect at $P$, then

$$
PA\cdot PB=PC\cdot PD.
$$

**Two secants from an external point:** if one secant meets the circle first at $A$ and then at $B$, and another meets it first at $C$ and then at $D$, then

$$
PA\cdot PB=PC\cdot PD.
$$

Here each product is **external segment times whole secant length**. For example, $PB$ is the entire distance from $P$ to the far intersection $B$, not just the portion inside the circle.

**A tangent and a secant from an external point:** if $PT$ is tangent and the secant meets the circle at $A$ and $B$, then

$$
PT^2=PA\cdot PB.
$$

<img src="figures/figure_08_12_power_of_a_point.svg" />

*Figure 8.12. Intersecting chords, two secants, and a tangent–secant pair produce related segment-product equations.*

These relationships are often called **power-of-a-point theorems**. The point $P$ is fixed, and the products are equal for the different lines through it.

### Example 18 — Find a missing secant length

From an external point $P$, one secant has external segment 4 cm and whole length 10 cm. A second secant has external segment 5 cm and whole length $x$ cm. Find $x$.

**Solution.** External segment times whole secant length gives

$$
4\cdot10=5\cdot x.
$$

Thus $x=8$ cm.

### Example 19 — Find a tangent length

A tangent and a secant are drawn from the same external point. The secant's external segment is 4 cm and its whole length is 9 cm. Find the tangent length $t$.

**Solution.**

$$
t^2=4\cdot9=36.
$$

A length is positive, so $t=6$ cm.

## 16. Circumference

The **circumference** is the distance around a circle. It is proportional to the diameter, and the constant ratio is the irrational number $\pi$:

$$
\frac{C}{d}=\pi.
$$

Therefore

$$
C=\pi d=2\pi r.
$$

Use the exact form with $\pi$ unless a decimal approximation is requested. For a numerical estimate, use the stated precision for $\pi$ or a calculator value. The circumference is a length, so its units are ordinary linear units such as cm or m.

### Example 20 — Find a circumference

A circular table has diameter 14 ft. Find its exact circumference and an approximation to the nearest hundredth.

**Solution.**

$$
C=\pi d=14\pi\text{ ft}\approx43.98\text{ ft}.
$$

### Example 21 — Recover a radius from circumference

A circular track has circumference $18\pi$ m. Find its radius.

**Solution.** Since $C=2\pi r$,

$$
18\pi=2\pi r\quad\Rightarrow\quad r=9\text{ m}.
$$

## 17. Area of a circle

The **area** of a disk of radius $r$ is

$$
A=\pi r^2.
$$

The formula uses the radius, not the diameter. If the diameter is given, first divide by 2. Area is measured in square units; a radius in centimetres produces an area in square centimetres.

The number $\pi$ appears in both circumference and area, but their units and dimensions differ: circumference grows in proportion to $r$, while area grows in proportion to $r^2$.

### Example 22 — Find the area from a radius

A circular garden has radius 5.5 m. Find its exact area and an approximation to the nearest hundredth.

**Solution.**

$$
A=\pi(5.5)^2=30.25\pi\text{ m}^2\approx95.03\text{ m}^2.
$$

## 18. Arc length

The **arc length** is the distance measured along the circle between the arc's endpoints. When the central angle $\theta$ is measured in **radians**, the arc length is given directly by

$$
s=r\theta.
$$

The angle must be in radians in this formula. If an angle is supplied in degrees, convert it first using $180^\circ=\pi$ radians.

<img src="figures/figure_08_13_circle_measurements.svg" />

*Figure 8.13. Circumference, area, arc length, and sector area depend on the radius and, where needed, a central angle.*

Use the central angle that intercepts the chosen arc. The formula works for minor arcs and major arcs when the corresponding central angle is used. The result is a length, not an area.

### Example 23 — Find an arc length

A circle has radius 9 cm. Find the length of the minor arc intercepted by a central angle of $80^\circ$.

**Solution.** First convert the angle to radians:

$$
80^\circ=\frac{80\pi}{180}=\frac{4\pi}{9}\text{ radians}.
$$

Then use $s=r\theta$:

$$
s=9\cdot\frac{4\pi}{9}=4\pi\text{ cm}.
$$

## 19. Sector area

A **sector** is the region bounded by two radii and the arc between them. When its central angle $\theta$ is measured in **radians**, the sector area is

$$
A_{\text{sector}}=\frac{1}{2}r^2\theta.
$$

As with the arc-length formula, $\theta$ must be in radians. Convert a degree measure before substituting it.

A sector's boundary consists of two radii and an arc. Its area is measured in square units; the length of the curved boundary is measured in linear units. These quantities should not be confused.

### Example 24 — Find a sector area

A sector has radius 6 cm and central angle $150^\circ$. Find its area.

**Solution.** Convert the angle to radians:

$$
150^\circ=\frac{150\pi}{180}=\frac{5\pi}{6}\text{ radians}.
$$

Then use $A_{\text{sector}}=\frac12r^2\theta$:

$$
A_{\text{sector}}=\frac12\cdot6^2\cdot\frac{5\pi}{6}=15\pi\text{ cm}^2.
$$

## 20. Composite circular regions and multi-step problems

A circular region may be combined with rectangles, triangles, or other circles. For a ring-shaped region, called an **annulus**, subtract the area of the inner disk from the area of the outer disk:

$$
A_{\text{annulus}}=\pi R^2-\pi r^2=\pi(R^2-r^2),
$$

where $R$ is the outer radius and $r$ is the inner radius. The two radii are not interchangeable.

### Example 25 — Find the area of a circular ring

A circular path has outer radius 10 m and inner radius 6 m. Find the area of the path.

**Solution.** Subtract the inner disk from the outer disk:

$$
A=\pi(10^2)-\pi(6^2)=\pi(100-36)=64\pi\text{ m}^2.
$$

The path has area $64\pi$ square metres.

A good multi-step solution labels the radius or diameter first, identifies the relevant angle or intercepted arc, chooses a length or area formula, and only then substitutes values. Keep exact values until the final rounding step.

## 21. Common errors and careful reasoning

- **Confusing radius and diameter:** the diameter is twice the radius. If a formula uses $r$, do not substitute $d$ without dividing by 2.
- **Treating a chord as a diameter:** a chord is a diameter only when it passes through the center.
- **Using a slanted distance to measure a chord's distance from the center:** the distance from a point to a line is measured perpendicularly.
- **Forgetting which arc is intercepted:** for an inscribed angle, use the arc between the chord endpoints that does not contain the angle's vertex.
- **Using the central-angle rule for an inscribed angle:** a central angle equals its intercepted arc; an inscribed angle is half its intercepted arc.
- **Adding the arcs for an exterior secant angle:** subtract the near arc from the far arc, then divide by 2.
- **Using the wrong parts in a secant product:** use external segment times whole secant length.
- **Calling a line tangent because it appears to touch:** establish the one-point intersection or prove perpendicularity to the radius at the point on the circle.
- **Using diameter in the area formula as though it were radius:** halve the diameter before squaring.
- **Confusing arc measure and arc length:** degrees describe an angle; centimetres or metres describe a length.
- **Confusing sector area and arc length:** one is measured in square units and the other in linear units.
- **Substituting degrees into a radian formula:** convert the central angle to radians before using $s=r\theta$ or $A_{\text{sector}}=\frac12r^2\theta$.
- **Rounding too early:** retain exact expressions involving $\pi$ until the requested final approximation.

## 22. Exercises

Show the theorem or formula used. Include units in measurement problems, and give exact answers in terms of $\pi$ unless a decimal is requested.

### A. Circle parts and chords

1. A circle has radius 8 cm. Find its diameter.
2. A circle has diameter 25 m. Find its radius.
3. In circle $O$, segment $AB$ has both endpoints on the circle and does not pass through $O$. What is $AB$ called?
4. A circle has radius 13 cm. A chord is 5 cm from the center, measured perpendicularly. Find the chord length.
5. A circle has radius 10 cm. A chord is 6 cm from the center. Find the chord length.
6. The perpendicular from the center to chord $AB$ meets it at $M$. If $AB=14$ cm, find $AM$ and $MB$.
7. Two chords of the same circle are equal. What can be said about their perpendicular distances from the center? Explain.

### B. Arcs and angle relationships

8. A central angle measures $75^\circ$. Find its intercepted minor arc.
9. A minor arc measures $132^\circ$. Find the corresponding major arc.
10. An inscribed angle intercepts an arc of $150^\circ$. Find the angle.
11. An inscribed angle measures $24^\circ$. Find its intercepted arc.
12. Two inscribed angles intercept the same arc. One measures $37^\circ$. Find the other.
13. An inscribed angle intercepts a diameter. Find its measure and state the reason.
14. A cyclic quadrilateral has an interior angle of $117^\circ$. Find its opposite angle.

### C. Tangents and chord relationships

15. A line passes through point $T$ on a circle and is perpendicular to radius $OT$. What is the line relative to the circle?
16. Two tangent segments from point $P$ have lengths $x+5$ and $3x-1$. Find $x$ and the length of each tangent segment.
17. A tangent–chord angle intercepts an arc of $134^\circ$. Find the angle.
18. Two tangents from an external point have lengths 10 cm and $x+4$ cm. Find $x$.
19. Two chords intersect inside a circle. The arcs intercepted by an angle and its vertical angle measure $170^\circ$ and $54^\circ$. Find the angle.
20. Two chords intersect at $P$. One chord is divided into segments of 2 cm and 12 cm. The other is divided into segments of 3 cm and $x$ cm. Find $x$.

### D. Secants and power of a point

21. From an external point, one secant has external segment 3 cm and whole length 8 cm. A second secant has external segment 4 cm and whole length $x$ cm. Find $x$.
22. A tangent has length $x$ cm. A secant from the same external point has external segment 5 cm and whole length 13 cm. Find $x$ exactly.
23. A tangent has length 12 cm. A secant from the same external point has external segment 8 cm and whole length $x$ cm. Find $x$.
24. Two secants form an exterior angle. The far arc is $210^\circ$ and the near arc is $70^\circ$. Find the exterior angle.
25. Two secants are drawn from the same external point. One has external segment 2 cm and whole length 9 cm. The other has external segment 3 cm and whole length $3+x$ cm. Find $x$.
26. Explain why a secant product uses the external segment multiplied by the entire secant length, rather than the external segment multiplied only by the part inside the circle.
27. Two chords intersect inside a circle. The arcs intercepted by an angle and its vertical angle measure $128^\circ$ and $72^\circ$. Find the angle.

### E. Circumference, area, and sectors

For Exercises 32–34, convert the given central angle to radians before using the arc-length or sector-area formula.

28. Find the exact circumference of a circle with radius 7 cm.
29. Find the exact circumference of a circle with diameter 18 m.
30. Find the exact area of a circle with radius 4 cm.
31. Find the exact area of a circle with diameter 20 cm.
32. A circle has radius 12 cm. Find the length of the minor arc intercepted by a central angle of $60^\circ$.
33. A sector has radius 9 m and central angle $80^\circ$. Find its exact area.
34. A circle has radius 15 cm. Find the length of the arc intercepted by a central angle of $120^\circ$.

### F. Reasoning and proof

35. Explain why a perpendicular from the center of a circle to a chord bisects the chord. Identify the triangle-congruence fact that justifies the result.
36. A student says that a line is tangent to a circle because it appears to touch the circle in a drawing. Explain why the drawing alone is insufficient and give one valid way to prove tangency.

## 23. Selected answers

1. 16 cm.
2. 12.5 m.
3. A chord.
4. Half-chord $=\sqrt{13^2-5^2}=12$ cm; chord $=24$ cm.
5. Half-chord $=\sqrt{10^2-6^2}=8$ cm; chord $=16$ cm.
6. $AM=MB=7$ cm.
7. Their perpendicular distances from the center are equal.
8. $75^\circ$.
9. $228^\circ$.
10. $75^\circ$.
11. $48^\circ$.
12. $37^\circ$.
13. $90^\circ$, because an inscribed angle is half the $180^\circ$ arc of a semicircle.
14. $63^\circ$.
15. A tangent at $T$, by the converse of the tangent-radius theorem.
16. $x=3$; each tangent segment is 8 cm.
17. $67^\circ$.
18. $x=6$.
19. $112^\circ$.
20. $x=8$.
21. $x=6$ cm.
22. $x=\sqrt{65}$ cm.
23. $x=18$ cm.
24. $70^\circ$.
25. $x=3$ cm.
26. The theorem relates the product of the external segment and the whole secant; the whole length includes both the external and internal parts. Using only the internal part does not express the power-of-a-point relationship.
27. $100^\circ$.
28. $14\pi$ cm.
29. $18\pi$ m.
30. $16\pi\text{ cm}^2$.
31. $100\pi\text{ cm}^2$.
32. $4\pi$ cm.
33. $18\pi\text{ m}^2$.
34. $10\pi$ cm.
35. The two right triangles have equal hypotenuses (radii) and share a leg from the center to the chord; they are congruent by the hypotenuse–leg criterion, so the chord halves are equal.
36. A sketch is not proof. One may show that the line intersects the circle at exactly one point, or prove that it is perpendicular to the radius at a point on the circle.

## 24. Chapter summary

- A radius joins the center to the circle; a diameter is a chord through the center and has length $2r$.
- A perpendicular from the center to a chord bisects the chord. Equal chords in the same circle are equidistant from the center.
- Minor arcs, major arcs, and semicircles have measures below, above, and equal to $180^\circ$, respectively.
- A central angle equals the measure of its intercepted arc.
- An inscribed angle is half the measure of its intercepted arc; angles intercepting the same arc are equal.
- Opposite angles of a cyclic quadrilateral are supplementary.
- A tangent is perpendicular to the radius at the point of tangency; tangent segments from one external point are equal.
- Angles formed by intersecting chords inside a circle use half the sum of the opposite intercepted arcs. Exterior secant angles use half the difference of the far and near arcs.
- Intersecting-chord, secant–secant, and tangent–secant length relationships are expressed through power of a point.
- Circumference is $2\pi r$ and area is $\pi r^2$.
- When $\theta$ is in radians, arc length is $s=r\theta$ and sector area is $A_{\text{sector}}=\frac12r^2\theta$.
- Exact expressions involving $\pi$ should be kept until a decimal approximation is requested; linear and square units must be distinguished.

## Further study

Chapter 09 develops coordinate geometry, including distance and midpoint formulas, slopes, and equations of lines. These algebraic tools provide another way to describe and prove geometric relationships.
