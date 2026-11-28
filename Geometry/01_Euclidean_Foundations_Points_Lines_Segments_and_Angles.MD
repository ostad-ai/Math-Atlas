# Geometry 01 — Euclidean Foundations: Points, Lines, Segments, and Angles

## 1. Introduction

Geometry studies points, lines, angles, figures, distance, and the relationships that remain true under clearly stated assumptions. In this opening chapter, we work in **Euclidean geometry**: the familiar geometry of a flat plane. We begin with a small collection of basic objects and precise rules, then use them to reason about segments, angles, perpendicular lines, and parallel lines.

A diagram is a guide to the situation, not a proof by itself. A drawing may look as though two lengths are equal or two lines are parallel even when the problem has not established those facts. Every conclusion in this chapter must follow from a definition, a stated postulate, a theorem, or information explicitly given in the problem.

### Learning objectives

By the end of the chapter, you should be able to:

- distinguish points, lines, planes, segments, and rays, and use their notation correctly;
- interpret distance on a line and apply the segment addition postulate;
- identify a midpoint and a segment bisector;
- name, classify, and measure angles;
- use angle addition, angle bisectors, vertical angles, and linear pairs;
- distinguish complementary and supplementary angles;
- recognize perpendicular and parallel lines;
- classify angle pairs formed by a transversal and use the parallel-line theorems and their converses;
- write a short deductive proof with a justified reason for each step.

<img src="figures/figure_01_1_basic_geometric_objects.svg" />

*Figure 1.1. Points, a line, and a plane are different geometric objects; the drawing is a schematic representation.*

## 2. The basic objects of Euclidean geometry

The most elementary geometric objects are **point**, **line**, and **plane**. They are treated as undefined terms: we describe how they behave rather than define each one using simpler geometric objects.

- A **point** indicates an exact location. It has no length, width, or thickness. Points are named with capital letters, such as $A$, $B$, and $P$.
- A **line** is straight and extends without end in both directions. It has one dimension. A line through distinct points $A$ and $B$ is written as $\overleftrightarrow{AB}$; a lowercase letter such as $\ell$ may also name it.
- A **plane** is a flat two-dimensional surface extending without end. A plane may be named by a capital letter such as $P$, or by three noncollinear points that lie in it.

Points on the same line are **collinear**. Points in the same plane are **coplanar**. Three noncollinear points determine exactly one plane in Euclidean three-dimensional space.

### 2.1 Segments and rays

A **line segment** has two endpoints and contains every point between them. The segment with endpoints $A$ and $B$ is written $\overline{AB}$. Its length is a nonnegative number, written $AB$ or $d(A,B)$ when the meaning is clear.

A **ray** has one endpoint and extends indefinitely in one direction. The ray that starts at $A$ and passes through $B$ is written $\overrightarrow{AB}$. The order of the letters matters: $\overrightarrow{AB}$ and $\overrightarrow{BA}$ point in opposite directions along the same line when $A\ne B$.

A line, a segment, and a ray are not interchangeable. A line has no endpoints, a segment has two endpoints, and a ray has one endpoint.

### 2.2 Basic incidence postulates

The following statements summarize the incidence facts used in elementary Euclidean geometry:

1. Through any two distinct points, there is exactly one line.
2. Every line contains at least two distinct points.
3. Through any three noncollinear points, there is exactly one plane.
4. If two points of a line lie in a plane, the entire line lies in that plane.
5. If two distinct lines intersect, they have exactly one point in common.

These statements are part of the geometric framework. They are not conclusions obtained by measuring a picture.

## 3. Distance on a line

A coordinate system on a line assigns a real number to each point so that distance is the absolute difference of the coordinates. If points $A$ and $B$ have coordinates $a$ and $b$, then

$$
AB=d(A,B)=\lvert b-a\rvert.
$$

Distance is never negative, and reversing the order of the points does not change it: $AB=BA$.

### Example 1 — Find the distance between two points

On a number line, point $A$ has coordinate $-4$ and point $B$ has coordinate $3$. Find the distance $AB$.

**Solution.** Use the absolute difference:

$$
AB=\lvert 3-(-4)\rvert=\lvert 7\rvert=7.
$$

The distance is 7 units. The negative coordinate of $A$ does not make the distance negative.

## 4. The segment addition postulate

If point $B$ lies between $A$ and $C$ on the same line, then the whole segment is the sum of its adjacent parts:

$$
AB+BC=AC.
$$

The condition that $B$ lies between $A$ and $C$ is essential. The equation is not valid merely because the three points are collinear; their order must be known.

### Example 2 — Use segment addition to solve for a variable

