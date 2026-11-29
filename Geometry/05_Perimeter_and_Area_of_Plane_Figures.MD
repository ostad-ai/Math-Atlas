# Geometry 05 — Perimeter and Area of Plane Figures

## 1. Introduction

Geometry 04 developed the properties of polygons and quadrilaterals. This chapter turns those properties into measurements. **Perimeter** measures the distance around a plane figure; **area** measures the amount of two-dimensional region enclosed by its boundary. These quantities answer different questions and use different units.

The chapter focuses on polygonal plane figures. Circle measurements are developed in Chapter 08, similarity is treated fully in Chapter 06, and surface area and volume belong to the later solid-geometry chapter.

### Learning objectives

By the end of this chapter, you should be able to:

- distinguish perimeter from area and select the correct unit for each;
- calculate the perimeter of polygons and common quadrilaterals;
- derive and use area formulas for rectangles, squares, parallelograms, triangles, trapezoids, rhombi, and kites;
- use the apothem to find the area of a regular polygon;
- decompose or subtract regions to find the area of composite figures;
- determine missing dimensions from perimeter or area information;
- convert length and area units correctly;
- interpret a scale drawing and explain how perimeter and area change under a uniform scale factor.

### Prerequisites and notation

You should know the properties of triangles and quadrilaterals, basic algebra, and multiplication of positive quantities. Unless stated otherwise, dimensions are positive, figures are plane figures, and area formulas apply to the indicated non-overlapping regions.

In a rectangle, let $l$ denote length and $w$ width. In a parallelogram, $b$ is a base and $h$ is its perpendicular height. In a triangle, $b$ and $h$ similarly denote a chosen base and its perpendicular height. For a trapezoid, $b_1$ and $b_2$ denote the lengths of the parallel bases.

## 2. Perimeter and area are different measurements

The **perimeter** of a polygon is the sum of the lengths of its boundary sides. It measures a one-dimensional distance and is expressed in linear units such as millimeters, centimeters, meters, or kilometers.

The **area** of a plane figure is the measure of the region enclosed by its boundary. It is expressed in square units such as $\text{cm}^2$ or $\text{m}^2$.

A fence around a garden is related to perimeter. The amount of grass covering the garden is related to area. A larger perimeter does not automatically mean a larger area; the shape matters.

<img src="figures/figure_05_1_perimeter_boundary.svg" />

*Figure 5.1. Perimeter follows the outside boundary of a polygon; it is not a measurement of the shaded interior.*

### Example 1 — Find a polygon's perimeter

A quadrilateral has side lengths 7 cm, 9 cm, 6 cm, and 8 cm. Find its perimeter.

**Solution.** Add the four boundary lengths:

$$
P=7+9+6+8=30.
$$

The perimeter is $30$ cm.

## 3. Perimeter formulas for rectangles and squares

For a rectangle with length $l$ and width $w$, opposite sides are equal. Its perimeter is

$$
P=l+w+l+w=2l+2w=2(l+w).
$$

For a square with side length $s$, all four sides are equal, so

$$
P=4s.
$$

These formulas are shortcuts for adding the boundary sides; they do not measure area.

### Example 2 — Perimeter of a rectangle

A rectangular room is 8.5 m long and 4 m wide. Find the perimeter.

**Solution.** Use the rectangle formula:

$$
P=2(l+w)=2(8.5+4)=2(12.5)=25.
$$

The perimeter is $25$ m.

### Example 3 — Recover a square's side length

A square has perimeter 52 cm. Find its side length.

**Solution.** Since $P=4s$,

$$
s=\frac{52}{4}=13.
$$

Each side is $13$ cm.

## 4. Perimeter of other polygons and quadrilaterals

For any polygon, add the lengths of all its sides. Special names do not change the basic definition.

A parallelogram with adjacent side lengths $a$ and $b$ has

$$
P=2a+2b=2(a+b).
$$

