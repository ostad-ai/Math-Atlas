# Chapter 09 — Coordinate Geometry

Coordinate geometry connects algebra with Euclidean geometry by assigning numbers to points and equations to lines. It allows lengths, midpoints, slopes, and geometric relationships to be calculated and proved on a coordinate plane.

## 1. Prerequisites, objectives, and notation

This chapter assumes familiarity with ordered pairs, integer and rational arithmetic, the distributive property, solving linear equations, the Pythagorean theorem, and basic geometric ideas such as segments, parallel lines, and perpendicular lines.

By the end of the chapter, a learner should be able to:

- locate and interpret points in the Cartesian plane;
- calculate horizontal and vertical distances, general distances, and midpoints;
- interpret slope as a rate of change and calculate it from two points;
- recognize parallel and perpendicular lines from their slopes;
- write, interpret, and graph linear equations in point-slope, slope-intercept, and standard forms;
- find intersections of lines and connect them to systems of linear equations;
- use distance, midpoint, and slope to justify geometric statements.

A point is written as an ordered pair $(x,y)$: the first coordinate is horizontal and the second is vertical. The coordinates of two points will be written as $P(x_1,y_1)$ and $Q(x_2,y_2)$. Unless stated otherwise, lengths are nonnegative and all coordinate-plane measurements use the same linear unit.

## 2. The Cartesian coordinate plane

The **Cartesian coordinate plane** is formed by two perpendicular number lines. The horizontal number line is the **x-axis**; the vertical number line is the **y-axis**. Their intersection is the **origin**, $O(0,0)$. The axes divide the plane into four quadrants, numbered counterclockwise beginning in the upper-right region.

<img src="figures/figure_09_1_cartesian_plane.svg" />

*Figure 9.1. The coordinate axes divide the plane into four quadrants and meet at the origin.*

A point on an axis is not in any quadrant. Points to the right of the y-axis have positive x-coordinates; points to the left have negative x-coordinates. Points above the x-axis have positive y-coordinates; points below it have negative y-coordinates.

### Example 1 — Identify a point's location

State the quadrant containing $A(-3,2)$, the quadrant containing $B(4,-1)$, and the axis containing $C(0,-5)$.

**Solution.** For $A$, $x<0$ and $y>0$, so $A$ is in Quadrant II. For $B$, $x>0$ and $y<0$, so $B$ is in Quadrant IV. Since the x-coordinate of $C$ is zero, $C$ lies on the negative y-axis, not in a quadrant.

## 3. Ordered pairs and plotting points

To plot $(a,b)$, start at the origin, move horizontally to $x=a$, and then move vertically to $y=b$. The order matters: $(a,b)$ and $(b,a)$ usually identify different points.

<img src="figures/figure_09_2_ordered_pairs.svg" />

*Figure 9.2. Four ordered pairs are located by moving horizontally first and vertically second.*

The signs of the coordinates determine the quadrant, but the magnitudes determine the point's exact position. A point with one coordinate equal to zero lies on an axis; $(0,0)$ is the origin.

### Example 2 — Read and compare ordered pairs

Point $P$ is three units left and two units above the origin. Point $Q$ is two units right and three units above the origin. Write their coordinates and explain why they are different points.

**Solution.** The coordinates are $P(-3,2)$ and $Q(2,3)$. The first coordinate records horizontal position and the second records vertical position. Reversing the coordinates changes both directions and distances from the axes, so the points are not the same.

## 4. Horizontal and vertical distances

A horizontal segment has endpoints with the same y-coordinate. Its length is the absolute difference of the x-coordinates. A vertical segment has endpoints with the same x-coordinate. Its length is the absolute difference of the y-coordinates.

For horizontal points $P(x_1,y)$ and $Q(x_2,y)$,

$$
PQ=|x_2-x_1|.
$$

For vertical points $P(x,y_1)$ and $Q(x,y_2)$,

$$
PQ=|y_2-y_1|.
$$

Absolute value is essential because a length cannot be negative.

### Example 3 — Find horizontal and vertical lengths

Find the distance between $A(-4,3)$ and $B(5,3)$. Then find the distance between $C(2,-6)$ and $D(2,1)$.

**Solution.** The first pair has equal y-coordinates, so the segment is horizontal:

