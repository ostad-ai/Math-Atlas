# Chapter 07 — Transformations of Trigonometric Graphs

## Learning objectives

By the end of this chapter, you should be able to:

- read the parameters in transformed sine and cosine models and explain what each parameter changes;
- determine amplitude, midline, maximum, minimum, and range from an equation;
- calculate the period after a horizontal stretch or compression;
- identify a phase shift without confusing the coefficient inside the angle with the actual translation;
- describe vertical translations and reflections;
- sketch a transformed sine or cosine graph from its five key landmarks;
- transform tangent graphs while keeping their vertical asymptotes separate and recognizing that tangent has no amplitude;
- write a trigonometric equation from a graph's amplitude, period, midline, and horizontal shift.

The horizontal input in this chapter is the angle parameter $t$, measured in radians unless a degree symbol is shown. Chapter 06 introduced the parent graphs. This chapter changes their shape or position by using parameters. It does not introduce new trigonometric identities; those belong to Chapter 08.

For sine and cosine, use the standard form

$$
y=A\sin(B(t-C))+D
$$

or

$$
y=A\cos(B(t-C))+D.
$$

Here $A$ controls vertical scaling and possible reflection, $B$ controls horizontal scaling and period, $C$ is the horizontal translation, and $D$ is the vertical translation. Unless stated otherwise, assume $A\ne0$ and $B\ne0$ when describing a nonconstant transformed graph.

For tangent, use

$$
y=A\tan(B(t-C))+D.
$$

The same parameter roles apply, except that tangent has no amplitude. Its vertical scale changes steepness, while its vertical asymptotes remain excluded from the domain.

## 1. The four parameters in a transformed graph

The equation $y=A\sin(B(t-C))+D$ describes a sequence of changes to the parent sine graph. The same parameter interpretation applies to cosine. The order and meaning of the parameters are summarized below.

| Parameter | Effect on the graph |
|---|---|
| $A$ | Vertical scale by $|A|$; if $A<0$, reflect across the midline $y=D$ |
| $B$ | Horizontal scale by factor $1/|B|$; period becomes $2\pi/|B|$ for sine and cosine |
| $C$ | Horizontal translation: right by $C$ when $C>0$, left when $C<0$ |
| $D$ | Vertical translation; the midline becomes $y=D$ |

For sine and cosine, the amplitude is $|A|$. The maximum and minimum values are $D+|A|$ and $D-|A|$. Tangent uses the same horizontal and vertical translations, but its branches are unbounded, so it has no maximum, minimum, or amplitude.

<img src="figures/figure_07_1_parameter_roles_and_vertical_scale.svg" />

*Figure 7.1. The coefficient $A$ changes the vertical scale of a sine graph while leaving its period and midline unchanged.*

### Example 1 — Read all four parameters

Identify $A$, $B$, $C$, and $D$ in $y=3\sin(2(t-\frac\pi4))+1$.

**Solution.** Comparing with the standard form gives $A=3$, $B=2$, $C=\frac\pi4$, and $D=1$. The graph has amplitude $3$, period $\frac{2\pi}{2}=\pi$, a shift right by $\frac\pi4$, and midline $y=1$.

### Example 2 — Interpret a negative horizontal shift

Describe the transformations in $y=\cos(3(t+\frac\pi6))-2$.

**Solution.** Rewrite the inside as $3(t-(-\frac\pi6))$. Thus $C=-\frac\pi6$: the graph moves left by $\frac\pi6$. Its period is $\frac{2\pi}{3}$, its amplitude is $1$, and its midline is $y=-2$.

### Example 3 — Factor before reading the phase shift

Find the phase shift in $y=\sin(4t-\pi)$.

**Solution.** Factor the coefficient of $t$: $4t-\pi=4(t-\frac\pi4)$. Therefore $C=\frac\pi4$, so the graph shifts right by $\frac\pi4$. The period is $\frac{2\pi}{4}=\frac\pi2$.

## 2. Vertical stretch, compression, and amplitude