Points $A$, $B$, and $C$ are collinear, with $B$ between $A$ and $C$. Suppose $AB=2x+1$, $BC=x+5$, and $AC=21$. Find $x$, $AB$, and $BC$.

**Solution.** Segment addition gives

$$
(2x+1)+(x+5)=21.
$$

Combine like terms and solve:

$$
3x+6=21,\qquad 3x=15,\qquad x=5.
$$

Therefore, $AB=2(5)+1=11$ and $BC=5+5=10$. The check $11+10=21$ confirms the result.

## 5. Midpoints and segment bisectors

A **midpoint** of a segment is a point on the segment that divides it into two segments of equal length. If $M$ is the midpoint of $\overline{AB}$, then

$$
AM=MB=\frac{AB}{2}.
$$

A **segment bisector** is a line, ray, or segment that intersects the segment at its midpoint. A bisector need not be perpendicular to the segment. A **perpendicular bisector** is a line that passes through the midpoint and is perpendicular to the segment.

<img src="figures/figure_01_2_segment_addition_midpoint.svg" />

*Figure 1.2. Segment addition and the midpoint property: the two parts of a segment sum to the whole, and a midpoint creates equal parts.*

### Example 3 — Find a midpoint on a number line

The endpoints of a segment have coordinates $-6$ and $10$. Find the coordinate of the midpoint and the length of each half.

**Solution.** The midpoint coordinate is the average of the endpoint coordinates:

$$
m=\frac{-6+10}{2}=2.
$$

The distance from either endpoint to the midpoint is 8 units:

$$
\lvert 2-(-6)\rvert=8,\qquad \lvert 10-2\rvert=8.
$$

Thus the midpoint is at coordinate 2, and each half has length 8.

### Example 4 — Use the midpoint definition

$M$ is the midpoint of $\overline{PQ}$. If $PM=3x-2$ and $MQ=x+8$, find $x$ and the whole length $PQ$.

**Solution.** The two parts have equal lengths:

$$
3x-2=x+8.
$$

Hence $2x=10$, so $x=5$. Then $PM=13$ and $MQ=13$, giving $PQ=26$ units.

## 6. Angles and their measures

An **angle** is formed by two rays with a common endpoint. The common endpoint is the **vertex**; the rays are the **sides**. In $\angle ABC$, the middle letter $B$ identifies the vertex. When there is no ambiguity, an angle may be named with its vertex alone.

The measure of an angle is written $m\angle ABC$. In this chapter, angle measures are expressed in degrees. For two distinct rays, the smaller convex angle has a measure greater than $0^\circ$ and less than $180^\circ$. A straight angle measures $180^\circ$; a reflex angle measures more than $180^\circ$ and less than $360^\circ$.

For the standard convex angles used most often in this chapter:

- **acute:** greater than $0^\circ$ and less than $90^\circ$;
- **right:** exactly $90^\circ$;
- **obtuse:** greater than $90^\circ$ and less than $180^\circ$;
- **straight:** exactly $180^\circ$.

A zero angle has measure $0^\circ$. A full turn is $360^\circ$. These limiting cases are useful, but they are not acute, right, obtuse, or straight angles.

<img src="figures/figure_01_3_angle_classification.svg" />

*Figure 1.3. The common angle classes, shown with schematic degree measures.*

### Example 5 — Classify an angle

Classify an angle whose measure is $128^\circ$.

**Solution.** Since $90^\circ<128^\circ<180^\circ$, the angle is obtuse.

## 7. Angle addition and angle bisectors

If a point lies in the interior of an angle, the two smaller angles add to the whole angle. This is the **angle addition postulate**. If ray $BD$ lies in the interior of $\angle ABC$, then

$$
m\angle ABD+m\angle DBC=m\angle ABC.
$$

An **angle bisector** is a ray from the vertex that divides an angle into two congruent angles. If $\overrightarrow{BD}$ bisects $\angle ABC$, then

$$
m\angle ABD=m\angle DBC=\frac12m\angle ABC.
$$

<img src="figures/figure_01_4_angle_addition_bisector.svg" />

*Figure 1.4. An interior ray divides an angle into two adjacent angles; an angle bisector makes their measures equal.*

### Example 6 — Find a whole angle

Ray $BD$ lies inside $\angle ABC$. If $m\angle ABD=35^\circ$ and $m\angle DBC=42^\circ$, find $m\angle ABC$.

**Solution.** Apply angle addition:

$$
m\angle ABC=35^\circ+42^\circ=77^\circ.
$$

### Example 7 — Find the two angles made by an angle bisector

Ray $BD$ bisects $\angle ABC$. If $m\angle ABC=86^\circ$, find the measure of each smaller angle.

