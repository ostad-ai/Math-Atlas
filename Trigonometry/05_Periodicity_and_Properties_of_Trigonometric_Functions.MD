# Chapter 05 — Periodicity and Properties of Trigonometric Functions

## Learning objectives

By the end of this chapter, you should be able to:

- define a periodic function and distinguish a period from the least positive period;
- explain why sine and cosine have fundamental period $2\pi$ while tangent has fundamental period $\pi$;
- use periodicity to evaluate trigonometric expressions at coterminal angles;
- identify even and odd trigonometric functions and use their symmetry rules;
- determine the zeros and sign intervals of sine, cosine, and tangent;
- state the domains and ranges of the three basic trigonometric functions;
- organize the key values over one complete cycle.

## 1. What does it mean for a function to be periodic?

A function is **periodic** when its output pattern repeats after a fixed positive horizontal shift. A positive number $P$ is a **period** of a function $f$ if

$$
f(x+P)=f(x)
$$

for every input $x$ in the domain for which the expression is defined. The **fundamental period** is the smallest positive period. If $P$ is a period, then $2P$, $3P$, and every positive integer multiple of $P$ are also periods; they are not usually the fundamental period.

The period is measured in the same units as the input. If the input represents time, the period is measured in units of time. If the input is an angle, the period is measured in radians or degrees. For trigonometric functions, radians are the default unit in formulas unless degrees are explicitly shown.

A repeating pattern need not begin at zero. The same complete pattern may occur on $[a,a+P]$, $[a+P,a+2P]$, and so on. The key condition is that shifting the input by $P$ does not change the function value.

<img src="figures/figure_05_1_periodic_pattern.svg" />

*Figure 5.1. A periodic pattern repeats after each shift of one period.*

### Example 1 — Identify a fundamental period in a repeating process

A machine repeats the same complete operating cycle every 8 minutes, and no shorter positive time reproduces the full cycle. State its fundamental period and give two other periods.

**Solution.** The least positive repeat time is 8 minutes, so the fundamental period is $P=8$ minutes. Any positive integer multiple is also a period; for example, 16 minutes and 24 minutes.

### Example 2 — Use a known period to compare inputs

A function has fundamental period 5. Compare $f(2)$ and $f(17)$.

**Solution.** Since $17=2+3(5)$, the inputs differ by three complete periods. Therefore

$$
f(17)=f(2+3\cdot5)=f(2).
$$

### Example 3 — Show that a function is not periodic

Show that $f(x)=x^2$ has no positive period.

**Solution.** If a positive number $P$ were a period, then

$$
(x+P)^2=x^2
\quad\Longrightarrow\quad
2Px+P^2=0
$$

would have to hold for every real $x$. The left side depends on $x$ and cannot be zero for every real input when $P>0$. Thus $x^2$ is not periodic.

## 2. The fundamental period of sine and cosine

On the unit circle, an angle and the angle obtained by adding one full revolution have the same terminal point. One complete revolution is $2\pi$ radians, or $360^\circ$. Because sine and cosine are the vertical and horizontal coordinates of that point, respectively, both values repeat after a full turn:

$$
\sin(x+2\pi)=\sin x,
\qquad
\cos(x+2\pi)=\cos x.
$$

Thus $2\pi$ is a period of both functions. It is also the **fundamental period** of each. For sine, a positive period smaller than $2\pi$ would have to be a zero of sine because $\sin P=\sin 0=0$; the only possible interior candidate in $(0,2\pi)$ is $P=\pi$, but $\sin(\frac\pi2+\pi)=-1$ differs from $\sin\frac\pi2=1$. For cosine, $\cos P=\cos0=1$ has no solution in $(0,2\pi)$. Therefore neither function has a smaller positive period.

A half-turn does **not** preserve the sine or cosine value. Instead,

$$
\sin(x+\pi)=-\sin x,
\qquad
\cos(x+\pi)=-\cos x.
$$

