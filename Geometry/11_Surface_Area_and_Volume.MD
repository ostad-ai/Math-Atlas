# Chapter 11 — Surface Area and Volume

Three-dimensional geometry extends familiar ideas about perimeter and area to solids. Surface area measures the two-dimensional covering of a solid; volume measures the three-dimensional space it occupies. The formulas depend on the solid's structure, its base dimensions, and the distinction between vertical height and slant height.

This chapter uses Euclidean solids and exact values of $\pi$ unless a decimal approximation is requested. Diagrams are schematic and are not assumed to be drawn to scale. Unless stated otherwise, solids are closed, right solids with positive dimensions.

## 1. Prerequisites, learning objectives, and notation

You should know area and perimeter formulas for common plane figures, the Pythagorean theorem, ratios, unit conversions, and the meaning of square and cubic units.

By the end of this chapter, you should be able to:

- identify faces, edges, vertices, bases, and heights of common solids;
- interpret and use nets to calculate surface area;
- calculate lateral and total surface area of prisms, cylinders, regular pyramids, cones, spheres, and hemispheres;
- distinguish vertical height from slant height;
- calculate volumes of prisms, cylinders, pyramids, cones, spheres, and hemispheres;
- find volumes and exposed surface areas of composite solids;
- solve for missing dimensions and convert between square and cubic units;
- use dimensional reasoning to check whether a formula and answer are plausible.

In this chapter, $B$ denotes the area of a base, $P$ denotes the perimeter of a base, $h$ denotes perpendicular (vertical) height, and $\ell$ denotes slant height when a slanted face or generator is involved. The symbol $r$ denotes a radius. Surface areas use square units; volumes use cubic units.

## 2. Solids and their parts

A **solid** is a three-dimensional geometric object that occupies space. A flat (plane) figure is two-dimensional: it has length and width but no thickness. A solid extends into a third dimension and has length, width, and height.

Some solids are **polyhedra**: they are bounded entirely by flat polygonal faces. For a polyhedron, a **face** is a flat polygonal surface; an **edge** is a segment where two faces meet; and a **vertex** is a point where edges meet.

Other solids have at least one curved surface. A sphere has a curved surface all around; a cylinder has two flat circular faces and one curved surface; a cone has one flat circular face and one curved surface.

<img src="figures/figure_11_1_solid_parts.svg" />

*Figure 11.1. Flat figures are two-dimensional; solids extend into three dimensions. A polyhedron has flat faces, edges, and vertices, while a sphere has a curved surface.*

## 3. Prisms and pyramids

A **prism** has two congruent, parallel polygonal bases. Its lateral faces join corresponding sides of the bases. A **right prism** has lateral edges perpendicular to the base planes; its lateral faces are rectangles. A **pyramid** has one polygonal base and triangular lateral faces that meet at a common apex.

<img src="figures/figure_11_2_prisms_and_pyramids.svg" />

*Figure 11.2. A prism has two congruent, parallel polygonal bases joined by lateral faces; a pyramid has one polygonal base and triangular lateral faces meeting at an apex. Dashed edges indicate hidden edges.*

A **regular pyramid** has a regular polygon as its base and an apex directly above the base's center. In a right circular cylinder, the bases are congruent circles. A **right circular cone** has a circular base and an apex directly above the center of the base.

For a prism or cylinder, a **base** is one of the two parallel, congruent end regions. A pyramid or cone has one base. The **height** of a prism or cylinder is the perpendicular distance between its bases; the height of a pyramid or cone is the perpendicular distance from its apex to the base plane. Height is measured at a right angle to the base plane, not along a slanted edge.

The formulas in this chapter for prism lateral area use **right prisms**. The regular-pyramid formulas use a regular base and a centered apex, so all triangular faces have the same slant height.

### Example 1 — Identify parts of a prism

A rectangular prism has dimensions $8$ cm by $5$ cm by $3$ cm. Identify its two bases if the $8$ cm by $5$ cm faces are chosen as bases, and state its height.