The absolute value $|A|$ determines the vertical scale of a sine or cosine graph. If $|A|>1$, the graph is stretched vertically. If $0<|A|<1$, it is compressed vertically. The midline does not move unless $D$ changes.

For $y=A\sin(B(t-C))+D$ or $y=A\cos(B(t-C))+D$:

$$
\text{amplitude}=|A|,
\qquad
\text{maximum}=D+|A|,
\qquad
\text{minimum}=D-|A|.
$$

The range is $[D-|A|,D+|A|]$. A negative value of $A$ also reverses the graph vertically across its midline; amplitude is still nonnegative.

<img src="figures/figure_07_2_amplitude_and_range.svg" />

*Figure 7.2. Vertical stretch and compression change the distance from the midline to each extreme.*

### Example 4 — Find the amplitude and range

For $y=2\sin t$, state the amplitude, maximum, minimum, and range.

**Solution.** Here $A=2$ and $D=0$. The amplitude is $2$, the maximum is $2$, the minimum is $-2$, and the range is $[-2,2]$.

### Example 5 — Interpret a negative coefficient

For $y=-\frac12\cos t$, describe the vertical transformation and state the range.

**Solution.** The factor $\frac12$ compresses the graph vertically. The negative sign reflects it across $y=0$. Its amplitude is $\frac12$, and its range is $[-\frac12,\frac12]$.

### Example 6 — Find the extrema after a reflection and translation

Find the maximum and minimum of $y=-3\sin(2t)+2$.

**Solution.** The amplitude is $|-3|=3$ and the midline is $y=2$. Therefore the maximum is $2+3=5$ and the minimum is $2-3=-1$.

## 3. Horizontal stretch, compression, and period

The coefficient $B$ changes how quickly the angle input moves through a parent cycle. For sine and cosine, the parent period $2\pi$ is divided by $|B|$:

$$
P=\frac{2\pi}{|B|}.
$$

If $|B|>1$, the graph is compressed horizontally and completes more cycles in the same interval. If $0<|B|<1$, it is stretched horizontally and completes fewer cycles. The factor is reciprocal: $B=3$ gives a horizontal scale factor of $\frac13$, not $3$.

For tangent, the parent period is $\pi$, so

$$
P_{\tan}=\frac{\pi}{|B|}.
$$

<img src="figures/figure_07_3_horizontal_scale_and_period.svg" />

*Figure 7.3. Increasing $|B|$ compresses a graph horizontally; decreasing it stretches the graph and increases its period.*

### Example 7 — Find a compressed period

Determine the period of $y=\sin(3t)$.

**Solution.** Here $|B|=3$, so $P=\frac{2\pi}{3}$. The graph completes three cycles over an interval of length $2\pi$.

### Example 8 — Find a stretched period

Determine the period of $y=\cos(\frac14t)$.

**Solution.** Here $|B|=\frac14$. Thus $P=\frac{2\pi}{1/4}=8\pi$. The graph is stretched horizontally by a factor of $4$.

### Example 9 — Use the tangent period

Find the period of $y=2\tan(3t)$.

**Solution.** Tangent has parent period $\pi$. Therefore the transformed period is $\frac\pi3$. The coefficient $2$ changes vertical steepness, not the period.

## 4. Phase shifts and horizontal translations

In the factored form $B(t-C)$, the value $C$ is the horizontal translation. When $C>0$, the graph moves right by $C$; when $C<0$, it moves left by $|C|$. The period is still determined by $B$.

Do not read the number after the minus sign as the shift until the expression has been factored. For example,

$$
\sin(2t-\frac\pi3)
=\sin(2(t-\frac\pi6)).
$$

The shift is $\frac\pi6$ to the right, not $\frac\pi3$. More generally, $Bt-\phi=B(t-\frac\phi B)$ when $B>0$.

<img src="figures/figure_07_4_phase_shift_comparison.svg" />

*Figure 7.4. A phase shift moves the whole periodic pattern horizontally without changing its amplitude or period.*

