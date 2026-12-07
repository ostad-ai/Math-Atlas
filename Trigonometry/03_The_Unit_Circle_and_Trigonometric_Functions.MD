# Chapter 03 — The Unit Circle and Trigonometric Functions

## Learning objectives

By the end of this chapter, you should be able to:

- describe the unit circle as a circle of radius 1 centered at the origin;
- locate the terminal point of an angle in standard position, including negative angles and angles greater than one revolution;
- define cosine and sine as the $x$- and $y$-coordinates of the terminal point on the unit circle;
- extend the coordinate definitions to a point on any nonzero terminal side using its radius $r$;
- define tangent as the quotient of sine and cosine whenever cosine is nonzero;
- determine the signs of the trigonometric functions in all four quadrants;
- evaluate the trigonometric functions at the four coordinate-axis angles;
- identify the domain and range of sine, cosine, and tangent, including where tangent is undefined.

## 1. From right-triangle ratios to the unit circle

In Chapter 02, sine, cosine, and tangent were defined for acute angles in right triangles. Those definitions are useful, but they do not directly cover every rotation. An angle in standard position may be obtuse, negative, or larger than one full revolution. To define trigonometric functions for every real angle, we use coordinates on a circle centered at the origin.

A circle gives a natural way to represent rotation. Place its center at the origin, put the initial side of the angle on the positive $x$-axis, and rotate to the terminal side. The point where the terminal side meets the circle records the final direction of the rotation.

The **unit circle** is the circle centered at the origin with radius 1. Its equation is

$$
x^2+y^2=1.
$$

The radius is fixed, so the coordinates of a point on this circle can be used directly to define trigonometric values. This is the key extension: sine and cosine no longer require the angle to be acute or the terminal side to lie in the first quadrant.

<img src="figures/figure_03_1_unit_circle_definition.svg" />

*Figure 3.1. A terminal point on the unit circle records cosine as its horizontal coordinate and sine as its vertical coordinate.*

### Example 1 — Identify a terminal point's quadrant

An angle in standard position measures $140^\circ$. In which quadrant does its terminal side lie?

**Solution.** Since $90^\circ<140^\circ<180^\circ$, the terminal side lies in Quadrant II.

### Example 2 — Locate a negative angle

In which quadrant is the terminal side of $-215^\circ$?

**Solution.** A negative angle is measured clockwise. The coterminal positive angle is $-215^\circ+360^\circ=145^\circ$, so the terminal side lies in Quadrant II.

### Example 3 — Interpret a rotation greater than one turn

An angle measures $\frac{13\pi}{6}$. How many full turns does it contain, and where does its terminal side lie?

**Solution.** Since $2\pi=\frac{12\pi}{6}$,

$$
\frac{13\pi}{6}=2\pi+\frac{\pi}{6}.
$$

It contains one full turn plus an additional $\frac{\pi}{6}$ counterclockwise. Its terminal side is therefore in Quadrant I.

## 2. Standard position and terminal points

An angle is in **standard position** when its vertex is at the origin and its initial side lies along the positive $x$-axis. A positive angle rotates counterclockwise; a negative angle rotates clockwise. The ray after the rotation is the **terminal side**.

When the terminal side meets the unit circle, the intersection is called the **terminal point**. Every real angle determines exactly one terminal point. Different angles can determine the same point because a complete rotation returns the ray to its previous direction.

The four quadrants are the four regions separated by the coordinate axes. Quadrant I has $x>0$ and $y>0$; Quadrant II has $x<0$ and $y>0$; Quadrant III has $x<0$ and $y<0$; and Quadrant IV has $x>0$ and $y<0$. A point on an axis is not in any quadrant.

<img src="figures/figure_03_2_terminal_points_four_quadrants.svg" />

*Figure 3.2. Terminal points can lie in any of the four quadrants.*

### Example 4 — Determine the quadrant from radians

Locate the terminal side of $\frac{5\pi}{4}$.

