# Math-Atlas — Geometry

Geometry is the study of shape, size, position, spatial relationships, and the logical structure of geometric statements. This volume develops Euclidean geometry from its foundational objects and angle relationships toward triangles, polygons, circles, measurement, transformations, and coordinate methods.

The volume is designed to be read progressively. Definitions and assumptions come before theorems; diagrams support understanding but do not replace mathematical justification.

## Volume status

| Item | Status |
|---|---|
| Volume | Geometry |
| First chapter | Chapter 01 — Euclidean Foundations: Points, Lines, Segments, and Angles |
| Chapter 01 content | Prepared; awaiting the user's review and acceptance |
| Figure standard | Math-Atlas Graph Design System v1.0 |
| Live renderer verification | Not yet performed |

## Chapter roadmap

The following sequence is the working curriculum plan. Chapter titles and boundaries may be refined as the volume develops.

| Chapter | Working title | Main topics |
|---:|---|---|
| 01 | Euclidean Foundations: Points, Lines, Segments, and Angles | Basic objects, distance, segment addition, midpoints, angle measure, angle pairs, perpendicular and parallel lines, transversals, introductory proof |
| 02 | Triangles: Angle Sum and Congruence | Triangle classification, interior and exterior angles, congruence criteria, corresponding parts, proof applications |
| 03 | Triangle Relationships and Special Segments | Isosceles and equilateral triangles, inequalities, medians, altitudes, angle bisectors, perpendicular bisectors, centers of a triangle |
| 04 | Quadrilaterals and Polygons | Polygon angle sums, regular polygons, parallelograms, rectangles, rhombi, squares, trapezoids, and their properties |
| 05 | Perimeter and Area of Plane Figures | Perimeter, area formulas, composite figures, algebraic measurement problems, units and scale |
| 06 | Similarity and Scale | Similar figures, similarity criteria, scale factors, proportional lengths, indirect measurement |
| 07 | Right Triangles and the Pythagorean Theorem | Pythagorean theorem and converse, special right triangles, distance applications |
| 08 | Circles and Their Geometry | Chords, radii, diameters, arcs, central and inscribed angles, tangents, secants, circumference and area |
| 09 | Coordinate Geometry | Distance and midpoint formulas, slopes, equations of lines, geometric proofs on the coordinate plane |
| 10 | Geometric Transformations and Symmetry | Translations, rotations, reflections, dilations, compositions, line and rotational symmetry |
| 11 | Surface Area and Volume | Prisms, cylinders, pyramids, cones, spheres, composite solids, dimensional analysis |
| 12 | Geometric Constructions and Proof | Classical constructions, loci, construction arguments, multi-step Euclidean proofs, synthesis problems |

## Folder structure

```text
Geometry/
│
├── README.md
├── 01_Euclidean_Foundations_Points_Lines_Segments_and_Angles.MD
├── 01_Euclidean_Foundations_Points_Lines_Segments_and_Angles_SVG.zip
├── Geometry_01_Contact_Sheet.png       # QA preview; not a chapter figure
│
└── [future chapter files]
```

Each chapter ZIP follows the Math-Atlas chapter package convention:

```text
Chapter_Name_SVG.zip
│
├── Chapter_Name.MD
└── figures/
    ├── figure_XX_1_descriptive_name.svg
    ├── figure_XX_2_descriptive_name.svg
    └── ...
```

The Markdown file is at the archive root so its relative image references resolve beside it. Chapter SVGs are the publication figures. PNG files may be generated separately for contact sheets and visual quality checks; they are not substitutes for the SVGs in the chapter package.

## Figure and visual identity standard

All new Geometry diagrams and graphs use **Math-Atlas Graph Design System v1.0**, unless a later approved version supersedes it.

