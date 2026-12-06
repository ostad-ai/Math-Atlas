# Trigonometry 01 — Angle Measurement: Degrees and Radians

## 1. Introduction

Trigonometry begins with rotation. An angle can describe the opening between two rays, but it can also describe how far a point or object has turned around a fixed center. Geometry introduced angles and circles; this chapter develops two complementary ways to measure rotation: **degrees** and **radians**.

Degree measure divides one complete turn into 360 equal parts. Radian measure compares the length of a circular arc with the radius of its circle. The second definition is especially useful because it connects angle measure directly to the geometry of circles and leads to compact formulas for arc length and sector area.

A central idea will guide the chapter: an angle is not a length. The same angle can occur in small and large circles. What remains constant is the ratio between the intercepted arc length and the radius.

### Learning objectives

By the end of the chapter, you should be able to:

- describe an angle as a rotation and identify its initial side, terminal side, vertex, and direction;
- interpret positive and negative angles in standard position, including rotations greater than one full turn;
- use degree measure and convert between decimal degrees and degrees–minutes–seconds;
- define radian measure using arc length and radius, and explain why one full turn is \(2\pi\) radians;
- convert exactly between degrees and radians;
- find coterminal angle measures and express all coterminal angles algebraically;
- calculate arc length and sector area when the central angle is measured in radians;
- recognize common unit errors and choose a suitable angle unit for a problem.

## 2. Angles as rotations

An **angle** is formed by two rays with a common endpoint. The common endpoint is the **vertex**. When an angle is interpreted as a rotation, one ray is the **initial side** and the other is the **terminal side**. The amount of rotation records both the size of the turn and its direction.

An angle is in **standard position** when its vertex is at the origin of a coordinate plane and its initial side lies along the positive \(x\)-axis. A rotation measured counterclockwise is **positive**; a rotation measured clockwise is **negative**. The terminal side identifies the final direction, while the numerical angle measure also records how many turns were made. Thus, different angle measures can have the same terminal side.

A rotation of zero leaves the initial side unchanged. One full counterclockwise turn returns the terminal side to the initial direction, but the angle measure is not zero: it is one complete revolution. Several turns are possible, so angle measures are not restricted to the interval from \(0\) to \(360\) degrees or from \(0\) to \(2\pi\) radians.

<img src="figures/figure_01_1_angles_as_rotations.svg" />

*Figure 1.1. Positive rotation is counterclockwise and negative rotation is clockwise; each angle is measured from its initial side to its terminal side.*

### Example 1 — Identify the direction of rotation

An angle in standard position measures \(125^\circ\). State the direction of rotation and describe the location of its terminal side.

**Solution.** The measure is positive, so the rotation is counterclockwise from the positive \(x\)-axis. Since \(90^\circ<125^\circ<180^\circ\), the terminal side lies in Quadrant II.

### Example 2 — Interpret a negative angle

Describe the rotation and terminal-side location for an angle of \(-140^\circ\) in standard position.

**Solution.** The negative sign indicates a clockwise rotation of \(140^\circ\). Rotating clockwise from the positive \(x\)-axis places the terminal side in Quadrant III: it is \(40^\circ\) beyond the negative \(x\)-axis in the clockwise direction.

### Example 3 — Count complete turns

A point rotates counterclockwise through \(810^\circ\). How many complete turns does it make, and what is the remaining rotation?

**Solution.** Since \(810^\circ=2(360^\circ)+90^\circ\), the point makes two complete counterclockwise turns and then rotates another \(90^\circ\). Its terminal side is on the positive \(y\)-axis.

## 3. Degree measure

A **degree** is one three-hundred-sixtieth of a full revolution. Therefore,

\[
1\text{ full turn}=360^\circ,\qquad
\frac12\text{ turn}=180^\circ,\qquad
\frac14\text{ turn}=90^\circ.
\]

The degree symbol \(^\circ\) is part of the unit. It should not be confused with a superscript or with a variable. Degree measure is convenient for familiar geometric angles, navigation headings, and many measuring instruments.

A degree can be subdivided into **minutes** and **seconds**:

\[
1^\circ=60',\qquad 1'=60'',\qquad 1^\circ=3600''.
\]