A rhombus with side length $s$ has $P=4s$. A kite with two pairs of adjacent side lengths $a$ and $b$ has $P=2a+2b$. For a trapezoid, add both bases and both legs; there is no single perimeter formula based only on the bases and height.

The perimeter follows the outside boundary. A segment shared by two joined regions is an interior boundary and must not be counted as part of the perimeter of the combined figure.

### Example 4 — Perimeter of a parallelogram

A parallelogram has adjacent side lengths 11 cm and 7 cm. Find its perimeter.

**Solution.**

$$
P=2(11+7)=36.
$$

The perimeter is $36$ cm.

### Example 5 — Perimeter of a regular polygon

A regular hexagon has side length 4.5 cm. Find its perimeter.

**Solution.** A hexagon has six equal sides:

$$
P=6\cdot4.5=27.
$$

The perimeter is $27$ cm.

## 5. Perimeter of composite figures

A **composite figure** is formed by joining or removing simpler figures. To find its perimeter, trace only the exposed outside boundary. Do not include a shared edge inside the composite figure.

A reliable method is to mark the outside boundary in order, identify every exposed segment, and add those lengths. If a missing boundary length is needed, use the known total dimensions to determine it before adding.

<img src="figures/figure_05_2_composite_perimeter.svg" />

*Figure 5.2. When two rectangles are joined, their shared edge is inside the composite figure and is not part of its perimeter.*

### Example 6 — Perimeter of an L-shaped region

An L-shaped figure is made from a $10$ cm by $7$ cm rectangle by removing a $4$ cm by $3$ cm rectangle at one corner. Find the perimeter of the remaining L-shape.

**Solution.** The removed rectangle touches two outer sides at the corner. The new boundary adds lengths 4 cm and 3 cm, while the removed outer portions had exactly those same lengths. Therefore the perimeter is unchanged from the original rectangle:

$$
P=2(10+7)=34.
$$

The L-shape has perimeter $34$ cm. This result relies on removing a corner rectangle; removing a hole from the interior would give a different perimeter.

## 6. Area and square units

Area can be understood by covering a region with unit squares without gaps or overlaps. A square with side length 1 cm has area $1\text{ cm}^2$. A rectangle 6 units long and 4 units wide contains 24 unit squares, so its area is 24 square units.

If lengths are measured in centimeters, the product of two lengths is measured in square centimeters. Thus $6\text{ cm}\cdot4\text{ cm}=24\text{ cm}^2$, not $24\text{ cm}$.

<img src="figures/figure_05_3_square_units.svg" />

*Figure 5.3. A 6-by-4 rectangle is covered by 24 unit squares, so its area is 24 square units.*

## 7. Area of a rectangle and a square

A rectangle with length $l$ and width $w$ contains $l$ units along each row and $w$ rows. Its area is

$$
A=lw.
$$

A square is a rectangle whose length and width are both $s$, so

$$
A=s^2.
$$

The side lengths must use the same linear unit before multiplication.

<img src="figures/figure_05_4_rectangle_area.svg" />

*Figure 5.4. The area of a rectangle is the product of its length and width.*

### Example 7 — Area of a rectangle

A floor is 9 m long and 6 m wide. Find its area.

**Solution.**

$$
A=lw=9\cdot6=54.
$$

The area is $54\text{ m}^2$.

### Example 8 — Area of a square

A square tile has side length 14 cm. Find its area.

**Solution.**

$$
A=s^2=14^2=196.
$$

The area is $196\text{ cm}^2$.

## 8. Area of a parallelogram

The area of a parallelogram is the product of a base and its **perpendicular height**:

$$
A=bh.
$$

The height is the shortest perpendicular distance between the parallel base lines. It is not generally the length of a slanted side. A parallelogram can be cut along a height and rearranged into a rectangle with the same base and height, which explains the formula.

<img src="figures/figure_05_5_parallelogram_area.svg" />

*Figure 5.5. The perpendicular height, not the slanted side, determines the area of a parallelogram.*

### Example 9 — Use the perpendicular height

A parallelogram has base 13 cm and perpendicular height 8 cm. Its slanted side is 10 cm. Find its area.

