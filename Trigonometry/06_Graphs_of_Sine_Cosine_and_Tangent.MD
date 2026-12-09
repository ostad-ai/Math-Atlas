# Chapter 06 — Graphs of Sine, Cosine, and Tangent

## Learning objectives

By the end of this chapter, you should be able to:

- interpret a trigonometric graph as a set of input-output pairs;
- construct one complete cycle of $y=\sin t$ and $y=\cos t$ from their key values;
- identify zeros, intercepts, maxima, minima, period, domain, and range on the sine and cosine graphs;
- construct and interpret the central branch of $y=\tan t$;
- locate tangent's vertical asymptotes and explain why the curve is drawn as separate branches;
- compare the three basic trigonometric graphs without applying transformations;
- sketch each parent graph accurately using a small set of landmarks.

Unless a degree symbol is shown, the input $t$ is measured in radians. This chapter treats the three **parent graphs** only. Stretches, compressions, reflections, and horizontal or vertical translations are developed in Chapter 07.

## 1. From a trigonometric value to a graph point

A function graph records an input and its output as an ordered pair. In the figures in this chapter, the angle input is denoted by $t$ and the vertical output is denoted by $y$. The three parent graphs are therefore written $y=\sin t$, $y=\cos t$, and $y=\tan t$. For example, the point on the sine graph at $t=\frac\pi2$ is $(\frac\pi2,1)$.

Do not confuse a graph point with a point on the unit circle. For the same angle parameter $t$, the unit-circle coordinate functions are $x(t)=\cos t$ and $y(t)=\sin t$, so the terminal point is $(x(t),y(t))=(\cos t,\sin t)$. The corresponding point on the sine graph is $(t,\sin t)$. The vertical coordinate is shared, but the horizontal coordinates have different meanings: the unit-circle coordinate is $x(t)$, while the graph input is the angle $t$.

<img src="figures/figure_06_1_unit_circle_to_sine_graph.svg" />

*Figure 6.1. The unit-circle y-coordinate becomes the output of the sine graph at the angle used as its input.*

### Example 1 — Distinguish the two kinds of ordered pair

At angle $t=\frac\pi2$, state the unit-circle point and the corresponding point on the graph of $y=\sin t$.

**Solution.** The unit-circle point is $(\cos\frac\pi2,\sin\frac\pi2)=(0,1)$. The graph uses the angle as its horizontal input, so its point is $(\frac\pi2,1)$.

### Example 2 — Read a graph point from a function value

If $f(t)=\cos t$, what point on its graph corresponds to $t=\pi$?

**Solution.** Since $\cos\pi=-1$, the graph point is $(\pi,-1)$.

### Example 3 — Interpret the axes

A point on the graph of $y=\tan t$ is $(\frac\pi4,1)$. Explain what each coordinate means.

**Solution.** The horizontal coordinate $\frac\pi4$ is the angle input $t$. The vertical coordinate $1$ is the output $\tan\frac\pi4$.

## 2. Constructing one cycle of the sine graph

Chapter 04 established the exact values at the quadrantal angles. For the sine function, the five landmarks from $0$ to $2\pi$ are:

| Input $t$ | $0$ | $\frac\pi2$ | $\pi$ | $\frac{3\pi}2$ | $2\pi$ |
|---|---:|---:|---:|---:|---:|
| Output $\sin t$ | $0$ | $1$ | $0$ | $-1$ | $0$ |
| Graph point | $(0,0)$ | $(\frac\pi2,1)$ | $(\pi,0)$ | $(\frac{3\pi}2,-1)$ | $(2\pi,0)$ |

Plot the points in order and join them with a smooth curve. The graph rises from zero to one, returns to zero, falls to negative one, and returns to zero. The complete pattern repeats after a horizontal interval of $2\pi$.

<img src="figures/figure_06_2_basic_sine_graph.svg" />

*Figure 6.2. The sine graph passes through five quadrantal landmarks over one complete cycle.*

### Example 4 — Build the sine landmark table

Complete the values of $\sin t$ at $t=0,\frac\pi2,\pi,\frac{3\pi}2,2\pi$.

**Solution.** The corresponding vertical coordinates on the unit circle are $0,1,0,-1,0$. These are the outputs of the sine graph at those inputs.

### Example 5 — Locate a minimum on the sine graph

Give the graph point where $y=\sin t$ reaches its minimum on $[0,2\pi]$.