This sign reversal is useful, but $\pi$ is not a period of sine or cosine. In degree measure, the corresponding full period is $360^\circ$, not $180^\circ$.

<img src="figures/figure_05_2_sine_cosine_full_turn.svg" />

*Figure 5.2. A full revolution returns the unit-circle point, so sine and cosine repeat after a turn of two pi radians.*

### Example 4 — Reduce a sine input by one full turn

Evaluate $\sin\frac{25\pi}{6}$ exactly.

**Solution.** Subtract one full revolution:

$$
\frac{25\pi}{6}-2\pi
=\frac{25\pi}{6}-\frac{12\pi}{6}
=\frac{13\pi}{6}.
$$

Subtracting another full revolution gives $\frac{\pi}{6}$. Hence

$$
\sin\frac{25\pi}{6}
=\sin\frac{13\pi}{6}
=\sin\frac\pi6
=\frac12.
$$

### Example 5 — Reduce a cosine input by several turns

Evaluate $\cos\frac{13\pi}{3}$ exactly.

**Solution.** Since $4\pi=\frac{12\pi}{3}$,

$$
\frac{13\pi}{3}-4\pi=\frac\pi3.
$$

Cosine repeats after each full turn, so

$$
\cos\frac{13\pi}{3}=\cos\frac\pi3=\frac12.
$$

### Example 6 — Distinguish a half-turn from a full period

Explain why $\pi$ is not a period of sine. Use $x=\frac\pi2$ as a test.

**Solution.** The half-turn identity gives

$$
\sin\left(\frac\pi2+\pi\right)
=\sin\frac{3\pi}{2}=-1,
$$

whereas $\sin\frac\pi2=1$. The values are different, so $\pi$ is not a period of sine. The fundamental period is $2\pi$.

### Example 7 — Use the degree version of the period

Evaluate $\cos765^\circ$ exactly.

**Solution.** Subtract two full turns of $360^\circ$:

$$
765^\circ-2(360^\circ)=45^\circ.
$$

Therefore

$$
\cos765^\circ=\cos45^\circ=\frac{\sqrt2}{2}.
$$

## 3. The fundamental period of tangent

Tangent is the quotient of sine and cosine wherever cosine is nonzero:

$$
\tan x=\frac{\sin x}{\cos x}.
$$

After a half-turn, both coordinates change sign. Their quotient does not:

$$
\tan(x+\pi)
=\frac{-\sin x}{-\cos x}
=\tan x,
$$

provided the tangent values are defined. Thus $\pi$ is a period of tangent. It is the fundamental period because $\tan P=\tan0=0$ for any positive period $P$, and the positive zeros of tangent occur at $\pi,2\pi,3\pi,\ldots$. No positive period smaller than $\pi$ is possible.

Tangent is undefined when cosine is zero, at

$$
x=\frac\pi2+k\pi,
\qquad k\in\mathbb Z.
$$

The excluded inputs repeat every $\pi$ as well, so the domain is preserved by a shift of $\pi$. In degrees, the fundamental period of tangent is $180^\circ$.

<img src="figures/figure_05_3_tangent_half_turn.svg" />

*Figure 5.3. Opposite terminal points reverse both coordinates, leaving their quotient unchanged.*

### Example 8 — Derive the tangent period

Use the sine and cosine half-turn identities to show that $\tan(x+\pi)=\tan x$ wherever tangent is defined.

**Solution.**

$$
\tan(x+\pi)
=\frac{\sin(x+\pi)}{\cos(x+\pi)}
=\frac{-\sin x}{-\cos x}
=\frac{\sin x}{\cos x}
=\tan x.
$$

Both denominators must be nonzero; the shift by $\pi$ preserves this condition.

### Example 9 — Evaluate a tangent value after a half-turn

Evaluate $\tan\frac{13\pi}{6}$ exactly.

**Solution.** Subtract $2\pi$ or, more efficiently, subtract $2\pi$ as two tangent periods of $\pi$:

$$
\frac{13\pi}{6}-2\pi=\frac\pi6.
$$