**Solution.** An angle bisector creates two equal angles, so each is half of the original:

$$
\frac{86^\circ}{2}=43^\circ.
$$

Thus $m\angle ABD=m\angle DBC=43^\circ$.

## 8. Special pairs of angles

Two angles can be related by their positions or by the sum of their measures. These are different kinds of information.

- **Adjacent angles** share a vertex and one side, and their interiors do not overlap.
- A **linear pair** consists of adjacent angles whose noncommon sides are opposite rays. A linear pair is always supplementary.
- **Complementary angles** have measures that add to $90^\circ$. They do not have to be adjacent.
- **Supplementary angles** have measures that add to $180^\circ$. They do not have to be adjacent.

<img src="figures/figure_01_5_angle_pairs.svg" />

*Figure 1.5. Complementary angles sum to a right angle; a linear pair forms a straight angle and is supplementary.*

### Example 8 — Find a complementary angle

An angle measures $37^\circ$. Find the measure of its complement.

**Solution.** Complementary angles sum to $90^\circ$:

$$
90^\circ-37^\circ=53^\circ.
$$

The complement is $53^\circ$.

### Example 9 — Solve a linear-pair equation

Two angles form a linear pair. Their measures are $(4x+10)^\circ$ and $(2x+20)^\circ$. Find $x$ and both angle measures.

**Solution.** A linear pair is supplementary:

$$
(4x+10)+(2x+20)=180.
$$

Then $6x+30=180$, so $x=25$. The angle measures are $110^\circ$ and $70^\circ$. Their sum is $180^\circ$, as required.

## 9. Vertical angles

When two lines intersect, they form two pairs of **vertical angles**. Vertical angles are opposite one another, not adjacent. Each pair of vertical angles has equal measure.

<img src="figures/figure_01_6_vertical_angles.svg" />

*Figure 1.6. Opposite angles formed by intersecting lines are vertical angles.*

### Theorem — Vertical angles are congruent

**Given:** Two lines intersect and form vertical angles $\angle 1$ and $\angle 3$.

**Prove:** $m\angle 1=m\angle 3$.

**Proof.** Angle $1$ and one of its adjacent angles form a linear pair. Therefore their measures add to $180^\circ$. Angle $3$ and that same adjacent angle also form a linear pair, so their measures also add to $180^\circ$. Since both angle measures equal $180^\circ$ minus the measure of the shared adjacent angle, they are equal. Hence vertical angles are congruent.

### Example 10 — Use vertical angles

Two vertical angles have measures $(3x+20)^\circ$ and $(5x-12)^\circ$. Find $x$ and the angle measure.

**Solution.** Vertical angles are equal:

$$
3x+20=5x-12.
$$

Thus $32=2x$, so $x=16$. Substitution gives $3(16)+20=68^\circ$. Each of the two vertical angles measures $68^\circ$.

## 10. Perpendicular lines

Two lines are **perpendicular** if they intersect to form a right angle. The notation $\ell\perp m$ states that lines $\ell$ and $m$ are perpendicular. Their four angles are all right angles.

<img src="figures/figure_01_7_perpendicular_lines.svg" />

*Figure 1.7. Perpendicular lines intersect at a right angle; all four angles at the intersection measure 90 degrees.*

### Theorem — If two intersecting lines form one right angle, all four angles are right angles

One angle is $90^\circ$. Its adjacent angle forms a linear pair with it, so that adjacent angle is $180^\circ-90^\circ=90^\circ$. The vertical angle is equal to the original right angle, and the remaining vertical angle is equal to its opposite angle. All four are therefore right angles.

## 11. Parallel lines and transversals

Two distinct lines in the same plane are **parallel** if they do not intersect. The notation $\ell\parallel m$ means that lines $\ell$ and $m$ are parallel. In Euclidean geometry, through a point not on a given line, exactly one line can be drawn parallel to the given line.

A **transversal** is a line that intersects two or more other lines at distinct points. When a transversal crosses two lines, it creates eight angles. Their positions determine the angle-pair names:

- **Corresponding angles:** occupy matching positions at the two intersections.
- **Alternate interior angles:** lie between the two lines and on opposite sides of the transversal.
- **Alternate exterior angles:** lie outside the two lines and on opposite sides of the transversal.
- **Same-side interior angles:** lie between the two lines and on the same side of the transversal; they are also called consecutive interior angles.

<img src="figures/figure_01_8_parallel_lines_transversal.svg" />

*Figure 1.8. A transversal creates corresponding, alternate interior, alternate exterior, and same-side interior angle pairs.*

### Theorem — Angle relationships for parallel lines