**Solution.** The area uses the base and perpendicular height:

$$
A=13\cdot8=104.
$$

The area is $104\text{ cm}^2$. The slanted side length is not used in this calculation.

## 9. Area of a triangle

A triangle with base $b$ and perpendicular height $h$ has area

$$
A=\frac{1}{2}bh.
$$

A triangle is half of a parallelogram with the same base and height. The height must meet the line containing the base at a right angle; it may fall inside or outside an obtuse triangle.

<img src="figures/figure_05_6_triangle_area.svg" />

*Figure 5.6. A triangle's area is half the product of a chosen base and its perpendicular height.*

### Example 10 — Find a triangle's area

A triangle has base 15 cm and perpendicular height 8 cm. Find its area.

**Solution.**

$$
A=\frac{1}{2}\cdot15\cdot8=60.
$$

The area is $60\text{ cm}^2$.

## 10. Area of a trapezoid

A trapezoid has one pair of parallel bases under the convention adopted in Chapter 04. If their lengths are $b_1$ and $b_2$, and their perpendicular separation is $h$, the area is

$$
A=\frac{1}{2}(b_1+b_2)h.
$$

The average of the two base lengths, $(b_1+b_2)/2$, is multiplied by the height. The height is perpendicular to both bases; it is not a leg unless a leg happens to be perpendicular to the bases.

One way to derive the formula is to join two congruent copies of the trapezoid to make a parallelogram with base $b_1+b_2$ and height $h$. One trapezoid is half of that parallelogram.

<img src="figures/figure_05_7_trapezoid_area.svg" />

*Figure 5.7. The trapezoid area uses the average of its parallel bases multiplied by the perpendicular height.*

### Example 11 — Area of a trapezoid

A trapezoid has parallel bases 8 cm and 14 cm and height 5 cm. Find its area.

**Solution.**

$$
A=\frac{1}{2}(8+14)\cdot5=55.
$$

The area is $55\text{ cm}^2$.

## 11. Area of a rhombus and a kite

For a rhombus or kite whose diagonals are perpendicular, the area is half the product of the diagonal lengths:

$$
A=\frac{1}{2}d_1d_2.
$$

A rhombus has perpendicular diagonals. A kite has perpendicular diagonals under the usual two-distinct-pairs configuration described in Chapter 04. The formula follows by dividing the quadrilateral into four right triangles around the diagonal intersection and adding their areas.

<img src="figures/figure_05_8_rhombus_kite_area.svg" />

*Figure 5.8. For a rhombus or a kite with perpendicular diagonals, area is half the product of the diagonal lengths.*

### Example 12 — Area of a rhombus

The diagonals of a rhombus are 10 cm and 24 cm. Find its area.

**Solution.**

$$
A=\frac{1}{2}\cdot10\cdot24=120.
$$

The area is $120\text{ cm}^2$.

### Example 13 — Area of a kite

A kite has perpendicular diagonals of lengths 9 cm and 16 cm. Find its area.

**Solution.**

$$
A=\frac{1}{2}\cdot9\cdot16=72.
$$

The area is $72\text{ cm}^2$.

## 12. Area of a regular polygon using its apothem

A regular polygon can be divided by segments from its center to its vertices into congruent isosceles triangles. The **apothem** $a$ is the perpendicular distance from the center to a side. Each triangle has height $a$, and the sum of all their bases is the polygon's perimeter $P$. Adding their areas gives

$$
A=\frac{1}{2}aP.
$$

This formula applies to a regular polygon. The apothem is not a side length or a radius to a vertex.

<img src="figures/figure_05_9_regular_polygon_apothem.svg" />

*Figure 5.9. The apothem is perpendicular to a side; the triangle areas add to one-half the apothem times the perimeter.*

### Example 14 — Area of a regular polygon

A regular hexagon has perimeter 48 cm and apothem 6.9 cm. Find its area.

**Solution.**

$$
A=\frac{1}{2}\cdot6.9\cdot48=165.6.
$$