Therefore

$$
\tan\frac{13\pi}{6}=\tan\frac\pi6=\frac{\sqrt3}{3}.
$$

### Example 10 — Identify excluded tangent inputs

List the values in $[-\frac\pi2,\frac{3\pi}{2}]$ at which tangent is undefined.

**Solution.** The excluded inputs have the form $\frac\pi2+k\pi$. In the stated interval they are

$$
-\frac\pi2,\quad \frac\pi2,\quad \frac{3\pi}{2}.
$$

The interval endpoints are included in the requested list because tangent is undefined there too.

## 4. Repetition of values at coterminal angles

Angles that differ by a full revolution have the same terminal point on the unit circle. Therefore sine and cosine have the same value at angles that differ by an integer multiple of $2\pi$:

$$
\sin(x+2k\pi)=\sin x,
\qquad
\cos(x+2k\pi)=\cos x,
\qquad k\in\mathbb Z.
$$

Tangent repeats after a half-turn, so

$$
\tan(x+k\pi)=\tan x,
$$

whenever the values are defined. These rules also work for negative integers $k$, which represent clockwise full or half turns. In degree measure, use $360^\circ k$ for sine and cosine and $180^\circ k$ for tangent.

<img src="figures/figure_05_4_coterminal_value_repetition.svg" />

*Figure 5.4. Coterminal rotations return to the same terminal point and preserve trigonometric values.*

### Example 11 — Shift by three full turns

Express $\sin(\theta+6\pi)$ and $\cos(\theta+6\pi)$ in terms of $\theta$.

**Solution.** Since $6\pi=3(2\pi)$ is three full turns,

$$
\sin(\theta+6\pi)=\sin\theta,
\qquad
\cos(\theta+6\pi)=\cos\theta.
$$

### Example 12 — Evaluate a sine at a negative angle

Evaluate $\sin(-\frac{11\pi}{6})$ exactly.

**Solution.** Add one full turn to obtain a coterminal angle in the first quadrant:

$$
-\frac{11\pi}{6}+2\pi=\frac\pi6.
$$

Thus

$$
\sin\left(-\frac{11\pi}{6}\right)
=\sin\frac\pi6=\frac12.
$$

### Example 13 — Use tangent's shorter period

Evaluate $\tan\frac{17\pi}{3}$ exactly.

**Solution.** Subtract five tangent periods, or $5\pi=\frac{15\pi}{3}$:

$$
\frac{17\pi}{3}-5\pi=\frac{2\pi}{3}.
$$

Therefore

$$
\tan\frac{17\pi}{3}
=\tan\frac{2\pi}{3}
=-\sqrt3.
$$

## 5. Even and odd symmetry

A function is **even** if $f(-x)=f(x)$ for every input in its domain. Its values are unchanged when the input sign is reversed. A function is **odd** if $f(-x)=-f(x)$; reversing the input sign reverses the output sign.

On the unit circle, changing $\theta$ to $-\theta$ reflects the terminal point across the $x$-axis. The horizontal coordinate stays the same and the vertical coordinate changes sign. Therefore

$$
\cos(-x)=\cos x
\quad\text{(cosine is even)},
$$

$$
\sin(-x)=-\sin x
\quad\text{(sine is odd)}.
$$

Since tangent is the quotient of sine and cosine, it is odd wherever it is defined:

$$
\tan(-x)=-\tan x.
$$

The symmetry rules are shortcuts, not new angle measures. They should be applied before evaluating the remaining positive-angle value.

<img src="figures/figure_05_5_even_odd_symmetry.svg" />

*Figure 5.5. Reflection across the x-axis preserves the cosine coordinate and reverses the sine coordinate.*

### Example 14 — Apply cosine's even symmetry

Evaluate $\cos(-\frac\pi3)$ exactly.

**Solution.** Cosine is even, so

$$
\cos\left(-\frac\pi3\right)
=\cos\frac\pi3=\frac12.
$$

### Example 15 — Apply sine's odd symmetry

