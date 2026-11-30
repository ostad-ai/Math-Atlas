# Geometry 06 — Similarity and Scale

## 1. Introduction

Congruent figures have the same shape and the same size. **Similar figures** have the same shape, but their sizes may differ. Similarity lets us compare figures through corresponding angles and proportional side lengths. It is the geometric basis for enlargements, reductions, scale drawings, and many indirect measurements.

Chapter 05 introduced the way lengths and perimeters change by a scale factor and how areas change by its square. This chapter develops the geometric reason behind those relationships. The focus is on plane figures and proportional lengths; right-triangle applications are developed further in Chapter 07.

### Learning objectives

By the end of this chapter, you should be able to:

- recognize corresponding vertices, sides, and angles in similar figures;
- distinguish similarity from congruence;
- write and solve proportions involving corresponding lengths;
- find and interpret a scale factor;
- use AA, SAS, and SSS similarity criteria for triangles;
- prove that polygons are similar using angle and side relationships;
- apply the triangle proportionality theorem when a segment is parallel to one side;
- calculate missing lengths in similar figures;
- use shadows, sight lines, and scale drawings for indirect measurement;
- explain how perimeter and area change under a uniform scale factor.

### Prerequisites and notation

You should know angle relationships, triangle congruence, parallel-line angle theorems, ratios, proportions, and the perimeter and area formulas from Chapters 01–05. A **correspondence** pairs each vertex of one figure with exactly one vertex of the other. The order of letters in a similarity statement records that pairing.

Unless stated otherwise, scale factors are positive. Corresponding lengths are compared in the same units. Figures are assumed to be nondegenerate.

## 2. Ratios and proportions

A **ratio** compares two quantities by division. The ratio of 6 to 9 can be written as $6:9$ or $\frac{6}{9}$, and it simplifies to $\frac{2}{3}$.

A **proportion** states that two ratios are equal:

$$
\frac{a}{b}=\frac{c}{d}, \qquad b\ne0,\ d\ne0.
$$

The product of the extremes equals the product of the means:

$$
a\cdot d=b\cdot c.
$$

This cross-product property is useful for solving an unknown length. The quantities in a ratio must be compared in compatible units.

### Example 1 — Simplify a ratio

Simplify the ratio of 18 cm to 30 cm.

**Solution.** Divide both terms by their greatest common factor, 6:

$$
18:30=3:5.
$$

The simplified ratio is $3:5$.

### Example 2 — Solve a proportion

Solve $\frac{x}{12}=\frac{5}{8}$.

**Solution.** Cross-multiply:

$$
8x=12\cdot5=60.
$$

Thus $x=7.5$.

## 3. Corresponding parts and similar figures

Two plane figures are **similar** when their corresponding angles are equal and their corresponding side lengths are proportional. Similarity preserves shape, but not necessarily size.

For similar polygons, the matching vertices must be listed in corresponding order. If quadrilateral $ABCD$ is similar to quadrilateral $EFGH$, the statement

$$
ABCD\sim EFGH
$$

means $A\leftrightarrow E$, $B\leftrightarrow F$, $C\leftrightarrow G$, and $D\leftrightarrow H$. It also means the corresponding angles are equal and the four pairs of corresponding side lengths have one common ratio.

<img src="figures/figure_06_1_correspondence.svg" />

*Figure 6.1. Corresponding vertices and sides are paired in the same order in similar figures.*

### Example 3 — Read the correspondence

Suppose $\triangle ABC\sim\triangle DEF$. Which vertex corresponds to $B$, and which side corresponds to $AC$?

**Solution.** The order gives $A\leftrightarrow D$, $B\leftrightarrow E$, and $C\leftrightarrow F$. Therefore $B$ corresponds to $E$, and side $AC$ corresponds to $DF$.

## 4. Similarity and congruence

Congruent figures have equal corresponding angles and equal corresponding side lengths. Similar figures need equal corresponding angles, but their corresponding side lengths may differ by a common positive factor.