**Solution.** Since $\pi<\frac{5\pi}{4}<\frac{3\pi}{2}$, the angle lies between $180^\circ$ and $270^\circ$. Its terminal side is in Quadrant III.

### Example 5 — Find a coterminal angle in one revolution

Find an angle between $0$ and $2\pi$ that is coterminal with $-\frac{7\pi}{4}$.

**Solution.** Add one full turn:

$$
-\frac{7\pi}{4}+2\pi=-\frac{7\pi}{4}+\frac{8\pi}{4}=\frac{\pi}{4}.
$$

The coterminal angle is $\frac{\pi}{4}$, and its terminal side lies in Quadrant I.

### Example 6 — Identify the axis location

Where does an angle of $3\pi$ terminate?

**Solution.** Since $3\pi=2\pi+\pi$, it has the same terminal side as $\pi$. The terminal side lies on the negative $x$-axis.

## 3. The coordinate definitions of cosine and sine

Let $P=(x,y)$ be the terminal point of an angle $\theta$ on the unit circle. The **cosine** of the angle is the horizontal coordinate, and the **sine** is the vertical coordinate:

$$
\boxed{\cos\theta=x,\qquad \sin\theta=y.}
$$

Because $P$ lies on the unit circle, its coordinates satisfy

$$
\cos^2\theta+\sin^2\theta=1.
$$

This relationship follows from $x^2+y^2=1$ after substituting $x=\cos\theta$ and $y=\sin\theta$. It is a geometric consequence of the unit-circle definition. The identity will be developed and used more fully in the chapter on trigonometric identities.

The coordinate interpretation also explains the possible values of sine and cosine. A coordinate on a circle of radius 1 cannot be greater than 1 or less than $-1$. Thus, both functions always return values from $-1$ to 1, inclusive.

<img src="figures/figure_03_3_coordinate_definitions.svg" />

*Figure 3.3. The terminal point’s horizontal and vertical coordinates represent cosine and sine, respectively.*

### Example 7 — Read sine and cosine from coordinates

The terminal point of $\theta$ on the unit circle is $P=(0.6,0.8)$. Find $\cos\theta$ and $\sin\theta$.

**Solution.** Cosine is the $x$-coordinate and sine is the $y$-coordinate:

$$
\cos\theta=0.6,\qquad \sin\theta=0.8.
$$

### Example 8 — Use an exact coordinate pair

A terminal point is $P=(-\frac{\sqrt{3}}{2},\frac12)$. Find the cosine and sine of its angle.

**Solution.** Read the coordinates in order:

$$
\cos\theta=-\frac{\sqrt{3}}{2},\qquad \sin\theta=\frac12.
$$

The negative $x$-coordinate and positive $y$-coordinate place the point in Quadrant II.

### Example 9 — Recover a point from two function values

Suppose $\cos\theta=-0.8$ and $\sin\theta=-0.6$. State the terminal point and its quadrant.

**Solution.** The point is

$$
P=(\cos\theta,\sin\theta)=(-0.8,-0.6).
$$

Both coordinates are negative, so $P$ is in Quadrant III. The pair is consistent with the unit circle because $(-0.8)^2+(-0.6)^2=1$.

### Example 10 — Find the missing coordinate

A terminal point in Quadrant IV has $x=\frac{5}{13}$. Find its $y$-coordinate.

**Solution.** On the unit circle, $x^2+y^2=1$:

$$
\left(\frac{5}{13}\right)^2+y^2=1
\quad\Longrightarrow\quad
y^2=\frac{144}{169}.
$$

The magnitude of $y$ is $\frac{12}{13}$. In Quadrant IV, $y$ is negative, so $y=-\frac{12}{13}$.

## 4. A point on any terminal side

The unit circle is convenient, but a terminal side can contain points at many distances from the origin. Let $P=(x,y)$ be any point on the terminal side of $\theta$, other than the origin, and let $r$ be its distance from the origin:

$$
r=\sqrt{x^2+y^2}>0.
$$

