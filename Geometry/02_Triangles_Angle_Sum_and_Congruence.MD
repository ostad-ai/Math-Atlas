# Geometry 02 — Triangles: Angle Sum and Congruence

## 1. Introduction

A triangle is the simplest polygon: three segments join three noncollinear points to form a closed figure. Triangles are central to geometry because their angle relationships are tightly constrained, and a small amount of information can determine an entire triangle up to its position and orientation.

This chapter develops two major ideas. First, the interior angles of every Euclidean triangle have a fixed sum, and an exterior angle is related to the two remote interior angles. Second, certain combinations of equal sides and angles guarantee that two triangles are congruent. These facts support algebraic calculations and deductive proofs.

The discussion assumes ordinary **Euclidean plane geometry**. A diagram illustrates the stated relationships, but measurements in a sketch do not establish equality or congruence. A conclusion must follow from given information, a definition, a postulate, or a theorem.

### Learning objectives

By the end of this chapter, you should be able to:

- identify the vertices, sides, and interior angles of a triangle;
- classify triangles by their sides and by their angles;
- apply the triangle angle-sum theorem and solve related algebraic equations;
- identify an exterior angle and apply the exterior-angle theorem;
- state corresponding vertices, sides, and angles from an ordered congruence statement;
- determine whether SSS, SAS, ASA, AAS, or HL applies;
- explain why SSA and AAA do not establish congruence in general;
- use corresponding parts of congruent triangles to prove further equalities;
- organize a short triangle-congruence proof with justified steps.

## 2. Triangle notation and parts

A **triangle** is a polygon formed by three noncollinear points and the three segments joining them. The triangle with vertices $A$, $B$, and $C$ is written $\triangle ABC$.

Its sides are $\overline{AB}$, $\overline{BC}$, and $\overline{CA}$. Its interior angles are $\angle A$, $\angle B$, and $\angle C$, or more explicitly $\angle BAC$, $\angle ABC$, and $\angle BCA$. The three side lengths are often denoted $a$, $b$, and $c$, with the conventional correspondence

$$
a=BC,\qquad b=CA,\qquad c=AB.
$$

Thus side $a$ is opposite vertex $A$, side $b$ is opposite vertex $B$, and side $c$ is opposite vertex $C$. The lowercase letters describe lengths; the uppercase letters name vertices.

The **interior angles** are the three angles inside the triangle. At each vertex, extending one side beyond that vertex forms an **exterior angle** with the other side. An exterior angle is adjacent to the interior angle at that vertex; the other two interior angles are called its **remote interior angles**.

## 3. Classifying triangles

Triangles may be classified by side lengths, by angle measures, or by both. These classifications answer different questions, so a triangle can belong to one category in each system.

### 3.1 Classification by sides

- A **scalene triangle** has three sides of different lengths.
- An **isosceles triangle** has at least two sides of equal length. Under this inclusive convention, an equilateral triangle is also isosceles.
- An **equilateral triangle** has three equal sides.

Some textbooks use “isosceles” to mean exactly two equal sides. Math-Atlas uses the inclusive convention above and identifies an equilateral triangle separately when all three sides are equal.

### 3.2 Classification by angles

- An **acute triangle** has three acute interior angles.
- A **right triangle** has one right interior angle.
- An **obtuse triangle** has one obtuse interior angle.

A triangle cannot have two right angles or two obtuse angles, because its interior angles will be shown to sum to $180^\circ$. A triangle can have at most one right or obtuse angle.

<img src="figures/figure_02_1_triangle_classification.svg" />

*Figure 2.1. Side-based and angle-based classifications are independent descriptions of a triangle.*

### Example 1 — Classify a triangle from its angles

A triangle has interior angles $48^\circ$, $48^\circ$, and $84^\circ$. Classify it by angles and state what the repeated angle measures tell you about its shape.

**Solution.** Each angle is less than $90^\circ$, so the triangle is acute. Two angles have equal measures. This is consistent with an isosceles triangle, but the angle-sum theorem alone does not yet prove a side-equality theorem; that relationship will be developed in Chapter 03.

### Example 2 — Classify a triangle from side lengths

A triangle has side lengths 7, 9, and 12 units. Classify it by sides.

**Solution.** All three side lengths are different. Therefore the triangle is scalene. The side lengths alone do not tell us whether it is acute, right, or obtuse without an additional theorem or angle information.