- Standard SVG canvas: `viewBox="0 0 960 640"`.
- Use the semantic Math-Atlas palette: Atlas Navy `#16324F`, Function Blue `#2878B5`, Comparison Orange `#E58A2B`, Region Teal `#2A9D8F`, Critical Coral `#C4514A`, Model Purple `#7562A8`, Slate `#64748B`, and Grid `#DCE4EB`, with the specified pale canvas and white plot area.
- Include the repeated diagonal `MATH-ATLAS` watermark behind the figure content, the footer graph-mark and wordmark, SVG `<title>` and `<desc>`, and creator metadata identifying Math-Atlas where supported.
- Keep labels, angle arcs, tick marks, congruence marks, right-angle markers, and dimension annotations legible and geometrically accurate. Avoid overlaps between labels, construction lines, captions, and explanatory callouts.
- Distinguish mathematical meaning with line styles and markers as well as color. For example, a dashed construction line must not be the only cue for a logically different kind of line if a second visual cue is needed.
- Captions are plain descriptive prose and do not contain math delimiters. Use numbered figure names and captions consistently within each chapter.

The watermark and footer communicate attribution and reinforce the visual identity; they do not prevent copying of an editable SVG. The layout, palette, plotting conventions, and emblem should remain recognizable even if the watermark is removed.

## Mathematical writing and rendering conventions

Follow the repository-wide mathematical conventions and the current Math-Atlas rules recorded in `CHAT_HANDOFF_GOLNAR.md` and `ALGEBRA_CONVENTIONS.MD`.

- Use `$...$` for inline mathematics. Put one ordinary space between surrounding prose and the complete inline math span: `The length is $AB$ units.` Do not add padding inside the delimiters.
- Keep a mathematical minus sign or subtraction operator inside the same math span, such as `$-x$` or `$a-b$`. A prose dash stays outside and is separated from math: `- $q$`.
- Keep ordinal suffixes outside the math span with a space: `$N$ th`, not `$N$th`.
- For display mathematics, put a blank line before and after the block. Put each `$$` delimiter alone on its own line, with the formula immediately following the opening delimiter and the closing delimiter immediately after the formula's final line. Do not put blank lines inside the block.
- When braces are visible mathematical set delimiters, use `\lbrace` and `\rbrace`. Preserve ordinary TeX grouping braces in commands and environments.
- Do not put `$...$` math delimiters in figure captions. Use the chapter's established HTML image form for SVG figures, for example:

  ```html
  <img src="figures/figure_01_1_basic_geometric_objects.svg" />
  ```

- Preserve code blocks exactly unless a change is explicitly requested. Never apply global mathematical-formatting replacements inside code fences.

## Chapter authoring and quality checks

For each new chapter:

1. State prerequisites, learning objectives, definitions, assumptions, and notation before relying on them.
2. Develop concepts in a logical progression, using worked examples with justified steps.
3. Include exercises with a balanced mix of computation, explanation, diagram interpretation, and proof or application.
4. Add only figures that improve understanding. Number each figure, give it a descriptive filename, insert the matching relative SVG path, and add a plain-text caption.
5. Check mathematical correctness, theorem assumptions, units, labels, and whether a diagram could misleadingly imply an unstated fact.
6. Audit inline and display math against the conventions above; verify that every display delimiter is correctly placed and paired.
7. Parse every SVG as XML, render it to PNG for visual inspection, and check for clipped labels, overlaps, unreadable text, incorrect marks, and missing Math-Atlas branding.
8. Check that all referenced SVG paths exist, that the ZIP contains the Markdown file and adjacent `figures/` directory, and that the Markdown inside the ZIP matches the standalone chapter file.
9. Record what was tested and what was not. A static check is not a live Math-Atlas renderer test; do not claim renderer acceptance until the chapter has actually been imported and reviewed there.

## Prerequisites and connections

Geometry draws on arithmetic, algebraic manipulation, ratios, equations, functions, coordinate systems, and deductive reasoning. Coordinate and algebraic methods from the Algebra volume will be used when they clarify a geometric relationship. Formal trigonometric ratios and identities are developed in the separate Trigonometry volume; Geometry may introduce right-triangle context without duplicating that volume's full treatment.

## Current chapter

**Chapter 01 — Euclidean Foundations: Points, Lines, Segments, and Angles**

The chapter introduces points, lines, planes, segments, rays, distance, segment addition, midpoints, angle measure and classification, angle addition and bisectors, complementary and supplementary angles, linear pairs, vertical angles, perpendicular lines, parallel lines, transversals, and introductory deductive proof.

Its current package contains eight branded SVG diagrams. The chapter and its diagrams have been prepared and placed in this folder; user review and live-renderer verification remain pending.

---

**Next planned chapter:** Chapter 02 — Triangles: Angle Sum and Congruence.