The area is $165.6\text{ cm}^2$.

## 13. Composite areas by decomposition

A composite region can often be divided into non-overlapping rectangles, triangles, or other familiar shapes. Find each simple area and add them. The pieces must cover the required region exactly once.

A useful strategy is to draw a partition line, label each piece with its own base and height, and write a sum before substituting numbers. This prevents accidentally adding overlapping regions.

<img src="figures/figure_05_10_composite_decomposition.svg" />

*Figure 5.10. An L-shaped region can be split into two non-overlapping rectangles.*

### Example 15 — Decompose an L-shaped region

An L-shaped floor consists of a $5\text{ m}$ by $8\text{ m}$ rectangle and a $7\text{ m}$ by $3\text{ m}$ rectangle joined along an edge, with no overlap. Find the total area.

**Solution.** Add the two non-overlapping rectangle areas:

$$
A=5\cdot8+7\cdot3=40+21=61.
$$

The total area is $61\text{ m}^2$.

## 14. Composite areas by subtraction

Sometimes it is easier to calculate a large containing region and subtract a missing part. If a smaller rectangle is removed from the interior of a larger rectangle, the remaining area is the outer area minus the inner area.

$$
A_{\mathrm{remaining}}=A_{\mathrm{outer}}-A_{\mathrm{removed}}.
$$

The removed region must be fully inside the outer region, and the two areas must be measured in the same units.

<img src="figures/figure_05_11_area_by_subtraction.svg" />

*Figure 5.11. The area of a rectangular frame-like region is the outer rectangle's area minus the inner rectangle's area.*

### Example 16 — Area of a rectangular frame

A rectangular board is 15 cm by 10 cm. A centered rectangular opening is 4 cm by 3 cm. Find the remaining board area.

**Solution.**

$$
A=15\cdot10-4\cdot3=150-12=138.
$$

The remaining area is $138\text{ cm}^2$.

## 15. Finding missing dimensions from area

Area formulas can be rearranged to find a missing side, base, height, or apothem. Isolate the unknown quantity and keep track of units.

For example, if a rectangle has area $A$ and known width $w$, then

$$
l=\frac{A}{w}.
$$

If a triangle has area $A$ and known base $b$, then

$$
h=\frac{2A}{b}.
$$

These relationships assume the known dimensions are positive and measured in compatible units.

### Example 17 — Find a rectangle's width

A rectangle has area $96\text{ cm}^2$ and length 12 cm. Find its width.

**Solution.**

$$
w=\frac{A}{l}=\frac{96}{12}=8.
$$

The width is $8$ cm.

### Example 18 — Find a triangle's height

A triangle has area $84\text{ m}^2$ and base 14 m. Find its perpendicular height.

**Solution.**

$$
h=\frac{2A}{b}=\frac{2\cdot84}{14}=12.
$$

The height is $12$ m.

## 16. Algebraic measurement problems

When a dimension is unknown, represent it with a variable and translate the geometric information into an equation. Solve the equation, reject values that contradict positive lengths, and check the result in the original measurement statement.

### Example 19 — A rectangle with algebraic dimensions

A rectangle has width $x$ cm and length $(x+4)$ cm. Its area is $96\text{ cm}^2$. Find its dimensions.

**Solution.** The area equation is

$$
x(x+4)=96.
$$

Thus $x^2+4x-96=0$, so

$$
(x+12)(x-8)=0.
$$

The solutions are $x=-12$ and $x=8$. A length cannot be negative, so $x=8$. The width is 8 cm and the length is 12 cm.

### Example 20 — A perimeter equation

A rectangle has length 3 cm more than its width. Its perimeter is 30 cm. Find its dimensions.

**Solution.** Let the width be $w$ cm and the length be $(w+3)$ cm. Then

$$
2(w+w+3)=30.
$$

So $4w+6=30$, giving $w=6$. The length is 9 cm.

### Example 21 — Compare two possible designs

A rectangular enclosure has a fixed perimeter of 40 m. If its width is 6 m, find its length and area.