## 4. The triangle angle-sum theorem

The **triangle angle-sum theorem** states that the interior angle measures of every Euclidean triangle add to $180^\circ$:

$$
m\angle A+m\angle B+m\angle C=180^\circ.
$$

### Why the theorem is true

Through vertex $C$, draw a line parallel to side $\overline{AB}$. The sides $\overline{CA}$ and $\overline{CB}$ act as transversals. By the parallel-line angle relationships from Chapter 01, the angle formed by the new line and $\overline{CA}$ equals $\angle A$, and the angle formed by $\overline{CB}$ and the new line equals $\angle B$. These two angles and the original angle $\angle C$ form a straight angle. Their measures therefore add to $180^\circ$.

<img src="figures/figure_02_2_triangle_angle_sum_parallel_proof.svg" />

*Figure 2.2. A parallel line through one vertex transfers the two base-angle measures to a straight angle.*

### Example 3 — Find the third angle

Two interior angles of a triangle measure $49^\circ$ and $67^\circ$. Find the third angle.

**Solution.** Let the unknown angle be $x$ degrees. By the angle-sum theorem,

$$
49+67+x=180.
$$

Thus $x=180-116=64$. The third angle is $64^\circ$.

### Example 4 — Solve an angle-sum equation

The three angles of a triangle are $(x+20)^\circ$, $(2x+10)^\circ$, and $3x^\circ$. Find $x$ and all three angle measures.

**Solution.** Their sum is $180^\circ$:

$$
(x+20)+(2x+10)+3x=180.
$$

Combining like terms gives $6x+30=180$, so $x=25$. The angles are $45^\circ$, $60^\circ$, and $75^\circ$. Their sum is $180^\circ$, as required.

### Example 5 — Interpret an angle expression

The angles of a triangle are in the ratio $2:3:4$. Find their measures.

**Solution.** Let the angles be $2k$, $3k$, and $4k$ degrees. Then

$$
2k+3k+4k=180,
$$

so $9k=180$ and $k=20$. The angles are $40^\circ$, $60^\circ$, and $80^\circ$.

## 5. Exterior angles of a triangle

An **exterior angle** is formed when one side of a triangle is extended beyond a vertex. The interior angle at that vertex and the adjacent exterior angle form a linear pair, so their measures add to $180^\circ$.

The **exterior-angle theorem** gives a second relationship: the measure of an exterior angle equals the sum of the measures of the two remote interior angles.

For triangle $ABC$, if side $\overline{AB}$ is extended through $B$ to a point $E$, then

$$
m\angle CBE=m\angle A+m\angle C.
$$

The adjacent interior angle at $B$ is not one of the remote angles. It is supplementary to the exterior angle.

<img src="figures/figure_02_3_exterior_angle_theorem.svg" />

*Figure 2.3. The exterior angle at B equals the sum of the two remote interior angles at A and C.*

### Example 6 — Find an exterior angle

The two remote interior angles measure $48^\circ$ and $73^\circ$. Find the exterior angle.

**Solution.** By the exterior-angle theorem,

$$
48^\circ+73^\circ=121^\circ.
$$

The exterior angle measures $121^\circ$. The adjacent interior angle is $180^\circ-121^\circ=59^\circ$.

### Example 7 — Solve an exterior-angle equation

An exterior angle measures $(3x+5)^\circ$. Its two remote interior angles measure $(x+20)^\circ$ and $(x+35)^\circ$. Find $x$ and all three interior angles.

**Solution.** Apply the exterior-angle theorem:

$$
3x+5=(x+20)+(x+35).
$$

Therefore $3x+5=2x+55$, so $x=50$. The exterior angle is $155^\circ$, and the remote interior angles are $70^\circ$ and $85^\circ$. The adjacent interior angle is $180^\circ-155^\circ=25^\circ$. The three interior angles sum to $70+85+25=180$ degrees.

## 6. Congruent triangles

Two triangles are **congruent** if they have the same size and shape. More precisely, there is a rigid motion (a translation, rotation, or reflection, or a composition of these motions) that maps one triangle exactly onto the other. Corresponding side lengths and corresponding angle measures are equal.

The notation

$$
\triangle ABC\cong\triangle DEF
$$

states the correspondence in order: $A$ matches $D$, $B$ matches $E$, and $C$ matches $F$. It follows that