The definitions become

$$
\cos\theta=\frac{x}{r},\qquad
\sin\theta=\frac{y}{r}.
$$

The signs of $x$ and $y$ are retained. The value $r$ is a distance, so it is always positive. These formulas agree with the right-triangle ratios from Chapter 02 when the angle is acute. They also work in every other quadrant because the coordinates carry the correct signs.

<img src="figures/figure_03_4_general_terminal_point.svg" />

*Figure 3.4. For a terminal-side point at distance r, cosine and sine are the horizontal and vertical coordinates divided by the radius, respectively.*

### Example 11 — Find trigonometric values from a 3–4–5 point

A point $P=(3,4)$ lies on the terminal side of $\theta$. Find $r$, $\cos\theta$, and $\sin\theta$.

**Solution.**

$$
r=\sqrt{3^2+4^2}=5.
$$

Therefore,

$$
\cos\theta=\frac35,\qquad \sin\theta=\frac45.
$$

### Example 12 — Work with a Quadrant II point

A point $P=(-8,6)$ lies on the terminal side of $\theta$. Find the sine and cosine.

**Solution.** The radius is

$$
r=\sqrt{(-8)^2+6^2}=10.
$$

Thus,

$$
\cos\theta=-\frac{8}{10}=-\frac45,\qquad
\sin\theta=\frac{6}{10}=\frac35.
$$

The signs agree with Quadrant II.

### Example 13 — Work with a Quadrant III point

A point $P=(-7,-24)$ lies on the terminal side of $\theta$. Find $\sin\theta$ and $\cos\theta$.

**Solution.** The radius is $r=\sqrt{49+576}=25$. Therefore,

$$
\cos\theta=-\frac7{25},\qquad \sin\theta=-\frac{24}{25}.
$$

### Example 14 — Explain why the radius must be positive

Why is $r$ written as $\sqrt{x^2+y^2}$ rather than as either $x$ or $y$?

**Solution.** The radius is the distance from the origin to the point, so it is nonnegative and is positive for a point other than the origin. It is not a signed coordinate. Using the positive distance makes the signs of sine and cosine come only from $y$ and $x$, respectively.

## 5. Tangent as a quotient and a slope

Tangent is defined wherever cosine is nonzero:

$$
\tan\theta=\frac{\sin\theta}{\cos\theta},\qquad \cos\theta\ne0.
$$

For a terminal point $P=(x,y)$ on a nonvertical terminal side, this becomes

$$
\tan\theta=\frac{y/r}{x/r}=\frac{y}{x},\qquad x\ne0.
$$

The quotient $y/x$ is also the slope of the line through the origin and $P$. This gives a useful geometric interpretation: tangent measures the vertical change divided by the horizontal change along the terminal ray. A vertical line has zero horizontal change, so its slope and tangent are undefined.

<img src="figures/figure_03_5_tangent_as_slope.svg" />

*Figure 3.5. Tangent is the slope of a nonvertical terminal ray: vertical change divided by horizontal change.*

### Example 15 — Find tangent from sine and cosine

If $\sin\theta=\frac45$ and $\cos\theta=\frac35$, find $\tan\theta$.

**Solution.**

$$
\tan\theta=\frac{\sin\theta}{\cos\theta}
=\frac{4/5}{3/5}=\frac43.
$$

### Example 16 — Find tangent from a terminal point

A point $P=(-5,12)$ is on the terminal side of $\theta$. Find $\tan\theta$.

**Solution.** Since the tangent is $y/x$,

$$
\tan\theta=\frac{12}{-5}=-\frac{12}{5}.
$$

### Example 17 — Find tangent in Quadrant III

A point on a terminal side is $P=(-9,-12)$. Find $\tan\theta$.

**Solution.**

$$
\tan\theta=\frac{y}{x}=\frac{-12}{-9}=\frac43.
$$

Both coordinates are negative, so the quotient is positive.

### Example 18 — Decide whether tangent exists