**Solution.** The two congruent parallel $8$ cm by $5$ cm rectangles are the bases. The perpendicular distance between them is $3$ cm, so $h=3$ cm. A different pair of opposite faces could be chosen as bases, but the choice must be used consistently.

### Example 2 — Classify solids

A solid has two parallel congruent pentagonal bases joined by five rectangular faces. What is it? A second solid has one square base and four triangular faces meeting at one point. What is it?

**Solution.** The first is a pentagonal prism. The second is a square pyramid.

## 4. Nets and surface area

A **net** is a flat arrangement of all the faces or surfaces of a solid that can be folded to form the solid without gaps or overlaps. The **surface area** is the sum of the areas of all exterior faces or curved surfaces. A net makes the pieces visible so that each exterior region is counted once.

<img src="figures/figure_11_3_rectangular_prism_net.svg" />

*Figure 11.3. A rectangular-prism net contains two congruent copies of each pair of opposite faces.*

A net must represent the actual faces of the solid. Shared edges are folded together; they are not extra faces. For a closed solid, include every exterior face. For an open container, omit the missing face.

### Example 3 — Find surface area from a net

A rectangular prism has length $6$ cm, width $4$ cm, and height $3$ cm. Find its total surface area.

**Solution.** There are two faces of each size:

$$
SA=2(6\cdot4)+2(6\cdot3)+2(4\cdot3)=48+36+24=108\text{ cm}^2.
$$

## 5. Units for surface area and volume

Area is measured in square units, such as $\text{cm}^2$. Volume is measured in cubic units, such as $\text{cm}^3$. Unit conversion must square or cube the linear conversion factor.

For example, since $1\text{ m}=100\text{ cm}$,

$$
1\text{ m}^2=100^2\text{ cm}^2=10{,}000\text{ cm}^2,
\qquad
1\text{ m}^3=100^3\text{ cm}^3=1{,}000{,}000\text{ cm}^3.
$$

One litre is exactly one cubic decimetre: $1\text{ L}=1\text{ dm}^3=1000\text{ cm}^3$. A millilitre is one cubic centimetre.

### Example 4 — Convert a volume

Convert $2.4\text{ m}^3$ to cubic centimetres.

**Solution.** The linear conversion factor is $100$, so the cubic conversion factor is $100^3=1{,}000{,}000$:

$$
2.4\text{ m}^3=2.4\cdot1{,}000{,}000=2{,}400{,}000\text{ cm}^3.
$$

## 6. Lateral and total surface area of a right prism

The **lateral surface area** of a right prism is the area of its rectangular side faces, excluding the two bases. If the base perimeter is $P$ and the prism height is $h$, the rectangles' widths add to $P$ and each has height $h$. Therefore,

$$
LSA=Ph.
$$

For a closed right prism with base area $B$,

$$
SA=Ph+2B.
$$

<img src="figures/figure_11_4_right_prism_surface_area.svg" />

*Figure 11.4. The lateral rectangles unwrap to a strip with total width equal to the base perimeter.*

If the prism has an open top, subtract the missing top base. If it is open at both ends, neither base is included. State clearly whether a question asks for lateral area, total area, or the area of a particular set of faces.

### Example 5 — Surface area of a triangular prism

A right triangular prism has a right-triangle base with legs $3$ cm and $4$ cm and hypotenuse $5$ cm. The prism length is $8$ cm. Find its lateral and total surface areas.

**Solution.** The base perimeter is $P=3+4+5=12$ cm and the base area is $B=\frac12(3)(4)=6\text{ cm}^2$.

$$
LSA=Ph=12\cdot8=96\text{ cm}^2,
\qquad SA=96+2(6)=108\text{ cm}^2.
$$

### Example 6 — Find a prism's height from lateral area

A right prism has base perimeter $26$ cm and lateral surface area $130\text{ cm}^2$. Find its height.

**Solution.** From $LSA=Ph$,

$$
h=\frac{LSA}{P}=\frac{130}{26}=5\text{ cm}.
$$

## 7. A cylinder and its net

A right circular cylinder has two parallel circular bases of radius $r$ and perpendicular height $h$. When its curved surface is unwrapped, it forms a rectangle. One side of that rectangle is $h$; the other is the circumference of a base, $2\pi r$.