Evaluate $\sin(-\frac{5\pi}{6})$ exactly.

**Solution.** Sine is odd, so

$$
\sin\left(-\frac{5\pi}{6}\right)
=-\sin\frac{5\pi}{6}
=-\frac12.
$$

### Example 16 — Apply tangent's odd symmetry

Evaluate $\tan(-\frac{3\pi}{4})$ exactly.

**Solution.** Tangent is odd:

$$
\tan\left(-\frac{3\pi}{4}\right)
=-\tan\frac{3\pi}{4}=-(-1)=1.
$$

### Example 17 — Use all three symmetry rules

Suppose $\sin\theta=\frac35$ and $\cos\theta=-\frac45$. Find $\sin(-\theta)$, $\cos(-\theta)$, and $\tan(-\theta)$.

**Solution.** Sine and tangent change sign; cosine does not. First,

$$
\tan\theta=\frac{\sin\theta}{\cos\theta}
=\frac{3/5}{-4/5}=-\frac34.
$$

Therefore

$$
\sin(-\theta)=-\frac35,\qquad
\cos(-\theta)=-\frac45,\qquad
\tan(-\theta)=\frac34.
$$

## 6. Zeros of sine, cosine, and tangent

A **zero** of a function is an input at which its output is zero. On the unit circle, sine is zero when the terminal point lies on the $x$-axis; cosine is zero when it lies on the $y$-axis. Tangent is zero when its numerator is zero and its denominator is nonzero.

In the formulas below, $k$ is any integer. The complete zero sets are

$$
\sin x=0
\quad\Longleftrightarrow\quad
x=k\pi,
$$

$$
\cos x=0
\quad\Longleftrightarrow\quad
x=\frac\pi2+k\pi,
$$

$$
\tan x=0
\quad\Longleftrightarrow\quad
x=k\pi,
\qquad k\in\mathbb Z.
$$

Sine and tangent share the same zeros, but tangent is additionally undefined at the vertical-axis angles $\frac\pi2+k\pi$. A zero is an input with output zero; an undefined input is not a zero.

<img src="figures/figure_05_6_zeros_one_cycle.svg" />

*Figure 5.6. Zeros and tangent exclusions over one complete cycle from zero to two pi.*

### Example 18 — Find the sine zeros in one closed cycle

Find all solutions of $\sin x=0$ in $[0,2\pi]$.

**Solution.** Sine is zero at integer multiples of $\pi$. Within the closed interval, the solutions are

$$
x=0,\quad \pi,\quad 2\pi.
$$

The endpoints represent the same terminal point, but both are included because the interval is closed.

### Example 19 — Find cosine zeros on a symmetric interval

Find all solutions of $\cos x=0$ in $[-\pi,\pi]$.

**Solution.** Set $x=\frac\pi2+k\pi$. The values in the interval are

$$
x=-\frac\pi2,\quad \frac\pi2.
$$

### Example 20 — Find tangent zeros over two turns

Find all solutions of $\tan x=0$ in $[-2\pi,2\pi]$.

**Solution.** Tangent is zero at $x=k\pi$. Taking the integers $k=-2,-1,0,1,2$ gives

$$
-2\pi,\quad -\pi,\quad 0,\quad \pi,\quad 2\pi.
$$

None of these values is an excluded tangent input.

## 7. Sign intervals over repeated cycles

The sign of a trigonometric function is determined by the quadrant of its terminal side. Periodicity repeats the same sign pattern on every cycle. Using $k\in\mathbb Z$, the sign intervals can be written as follows.

For sine,

$$
\sin x>0\text{ on }(2k\pi,(2k+1)\pi),
$$

$$
\sin x<0\text{ on }((2k+1)\pi,(2k+2)\pi).
$$

For cosine,

$$
\cos x>0\text{ on }\left(-\frac\pi2+2k\pi,\frac\pi2+2k\pi\right),
$$