**Solution.** From $2(l+w)=40$, we get $l+w=20$, so $l=14$. Its area is

$$
A=14\cdot6=84.
$$

The length is 14 m and the area is $84\text{ m}^2$.

## 17. Units and unit conversions

Length units and area units convert differently. If $1\text{ m}=100\text{ cm}$, then

$$
1\text{ m}^2=100\text{ cm}\cdot100\text{ cm}=10{,}000\text{ cm}^2.
$$

The conversion factor is squared because area is a product of two lengths. Similarly:

- $1\text{ km}=1{,}000\text{ m}$, so $1\text{ km}^2=1{,}000{,}000\text{ m}^2$;
- $1\text{ m}^2=10{,}000\text{ cm}^2$;
- $1\text{ cm}^2=100\text{ mm}^2$.

Convert all dimensions to a compatible unit before using a formula. For example, do not multiply a length in meters by a width in centimeters without first converting one of them.

### Example 22 — Convert square meters to square centimeters

Convert $2.4\text{ m}^2$ to square centimeters.

**Solution.** Since $1\text{ m}^2=10{,}000\text{ cm}^2$,

$$
2.4\cdot10{,}000=24{,}000.
$$

Therefore $2.4\text{ m}^2=24{,}000\text{ cm}^2$.

### Example 23 — Convert square centimeters to square meters

Convert $350{,}000\text{ cm}^2$ to square meters.

**Solution.** Divide by 10,000:

$$
350{,}000\div10{,}000=35.
$$

Therefore the area is $35\text{ m}^2$.

## 18. Scale drawings and uniform scale factors

A scale drawing represents a real object with a constant ratio between drawing lengths and actual lengths. A scale of $1:100$ means one unit on the drawing represents 100 of the same units in reality.

If every length is multiplied by a positive scale factor $k$, then every perimeter is multiplied by $k$, while every area is multiplied by $k^2$. Area changes by the square of the length scale because it depends on two dimensions.

For example, if a shape is enlarged by a factor of 3, its perimeter becomes 3 times as large and its area becomes 9 times as large. The formal theory of similar figures and proofs of these scale relationships is developed in Chapter 06.

<img src="figures/figure_05_12_scale_length_area.svg" />

*Figure 5.12. Doubling every length doubles the perimeter but multiplies the area by four.*

### Example 24 — Interpret a scale drawing

A floor plan uses a scale of $1:100$. A room is shown as 6 cm by 4 cm. Find the actual dimensions and actual area.

**Solution.** Each drawing centimeter represents 100 actual centimeters, or 1 meter. Thus the room is 6 m by 4 m. Its actual area is

$$
A=6\cdot4=24.
$$

The actual area is $24\text{ m}^2$.

### Example 25 — Compare perimeters and areas after enlargement

A shape is enlarged uniformly by a factor of 2.5. Its original perimeter is 18 cm and its original area is $12\text{ cm}^2$. Find the new perimeter and area.

**Solution.** Perimeter is multiplied by 2.5:

$$
P_{\mathrm{new}}=2.5\cdot18=45\text{ cm}.
$$

Area is multiplied by $2.5^2=6.25$:

$$
A_{\mathrm{new}}=6.25\cdot12=75\text{ cm}^2.
$$

## 19. Choosing a method for composite measurement

Before calculating, identify what the problem asks for.

- For **perimeter**, trace the exposed outer boundary and add its segment lengths.
- For **area**, divide the region into non-overlapping pieces and add, or subtract holes and cutouts from an enclosing region.
- For **unit conversion**, convert dimensions before multiplying.
- For **scale**, apply the linear factor to lengths and its square to areas.

A figure can have a complicated outline but still be manageable if it is decomposed carefully. A correct setup is often more important than fast arithmetic.

## 20. Common errors and how to avoid them