The notation \(38^\circ 24' 30''\) means 38 degrees, 24 minutes, and 30 seconds. To convert this form to decimal degrees, divide the minutes by 60 and the seconds by 3600. To convert decimal degrees to degrees–minutes–seconds, keep the whole-degree part, multiply the remaining decimal part by 60 to obtain minutes, and repeat for seconds.

<img src="figures/figure_01_2_degree_measure_and_subdivisions.svg" />

*Figure 1.2. A full revolution is 360 degrees; half- and quarter-turns are 180 and 90 degrees. One degree contains 60 minutes, and one minute contains 60 seconds.*

### Example 4 — Convert degrees–minutes–seconds to decimal degrees

Convert \(38^\circ 24' 30''\) to decimal degrees.

**Solution.**

\[
38^\circ+\frac{24}{60}^\circ+\frac{30}{3600}^\circ
=38^\circ+0.4^\circ+0.008\overline{3}^\circ
=38.408\overline{3}^\circ.
\]

### Example 5 — Convert decimal degrees to degrees–minutes–seconds

Express \(72.375^\circ\) in degrees–minutes–seconds.

**Solution.** The whole-degree part is \(72^\circ\). The decimal part gives

\[
0.375(60)=22.5'.
\]

This is 22 whole minutes and 0.5 minute. Convert the remaining half-minute to seconds:

\[
0.5(60)=30''.
\]

Therefore, \(72.375^\circ=72^\circ22'30''\).

### Example 6 — Find a fraction of a turn

An angle is three-eighths of a complete revolution. Find its degree measure.

**Solution.** Multiply the fraction of a turn by \(360^\circ\):

\[
\frac38(360^\circ)=135^\circ.
\]

## 4. Radian measure: the arc-to-radius ratio

Consider a circle with center \(O\), radius \(r\), and a central angle that intercepts an arc of length \(s\). The **radian measure** of the central angle is defined by

\[
\theta=\frac{s}{r},
\]

provided \(s\) and \(r\) are measured in the same units. The radian is dimensionless because it is a ratio of two lengths, although we often write “rad” to make the angle unit explicit.

The definition explains why radians are independent of the circle's size. If the radius is doubled while the central angle stays the same, the intercepted arc length also doubles. The ratio \(s/r\) is unchanged. For example, an arc of length 3 cm on a circle of radius 3 cm and an arc of length 8 cm on a circle of radius 8 cm both subtend an angle of 1 radian.

One radian is the central angle that intercepts an arc whose length equals the radius. It is an angle measure, not a length and not a fixed number of centimetres.

<img src="figures/figure_01_3_radian_definition.svg" />

*Figure 1.3. Equal central angles intercept arcs proportional to their radii, so the ratio \(s/r\) is the same for both circles.*

### Example 7 — Calculate a radian measure from an arc

A central angle intercepts an arc of length 7.5 cm in a circle of radius 5 cm. Find the angle measure in radians.

**Solution.** Apply the definition:

\[
\theta=\frac{s}{r}=\frac{7.5}{5}=1.5\text{ rad}.
\]

### Example 8 — Interpret one radian

A circle has radius 4 m. What arc length is intercepted by a central angle of 1 radian?

**Solution.** From \(\theta=s/r\), an angle of 1 radian has \(s=r\). Therefore the intercepted arc length is 4 m.

### Example 9 — Find the radius

An angle of 0.8 radian intercepts an arc of length 12 cm. Find the circle's radius.

**Solution.** Rearrange the defining relationship:

\[
r=\frac{s}{\theta}=\frac{12}{0.8}=15\text{ cm}.
\]

## 5. Radians in a full circle

The circumference of a circle is \(C=2\pi r\). A full revolution intercepts the entire circumference, so its radian measure is

\[
\theta=\frac{C}{r}=\frac{2\pi r}{r}=2\pi.
\]

Thus,

\[
360^\circ=2\pi\text{ rad},\qquad
180^\circ=\pi\text{ rad},\qquad
90^\circ=\frac{\pi}{2}\text{ rad}.
\]

A half-turn is \(\pi\) radians, a quarter-turn is \(\pi/2\) radians, and three-quarters of a turn is \(3\pi/2\) radians. A radian measure can be greater than \(2\pi\) or negative when the rotation includes complete turns or is clockwise.

<img src="figures/figure_01_4_radians_on_the_circle.svg" />

*Figure 1.4. The principal quarter-turn landmarks correspond to \(\pi/2\), \(\pi\), \(3\pi/2\), and \(2\pi\) radians.*

The radian measure is often written without the unit label when the context is clear. For example, \(\theta=\pi/3\) means \(\pi/3\) radians, not \(\pi/3\) degrees. In formulas involving \(\pi\), assume radians unless a degree symbol is shown.

### Example 10 — Convert a half-turn to radians

Express a half-turn in radians.

**Solution.** A half-turn is \(180^\circ\), which equals \(\pi\) radians.

### Example 11 — Compare two common angle measures

A central angle is \(\pi/2\) radians. What fraction of a complete turn is this, and what is its degree measure?

**Solution.** Since a full turn is \(2\pi\),

\[
\frac{\pi/2}{2\pi}=\frac14.
\]

The angle is one-quarter of a turn, so it measures \(90^\circ\).

## 6. Converting between degrees and radians

The equality \(180^\circ=\pi\) radians provides exact conversion factors. Multiplying by a form of 1 changes the unit without changing the angle:

\[
\text{degrees to radians:}\quad \theta_{\rm rad}=\theta_{\rm deg}\frac{\pi}{180},
\]

\[
\text{radians to degrees:}\quad \theta_{\rm deg}=\theta_{\rm rad}\frac{180}{\pi}.
\]

The degree symbol cancels in the first conversion, while radians cancel in the second. Keep \(\pi\) in exact answers unless a decimal approximation is requested. Since \(\pi\) is irrational, a decimal radian value is generally an approximation rather than an exact replacement.

<img src="figures/figure_01_5_degree_radian_conversion.svg" />

*Figure 1.5. Degree and radian values are paired by the exact equality \(180^\circ=\pi\) radians.*

### Example 12 — Convert degrees to radians

Convert \(150^\circ\) to radians.

**Solution.**

\[
150^\circ\left(\frac{\pi}{180^\circ}\right)
=\frac{150\pi}{180}
=\frac{5\pi}{6}\text{ rad}.
\]

### Example 13 — Convert a negative degree measure

Convert \(-225^\circ\) to radians.

**Solution.** Preserve the sign during conversion:

\[
-225^\circ\left(\frac{\pi}{180^\circ}\right)
=-\frac{225\pi}{180}
=-\frac{5\pi}{4}\text{ rad}.
\]

### Example 14 — Convert radians to degrees

Convert \(\frac{7\pi}{12}\) radians to degrees.

**Solution.**

\[
\frac{7\pi}{12}\left(\frac{180^\circ}{\pi}\right)
=7(15^\circ)=105^\circ.
\]

### Example 15 — Convert a radian measure to a decimal degree value

Approximate \(2.4\) radians in degrees to the nearest tenth.

**Solution.**

\[
2.4\left(\frac{180^\circ}{\pi}\right)
\approx137.5099^\circ\approx137.5^\circ.
\]

### Example 16 — Choose an exact conversion

A problem gives an angle as \(315^\circ\). Express it in radians in simplest exact form.

**Solution.**

\[
315^\circ\left(\frac{\pi}{180^\circ}\right)
=\frac{315\pi}{180}
=\frac{7\pi}{4}\text{ rad}.
\]

## 7. Coterminal angles

Two angles in standard position are **coterminal** when they have the same initial side and the same terminal side. A complete turn does not change the terminal side. Therefore, coterminal degree measures differ by an integer multiple of \(360^\circ\):

\[
\theta+360^\circ k,\qquad k\in\mathbb Z.
\]

In radians, the corresponding family is

\[
\theta+2\pi k,\qquad k\in\mathbb Z.
\]

The integer \(k\) may be positive, negative, or zero. The expression describes infinitely many coterminal angles, including rotations through multiple turns. A **least positive coterminal angle** is a coterminal measure in the interval \((0,360^\circ]\) or \((0,2\pi]\), depending on the unit. When the terminal side is the initial side itself, the least positive representative is one complete turn rather than zero.

<img src="figures/figure_01_6_coterminal_angles.svg" />

*Figure 1.6. Adding or subtracting a full turn changes the numerical angle measure but leaves the terminal side unchanged.*

### Example 17 — Find coterminal angles in degrees

Give one positive and one negative angle coterminal with \(40^\circ\).

**Solution.** Add and subtract one complete turn:

\[
40^\circ+360^\circ=400^\circ,\qquad
40^\circ-360^\circ=-320^\circ.
\]

Both have the same terminal side as \(40^\circ\).

### Example 18 — Find a least positive coterminal angle

Find the least positive angle coterminal with \(-515^\circ\).

**Solution.** Add \(360^\circ\) until the result is in \((0^\circ,360^\circ]\):

\[
-515^\circ+360^\circ=-155^\circ,
\]

\[
-155^\circ+360^\circ=205^\circ.
\]

The least positive coterminal angle is \(205^\circ\).

### Example 19 — Find a coterminal radian measure

Find the least positive angle coterminal with \(-\frac{17\pi}{6}\).

**Solution.** Add \(2\pi=\frac{12\pi}{6}\) until the result is positive:

\[
-\frac{17\pi}{6}+\frac{12\pi}{6}=-\frac{5\pi}{6},
\qquad
-\frac{5\pi}{6}+\frac{12\pi}{6}=\frac{7\pi}{6}.
\]

The answer is \(\frac{7\pi}{6}\), which lies between 0 and \(2\pi\).

### Example 20 — Describe all coterminal angles

Write all angles coterminal with \(\frac{5\pi}{4}\) radians.

**Solution.** Add any integer multiple of a full revolution:

\[
\theta=\frac{5\pi}{4}+2\pi k
=\frac{5\pi}{4}+\frac{8\pi k}{4},
\qquad k\in\mathbb Z.
\]

## 8. Arc length and radian measure

The definition \(\theta=s/r\) can be rearranged to obtain the **arc length formula**:

\[
\boxed{s=r\theta}
\]

Here \(s\) is the length of the intercepted arc, \(r\) is the radius, and \(\theta\) must be measured in radians. The units are consistent: a length multiplied by a dimensionless angle measure gives a length. If the angle is given in degrees, convert it to radians before using this formula.

The formula applies to a circular arc subtended by a central angle. It does not give the straight-line distance between the endpoints of the arc; that distance is a chord length, a different quantity.

<img src="figures/figure_01_7_arc_length.svg" />

*Figure 1.7. The arc length \(s\) subtended by a central angle \(\theta\) is \(r\theta\) when \(\theta\) is measured in radians.*

### Example 21 — Find an arc length

A circle has radius 8 cm. Find the arc length subtended by a central angle of \(\frac{3\pi}{4}\) radians.

**Solution.**

\[
s=r\theta=8\left(\frac{3\pi}{4}\right)=6\pi\text{ cm}.
\]

### Example 22 — Use a degree measure to find an arc length

A circle has radius 10 m and central angle \(72^\circ\). Find the intercepted arc length exactly.

**Solution.** Convert the angle first:

\[
72^\circ\left(\frac{\pi}{180^\circ}\right)=\frac{2\pi}{5}\text{ rad}.
\]

Then use \(s=r\theta\):

\[
s=10\left(\frac{2\pi}{5}\right)=4\pi\text{ m}.
\]

### Example 23 — Recover the central angle

An arc of length 15 cm lies on a circle of radius 6 cm. Find the central angle in radians and degrees.

**Solution.** First,

\[
\theta=\frac{s}{r}=\frac{15}{6}=\frac52\text{ rad}.
\]

Convert to degrees:

\[
\frac52\left(\frac{180^\circ}{\pi}\right)
=\frac{450^\circ}{\pi}\approx143.2^\circ.
\]

## 9. Sector area

A **sector** is the region enclosed by two radii and the arc between them. The area of a sector is the same fraction of the full circle's area as its central angle is of one full turn. Since a full turn is \(2\pi\) radians,

\[
\frac{A}{\pi r^2}=\frac{\theta}{2\pi}.
\]

Solving for \(A\) gives the **sector area formula**:

\[
\boxed{A=\frac12r^2\theta}
\]

The angle \(\theta\) must be in radians. Because \(r^2\) has square units, the result is an area. Combining this formula with \(s=r\theta\) also gives

\[
A=\frac12rs.
\]

This equivalent form is useful when the radius and arc length are known directly.

<img src="figures/figure_01_8_sector_area.svg" />

*Figure 1.8. A sector occupies the fraction \(\theta/(2\pi)\) of the full circle, so its area is \(\frac12r^2\theta\) for a radian measure \(\theta\).* 

### Example 24 — Find a sector area

Find the area of a sector with radius 6 cm and central angle \(\frac{5\pi}{9}\) radians.

**Solution.**

\[
A=\frac12r^2\theta
=\frac12(6)^2\left(\frac{5\pi}{9}\right)
=18\left(\frac{5\pi}{9}\right)
=10\pi\text{ cm}^2.
\]

### Example 25 — Find a sector area from degrees

A sector has radius 4 m and central angle \(60^\circ\). Find its exact area.

**Solution.** Convert \(60^\circ=\pi/3\) radians, then substitute:

\[
A=\frac12(4)^2\left(\frac{\pi}{3}\right)
=\frac{8\pi}{3}\text{ m}^2.
\]

### Example 26 — Find sector area from arc length

A sector has radius 8 cm and arc length 12 cm. Find its area.

**Solution.** Use the equivalent formula \(A=\frac12rs\):

\[
A=\frac12(8)(12)=48\text{ cm}^2.
\]

No angle conversion is needed because both the radius and arc length are already given.

## 10. Choosing units and checking results

Degrees and radians measure the same rotations; neither changes the geometry. Degrees are often convenient when an angle is specified in familiar subdivisions of a turn. Radians are especially natural in formulas involving arc length, sector area, and later the graphs and calculus of trigonometric functions.

Before calculating, check the following:

1. **Identify the unit.** A number such as 2 may mean 2 degrees or 2 radians; the context must decide.
2. **Check the formula's unit requirement.** Use radians in \(s=r\theta\) and \(A=\frac12r^2\theta\).
3. **Preserve the sign of a directed angle.** Clockwise rotations are negative; do not silently replace a negative angle with its magnitude unless the question asks for the size of the turn.
4. **Distinguish a terminal side from a rotation count.** Coterminal angles share a terminal side but may represent different numbers of turns.
5. **Keep exact values when possible.** Expressions involving \(\pi\) are often more accurate and more useful than early decimal approximations.

A useful estimate is \(\pi\approx3.14159\), so \(2\pi\approx6.28318\) radians corresponds to \(360^\circ\). One radian is approximately \(57.3^\circ\). These estimates help detect implausible conversions, but they do not replace exact work.

### Example 27 — Detect a unit error

A student uses \(s=r\theta\) with radius 5 cm and angle \(90^\circ\), obtaining \(450\) cm. Identify and correct the error.

**Solution.** The formula requires radians. The student substituted 90 as though it were a radian measure. Convert first: \(90^\circ=\pi/2\). Then

\[
s=5\left(\frac{\pi}{2}\right)=\frac{5\pi}{2}\text{ cm}.
\]

### Example 28 — Compare exact and approximate measures

A rotation is \(\frac{7\pi}{6}\) radians. Give its exact degree measure and a decimal approximation in radians to three decimal places.

**Solution.** The degree measure is

\[
\frac{7\pi}{6}\left(\frac{180^\circ}{\pi}\right)=210^\circ.
\]

Using \(\pi\approx3.14159\), the radian value is approximately \(3.665\) rad.

## 11. Chapter summary

- An angle can be interpreted as a directed rotation from an initial side to a terminal side. Positive rotations are counterclockwise; negative rotations are clockwise.
- One full revolution is \(360^\circ\) or \(2\pi\) radians.
- Degree subdivisions satisfy \(1^\circ=60'\) and \(1'=60''\).
- Radian measure is the ratio \(\theta=s/r\), where arc length and radius use the same length unit.
- The exact conversion relationship is \(180^\circ=\pi\) radians.
- Coterminal degree measures differ by \(360^\circ k\), and coterminal radian measures differ by \(2\pi k\), where \(k\) is an integer.
- For a central angle in radians, arc length is \(s=r\theta\).
- For a central angle in radians, sector area is \(A=\frac12r^2\theta\), equivalently \(A=\frac12rs\).
- The formulas for arc length and sector area require radians. Convert a degree measure before substituting.

---

## Exercises

Unless a question explicitly requests a decimal approximation, give exact answers where possible. For conversion problems, show the conversion factor so the units can be checked.

1. An angle in standard position measures \(215^\circ\). State whether the rotation is clockwise or counterclockwise and identify the quadrant of its terminal side.
2. Describe the rotation represented by \(-315^\circ\). How many degrees short of one full clockwise turn is it?
3. A wheel turns counterclockwise through \(1170^\circ\). How many complete turns does it make, and what is the remaining angle?
4. Convert \(46^\circ18'36''\) to decimal degrees.
5. Express \(83.625^\circ\) in degrees–minutes–seconds.
6. An angle is \(7/12\) of a complete revolution. Find its degree measure.
7. A central angle intercepts an arc of length 9 cm in a circle of radius 6 cm. Find its measure in radians.
8. A central angle measures 1.4 radians in a circle of radius 7 m. Find the intercepted arc length.
9. An angle of 0.6 radian intercepts an arc of length 4.8 cm. Find the radius.
10. Explain why a central angle's radian measure does not depend on the radius of the circle.
11. Convert \(225^\circ\) to radians exactly.
12. Convert \(-135^\circ\) to radians exactly.
13. Convert \(\frac{11\pi}{6}\) radians to degrees.
14. Convert \(-\frac{5\pi}{8}\) radians to degrees.
15. Approximate 1.25 radians in degrees to the nearest tenth.
16. Find the least positive angle coterminal with \(765^\circ\).
17. Give one positive and one negative angle coterminal with \(-50^\circ\).
18. Find the least positive angle coterminal with \(-\frac{23\pi}{4}\).
19. Write all radian measures coterminal with \(-\frac{2\pi}{3}\).
20. Find the arc length in a circle of radius 12 cm when the central angle is \(\frac{5\pi}{6}\) radians.
21. A circle has radius 9 m and central angle \(40^\circ\). Find the intercepted arc length exactly.
22. An arc of length 18 cm subtends a central angle of 2.25 radians. Find the radius.
23. A sector has radius 5 cm and central angle \(\frac{2\pi}{5}\) radians. Find its area.
24. Find the exact area of a sector with radius 3 m and central angle \(150^\circ\).
25. A sector has radius 10 cm and arc length 7 cm. Find its area.
26. A circular sector has area \(24\pi\text{ cm}^2\) and radius 12 cm. Find its central angle in radians.
27. A student calculates arc length with \(s=r\theta\) using \(\theta=120\) for a given angle of \(120^\circ\). Explain the error and give the correct expression for a circle of radius 4 cm.
28. A point rotates clockwise through \(\frac{13\pi}{3}\) radians. Give the number of complete clockwise turns and the remaining clockwise rotation.
29. Explain the difference between two coterminal angles and two equal angle measures.
30. A circle's radius is doubled while the central angle is unchanged. Describe what happens to the intercepted arc length and the sector area.
31. A sector's central angle is multiplied by 3 while its radius is unchanged. By what factor do its arc length and area change?
32. Explain why a radian is dimensionless, and why the label “rad” is still useful in calculations.

## Selected answers

1. Counterclockwise; Quadrant III.
2. Clockwise by 315 degrees; it is 45 degrees short of a full turn.
3. Three complete turns and a remaining \(90^\circ\).
4. \(46.31^\circ\).
5. \(83^\circ37'30''\).
6. \(210^\circ\).
7. \(\theta=9/6=1.5\) rad.
8. \(s=7(1.4)=9.8\) m.
9. \(r=4.8/0.6=8\) cm.
10. When the radius is scaled by a factor, the intercepted arc length scales by the same factor; their ratio \(s/r\) remains unchanged.
11. \(5\pi/4\) rad.
12. \(-3\pi/4\) rad.
13. \(330^\circ\).
14. \(-112.5^\circ\).
15. Approximately \(71.6^\circ\).
16. \(45^\circ\).
17. \(310^\circ\) and \(-410^\circ\), for example.
18. \(\pi/4\).
19. \(-2\pi/3+2\pi k,\ k\in\mathbb Z\).
20. \(10\pi\) cm.
21. \(2\pi\) m.
22. \(r=18/2.25=8\) cm.
23. \(5\pi\text{ cm}^2\).
24. \(A=\frac12(3)^2(5\pi/6)=15\pi/4\text{ m}^2\).
25. \(A=\frac12rs=35\text{ cm}^2\).
26. \(\theta=2A/r^2=48\pi/144=\pi/3\) rad.
27. The formula requires radians. Since \(120^\circ=2\pi/3\) rad, \(s=4(2\pi/3)=8\pi/3\) cm.
28. Two complete turns and a remaining \(\pi/3\) radians clockwise, since \(13\pi/3=2(2\pi)+\pi/3\).
29. Coterminal angles share a terminal side and may differ by full turns; equal measures are the same numerical angle measure in the same unit.
30. Arc length doubles; sector area becomes four times as large.
31. Both arc length and sector area are multiplied by 3.
32. A radian is a ratio of lengths, so units cancel. Writing “rad” reminds the reader that formulas such as \(s=r\theta\) require radian measure.