<img src="figures/figure_11_5_cylinder_net.svg" />

*Figure 11.5. The cylinder's curved surface unwraps to a rectangle whose width is the base circumference and whose height is the cylinder height.*

Thus the lateral area is the rectangle's area. The two circular ends contribute two more base areas.

### Example 7 — Read a cylinder net

A cylinder has radius $3$ cm and height $7$ cm. State the dimensions of its unwrapped lateral rectangle and the area of one circular base.

**Solution.** The rectangle is $2\pi r=6\pi$ cm by $7$ cm. One base has area $\pi r^2=9\pi\text{ cm}^2$.

## 8. Surface area of a cylinder

The lateral area of a right circular cylinder is the area of its unwrapped rectangle:

$$
LSA=2\pi rh.
$$

For a closed cylinder, add two circular bases:

$$
SA=2\pi rh+2\pi r^2=2\pi r(h+r).
$$

For an open-top cylinder, include only one circular base, so $SA=2\pi rh+\pi r^2$. For a cylinder with no base faces, only the curved area is counted.

<img src="figures/figure_11_6_cylinder_surface_area.svg" />

*Figure 11.6. A cylinder's total area consists of its curved rectangle and two circular ends.*

### Example 8 — Total surface area of a closed cylinder

Find the total surface area of a closed cylinder with radius $4$ cm and height $9$ cm. Give an exact answer and an approximation to the nearest tenth.

**Solution.**

$$
SA=2\pi(4)(9)+2\pi(4)^2=72\pi+32\pi=104\pi\approx326.7\text{ cm}^2.
$$

### Example 9 — Surface area of an open-top can

An open-top cylindrical can has radius $5$ cm and height $12$ cm. Find the material area, ignoring thickness and overlap at the seam.

**Solution.** The can has one base and one curved surface:

$$
SA=2\pi rh+\pi r^2=2\pi(5)(12)+25\pi=145\pi\text{ cm}^2.
$$

## 9. Pyramids: vertical height and slant height

For a regular pyramid, the **vertical height** $h$ is the perpendicular distance from the apex to the base plane. The **slant height** $\ell$ is the altitude of a triangular lateral face, measured from the apex to the midpoint of a base edge. The base **apothem** $a$ is the perpendicular distance from the base's center to a side.

<img src="figures/figure_11_7_regular_pyramid_slant_height.svg" />

*Figure 11.7. In a regular pyramid, vertical height, base apothem, and face slant height form a right triangle.*

For a regular right pyramid, these three lengths satisfy

$$
\ell^2=h^2+a^2.
$$

This relationship follows from the right triangle formed by the apex, the base center, and the midpoint of a base side. Do not substitute a lateral edge for the face slant height.

### Example 10 — Find a pyramid's slant height

A regular square pyramid has vertical height $12$ cm and base side length $10$ cm. Find its face slant height.

**Solution.** The square's apothem is half its side, $a=5$ cm. Thus

$$
\ell=\sqrt{12^2+5^2}=\sqrt{169}=13\text{ cm}.
$$

## 10. Surface area of a regular pyramid

The lateral faces of a regular pyramid are congruent triangles. Their combined area is half the base perimeter times the common face slant height:

$$
LSA=\frac12P\ell.
$$

For a closed regular pyramid, add the base area:

$$
SA=B+\frac12P\ell.
$$

The base apothem is used to calculate the base area of a regular polygon; the face slant height is used for the lateral area. They are different lengths and should not be interchanged.

### Example 11 — Surface area of a square pyramid

A regular square pyramid has base side $10$ cm and face slant height $13$ cm. Find its total surface area.

**Solution.** The base area is $100\text{ cm}^2$, and the perimeter is $40$ cm:

$$
SA=100+\frac12(40)(13)=100+260=360\text{ cm}^2.
$$

### Example 12 — Surface area of a regular hexagonal pyramid

A regular hexagonal pyramid has base side length $6$ cm, base apothem $3\sqrt3$ cm, and face slant height $8$ cm. Find its total surface area.