Suppose $\cos\theta=0$. Can $\tan\theta$ be evaluated?

**Solution.** No. Tangent is the quotient $\sin\theta/\cos\theta$. A zero denominator is not allowed, so tangent is undefined at such an angle.

## 6. Signs in the four quadrants

The signs of sine and cosine come from the coordinates of the terminal point. Tangent is their quotient. The sign pattern is therefore determined by the signs of $x$ and $y$:

| Quadrant | $x=\cos\theta$ | $y=\sin\theta$ | $\tan\theta$ |
|---|---:|---:|---:|
| I | $+$ | $+$ | $+$ |
| II | $-$ | $+$ | $-$ |
| III | $-$ | $-$ | $+$ |
| IV | $+$ | $-$ | $-$ |

Sine is positive in Quadrants I and II. Cosine is positive in Quadrants I and IV. Tangent is positive in Quadrants I and III, where sine and cosine have the same sign.

<img src="figures/figure_03_6_quadrant_signs.svg" />

*Figure 3.6. The coordinate signs in each quadrant determine the signs of the three trigonometric functions.*

### Example 19 — Determine signs in Quadrant II

Without calculating exact values, state the signs of $\sin\theta$, $\cos\theta$, and $\tan\theta$ if $\theta$ is in Quadrant II.

**Solution.** In Quadrant II, $x<0$ and $y>0$. Thus cosine is negative, sine is positive, and tangent is negative.

### Example 20 — Use a sign to narrow the quadrant

An angle has negative sine and positive cosine. In which quadrant is its terminal side?

**Solution.** Negative sine means $y<0$; positive cosine means $x>0$. The point is in Quadrant IV.

### Example 21 — Use the sign of tangent

An angle lies in Quadrant III. Is its tangent positive or negative?

**Solution.** In Quadrant III, both $x$ and $y$ are negative. Their quotient $y/x$ is positive, so tangent is positive.

### Example 22 — Check a proposed sign combination

A student claims that an angle in Quadrant IV has positive sine and negative cosine. Is the claim correct?

**Solution.** No. In Quadrant IV, the $x$-coordinate is positive and the $y$-coordinate is negative. Therefore cosine is positive and sine is negative.

## 7. Angles on the coordinate axes

A terminal side that lies on an axis is not in a quadrant. The unit circle makes its trigonometric values easy to read because the terminal point has one coordinate equal to zero and the other equal to 1 or $-1$.

| Angle | Terminal point | $\cos\theta$ | $\sin\theta$ | $\tan\theta$ |
|---|---|---:|---:|---:|
| $0$ | $(1,0)$ | $1$ | $0$ | $0$ |
| $\frac{\pi}{2}$ | $(0,1)$ | $0$ | $1$ | undefined |
| $\pi$ | $(-1,0)$ | $-1$ | $0$ | $0$ |
| $\frac{3\pi}{2}$ | $(0,-1)$ | $0$ | $-1$ | undefined |
| $2\pi$ | $(1,0)$ | $1$ | $0$ | $0$ |

The angle $2\pi$ completes one full turn and returns to the same point as angle 0. The table shows that cosine and sine are defined at all four axis points. Tangent is undefined on the vertical axis because its denominator, cosine, is zero.

<img src="figures/figure_03_7_axis_angles_values.svg" />

*Figure 3.7. The four axis points give the values of sine and cosine at multiples of a quarter-turn.*

### Example 23 — Evaluate the functions at $\pi$

Find $\sin\pi$, $\cos\pi$, and $\tan\pi$.

**Solution.** The terminal point is $(-1,0)$, so

$$
\sin\pi=0,\qquad \cos\pi=-1,\qquad \tan\pi=0.
$$

### Example 24 — Evaluate the functions at $-\frac{\pi}{2}$

Find the sine and cosine of $-\frac{\pi}{2}$, and decide whether tangent exists.

**Solution.** A clockwise quarter-turn reaches the negative $y$-axis, at $(0,-1)$. Therefore