$$
AB=DE,\quad BC=EF,\quad CA=FD,
$$

and

$$
m\angle A=m\angle D,\quad m\angle B=m\angle E,\quad m\angle C=m\angle F.
$$

The order of the letters matters. Writing the vertices in the wrong order states a different correspondence.

<img src="figures/figure_02_4_triangle_correspondence.svg" />

*Figure 2.4. Matching tick marks and the order of the congruence statement identify corresponding parts.*

### Example 8 — Read a congruence statement

Suppose $\triangle PQR\cong\triangle XYZ$. List the corresponding vertices, sides, and angles.

**Solution.** The order gives $P\leftrightarrow X$, $Q\leftrightarrow Y$, and $R\leftrightarrow Z$. Therefore $PQ=XY$, $QR=YZ$, and $RP=ZX$. The corresponding angles are $\angle P\cong\angle X$, $\angle Q\cong\angle Y$, and $\angle R\cong\angle Z$.

## 7. The SSS congruence criterion

The **Side–Side–Side (SSS) congruence criterion** states:

> If the three sides of one triangle are respectively equal in length to the three corresponding sides of another triangle, then the triangles are congruent.

The three sides must be paired according to a consistent vertex correspondence. SSS does not require an angle to be given separately; the three side lengths determine the triangle up to rigid motion and reflection.

<img src="figures/figure_02_5_sss_congruence.svg" />

*Figure 2.5. Three pairs of equal corresponding sides establish triangle congruence by SSS.*

### Example 9 — Apply SSS

In triangles $ABC$ and $DEF$, suppose $AB=DE=7$, $BC=EF=9$, and $CA=FD=12$. What can be concluded?

**Solution.** All three pairs of corresponding sides are equal. The correspondence is $A\leftrightarrow D$, $B\leftrightarrow E$, and $C\leftrightarrow F$. Therefore $\triangle ABC\cong\triangle DEF$ by SSS.

## 8. The SAS congruence criterion

The **Side–Angle–Side (SAS) congruence criterion** states:

> If two sides and the angle included between them in one triangle are respectively equal to two sides and the included angle in another triangle, then the triangles are congruent.

The **included angle** is the angle between the two known sides. It is not enough to know an arbitrary angle elsewhere in the triangle. The side–angle–side order is essential.

<img src="figures/figure_02_6_sas_included_angle.svg" />

*Figure 2.6. SAS uses the angle included between the two corresponding known sides.*

### Example 10 — Check the included angle

In triangles $ABC$ and $DEF$, $AB=DE=8$, $AC=DF=6$, and $m\angle A=m\angle D=52^\circ$. Determine whether the triangles are congruent.

**Solution.** The two equal sides meet at $A$ in the first triangle and at $D$ in the second. The given equal angles are the included angles. Therefore $\triangle ABC\cong\triangle DEF$ by SAS.

## 9. The ASA and AAS congruence criteria

Two angle measures and one corresponding side can also determine a triangle.

- **Angle–Side–Angle (ASA):** the known side lies between the two known angles.
- **Angle–Angle–Side (AAS):** the known side does not lie between the two known angles.

Both criteria guarantee congruence when the two angle pairs and the corresponding side are equal. The triangle angle-sum theorem determines the third angle once two angles are known.

<img src="figures/figure_02_7_asa_aas_congruence.svg" />

*Figure 2.7. ASA uses the included side; AAS uses a non-included corresponding side.*

### Example 11 — Distinguish ASA from AAS

In triangles $ABC$ and $DEF$, suppose $\angle A\cong\angle D$, $\angle B\cong\angle E$, and $AC=DF$. Which criterion applies?

**Solution.** The known side $AC$ is not the side between angles $A$ and $B$; the included side would be $AB$. The corresponding side $DF$ is likewise not between angles $D$ and $E$. Therefore the criterion is AAS, and $\triangle ABC\cong\triangle DEF$.

### Example 12 — Use two angles and the included side

Suppose $m\angle A=m\angle D=42^\circ$, $AB=DE=10$, and $m\angle B=m\angle E=71^\circ$. Determine the criterion and the remaining angle in each triangle.