### Example 10 — Shift right

Describe the phase shift of $y=\sin(t-\frac\pi3)$.

**Solution.** The expression is already in factored form with $C=\frac\pi3$. The graph shifts right by $\frac\pi3$; its period remains $2\pi$.

### Example 11 — Shift left

Describe the phase shift of $y=\cos(t+\frac\pi4)$.

**Solution.** Write $t+\frac\pi4=t-(-\frac\pi4)$. Thus $C=-\frac\pi4$, and the graph shifts left by $\frac\pi4$.

### Example 12 — Factor a non-unit horizontal coefficient

Find the phase shift of $y=\sin(2t-\frac\pi3)$.

**Solution.** Factor $2$: $2t-\frac\pi3=2(t-\frac\pi6)$. The graph shifts right by $\frac\pi6$. Its period is $\pi$.

## 5. Vertical translations and midlines

The parameter $D$ moves every point vertically by the same amount. A positive $D$ moves the graph up; a negative $D$ moves it down. For sine and cosine, the midline changes from $y=0$ to

$$
y=D.
$$

The amplitude and period are unchanged. The maximum and minimum become $D+|A|$ and $D-|A|$. The range is therefore centered on the new midline.

<img src="figures/figure_07_5_vertical_translation_and_midline.svg" />

*Figure 7.5. A vertical translation moves the midline and both extrema by the same amount.*

### Example 13 — Find a raised midline

State the midline and range of $y=\sin t+3$.

**Solution.** Here $D=3$ and $A=1$. The midline is $y=3$, the maximum is $4$, the minimum is $2$, and the range is $[2,4]$.

### Example 14 — Combine amplitude and vertical translation

Find the midline, maximum, and minimum of $y=2\cos t-1$.

**Solution.** The midline is $y=-1$ and the amplitude is $2$. The maximum is $-1+2=1$ and the minimum is $-1-2=-3$.

### Example 15 — Recover the vertical shift

A sine graph has maximum $\frac52$ and minimum $-\frac32$. Find its amplitude and midline.

**Solution.** The amplitude is half the vertical distance: $A_{\text{amp}}=\frac{(5/2)-(-3/2)}2=2$. The midline is the average: $D=\frac{(5/2)+(-3/2)}2=\frac12$.

## 6. Reflections and combined transformations

A negative $A$ reflects a sine or cosine graph across its midline $y=D$. The distance from the midline to an extreme remains $|A|$, so the amplitude does not become negative. The sign determines which direction the curve moves first from its starting landmark.

A negative $B$ reverses the input direction around the vertical line $t=C$. Because cosine is even, changing the sign of its input does not change its graph. Sine and tangent are odd, so reversing their input is equivalent to changing the sign of their vertical coefficient. In most graphing tasks, it is simplest to take $B>0$ and represent a vertical reversal with a negative $A$.

<img src="figures/figure_07_6_reflections_and_combined_transform.svg" />

*Figure 7.6. A negative vertical coefficient reflects the curve across its midline; a translation moves the midline itself.*

### Example 16 — Reflect sine across the x-axis

Compare $y=\sin t$ and $y=-\sin t$.

**Solution.** The second graph is the reflection of the first across $y=0$. Each output changes sign, while the amplitude and period remain $1$ and $2\pi$.

### Example 17 — Reflect across a translated midline

Describe $y=-2\cos(t)+4$.

**Solution.** Its midline is $y=4$. The negative coefficient reflects the cosine graph across that line, and $|A|=2$ gives amplitude $2$. Its range is $[2,6]$.

### Example 18 — Interpret a negative input coefficient

Rewrite $y=\sin(-2t)$ using a positive horizontal coefficient and describe the graph.

**Solution.** Since sine is odd, $\sin(-2t)=-\sin(2t)$. The graph is a reflected sine curve with amplitude $1$ and period $\frac{2\pi}{2}=\pi$.

## 7. Sketching transformed sine and cosine graphs