$$
\sin\left(-\frac{\pi}{2}\right)=-1,\qquad
\cos\left(-\frac{\pi}{2}\right)=0.
$$

Tangent is undefined because cosine is zero.

### Example 25 — Distinguish an axis point from a quadrant point

Does the terminal side of $\frac{5\pi}{2}$ lie in a quadrant?

**Solution.** Since $\frac{5\pi}{2}=2\pi+\frac{\pi}{2}$, it has the same terminal side as $\frac{\pi}{2}$. The terminal side lies on the positive $y$-axis, not in a quadrant.

### Example 26 — Evaluate tangent at a full turn

Find $\tan(2\pi)$.

**Solution.** At $2\pi$, the terminal point is $(1,0)$. Thus $\sin(2\pi)=0$ and $\cos(2\pi)=1$, so

$$
\tan(2\pi)=\frac01=0.
$$

## 8. Domains, ranges, and undefined tangent values

The unit-circle definitions describe sine and cosine for every real angle. Every angle has a terminal point, and each coordinate of a point on the unit circle lies between $-1$ and 1. Therefore,

- the **domain** of sine is all real numbers, and its **range** is $[-1,1]$;
- the **domain** of cosine is all real numbers, and its **range** is $[-1,1]$.

Tangent is different because it is a quotient with cosine in the denominator. It is undefined whenever the terminal point lies on the vertical axis. In radian measure, those angles are

$$
\theta=\frac{\pi}{2}+k\pi,\qquad k\in\mathbb Z.
$$

Equivalently, in degree measure they are $90^\circ+180^\circ k$. At every other real angle, tangent is defined. Its range is all real numbers because the slope of a nonvertical line through the origin can take any real value.

<img src="figures/figure_03_8_tangent_undefined.svg" />

*Figure 3.8. Tangent is undefined at the top and bottom points of the unit circle, where the cosine coordinate is zero.*

### Example 27 — Find whether a tangent input is allowed

Is $\tan\left(\frac{7\pi}{2}\right)$ defined?

**Solution.** Since $\frac{7\pi}{2}=\frac{\pi}{2}+3\pi$, it is of the form $\frac{\pi}{2}+k\pi$ with $k=3$. The terminal point lies on the vertical axis, so tangent is undefined.

### Example 28 — Check an angle in degrees

Is $\tan270^\circ$ defined?

**Solution.** The terminal side of $270^\circ$ lies on the negative $y$-axis. Its cosine is zero, so tangent is undefined.

### Example 29 — State the range of each function

State the ranges of sine, cosine, and tangent.

**Solution.** Sine and cosine are coordinates on a circle of radius 1, so their values lie in $[-1,1]$. Tangent is the slope $y/x$ and can be any real number where defined. Its range is $\mathbb R$.

## 9. Reading and constructing trigonometric values

A reliable unit-circle calculation follows four steps:

1. Put the angle in standard position and locate its terminal side.
2. Determine the quadrant or axis on which the terminal point lies.
3. Read or calculate the coordinates of the terminal point.
4. Use $\cos\theta=x$, $\sin\theta=y$, and $\tan\theta=y/x$ when $x\ne0$.

When only one coordinate is given, use $x^2+y^2=1$ to find the other coordinate, then choose its sign from the quadrant. Do not select a positive square root automatically: the quadrant determines whether the missing coordinate is positive or negative.

<img src="figures/figure_03_9_coterminal_unit_circle_point.svg" />

*Figure 3.9. Coterminal angles make different amounts of rotation but share a terminal point and the same sine and cosine values.*

### Example 30 — Find all three values from one coordinate and a quadrant

Suppose $\cos\theta=-\frac{4}{5}$ and $\theta$ lies in Quadrant III. Find $\sin\theta$ and $\tan\theta$.

**Solution.** Since $x^2+y^2=1$,

$$
y^2=1-\left(-\frac45\right)^2=\frac9{25}.
$$