- **Confusing perimeter and area:** perimeter uses linear units; area uses square units.
- **Using a slanted side as a height:** height is perpendicular to the chosen base.
- **Forgetting the factor** $\frac{1}{2}$: triangle and diagonal-based rhombus/kite area formulas include it.
- **Using a leg as trapezoid height:** the height is the perpendicular distance between the bases.
- **Counting shared interior edges in a composite perimeter:** only the exposed outer boundary is included.
- **Adding overlapping areas:** decompose into non-overlapping pieces or subtract the overlap.
- **Converting area with a linear factor:** square the length conversion factor.
- **Applying the linear scale factor to area:** areas change by $k^2$, not $k$.
- **Keeping a negative algebraic dimension:** reject any solution that gives a nonpositive length.
- **Rounding too early:** keep exact values during the calculation and round only at the end when required.

## 21. Exercises

Show the formula or geometric reasoning used. Include units in every final measurement.

### A. Perimeter

1. A rectangle is 12 cm long and 5 cm wide. Find its perimeter.
2. A square has perimeter 76 m. Find its side length.
3. A pentagon has side lengths 4 cm, 6 cm, 5 cm, 7 cm, and 8 cm. Find its perimeter.
4. A parallelogram has adjacent sides 9 cm and 13 cm. Find its perimeter.
5. A regular octagon has side length 3.5 cm. Find its perimeter.
6. A rectangle has length $(x+2)$ cm and width $x$ cm. Its perimeter is 28 cm. Find $x$ and both dimensions.
7. Two rectangles are joined along a full 5 cm edge. Their outer dimensions are 8 cm by 5 cm and 6 cm by 5 cm. Find the perimeter of the combined $14\text{ cm}$ by $5\text{ cm}$ rectangle.

### B. Area of basic plane figures

8. Find the area of a rectangle 11 cm by 7 cm.
9. A square has side length 9.5 m. Find its area.
10. A parallelogram has base 16 cm and perpendicular height 7 cm. Find its area.
11. A triangle has base 18 m and perpendicular height 5 m. Find its area.
12. A trapezoid has parallel bases 9 cm and 15 cm and height 6 cm. Find its area.
13. A rhombus has diagonals 12 cm and 20 cm. Find its area.
14. A kite has perpendicular diagonals 8 m and 13 m. Find its area.
15. A regular polygon has perimeter 60 cm and apothem 7 cm. Find its area.

### C. Composite figures and missing dimensions

16. An L-shaped region is composed of two non-overlapping rectangles of dimensions $4\text{ m}\times9\text{ m}$ and $6\text{ m}\times3\text{ m}$. Find its area.
17. A $20\text{ cm}$ by $12\text{ cm}$ rectangle has a $5\text{ cm}$ by $4\text{ cm}$ rectangular opening. Find the remaining area.
18. A rectangle has area $144\text{ cm}^2$ and width 9 cm. Find its length.
19. A triangle has area $45\text{ m}^2$ and base 10 m. Find its perpendicular height.
20. A rhombus has area $84\text{ cm}^2$ and one diagonal 12 cm. Find the other diagonal.
21. A trapezoid has area $90\text{ cm}^2$, height 6 cm, and one base 12 cm. Find the other base.
22. A rectangle has length $(x+5)$ and width $x$. Its area is $84\text{ cm}^2$. Find its dimensions.
23. A rectangle has width 7 cm and perimeter 34 cm. Find its length and area.

### D. Units and scale

24. Convert $3.2\text{ m}^2$ to $\text{cm}^2$.
25. Convert $48{,}000\text{ cm}^2$ to $\text{m}^2$.
26. Convert $6.5\text{ cm}^2$ to $\text{mm}^2$.
27. On a scale drawing of $1:50$, a wall is 8 cm long. Find its actual length in meters.
28. A shape is enlarged by a factor of 4. Its original perimeter is 13 cm and its area is $5\text{ cm}^2$. Find the new perimeter and area.
29. A rectangle on a plan is 3 cm by 2.5 cm at a scale of $1:200$. Find its actual dimensions in meters and its actual area.
30. Explain why doubling all side lengths of a rectangle multiplies its area by 4 rather than by 2.