**Solution.** Its perimeter is $P=36$ cm, and its base area is

$$
B=\frac12Pa=\frac12(36)(3\sqrt3)=54\sqrt3\text{ cm}^2.
$$

The lateral area is $\frac12(36)(8)=144\text{ cm}^2$, so

$$
SA=144+54\sqrt3\text{ cm}^2.
$$

## 11. A cone and its net

A right circular cone has a circular base of radius $r$, vertical height $h$, and slant height $\ell$. Its curved surface unwraps to a sector of a circle whose radius is $\ell$. The sector's arc length equals the circumference of the cone's base, $2\pi r$.

<img src="figures/figure_11_8_cone_net.svg" />

*Figure 11.8. The cone's curved surface is a circular sector whose radius is the cone's slant height.*

For a right cone, a cross-section through the axis forms a right triangle:

$$
\ell^2=h^2+r^2.
$$

The base radius, vertical height, and slant height have different roles. The sector radius is $\ell$, while the circular base radius is $r$.

### Example 13 — Find a cone's slant height

A right cone has radius $5$ cm and vertical height $12$ cm. Find its slant height.

**Solution.**

$$
\ell=\sqrt{5^2+12^2}=\sqrt{169}=13\text{ cm}.
$$

## 12. Surface area of a cone

The sector's area can be written as a fraction of a full circle of radius $\ell$. Since its arc is $2\pi r$ out of the full circumference $2\pi\ell$, the fraction is $r/\ell$. Therefore the cone's lateral area is

$$
LSA=\frac{r}{\ell}\pi\ell^2=\pi r\ell.
$$

Adding the circular base gives the total surface area:

$$
SA=\pi r\ell+\pi r^2=\pi r(\ell+r).
$$

<img src="figures/figure_11_9_cone_surface_area.svg" />

*Figure 11.9. The cone's lateral sector and circular base together form its total surface.*

### Example 14 — Surface area of a cone

A closed right cone has radius $6$ cm and slant height $10$ cm. Find its total surface area.

**Solution.**

$$
SA=\pi(6)(10)+\pi(6)^2=60\pi+36\pi=96\pi\text{ cm}^2.
$$

## 13. A sphere and its cross-sections

A **sphere** is the set of points in space at a fixed distance $r$ from a center $O$. The distance $r$ is the radius. A plane through the center cuts the sphere in a **great circle**, the largest circular cross-section. A plane that does not pass through the center makes a smaller circular cross-section.

<img src="figures/figure_11_10_sphere_radius.svg" />

*Figure 11.10. A radius joins the center to the spherical surface; a plane through the center makes a great circle.*

A sphere has no flat faces, edges, or vertices. Its surface is entirely curved. A **hemisphere** is half of a sphere made by cutting through a great circle.

### Example 15 — Find a sphere's diameter

A sphere has radius $7.5$ cm. Find its diameter.

**Solution.** The diameter is twice the radius: $d=2(7.5)=15$ cm.

## 14. Surface area of a sphere

The surface area of a sphere of radius $r$ is

$$
SA=4\pi r^2.
$$

This formula measures the entire curved spherical surface. There is no flat base to add. If the diameter is given, first use $r=d/2$.

### Example 16 — Surface area of a sphere

Find the surface area of a sphere with diameter $10$ cm.

**Solution.** The radius is $5$ cm:

$$
SA=4\pi(5)^2=100\pi\text{ cm}^2.
$$

## 15. Surface area of a hemisphere

A hemisphere has half the curved area of a sphere of the same radius. Its **curved surface area** is $2\pi r^2$. If the flat circular base is included, its **total surface area** is

$$
SA_{\text{total}}=2\pi r^2+\pi r^2=3\pi r^2.
$$

State whether the circular base is included. A hemispherical bowl is often open, while a solid hemisphere has a flat circular face as part of its exterior.

### Example 17 — Surface area of a solid hemisphere

A solid hemisphere has radius $4$ cm. Find its curved area and its total surface area including the flat base.

**Solution.**

