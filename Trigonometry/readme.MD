# Math-Atlas — Trigonometry

**Status:** 12-chapter core roadmap + Chapter 13 advanced extension; Chapter 01 prepared for review (v1.3 — MathJax delimiter convention corrected)  
**Prepared:** 2026-12-06  
**Position in the Math-Atlas sequence:** Foundations → Algebra → Geometry → **Trigonometry** → subsequent advanced volumes

## Purpose and scope

This volume develops trigonometry from angle measurement and right-triangle ratios to the unit circle, trigonometric functions, graphs, identities, equations, inverse functions, and applications. It is designed to follow Geometry and the completed Algebra volume while preparing the reader for later calculus courses.

The roadmap has two simultaneous goals:

1. Provide a coherent textbook progression in 12 core chapters, with each chapter building on the preceding chapters.
2. Cover the existing **College Trigonometry** course pathway (Course 14) without leaving its current 22 topic labels out of the 12-chapter core. The existing course pathway groups those topics into five phases; a mapping is provided below.
3. Offer **Chapter 13 — Fourier Series and Harmonic Analysis** as an optional advanced extension. It is conceptually connected to periodic trigonometric functions, but it is not part of the standard College Trigonometry pathway and should be taught only after the required calculus and infinite-series prerequisites.

This is a working curriculum plan, not a claim that the chapter titles or boundaries are permanently fixed. The chapter sequence is recommended for the Math-Atlas book; the five course phases remain a separate progression layer for the practice-course selector.

## Production status

| Item | Status |
|---|---|
| Volume roadmap | 12-chapter core plus optional advanced Fourier Chapter 13; v1.3 |
| Chapter 01 — Angle Measurement: Degrees and Radians | Prepared; awaiting Leo’s content and Math-Atlas renderer review |
| Chapter 01 text | 11 main sections, 28 worked examples, 32 exercises, selected answers |
| Chapter 01 figures | 8 branded, editable SVG figures; 1440×960 PNG previews and contact sheet generated |
| Static package QA | SVG XML parsing, figure-reference resolution, ZIP CRC, byte-identical Markdown-in-ZIP, and `$...$` / `$$...$$` delimiter checks passed |
| Live Math-Atlas renderer | Not tested |
| Local Git worktree | Not accessed or changed |

Chapter 01 deliverables are `01_Angle_Measurement_Degrees_and_Radians.MD`, `01_Angle_Measurement_Degrees_and_Radians_SVG.zip`, and `Trigonometry_01_Contact_Sheet.png` in `/Trigonometry/`.

## Prerequisites and boundaries

### Expected prior knowledge

- **From Algebra:** function notation, evaluating and comparing functions, solving and rearranging equations, factoring, manipulating rational expressions, and working with radicals.
- **From Geometry:** angle measure, similarity, the Pythagorean theorem, right-triangle structure, circle vocabulary, and basic arc/sector geometry.

The opening chapters briefly recall only the geometric or algebraic facts needed to introduce trigonometry. They should not reproduce the full proofs and treatments already developed in the earlier volumes.

### Boundaries with other volumes

- Geometry develops the Pythagorean theorem, special right triangles, and circle/sector geometry. Trigonometry uses these as prerequisites and revisits arc length and sector area specifically through radian measure; it does not repeat the Geometry proofs.
- Algebra supplies the function and equation skills used throughout the volume. Trigonometry introduces sine, cosine, and tangent as functions and then studies their special behavior.
- Derivatives, integrals, differential equations, and calculus-based oscillation models belong to later volumes. Angular motion in the 12-chapter core is limited to constant angular velocity and elementary rate relationships. Fourier analysis is treated separately in Chapter 13 as an advanced extension, after students have studied integration and infinite series.

## Twelve-chapter roadmap

### Chapter 01 — Angle Measurement: Degrees and Radians

**Purpose:** Establish a consistent language for measuring rotation and prepare the reader for the unit circle.

Core topics:
- Positive and negative angles; initial and terminal sides; standard position.
- Degree measure and a full revolution.
- Radian measure, including the definition based on arc length divided by radius.
- Degree-to-radian and radian-to-degree conversion.
- Coterminal angles and equivalent angle measures.