$$
AB=|5-(-4)|=9.
$$

The second pair has equal x-coordinates, so the segment is vertical:

$$
CD=|1-(-6)|=7.
$$

## 5. The distance formula

When two points differ in both coordinates, form a right triangle by drawing a horizontal and a vertical segment through the endpoints. The legs have lengths $|x_2-x_1|$ and $|y_2-y_1|$, and the segment joining the points is the hypotenuse.

<img src="figures/figure_09_3_distance_geometry.svg" />

*Figure 9.3. The distance between two points is the hypotenuse of a right triangle whose legs are the horizontal and vertical coordinate changes.*

The Pythagorean theorem gives

$$
PQ^2=(x_2-x_1)^2+(y_2-y_1)^2.
$$

Taking the nonnegative square root gives the **distance formula**:

$$
PQ=\sqrt{(x_2-x_1)^2+(y_2-y_1)^2}.
$$

The order of the points does not matter because each coordinate difference is squared. Keep exact square-root forms unless a decimal approximation is requested.

<img src="figures/figure_09_4_distance_formula.svg" />

*Figure 9.4. The distance formula combines the horizontal change and vertical change by the Pythagorean theorem.*

### Example 4 — Calculate a diagonal distance

Find the distance between $P(-2,1)$ and $Q(4,5)$.

**Solution.** The coordinate changes are $4-(-2)=6$ and $5-1=4$:

$$
PQ=\sqrt{6^2+4^2}=\sqrt{36+16}=\sqrt{52}=2\sqrt{13}.
$$

### Example 5 — Find a missing coordinate from a distance

Point $A(1,2)$ and point $B(1,y)$ are 7 units apart. Find the possible values of $y$.

**Solution.** The segment is vertical, so $|y-2|=7$. Thus $y-2=7$ or $y-2=-7$, giving $y=9$ or $y=-5$. Both locations are 7 units from $A$.

## 6. The midpoint formula

The **midpoint** of a segment is the point halfway between its endpoints. Its x-coordinate is the average of the endpoint x-coordinates, and its y-coordinate is the average of the endpoint y-coordinates.

For $P(x_1,y_1)$ and $Q(x_2,y_2)$, the midpoint $M$ is

$$
M\left(\frac{x_1+x_2}{2},\frac{y_1+y_2}{2}\right).
$$

<img src="figures/figure_09_5_midpoint_formula.svg" />

*Figure 9.5. The midpoint has the average x-coordinate and the average y-coordinate of the two endpoints.*

The formula works for horizontal, vertical, and slanted segments. It can also be rearranged to find an unknown endpoint when the other endpoint and midpoint are known.

### Example 6 — Find a segment's midpoint

Find the midpoint of the segment with endpoints $A(-4,7)$ and $B(6,-3)$.

**Solution.** Average the x-coordinates and the y-coordinates separately:

$$
M=\left(\frac{-4+6}{2},\frac{7+(-3)}{2}\right)=(1,2).
$$

### Example 7 — Recover an endpoint

The midpoint of $AB$ is $M(2,-1)$, and $A(-3,4)$. Find $B$.

**Solution.** Let $B=(x,y)$. Then

$$
\frac{-3+x}{2}=2,\qquad \frac{4+y}{2}=-1.
$$

Solving gives $x=7$ and $y=-6$, so $B(7,-6)$.

## 7. Distance and midpoint in geometric problems

Distance and midpoint formulas turn geometric questions into calculations with coordinates. A distance comparison can establish that two segments are congruent. A midpoint calculation can establish that a point bisects a segment or that two diagonals share the same midpoint.

When proving that a point is the midpoint of a segment, verify both that it lies on the segment and that it is equidistant from the endpoints. In coordinate proofs, the midpoint formula often establishes both facts at once when the point and segment are correctly identified.

### Example 8 — Determine whether a point is a midpoint

Does $M(1,2)$ bisect the segment joining $A(-4,7)$ and $B(6,-3)$?

**Solution.** The midpoint formula gives $(1,2)$, so $M$ is exactly the midpoint of $AB$. Equivalently, the segment is divided into two congruent parts.

## 8. Slope as a rate of change

The **slope** of a nonvertical line measures its vertical change per unit of horizontal change. It is often described as **rise over run**. If a line passes through $P(x_1,y_1)$ and $Q(x_2,y_2)$ with $x_1\ne x_2$, then