$$
\cos x<0\text{ on }\left(\frac\pi2+2k\pi,\frac{3\pi}2+2k\pi\right).
$$

For tangent,

$$
\tan x>0\text{ on }\left(k\pi,k\pi+\frac\pi2\right),
$$

$$
\tan x<0\text{ on }\left(k\pi-\frac\pi2,k\pi\right).
$$

The endpoints must be handled separately. Sine and cosine are zero at their listed zeros; tangent is zero at $k\pi$ and undefined at $\frac\pi2+k\pi$. An open interval does not include its endpoints.

<img src="figures/figure_05_7_sign_intervals.svg" />

*Figure 5.7. The signs of the three basic functions repeat across the four quadrants of each cycle.*

### Example 21 — Determine the sign of a sine value

Is $\sin\frac{17\pi}{6}$ positive or negative?

**Solution.** Subtract one full turn:

$$
\frac{17\pi}{6}-2\pi=\frac{5\pi}{6}.
$$

The coterminal angle $\frac{5\pi}{6}$ lies in Quadrant II, where sine is positive. Hence the given sine value is positive.

### Example 22 — Determine the sign of a cosine value

Is $\cos\frac{11\pi}{4}$ positive or negative?

**Solution.** Subtract $2\pi$:

$$
\frac{11\pi}{4}-2\pi=\frac{3\pi}{4}.
$$

The angle is in Quadrant II, where cosine is negative. Thus $\cos\frac{11\pi}{4}<0$.

### Example 23 — Determine the sign of a tangent value

Is $\tan(-\frac{7\pi}{6})$ positive or negative?

**Solution.** Add $2\pi$ to obtain the coterminal angle $\frac{5\pi}{6}$ in Quadrant II. Tangent is negative in Quadrant II, so the value is negative.

### Example 24 — Determine all three signs at one input

State the signs of $\sin\frac{19\pi}{4}$, $\cos\frac{19\pi}{4}$, and $\tan\frac{19\pi}{4}$.

**Solution.** Subtract $4\pi$:

$$
\frac{19\pi}{4}-4\pi=\frac{3\pi}{4}.
$$

This is a Quadrant II angle. Therefore sine is positive, cosine is negative, and tangent is negative. All three are defined at this input.

## 8. Domains and ranges

The **domain** is the set of allowable inputs; the **range** is the set of outputs a function can produce. Sine and cosine are defined for every real angle because every real angle determines a point on the unit circle. Each coordinate of a point on the unit circle lies between $-1$ and $1$, inclusive:

$$
\operatorname{Dom}(\sin)=\operatorname{Dom}(\cos)=\mathbb R,
\qquad
\operatorname{Range}(\sin)=\operatorname{Range}(\cos)=[-1,1].
$$

Tangent is undefined when cosine is zero. Its domain excludes the vertical-axis angles, but its range is all real numbers:

$$
\operatorname{Dom}(\tan)
=\mathbb R\setminus\left\{\frac\pi2+k\pi:k\in\mathbb Z\right\},
\qquad
\operatorname{Range}(\tan)=\mathbb R.
$$

A domain restriction and a range restriction are different statements. For tangent, the excluded inputs do not mean that large outputs are excluded: every real output value occurs at some allowable input.

<img src="figures/figure_05_8_domain_range_comparison.svg" />

*Figure 5.8. Sine and cosine are bounded between negative one and one, while tangent has excluded inputs and an unrestricted real range.*

### Example 25 — State the domain and range of cosine

State the domain and range of $f(x)=\cos x$.

**Solution.** Cosine is defined for every real input, and its values are horizontal coordinates on the unit circle. Therefore

$$
\operatorname{Dom}(f)=\mathbb R,
\qquad
\operatorname{Range}(f)=[-1,1].
$$

### Example 26 — Check whether an input is in the tangent domain

Is $x=\frac\pi2$ in the domain of tangent? What about $x=\pi$?

**Solution.** At $\frac\pi2$, cosine is zero, so tangent is undefined and the input is excluded. At $\pi$, cosine is $-1$, so tangent is defined and equals zero.