Every pair of congruent figures is similar with scale factor 1. A pair of similar figures is congruent only when the common side-length scale factor is 1.

### Example 4 — Classify a pair of figures

Two rectangles have dimensions 4 cm by 6 cm and 8 cm by 12 cm. Are they similar? Are they congruent?

**Solution.** Their corresponding side ratios are $\frac{8}{4}=2$ and $\frac{12}{6}=2$. Their corresponding angles are all right angles, so the rectangles are similar with scale factor 2 from the smaller to the larger. They are not congruent because their side lengths differ.

## 5. The scale factor

The **scale factor** $k$ from an original figure to its image is the ratio of an image length to its corresponding original length:

$$
k=\frac{\text{image length}}{\text{original length}}.
$$

If $k>1$, the image is an enlargement. If $0<k<1$, it is a reduction. If $k=1$, corresponding lengths are unchanged and similar figures are congruent.

The direction matters. The scale factor from a small figure to a large one is the reciprocal of the factor from the large figure to the small one.

<img src="figures/figure_06_2_scale_factor.svg" />

*Figure 6.2. A uniform enlargement multiplies every corresponding length by the same scale factor.*

### Example 5 — Find a scale factor

A side of a model is 9 cm, while its corresponding side in the original object is 36 cm. Find the scale factor from the original object to the model.

**Solution.** Image length is 9 cm and original length is 36 cm:

$$
k=\frac{9}{36}=\frac{1}{4}.
$$

The model is a reduction with scale factor $\frac{1}{4}$.

### Example 6 — Reverse the direction

The scale factor from figure $A$ to figure $B$ is 3. What is the scale factor from $B$ to $A$?

**Solution.** Reverse the ratio:

$$
k_{B\to A}=\frac{1}{3}.
$$

## 6. Corresponding lengths in similar figures

If two figures are similar with scale factor $k$ from the first to the second, every corresponding length is multiplied by $k$. For example, if side $AB$ corresponds to side $DE$, then

$$
\frac{DE}{AB}=k.
$$

All corresponding side ratios must agree. One pair of equal side ratios alone does not establish similarity for arbitrary polygons; the corresponding angles and the remaining side ratios must also satisfy the definition or an appropriate similarity criterion.

### Example 7 — Find a missing corresponding side

Two similar polygons have scale factor $\frac{3}{2}$ from the smaller to the larger. A side of the smaller polygon is 10 cm. Find the corresponding larger side.

**Solution.**

$$
\text{larger side}=\frac{3}{2}\cdot10=15.
$$

The corresponding side is 15 cm.

### Example 8 — Check whether side lengths are proportional

Two quadrilaterals have corresponding side lengths 4, 6, 8, 10 and 6, 9, 12, 15. Are the side lengths proportional?

**Solution.** Each second length is $\frac{3}{2}$ times the first: $\frac{6}{4}=\frac{9}{6}=\frac{12}{8}=\frac{15}{10}=\frac{3}{2}$. The side lengths are proportional. To conclude that the quadrilaterals are similar, their corresponding angles must also be equal.

## 7. Similar triangles: the AA criterion

The **Angle–Angle (AA) similarity criterion** states that if two angles of one triangle are equal to two corresponding angles of another triangle, then the triangles are similar. The third pair of angles must also be equal because the angle sum in each triangle is $180^\circ$.

AA is often the quickest way to prove two triangles similar. The triangles do not need to have equal side lengths.

<img src="figures/figure_06_3_aa_similarity.svg" />

*Figure 6.3. Two equal angle pairs establish triangle similarity by AA; the third angles then agree as well.*

### Example 9 — Apply AA similarity

In triangles $ABC$ and $DEF$, $\angle A=\angle D=48^\circ$ and $\angle B=\angle E=67^\circ$. Are the triangles similar?

**Solution.** Two pairs of corresponding angles are equal, so the triangles are similar by AA:

$$
\triangle ABC\sim\triangle DEF.
$$

The remaining angles both measure $180^\circ-48^\circ-67^\circ=65^\circ$.

## 8. Similar triangles: the SAS criterion