$$
m=\frac{\text{rise}}{\text{run}}=\frac{y_2-y_1}{x_2-x_1}.
$$

The numerator is the change in y; the denominator is the change in x. Keep the point order consistent in both differences.

<img src="figures/figure_09_6_slope_rise_run.svg" />

*Figure 9.6. Slope is the ratio of vertical change to horizontal change between two points on a line.*

A positive slope rises from left to right. A negative slope falls from left to right. The magnitude tells how steep the line is: for example, a slope of $3$ rises three units for each unit to the right, while a slope of $\frac13$ rises one unit for every three units to the right.

### Example 9 — Calculate slope from rise and run

A line passes through $A(-2,1)$ and $B(3,4)$. Find its slope.

**Solution.** Moving from $A$ to $B$ gives a rise of $4-1=3$ and a run of $3-(-2)=5$. Therefore

$$
m=\frac{3}{5}.
$$

## 9. Slope from two points

For any two distinct points $P(x_1,y_1)$ and $Q(x_2,y_2)$ on a nonvertical line, the slope is

$$
m=\frac{y_2-y_1}{x_2-x_1}.
$$

If the points are listed in the opposite order, both numerator and denominator change signs, so the ratio remains the same. A frequent error is to reverse only one difference; that changes the sign incorrectly.

### Example 10 — Find a negative slope

Find the slope of the line through $P(1,4)$ and $Q(5,-4)$.

**Solution.**

$$
m=\frac{-4-4}{5-1}=\frac{-8}{4}=-2.
$$

The negative result means the line falls from left to right.

### Example 11 — Compare two ways of ordering the points

Find the slope through $A(-3,2)$ and $B(1,10)$, and verify that reversing the order gives the same answer.

**Solution.** In the order $A$ to $B$,

$$
m=\frac{10-2}{1-(-3)}=\frac{8}{4}=2.
$$

In the reverse order, $m=\frac{2-10}{-3-1}=\frac{-8}{-4}=2$. The slope is unchanged.

## 10. Horizontal, vertical, and zero-change cases

A horizontal line has no vertical change, so its slope is zero. Its equation has the form $y=c$. A vertical line has no horizontal change, so the slope formula would require division by zero; its slope is **undefined**, not zero. Its equation has the form $x=c$.

<img src="figures/figure_09_7_slope_types.svg" />

*Figure 9.7. Positive, negative, zero, and undefined slopes have distinct geometric appearances.*

Three distinct points are collinear if they lie on one line. For points with different x-coordinates, equal slopes from one chosen point to the other two establish collinearity. If a vertical line is involved, compare the x-coordinates instead.

### Example 12 — Test collinearity by slope

Are $A(0,1)$, $B(2,5)$, and $C(4,9)$ collinear?

**Solution.**

$$
m_{AB}=\frac{5-1}{2-0}=2,\qquad m_{AC}=\frac{9-1}{4-0}=2.
$$

The slopes are equal, so all three points lie on the same line.

## 11. Parallel lines and equal slopes

Distinct nonvertical parallel lines have equal slopes. For example, $y=2x+1$ and $y=2x-4$ are parallel because both have slope $2$. Vertical lines are also parallel to one another; each has the form $x=c$.

<img src="figures/figure_09_8_parallel_perpendicular_lines.svg" />

*Figure 9.8. Parallel lines have equal slopes, while the illustrated perpendicular pair has slopes that are negative reciprocals.*

Equal slopes alone do not distinguish two different parallel lines from the same line. If two nonvertical line equations have equal slopes and different y-intercepts, they are distinct and parallel.

### Example 13 — Write a parallel line

Find an equation of the line parallel to $y=-3x+5$ that passes through $(2,1)$.

**Solution.** The required line has the same slope, $-3$. Using point-slope form,

$$
y-1=-3(x-2).
$$

Expanding gives $y=-3x+7$.

## 12. Perpendicular lines and negative reciprocal slopes

Two nonvertical, nonhorizontal lines are perpendicular when the product of their slopes is $-1$. Thus their slopes are **negative reciprocals**: if one slope is $m$, the other is $-\frac1m$.

A horizontal line is perpendicular to a vertical line. This special case is handled geometrically because a vertical line has undefined slope; it is not correct to multiply a finite slope by an undefined number.