For $B>0$, one cycle of a transformed sine graph can be built from five equally spaced inputs. Begin at $t=C$ and move by one quarter-period at a time. The quarter-period is $\frac{P}{4}=\frac{\pi}{2B}$.

For sine, the five outputs are

$$
D,\quad D+A,\quad D,\quad D-A,\quad D.
$$

For cosine, they are

$$
D+A,\quad D,\quad D-A,\quad D,\quad D+A.
$$

The corresponding inputs are $C$, $C+\frac P4$, $C+\frac P2$, $C+\frac{3P}4$, and $C+P$. If $A<0$, the output sequence is automatically reflected because the signed value of $A$ is used. Draw a smooth curve through the landmarks; do not connect them with straight segments.

<img src="figures/figure_07_7_combined_sine_transformation_landmarks.svg" />

*Figure 7.7. A transformed sine curve is sketched from its shifted starting point, quarter-period spacing, amplitude, and midline.*

### Example 19 — Build one transformed sine cycle

Sketch one cycle of $y=2\sin(3(t-\frac\pi6))+1$ by listing its five landmarks.

**Solution.** The amplitude is $2$, the midline is $y=1$, and the period is $P=\frac{2\pi}{3}$. The quarter-period is $\frac\pi6$. Starting at $C=\frac\pi6$, the inputs are $\frac\pi6$, $\frac\pi3$, $\frac\pi2$, $\frac{2\pi}3$, and $\frac{5\pi}6$. The outputs are $1,3,1,-1,1$.

### Example 20 — Read the starting point of a transformed sine

For the function in Example 19, what is the graph point at the phase shift $t=C$?

**Solution.** Sine is zero at its shifted starting input. Thus $y=D=1$ and the point is $(\frac\pi6,1)$.

### Example 21 — Recover amplitude and midline from extrema

A transformed cosine graph has maximum $3$ and minimum $-1$. Find its amplitude and midline.

**Solution.** The amplitude is $\frac{3-(-1)}2=2$. The midline is $\frac{3+(-1)}2=1$, so $|A|=2$ and $D=1$.

### Example 22 — Sketch a reflected cosine cycle

List the five landmark outputs for $y=-\cos(2(t-\frac\pi4))+2$.

**Solution.** Here $A=-1$, $B=2$, $C=\frac\pi4$, and $D=2$. The period is $\pi$ and the quarter-period is $\frac\pi4$. The cosine output sequence is $D+A,D,D-A,D,D+A$, giving $1,2,3,2,1$ at inputs $\frac\pi4,\frac\pi2,\frac{3\pi}4,\pi,\frac{5\pi}4$.

## 8. Transforming tangent graphs

A transformed tangent graph has the form

$$
y=A\tan(B(t-C))+D.
$$

Its fundamental period is

$$
P=\frac\pi{|B|}.
$$

The vertical asymptotes occur when the tangent input is an odd multiple of $\frac\pi2$:

$$
B(t-C)=\frac\pi2+k\pi,
\qquad
 t=C+\frac{\frac\pi2+k\pi}{B},\quad k\in\mathbb Z.
$$

The centers of the branches occur at $t=C+\frac{k\pi}{B}$, where the output is $D$. The coefficient $A$ changes vertical steepness and, if negative, reverses each branch around the midline $y=D$. Tangent has no amplitude because every nonconstant branch is unbounded near its asymptotes. Its range remains $\mathbb R$ when $A\ne0$.

<img src="figures/figure_07_8_tangent_transformations_and_asymptotes.svg" />

*Figure 7.8. Tangent transformations change branch steepness, horizontal spacing, and vertical position; asymptotes remain excluded.*

### Example 23 — Find tangent's transformed period and asymptotes

For $y=2\tan(2t)$, find the period, zeros, and nearest vertical asymptotes around the origin.

**Solution.** The period is $\frac\pi2$. The zeros satisfy $2t=k\pi$, so $t=\frac{k\pi}{2}$. The nearest asymptotes satisfy $2t=\pm\frac\pi2$, giving $t=\pm\frac\pi4$.