**Solution.** The minimum output is $-1$ at $t=\frac{3\pi}2$. The graph point is $(\frac{3\pi}2,-1)$.

### Example 6 — Read a sine value between landmarks

Find the graph point of $y=\sin t$ at $t=\frac{5\pi}{6}$.

**Solution.** The angle is in Quadrant II with reference angle $\frac\pi6$, so its sine is $\frac12$. The graph point is $(\frac{5\pi}{6},\frac12)$.

## 3. Shape and key features of the sine graph

The basic sine graph is smooth and continuous. It crosses the horizontal $t$-axis whenever $\sin t=0$, reaches a highest output of $1$, and reaches a lowest output of $-1$. Its key features are:

- zeros: $t=k\pi$;
- maxima: $y=1$ at $t=\frac\pi2+2k\pi$;
- minima: $y=-1$ at $t=\frac{3\pi}2+2k\pi$;
- fundamental period: $2\pi$;
- domain: $\mathbb R$; range: $[-1,1]$.

Here $k\in\mathbb Z$. The graph repeats the same shape to the left and right. The list of landmarks gives an efficient way to sketch it without plotting every input.

### Example 7 — Find sine zeros in an interval

List the zeros of sine on $[-2\pi,2\pi]$.

**Solution.** Sine is zero at integer multiples of $\pi$. The values in the interval are $-2\pi,-\pi,0,\pi,2\pi$.

### Example 8 — Locate consecutive maxima and minima

Give two consecutive maxima and the minimum between them for the sine graph.

**Solution.** Maxima occur at $t=\frac\pi2+2k\pi$. Taking $k=0$ and $k=1$ gives $\frac\pi2$ and $\frac{5\pi}2$. The minimum between them is at $t=\frac{3\pi}2$.

### Example 9 — Read a negative sine output

Find $\sin\frac{7\pi}{6}$ and state the corresponding point on the sine graph.

**Solution.** The reference angle is $\frac\pi6$ in Quadrant III, where sine is negative. Thus $\sin\frac{7\pi}{6}=-\frac12$, and the graph point is $(\frac{7\pi}{6},-\frac12)$.

## 4. Constructing the cosine graph

On the unit circle, the horizontal coordinate is $x(t)=\cos t$. On the cosine graph, this same value is the output at angle input $t$, so the corresponding graph point is $(t,\cos t)$. Its quadrantal landmarks over $[0,2\pi]$ are:

| Input $t$ | $0$ | $\frac\pi2$ | $\pi$ | $\frac{3\pi}2$ | $2\pi$ |
|---|---:|---:|---:|---:|---:|
| Output $\cos t$ | $1$ | $0$ | $-1$ | $0$ | $1$ |
| Graph point | $(0,1)$ | $(\frac\pi2,0)$ | $(\pi,-1)$ | $(\frac{3\pi}2,0)$ | $(2\pi,1)$ |

Plot these points and connect them smoothly. Unlike sine, cosine begins at its maximum value $1$ when $t=0$. It reaches zero at $\frac\pi2$, its minimum at $\pi$, returns to zero at $\frac{3\pi}2$, and reaches $1$ again at $2\pi$.

<img src="figures/figure_06_3_basic_cosine_graph.svg" />

*Figure 6.3. The cosine graph begins at one and completes a full cycle over the interval from zero to two pi.*

### Example 10 — Build the cosine landmark table

State $\cos t$ at the five quadrantal inputs from $0$ to $2\pi$.

**Solution.** Reading the unit-circle horizontal coordinates $x(t)=\cos t$ gives the cosine graph outputs $1,0,-1,0,1$ at the corresponding angle inputs.

### Example 11 — Find cosine zeros

Find all zeros of cosine in $[0,2\pi]$.

**Solution.** Cosine is zero at $t=\frac\pi2+k\pi$. In the stated interval, the zeros are $\frac\pi2$ and $\frac{3\pi}2$.

### Example 12 — Locate cosine extrema

Give the maximum and minimum graph points of cosine on $[0,2\pi]$.

**Solution.** The maximum output $1$ occurs at $t=0$ and $t=2\pi$. The minimum output $-1$ occurs at $t=\pi$. The points are $(0,1)$, $(2\pi,1)$, and $(\pi,-1)$.

## 5. Comparing the sine and cosine graphs