### Example 14 — Find a perpendicular slope

A line has slope $\frac{2}{5}$. Find the slope of a line perpendicular to it.

**Solution.** Take the reciprocal and change its sign. The perpendicular slope is $-\frac{5}{2}$, and the product is $\frac25\left(-\frac52\right)=-1$.

## 13. Point-slope form of a line

If a line has slope $m$ and passes through $(x_1,y_1)$, its **point-slope equation** is

$$
y-y_1=m(x-x_1).
$$

This form records the slope and one known point directly. Substitute the point's coordinates with parentheses, especially when a coordinate is negative.

<img src="figures/figure_09_9_point_slope_form.svg" />

*Figure 9.9. Point-slope form identifies a line by one point on it and its slope.*

### Example 15 — Write a line in point-slope form

Write an equation for the line with slope $-4$ through $(2,3)$.

**Solution.** Substitute $m=-4$, $x_1=2$, and $y_1=3$:

$$
y-3=-4(x-2).
$$

The equation may be expanded if another form is requested.

## 14. Slope-intercept form

The **slope-intercept form** is

$$
y=mx+b,
$$

where $m$ is the slope and $b$ is the y-intercept. The y-intercept is the y-coordinate where the line crosses the y-axis, so its point is $(0,b)$.

<img src="figures/figure_09_10_slope_intercept.svg" />

*Figure 9.10. In slope-intercept form,* $b$ *gives the y-intercept and* $m$ *gives the rise per unit run.*

The slope can be used to plot additional points from the y-intercept. A fractional slope should be interpreted as a ratio: numerator for vertical change, denominator for horizontal change.

### Example 16 — Interpret slope and intercept

For the line $y=\frac{2}{3}x-4$, state the slope and y-intercept, then find the x-intercept.

**Solution.** The slope is $\frac23$ and the y-intercept is $(0,-4)$. At the x-intercept, $y=0$:

$$
0=\frac23x-4\quad\Rightarrow\quad x=6.
$$

The x-intercept is $(6,0)$.

## 15. Standard form and intercepts

A line can also be written in **standard form** as

$$
Ax+By=C,
$$

where $A$, $B$, and $C$ are constants and $A$ and $B$ are not both zero. If $B\ne0$, solving for y gives slope $-\frac AB$. If $B=0$, the equation represents a vertical line. If $A=0$, it represents a horizontal line (provided $B\ne0$).

An **x-intercept** occurs where $y=0$; a **y-intercept** occurs where $x=0$. To find them, set the other coordinate equal to zero and solve.

<img src="figures/figure_09_11_standard_form_intercepts.svg" />

*Figure 9.11. The intercepts of a line are the points where it crosses the coordinate axes.*

### Example 17 — Find intercepts and slope

For $3x+2y=12$, find both intercepts and the slope.

**Solution.** Set $y=0$ to get $3x=12$, so the x-intercept is $(4,0)$. Set $x=0$ to get $2y=12$, so the y-intercept is $(0,6)$. Solving for y gives $y=-\frac32x+6$, so the slope is $-\frac32$.

## 16. Graphing a line from its equation

A line may be graphed from its intercepts, from a point and slope, or from a table of values. Choose points that are easy to calculate and sufficiently separated to make the direction clear. Two distinct points determine exactly one line.

For a line in slope-intercept form, plot $(0,b)$ first and use the slope as rise over run. For standard form, the intercepts are often convenient. Check a third point by substitution when accuracy matters.

### Example 18 — Graph from standard form

Describe how to graph $2x+3y=12$ using intercepts.

**Solution.** The x-intercept is $(6,0)$, found by setting $y=0$. The y-intercept is $(0,4)$, found by setting $x=0$. Plot the two points and draw the straight line through them.

## 17. Equations of lines from given information

To write a line equation, first identify the slope and one point. If two points are given, calculate the slope and then use point-slope form. Simplify to the requested form only after the equation is correct.

Horizontal and vertical lines are best written directly as $y=c$ and $x=c$. Do not try to force a vertical line into $y=mx+b$; it has no finite slope.

### Example 19 — Find an equation through two points

Find an equation of the line through $A(-1,4)$ and $B(3,-4)$.