**Key outcomes:** Convert angle measures accurately, identify coterminal angles, and explain why radians are the natural unit for circular formulas.

**Suggested figures:** Degree/radian comparison; one-radian angle; positive, negative, and coterminal angles.

### Chapter 02 — Trigonometric Ratios in Right Triangles

**Purpose:** Introduce sine, cosine, and tangent as ratios of side lengths.

Core topics:
- Opposite, adjacent, and hypotenuse relative to a chosen acute angle.
- Definitions of sine, cosine, and tangent.
- Choosing the correct ratio from the known and unknown sides.
- Finding missing side lengths and acute angles in right triangles.
- Angles of elevation and depression in simple applications.

**Key outcomes:** Select and evaluate the appropriate trigonometric ratio and solve a right triangle when enough information is given.

**Suggested figures:** A consistently labeled right triangle; two applied angle-of-elevation/depression diagrams.

### Chapter 03 — The Unit Circle and Trigonometric Functions

**Purpose:** Extend trigonometry beyond acute angles and define sine and cosine for any real angle.

Core topics:
- The unit circle centered at the origin.
- The terminal point corresponding to an angle.
- The coordinate definition: cosine as the x-coordinate and sine as the y-coordinate.
- Tangent as the ratio of sine to cosine where cosine is nonzero.
- Signs of trigonometric functions in the four quadrants.
- Angles on the axes and values where tangent is undefined.

**Key outcomes:** Locate terminal points, read sine and cosine from coordinates, determine signs by quadrant, and distinguish defined from undefined tangent values.

**Suggested figures:** A fully labeled unit circle; quadrant sign chart; examples of terminal points in all four quadrants.

### Chapter 04 — Reference Angles and Exact Special-Angle Values

**Purpose:** Make exact values accessible without relying on decimal calculators.

Core topics:
- Reference angles and their relationship to angles in each quadrant.
- Symmetry of the unit circle.
- Exact sine and cosine values for the standard angles based on 30°, 45°, and 60° triangles.
- Exact tangent values at special angles.
- Using reference angles and quadrant signs to evaluate trigonometric expressions.

**Key outcomes:** Evaluate standard-angle expressions exactly and use reference angles to find values for angles outside the first quadrant.

**Suggested figures:** Reference-angle constructions in four quadrants; a special-angle unit-circle diagram; a compact exact-value table.

### Chapter 05 — Periodicity and Properties of Trigonometric Functions

**Purpose:** Explain the repeating and symmetric behavior of trigonometric functions before graph transformations are introduced.

Core topics:
- Periodic functions and the period of sine, cosine, and tangent.
- Repetition of trigonometric values after full rotations.
- Even and odd symmetry where applicable.
- Zeros, sign intervals, and key values on a cycle.
- Domain and range of the basic sine, cosine, and tangent functions.

**Key outcomes:** Determine periods and basic function properties from definitions and unit-circle reasoning.

**Suggested figures:** One-cycle angle/value diagrams; symmetry illustrations for sine and cosine; a comparison of the periods of sine and tangent.

### Chapter 06 — Graphs of Sine, Cosine, and Tangent

**Purpose:** Connect the unit-circle definitions to the standard function graphs.

Core topics:
- Constructing and interpreting the graphs of y = sin x and y = cos x.
- Constructing and interpreting the graph of y = tan x.
- Intercepts, zeros, maxima, minima, and period.
- Domain and range as visible graph properties.
- Vertical asymptotes and excluded inputs for tangent.

**Key outcomes:** Sketch and interpret the three basic trigonometric graphs and read important features from them.

**Suggested figures:** Separate sine, cosine, and tangent graphs with aligned angle axes; a direct sine/cosine comparison.

### Chapter 07 — Transformations of Trigonometric Graphs

**Purpose:** Show how parameters change the shape and position of trigonometric graphs.

Core topics:
- Vertical stretch and compression; amplitude for sine and cosine.
- Horizontal stretch and compression and the resulting period.
- Trigonometric graph transformations, including phase shifts and horizontal translations.
- Vertical translations and midlines.
- Reflections and combined transformations.
- Reading parameters from an equation and building an equation from a graph.