The basic sine and cosine graphs have the same domain, range, and fundamental period. Both are smooth, continuous curves whose outputs stay between $-1$ and $1$. Their landmarks occur in a different order: sine begins at zero and initially rises, while cosine begins at one and initially falls.

When both curves are drawn on the same coordinate axes, the color and line style distinguish them. In the figures below, sine is solid blue and cosine is dashed orange. At $t=\frac\pi4$, the two outputs are equal; at $t=0$ and $t=\frac\pi2$, their outputs differ.

<img src="figures/figure_06_4_sine_cosine_comparison.svg" />

*Figure 6.4. Sine and cosine share a period and range, but their starting values and landmark order differ.*

### Example 13 — Compare both functions at one input

Find $\sin\frac\pi4$ and $\cos\frac\pi4$. What do the graph points show?

**Solution.** Both values equal $\frac{\sqrt2}{2}$. The two graphs therefore pass through the same point $(\frac\pi4,\frac{\sqrt2}{2})$.

### Example 14 — Compare the starting values

What are the graph points of sine and cosine at $t=0$?

**Solution.** Sine has value $0$, so its point is $(0,0)$. Cosine has value $1$, so its point is $(0,1)$.

### Example 15 — Identify a curve by its value at zero

A smooth periodic curve has value $1$ at $t=0$ and value $-1$ at $t=\pi$. Is it the basic sine graph or the basic cosine graph?

**Solution.** It is the cosine graph: cosine begins at $1$ and reaches $-1$ at $t=\pi$. Sine begins at $0$.

## 6. The central branch of the tangent graph

Tangent is defined by $\tan t=\frac{\sin t}{\cos t}$ whenever $\cos t\ne0$. It is undefined at $t=\frac\pi2+k\pi$. Between the two nearest excluded inputs, $-\frac\pi2$ and $\frac\pi2$, the graph forms one increasing branch. It passes through $(0,0)$ and takes the values $-1$ and $1$ at $-\frac\pi4$ and $\frac\pi4$.

As $t$ approaches $-\frac\pi2$ from the right, tangent decreases without bound. As $t$ approaches $\frac\pi2$ from the left, tangent increases without bound. The dashed vertical lines are **vertical asymptotes**: the graph approaches them but does not touch or cross them.

<img src="figures/figure_06_5_tangent_central_branch.svg" />

*Figure 6.5. The central tangent branch lies between two vertical asymptotes and increases through the origin.*

### Example 16 — Read a point on the tangent graph

Give the graph point of $y=\tan t$ at $t=\frac\pi4$.

**Solution.** Since $\tan\frac\pi4=1$, the graph point is $(\frac\pi4,1)$.

### Example 17 — Locate the central asymptotes

State the vertical asymptotes that bound the central tangent branch.

**Solution.** Cosine is zero at $t=-\frac\pi2$ and $t=\frac\pi2$. These vertical lines bound the central branch and are not part of the graph.

### Example 18 — Explain why the tangent curve is not connected across an asymptote

Why should a sketch of $y=\tan t$ not draw a continuous line through $t=\frac\pi2$?

**Solution.** Tangent is undefined at $t=\frac\pi2$ because cosine is zero. The graph has a vertical asymptote there, so the branches on its two sides are separate and must not be joined across that input.

## 7. Repeating branches of the tangent graph

The tangent graph repeats after a horizontal interval of $\pi$. Its zeros occur at $t=k\pi$, and its vertical asymptotes occur at $t=\frac\pi2+k\pi$. Each branch rises from negative infinity to positive infinity between two consecutive asymptotes. The branches have the same shape and are separated by the excluded vertical lines.

<img src="figures/figure_06_6_tangent_repeating_branches.svg" />

*Figure 6.6. Tangent repeats after pi, with a vertical asymptote separating each neighboring branch.*

### Example 19 — Find tangent zeros on a symmetric interval

List the zeros of tangent on $[-2\pi,2\pi]$.

**Solution.** Tangent is zero at integer multiples of $\pi$. The zeros are $-2\pi,-\pi,0,\pi,2\pi$.

### Example 20 — Find tangent asymptotes on a larger interval

List all tangent vertical asymptotes in $[-\frac{3\pi}2,\frac{3\pi}2]$.

**Solution.** They have the form $\frac\pi2+k\pi$. The values in the interval are $-\frac{3\pi}2,-\frac\pi2,\frac\pi2,\frac{3\pi}2$.