$$
CSA=2\pi(4)^2=32\pi\text{ cm}^2,
\qquad SA_{\text{total}}=3\pi(4)^2=48\pi\text{ cm}^2.
$$

## 16. Volume and the base-area principle

The **volume** of a solid is the amount of three-dimensional space it occupies. It is measured in cubic units. For a prism or cylinder with constant cross-sectional area $B$ and perpendicular height $h$, the volume is base area times height:

$$
V=Bh.
$$

The product has units of area times length, which gives cubic units. A visual way to interpret this is to imagine stacking identical layers, each having area $B$, through a height of $h$.

<img src="figures/figure_11_11_prism_cylinder_volume.svg" />

*Figure 11.11. A prism and a cylinder with constant base area B and height h have volume B times h.*

### Example 18 — Volume of a rectangular prism

A rectangular storage box measures $9$ cm by $4$ cm by $6$ cm. Find its volume.

**Solution.** Choose the $9$ cm by $4$ cm rectangle as the base. Then

$$
V=Bh=(9\cdot4)(6)=216\text{ cm}^3.
$$

### Example 19 — Volume of a triangular prism

A right triangular prism has a triangular base with base $8$ cm and perpendicular altitude $5$ cm. The prism length is $11$ cm. Find its volume.

**Solution.** The triangular base area is $B=\frac12(8)(5)=20\text{ cm}^2$. Therefore

$$
V=Bh=20(11)=220\text{ cm}^3.
$$

## 17. Volume of a cylinder

A cylinder has circular base area $B=\pi r^2$. Applying the base-area principle gives

$$
V=\pi r^2h.
$$

The radius is squared before multiplying by the height. Do not use the diameter in place of the radius; if the diameter $d$ is given, use $r=d/2$.

### Example 20 — Volume of a cylinder

A cylindrical water tank has radius $2.5$ m and height $4$ m. Find its capacity in cubic metres and litres.

**Solution.**

$$
V=\pi(2.5)^2(4)=25\pi\text{ m}^3\approx78.54\text{ m}^3.
$$

Since $1\text{ m}^3=1000$ L, its capacity is approximately $78{,}540$ L.

## 18. Volume of a pyramid

A pyramid with base area $B$ and perpendicular height $h$ has one-third the volume of a prism with the same base area and height:

$$
V=\frac13Bh.
$$

The factor $\frac13$ applies to every pyramid, not only a square pyramid. The height is the perpendicular distance from the apex to the base plane, not a slanted edge or face altitude.

<img src="figures/figure_11_12_pyramid_volume.svg" />

*Figure 11.12. A pyramid's volume is one-third the volume of a prism with the same base area and height.*

### Example 21 — Volume of a square pyramid

A square pyramid has base side length $9$ cm and vertical height $8$ cm. Find its volume.

**Solution.** Its base area is $B=9^2=81\text{ cm}^2$:

$$
V=\frac13(81)(8)=216\text{ cm}^3.
$$

### Example 22 — Volume of a pyramid with a triangular base

A pyramid has a triangular base with area $30\text{ cm}^2$ and perpendicular height $12$ cm. Find its volume.

**Solution.**

$$
V=\frac13(30)(12)=120\text{ cm}^3.
$$

## 19. Volume of a cone

A cone has the same one-third relationship to a cylinder with the same circular base and height:

$$
V=\frac13\pi r^2h.
$$

The vertical height is used in the volume formula. The slant height is used for lateral surface area and is not substituted for $h$.

### Example 23 — Volume of a cone

A right cone has radius $3$ cm and vertical height $8$ cm. Find its volume.

**Solution.**

$$
V=\frac13\pi(3)^2(8)=24\pi\text{ cm}^3.
$$

## 20. Volume of a sphere

The volume of a sphere of radius $r$ is

$$
V=\frac43\pi r^3.
$$

The radius is cubed. If a diameter is given, halve it first. Unlike surface area, which depends on $r^2$, volume depends on $r^3$.

### Example 24 — Volume of a sphere

Find the volume of a sphere with radius $6$ cm.

**Solution.**

$$
V=\frac43\pi(6)^3=\frac43\pi(216)=288\pi\text{ cm}^3.
$$