Use a consistent form such as y = A sin(B(x − C)) + D, with the meanings of A, B, C, and D stated explicitly. Treat tangent separately where amplitude is not applicable.

**Key outcomes:** Describe transformations, determine amplitude and period when appropriate, identify phase shifts, and write equations for transformed graphs.

**Suggested figures:** A base curve beside one transformed curve; a phase-shift comparison; a parameter-by-parameter transformation sequence.

### Chapter 08 — Fundamental Trigonometric Identities

**Purpose:** Develop identities as statements that hold for every input in their common domains.

Core topics:
- Reciprocal identities.
- Quotient identities.
- Pythagorean identities and rearrangements.
- Simplifying trigonometric expressions.
- Verifying identities using valid algebraic transformations.
- Recognizing domain restrictions and values where expressions are undefined.

**Key outcomes:** Use fundamental identities to simplify expressions and verify identities without treating an equation that is true for only some inputs as an identity.

**Suggested figures:** A unit-circle explanation of sin²x + cos²x = 1; an identity relationship map; worked algebraic verification laid out line by line.

### Chapter 09 — Sum, Difference, and Double-Angle Identities

**Purpose:** Extend the fundamental identities to relationships between different angles.

Core topics:
- Sine addition and subtraction formulas.
- Cosine addition and subtraction formulas, emphasizing the cosine subtraction formula in the course pathway.
- Tangent addition/subtraction where appropriate and where denominators are defined.
- Double-angle formulas, emphasizing the cosine double-angle identity and its equivalent forms.
- Exact-value and expression-simplification applications.

**Key outcomes:** Select and apply the correct compound-angle or double-angle identity and explain how equivalent forms can be useful in different problems.

**Suggested figures:** A geometric angle-addition illustration; a diagram linking an angle with its double; a comparison of equivalent cosine double-angle forms.

### Chapter 10 — Trigonometric Equations

**Purpose:** Use functions, identities, and periodicity to solve equations involving trigonometric expressions.

Core topics:
- Solving basic equations such as sin x = k, cos x = k, and tan x = k.
- Finding all solutions in a specified interval.
- Writing general solution families using periodicity.
- Solving equations by factoring or using fundamental identities.
- Checking solutions against domain restrictions and the original equation.
- Interpreting solutions graphically as intersections.

**Key outcomes:** Distinguish a solution on an interval from the complete family of solutions and verify solutions in the original equation.

**Suggested figures:** Horizontal-line intersections with sine/cosine graphs; tangent solutions across repeated periods; a unit-circle solution set.

### Chapter 11 — Inverse Trigonometric Functions

**Purpose:** Recover angles from trigonometric ratios while respecting the principal-value ranges.

Core topics:
- Why trigonometric functions need restricted domains to have inverse functions.
- Definitions and principal ranges of arcsine, arccosine, and arctangent.
- Evaluating inverse trigonometric expressions.
- Compositions of trigonometric and inverse trigonometric functions.
- Solving for an angle from a known ratio, including calculator use and unit settings.

**Key outcomes:** Evaluate inverse functions correctly, state principal values, and avoid confusing an inverse function with a reciprocal.

**Suggested figures:** Restricted sine/cosine/tangent branches; principal-value range diagrams; a right triangle with an inverse-trig angle calculation.

### Chapter 12 — Trigonometry in Triangles, Circles, and Motion

**Purpose:** Bring the volume's ideas together in geometric and physical applications.

Core topics:
- Law of Sines and its use in solving non-right triangles.
- The ambiguous case of the Law of Sines and the possible number of triangles.
- Law of Cosines and its relationship to the Pythagorean theorem.
- Triangle area using two sides and the included angle.
- Arc length and sector area using radian measure.
- Angular displacement and constant angular velocity; interpreting angular velocity in radians per unit time.
- Multi-step modelling problems that select the appropriate trigonometric tool.

**Key outcomes:** Solve appropriate non-right triangles, compute areas and circular measures from radians, and model constant angular motion.