**Solution.** The known side $AB$ lies between the two known angles at $A$ and $B$, and $DE$ lies between the corresponding angles at $D$ and $E$. Thus ASA applies. The third angle is $180^\circ-42^\circ-71^\circ=67^\circ$ in each triangle, and $\triangle ABC\cong\triangle DEF$.

## 10. The HL criterion for right triangles

The **Hypotenuse–Leg (HL) congruence criterion** applies only to right triangles:

> If the hypotenuse and one corresponding leg of a right triangle are equal in length to the hypotenuse and one corresponding leg of another right triangle, then the two right triangles are congruent.

A **hypotenuse** is the side opposite the right angle. HL cannot be applied to arbitrary triangles. Both triangles must first be known to be right triangles, and the equal side pair must consist of the two hypotenuses and one pair of corresponding legs.

<img src="figures/figure_02_8_hypotenuse_leg_congruence.svg" />

*Figure 2.8. HL compares the hypotenuse and one leg after both right angles are established.*

### Example 13 — Apply HL

Two right triangles each have a hypotenuse of 13 units. One leg in the first triangle is 5 units, and the corresponding leg in the second triangle is also 5 units. Are the triangles congruent?

**Solution.** Both triangles are right triangles by the given information. Their hypotenuses are equal, and one corresponding leg pair is equal. Therefore the triangles are congruent by HL. No calculation of the remaining leg is needed.

## 11. Why SSA and AAA are not congruence criteria

Two commonly confused combinations do not guarantee congruence in general.

### 11.1 SSA is ambiguous

**Side–Side–Angle (SSA)** gives two side lengths and an angle that is not included between those sides. Depending on the measurements, the information may determine no triangle, exactly one triangle, or two different triangles. Therefore SSA is not a general congruence criterion.

The diagram below illustrates the ambiguous case: a fixed angle and side determine a ray, while the other given side length acts as a radius. The circle can meet the ray at two possible third vertices.

<img src="figures/figure_02_9_ssa_ambiguous_case.svg" />

*Figure 2.9. The SSA data shown can produce two different third vertices, so SSA does not guarantee congruence.*

### 11.2 AAA establishes shape, not size

**Angle–Angle–Angle (AAA)** tells us that the corresponding angles are equal. This fixes the shape but not the scale. A small triangle and a larger, proportionally scaled triangle can have the same three angle measures without being congruent. The formal theory of similarity and scale factors appears in Chapter 06.

### Example 14 — Decide whether the information is sufficient

For each data set, decide whether it guarantees triangle congruence in general: (a) three corresponding sides; (b) two sides and their included angle; (c) two angles and any corresponding side; (d) two sides and a non-included angle; (e) three angles.

**Solution.** (a) SSS guarantees congruence. (b) SAS guarantees congruence. (c) ASA or AAS guarantees congruence, depending on the side's position. (d) SSA does not guarantee congruence in general. (e) AAA determines the shape but not the size, so it does not guarantee congruence.

## 12. Corresponding Parts of Congruent Triangles (CPCTC)

Once two triangles have been proved congruent, all their corresponding sides and angles are congruent. This fact is often abbreviated **CPCTC**: *Corresponding Parts of Congruent Triangles are Congruent*.

The logical order matters:

1. Establish triangle congruence using a valid criterion such as SSS, SAS, ASA, AAS, or HL.
2. Use the stated vertex correspondence.
3. Conclude that the matching sides and angles are equal.

Do not use CPCTC before proving the triangles congruent.

### Example 15 — Use CPCTC to find a side

Suppose $\triangle ABC\cong\triangle DEF$ with the stated order. If $BC=3x+2$ and $EF=20$, find $x$.

**Solution.** The order gives $BC\leftrightarrow EF$. By CPCTC, $BC=EF$, so $3x+2=20$. Hence $x=6$.

## 13. A two-column proof using triangle congruence

A deductive proof lists statements and reasons. The **given** information starts the proof; definitions, postulates, and theorems justify each next statement. The final statement must be the result requested.

### Example 16 — Prove a pair of sides congruent

**Given:** In triangles $ABC$ and $DEF$, $AB=DE$, $AC=DF$, and $\angle A\cong\angle D$.

**Prove:** $BC=EF$.

| Statements | Reasons |
|---|---|
| $AB=DE$ | Given |
| $AC=DF$ | Given |
| $\angle A\cong\angle D$ | Given |
| $\triangle ABC\cong\triangle DEF$ | SAS |
| $BC=EF$ | CPCTC |