## 21. Volume of a hemisphere

A hemisphere is half of a sphere, so its volume is

$$
V=\frac12\left(\frac43\pi r^3\right)=\frac23\pi r^3.
$$

This formula gives only the volume. The flat circular base does not change the volume, but it does contribute to total surface area when it is an exterior face.

### Example 25 — Volume of a hemispherical dome

A hemispherical dome has radius $3$ m. Find the volume of the space beneath it, ignoring the thickness of the dome.

**Solution.**

$$
V=\frac23\pi(3)^3=18\pi\text{ m}^3.
$$

## 22. Composite solids: volume

A **composite solid** is formed by combining or removing simpler solids. To find its volume, divide it into familiar parts or subtract a missing part from a larger solid. Added regions are counted once; removed regions are subtracted once. The pieces must not overlap in the decomposition unless the overlap is explicitly subtracted.

<img src="figures/figure_11_13_composite_solid.svg" />

*Figure 11.13. A composite solid can be decomposed into a rectangular prism and a cylinder; the shared interface is internal, not an exposed surface.*

For a prism with a cylindrical part attached without overlap in volume,

$$
V_{\text{composite}}=V_{\text{prism}}+V_{\text{cylinder}}.
$$

For a hole or cavity, subtract its volume. Use consistent units before adding or subtracting.

### Example 26 — Volume of a composite solid

A solid consists of a rectangular block measuring $10$ cm by $6$ cm by $4$ cm and a cylinder of radius $2$ cm and height $5$ cm placed on top. Their volumes do not overlap. Find the total volume.

**Solution.**

$$
V=10(6)(4)+\pi(2)^2(5)=240+20\pi\text{ cm}^3.
$$

The approximate volume is $302.8\text{ cm}^3$.

## 23. Surface area of composite solids

For a composite solid, **only the exposed exterior surfaces** contribute to total surface area. A face or patch where two solids are joined becomes an internal interface and must not be counted. A safe method is to add the complete surface areas of the pieces and subtract twice the area of every shared flat interface, provided the interface is counted once on each piece.

For curved interfaces, openings, holes, and partially joined surfaces, identify the exact exposed regions rather than applying a memorized subtraction without a diagram. A cross-section or a marked net can help.

### Example 27 — A cylinder attached to a block

A cylinder with radius $2$ cm is attached to the top of a rectangular block. Its circular base is fully joined to the block, so the shared circular interface is hidden. By how much does the exposed surface area differ from the sum of the two separate total surface areas?

**Solution.** The circular interface of area $\pi(2)^2=4\pi$ is counted once as a face of the block and once as a base of the cylinder. Both copies are internal, so subtract $2(4\pi)=8\pi\text{ cm}^2$ from the sum of the separate total surface areas.

## 24. Finding missing dimensions

Surface-area and volume formulas can be rearranged to find an unknown dimension. Isolate the unknown only after substituting known values and keeping units consistent. For example, for a cylinder,

$$
h=\frac{V}{\pi r^2},\qquad r=\sqrt{\frac{V}{\pi h}}.
$$

For a sphere,

$$
r=\sqrt[3]{\frac{3V}{4\pi}}.
$$

A result must be positive for a nondegenerate solid. Check by substituting the result back into the original formula.

### Example 28 — Find a cylinder's height

A cylinder has volume $200\pi\text{ cm}^3$ and radius $5$ cm. Find its height.

**Solution.**

$$
h=\frac{V}{\pi r^2}=\frac{200\pi}{25\pi}=8\text{ cm}.
$$

### Example 29 — Find a sphere's radius

A sphere has volume $288\pi\text{ cm}^3$. Find its radius.

**Solution.**

$$
\frac43\pi r^3=288\pi\quad\Rightarrow\quad r^3=216\quad\Rightarrow\quad r=6\text{ cm}.
$$

## 25. Dimensional analysis and scale factors

If every linear dimension of a solid is multiplied by a scale factor $k$, then corresponding areas are multiplied by $k^2$ and volumes by $k^3$:

$$
\text{length factor}=k,\qquad
\text{surface-area factor}=k^2,\qquad
\text{volume factor}=k^3.
$$