**Suggested figures:** Law-of-Sines and Law-of-Cosines triangle diagrams; an ambiguous-case comparison; a sector annotated with radius and central angle; a rotating point with angular displacement and angular velocity.

## Chapter 13 — Fourier Series and Harmonic Analysis (Advanced Extension)

**Status and placement:** Optional advanced extension; not part of the 12-chapter core or the existing College Trigonometry Course 14 mapping. Although Fourier series are built from sine and cosine functions, a mathematically sound treatment requires integration and ideas from infinite series and convergence. Place this chapter after an introductory course in integral calculus and infinite series—not immediately after Chapter 12 in a first-pass trigonometry course.

**Purpose:** Show how suitable periodic functions can be represented or approximated by sums of sinusoidal components, connecting trigonometry with calculus, analysis, and signal modelling.

Core topics:
- Periodic functions and the idea of decomposing a periodic signal into harmonics.
- Orthogonality of sine and cosine functions over a suitable interval.
- Fourier coefficients and their integral formulas.
- Construction and interpretation of a Fourier series.
- Fourier series of even and odd functions; symmetry and coefficient simplification.
- Half-range sine and cosine expansions.
- Piecewise-defined periodic functions and convergence at points of continuity and jump discontinuity.
- The Gibbs phenomenon at jump discontinuities, introduced qualitatively.
- Applications to sound, signal decomposition, vibration, and wave models.

**Key outcomes:** Explain the role of harmonics, calculate Fourier coefficients for standard examples, construct basic Fourier series, use symmetry to simplify calculations, and interpret convergence with appropriate qualifications.

**Prerequisites:** Trigonometric functions and identities (Chapters 03–09), definite integrals and basic integration techniques, and introductory infinite series with a first understanding of convergence. More advanced convergence theorems belong to a later Analysis course.

**Suggested figures:** A periodic waveform beside its first few harmonic components; orthogonality sketches; partial sums approaching a piecewise periodic function; a qualitative illustration of overshoot near a jump.

## Alignment with the existing College Trigonometry pathway

The current Course 14 pathway lists 22 topic labels across five phases. The proposed book chapters cover all of them as follows:

| Existing course phase | Course topics | Book chapters |
|---|---|---|
| 1 — Angles and unit-circle foundations | Degree-radian conversion; unit circle; reference angles; trigonometric ratios; tangent values; tangent special angles | 01–04 |
| 2 — Identities and periodic behavior | Identities; periodicity; sine addition formula; cosine subtraction formula; cosine double-angle identity | 05, 08–09 |
| 3 — Equations, graphs, and inverse functions | Trigonometric equations; trigonometric graphs; graph transformations; phase shifts; inverse trigonometric functions | 06–07, 10–11 |
| 4 — Triangle and geometric applications | Sine rule; cosine rule; area using sine; arc length; sector area | 12 |
| 5 — Angular motion applications | Angular velocity | 12 |

This mapping preserves the existing five-phase course taxonomy while distributing the topics across 12 textbook chapters in prerequisite order. The book's chapter order should take priority for exposition; the course selector may retain its phase grouping.


## Production log

### 2026-12-06 — Chapter 01 prepared; MathJax formatting corrected (v1.3)

- Prepared `01_Angle_Measurement_Degrees_and_Radians.MD` with 11 main sections, 28 worked examples, 32 exercises, and selected answers.
- Produced 8 editable Math-Atlas SVG figures covering directed rotations, degree measure, the radian definition, radian landmarks, degree/radian conversion, coterminal angles, arc length, and sector area.
- Rendered all eight SVGs to 1440×960 PNG previews and assembled `Trigonometry_01_Contact_Sheet.png`. The contact sheet and selected full-size figures were visually inspected; several label/geometry issues found during inspection were corrected before packaging.
- Static QA passed: all SVGs parse as XML, all eight Markdown image references resolve, ZIP CRC check passes, and the Markdown inside the ZIP is byte-identical to the standalone chapter file. Math formatting is now confirmed to use `$...$` inline and standalone `$$` display delimiters only.
- The chapter is a prepared draft, not yet accepted. Live Math-Atlas import/rendering and the user's local Git worktree have not been tested or changed.