**Solution.** The slope is

$$
m=\frac{-4-4}{3-(-1)}=-2.
$$

Using $A(-1,4)$ in point-slope form gives $y-4=-2(x+1)$, or $y=-2x+2$.

### Example 20 — Write horizontal and vertical equations

Write the equations of the horizontal line through $(4,-2)$ and the vertical line through $(-3,5)$.

**Solution.** The horizontal line keeps y fixed, so its equation is $y=-2$. The vertical line keeps x fixed, so its equation is $x=-3$.

## 18. Intersections of lines and systems of equations

The intersection of two nonparallel lines is the point that satisfies both line equations. Finding it is the same as solving the corresponding system of two linear equations. Parallel distinct lines have no intersection; coincident lines share every point.

### Example 21 — Find an intersection

Find the intersection of $y=2x+1$ and $y=-x+7$.

**Solution.** At the intersection the y-values are equal:

$$
2x+1=-x+7\quad\Rightarrow\quad 3x=6\quad\Rightarrow\quad x=2.
$$

Then $y=2(2)+1=5$. The lines intersect at $(2,5)$.

### Example 22 — Interpret parallel equations

Do the lines $3x-y=4$ and $6x-2y=10$ intersect?

**Solution.** Rewrite them as $y=3x-4$ and $y=3x-5$. Their slopes are both $3$, but their y-intercepts differ. They are distinct parallel lines, so they do not intersect.

## 19. Coordinate proofs: a strategy

A **coordinate proof** uses coordinates, algebra, and previously established formulas to prove a geometric statement. A useful strategy is:

1. Choose axes and coordinates that simplify the figure without changing the property being studied.
2. Label every point and state the relationships represented by the coordinates.
3. Select a tool: distance for congruent lengths, midpoint for segment bisection, and slope for parallel or perpendicular lines.
4. Carry out the calculations with exact values.
5. State explicitly how the calculations establish the required conclusion.

A diagram is a guide, not a proof. Coordinates should encode only facts that are given or that follow from a justified placement. For example, placing one side of a rectangle on the x-axis is valid when the coordinate system is chosen to represent a known side; it is not valid to assume a side is horizontal merely because a sketch looks that way.

### Example 23 — Prove that a segment is bisected

The endpoints of a segment are $A(-2,1)$ and $B(6,5)$. Show that $M(2,3)$ is its midpoint.

**Solution.** The midpoint of $AB$ is

$$
\left(\frac{-2+6}{2},\frac{1+5}{2}\right)=(2,3).
$$

This equals the coordinates of $M$, so $M$ bisects $AB$.

## 20. Classifying triangles with coordinates

The distance formula can compare side lengths, while slope can identify perpendicular sides. These tools can classify a triangle by its sides and angles.

For a triangle with vertices $A$, $B$, and $C$:

- three equal side lengths identify an equilateral triangle;
- exactly two equal side lengths identify an isosceles triangle;
- three different side lengths identify a scalene triangle;
- a pair of perpendicular sides establishes a right angle.

When using the Pythagorean theorem to test a right triangle, compare the square of the longest side with the sum of the squares of the other two sides. Do not rely on the visual appearance of the plotted triangle.

### Example 24 — Classify a triangle by its side lengths

Classify the triangle with vertices $A(0,0)$, $B(6,0)$, and $C(3,4)$.

**Solution.** The side lengths are

$$
AB=6,\quad AC=\sqrt{3^2+4^2}=5,\quad BC=\sqrt{(-3)^2+4^2}=5.
$$

Exactly two sides are equal, so the triangle is isosceles. Since $5^2+5^2\ne6^2$, it is not a right triangle.

## 21. Coordinate proofs for quadrilaterals

Slope and midpoint calculations are especially useful for quadrilaterals. Equal slopes establish parallelism; negative-reciprocal slopes (or a horizontal–vertical pair) establish perpendicularity. Equal diagonal midpoints show that the diagonals bisect each other, which is a test for a parallelogram.

<img src="figures/figure_09_12_coordinate_proof_quadrilateral.svg" />

*Figure 9.12. Matching diagonal midpoints and equal slopes of opposite sides establish a parallelogram in the illustrated coordinate model.*