The **Side–Angle–Side (SAS) similarity criterion** states that if two pairs of corresponding sides are proportional and the included angles are equal, then the triangles are similar.

The equal angle must be included between the two side pairs being compared. An angle elsewhere in the triangle does not satisfy the SAS similarity criterion.

<img src="figures/figure_06_4_sas_similarity.svg" />

*Figure 6.4. SAS similarity compares two proportional side pairs and the equal included angle.*

### Example 10 — Use SAS similarity

Two triangles have side pairs 6 cm and 9 cm in the first triangle, and 10 cm and 15 cm in the second. Their included angles are both $52^\circ$. Determine whether the triangles are similar.

**Solution.** The side ratios agree:

$$
\frac{10}{6}=\frac{15}{9}=\frac{5}{3}.
$$

The included angles are equal, so the triangles are similar by SAS.

## 9. Similar triangles: the SSS criterion

The **Side–Side–Side (SSS) similarity criterion** states that if all three pairs of corresponding side lengths are proportional, then the triangles are similar.

The ratios must be taken in one consistent correspondence. Do not reorder side lengths independently to make the ratios match.

<img src="figures/figure_06_5_sss_similarity.svg" />

*Figure 6.5. Three matching side ratios establish triangle similarity by SSS.*

### Example 11 — Use SSS similarity

Triangle $ABC$ has side lengths 5, 7, and 8. Triangle $DEF$ has corresponding side lengths 10, 14, and 16. Are they similar?

**Solution.**

$$
\frac{10}{5}=\frac{14}{7}=\frac{16}{8}=2.
$$

All three corresponding side ratios are equal, so the triangles are similar by SSS.

## 10. Writing a correct similarity statement

A similarity statement records the correspondence in order, just as a congruence statement does. Before writing it, match vertices using angle markings or known side relationships. Then write the names in the order that preserves those matches.

If $\angle A$ corresponds to $\angle R$, $\angle B$ to $\angle S$, and $\angle C$ to $\angle T$, the correct statement is $\triangle ABC\sim\triangle RST$. A statement with a different order would claim a different correspondence.

### Example 12 — Correct the vertex order

Suppose $\angle P=\angle Y$, $\angle Q=\angle Z$, and $\angle R=\angle X$. Write a similarity statement.

**Solution.** The correspondence is $P\leftrightarrow Y$, $Q\leftrightarrow Z$, and $R\leftrightarrow X$. Therefore

$$
\triangle PQR\sim\triangle YZX.
$$

## 11. Proportions from similar triangles

Once two triangles are known to be similar, corresponding sides can be written as equal ratios. If $\triangle ABC\sim\triangle DEF$, then

$$
\frac{AB}{DE}=\frac{BC}{EF}=\frac{AC}{DF}.
$$

Choose one direction and keep it consistent. For example, all ratios can be written as larger-to-smaller or all as smaller-to-larger. Mixing directions creates an incorrect proportion.

<img src="figures/figure_06_6_corresponding_side_ratios.svg" />

*Figure 6.6. Corresponding sides of similar triangles have one common ratio.*

### Example 13 — Solve for a missing side

Triangles $ABC$ and $DEF$ are similar in the stated order. If $AB=6$, $DE=9$, and $BC=10$, find $EF$.

**Solution.** Corresponding sides are proportional:

$$
\frac{EF}{BC}=\frac{DE}{AB}=\frac{9}{6}.
$$

Thus $EF=10\cdot\frac{9}{6}=15$.

### Example 14 — Solve a proportion with an unknown

Similar triangles have corresponding sides 8 and 12, and another pair 15 and $x$. Find $x$ when the scale factor from the first triangle to the second is consistent.

**Solution.** The scale factor is $12/8=3/2$, so

$$
\frac{x}{15}=\frac{3}{2}.
$$

Therefore $x=22.5$.

## 12. A parallel segment inside a triangle

If a segment joins two sides of a triangle and is parallel to the third side, it forms a smaller triangle similar to the original triangle by AA. This is a useful source of proportions.