### Example 24 — Reflect and translate a tangent graph

Describe $y=-3\tan(t-\frac\pi6)+2$.

**Solution.** The period is $\pi$, the graph shifts right by $\frac\pi6$, and the center is $(\frac\pi6,2)$. The negative coefficient reflects the branches across $y=2$ and the factor $3$ makes them steeper. The nearest asymptotes are $t=-\frac\pi3$ and $t=\frac{2\pi}3$.

### Example 25 — Read a compressed tangent model

For $y=\frac12\tan(4(t+\frac\pi8))-1$, find its period and the nearest asymptotes around the center.

**Solution.** The center input is $C=-\frac\pi8$ and the center output is $D=-1$. The period is $\frac\pi4$. The nearest asymptotes are $C\pm\frac{P}{2}=-\frac\pi8\pm\frac\pi8$, so they are $t=-\frac\pi4$ and $t=0$.

### Example 26 — Explain why tangent has no amplitude

Why is $y=2\tan t$ not described as having amplitude $2$?

**Solution.** Amplitude measures the distance from a midline to a maximum or minimum. Tangent has neither: its branches are unbounded near vertical asymptotes. The coefficient $2$ is a vertical scale factor that changes steepness, not amplitude.

## 9. Reading parameters from a graph and writing an equation

For a sine or cosine graph, first identify the midline and the highest and lowest values. Their average gives $D$; half their vertical distance gives the amplitude $|A|$. Next, measure the horizontal distance between consecutive maxima, consecutive minima, or equivalent landmarks to find the period $P$. Then calculate $|B|=\frac{2\pi}{P}$. Finally, use a recognizable landmark to determine $C$ and decide whether the graph is reflected.

For tangent, locate consecutive asymptotes or consecutive branch centers to find the period. Use the center input to determine $C$ and its output to determine $D$. Do not attempt to estimate a tangent amplitude.

<img src="figures/figure_07_9_reading_parameters_from_a_graph.svg" />

*Figure 7.9. The midline, extrema, period, and horizontal landmark provide the parameters of a transformed sine or cosine graph.*

### Example 27 — Recover parameters from the vertical scale

A sine graph has maximum $1$ and minimum $-5$. Find $|A|$ and $D$.

**Solution.** The amplitude is $\frac{1-(-5)}2=3$. The midline is $\frac{1+(-5)}2=-2$. Thus $|A|=3$ and $D=-2$.

### Example 28 — Write a cosine equation from landmarks

A cosine graph has maximum $2$ at $t=\frac\pi3$, minimum $-2$ at $t=\frac{5\pi}6$, and repeats after $\pi$. Write one equation with positive $A$.

**Solution.** The amplitude is $2$, the midline is $0$, and $P=\pi$, so $B=2$. A positive cosine reaches a maximum at its phase shift, so $C=\frac\pi3$. Half a period later, at $t=\frac{5\pi}6$, it reaches its minimum. One equation is $y=2\cos(2(t-\frac\pi3))$.

### Example 29 — Write a reflected sine equation

A sine graph has midline $y=1$, amplitude $2$, period $\pi$, and crosses its midline while decreasing at $t=\frac\pi4$. Write an equation.

**Solution.** Since $P=\pi$, $B=2$. A positive sine crosses its midline while increasing at $t=C$; this graph is decreasing there, so choose $A=-2$. The shift is $C=\frac\pi4$ and $D=1$. Therefore $y=-2\sin(2(t-\frac\pi4))+1$.

### Example 30 — Read a phase shift after factoring

Write $y=2\sin(2t-\frac\pi2)+1$ in standard form and state its phase shift.

**Solution.** Factor the inside: $2t-\frac\pi2=2(t-\frac\pi4)$. Thus the standard form is $y=2\sin(2(t-\frac\pi4))+1$ and the graph shifts right by $\frac\pi4$.

## 10. A reliable strategy and common errors

Use the following sequence when sketching or interpreting a transformed graph:

1. Put the expression into a factored form such as $A\sin(B(t-C))+D$.
2. Read $A$, $B$, $C$, and $D$ only after factoring the coefficient of $t$ inside the function.
3. For sine and cosine, calculate amplitude $|A|$, midline $y=D$, and period $2\pi/|B|$.
4. Mark the phase shift $C$ and divide one period into four equal intervals.
5. Plot the five landmark outputs, using the signed value of $A$ to account for a reflection.
6. For tangent, use period $\pi/|B|$, mark its asymptotes first, and keep each branch separate.

Common errors include treating $A$ as a signed amplitude, multiplying the period by $B$ instead of dividing by $|B|$, reading an unfactored constant as the phase shift, moving the midline when changing $A$, or assigning an amplitude to tangent. Also remember that the vertical asymptotes of tangent are not part of its graph.

### Example 31 — Diagnose a period error

A student claims that $y=\sin(4t)$ has period $8\pi$. What is the error and the correct period?

**Solution.** The student multiplied by $4$ instead of dividing by it. The correct period is $\frac{2\pi}{4}=\frac\pi2$.

### Example 32 — Diagnose a phase-shift error

A student says that $y=\cos(3t-\frac\pi2)$ shifts right by $\frac\pi2$. Correct the statement.

**Solution.** Factor $3$: $3t-\frac\pi2=3(t-\frac\pi6)$. The graph shifts right by $\frac\pi6$, not $\frac\pi2$.

## Chapter summary

- In $y=A\sin(B(t-C))+D$ and $y=A\cos(B(t-C))+D$, $|A|$ is the amplitude, $B$ controls the horizontal scale, $C$ is the horizontal shift, and $D$ is the vertical shift.
- Sine and cosine have period $\frac{2\pi}{|B|}$, midline $y=D$, maximum $D+|A|$, minimum $D-|A|$, and range $[D-|A|,D+|A|]$.
- A negative $A$ reflects a sine or cosine graph across its midline without making its amplitude negative.
- In the factored expression $B(t-C)$, positive $C$ shifts the graph right and negative $C$ shifts it left. Factor before reading the phase shift.
- The tangent model $y=A\tan(B(t-C))+D$ has period $\frac\pi{|B|}$ and asymptotes where $B(t-C)=\frac\pi2+k\pi$. Tangent has no amplitude; $A$ changes branch steepness.
- A reliable sketch starts with the midline, period, phase shift, and key landmarks. For tangent, mark asymptotes before drawing separate branches.

---

## Exercises

Use radians unless a degree symbol is shown. Give exact values. Assume $A\ne0$ and $B\ne0$ for nonconstant transformed functions, and let $k\in\mathbb Z$ where needed.