### Example 21 — Use tangent's period to read a repeated value

Evaluate $\tan\frac{5\pi}{4}$ using the graph's period.

**Solution.** Since $\frac{5\pi}{4}=\frac\pi4+\pi$, the value repeats: $\tan\frac{5\pi}{4}=\tan\frac\pi4=1$.

## 8. Reading zeros, intercepts, and extrema from graphs

A **horizontal-axis intercept** is a graph point where the curve meets the horizontal input axis, the $t$-axis; at that point, the output is zero. The corresponding input is called a zero of the function. For sine and tangent, the zeros occur at $t=k\pi$. For cosine, they occur at $t=\frac\pi2+k\pi$. A **y-intercept** occurs when the input is $t=0$: sine and tangent pass through $(0,0)$, while cosine passes through $(0,1)$.

Sine and cosine have highest and lowest outputs, $1$ and $-1$. Tangent has no maximum or minimum because its outputs are unbounded near each vertical asymptote. A vertical asymptote is not a horizontal-axis intercept or a point on the curve, and it is not a maximum/minimum line.

<img src="figures/figure_06_7_sine_graph_landmarks.svg" />

*Figure 6.7. The sine graph makes its zeros and extreme values visible as marked landmarks.*

### Example 22 — Read horizontal-axis intercepts from a sine graph

Give the horizontal-axis intercepts of $y=\sin t$ on $[0,2\pi]$.

**Solution.** The zeros occur at $t=0,\pi,2\pi$. The intercept points are $(0,0)$, $(\pi,0)$, and $(2\pi,0)$.

### Example 23 — Read the y-intercepts of the three graphs

State the y-intercept of each of $y=\sin t$, $y=\cos t$, and $y=\tan t$.

**Solution.** At $t=0$, the outputs are $0$, $1$, and $0$, respectively. The y-intercepts are $(0,0)$ for sine, $(0,1)$ for cosine, and $(0,0)$ for tangent.

### Example 24 — Decide whether a tangent graph has an extreme value

Does the basic tangent graph have a largest output or a smallest output?

**Solution.** No. On each branch the values grow without bound in the positive direction near the right asymptote and decrease without bound near the left asymptote. Its range is all real numbers, so it has no maximum or minimum.

## 9. Domain and range as graph properties

The domain is read along the horizontal $t$-axis: it records the input values for which a graph has points. The range is read along the vertical $y$-axis: it records the output values attained by the graph.

For sine and cosine, every real input is allowed and all outputs lie in $[-1,1]$. For tangent, the inputs $\frac\pi2+k\pi$ are excluded, but every real output occurs. In a graph, the vertical asymptotes show the excluded tangent inputs; they do not restrict the possible y-values.

<img src="figures/figure_06_8_domain_range_from_graphs.svg" />

*Figure 6.8. The horizontal domain and vertical range differ: tangent excludes asymptote inputs but reaches every real output.*

### Example 25 — State the sine domain and range from its graph

State the domain and range of $f(t)=\sin t$.

**Solution.** The sine curve extends across all real input values and stays between $-1$ and $1$. Thus $\mathrm{Dom}(f)=\mathbb R$ and $\mathrm{Range}(f)=[-1,1]$.

### Example 26 — State the cosine domain and range

State the domain and range of $f(t)=\cos t$.

**Solution.** Cosine is defined for every real input and has outputs from $-1$ to $1$, inclusive. Therefore $\mathrm{Dom}(f)=\mathbb R$ and $\mathrm{Range}(f)=[-1,1]$.

### Example 27 — State the tangent domain and range

State the domain and range of $f(t)=\tan t$.

**Solution.** Tangent is undefined when cosine is zero. Hence

$$
\mathrm{Dom}(f)=\mathbb R\setminus\lbrace\frac\pi2+k\pi\mid k\in\mathbb Z\rbrace,
\qquad
\mathrm{Range}(f)=\mathbb R.
$$

## 10. A reliable strategy for sketching the three parent graphs

Use the following sequence when sketching a basic trigonometric graph:

1. Identify whether the function is sine, cosine, or tangent.
2. Mark a convenient fundamental interval: length $2\pi$ for sine/cosine and length $\pi$ for tangent.
3. Plot the key inputs and outputs. For sine and cosine, begin with the five quadrantal landmarks. For tangent, mark the zero and the vertical asymptotes, then add values such as $\pm1$ at $\pm\frac\pi4$.
4. Draw a smooth wave for sine or cosine. Draw separate increasing branches for tangent and never connect across a vertical asymptote.
5. Label the $t$- and $y$-axes, important points, and any excluded inputs. Check that the graph's domain and range agree with the function.

The three parent graphs are summarized below. Keep their different vertical behavior in mind: sine and cosine stay between $-1$ and $1$, while tangent is unbounded and has vertical asymptotes.

<img src="figures/figure_06_9_three_basic_graphs_reference.svg" />

*Figure 6.9. The three basic trigonometric graphs are shown on a shared input window for quick comparison.*

### Example 28 — Sketch the sine graph from its landmarks

Describe how to sketch $y=\sin t$ on $[0,2\pi]$.

**Solution.** Plot $(0,0)$, $(\frac\pi2,1)$, $(\pi,0)$, $(\frac{3\pi}2,-1)$, and $(2\pi,0)$. Join them with a smooth curve that rises, falls through zero, reaches its minimum, and returns to zero.

### Example 29 — Sketch the cosine graph from its landmarks

Describe how to sketch $y=\cos t$ on $[0,2\pi]$.

**Solution.** Plot $(0,1)$, $(\frac\pi2,0)$, $(\pi,-1)$, $(\frac{3\pi}2,0)$, and $(2\pi,1)$. Connect the points smoothly.

### Example 30 — Sketch the central tangent branch

Give the essential features needed to sketch $y=\tan t$ between $-\frac\pi2$ and $\frac\pi2$.

**Solution.** Draw vertical asymptotes at $t=-\frac\pi2$ and $t=\frac\pi2$. Plot $(-\frac\pi4,-1)$, $(0,0)$, and $(\frac\pi4,1)$. Draw one increasing branch through these points, approaching the asymptotes without touching them.

### Example 31 — Identify a graph from its landmarks

A continuous wave has value $1$ at $t=0$, zero at $t=\frac\pi2$, value $-1$ at $t=\pi$, and zero again at $t=\frac{3\pi}2$. Which parent graph is it?

**Solution.** It is the cosine graph, because it begins at $1$ when $t=0$ and reaches $-1$ at $t=\pi$.

### Example 32 — Correct a mistaken tangent sketch

A student joins the left and right parts of the tangent graph with a line passing through $t=\frac\pi2$. Identify the error.

**Solution.** Tangent is undefined at $t=\frac\pi2$, so that input is a vertical asymptote. The two neighboring branches must remain separate; the curve cannot pass through or across the asymptote.

## Chapter summary

- A point on a function graph is $(t,f(t))$: the input is horizontal and the output is vertical.
- The basic sine graph passes through $(0,0)$, reaches $1$ at $\frac\pi2$, returns to zero at $\pi$, reaches $-1$ at $\frac{3\pi}2$, and returns to zero at $2\pi$.
- The basic cosine graph begins at $(0,1)$, crosses at $\frac\pi2$, reaches $-1$ at $\pi$, crosses again at $\frac{3\pi}2$, and returns to $1$ at $2\pi$.
- Sine and cosine have domain $\mathbb R$, range $[-1,1]$, and fundamental period $2\pi$.
- Tangent has period $\pi$, zeros at $k\pi$, and vertical asymptotes at $\frac\pi2+k\pi$.
- Tangent branches must not be joined across an asymptote. Tangent has no maximum or minimum and its range is $\mathbb R$.
- Read the domain along the horizontal $t$-axis and the range along the vertical $y$-axis. The graph makes zeros, intercepts, extrema, and excluded inputs visible.
- This chapter covers the three parent graphs. Parameter changes and graph transformations are developed in Chapter 07.

---

## Exercises

Use radians unless a degree symbol is shown. Give exact values where possible. Let $k\in\mathbb Z$ whenever an integer parameter is needed.