If a transversal intersects two parallel lines, then:

1. corresponding angles are congruent;
2. alternate interior angles are congruent;
3. alternate exterior angles are congruent;
4. same-side interior angles are supplementary.

The first three pairs have equal measures. The fourth pair has measures whose sum is $180^\circ$.

### Converse tests for parallel lines

The converse statements allow angle measures to establish parallelism. If a transversal intersects two coplanar lines and any one of the following conditions holds, then the two lines are parallel:

- a pair of corresponding angles is congruent;
- a pair of alternate interior angles is congruent;
- a pair of alternate exterior angles is congruent;
- a pair of same-side interior angles is supplementary.

The converse is important: without a stated angle relationship or another valid condition, a sketch alone does not prove that two lines are parallel.

### Example 11 — Find an angle using parallel lines

Two parallel lines are cut by a transversal. A pair of same-side interior angles has measures $(3x+15)^\circ$ and $(5x+5)^\circ$. Find $x$ and both angle measures.

**Solution.** Same-side interior angles are supplementary:

$$
(3x+15)+(5x+5)=180.
$$

So $8x+20=180$, giving $x=20$. The angles are $75^\circ$ and $105^\circ$, and their sum is $180^\circ$.

### Example 12 — Prove two lines are parallel

A transversal intersects two coplanar lines. A pair of alternate interior angles measures $64^\circ$ and $64^\circ$. What can be concluded?

**Solution.** The alternate interior angles are congruent. By the converse of the alternate interior angles theorem, the two lines are parallel.

## 12. A short proof using angle relationships

Geometry proofs are chains of statements. Each line should follow from the given information, a definition, a postulate, or a previously established theorem.

### Example 13 — Determine an unknown angle at an intersection

Two lines intersect. One of the four angles measures $124^\circ$. Find the other three angles.

**Solution.** The vertical angle opposite the given angle is also $124^\circ$. Each adjacent angle forms a linear pair with the given angle, so each is $180^\circ-124^\circ=56^\circ$. The four angles are therefore $124^\circ$, $56^\circ$, $124^\circ$, and $56^\circ$. Their total is $360^\circ$, which is a useful consistency check.

## 13. Common errors and how to avoid them

1. **Treating a picture as proof.** A drawing may look parallel, perpendicular, or equal in length. Use a marking, a stated fact, or a theorem to justify the relationship.
2. **Confusing a segment with its length.** $\overline{AB}$ is the geometric segment; $AB$ is its numerical length.
3. **Ignoring point order in segment addition.** Use $AB+BC=AC$ only when $B$ lies between $A$ and $C$.
4. **Naming an angle with the vertex in the wrong position.** In $\angle ABC$, the vertex is $B$, the middle letter.
5. **Assuming complementary or supplementary angles must be adjacent.** Their definitions concern the sum of their measures, not their positions.
6. **Calling adjacent angles vertical.** Vertical angles are opposite angles formed by intersecting lines.
7. **Using a parallel-line theorem without parallel lines.** First establish that the two lines are parallel, or use a valid converse to prove it.
8. **Confusing same-side interior and alternate interior angles.** Same-side interior angles are supplementary; alternate interior angles are congruent when the lines are parallel.

## 14. Exercises

Give exact angle measures. Include units where appropriate. For each proof question, state the reason for every nontrivial step.

### A. Geometric objects and segments

1. Explain the difference between a line, a ray, and a segment.
2. Points $A$ and $B$ have coordinates $-7$ and $5$ on a number line. Find $AB$.
3. $B$ lies between $A$ and $C$. If $AB=3x+2$, $BC=2x-1$, and $AC=26$, find $x$, $AB$, and $BC$.
4. The endpoints of a segment have coordinates $-9$ and $13$. Find the midpoint coordinate and the length of each half.
5. $M$ is the midpoint of $\overline{RS}$. If $RM=4x+1$ and $MS=7x-8$, find $x$ and $RS$.

### B. Angles and angle relationships

6. Classify angles measuring $28^\circ$, $90^\circ$, $146^\circ$, and $180^\circ$.
7. Ray $BD$ lies inside $\angle ABC$. If the smaller angles measure $48^\circ$ and $39^\circ$, find the whole angle.
8. Ray $PQ$ bisects an angle of $118^\circ$. Find the measure of each half.
9. Find the complement of an angle measuring $62^\circ$.
10. Find the supplement of an angle measuring $137^\circ$.
11. Two angles form a linear pair and measure $(7x-8)^\circ$ and $(3x+28)^\circ$. Find $x$ and both measures.
12. Two vertical angles measure $(4x+9)^\circ$ and $(6x-17)^\circ$. Find $x$ and their common measure.
13. Two adjacent angles form a right angle. Their measures are $(2x+5)^\circ$ and $(3x+10)^\circ$. Find $x$ and both measures.