This follows because area contains products of two lengths and volume contains products of three lengths. It is a useful check on formulas and on similar solids.

### Example 30 — Compare scaled solids

A model is enlarged by a scale factor of $2.5$. By what factors do its surface area and volume change?

**Solution.**

$$
SA\text{ factor}=2.5^2=6.25,\qquad V\text{ factor}=2.5^3=15.625.
$$

## 26. Dimensional checks and common errors

Before accepting a result, check the following:

- Surface area must have square units; volume must have cubic units.
- Use perpendicular height in volume formulas and face slant height only where the surface-area formula requires it.
- Use radius, not diameter, in formulas containing $r$.
- For a closed cylinder or prism, include both bases; for an open container, omit the missing face.
- For a hemisphere, state whether the flat circular base is included in surface area.
- For composite surface area, omit all internal interfaces.
- Convert all measurements to a common unit before combining them.

A numerical estimate can catch mistakes. A sphere's volume should grow faster than its surface area when its radius is scaled, because one depends on the cube and the other on the square of the radius.

## 27. Choosing a strategy for a solid-geometry problem

1. Identify the solid or divide the composite object into familiar solids.
2. Mark the given dimensions, distinguishing radius, diameter, vertical height, and slant height.
3. Decide whether the question asks for lateral area, total area, exposed area, or volume.
4. Choose a formula that matches the actual solid and its open or closed surfaces.
5. Substitute with parentheses and keep exact forms where useful.
6. Convert units only after the geometric expression is clear, and check the final dimension.
7. For composite solids, draw or mark the internal interfaces before adding areas.

## 28. Chapter summary and formula reference

| Solid | Lateral / curved surface area | Total surface area (closed) | Volume |
|---|---|---|---|
| Right prism | $Ph$ | $Ph+2B$ | $Bh$ |
| Cylinder | $2\pi rh$ | $2\pi rh+2\pi r^2$ | $\pi r^2h$ |
| Regular pyramid | $\frac12P\ell$ | $B+\frac12P\ell$ | $\frac13Bh$ |
| Right cone | $\pi r\ell$ | $\pi r\ell+\pi r^2$ | $\frac13\pi r^2h$ |
| Sphere | — | $4\pi r^2$ | $\frac43\pi r^3$ |
| Hemisphere | $2\pi r^2$ (curved) | $3\pi r^2$ (with base) | $\frac23\pi r^3$ |

The main distinctions are: a prism or cylinder has volume $Bh$; a pyramid or cone has one-third of that base-area-times-height amount; and spheres require formulas in $r^2$ for surface area and $r^3$ for volume. Surface area counts only exterior surfaces, while volume counts the space occupied.

---

## Exercises

Use exact answers in terms of $\pi$ unless a decimal is requested. Give units and show the formula used. Assume closed solids unless a question explicitly states that a face is open or that a surface is hidden.