### Example 17 — Prove congruence by ASA

**Given:** $\angle A\cong\angle D$, $AB=DE$, and $\angle B\cong\angle E$.

**Prove:** $\triangle ABC\cong\triangle DEF$.

**Solution.** The known side is included between the two known angles in each triangle. The correspondence is $A\leftrightarrow D$, $B\leftrightarrow E$, and $C\leftrightarrow F$. Therefore the triangles are congruent by ASA.

## 14. A compact strategy for triangle-congruence problems

When a problem asks whether two triangles are congruent, use this sequence:

1. **Write the correspondence.** Match the named vertices before comparing parts.
2. **List the given equal parts.** Separate side information from angle information.
3. **Check the position.** For SAS, confirm that the angle is included. For ASA, confirm that the side is included. For AAS, confirm that it is not.
4. **Check for a right angle.** Use HL only when both triangles are known to be right triangles.
5. **Reject insufficient data.** SSA is ambiguous in general; AAA does not determine size.
6. **Apply CPCTC only after congruence is established.**

## 15. Common errors and how to avoid them

1. **Adding the wrong angles.** The interior angles of a triangle add to $180^\circ$, not $360^\circ$.
2. **Confusing an exterior angle with its adjacent interior angle.** These two angles form a linear pair and sum to $180^\circ$.
3. **Using the wrong remote angles.** The exterior-angle theorem uses the two interior angles not adjacent to the chosen exterior angle.
4. **Ignoring the order in a congruence statement.** The first vertex corresponds to the first, the second to the second, and the third to the third.
5. **Using SAS with a non-included angle.** The angle must lie between the two known sides.
6. **Confusing ASA and AAS.** Check whether the known side lies between the two known angles.
7. **Using HL on non-right triangles.** Both triangles must be right triangles.
8. **Treating SSA or AAA as a congruence test.** Neither guarantees equal size and shape.
9. **Using CPCTC too early.** First prove the triangles congruent; then compare corresponding parts.
10. **Trusting the drawing instead of the markings.** Only given facts and justified conclusions count as proof.

## 16. Exercises

Give exact angle measures. For congruence questions, state the vertex correspondence and name the criterion. In proof questions, justify every nontrivial statement.

### A. Classification and angle sum

1. A triangle has angles $35^\circ$, $65^\circ$, and $80^\circ$. Classify it by angles.
2. A triangle has angles $90^\circ$, $38^\circ$, and $52^\circ$. Classify it by angles.
3. A triangle has side lengths 5, 5, and 8. Classify it by sides using the Math-Atlas convention.
4. A triangle has three equal side lengths. What is its side-based classification?
5. Two angles of a triangle measure $54^\circ$ and $71^\circ$. Find the third angle.
6. The angles of a triangle are $(x+10)^\circ$, $(2x+5)^\circ$, and $(3x-15)^\circ$. Find $x$ and the three angles.
7. The angles of a triangle are in the ratio $1:2:3$. Find all three angles and classify the triangle.
8. Can a triangle have two obtuse angles? Explain using the angle-sum theorem.

### B. Exterior angles

9. The remote interior angles of an exterior angle measure $42^\circ$ and $68^\circ$. Find the exterior angle and its adjacent interior angle.
10. An exterior angle is $(4x+8)^\circ$. Its remote interior angles are $(2x+10)^\circ$ and $(x+35)^\circ$. Find $x$ and all three interior angles.
11. An exterior angle measures $132^\circ$. One remote interior angle measures $57^\circ$. Find the other remote interior angle.
12. Explain why an exterior angle of a triangle is greater than either remote interior angle.

### C. Congruence criteria and correspondence

13. In triangles $ABC$ and $DEF$, $AB=DE$, $BC=EF$, and $CA=FD$. State the criterion and the congruence statement.
14. In triangles $PQR$ and $XYZ$, $PQ=XY$, $PR=XZ$, and $\angle P\cong\angle X$. State the criterion and the correspondence.
15. Two pairs of corresponding angles are equal, and the side between them is equal. Which criterion applies?
16. Two pairs of corresponding angles are equal, and a corresponding side not between them is equal. Which criterion applies?
17. Two right triangles have equal hypotenuses and one pair of equal corresponding legs. Which criterion applies?
18. Two triangles have two equal side pairs and an equal angle that is not included between those sides. Does this guarantee congruence? Explain.
19. Two triangles have all three corresponding angles equal, but their side lengths are not given. Does this guarantee congruence? Explain.
20. Suppose $\triangle ABC\cong\triangle RST$. Name the side corresponding to $AC$ and the angle corresponding to $\angle B$.