Quadrant III has a negative $y$-coordinate, so $\sin\theta=-\frac35$. Then

$$
\tan\theta=\frac{-3/5}{-4/5}=\frac34.
$$

### Example 31 — Find the point from a sine value and a quadrant

Suppose $\sin\theta=\frac{\sqrt5}{3}$ and $\theta$ lies in Quadrant II. Find the terminal point and cosine.

**Solution.** The $y$-coordinate is $\frac{\sqrt5}{3}$. Then

$$
x^2=1-\frac59=\frac49.
$$

In Quadrant II, $x$ is negative, so $x=-\frac23$. Therefore

$$
P=\left(-\frac23,\frac{\sqrt5}{3}\right),\qquad
\cos\theta=-\frac23.
$$

### Example 32 — Explain why coterminal angles have equal function values

Why do $\theta$ and $\theta+2\pi$ have the same sine and cosine values?

**Solution.** Adding $2\pi$ adds one full counterclockwise turn. The terminal side and terminal point return to the same position on the unit circle. Because sine and cosine are the point's coordinates, the values are unchanged.

## 10. Chapter summary and common errors

- The unit circle is centered at the origin and has radius 1; its equation is $x^2+y^2=1$.
- An angle in standard position has vertex at the origin and initial side on the positive $x$-axis.
- Every real angle determines a terminal point on the unit circle.
- At the terminal point $(x,y)$, $\cos\theta=x$ and $\sin\theta=y$.
- For a point $(x,y)$ at distance $r>0$ on the terminal side, $\cos\theta=x/r$ and $\sin\theta=y/r$.
- Tangent is $\sin\theta/\cos\theta=y/x$ whenever $x\ne0$.
- The signs of sine and cosine come from the signs of the point's coordinates; tangent is positive when those signs agree.
- Sine and cosine are defined for all real angles and have range $[-1,1]$.
- Tangent is undefined at $\frac{\pi}{2}+k\pi$, where $k$ is an integer; its range is all real numbers.
- Angles on the axes are not in any quadrant. Their values are read directly from the four axis points.

Common errors include treating cosine as the vertical coordinate; forgetting that sine is the vertical coordinate; using $r$ as a signed length; assuming both coordinates are positive in every quadrant; claiming tangent is defined when cosine is zero; and classifying an axis point as belonging to a quadrant. Always identify the terminal point before assigning signs or evaluating the functions.

---

## Exercises

Use radians unless a degree symbol is shown. Give exact answers where possible. For coordinate questions, state the quadrant or axis location and retain the correct signs.