1. State the graph point of $y=\sin t$ at $t=\frac\pi2$.
2. State the graph point of $y=\cos t$ at $t=\pi$.
3. At $t=\frac\pi3$, distinguish the unit-circle point from the point on the sine graph.
4. Complete the five quadrantal values of $\sin t$ on $[0,2\pi]$.
5. Find the minimum point of the sine graph on $[0,2\pi]$.
6. Find the sine graph point at $t=\frac{7\pi}{6}$.
7. List the zeros of sine in $[-\pi,3\pi]$.
8. Give the input values of two consecutive maxima of sine.
9. State the range of the basic sine graph.
10. Complete the five quadrantal values of $\cos t$ on $[0,2\pi]$.
11. Find all cosine zeros in $[0,2\pi]$.
12. Give the minimum point of cosine on $[0,2\pi]$.
13. Find $\sin\frac\pi3$ and $\cos\frac\pi3$ and state the two graph points.
14. State the sine and cosine y-intercepts.
15. A smooth periodic graph starts at $1$ when $t=0$. Is it the basic sine or cosine graph?
16. Find the graph point of $y=\tan t$ at $t=-\frac\pi4$.
17. State the two vertical asymptotes bounding the central tangent branch.
18. Explain why $t=\frac\pi2$ is not a point of the tangent graph.
19. List the tangent zeros in $[-2\pi,2\pi]$.
20. List tangent's vertical asymptotes in $[-\pi,2\pi]$.
21. Evaluate $\tan\frac{7\pi}{4}$ and give the graph point.
22. Give the horizontal-axis intercepts of sine on $[0,2\pi]$.
23. State the y-intercepts of sine, cosine, and tangent.
24. Does tangent have a maximum value? Explain briefly.
25. State the domain and range of cosine.
26. State the domain of tangent using set notation.
27. Can a real sine output equal $-1.3$? Explain.
28. List the five landmark graph points of $y=\sin t$ on $[0,2\pi]$.
29. List the five landmark graph points of $y=\cos t$ on $[0,2\pi]$.
30. Give the key points and asymptotes needed to sketch the central tangent branch.
31. A continuous graph has value $0$ at $t=0$, maximum $1$ at $t=\frac\pi2$, and minimum $-1$ at $t=\frac{3\pi}2$. Identify it.
32. A student draws a continuous curve through a tangent asymptote. What correction is needed?

## Selected answers

1. $(\frac\pi2,1)$.
2. $(\pi,-1)$.
3. Unit circle: $(\frac12,\frac{\sqrt3}{2})$; sine graph: $(\frac\pi3,\frac{\sqrt3}{2})$.
4. $0,1,0,-1,0$.
5. $(\frac{3\pi}2,-1)$.
6. $(\frac{7\pi}{6},-\frac12)$.
7. $-\pi,0,\pi,2\pi,3\pi$.
8. $\frac\pi2$ and $\frac{5\pi}2$.
9. $[-1,1]$.
10. $1,0,-1,0,1$.
11. $\frac\pi2$ and $\frac{3\pi}2$.
12. $(\pi,-1)$.
13. Both values are $\frac{\sqrt3}{2}$; both graph points are $(\frac\pi3,\frac{\sqrt3}{2})$.
14. Sine: $(0,0)$; cosine: $(0,1)$.
15. Cosine.
16. $(-\frac\pi4,-1)$.
17. $t=-\frac\pi2$ and $t=\frac\pi2$.
18. Cosine is zero there, so tangent is undefined.
19. $-2\pi,-\pi,0,\pi,2\pi$.
20. $-\frac\pi2,\frac\pi2,\frac{3\pi}2$.
21. $-1$; graph point $(\frac{7\pi}{4},-1)$.
22. $(0,0)$, $(\pi,0)$, $(2\pi,0)$.
23. Sine $(0,0)$; cosine $(0,1)$; tangent $(0,0)$.
24. No. Its range is all real numbers and its branches are unbounded near the asymptotes.
25. Domain $\mathbb R$; range $[-1,1]$.
26. $\mathbb R\setminus\lbrace\frac\pi2+k\pi\mid k\in\mathbb Z\rbrace$.
27. No. Sine's range is $[-1,1]$.
28. $(0,0)$, $(\frac\pi2,1)$, $(\pi,0)$, $(\frac{3\pi}2,-1)$, $(2\pi,0)$.
29. $(0,1)$, $(\frac\pi2,0)$, $(\pi,-1)$, $(\frac{3\pi}2,0)$, $(2\pi,1)$.
30. Asymptotes $t=\pm\frac\pi2$; points $(-\frac\pi4,-1)$, $(0,0)$, $(\frac\pi4,1)$; one increasing branch.
31. Sine.
32. Separate the branches and leave the asymptote as an excluded vertical line.