### Example 27 — Test a proposed sine output

Can $\sin x$ equal $1.4$ for a real input $x$?

**Solution.** No. Sine is a vertical coordinate on the unit circle, so its value is always between $-1$ and $1$. Since $1.4>1$, it is outside the range.

## 9. Key values on one complete cycle

A convenient closed interval for displaying one full sine/cosine cycle is $[0,2\pi]$. Its endpoints have the same terminal point, so the value at $2\pi$ repeats the value at zero. The four quadrantal angles identify the maximum and minimum coordinate values and the zeros of sine and cosine. Tangent is undefined at the two vertical-axis angles.

| Angle $x$ | $0$ | $\frac\pi2$ | $\pi$ | $\frac{3\pi}2$ | $2\pi$ |
|---|---:|---:|---:|---:|---:|
| $\sin x$ | $0$ | $1$ | $0$ | $-1$ | $0$ |
| $\cos x$ | $1$ | $0$ | $-1$ | $0$ | $1$ |
| $\tan x$ | $0$ | undefined | $0$ | undefined | $0$ |

This table summarizes only the quadrantal landmarks. The exact values at $\frac\pi6$, $\frac\pi4$, and $\frac\pi3$ were developed in Chapter 04; their values repeat according to the periods established in this chapter.

<img src="figures/figure_05_9_key_values_one_cycle.svg" />

*Figure 5.9. The quadrantal values summarize one complete cycle and show where tangent is undefined.*

### Example 28 — Evaluate all three functions at three half-pi

Find $\sin\frac{3\pi}{2}$, $\cos\frac{3\pi}{2}$, and $\tan\frac{3\pi}{2}$.

**Solution.** The terminal point is $(0,-1)$. Thus

$$
\sin\frac{3\pi}{2}=-1,
\qquad
\cos\frac{3\pi}{2}=0,
$$

and tangent is undefined because its denominator is zero.

### Example 29 — Evaluate all three functions at a full turn

Find $\sin2\pi$, $\cos2\pi$, and $\tan2\pi$.

**Solution.** The angle $2\pi$ returns to the point $(1,0)$:

$$
\sin2\pi=0,
\qquad
\cos2\pi=1,
\qquad
\tan2\pi=0.
$$

### Example 30 — Use a full-turn shift from a quadrantal angle

Find $\sin\frac{5\pi}{2}$, $\cos\frac{5\pi}{2}$, and state whether $\tan\frac{5\pi}{2}$ is defined.

**Solution.** Since $\frac{5\pi}{2}=\frac\pi2+2\pi$, it is coterminal with $\frac\pi2$. Therefore

$$
\sin\frac{5\pi}{2}=1,
\qquad
\cos\frac{5\pi}{2}=0,
$$

and tangent is undefined.

## 10. A reliable strategy and common errors

For a trigonometric value or property question, use the following order:

1. Identify the function: sine and cosine repeat after $2\pi$; tangent repeats after $\pi$.
2. Reduce the input by the appropriate period, keeping it coterminal with the original angle.
3. If the input is negative, use the even/odd rule only after checking which function is involved.
4. Locate the reduced angle's quadrant or axis to determine the sign, zero, or undefined status.
5. Check the function's domain before evaluating a quotient such as tangent.
6. Use the one-cycle table or exact special-angle values from Chapter 04 when the reduced angle is a standard angle.

Do not treat every trigonometric function as having the same fundamental period. Do not use $\pi$ as a sine or cosine period: a half-turn reverses their signs. Do not call an undefined tangent input a zero. Do not confuse the domain with the range, and do not assume that tangent is bounded by $-1$ and $1$.

### Example 31 — Simplify an expression using three properties

Simplify

$$
\sin(x+2\pi)+\cos(-x)-\tan(x+\pi).
$$

**Solution.** Use the sine period, cosine evenness, and tangent period:

$$
\sin(x+2\pi)=\sin x,\qquad
\cos(-x)=\cos x,\qquad
\tan(x+\pi)=\tan x.
$$