### E. Reasoning and applications

31. Can two rectangles have the same perimeter but different areas? Give an example.
32. Can two figures have the same area but different perimeters? Explain with an example.
33. Explain why the height of a parallelogram must be perpendicular to its base when using $A=bh$.
34. A gardener has 40 m of fencing for a rectangular garden. If one side is 6 m, find the other side and the area.
35. A composite floor plan is made from non-overlapping rectangles. Describe how to calculate its area and how to calculate the perimeter without counting shared interior edges.
36. A drawing is enlarged by a factor of 3. A student says both perimeter and area become 3 times as large. Identify and correct the error.

## 22. Selected answers

1. $34\text{ cm}$.
2. $19\text{ m}$.
3. $30\text{ cm}$.
4. $44\text{ cm}$.
5. $28\text{ cm}$.
6. $x=6$; dimensions $8\text{ cm}$ by $6\text{ cm}$.
7. $38\text{ cm}$.
8. $77\text{ cm}^2$.
9. $90.25\text{ m}^2$.
10. $112\text{ cm}^2$.
11. $45\text{ m}^2$.
12. $72\text{ cm}^2$.
13. $120\text{ cm}^2$.
14. $52\text{ m}^2$.
15. $210\text{ cm}^2$.
16. $54\text{ m}^2$.
17. $220\text{ cm}^2$.
18. $16\text{ cm}$.
19. $9\text{ m}$.
20. $14\text{ cm}$.
21. $18\text{ cm}$.
22. $x=7$; dimensions $12\text{ cm}$ by $7\text{ cm}$.
23. Length $10\text{ cm}$; area $70\text{ cm}^2$.
24. $32{,}000\text{ cm}^2$.
25. $4.8\text{ m}^2$.
26. $650\text{ mm}^2$.
27. $4\text{ m}$.
28. Perimeter $52\text{ cm}$; area $80\text{ cm}^2$.
29. $6\text{ m}$ by $5\text{ m}$; area $30\text{ m}^2$.
30. Each dimension doubles, so the product is multiplied by $2\cdot2=4$.
31. Yes. For example, $1\text{ cm}\times9\text{ cm}$ and $5\text{ cm}\times5\text{ cm}$ both have perimeter 20 cm but areas $9\text{ cm}^2$ and $25\text{ cm}^2$.
32. Yes. For example, a $2\text{ cm}\times8\text{ cm}$ rectangle and a $4\text{ cm}\times4\text{ cm}$ square both have area $16\text{ cm}^2$, but perimeters 20 cm and 16 cm.
33. The perpendicular height is the distance between the parallel base lines; a slanted side is longer in general and does not give the correct base-height product.
34. The other side is $14\text{ m}$; the area is $84\text{ m}^2$.
35. Add the areas of the non-overlapping rectangles. For perimeter, trace only the exposed outside boundary and omit all shared interior edges.
36. Perimeter is multiplied by 3, but area is multiplied by $3^2=9$.

## 23. Chapter summary

- Perimeter is the total length of a polygon's exposed boundary; area measures its enclosed two-dimensional region.
- Perimeter uses linear units, while area uses square units.
- Rectangle area is $lw$, square area is $s^2$, parallelogram area is $bh$, and triangle area is $\frac{1}{2}bh$.
- Trapezoid area is $\frac{1}{2}(b_1+b_2)h$; rhombus and kite area with perpendicular diagonals is $\frac{1}{2}d_1d_2$.
- A regular polygon's area is $\frac{1}{2}aP$, where $a$ is the apothem and $P$ the perimeter.
- Composite areas are found by adding non-overlapping pieces or subtracting cutouts.
- Composite perimeters include only exposed boundary segments.
- Area-unit conversions square the corresponding length conversion factor.
- Under a uniform scale factor $k$, lengths and perimeters scale by $k$, while areas scale by $k^2$.

## Further study

Chapter 06 develops similarity and scale in greater depth. It will justify why corresponding lengths share one scale factor and why corresponding areas share its square.