1. In standard position, an angle measures $125^\circ$. State the quadrant of its terminal side.
2. In standard position, an angle measures $-230^\circ$. Find a positive coterminal angle between $0^\circ$ and $360^\circ$ and state its quadrant.
3. State the quadrant of $\frac{7\pi}{6}$.
4. Find a coterminal angle between $0$ and $2\pi$ for $-\frac{5\pi}{3}$.
5. Verify that $P=(\frac{5}{13},\frac{12}{13})$ lies on the unit circle.
6. A terminal point is $P=(-\frac{3}{5},\frac45)$. Find $\cos\theta$ and $\sin\theta$.
7. A terminal point is $P=(\frac{8}{17},-\frac{15}{17})$. Find the quadrant and both trigonometric values.
8. If $\cos\theta=-\frac{12}{13}$ and $\theta$ is in Quadrant II, find $\sin\theta$.
9. If $\sin\theta=-\frac{7}{25}$ and $\theta$ is in Quadrant IV, find $\cos\theta$.
10. A point $P=(6,8)$ lies on a terminal side. Find $r$, $\sin\theta$, and $\cos\theta$.
11. A point $P=(-5,12)$ lies on a terminal side. Find $r$, $\sin\theta$, and $\cos\theta$.
12. A point $P=(-20,-21)$ lies on a terminal side. Find $r$ and $\tan\theta$.
13. A point $P=(9,-12)$ lies on a terminal side. Find $\cos\theta$ and $\sin\theta$.
14. Explain why the value of $r$ in $\sin\theta=y/r$ must be positive.
15. If $\sin\theta=\frac{5}{13}$ and $\cos\theta=\frac{12}{13}$, find $\tan\theta$.
16. If $\sin\theta=-\frac{3}{5}$ and $\cos\theta=\frac45$, find $\tan\theta$.
17. A point $P=(-8,-15)$ lies on a terminal side. Find $\tan\theta$.
18. Is tangent defined when the terminal point is $(0,-1)$? Explain.
19. State the signs of sine, cosine, and tangent in Quadrant I.
20. An angle has positive sine and negative cosine. Identify its quadrant and the sign of its tangent.
21. An angle has negative sine and negative cosine. Identify its quadrant and the sign of its tangent.
22. A point on the unit circle has $x>0$ and $y<0$. State the signs of all three trigonometric functions.
23. Find $\sin0$, $\cos0$, and $\tan0$.
24. Find $\sin\frac{\pi}{2}$, $\cos\frac{\pi}{2}$, and state whether tangent exists.
25. Find $\sin\pi$, $\cos\pi$, and $\tan\pi$.
26. Find $\sin\frac{3\pi}{2}$ and $\cos\frac{3\pi}{2}$.
27. Is $\tan\frac{11\pi}{2}$ defined? Explain.
28. Is $\tan180^\circ$ defined? Find its value.
29. State the domain and range of sine.
30. State the domain and range of tangent.
31. If $\cos\theta=-\frac{3}{5}$ and $\theta$ is in Quadrant III, find $\sin\theta$ and $\tan\theta$.
32. Explain why $\theta$ and $\theta-2\pi$ have the same cosine and sine values.

## Selected answers

1. Quadrant II.
2. $130^\circ$, Quadrant II.
3. Quadrant III.
4. $\frac{\pi}{3}$.
5. $\left(\frac5{13}\right)^2+\left(\frac{12}{13}\right)^2=\frac{25+144}{169}=1$.
6. $\cos\theta=-\frac35$, $\sin\theta=\frac45$.
7. Quadrant IV; $\cos\theta=\frac8{17}$, $\sin\theta=-\frac{15}{17}$.
8. $\sin\theta=\frac5{13}$.
9. $\cos\theta=\frac{24}{25}$.
10. $r=10$, $\sin\theta=\frac45$, $\cos\theta=\frac35$.
11. $r=13$, $\sin\theta=\frac{12}{13}$, $\cos\theta=-\frac5{13}$.
12. $r=29$, $\tan\theta=\frac{21}{20}$.
13. $r=15$; $\cos\theta=\frac35$, $\sin\theta=-\frac45$.
14. Radius is a distance from the origin, so it is positive for a nonzero point; it is not a signed coordinate.
15. $\frac5{12}$.
16. $-\frac34$.
17. $\frac{15}{8}$.
18. No. Cosine is zero, so the tangent quotient has a zero denominator.
19. Sine positive, cosine positive, tangent positive.
20. Quadrant II; tangent is negative.
21. Quadrant III; tangent is positive.
22. Sine negative, cosine positive, tangent negative.
23. $0,1,0$.
24. Sine $1$, cosine $0$; tangent is undefined.
25. $0,-1,0$.
26. Sine $-1$, cosine $0$.
27. No. $\frac{11\pi}{2}=\frac{\pi}{2}+5\pi$, so cosine is zero.
28. Yes; $\tan180^\circ=0$.
29. Domain $\mathbb R$; range $[-1,1]$.
30. Domain $\mathbb R\setminus\{\frac{\pi}{2}+k\pi:k\in\mathbb Z\}$; range $\mathbb R$.
31. $\sin\theta=-\frac45$, $\tan\theta=\frac43$.
32. The two angles differ by one full turn, so their terminal points are identical; cosine and sine are the same coordinates.