Hence the expression becomes

$$
\sin x+\cos x-\tan x,
$$

for inputs where the tangent terms are defined.

### Example 32 — Combine periodicity and symmetry at a special angle

Let $x=\frac{11\pi}{6}$. Find $\sin(x+2\pi)$, $\cos(-x)$, and $\tan(x+\pi)$.

**Solution.** First use periodicity and symmetry:

$$
\sin(x+2\pi)=\sin x,
\qquad
\cos(-x)=\cos x,
\qquad
\tan(x+\pi)=\tan x.
$$

Since $x=\frac{11\pi}{6}$ is in Quadrant IV with reference angle $\frac\pi6$,

$$
\sin(x+2\pi)=-\frac12,
\qquad
\cos(-x)=\frac{\sqrt3}{2},
\qquad
\tan(x+\pi)=-\frac{\sqrt3}{3}.
$$

## Chapter summary

- A positive number $P$ is a period when shifting the input by $P$ leaves every defined output unchanged. The fundamental period is the least positive period.
- Sine and cosine have fundamental period $2\pi$ radians, or $360^\circ$.
- Tangent has fundamental period $\pi$ radians, or $180^\circ$; it is undefined at $\frac\pi2+k\pi$.
- Sine and cosine values repeat after integer multiples of $2\pi$; tangent values repeat after integer multiples of $\pi$.
- Cosine is even; sine and tangent are odd.
- The zeros of sine and tangent are $k\pi$; the zeros of cosine are $\frac\pi2+k\pi$.
- Sign intervals repeat from cycle to cycle and follow the quadrant sign rules.
- Sine and cosine have domain $\mathbb R$ and range $[-1,1]$. Tangent has domain $\mathbb R\setminus\{\frac\pi2+k\pi:k\in\mathbb Z\}$ and range $\mathbb R$.
- On one cycle, the key quadrantal angles are $0$, $\frac\pi2$, $\pi$, $\frac{3\pi}2$, and $2\pi$.
- Detailed graph construction is the subject of Chapter 06; this chapter establishes the properties that those graphs will display.

---

## Exercises

Use exact values and interval notation where appropriate. Unless a degree measure is written explicitly, angles are in radians. Let $k\in\mathbb Z$ whenever an integer parameter is needed.

1. A repeating process has a fundamental period of 6 seconds. State two other positive periods.
2. Explain why $f(x)=x^2$ cannot have a positive period.
3. If a function has fundamental period 4, is 12 a period? Is it the fundamental period?
4. Evaluate $\sin\frac{19\pi}{6}$ exactly.
5. Evaluate $\cos\left(-\frac{17\pi}{3}\right)$ exactly.
6. Evaluate $\cos405^\circ$ exactly.
7. State the value of $\cos(x+\pi)$ in terms of $\cos x$.
8. State the fundamental period of tangent in radians and degrees.
9. Evaluate $\tan\left(\frac{11\pi}{6}+2\pi\right)$ exactly.
10. List all values in $[-\pi,2\pi]$ at which tangent is undefined.
11. Express $\sin(\theta-4\pi)$ and $\cos(\theta+8\pi)$ in terms of $\theta$.
12. Evaluate $\sin\left(-\frac{7\pi}{6}\right)$ exactly.
13. Evaluate $\tan\frac{20\pi}{3}$ exactly.
14. Evaluate $\cos\left(-\frac{2\pi}{3}\right)$ exactly.
15. Evaluate $\sin\left(-\frac{7\pi}{4}\right)$ exactly.
16. Evaluate $\tan\left(-\frac{5\pi}{6}\right)$ exactly.
17. Suppose $\cos\theta=-\frac5{13}$ and $\sin\theta=\frac{12}{13}$. Find $\sin(-\theta)$, $\cos(-\theta)$, and $\tan(-\theta)$.
18. Find all solutions of $\sin x=0$ in $[-\pi,2\pi]$.
19. Find all solutions of $\cos x=0$ in $[0,2\pi]$.
20. Find all solutions of $\tan x=0$ in $[-3\pi,\pi]$.
21. Is $\sin\frac{23\pi}{6}$ positive or negative?
22. Is $\cos\frac{13\pi}{4}$ positive or negative?
23. Is $\tan\frac{11\pi}{4}$ positive or negative?
24. State the signs of sine, cosine, and tangent at $x=-\frac{11\pi}{4}$.
25. State the domain and range of $f(x)=\sin x$.
26. State the domain of tangent using set notation.
27. Can $\cos x$ equal $2.2$ for a real input? Explain.
28. Find $\sin\pi$, $\cos\pi$, and $\tan\pi$.
29. Find $\sin\frac\pi2$, $\cos\frac\pi2$, and state whether $\tan\frac\pi2$ is defined.
30. Find the exact sine, cosine, and tangent values at $\frac{2\pi}{3}$.
31. Simplify $\cos(x-2\pi)+\sin(-x)+\tan(x-3\pi)$, stating any domain condition.
32. Let $\theta=\frac{7\pi}{6}$. Find $\cos(-\theta)$, $\sin(\theta+2\pi)$, and $\tan(\theta-\pi)$.