### C. Perpendicular and parallel lines

14. Two lines intersect and one angle measures $90^\circ$. Explain why the lines are perpendicular.
15. Two parallel lines are cut by a transversal. A corresponding angle measures $73^\circ$. Find the measure of its corresponding angle at the other intersection and explain why.
16. In a parallel-lines diagram, an alternate interior angle measures $112^\circ$. Find its alternate interior partner.
17. Two same-side interior angles formed by a transversal have measures $(2x+18)^\circ$ and $(4x+6)^\circ$. If the lines are parallel, find $x$ and both angle measures.
18. A transversal cuts two coplanar lines. A pair of corresponding angles both measure $58^\circ$. What can be concluded, and which theorem justifies the conclusion?

### D. Reasoning and proof

19. Two lines intersect. One angle is $41^\circ$. Find all four angle measures and justify each result.
20. Explain why a pair of equal-looking angles in an unmarked sketch is not enough to prove that two lines are parallel.
21. A pair of alternate interior angles formed by a transversal are congruent. State the conclusion and the required assumption about the lines.
22. Write a short proof that vertical angles are congruent, using linear pairs and subtraction.

## 15. Selected answers

1. A line extends indefinitely in both directions; a ray has one endpoint and extends in one direction; a segment has two endpoints.
2. $12$ units.
3. $x=5$, $AB=17$, and $BC=9$.
4. Midpoint coordinate $2$; each half has length $11$.
5. $x=3$, each half is $13$, and $RS=26$.
6. Acute; right; obtuse; straight.
7. $87^\circ$.
8. $59^\circ$ each.
9. $28^\circ$.
10. $43^\circ$.
11. $x=16$; the angles are $104^\circ$ and $76^\circ$.
12. $x=13$; each vertical angle is $61^\circ$.
13. $x=15$; the angles are $35^\circ$ and $55^\circ$.
14. The intersection forms a right angle, which is the definition of perpendicular lines.
15. $73^\circ$, by the corresponding angles theorem for parallel lines.
16. $112^\circ$, by the alternate interior angles theorem.
17. $x=26$; the angles are $70^\circ$ and $110^\circ$.
18. The lines are parallel, by the converse of the corresponding angles theorem; the lines must be coplanar.
19. The vertical angle is $41^\circ$; each adjacent angle is $139^\circ$ because it forms a linear pair with the given angle.
20. A sketch is not a logical premise. Parallelism must be given or established by a theorem or a valid converse.
21. The two lines are parallel by the converse of the alternate interior angles theorem, provided they are coplanar.
22. Let $\theta$ and $\phi$ be vertical angles and let $\alpha$ be an angle adjacent to both. Then $\theta+\alpha=180^\circ$ and $\phi+\alpha=180^\circ$. Subtracting the common quantity $\alpha$ gives $\theta=\phi$.

## 16. Chapter summary

- Points, lines, and planes are the basic objects of Euclidean geometry; segments and rays are parts of lines with different endpoint behavior.
- Distance on a line is the absolute difference of point coordinates.
- If $B$ lies between $A$ and $C$, then $AB+BC=AC$. A midpoint divides a segment into two equal lengths.
- An angle is formed by two rays with a common endpoint. The middle letter in a three-letter angle name is its vertex.
- Angle addition combines adjacent parts. An angle bisector divides an angle into two congruent angles.
- Complementary angles sum to $90^\circ$; supplementary angles sum to $180^\circ$. A linear pair is adjacent and supplementary.
- Vertical angles are congruent. Perpendicular lines intersect to form four right angles.
- For parallel lines cut by a transversal, corresponding and alternate angle pairs are congruent, while same-side interior angles are supplementary. The converse relationships can be used to prove lines parallel.
- A geometric proof must rely on definitions, postulates, given facts, and established theorems—not visual appearance alone.

## References and connections

- Math-Atlas Foundations — mathematical notation, logical reasoning, and proof techniques (consult the repository's Foundations volume for the exact prerequisite chapter references).
- Math-Atlas Algebra, Chapter 20 — Algebraic Modeling and Optimization; especially the quadratic models built from rectangle and enclosure geometry.
- OpenStax, *Prealgebra 2e*, geometry chapters — points, lines, angles, and basic geometric measurement.
- OpenStax, *College Algebra 2e* — coordinate and algebraic methods used to represent geometric relationships.

**Next chapter:** Geometry 02 — Triangles, Angle Sum, and Congruence.