A proof should name the property used. For example, if both pairs of opposite sides are parallel, the quadrilateral is a parallelogram. If a parallelogram has one right angle, it is a rectangle. If all four sides are congruent, it is a rhombus. More than one test may be used, but the calculations must support the specific conclusion.

### Example 25 — Prove a quadrilateral is a parallelogram

The vertices, in order, are $A(-1,1)$, $B(5,1)$, $C(7,4)$, and $D(1,4)$. Prove that $ABCD$ is a parallelogram.

**Solution.** The slopes of the opposite sides are

$$
m_{AB}=0,\quad m_{CD}=0,\quad m_{BC}=\frac{4-1}{7-5}=\frac32,\quad m_{AD}=\frac{4-1}{1-(-1)}=\frac32.
$$

Thus $AB\parallel CD$ and $BC\parallel AD$. Both pairs of opposite sides are parallel, so $ABCD$ is a parallelogram. As a check, the diagonals have the same midpoint:

$$
M_{AC}=M_{BD}=(3,\tfrac52).
$$

## 22. Common errors and careful reasoning

- **Reversing ordered pairs:** $(x,y)$ means horizontal coordinate first, vertical coordinate second.
- **Assigning axis points to quadrants:** a point on an axis is in no quadrant.
- **Using a signed difference as a length:** use absolute value for horizontal or vertical distance.
- **Forgetting to square both coordinate changes:** the distance formula uses $(x_2-x_1)^2+(y_2-y_1)^2$.
- **Averaging only one coordinate:** the midpoint formula averages x-coordinates and y-coordinates separately.
- **Reversing only half of the slope formula:** use the same point order in numerator and denominator.
- **Calling a vertical slope zero:** horizontal lines have slope zero; vertical lines have undefined slope.
- **Using the same slope to claim perpendicularity:** equal slopes indicate parallel lines (or the same line), not perpendicular lines.
- **Using negative reciprocals without the special cases:** horizontal and vertical lines are perpendicular, but a vertical slope is undefined.
- **Confusing point-slope coordinates:** substitute the known point into $y-y_1=m(x-x_1)$ with parentheses around negative coordinates.
- **Reading the wrong intercept:** the x-intercept has $y=0$; the y-intercept has $x=0$.
- **Treating a sketch as proof:** use exact coordinates and calculations to establish the required relationship.
- **Rounding too early:** retain exact values such as $\sqrt{13}$ until a decimal approximation is requested.

## 23. Exercises

Show the formula or theorem used. Give exact answers unless a decimal approximation is requested, and include units in measurement problems.

### A. The coordinate plane

1. State the quadrant containing $(-4,3)$.
2. On which axis does $(0,-5)$ lie?
3. A point is five units right and two units below the origin. Write its ordered pair.
4. State the quadrant containing $(3,-2)$.

### B. Distance and midpoint

5. Find the distance between $P(-3,4)$ and $Q(5,4)$.
6. Find the distance between $R(2,-6)$ and $S(2,3)$.
7. Find the distance between $(1,2)$ and $(4,6)$.
8. Find the distance between $(-2,-1)$ and $(4,7)$.
9. Find the midpoint of the segment joining $(2,4)$ and $(8,10)$.
10. Find the midpoint of the segment joining $(-5,3)$ and $(1,-7)$.
11. The midpoint of $AB$ is $M(5,3)$ and $A(2,-1)$. Find $B$.
12. Find the length and midpoint of the segment with endpoints $(-4,2)$ and $(6,2)$.

### C. Slope and line relationships

13. Find the slope through $(1,1)$ and $(5,9)$.
14. Find the slope through $(-3,7)$ and $(1,-1)$.
15. State the slope of a horizontal line.
16. State the slope of a vertical line.
17. A line is parallel to $y=-3x+5$. State its slope.
18. Find the slope of a line perpendicular to a line with slope $\frac25$.
19. Determine whether $(0,1)$, $(2,5)$, and $(4,9)$ are collinear.
20. Find the slope through $(-1,4)$ and $(3,2)$.

### D. Equations and coordinate proofs