In $\triangle ABC$, let $D$ lie on $AB$ and $E$ lie on $AC$. If $DE\parallel BC$, then

$$
\triangle ADE\sim\triangle ABC.
$$

Therefore

$$
\frac{AD}{AB}=\frac{AE}{AC}=\frac{DE}{BC}.
$$

The two side segments are also divided proportionally:

$$
\frac{AD}{DB}=\frac{AE}{EC}.
$$

<img src="figures/figure_06_7_parallel_segment.svg" />

*Figure 6.7. A segment parallel to one side of a triangle creates a smaller triangle similar to the whole triangle.*

### Example 15 — Use a parallel segment

In triangle $ABC$, $DE\parallel BC$. If $AD=4$, $DB=6$, and $AE=5$, find $EC$.

**Solution.** The side segments are proportional:

$$
\frac{AD}{DB}=\frac{AE}{EC}.
$$

Substitute the known lengths:

$$
\frac{4}{6}=\frac{5}{EC}.
$$

Cross-multiplying gives $4\cdot EC=30$, so $EC=7.5$.

### Example 16 — Find the smaller triangle's base

In triangle $ABC$, $DE\parallel BC$, $AD=3$, $AB=12$, and $BC=20$. Find $DE$.

**Solution.** Since the smaller triangle is similar to the whole triangle,

$$
\frac{DE}{BC}=\frac{AD}{AB}=\frac{3}{12}.
$$

Thus $DE=20\cdot\frac{1}{4}=5$.

## 13. Similar polygons

Two polygons with the same number of sides are similar when their corresponding angles are equal and their corresponding side lengths are proportional. Their vertices must correspond in the same cyclic order.

**Triangles are a special case.** For two triangles, equality of just two pairs of corresponding angles is enough to prove similarity (the AA criterion). The third pair of angles must then be equal because the angles in each triangle sum to $180^\circ$; the corresponding side lengths are consequently proportional. Thus, having all three corresponding angles equal (AAA) is certainly sufficient, but checking all three is unnecessary: two pairs already establish similarity.

For quadrilaterals and polygons with more sides, equal corresponding angles alone are not generally enough. For example, different rectangles all have four right angles, but they are similar only when their length-to-width ratios also match. In those cases, the corresponding side lengths must be proportional as well.

### Example 17 — Test two rectangles for similarity

Rectangle $A$ is 5 cm by 8 cm. Rectangle $B$ is 7.5 cm by 12 cm. Are they similar?

**Solution.** Their side ratios match:

$$
\frac{7.5}{5}=\frac{12}{8}=1.5.
$$

All corresponding angles are right angles, so the rectangles are similar with scale factor 1.5.

## 14. Perimeter of similar figures

If two polygons are similar with scale factor $k$ from the first to the second, each corresponding side length is multiplied by $k$. Adding all the scaled side lengths shows that the perimeter is also multiplied by $k$:

$$
\frac{P_2}{P_1}=k.
$$

This is a length relationship. It does not mean the area is also multiplied by $k$.

<img src="figures/figure_06_8_perimeter_scale.svg" />

*Figure 6.8. Similar polygons have perimeters in the same ratio as their corresponding side lengths.*

### Example 18 — Scale a perimeter

A small similar polygon has perimeter 34 cm. The scale factor to a larger copy is 2.5. Find the larger perimeter.

**Solution.**

$$
P_2=2.5\cdot34=85.
$$

The larger perimeter is 85 cm.

## 15. Area of similar figures

When all lengths are multiplied by a scale factor $k$, two perpendicular dimensions are each multiplied by $k$. Their product is multiplied by $k^2$. Therefore the areas of similar figures satisfy

$$
\frac{A_2}{A_1}=k^2.
$$

This is an area relationship, not a length relationship. If a figure is enlarged by a factor of 3, its area becomes 9 times the original area.

<img src="figures/figure_06_9_area_scale.svg" />

*Figure 6.9. Doubling both dimensions creates four equal copies of the original area.*