### D. CPCTC and proof

21. Given $\triangle ABC\cong\triangle DEF$, $AB=4x-3$, and $DE=17$. Find $x$.
22. Given $\triangle PQR\cong\triangle XYZ$, $m\angle Q=5x+10$ degrees and $m\angle Y=85^\circ$. Find $x$.
23. **Given:** $AB=DE$, $AC=DF$, and $\angle A\cong\angle D$. **Prove:** $BC=EF$.
24. **Given:** $\angle P\cong\angle X$, $PQ=XY$, and $\angle Q\cong\angle Y$. **Prove:** $\triangle PQR\cong\triangle XYZ$.
25. A triangle has interior angles $(2x+5)^\circ$, $(x+15)^\circ$, and $(3x-20)^\circ$. Find $x$ and classify the triangle by angles.
26. An exterior angle measures $(5x-4)^\circ$. Its remote interior angles measure $(2x+8)^\circ$ and $(x+20)^\circ$. Find $x$ and the exterior angle.

## 17. Selected answers

1. Acute.
2. Right.
3. Isosceles (not equilateral).
4. Equilateral; under the stated inclusive convention, it is also isosceles.
5. $55^\circ$.
6. $x=30$; the angles are $40^\circ$, $65^\circ$, and $75^\circ$.
7. $30^\circ$, $60^\circ$, and $90^\circ$; right triangle.
8. No. Two obtuse angles would already sum to more than $180^\circ$.
9. Exterior $110^\circ$; adjacent interior $70^\circ$.
10. $x=37$; remote angles $84^\circ$ and $72^\circ$, exterior $156^\circ$, adjacent interior $24^\circ$.
11. $75^\circ$.
12. The exterior angle equals the sum of two positive remote interior angles, so it exceeds either one separately.
13. SSS; $\triangle ABC\cong\triangle DEF$.
14. SAS; $P\leftrightarrow X$, $Q\leftrightarrow Y$, $R\leftrightarrow Z$.
15. ASA.
16. AAS.
17. HL.
18. No. This is SSA, which is ambiguous in general.
19. No. AAA determines shape but not size.
20. $AC$ corresponds to $RT$; $\angle B$ corresponds to $\angle S$.
21. $x=5$.
22. $x=15$.
23. By SAS, $\triangle ABC\cong\triangle DEF$; then $BC=EF$ by CPCTC.
24. By ASA, $\triangle PQR\cong\triangle XYZ$.
25. $x=30$; the angles are $65^\circ$, $45^\circ$, and $70^\circ$, so the triangle is acute.
26. $x=16$; the exterior angle is $76^\circ$.

## 18. Chapter summary

- A triangle has three vertices, three sides, and three interior angles.
- Side classification uses scalene, isosceles, and equilateral; angle classification uses acute, right, and obtuse.
- The interior angle measures of every Euclidean triangle sum to $180^\circ$.
- An exterior angle equals the sum of its two remote interior angles and is supplementary to the adjacent interior angle.
- Congruence statements record corresponding vertices in order.
- SSS, SAS, ASA, and AAS establish congruence for general triangles; HL applies only to right triangles.
- SSA does not guarantee congruence in general, and AAA establishes shape rather than size.
- Once congruence is proved, CPCTC gives equality of all corresponding sides and angles.
- A valid proof uses given information and justified definitions, postulates, and theorems; a sketch alone is not proof.

## 19. References and connections

- Math-Atlas Geometry, Chapter 01 — Euclidean Foundations: Points, Lines, Segments, and Angles.
- Math-Atlas Geometry, Chapter 03 — Triangle Relationships and Special Segments (the next chapter develops isosceles-triangle properties, triangle inequalities, medians, altitudes, bisectors, and triangle centers).
- Math-Atlas Geometry, `README.md` — volume roadmap and authoring conventions.
- Math-Atlas Graph Design System v1.0 — figure palette, layout, watermark, footer, and SVG quality checks.

**Next chapter:** Chapter 03 — Triangle Relationships and Special Segments.