21. Write an equation in point-slope form for the line with slope $3$ through $(2,-1)$.
22. Does the point $(0,7)$ lie on $y=2x+7$? Justify by substitution.
23. Write the slope-intercept equation of the line with slope $\frac12$ and y-intercept $-4$.
24. Find the x- and y-intercepts of $3x+2y=12$.
25. Find an equation of the line through $(1,2)$ and $(5,10)$.
26. Find the intersection of $y=2x+1$ and $y=-x+7$.
27. Find an equation of the line parallel to $y=4x-3$ through $(-1,2)$.
28. Find an equation of the line perpendicular to $y=-\frac13x+2$ through $(3,1)$.
29. Write the equation of the horizontal line through $(4,-2)$.
30. Classify the triangle with vertices $(0,0)$, $(4,0)$, and $(0,3)$ by its sides and angles.
31. Show that the triangle with vertices $(-2,0)$, $(2,0)$, and $(0,3)$ is isosceles.
32. The vertices of a quadrilateral are $(0,0)$, $(4,0)$, $(4,3)$, and $(0,3)$ in order. Classify it and find the midpoint of each diagonal.
33. The diagonals of quadrilateral $ABCD$ have endpoints $A(-2,1)$, $C(4,0)$, $B(4,3)$, and $D(-2,-2)$. Show that they bisect each other, and state what this proves.
34. Determine whether $(3,1)$ lies on the line $2x-y=5$.
35. A line through $(2,1)$ and $(6,k)$ is parallel to a line of slope $3$. Find $k$.
36. Explain why a horizontal line and a vertical line are perpendicular even though the slope-product test cannot be applied as a product of two finite numbers.

## 24. Selected answers

1. Quadrant II.
2. The negative y-axis.
3. $(5,-2)$.
4. Quadrant IV.
5. $8$ units.
6. $9$ units.
7. $\sqrt{3^2+4^2}=5$ units.
8. $\sqrt{6^2+8^2}=10$ units.
9. $(5,7)$.
10. $(-2,-2)$.
11. $B=(8,7)$.
12. Length $10$ units; midpoint $(1,2)$.
13. $2$.
14. $-2$.
15. $0$.
16. Undefined.
17. $-3$.
18. $-\frac52$.
19. Yes; both slopes from $(0,1)$ are $2$.
20. $-\frac12$.
21. $y+1=3(x-2)$.
22. Yes: substituting $(0,7)$ gives $7=2(0)+7$.
23. $y=\frac12x-4$.
24. x-intercept $(4,0)$; y-intercept $(0,6)$.
25. $y=2x$.
26. $(2,5)$.
27. $y=4x+6$.
28. $y=3x-8$.
29. $y=-2$.
30. Right scalene triangle; its side lengths are $3$, $4$, and $5$.
31. The two slanted sides both have length $\sqrt{13}$, so the triangle is isosceles.
32. A rectangle; both diagonals have midpoint $(2,\frac32)$.
33. Both diagonal midpoints are $(1,\frac12)$; the diagonals bisect each other, so $ABCD$ is a parallelogram.
34. Yes: $2(3)-1=5$.
35. $k=13$.
36. A horizontal line is parallel to the x-axis and a vertical line is parallel to the y-axis. The coordinate axes are perpendicular, so every horizontal line is perpendicular to every vertical line.

## 25. Chapter summary

- A point is represented by $(x,y)$, with horizontal position first and vertical position second.
- The distance formula follows from the Pythagorean theorem: $PQ=\sqrt{(x_2-x_1)^2+(y_2-y_1)^2}$.
- The midpoint is the average of the endpoint coordinates: $M=(\frac{x_1+x_2}{2},\frac{y_1+y_2}{2})$.
- Slope is vertical change divided by horizontal change. Horizontal lines have slope $0$; vertical lines have undefined slope.
- Distinct nonvertical parallel lines have equal slopes. Nonvertical perpendicular lines have negative-reciprocal slopes; horizontal and vertical lines are also perpendicular.
- Point-slope form is $y-y_1=m(x-x_1)$; slope-intercept form is $y=mx+b$; standard form is $Ax+By=C$.
- Intercepts are found by setting the other coordinate equal to zero. Intersections of lines are solutions of systems of linear equations.
- Coordinate proofs use distance, midpoint, and slope calculations to establish congruence, bisection, parallelism, perpendicularity, and classifications.

## Further study

Chapter 10 develops geometric transformations and symmetry: translations, rotations, reflections, dilations, compositions, and invariant properties. Coordinate methods from this chapter will help describe transformations precisely.