### 2026-12-06 — Chapter 01 math delimiter correction (v1.3)

- Corrected the chapter Markdown to the Math-Atlas convention: `$...$` for inline mathematics and standalone `$$` delimiters for display mathematics. Removed all `\(...\)` and `\[...\]` delimiters.
- Rewrote the five figure captions that contained inline equations so that captions remain plain prose, as required by the established figure-caption convention.
- Rebuilt the SVG ZIP with the corrected chapter Markdown and the same eight SVG source files. The standalone Markdown and ZIP-root Markdown are byte-identical.
- Confirmed there are no remaining `\(`, `\)`, `\[`, or `\]` math delimiters in the chapter source. Live Math-Atlas renderer testing remains pending.

## Recommended teaching and assessment pattern

Each chapter should ordinarily include:

1. A short motivation and a precise definition of the new ideas.
2. Worked examples that progress from direct evaluation to interpretation and multi-step reasoning.
3. Clear explanations of common errors, especially degree/radian confusion, quadrant signs, tangent's domain, phase-shift direction, identity domain restrictions, and principal values of inverse functions.
4. A mix of symbolic, graphical, geometric, and applied exercises.
5. A selected-answer section that makes independent checking possible.
6. Branded SVG figures using the Math-Atlas visual system, with labels that identify exactly which point, angle, side, curve, or parameter each annotation refers to.

A practical initial target is roughly 25–30 worked examples and 30–36 exercises per chapter, adjusted to the chapter's mathematical load rather than enforced mechanically. Figure count should also follow instructional need; use enough diagrams to clarify distinct concepts without padding the volume with repetitive figures.

## Math-Atlas figure and notation conventions

### Markdown mathematics convention

- Use `$...$` for every inline mathematical expression, symbol sequence, or equation in chapter Markdown.
- Use `$$` on its own line before and after every displayed equation or aligned derivation. Keep the mathematical source between those delimiter lines.
- Do **not** use `\(...\)` or `\[...\]` in Math-Atlas chapter Markdown. Those delimiters are not the project convention and may not render consistently in the target Markdown pipeline.
- Keep figure captions as ordinary prose without inline or display math delimiters. Explain the mathematical relationship in words; the SVG itself may contain the necessary mathematical labels.
- Preserve LaTeX commands inside the dollar delimiters (for example, `\frac`, `\theta`, `\pi`, `\sqrt`, and `\text`).

- Use the established Math-Atlas visual system: 960×640 SVG viewBox, semantic palette, subtle diagonal watermark, footer signature, `<title>`, `<desc>`, creator metadata, and unique per-file IDs.
- Use coordinate grids and axes for function graphs; use clean geometric diagrams for triangles and circles rather than forcing graph-paper backgrounds into every figure.
- Labels must name the exact object they refer to and remain clear of sides, arcs, points, tick marks, asymptotes, and other annotations.
- Distinguish angle measure in degrees from radians explicitly. Use radians in formulas such as s = rθ and A = (1/2)r²θ, and state that θ is in radians.
- Use consistent notation: sin x, cos x, tan x; arcsin x, arccos x, arctan x (or the equivalent inverse-function notation) with principal ranges stated when needed.
- Keep captions as ordinary prose and avoid inline math in figure captions, following the established Math-Atlas convention.

## Recommended production order

Prepare and review the volume in numerical order, beginning with Chapters 01–04 as the foundational unit-circle sequence. Then proceed through periodicity/graphs (05–07), identities (08–09), equations and inverse functions (10–11), and applications (12). Preserve the chapter-and-`figures/` ZIP structure used by Geometry, with the standalone Markdown synchronized byte-for-byte with the Markdown at the ZIP root.

**Next production step:** review Chapter 01 — *Angle Measurement: Degrees and Radians* — in the Math-Atlas renderer, then proceed to Chapter 02 — *Trigonometric Ratios in Right Triangles*. Keep Chapter 13 documented as an advanced extension for a later point in the wider Math-Atlas sequence, after integral calculus and infinite series.