<img src="figures/figure_06_12_length_area_scale.svg" />

*Figure 6.12. Corresponding lengths and perimeters scale by k, while areas scale by k squared.*

### Example 19 — Scale an area

A figure has area $18\text{ cm}^2$. A similar figure is enlarged by scale factor 3. Find its area.

**Solution.**

$$
A_2=3^2\cdot18=9\cdot18=162.
$$

The new area is $162\text{ cm}^2$.

### Example 20 — Recover a scale factor from areas

Two similar figures have areas 50 and 200 square units. Find the scale factor from the smaller to the larger.

**Solution.** The area ratio is $200/50=4$, so $k^2=4$. Since a scale factor is positive, $k=2$.

## 16. Scale drawings and map scales

A **scale drawing** keeps the shape of the original while representing every length by the same ratio. A scale of $1:50$ means one unit on the drawing represents 50 of the same units in reality.

Always convert drawing and real dimensions into compatible units before calculating. A map scale can be expressed as a ratio, a statement such as “1 cm represents 2 km,” or a scale bar. The scale is a length ratio, not an area ratio.

<img src="figures/figure_06_10_scale_drawing.svg" />

*Figure 6.10. A scale drawing uses one constant length ratio for every corresponding measurement.*

### Example 21 — Use a map scale

A map uses the scale $1\text{ cm}:4\text{ km}$. Two towns are 7.5 cm apart on the map. Find their actual distance.

**Solution.**

$$
7.5\cdot4=30.
$$

The actual distance is 30 km.

### Example 22 — Interpret a ratio scale

A floor plan uses a scale of $1:100$. A wall measures 3.8 cm on the plan. Find its actual length in meters.

**Solution.** The actual length is $3.8\cdot100=380$ cm. Convert to meters:

$$
380\text{ cm}=3.8\text{ m}.
$$

## 17. Indirect measurement using shadows

Similar triangles can measure a height that is difficult to reach directly. If two vertical objects cast shadows under the same sunlight, their height-to-shadow ratios are equal, provided the ground is level and the sun's rays are effectively parallel over the measured region.

If a known pole has height $h_1$ and shadow length $s_1$, and a second object has shadow length $s_2$, then

$$
\frac{h_1}{s_1}=\frac{h_2}{s_2}.
$$

<img src="figures/figure_06_11_shadow_measurement.svg" />

*Figure 6.11. A known pole and an unknown object form similar right triangles with their shadows.*

### Example 23 — Find a tree's height

A 1.5 m pole casts a 2 m shadow. At the same time, a tree casts a 12 m shadow. Find the tree's height.

**Solution.** The triangles are similar, so

$$
\frac{1.5}{2}=\frac{h}{12}.
$$

Cross-multiplying gives $2h=18$, so $h=9$. The tree is 9 m tall.

## 18. Indirect measurement with a mirror or sight line

A mirror or a carefully chosen sight line can create equal angles and therefore similar triangles. For example, when a person sees the top of a distant object reflected in a small horizontal mirror, the viewing geometry can produce two similar right triangles.

The method depends on aligned positions, a level mirror or reference surface, and a clear line of sight. The measurements should be taken from the correct vertical and horizontal reference points.

### Example 24 — A mirror measurement

A person stands 2 m from a small mirror on level ground. A tower stands 18 m from the mirror on the opposite side. The person's eye height is 1.6 m. Under the standard mirror alignment, estimate the tower's height.

**Solution.** The small and large right triangles are similar. The eye-height-to-person-distance ratio equals tower-height-to-tower-distance:

$$
\frac{1.6}{2}=\frac{H}{18}.
$$

Thus $2H=28.8$, so $H=14.4$. The estimated tower height is 14.4 m.

## 19. Solving multi-step similarity problems

A reliable approach is to identify the figures, establish correspondence, find the scale factor, and only then write a proportion. If an area is requested, use the square of the length scale factor. Keep units attached to the final result.

### Example 25 — A multi-step scale problem