## Selected answers

1. For example, 12 seconds and 18 seconds.
2. If $P>0$ were a period, $(x+P)^2=x^2$ would require $2Px+P^2=0$ for every real $x$, which is impossible.
3. Yes; 12 is three times the fundamental period, but it is not the least positive period.
4. $-\frac12$.
5. $\frac12$.
6. $\frac{\sqrt2}{2}$.
7. $\cos(x+\pi)=-\cos x$.
8. $\pi$ radians or $180^\circ$.
9. $-\frac{\sqrt3}{3}$.
10. $-\frac\pi2$, $\frac\pi2$, $\frac{3\pi}2$.
11. Both are unchanged: $\sin(\theta-4\pi)=\sin\theta$ and $\cos(\theta+8\pi)=\cos\theta$.
12. $\frac12$.
13. $-\sqrt3$.
14. $-\frac12$.
15. $\frac{\sqrt2}{2}$.
16. $\frac{\sqrt3}{3}$.
17. $\sin(-\theta)=-\frac{12}{13}$, $\cos(-\theta)=-\frac5{13}$, $\tan(-\theta)=\frac{12}{5}$.
18. $-\pi$, $0$, $\pi$, $2\pi$.
19. $\frac\pi2$, $\frac{3\pi}2$.
20. $-3\pi$, $-2\pi$, $-\pi$, $0$, $\pi$.
21. Negative; $\frac{23\pi}{6}$ is coterminal with $\frac{11\pi}{6}$ in Quadrant IV.
22. Negative; $\frac{13\pi}{4}$ is coterminal with $\frac{5\pi}{4}$ in Quadrant III.
23. Negative; $\frac{11\pi}{4}$ is coterminal with $\frac{3\pi}{4}$ in Quadrant II.
24. Sine negative, cosine negative, tangent positive; the coterminal angle is $\frac{5\pi}{4}$.
25. Domain $\mathbb R$; range $[-1,1]$.
26. $\mathbb R\setminus\{\frac\pi2+k\pi:k\in\mathbb Z\}$.
27. No; cosine's range is $[-1,1]$.
28. $0$, $-1$, $0$.
29. $1$, $0$; tangent is undefined.
30. $\sin\frac{2\pi}{3}=\frac{\sqrt3}{2}$, $\cos\frac{2\pi}{3}=-\frac12$, $\tan\frac{2\pi}{3}=-\sqrt3$.
31. $\cos x-\sin x+\tan x$, for $x\ne\frac\pi2+k\pi$.
32. $\cos(-\theta)=-\frac{\sqrt3}{2}$, $\sin(\theta+2\pi)=-\frac12$, $\tan(\theta-\pi)=\frac{\sqrt3}{3}$.