1. Identify $A$, $B$, $C$, and $D$ in $y=4\sin(2(t-\frac\pi3))-1$.
2. State the phase shift and period of $y=\cos(5(t+\frac\pi{10}))+2$.
3. Rewrite $y=\sin(6t-\frac\pi2)$ in factored standard form and state its phase shift.
4. Find the amplitude, maximum, minimum, and range of $y=3\cos t$.
5. Find the amplitude and range of $y=-\frac14\sin t+2$.
6. Find the maximum and minimum of $y=-5\cos(2t)-3$.
7. Determine the period of $y=\sin(4t)$.
8. Determine the period and horizontal scale factor of $y=\cos(\frac12t)$.
9. Find the period of $y=7\tan(5t)$.
10. State the horizontal shift of $y=\sin(t-\frac{2\pi}5)$.
11. State the horizontal shift of $y=\cos(t+\frac\pi7)$.
12. Factor $3t-\frac{3\pi}4$ and state the phase shift in $y=\sin(3t-\frac{3\pi}4)$.
13. Find the midline and range of $y=\cos t-4$.
14. Find the midline, maximum, and minimum of $y=\frac32\sin t+1$.
15. A cosine graph has maximum $6$ and minimum $-2$. Find its amplitude and midline.
16. Describe the reflection in $y=-\cos t$.
17. Find the amplitude, midline, and range of $y=-4\sin t+3$.
18. Rewrite $y=\sin(-3t)$ with a positive horizontal coefficient and state its period.
19. List the five landmark inputs for one cycle of $y=3\sin(2(t-\frac\pi4))-2$.
20. List the five landmark outputs for the function in Exercise 19.
21. A transformed sine graph has maximum $5$ and minimum $-1$. Find amplitude and midline.
22. List the five outputs for $y=-2\cos(4(t-\frac\pi8))+1$.
23. Find the period and nearest asymptotes of $y=\tan(2t)$ around $t=0$.
24. For $y=-2\tan(t-\frac\pi4)+3$, find the center and nearest asymptotes.
25. Find the period and nearest asymptotes around the center for $y=3\tan(4(t-\frac\pi8))-2$.
26. Explain why the coefficient $A$ in a nonconstant tangent model is not its amplitude.
27. A sine graph has maximum $4$ and minimum $-2$. Find $|A|$ and $D$.
28. A positive cosine graph has period $\frac{2\pi}3$ and a maximum at $t=\frac\pi6$. Write an equation with $D=0$.
29. A sine graph has period $2\pi$, midline $y=-1$, amplitude $3$, and decreases through its midline at $t=0$. Write an equation.
30. Rewrite $y=5\cos(4t+\pi)+2$ in factored form and state its shift.
31. Correct the statement: “The period of $y=\sin(\frac13t)$ is $\frac{2\pi}3$.”
32. Correct the statement: “The graph $y=2\tan(3t)$ has amplitude $2$.”

## Selected answers

1. $A=4$, $B=2$, $C=\frac\pi3$, $D=-1$.
2. Left $\frac\pi{10}$; period $\frac{2\pi}{5}$.
3. $y=\sin(6(t-\frac\pi{12}))$; right $\frac\pi{12}$.
4. Amplitude $3$; maximum $3$; minimum $-3$; range $[-3,3]$.
5. Amplitude $\frac14$; range $[\frac74,\frac94]$.
6. Maximum $2$; minimum $-8$.
7. $\frac\pi2$.
8. Period $4\pi$; horizontal stretch factor $2$.
9. $\frac\pi5$.
10. Right $\frac{2\pi}5$.
11. Left $\frac\pi7$.
12. $3(t-\frac\pi4)$; right $\frac\pi4$.
13. Midline $y=-4$; range $[-5,-3]$.
14. Midline $y=1$; maximum $\frac52$; minimum $-\frac12$.
15. Amplitude $4$; midline $y=2$.
16. Reflection across $y=0$; amplitude and period are unchanged.
17. Amplitude $4$; midline $y=3$; range $[-1,7]$.
18. $y=-\sin(3t)$; period $\frac{2\pi}{3}$.
19. $\frac\pi4,\frac\pi2,\frac{3\pi}4,\pi,\frac{5\pi}4$.
20. $-2,1,-2,-5,-2$.
21. Amplitude $3$; midline $y=2$.
22. $-1,1,3,1,-1$.
23. Period $\frac\pi2$; asymptotes $t=-\frac\pi4$ and $t=\frac\pi4$.
24. Center $(\frac\pi4,3)$; nearest asymptotes $t=-\frac\pi4$ and $t=\frac{3\pi}4$.
25. Period $\frac\pi4$; nearest asymptotes $t=0$ and $t=\frac\pi4$.
26. Tangent has no maximum or minimum; $A$ vertically scales its unbounded branches and changes their steepness.
27. $|A|=3$; $D=1$.
28. $y=\cos(3(t-\frac\pi6))$.
29. $y=-3\sin t-1$.
30. $y=5\cos(4(t+\frac\pi4))+2$; left $\frac\pi4$.
31. Divide by $|B|$: the period is $\frac{2\pi}{1/3}=6\pi$.
32. Tangent has no amplitude; $2$ is a vertical scale factor that changes steepness.