Two similar rectangular panels have corresponding widths 12 cm and 18 cm. The smaller panel is 20 cm long. Find the larger panel's length and compare their areas.

**Solution.** The scale factor is $18/12=3/2$. The larger length is

$$
20\cdot\frac{3}{2}=30\text{ cm}.
$$

The area scale factor is $(3/2)^2=9/4$. The larger panel has $\frac{9}{4}$ times the area of the smaller panel.

## 20. Common errors and how to avoid them

- **Mixing the correspondence order:** match vertices before writing a similarity statement.
- **Reversing a scale factor:** state clearly whether the factor is from the first figure to the second or in the reverse direction.
- **Using one side ratio as a full proof:** for polygons, verify corresponding angles and all required side ratios; for triangles, use a valid similarity criterion.
- **Using SAS with a non-included angle:** the equal angle must lie between the proportional side pairs.
- **Using SSS with mismatched sides:** keep the same vertex correspondence in all three ratios.
- **Mixing ratio directions:** write every ratio as second-to-first or every ratio as first-to-second.
- **Scaling area linearly:** area changes by $k^2$, not $k$.
- **Forgetting unit conversion:** ratio terms must be in compatible units.
- **Applying shadow similarity carelessly:** the objects must be vertical, the ground level, and the sunlight conditions effectively the same.

## 21. Exercises

Show the correspondence and the proportion used. Include units in measurement problems.

### A. Ratios, proportions, and scale factors

1. Simplify the ratio 24 cm to 36 cm.
2. Solve $\frac{x}{15}=\frac{4}{5}$.
3. A model is 8 cm long and the actual object is 2 m long. Find the scale factor from actual object to model.
4. The scale factor from figure $A$ to figure $B$ is $\frac{5}{4}$. Find the reverse scale factor.
5. A similar image has a corresponding side of 21 cm when the original side is 14 cm. Find the scale factor.

### B. Triangle similarity

6. Two triangles have two equal corresponding angle pairs. Which criterion proves similarity?
7. Two side pairs are proportional and their included angles are equal. Which criterion applies?
8. Three pairs of corresponding sides have ratios $2:3$. Which criterion applies?
9. In $\triangle ABC\sim\triangle DEF$, $AB=8$, $DE=12$, and $BC=10$. Find $EF$.
10. In similar triangles, corresponding sides are 9 and 15. A third side of the smaller triangle is 12. Find the corresponding larger side.
11. In $\triangle PQR$, $\angle P=42^\circ$ and $\angle Q=71^\circ$. In $\triangle XYZ$, $\angle X=42^\circ$ and $\angle Y=71^\circ$. Write a similarity statement using the given correspondence.
12. Two triangles have side lengths 4, 6, 8 and 6, 9, 12 in corresponding order. Determine whether they are similar.
13. Two triangles have side lengths 5, 7, 9 and 10, 14, 19. Are they similar by SSS? Explain.
14. Explain why two rectangles with different length-to-width ratios are not similar even though all four angles are equal.

### C. Proportions and parallel segments

15. In triangle $ABC$, $DE\parallel BC$, $AD=5$, $DB=7$, and $AE=10$. Find $EC$.
16. In triangle $ABC$, $DE\parallel BC$, $AD=4$, $AB=10$, and $BC=15$. Find $DE$.
17. Two similar triangles have corresponding sides 6 and 9. If another side of the first is 14, find the matching side of the second.
18. A quadrilateral has corresponding side lengths 5, 7, 9, 11 and 10, 14, 18, 22. Are the side lengths proportional? What additional condition is needed to conclude similarity?

### D. Perimeter and area of similar figures

19. A similar figure has scale factor 4 from an original perimeter of 17 cm. Find its perimeter.
20. Two similar figures have perimeters 30 cm and 45 cm. Find the scale factor from the first to the second.
21. A figure has area $24\text{ cm}^2$. Find the area of a similar figure with scale factor 2.5.
22. Similar figures have area ratio 9:25. Find the scale factor from the smaller to the larger.
23. If the side lengths of a square are tripled, by what factor does its perimeter change? By what factor does its area change?