1. A right rectangular prism has dimensions $7$ cm, $4$ cm, and $3$ cm. Identify a possible base and its corresponding height.
2. A prism has a regular hexagonal base and six rectangular lateral faces. Name the prism.
3. A net contains two circles and one rectangle. What solid can it form? What determines the rectangle's width?
4. Convert $3.2\text{ m}^2$ to square centimetres.
5. Convert $7500\text{ cm}^3$ to litres.
6. Find the total surface area of a cube with edge length $5$ cm.
7. A right prism has base area $18\text{ cm}^2$, base perimeter $20$ cm, and height $7$ cm. Find its lateral and total surface areas.
8. A right triangular prism has base perimeter $15$ cm and prism length $9$ cm. Find its lateral surface area.
9. A closed cylinder has radius $3$ cm and height $10$ cm. Find its total surface area.
10. An open-top cylinder has radius $4$ cm and height $8$ cm. Find its material area, including one base.
11. A regular square pyramid has base side $12$ cm and face slant height $10$ cm. Find its lateral surface area.
12. A regular square pyramid has vertical height $12$ cm and base side $10$ cm. Find its face slant height.
13. A right cone has radius $9$ cm and vertical height $12$ cm. Find its slant height.
14. Find the total surface area of a closed cone with radius $5$ cm and slant height $13$ cm.
15. Find the surface area of a sphere with radius $3$ cm.
16. A sphere has diameter $14$ cm. Find its volume.
17. A solid hemisphere has radius $6$ cm. Find its total surface area including the flat base.
18. Find the volume of a hemisphere with radius $3$ cm.
19. A rectangular prism has base dimensions $8$ cm by $5$ cm and height $11$ cm. Find its volume.
20. A cylinder has diameter $10$ cm and height $7$ cm. Find its volume.
21. A pyramid has base area $45\text{ cm}^2$ and perpendicular height $8$ cm. Find its volume.
22. A cone has radius $4$ cm and vertical height $9$ cm. Find its volume.
23. A sphere has radius $2.5$ m. Find its volume in terms of $\pi$.
24. A composite solid consists of a $6\text{ cm}\times5\text{ cm}\times4\text{ cm}$ block and a cylinder of radius $2$ cm and height $3$ cm. They meet at a face but their volumes do not overlap. Find the total volume.
25. A cube has a cylindrical hole of radius $1$ cm drilled through its full $6$ cm length. Find the remaining volume.
26. Two solids are joined across a circular interface of radius $3$ cm. Explain what area must be removed from the sum of their separate total surface areas.
27. A cylinder has volume $144\pi\text{ cm}^3$ and radius $3$ cm. Find its height.
28. A sphere has volume $\frac{256}{3}\pi\text{ cm}^3$. Find its radius.
29. Every edge of a cube is doubled. By what factor does its surface area change?
30. Every linear dimension of a similar solid is multiplied by $3$. By what factor does its volume change?
31. A model's linear dimensions are reduced to $40\%$ of the original. What fraction of the original volume remains?
32. A tank holds $0.75\text{ m}^3$ of water. Convert this volume to litres.
33. A right prism has lateral surface area $168\text{ cm}^2$ and base perimeter $24$ cm. Find its height.
34. A cone has radius $5$ cm and slant height $13$ cm. Find its vertical height.
35. A hemispherical bowl is open at the flat side. Which surface-area formula describes only the material on the curved bowl?
36. A student calculates the surface area of a composite solid by adding the complete surface areas of the pieces but does not remove the shared interface. Explain the error.

## Selected answers

1. One possible base is $7\times4$; the corresponding height is $3$ cm.
2. A regular hexagonal prism.
3. A cylinder; the rectangle's width is the base circumference $2\pi r$.
4. $32{,}000\text{ cm}^2$.
5. $7.5$ L.
6. $150\text{ cm}^2$.
7. $LSA=140\text{ cm}^2$; $SA=176\text{ cm}^2$.
8. $135\text{ cm}^2$.
9. $78\pi\text{ cm}^2$.
10. $80\pi\text{ cm}^2$.
11. $240\text{ cm}^2$.
12. $13$ cm.
13. $15$ cm.
14. $90\pi\text{ cm}^2$.
15. $36\pi\text{ cm}^2$.
16. $\frac{1372}{3}\pi\text{ cm}^3$.
17. $108\pi\text{ cm}^2$.
18. $18\pi\text{ cm}^3$.
19. $440\text{ cm}^3$.
20. $175\pi\text{ cm}^3$.
21. $120\text{ cm}^3$.
22. $48\pi\text{ cm}^3$.
23. $\frac{125}{6}\pi\text{ m}^3$.
24. $120+12\pi\text{ cm}^3$.
25. $216-6\pi\text{ cm}^3$.
26. Subtract twice the interface area: $2\pi(3)^2=18\pi\text{ cm}^2$.
27. $16$ cm.
28. $4$ cm.
29. A factor of $4$.
30. A factor of $27$.
31. $(0.4)^3=0.064=\frac{8}{125}$.
32. $750$ L.
33. $7$ cm.
34. $12$ cm.
35. Curved area $2\pi r^2$.
36. The shared face is internal, not exposed; subtract both copies of its area from the sum of the separate total surface areas.