### E. Scale drawings and indirect measurement

24. A map scale is $1\text{ cm}:5\text{ km}$. Two locations are 8.2 cm apart on the map. Find the actual distance.
25. A plan uses scale $1:200$. A wall is 4.5 cm long on the plan. Find its actual length in meters.
26. A 2 m pole casts a 3 m shadow. A building casts a 21 m shadow at the same time. Find the building's height.
27. A person whose eye height is 1.5 m stands 2.5 m from a mirror. A vertical wall is 20 m from the mirror on the opposite side. Under standard mirror alignment, estimate the wall's height.
28. A rectangular garden plan is 6 cm by 4 cm at scale $1:50$. Find the actual dimensions and actual area.
29. A photograph is enlarged so that a 4 cm feature becomes 10 cm. Find the linear scale factor and the area scale factor.
30. A model car is built at scale $1:24$. If the model is 18 cm long, find the actual car length in meters.

### F. Reasoning and proof

31. Explain why two equal angle pairs are enough to prove two triangles similar.
32. Explain why one pair of proportional sides is not enough to prove two quadrilaterals similar.
33. A student uses $k$ to scale a perimeter and also uses $k$ to scale an area. Explain the error.
34. A triangle has a line segment parallel to its base. Explain why the smaller triangle is similar to the whole triangle.
35. Can two similar figures have equal perimeters but different areas? Explain.
36. Describe two assumptions needed for a valid shadow-height measurement.

## 22. Selected answers

1. $2:3$.
2. $x=12$.
3. $k=8/200=1/25$ when both lengths are in centimeters.
4. $\frac{4}{5}$.
5. $k=21/14=3/2$.
6. AA similarity.
7. SAS similarity.
8. SSS similarity.
9. $EF=15$.
10. $20$.
11. $\triangle PQR\sim\triangle XYZ$.
12. Yes; all three corresponding side ratios are $3/2$.
13. No; the ratios are $2$, $2$, and $19/9$, which are not all equal.
14. Their corresponding side ratios would differ, so no single scale factor maps one to the other.
15. $EC=14$.
16. $DE=6$.
17. $21$.
18. Yes, all side ratios are 2; corresponding angles must also be equal.
19. $68$ cm.
20. $3/2$.
21. $150\text{ cm}^2$.
22. $5/3$.
23. Perimeter factor 3; area factor 9.
24. $41$ km.
25. $9$ m.
26. $14$ m.
27. $12$ m.
28. $3$ m by $2$ m; area $6\text{ m}^2$.
29. Linear factor $5/2$; area factor $25/4$.
30. $4.32$ m.
31. The third angle in each triangle is determined by subtracting the two known angles from $180^\circ$, so all three corresponding angles are equal.
32. A single side pair gives only one length ratio; the other side ratios and angle correspondence may fail.
33. Perimeter is a length and scales by $k$. Area depends on two dimensions and scales by $k^2$.
34. Parallel lines create equal corresponding angles; the triangles share the angle at the vertex, so AA applies.
35. Only if $k=1$ do their perimeters match; then their areas also match. For $k\ne1$, perimeter changes by $k$.
36. The objects must be vertical, the ground level, and sunlight direction effectively the same over both measurements.

## 23. Chapter summary

- Similar figures have equal corresponding angles and proportional corresponding side lengths.
- The order in a similarity statement records the vertex correspondence.
- The scale factor is the ratio of an image length to its corresponding original length.
- AA, SAS, and SSS are the three standard triangle similarity criteria.
- A segment parallel to one side of a triangle creates a smaller triangle similar to the original.
- Corresponding lengths and perimeters scale by $k$.
- Areas of similar figures scale by $k^2$.
- Scale drawings, shadows, and mirror measurements apply similarity to indirect measurement.
- Ratios must use compatible units and a consistent direction of correspondence.

## Further study

Chapter 07 develops right triangles and the Pythagorean theorem. Similarity will help explain why the relationships in right triangles work and how special right-triangle ratios arise.
