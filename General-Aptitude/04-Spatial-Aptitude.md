# GATE DA General Aptitude — Spatial Aptitude: A Complete Beginner's Guide

> **Who this chapter is for.** A student who wants to prepare for GATE Data Science and Artificial Intelligence (DA), who finds visual reasoning difficult, and who wants every spatial concept — from paper folding to cube nets — explained from zero, with clear ASCII diagrams and step-by-step examples. You do not need to be good at drawing.
>
> **How to read it.** Read the parts in order. Part 0 explains what spatial aptitude is and how GATE tests it. Parts 1–4 cover the syllabus topics one by one. Each part builds intuition first, then shows formal rules, worked examples, common mistakes, and a practice set. Do the practice sets only after reading the rules. Then check Part 6 (answer key), which explains every solution in detail. Use Appendix A as a quick reference card.

---

## Table of Contents

- [Part 0 — What Spatial Aptitude Is, and How GATE Tests It](#part-0--what-spatial-aptitude-is-and-how-gate-tests-it)
- [Part 1 — Transformation of Shapes](#part-1--transformation-of-shapes)
  - [1.1 What Spatial Reasoning Is](#11-what-spatial-reasoning-is)
  - [1.2 Two-Dimensional Shapes and Three-Dimensional Objects](#12-two-dimensional-shapes-and-three-dimensional-objects)
  - [1.3 Translation](#13-translation)
  - [1.4 Rotation (Clockwise and Anticlockwise)](#14-rotation-clockwise-and-anticlockwise)
  - [1.5 Scaling](#15-scaling)
  - [1.6 Reflection and Mirroring](#16-reflection-and-mirroring)
  - [1.7 Combining Transformations](#17-combining-transformations)
  - [1.8 Identifying Equivalent Shapes](#18-identifying-equivalent-shapes)
  - [1.9 Identifying Transformed Shapes](#19-identifying-transformed-shapes)
  - [1.10 Orientation and Symmetry](#110-orientation-and-symmetry)
- [Part 2 — Assembling and Grouping](#part-2--assembling-and-grouping)
- [Part 3 — Paper Folding and Cutting](#part-3--paper-folding-and-cutting)
  - [3.1 Basic Paper Folding](#31-basic-paper-folding)
  - [3.2 Multiple Folds](#32-multiple-folds)
  - [3.3 Paper Cutting](#33-paper-cutting)
  - [3.4 Hole Punching: Counting the Holes](#34-hole-punching-counting-the-holes)
  - [3.5 Where Do the Holes Appear? Locating the Pattern](#35-where-do-the-holes-appear-locating-the-pattern)
  - [3.6 How Folds Affect the Final Shape](#36-how-folds-affect-the-final-shape)
  - [3.7 Symmetry in Folded Paper](#37-symmetry-in-folded-paper)
- [Part 4 — Patterns in Two and Three Dimensions](#part-4--patterns-in-two-and-three-dimensions)
  - [4.1 Two-Dimensional Visual Sequences](#41-two-dimensional-visual-sequences)
  - [4.2 Three-Dimensional Visual Sequences](#42-three-dimensional-visual-sequences)
  - [4.3 Shape Progression](#43-shape-progression)
  - [4.4 Rotational Patterns](#44-rotational-patterns)
  - [4.5 Symmetry Patterns](#45-symmetry-patterns)
  - [4.6 Cube-Based Reasoning](#46-cube-based-reasoning)
  - [4.7 Nets of Cubes and Cuboids](#47-nets-of-cubes-and-cuboids)
  - [4.8 Identifying Opposite and Adjacent Faces](#48-identifying-opposite-and-adjacent-faces)
  - [4.9 Visualizing Objects from Different Perspectives](#49-visualizing-objects-from-different-perspectives)
  - [4.10 Counting Visible and Hidden Faces; Basic Orientation](#410-counting-visible-and-hidden-faces-basic-orientation)
- [Part 5 — Solving Strategy and Mixed Practice (Q41–Q48)](#part-5--solving-strategy-and-mixed-practice-q41q48)
- [Part 6 — Complete Answer Key with Explanations](#part-6--complete-answer-key-with-explanations)
- [Appendix A — Spatial Aptitude Quick Reference Card](#appendix-a--spatial-aptitude-quick-reference-card)
- [Appendix B — Pre-Exam Checklist](#appendix-b--pre-exam-checklist)
- [References](#references)

---


## Part 0 — What Spatial Aptitude Is, and How GATE Tests It

### 0.1 The official syllabus, in plain words

The official GATE 2027 General Aptitude (GA) syllabus, Section 4, lists Spatial Aptitude as:

> "Transformation of shapes: translation, rotation, scaling, mirroring, assembling, and grouping paper folding, cutting, and patterns in 2 and 3 dimensions."

This single line covers four skill families that this chapter teaches:

| Family | What it means |
|---|---|
| **Transformation of shapes** | Moving, turning, resizing, or flipping a shape and recognising the result. |
| **Assembling and grouping** | Joining pieces into a whole, and sorting shapes by shared properties. |
| **Paper folding and cutting** | Imagining a folded sheet, a cut or hole punch, and the pattern after unfolding. |
| **Patterns in 2 and 3 dimensions** | Repeating sequences, cubes, nets, and viewing objects from different sides. |

In plain English, spatial aptitude is the ability to **see an object in your mind** and imagine what happens to it when you move it, flip it, fold it, or look at it from another angle — without actually doing those things with your hands.

### 0.2 How the section is marked

General Aptitude is a compulsory part of every GATE paper. It carries **15 marks out of 100**, and it has about **10 questions** (a mix of 1-mark and 2-mark questions). Spatial Aptitude is one part of General Aptitude; the rest is verbal, quantitative, and analytical.

Spatial questions are usually quick to solve if you can visualise correctly, but they are also where careless guesses cost marks. There is no calculation — only careful observation.

> **Note on weightage.** This chapter does not claim any exact number of spatial questions per year. The paper pattern can change. Prepare the whole syllabus.

### 0.3 The question shapes you will meet

Almost every spatial question is one of these:

| Shape | What it looks like | What it tests |
|---|---|---|
| **Transformed shape** | "Which option shows the figure after a 90° clockwise rotation?" | Rotation, reflection, translation |
| **Paper folding** | A folded sheet is punched; which pattern appears on unfolding? | Symmetry, layers, reflection across fold lines |
| **Cube net** | Six squares joined; which faces are opposite? | Nets, opposite faces, 3D visualisation |
| **Pattern sequence** | A series of figures; find the next one. | Rotation, progression, symmetry |
| **Mirror image** | "Which is the water image / mirror image of this figure?" | Reflection across vertical/horizontal axis |

### 0.4 The single most useful habit

**Never guess by looking at the whole figure at once.** Spatial errors happen because the eye jumps to a wrong conclusion. Instead:

1. Pick **one feature** (a corner, a dot, an edge, the longest side).
2. Track **only that feature** through the transformation.
3. Eliminate every option where that feature is in the wrong place.
4. If more than one option remains, track a **second feature**.

A second habit: **use your fingers.** In the exam you can trace fold lines or rotation angles on the question paper (or in the air). Physical movement anchors mental rotation.

### 0.5 Before we begin: left, right, clockwise, anticlockwise

These words appear constantly. Read this box carefully and do not confuse them.

- **Clockwise**: in the direction the hands of a clock move — from 12 to 3 to 6 to 9.
- **Anticlockwise** (counter-clockwise): the opposite direction — from 12 to 9 to 6 to 3.
- A **90° turn** is a quarter turn. A **180° turn** is a half turn. A **270° turn** is a three-quarter turn.
- **Mirror image** means reflection across a line (like looking in a mirror). Left and right swap; top and bottom stay.

---

# Part 1 — Transformation of Shapes

### 1.1 What Spatial Reasoning Is

#### A. Introduction

**Spatial reasoning** is the ability to understand and remember the position, size, shape, and orientation of objects in space, and to imagine how they change when moved.

You already use spatial reasoning every day:
- Packing a suitcase: "Will this bag fit if I turn it sideways?"
- Parking a bicycle: "Can I squeeze through that gap?"
- Reading a map: "If I turn left here, which direction am I facing?"

In GATE, spatial reasoning is tested by showing you a figure and asking what it looks like after a change — a turn, a flip, a slide, or a resize.

#### B. Prerequisites

You need only these ideas:
1. A **point** is a location.
2. A **line** joins two points. A **line segment** is a part of a line with two ends.
3. A **2D shape** is flat (like a triangle drawn on paper). A **3D object** has depth (like a box).
4. A **corner** (or **vertex**) is where two sides meet.
5. **Clockwise** and **anticlockwise** (defined in Section 0.5).

#### C. Intuitive Explanation

Imagine a photograph on a table:
- **Slide** it across the table without turning it → translation.
- **Spin** it around its centre → rotation.
- **Enlarge** it on a photocopier → scaling.
- **Flip it over** like a pancake → reflection.
- **Look at it in a mirror** → reflection/mirroring.

The shape itself does not stretch or tear. Only its position or facing changes.

#### D. Formal Explanation

A **transformation** is a rule that moves every point of a figure to a new position. The original figure is called the **pre-image** or **object**; the result is called the **image**.

Four basic rigid transformations keep size and shape unchanged:
1. **Translation** — every point moves the same distance in the same direction.
2. **Rotation** — every point turns around a fixed point called the **centre of rotation** by a fixed angle.
3. **Reflection** — every point flips across a fixed line called the **axis of reflection** (mirror line).
4. **Scaling** — every point moves away from or towards a fixed point by the same scale factor (changes size).

#### E. Notation

- A shape is often labelled with capital letters: triangle $ABC$.
- After transformation, image points are labelled with a prime: $A'$, $B'$, $C'$.
- Rotation by angle $\theta$ about centre $O$ is written $R(O, \theta)$.
- Reflection across line $\ell$ is written $M_\ell$.
- Translation by vector $\vec v$ is written $T_{\vec v}$.

#### F. Worked Example: Labelling a Transformation

Triangle $ABC$ has vertices $A$ at top-left, $B$ at top-right, $C$ at bottom-left. It is translated 3 units right and 1 unit up.

```
Before:                        After (translation →):
    A                                  A'
   / \                                / \
  B---C                            B'---C'
```

Every point moved right 3 and up 1. $A \to A'$, $B \to B'$, $C \to C'$. The triangle is identical in size and shape; only its position changed.

#### G. Common Mistakes

1. **Thinking rotation changes the shape.** Rotation only changes facing, not size or side lengths.
2. **Confusing mirror image with rotation.** A mirror image swaps left and right; a turned shape keeps left/right relative to itself.
3. **Forgetting the centre of rotation.** Rotating about a corner gives a different result than rotating about the centre.


### 1.2 Two-Dimensional Shapes and Three-Dimensional Objects

#### A. Introduction

A **two-dimensional (2D) shape** lies flat on a plane. It has length and width but no thickness. Examples: square, rectangle, triangle, circle.

A **three-dimensional (3D) object** has length, width, and height (depth). Examples: cube, cuboid, cylinder, cone, sphere, pyramid.

GATE spatial questions often show 2D figures (for transformations and paper folding) and 3D objects (for cubes and nets).

#### B. Common 2D Shapes

| Shape | Key features |
|---|---|
| Square | 4 equal sides, 4 right angles |
| Rectangle | Opposite sides equal, 4 right angles |
| Triangle | 3 sides, 3 angles; sum of angles = 180° |
| Circle | All points same distance from centre |

#### C. Common 3D Objects

| Object | Faces | Edges | Vertices |
|---|---|---|---|
| Cube | 6 square faces | 12 | 8 |
| Cuboid | 6 rectangular faces | 12 | 8 |
| Cylinder | 2 circular faces + 1 curved surface | 2 | 0 |
| Cone | 1 circular face + 1 curved surface | 1 | 1 |
| Sphere | 1 curved surface | 0 | 0 |
| Pyramid (square base) | 5 faces | 8 | 5 |

#### D. Worked Example: Counting Features of a Cube

A standard die is a cube.

**Question:** How many faces, edges, and vertices does a cube have?

**Solution:**
- Faces: 6 (top, bottom, front, back, left, right).
- Edges: 12 (4 on top, 4 on bottom, 4 vertical).
- Vertices: 8 (4 on top, 4 on bottom).

**Answer:** 6 faces, 12 edges, 8 vertices.

#### E. Common Mistake

Students sometimes count the "hidden" faces of a cube as missing. Remember: a solid cube always has 6 faces even if you can only see 3 of them in a drawing.

---

### 1.3 Translation

#### A. Introduction

**Translation** means sliding a figure without turning, flipping, or resizing it. Every point moves the same distance in the same direction.

Why it matters: In GATE, you must recognise that a translated figure looks exactly the same — only its position changes. If an option looks like the original but shifted, that is translation.

#### B. Intuitive Explanation

Imagine a coin on a table. You slide it two inches to the right. It still looks like a coin, same size, same orientation — just in a new place. That is translation.

#### C. Formal Explanation

A translation by vector $\vec v = (a, b)$ sends every point $(x, y)$ to $(x+a, y+b)$.

- Orientation is preserved (no flipping).
- Size and shape are preserved.
- All points move parallel to each other.

#### D. Worked Example

An arrow points right:

```
Before:  →
After translating 2 units right:     →
```

The arrow still points right. It has simply moved. If an option showed the arrow pointing left, that would be wrong for translation.

#### E. Common Mistake

**Confusing translation with rotation.** If the figure changes which way it faces, it is not translation — it is rotation or reflection. In pure translation, facing never changes.


---

### 1.4 Rotation (Clockwise and Anticlockwise)

#### A. Introduction

**Rotation** means turning a figure around a fixed point, called the **centre of rotation**, by a certain angle.

Why it matters: Rotation is one of the most common GATE spatial operations. You must be able to predict where each corner ends up after a quarter turn (90°), half turn (180°), or three-quarter turn (270°), in either direction.

#### B. Intuitive Explanation

Imagine a steering wheel or a clock face. Turning the wheel to the right is clockwise; turning it to the left is anticlockwise. The centre of the wheel stays fixed; everything else moves around it.

#### C. Clockwise and Anticlockwise — Clear Diagrams

Think of a clock face with an arrow pointing at 12:

```
        12
      /    \
   11        1
  10          2
   9          3
    \        /
        6
```

**Clockwise rotation** (direction of clock hands): 12 → 3 → 6 → 9 → 12.

An arrow pointing UP, rotated 90° clockwise, points RIGHT:

```
   ↑        90° clockwise        →
   ↑  ----------------→        →
   ↑                                ↑
```

An arrow pointing UP, rotated 180° (half turn), points DOWN:

```
   ↑        180° half turn        ↓
   ↑  ----------------→           ↓
```

**Anticlockwise rotation** (opposite to clock hands): 12 → 9 → 6 → 3 → 12.

An arrow pointing UP, rotated 90° anticlockwise, points LEFT:

```
   ←        90° anticlockwise        ↑
   ←  -----------------------------→   ↑
```

Compare the two:

| Turn | Clockwise result (UP arrow) | Anticlockwise result (UP arrow) |
|---|---|---|
| 90° quarter turn | points RIGHT | points LEFT |
| 180° half turn | points DOWN | points DOWN |
| 270° three-quarter turn | points LEFT | points RIGHT |

Notice: 180° clockwise and 180° anticlockwise give the same result (a half turn is the same either way).

#### D. Formal Explanation

A rotation $R(O, \theta)$ about centre $O$ by angle $\theta$ sends every point $P$ to a point $P'$ such that:
- $OP = OP'$ (distance from centre is preserved).
- The angle $\angle POP' = \theta$, measured in the stated direction.

Properties:
- Size and shape are preserved (rigid transformation).
- Orientation is preserved (no flipping — left stays left relative to the shape).
- The centre of rotation stays fixed.

#### E. Rotation of a Shape About Its Centre (Step-by-Step)

Take an L-shaped figure with the long arm pointing UP and the short arm pointing RIGHT:

```
Original L (long arm up, short arm right):
  #
  #
  #
###
```

Rotate 90° clockwise about its centre. The long arm (was up) now points RIGHT; the short arm (was right) now points DOWN:

```
After 90° clockwise:
######
     #
     #
     #
```

Rotate 90° anticlockwise about its centre. The long arm (was up) now points LEFT; the short arm (was right) now points UP:

```
After 90° anticlockwise:
#
#
######
```

#### F. Rotation About a Corner (Different Centre)

If the centre of rotation is a **corner** of the shape rather than its centre, the shape sweeps out a different area and lands in a different place.

```
L-shape with corner fixed at bottom-left:

      #                    #
      #                    #
      #        →           #
   ####   90° cw        ####
```

Tracing just the top corner is the reliable method: mark where the top corner goes, then rebuild the shape from there.

#### G. Worked Example: Identifying the Rotation

An object shows an arrow pointing UP with a dot near its tip. After transformation, the arrow points RIGHT and the dot is near the right tip.

**Solution:** UP → RIGHT is a 90° clockwise turn (or 270° anticlockwise). The dot moved with the tip, confirming it is a rigid rotation, not a redraw.

**Answer:** 90° clockwise (equivalently 270° anticlockwise).

#### H. Common Mistakes

1. **Mixing up clockwise and anticlockwise.** Always picture a clock. 90° clockwise from UP is RIGHT; 90° anticlockwise from UP is LEFT.
2. **Assuming 90° clockwise = 90° anticlockwise.** They are mirror opposites; only 180° is the same both ways.
3. **Forgetting the centre.** A rotation about a corner moves the shape farther than a rotation about its centre.

---

### 1.5 Scaling

#### A. Introduction

**Scaling** means enlarging or shrinking a figure by the same factor in all directions, from a fixed point called the **centre of scaling**.

Why it matters: In GATE, one option may be a scaled version of the original. You must recognise that scaling changes size but not shape or angles.

#### B. Intuitive Explanation

Think of a drawing photocopied at 200% (enlarged) or 50% (reduced). Every length doubles or halves, but angles stay the same and the figure does not get distorted.

#### C. Formal Explanation

A scaling with centre $C$ and scale factor $k$ sends every point $P$ to $P'$ on the ray $CP$ such that $CP' = k \cdot CP$.

- If $k > 1$: enlargement.
- If $0 < k < 1$: reduction.
- If $k = 1$: no change.
- Angles are preserved; side lengths are multiplied by $k$; area is multiplied by $k^2$.

#### D. Worked Example

A rectangle is 2 units wide and 1 unit tall. It is scaled by factor 2 about its centre.

**Solution:** New width = $2 \times 2 = 4$ units. New height = $1 \times 2 = 2$ units. The shape is still a rectangle; only bigger.

**Answer:** 4 units × 2 units.

#### E. Common Mistake

**Confusing scaling with stretching.** Scaling multiplies all dimensions by the same factor. Stretching changes only one direction (e.g., wider but not taller), which distorts the shape. GATE scaling is always uniform.


---

### 1.6 Reflection and Mirroring

#### A. Introduction

**Reflection** (or mirroring) means flipping a figure across a fixed line called the **axis of reflection** or **mirror line**. The figure is folded over that line like a page in a book.

Why it matters: GATE frequently asks for mirror images and water images. You must know exactly how left/right and top/bottom change.

#### B. Intuitive Explanation

Stand in front of a mirror and raise your right hand. Your image raises the hand on the **right side of the mirror** — which corresponds to your image's left hand. Left and right are swapped; top and bottom stay the same.

#### C. Formal Explanation

A reflection across line $\ell$ sends every point $P$ to $P'$ such that:
- $\ell$ is the perpendicular bisector of segment $PP'$.
- $P$ and $P'$ are the same distance from $\ell$, on opposite sides.

Properties:
- Size and shape are preserved.
- Orientation is reversed (left-right swapped for vertical mirror; top-bottom swapped for horizontal mirror).
- Points on the mirror line stay fixed.

#### D. Mirror Image (Vertical Mirror Line)

Left and right swap; top and bottom stay.

```
Original:            Mirror (vertical line | in middle):
  A B                  B A
   \                    /
    C                  C
```

A triangle pointing right, reflected in a vertical mirror, points left.

#### E. Water Image (Horizontal Mirror Line)

Top and bottom swap; left and right stay.

```
Original:            Water image (horizontal mirror below):
   ▲                    ▼
  / \                  / \
 /   \                /   \
```

A figure standing upright, reflected in water, appears upside down but not left-right reversed.

#### F. Worked Example: Mirror Image

The word "TIME" is held before a vertical mirror. Which option is correct?

**Solution:** Each letter is reversed left-right, and the order of letters reverses:
- "TIME" → mirror shows each letter mirrored, with order reversed.
- The leftmost letter T appears rightmost in the image.

**Answer:** The option where letters are individually mirrored AND their order is reversed.

#### G. Common Mistakes

1. **Mirror vs water image confusion.** Vertical mirror swaps left/right. Horizontal water image swaps top/bottom. Do not mix them.
2. **Assuming letters look the same.** Letters like A, H, I, M, O, T, U, V, W, X, Y look the same in a vertical mirror; others do not.


---

### 1.7 Combining Transformations

#### A. Introduction

A figure may undergo more than one transformation — for example, rotate then reflect. The order matters.

Why it matters: GATE "identifying transformed shapes" questions often combine two operations. You must apply them in the correct order and track one feature at a time.

#### B. Intuitive Explanation

Take a piece of paper with an "L" drawn on it. Rotate it 90° clockwise, then flip it over horizontally. The result differs from flipping first then rotating. Order matters.

#### C. Formal Explanation

If transformation $S$ is applied after transformation $R$, the combined result is written $S \circ R$ ("S after R"). Apply $R$ first, then $S$.

In general: $S \circ R \neq R \circ S$ (transformations do not usually commute).

#### D. Worked Example: Combine Rotation and Reflection

An arrow points UP. Apply: (1) 90° clockwise rotation, then (2) reflection across a vertical mirror.

**Step 1:** UP rotated 90° clockwise → points RIGHT.
**Step 2:** RIGHT reflected in vertical mirror → points LEFT (left-right swapped).

**Answer:** Final arrow points LEFT.

(Order reversed: reflect first — UP in vertical mirror stays UP — then rotate 90° clockwise → RIGHT. Different result! This proves order matters.)

#### E. Common Mistake

**Assuming transformations commute.** Always apply them in the order stated. Track one corner through both steps to verify.

---

### 1.8 Identifying Equivalent Shapes

#### A. Introduction

Two shapes are **equivalent** (congruent) if one can be made to exactly cover the other by translation, rotation, or reflection — without resizing.

Why it matters: GATE asks "which option is the same shape?" You must ignore position and facing and compare size and shape only.

#### B. Formal Explanation

Two figures are congruent if their corresponding sides are equal in length and corresponding angles are equal. Congruence is preserved under translation, rotation, and reflection (rigid transformations) but not under scaling.

#### C. Worked Example

Shape 1: a right triangle with legs 3 and 4. Shape 2: a right triangle with legs 4 and 3, rotated.

**Solution:** Same side lengths (3, 4, and hypotenuse 5 by Pythagoras), same angles. They are congruent/equivalent — one is just rotated.

**Answer:** Equivalent.

#### D. Common Mistake

**Confusing congruent with similar.** Similar shapes have the same shape but possibly different size (scaling). Equivalent/congruent shapes must be the same size too.

---

### 1.9 Identifying Transformed Shapes

#### A. Introduction

Given an original and four options, pick the one that results from a stated transformation. Use the **feature-tracking method**: mark one distinctive feature (a long side, a dot, a corner) and follow it.

#### B. Step-by-Step Method

1. Identify the transformation (rotate X°, reflect across line Y, etc.).
2. Pick a distinctive feature of the original.
3. Predict where that feature moves.
4. Eliminate options where the feature is wrong.
5. If needed, track a second feature.

#### C. Worked Example

Original: an L-shape with the longer arm vertical on the left and shorter arm horizontal at the bottom, with a dot at the top end of the long arm.

Transformation: 90° anticlockwise rotation.

**Prediction:** Long arm (was vertical up) → horizontal left. Dot (was at top) → now at left end. Short arm (was horizontal right) → vertical up.

Check options: pick the one where the dot is at the left end of a horizontal long arm.

---

### 1.10 Orientation and Symmetry

#### A. Introduction

**Orientation** is which way a figure faces (which side is "up", "left", etc.). **Symmetry** means a figure looks unchanged after some transformation.

Why it matters: Symmetry tells you when a transformation produces the same-looking figure — useful for eliminating options.

#### B. Types of Symmetry

| Type | Meaning | Example |
|---|---|---|
| **Line symmetry** (reflectional) | Figure unchanged when reflected across a line | Square has 4 lines of symmetry |
| **Rotational symmetry** | Figure unchanged when rotated by some angle < 360° | Square looks same after 90° rotation |
| **Point symmetry** | Figure unchanged when rotated 180° | Rectangle, parallelogram |

#### C. Worked Example: Rotational Symmetry of a Square

A square looks identical after rotations of 90°, 180°, 270°, and 360° about its centre. So it has rotational symmetry of order 4.

#### D. Common Mistake

**Assuming all rectangles have diagonal symmetry.** A non-square rectangle has only horizontal and vertical lines of symmetry, NOT diagonal. Folding a rectangle along a diagonal does not make the corners match.



## Part 1 Practice Set (Q1–Q10)

**Q1.** A triangle pointing UP is rotated 90° clockwise. Which way does it point now?
- (a) UP (b) DOWN (c) LEFT (d) RIGHT

**Q2.** A square is translated 3 units right and 2 units up. Which property changes?
- (a) Size (b) Orientation (c) Position only (d) Shape

**Q3.** The letter "F" is held before a vertical mirror. How does its mirror image differ from the original?
- (a) It is upside down (b) It is flipped left-right (c) It is unchanged (d) It is rotated 90°

**Q4.** A shape is rotated 180° about its centre. How does this compare to rotating 180° anticlockwise?
- (a) Different result (b) Same result (c) Mirror image (d) Double size

**Q5.** An arrow points RIGHT. It is reflected in a vertical mirror. Which way does the image point?
- (a) LEFT (b) RIGHT (c) UP (d) DOWN

**Q6.** A rectangle is scaled by a factor of 2 about its centre. Its side lengths become:
- (a) Half (b) Unchanged (c) Double (d) Triple

**Q7.** Two figures are congruent if one can be made to cover the other by:
- (a) Scaling only (b) Translation, rotation, or reflection (c) Stretching (d) Cutting

**Q8.** An arrow pointing UP is rotated 90° anticlockwise. Which way does it point?
- (a) LEFT (b) RIGHT (c) DOWN (d) UP

**Q9.** A shape is reflected in a horizontal (water) mirror. What swaps?
- (a) Left and right (b) Top and bottom (c) Both (d) Neither

**Q10.** A cube is rotated 90° about a vertical axis through its centre. Which face stays in the same place?
- (a) Front (b) Top (c) Right (d) None

---

# Part 2 — Assembling and Grouping

### 2.1 Shape Assembly

#### A. Introduction

**Shape assembly** means joining several smaller pieces to form a complete larger figure. The pieces fit together without gaps or overlaps (like a jigsaw puzzle).

Why it matters: GATE shows 3–4 pieces and asks which complete figure they can form. You must mentally fit the pieces together, allowing rotation and flipping.

#### B. Intuitive Explanation

Imagine a torn photograph. The pieces have straight or curved edges. If two pieces have matching edges (one straight edge matches another straight edge of the same length), they can join. The completed picture uses all pieces exactly once.

#### C. Step-by-Step Method

1. Look for **unique edges** — a long straight edge, a corner, or a curved edge that appears only once. That piece goes on the outside or in a fixed spot.
2. Match edges by length and shape. A piece with a notch must join a piece with a matching bump.
3. Try placing pieces; pieces can usually be rotated or flipped unless the question says otherwise.
4. The final figure must use all pieces and have no gaps.

#### D. Worked Example: Assembly

Two congruent right triangles are given.

**Question:** What figure can they form?

**Solution:** Join the two triangles along their hypotenuse. The result is a rectangle (or a square if the triangles are isosceles right triangles). Join them along a leg of equal length, and they form a larger triangle or a square.

**Answer:** They can form a rectangle (or larger triangle / square depending on the join edge).

#### E. Common Mistake

**Forgetting that pieces may be flipped.** Unless the question says "rotation only," pieces can usually be turned over (reflected). A piece that seems not to fit may fit if flipped.

---

### 2.2 Identifying Which Pieces Form a Complete Figure

#### A. Introduction

Given a complete figure and several candidate pieces, choose the set of pieces that exactly makes up the figure. Equivalently, given pieces, pick the complete figure they form.

Why it matters: This tests whether you can decompose a whole into parts mentally.

#### B. Method: Decomposition

Mentally draw cut lines through the complete figure:
- Each resulting piece must match one candidate piece (same size and shape, allowing rotation/flip).
- All candidate pieces must be used exactly once.
- No leftover area in the figure; no unused piece.

#### C. Worked Example

A large rectangle is divided by one diagonal into two triangles.

**Candidates:** (a) two small squares, (b) two congruent right triangles, (c) one triangle and one trapezoid.

**Solution:** The diagonal cut produces two congruent right triangles. Candidate (b) matches.

**Answer:** (b).

#### D. Common Mistake

**Matching only the number of pieces, not their shapes.** Two pieces might be the right count but wrong shapes (e.g., two squares cannot make a triangle).

---

### 2.3 Identifying Missing Pieces

#### A. Introduction

A complete figure is shown with one piece missing (a hole). Choose the piece that fits the hole exactly.

Why it matters: You must match the boundary of the hole — its shape, size, and orientation.

#### B. Method

1. Trace the boundary of the missing region.
2. Note distinctive features: a protruding corner, an indentation, a curved edge.
3. Find the option whose shape is the exact match (possibly rotated/flipped).

#### C. Worked Example

A square has a smaller square cut out from its top-right corner.

**Question:** Which piece fills the hole?

**Solution:** The hole is a small square. The missing piece must be a small square of the same size.

**Answer:** The small square option.

#### D. Common Mistake

**Ignoring orientation.** If the hole has a slanted edge, the missing piece must have that slant in the matching direction. Rotation may be needed.


---

### 2.4 Grouping Shapes Based on Properties

#### A. Introduction

**Grouping** means sorting a set of figures into classes based on a shared geometric property: number of sides, symmetry, convexity, number of right angles, etc.

Why it matters: GATE gives 5–6 figures and asks which ones belong together, or which is the "odd one out."

#### B. Common Grouping Properties

| Property | What to check |
|---|---|
| Number of sides | triangle (3), quadrilateral (4), pentagon (5) |
| Number of vertices | same as sides for polygons |
| Symmetry | line symmetry, rotational symmetry, none |
| Convex vs concave | convex = no dents; concave = at least one inward dent |
| Right angles | count of 90° corners |
| Parallel sides | how many pairs of parallel sides |
| Closed vs open | closed = complete boundary; open = has a gap |

#### C. Worked Example: Odd One Out

Figures: square, rectangle, rhombus, parallelogram, circle.

**Solution:** Square, rectangle, rhombus, parallelogram are all polygons with straight sides. The circle has a curved boundary and no straight sides.

**Answer:** Circle is the odd one out.

---

### 2.5 Identifying Common Geometric Properties

#### A. Introduction

Sometimes the question gives a group and asks for the property they share, or gives a property and asks which figures have it.

#### B. Table of Properties for Common Shapes

| Shape | Sides | Symmetry lines | Parallel side pairs | Right angles |
|---|---|---|---|---|
| Equilateral triangle | 3 | 3 | 0 | 0 |
| Square | 4 | 4 | 2 | 4 |
| Rectangle | 4 | 2 | 2 | 4 |
| Rhombus | 4 | 2 | 2 | 0 |
| Parallelogram | 4 | 0 | 2 | 0 |
| Trapezium | 4 | 0 or 1 | 1 | varies |
| Circle | 1 (curved) | infinite | 0 | 0 |

#### C. Worked Example

Which shapes have both pairs of opposite sides parallel?

**Solution:** Square, rectangle, rhombus, parallelogram (all parallelograms). Trapezium has only one pair; triangle and circle have none.

**Answer:** Square, rectangle, rhombus, parallelogram.

---

### 2.6 Matching Patterns

#### A. Introduction

**Pattern matching** means finding which option continues or completes a visual arrangement of shapes.

#### B. Method

1. Identify the repeating unit (the tile).
2. Check how tiles are arranged (rows, columns, alternating).
3. Check attributes: colour/shading, orientation, size.
4. The missing tile must match the pattern's rule.

#### C. Worked Example

A row of shapes: shaded square, unshaded square, shaded square, unshaded square, __

**Solution:** Alternating shading. Next is shaded square.

**Answer:** Shaded square.

#### D. Common Mistake

**Tracking only one attribute.** A pattern may change both shading AND rotation. Check all attributes.

---

### 2.7 Spatial Arrangement

#### A. Introduction

**Spatial arrangement** describes how objects are positioned relative to one another: above/below, left/right, inside/outside, touching, separated.

#### B. Common Relations

| Relation | Meaning |
|---|---|
| Above / below | One is vertically higher/lower |
| Left of / right of | One is horizontally to the side |
| Inside / outside | One is within the boundary of another |
| Touching | Boundaries meet at one or more points |
| Overlapping | Interiors share area |

#### C. Worked Example

Three circles: A touches B; B touches C; A does not touch C. A is inside a square; C is outside the square.

**Question:** Which circle is outside the square and touches another circle?

**Solution:** C is outside the square and touches B.

**Answer:** Circle C.

#### D. Common Mistake

**Confusing "touching" with "overlapping."** Touching means boundaries meet; overlapping means area is shared. They are different.



## Part 2 Practice Set (Q11–Q20)

**Q11.** Two identical right triangles are joined along their hypotenuse. What figure can they form?
- (a) A square (b) A rectangle (c) A pentagon (d) A circle

**Q12.** A rectangle is divided by one diagonal. What two pieces result?
- (a) Two congruent right triangles (b) Two squares (c) A triangle and a trapezoid (d) Two circles

**Q13.** A square has a smaller square cut out from one corner. The missing piece is:
- (a) A circle (b) A small square (c) A triangle (d) A rectangle

**Q14.** Which is the odd one out: square, rectangle, rhombus, parallelogram, circle?
- (a) Square (b) Circle (c) Rectangle (d) Rhombus

**Q15.** Which shapes have both pairs of opposite sides parallel?
- (a) Triangle and circle (b) Square, rectangle, rhombus, parallelogram (c) Trapezium only (d) Circle only

**Q16.** Pattern: shaded square, unshaded square, shaded square, unshaded square, __
- (a) Unshaded square (b) Shaded square (c) Triangle (d) Circle

**Q17.** Circle A touches circle B; circle B touches circle C; circle A is inside a box; circle C is outside. Which circle is outside and touches another?
- (a) A (b) B (c) C (d) None

**Q18.** A piece with a curved edge can join another piece only if that piece has:
- (a) Any edge (b) A matching curved edge of the same shape (c) A straight edge (d) No edge

**Q19.** Two congruent squares are placed edge to edge. What shape do they form?
- (a) A square (b) A rectangle (c) A triangle (d) A trapezium

**Q20.** Grouping by convexity: a convex shape has:
- (a) At least one inward dent (b) No inward dents (c) Curved sides only (d) No corners

---

# Part 3 — Paper Folding and Cutting

### 3.1 Basic Paper Folding

#### A. Introduction

**Paper folding** means folding a sheet (usually along a straight line) one or more times, then making a cut or punch, and predicting what the unfolded paper looks like.

Why it matters: This is a classic GATE question type. It tests symmetry and how layers stack. Each fold doubles the number of layers at the folded region.

#### B. Intuitive Explanation

Take a rectangular sheet. Fold it in half vertically (left half over right half). Now there are 2 layers everywhere on the folded half. Punch a hole through both layers. When you unfold, the hole appears twice — mirrored across the fold line.

#### C. Formal Explanation

- A fold line is an **axis of symmetry** for the final pattern.
- A hole punched through $n$ layers produces $n$ holes (or fewer if some land on the same spot after unfolding).
- The pattern after unfolding is symmetric about every fold line: each fold mirrors the punched pattern across that line.

#### D. Single Fold — Step-by-Step

```
Sheet:  ┌─────────────┐
        │  A        B │
        │             │
        └─────────────┘

Fold along centre vertical line (left over right):

Folded: ┌─────────┐
        │    B    │  ← 2 layers (A behind B)
        │         │
        └─────────┘

Punch a hole near the top-left corner of the folded packet:

Folded with hole:  ┌─────────┐
                   │  ●    B │
                   │         │
                   └─────────┘

Unfold: the hole mirrors across the fold line:
       ┌─────────────┐
       │  ●      ●   │
       │             │
       └─────────────┘
       ← mirror → across centre fold
```

Two holes, symmetric about the centre fold line.

#### E. Worked Example: Single Fold

A square sheet is folded in half vertically. A hole is punched near the folded edge, at the top.

**Question:** Where do holes appear after unfolding?

**Solution:** Folded edge = centre line. Hole punched near it appears on both sides, mirrored, near the top edge.

**Answer:** Two holes, near the top edge, symmetric about the vertical centre line.

#### F. Common Mistake

**Counting layers wrong.** One fold = 2 layers. A punch through the folded packet goes through 2 layers → 2 holes on unfolding (unless the punch is exactly on the fold line, where the two holes merge into one).


---

### 3.2 Multiple Folds

#### A. Introduction

With multiple folds, the number of layers multiplies. Two folds → 4 layers (if folds are perpendicular). Three folds → 8 layers. Each unfold step mirrors the current pattern across the latest fold line.

Why it matters: GATE asks for the final pattern after 2–3 folds and punches. Work unfold step by step, from the last fold backwards.

#### B. Intuitive Explanation

Fold a paper in half, then in half again. You have a small packet with 4 layers. Punch one hole → it goes through 4 layers → up to 4 holes when fully unfolded, arranged symmetrically about both fold lines.

#### C. Two Folds — Step-by-Step

```
Original square:
┌─────────────┐
│             │
│             │
└─────────────┘

Fold 1: vertical (left over right) → 2 layers, half width.
Fold 2: horizontal (top over bottom) → 4 layers, quarter size.

Final packet (4 layers):
┌───────┐
│       │
└───────┘

Punch one hole ● in the packet:

┌───────┐
│   ●   │
└───────┘

Unfold step 1 (reverse fold 2, horizontal): mirror ● across horizontal fold → 2 holes.
Unfold step 2 (reverse fold 1, vertical): mirror both across vertical fold → 4 holes.

Final pattern (4 holes, symmetric both ways):
┌─────────────┐
│   ●   ●     │
│             │
│   ●   ●     │
└─────────────┘
```

#### D. Worked Example: Two Folds

A square is folded vertically, then horizontally. One hole punched in the centre of the final packet.

**Question:** How many holes after unfolding?

**Solution:** 4 layers × 1 hole = up to 4 holes. If punched exactly at the intersection of both fold lines (the centre of the packet where all folds meet), all layers are pierced at one physical point which unfolds to ONE point (the centre of the sheet). If punched slightly off-centre, you get 4 distinct holes arranged symmetrically about both fold lines.

**Answer:** 4 holes generally (1 hole if punched exactly at the common fold intersection).

#### E. Common Mistake

**Assuming every punch gives distinct holes.** If a hole is punched exactly on a fold line, mirrored holes coincide, reducing the count. Always check whether the punch lies on a fold line.

---

### 3.3 Paper Cutting

#### A. Introduction

**Paper cutting** means cutting the folded sheet (not just punching holes) — for example, cutting off a corner or cutting a shape from the edge — and predicting the unfolded result.

Why it matters: The cut shape is mirrored across every fold line, just like holes. A corner cut from a folded packet produces a symmetric shape in the middle of the unfolded sheet.

#### B. Intuitive Explanation

Fold a square in half. Cut off the folded corner (the corner at the fold intersection). When unfolded, you get a symmetric notch — because that corner represented multiple corners of the original.

#### C. Formal Explanation

A cut through $n$ layers produces $n$ mirrored copies of the cut shape, arranged symmetrically about all fold lines. The total cut region is the union of these mirrored copies.

#### D. Worked Example: Cutting a Corner

A square is folded in half vertically (left over right). The top-left corner of the folded packet (which lies on the fold line) is cut off diagonally.

**Question:** What does the unfolded sheet look like?

**Solution:** The folded corner lies on the fold line. Cutting it removes a triangle from 2 layers, mirrored across the fold. Unfolding gives a symmetric triangular notch at the top centre of the sheet.

**Answer:** A symmetric notch at the top edge centre.

#### E. Common Mistake

**Thinking the cut corner appears once.** A cut at a folded edge is mirrored, so the result is symmetric — the notch appears at the fold line, doubled.



### 3.4 Hole Punching: Counting the Holes

#### A. Introduction

**Hole punching** means pushing a hole through a folded packet with a punch, a needle, or a pen. The question asks either *how many* holes appear when the paper is opened, or *where* they appear.

Why it matters: This is the most common paper-folding question in reasoning papers. It looks like guessing, but it has an exact rule: **count the layers, then mirror the holes across every crease.**

#### B. The Layer Rule

A **crease** (also called a **fold line**) is the line along which the paper is bent. When you fold a sheet in half, the folded packet has **2 layers** everywhere. Fold it in half again, and the packet has **4 layers**. Each fold that halves the sheet doubles the number of layers.

| Number of folds $n$ | Layers $L = 2^n$ | Holes from 1 punch (not on a crease) |
|---|---|---|
| 0 | 1 | 1 |
| 1 | 2 | 2 |
| 2 | 4 | 4 |
| 3 | 8 | 8 |
| 4 | 16 | 16 |

If you punch $p$ separate holes through the packet, and no punch lies on a crease, the total number of holes on the opened sheet is

$$
H = p \times 2^{n}
$$

where $H$ is the number of holes, $p$ is the number of punches, and $n$ is the number of folds.

**Why the formula works.** A punch goes through every layer at the same physical spot. When you unfold, each layer is a mirror copy of its neighbour across the crease. So one punch becomes one hole per layer, and the number of layers is $2^n$.

#### C. The Two Exceptions You Must Check

**Exception 1 — a punch on a crease.** If the punch lies exactly on a crease, the two holes on either side of that crease are not separate: they join into one hole that straddles the crease. Each crease that the punch sits on halves the count.

$$
H = p \times 2^{n-k}
$$

where $k$ is the number of creases that pass through the punch. For example, with 2 folds and a punch exactly at the point where both creases cross (the centre of the sheet), $k = 2$, so $H = 1 \times 2^{2-2} = 1$: one hole, at the centre.

**Exception 2 — a punch on the outer edge of the sheet.** If the punch cuts the outer boundary of the paper, the result is not a closed hole but a **bite** (a notch on the edge). The count is the same, but the shape is a semicircle or a partial shape, not a full circle. Options that show a full circle on the edge are wrong.

#### D. Worked Examples

**Example 1 (basic).** A square sheet is folded once in half. One hole is punched through the packet, away from the crease and away from the edges.

- Layers: $n = 1$, so $L = 2$.
- The punch is not on the crease, so $k = 0$.
- $H = 1 \times 2^{1} = 2$.

**Answer:** 2 holes, one on each side of the crease, at equal distances from it.

**Example 2 (intermediate).** A sheet is folded in half vertically, then in half horizontally. Three holes are punched through the packet, none on a crease.

- Layers: $n = 2$, so $L = 4$.
- $H = 3 \times 4 = 12$.

**Answer:** 12 holes.

**Example 3 (trap).** The same two folds, but one hole is punched exactly at the corner of the packet where both creases meet.

- That corner is the centre of the original sheet, and both creases pass through it, so $k = 2$.
- $H = 1 \times 2^{2-2} = 1$.

**Answer:** 1 hole, at the centre of the sheet. Beginners often answer 4 here.

**Example 4 (trap).** Two folds. One punch lies on the vertical crease but not on the horizontal crease.

- $k = 1$ (only the vertical crease passes through the punch).
- $H = 1 \times 2^{2-1} = 2$.

**Answer:** 2 holes, one above the other, both on the vertical centre line.

#### E. Common Mistakes

1. **Counting punches instead of layers.** One punch is not one hole.
2. **Forgetting the crease exception.** A punch on a crease gives fewer holes than the layer count.
3. **Forgetting the edge exception.** A punch on the outer edge gives a bite, not a round hole.
4. **Assuming every fold doubles the layers everywhere.** A fold that does not cover the whole sheet (for example, folding only one corner to the centre) doubles the layers only in the folded region. Count layers at the punch, not over the whole sheet.

---

### 3.5 Where Do the Holes Appear? Locating the Pattern

#### A. Introduction

Counting holes is only half the job. Many questions show four possible patterns and ask which one is correct. Then you must know the **position** of every hole.

#### B. The Mirror Method

Unfold the paper **one fold at a time, in reverse order** (last fold first). At each step, every hole you already have is copied to the other side of that crease, at the same distance, on the perpendicular line through the crease.

In coordinates, if the crease is a vertical line $x = c$, a hole at $(x, y)$ is copied to

$$
(2c - x,\; y)
$$

If the crease is a horizontal line $y = d$, a hole at $(x, y)$ is copied to

$$
(x,\; 2d - y)
$$

If the crease is the diagonal line $y = x$ (a corner-to-corner fold of a square), the copy is

$$
(y,\; x)
$$

These three rules cover almost every GATE-style folding question.

#### C. Worked Example 1: One Vertical Fold

An $8 \times 8$ grid sheet is folded left half over right half. The crease is the vertical line $x = 4$. A punch is made at the point $(3, 6)$ of the folded packet.

- The punch is at distance $4 - 3 = 1$ from the crease.
- Its mirror image is at $2 \times 4 - 3 = 5$, same height 6.

```
Unfolded 8x8 sheet (x across, y up):

 y=8 +----------------+
     |                |
     |                |
 y=6 |      o   o     |   <- holes at (3,6) and (5,6)
     |                |
     |                |
 y=0 +--------|-------+   crease at x = 4
              4
```

**Answer:** two holes, 1 square either side of the centre line, at the same height.

#### D. Worked Example 2: Two Perpendicular Folds

An $8 \times 8$ sheet is folded vertically (crease $x = 4$) and then horizontally (crease $y = 4$). One punch is made at $(2, 2)$ of the final packet.

Step 1 — unfold the horizontal fold: copy $(2,2)$ to $(2, 2 \times 4 - 2) = (2, 6)$.

Step 2 — unfold the vertical fold: copy both points across $x = 4$:

- $(2,2) \to (6,2)$
- $(2,6) \to (6,6)$

```
 y=8 +----------------+
     |                |
 y=6 |   o        o   |
     |                |
 y=4 |--------+-------|   creases
     |                |
 y=2 |   o        o   |
     |                |
 y=0 +----------------+
        2        6
```

**Answer:** four holes at $(2,2)$, $(6,2)$, $(2,6)$, $(6,6)$ — a rectangle of holes, symmetric about both creases.

#### E. Worked Example 3: A Diagonal Fold

A square sheet is folded along the diagonal from bottom-left to top-right. The crease is the line $y = x$. A punch is made at $(2, 6)$.

- The mirror rule for $y = x$ swaps the coordinates: $(2,6) \to (6,2)$.

**Answer:** two holes at $(2,6)$ and $(6,2)$, symmetric about the diagonal.

#### F. Common Mistakes

1. **Unfolding in the wrong order.** Always undo the *last* fold first. Undoing them in the wrong order gives the right count but the wrong positions.
2. **Measuring distance from the edge instead of from the crease.** Holes mirror across the crease, not across the paper's edge.
3. **Ignoring the diagonal case.** A diagonal crease swaps coordinates; it does not simply flip left-right.

---

### 3.6 How Folds Affect the Final Shape

#### A. Introduction

A fold does two things: it makes a **crease** (a line of symmetry) and it changes the **shape of the packet** you are cutting. The packet shape decides where your cut lands on the opened sheet.

#### B. Packet Shapes for Common Folds

| Fold | Packet shape | Layers |
|---|---|---|
| Square folded in half vertically or horizontally | Rectangle, half the size | 2 |
| Square folded along a diagonal | Isosceles right triangle | 2 |
| Square folded in half twice (vertical then horizontal) | Quarter-size square | 4 |
| Square folded along both diagonals | Triangle, quarter of the area | 4 |
| One corner folded to the centre (dog-ear) | Square with a small triangle flap | 2 only under the flap |

#### C. What a Cut Produces

| Where the cut is made | What appears on unfolding |
|---|---|
| On a crease | One shape, straddling the crease, symmetric about it |
| Inside the packet, away from creases | One copy per layer, mirrored across every crease |
| On the outer edge of the sheet | A notch (bite) on the edge, mirrored across every crease |
| At a corner of the packet that is a corner of the sheet | A cut corner, repeated at every matching corner |

#### D. Worked Example 1: Semicircle on the Crease

A square is folded in half. A semicircular cut is made with its flat side on the crease.

- The cut lies on the crease, so the two halves join into one shape.
- Two half-circles make one full circle.

**Answer:** one full circle, centred on the crease.

#### E. Worked Example 2: Cutting the Crease Corner

A square is folded vertically and then horizontally, giving a quarter-size packet. The corner of the packet where the two creases meet is cut off with a straight diagonal cut.

```
Packet (quarter sheet):        Unfolded sheet:
+--------+                     +--------+
|\       |                     |\      /|
| \      |      unfold         | \    / |
|  \     |     ------->        |  \  /  |
|   +----+                     |   \/   |
+--------+                     |   /\   |
                               |  /  \  |
                               | /    \ |
                               +--------+
```

- The cut corner is the centre of the original sheet.
- Unfolding mirrors the diagonal cut four times, once per quadrant.
- The four cuts meet at the centre and remove a diamond-shaped piece.

**Answer:** a diamond (rhombus) hole in the centre of the sheet, with its corners pointing to the four edges. The outer boundary of the sheet is unchanged.

#### F. Worked Example 3: Cutting a Sheet Corner

Same two folds, but now cut off the *outer* corner of the packet (the corner that is a corner of the original sheet).

- That corner appears four times on the opened sheet (one per corner).
- Each cut removes a small triangle.

**Answer:** all four corners of the sheet are cut off, and the sheet becomes an octagon (8 sides).

#### G. Common Mistakes

1. **Cutting the wrong corner.** The crease corner is the centre of the sheet; the outer corner is a corner of the sheet. They give completely different results.
2. **Forgetting that a cut on a crease joins up.** Two half-shapes on a crease make one whole shape.
3. **Ignoring the packet's orientation.** A cut that looks like a triangle on the packet can appear rotated on the opened sheet.

---

### 3.7 Symmetry in Folded Paper

#### A. Introduction

Every crease is a **line of symmetry** of the final unfolded pattern. This single fact lets you reject wrong options in seconds, without counting anything.

#### B. The Symmetry Test

1. List the creases: for example, one vertical and one horizontal.
2. The final pattern must look the same when reflected across each crease.
3. Any option that is not symmetric about a crease is wrong.

A pattern made with $n$ independent folds has at least $n$ lines of symmetry, and usually exactly those $n$ lines.

#### C. Worked Example: Two Folds, Two Punches

A sheet is folded vertically and horizontally. Two punches are made: one near the top-left of the packet, one near the bottom-right.

- Layers: 4. Punches: 2. Holes: $2 \times 4 = 8$.
- The pattern must be symmetric about the vertical centre line and about the horizontal centre line.

```
+-------------------+
|  o           o    |
|                   |
|                   |
|  o           o    |
|                   |
|  o           o    |
|                   |
|  o           o    |
+-------------------+
```

(The exact positions depend on where the punches were made; the *symmetry* does not.)

#### D. Worked Example: Using Symmetry to Eliminate

A question shows four patterns after one vertical fold and one punch. Option A has 2 holes, both on the left. Option B has 2 holes, one each side of the centre line, at the same height. Option C has 2 holes, one above the other on the centre line. Option D has 4 holes.

- One fold, one punch, not on the crease: $H = 2$.
- The two holes must be mirror images across the vertical crease: same height, equal distance from the centre line.
- Option A is not symmetric about the centre line. Option C is symmetric about a horizontal line, not the vertical crease, and would need the punch to be on the crease. Option D has the wrong count.

**Answer:** Option B.

#### E. Common Mistakes

1. **Checking only the count.** Two options can both have 4 holes but different symmetry.
2. **Assuming symmetry about the paper's edges.** The symmetry is about the creases, which are usually the centre lines but not always.
3. **Forgetting diagonal symmetry.** A diagonal fold makes the pattern symmetric about a diagonal, not about the centre lines.

---

## Part 3 Practice Set (Q21–Q30)

**Q21.** A sheet is folded once vertically. A hole is punched through both layers near the top edge. How many holes appear on unfolding?
- (a) 1 (b) 2 (c) 3 (d) 4

**Q22.** A sheet is folded vertically, then horizontally (4 layers). One hole punched through all layers (not on a fold line). How many holes on unfolding?
- (a) 2 (b) 4 (c) 8 (d) 1

**Q23.** A sheet folded once vertically. A cut is made at the folded edge. On unfolding, the cut appears:
- (a) Once (b) Twice, symmetric about the fold (c) Four times (d) Not at all

**Q24.** Paper folded in half, a triangular notch cut from the folded edge. Unfolded, the notch is:
- (a) One triangle (b) Two triangles symmetric about the fold (c) A square (d) A circle

**Q25.** A sheet is folded twice and a corner cut off. The number of cut corners on unfolding depends on:
- (a) The number of layers (b) The colour of paper (c) The size of scissors (d) The room lighting

**Q26.** One fold = how many layers?
- (a) 1 (b) 2 (c) 4 (d) 8

**Q27.** A hole punched exactly on a fold line produces, on unfolding:
- (a) Two separate holes (b) One hole (the mirrored holes coincide) (c) Four holes (d) No hole

**Q28.** A square folded diagonally once. A hole punched near the folded edge. On unfolding, holes appear:
- (a) Symmetric about the diagonal (b) All over (c) Only once (d) Along the edge

**Q29.** Folding then cutting: the cut shape is mirrored across:
- (a) Every fold line (b) Only the first fold (c) Only the last fold (d) No fold

**Q30.** A sheet folded in half vertically. A semicircular cut is made on the folded edge. Unfolded, you get:
- (a) A semicircle (b) A full circle (c) Two semicircles (d) A square

---

# Part 4 — Patterns in Two and Three Dimensions

### 4.1 Two-Dimensional Visual Sequences

#### A. Introduction

A **2D visual sequence** is a series of flat figures that change by a rule from one term to the next. The rule may involve rotation, adding/removing parts, shading change, size change, or position change.

Why it matters: GATE shows 4–5 figures and asks for the next one, or the missing one in the middle.

#### B. Intuitive Explanation

Think of a flip-book: each page is slightly different from the previous. Spot what changes from page to page, then apply the same change to get the next page.

#### C. Common Rules in 2D Sequences

| Rule | What changes |
|---|---|
| Rotation | Figure turns by a fixed angle each step |
| Addition | A new line, dot, or shade is added each step |
| Subtraction | A part is removed each step |
| Shading | Shaded/unshaded alternates or spreads |
| Position | A dot or part moves around the figure |

#### D. Worked Example: Rotation Sequence

```
Step 1:    Step 2:    Step 3:    Step 4:
   ↑          →          ↓          ←
 (up)      (right)    (down)     (left)
```

**Question:** What is step 5?

**Solution:** Each step rotates 90° clockwise. After ← (left), the next 90° clockwise turn is ↑ (up).

**Answer:** Arrow pointing up.

#### E. Common Mistake

**Assuming rotation direction without checking.** Always verify clockwise vs anticlockwise from consecutive terms before predicting.

---

### 4.2 Three-Dimensional Visual Sequences

#### A. Introduction

A **3D visual sequence** is a series of solid objects (cubes, blocks, arrangements) that change by a rule — for example, a cube rotates, or blocks are added one at a time.

Why it matters: You must visualise the 3D object and track one visible face or corner through the sequence.

#### B. Intuitive Explanation

Imagine a die on a table. Each step you rotate it 90° about a vertical axis. The face that was front becomes right, right becomes back, etc. Track one face to predict the next view.

#### C. Worked Example: Cube Rotation Sequence

A cube with faces labelled Front (F), Right (R), Top (T) is rotated 90° clockwise (looking from top) each step.

| Step | Front | Right | Top |
|---|---|---|---|
| 1 | F | R | T |
| 2 | R | B (back) | T |
| 3 | B | L (left) | T |
| 4 | L | F | T |

**Question:** What is at Front in step 5?

**Solution:** The cycle F → R → B → L → F repeats every 4 steps. Step 5 = step 1 → Front is F.

**Answer:** F.

#### D. Common Mistake

**Forgetting which axis the rotation is about.** A cube rotated about a vertical axis keeps the same Top face; rotated about a horizontal axis, Top changes. Identify the axis first.

---

### 4.3 Shape Progression

#### A. Introduction

**Shape progression** means figures grow or change in a regular way — for example, adding one row of blocks, or increasing the number of sides.

#### B. Common Progressions

- Number of sides: 3, 4, 5, 6, ... (triangle → square → pentagon → hexagon)
- Number of dots: 1, 3, 6, 10, ... (triangular numbers)
- Number of blocks: 1, 4, 9, 16, ... (square numbers)

#### C. Worked Example

Sequence of figures made of squares: 1 square, 4 squares (2×2), 9 squares (3×3), __

**Solution:** These are square numbers $n^2$: $1^2=1$, $2^2=4$, $3^2=9$. Next is $4^2=16$ squares (4×4).

**Answer:** 16 squares (4×4 arrangement).

#### D. Common Mistake

**Confusing the count of small squares with the figure number.** Figure $n$ has $n^2$ small squares; do not answer "$n$" when asked for the count.


---

### 4.4 Rotational Patterns

#### A. Introduction

A **rotational pattern** is a sequence in which each figure is obtained by rotating the previous one by a fixed angle, either clockwise or anticlockwise.

Why it matters: You must identify the angle and direction, then apply them to find the next figure.

#### B. Step-by-Step Method

1. Pick a distinctive feature (a shaded corner, an arrow, a mark).
2. Measure its rotation from figure 1 to figure 2 (angle and direction).
3. Verify the same rotation from figure 2 to figure 3.
4. Apply it once more to get the answer.

#### C. Worked Example

```
Fig 1:   ↑     Fig 2:   →     Fig 3:   ↓     Fig 4:   ←
         (up)          (right)       (down)      (left)
```

**Question:** What is Fig 5?

**Solution:** Each step rotates 90° clockwise. After ← comes ↑.

**Answer:** Arrow pointing up.

#### D. Common Mistake

**Assuming the same direction throughout.** Some sequences alternate clockwise and anticlockwise. Check every consecutive pair.

---

### 4.5 Symmetry Patterns

#### A. Introduction

A **symmetry pattern** is a sequence in which each figure has a symmetry property (line symmetry or rotational symmetry), and the pattern relates to which sides or corners are symmetric.

Why it matters: Symmetric figures look the same after certain rotations or reflections, which can make two different transformations produce identical results — a common exam trap.

#### B. Worked Example

A square with a dot in one corner is rotated 90° repeatedly:

```
Step 1: dot at top-left
Step 2: dot at top-right
Step 3: dot at bottom-right
Step 4: dot at bottom-left
Step 5: dot at top-left (back to start)
```

**Question:** Where is the dot at step 8?

**Solution:** The cycle repeats every 4 steps. Step 8 = step 4 → dot at bottom-left.

**Answer:** Bottom-left.

#### C. Common Mistake

**Forgetting the cycle length.** A square returns to the same appearance after 4 quarter-turns (360°). Use modulo arithmetic: step $n$ is same as step $(n-1) \bmod 4 + 1$.

---


---

### 4.6 Cube-Based Reasoning

#### A. Introduction

**Cube-based reasoning** means working with one or more cubes: their visible faces, opposite faces, adjacent faces, and how they look when rotated.

Why it matters: GATE shows views of a cube or a stack of cubes and asks about opposite faces, adjacent faces, or visible counts.

#### B. Adjacent vs Opposite Faces

- **Adjacent faces** share an edge (they can be seen together in one view).
- **Opposite faces** never share an edge; they can never be seen together in a single view of a cube.

#### C. Worked Example: Adjacent Faces

Three faces meet at each corner of a cube. If faces A, B, C are visible together in one view, then A, B, C are pairwise adjacent — none is opposite another.

**Question:** Can faces A and B be opposite if they appear together in a view?

**Solution:** No. Opposite faces are never visible together.

**Answer:** No.

#### D. Common Mistake

**Assuming two faces not seen together must be opposite.** Absence of evidence is not evidence: two adjacent faces might simply not be shown together in the given views.

---

### 4.7 Nets of Cubes and Cuboids

#### A. Introduction

A **net** is a 2D arrangement of squares (or rectangles) that can be folded into a 3D cube (or cuboid). A cube net has exactly 6 squares.

Why it matters: From a net, you determine which faces become opposite and adjacent after folding.

#### B. Cube Nets

There are 11 distinct nets of a cube. The common "cross" net:

```
    [a]
[b][c][d][e]
    [f]
```

**Folding rule:** Choose one square as the base (front). Fold its four neighbours up as the four sides. The sixth square folds to become the top or bottom (or back).

#### C. Opposite-Face Rule for Nets

In a straight row of squares, alternate squares are opposite after folding:
- Squares with exactly one square between them in a row/column → opposite.

In the cross net above: b and d are opposite; a and f are opposite; c and e are opposite.

#### D. Worked Example

Cross net with faces labelled:

```
    [a]
[b][c][d][e]
    [f]
```

**Question:** Which face is opposite c?

**Solution:** c is adjacent to b (left), d (right), a (above), f (below). The only face not adjacent to c is e.

**Answer:** e is opposite c.

#### E. Cuboid Nets

A cuboid net has 6 rectangles: 3 pairs of identical rectangles. Opposite faces are identical in size and are not adjacent in the folded solid.

#### F. Common Mistake

**Assuming every arrangement of 6 squares folds into a cube.** Some 6-square arrangements overlap when folded and are not valid nets. GATE usually gives valid nets, but if asked "which is NOT a net," check for overlaps.

---

### 4.8 Identifying Opposite and Adjacent Faces

#### A. Introduction

Given two or three views of a cube, determine which faces are opposite (never seen together) and which are adjacent (seen together).

#### B. Method: The Common-Face Technique

If two views share a common face, list the faces adjacent to that common face in each view. Faces that appear with the common face in both views are adjacent to it; the remaining face (not adjacent to it in any view) is opposite.

#### C. Worked Example

View 1 shows faces A, B, C together. View 2 shows faces A, D, E together.

**Question:** Which face is opposite A?

**Solution:** A is adjacent to B, C (view 1) and D, E (view 2). So A is adjacent to B, C, D, E — four faces. A cube has only one opposite face, and the sixth face F is the only one not adjacent to A.

**Answer:** F is opposite A.

#### D. Adjacency Summary

- If two faces appear together in any view → adjacent.
- If two faces never appear together across all views → likely opposite (confirm there are exactly 6 faces).

---

### 4.9 Visualizing Objects from Different Perspectives

#### A. Introduction

The same 3D object looks different from the front, top, side, or a corner. **Perspective** means the viewpoint.

Why it matters: GATE shows an object and asks which 2D view (front/top/side) matches, or vice versa.

#### B. Standard Views

| View | What you see |
|---|---|
| Front view | Width × Height |
| Top view | Width × Depth |
| Side view | Depth × Height |

#### C. Worked Example: Cube

A cube looks like a square from the front, top, or side — all three views are identical squares.

A cuboid (tall box) looks like a tall rectangle from front, a thin rectangle from side, and a rectangle from top.

#### D. Common Mistake

**Assuming front and top views have the same dimensions.** Front = width × height; top = width × depth. They match only if height = depth.

---

### 4.10 Counting Visible and Hidden Faces; Basic Orientation

#### A. Introduction

Count how many faces of a cube/cuboid stack are visible from a given angle, and how many are hidden.

#### B. Visible/Hidden Counting

For a single cube on a table, viewed from a corner:
- Visible: 3 faces (front, top, one side).
- Hidden: 3 faces (bottom on table, back, other side).

For a stack of cubes, count visible small faces, then subtract:
- Bottom faces resting on the table (hidden).
- Faces where two cubes touch (2 hidden faces per contact).

#### C. Worked Example

Two cubes side by side on a table, viewed from the front.

**Question:** How many faces are visible?

**Solution:** Each cube shows its front face = 2 visible front faces. Top faces visible = 2. Side faces: left side of left cube (1) + right side of right cube (1) = 2. Bottom faces on table hidden. Touching faces hidden.

Total visible = 2 (front) + 2 (top) + 2 (sides) = 6.

**Answer:** 6 faces visible.

#### D. Basic Orientation

Orient yourself: imagine standing at the viewpoint. "Front" is what faces you; "top" is up; "left/right" are from YOUR perspective, not the object's.

#### E. Common Mistake

**Confusing object's left with viewer's left.** Always use the viewer's left/right unless the question says otherwise.


---

## Part 4 Practice Set (Q31–Q40)

**Q31.** A sequence of arrows: ↑, →, ↓, __. What comes next?
- (a) ↑ (b) → (c) ← (d) ↓

**Q32.** A sequence of dots: 1, 3, 6, 10, __. How many dots come next?
- (a) 12 (b) 15 (c) 16 (d) 20

**Q33.** A cube has F at the front and R at the right. It is turned 90° clockwise about a vertical axis, four times. What is at the front now?
- (a) F (b) R (c) B (d) L

**Q34.** What is the greatest number of faces of a cube that you can see in one view?
- (a) 1 (b) 2 (c) 3 (d) 6

**Q35.** A cube net is shown. Which face is opposite face 3?

```
      [1]
[2] [3] [4] [5]
      [6]
```

- (a) 4 (b) 5 (c) 6 (d) 1

**Q36.** Three cubes are placed in a row on a table. You look at them from the front, from slightly above, and from the left. How many faces can you see?
- (a) 6 (b) 7 (c) 8 (d) 9

**Q37.** A 3×3×3 block is built from small cubes. How many small cubes are there?
- (a) 9 (b) 18 (c) 27 (d) 54

**Q38.** How many different nets does a cube have?
- (a) 6 (b) 8 (c) 11 (d) 14

**Q39.** A cuboid measures 4 cm × 2 cm × 3 cm. How many of its faces are 4 cm × 2 cm rectangles?
- (a) 1 (b) 2 (c) 3 (d) 4

**Q40.** Two views of a labelled cube are given. View 1 shows faces 1, 2, 3. View 2 shows faces 1, 4, 5. Which face is opposite face 1?
- (a) 2 (b) 3 (c) 6 (d) 4

---

# Part 5 — Solving Strategy and Mixed Practice (Q41–Q48)

### 5.1 General Solving Strategy for Spatial Aptitude

Follow these steps for every spatial question:

**Step 1 — Identify the topic.** Is it transformation, assembly, paper folding, or cube/pattern? This decides your method.

**Step 2 — Pick one feature.** Choose a distinctive corner, dot, shaded region, or edge. Do not try to judge the whole figure at once.

**Step 3 — Track the feature through the operation.**
- Rotation: where does the feature go after the turn?
- Reflection: where does it appear after the flip?
- Translation: where does it land after the slide?
- Folding: which layer is the feature on, and where does it mirror?

**Step 4 — Eliminate.** Reject every option where the tracked feature is wrong.

**Step 5 — Confirm with a second feature.** If more than one option remains, track another feature.

### 5.2 How to Solve Mentally

- Use your fingers to trace fold lines or rotation angles in the air or on the paper.
- For rotations, picture a clock face. 90° clockwise from UP is RIGHT.
- For mirrors, picture left-right swap only; top-bottom unchanged.
- For water images, picture top-bottom swap only; left-right unchanged.
- For folding, work backwards: unfold the last fold first.

### 5.3 Common Visual Reasoning Mistakes and How to Avoid Them

| Mistake | Why it happens | How to avoid |
|---|---|---|
| Mixing clockwise / anticlockwise | Not picturing a clock | Draw a quick clock arrow |
| Confusing mirror with water image | Both are reflections | Mirror = left-right swap; water = top-bottom swap |
| Counting layers wrong | Forgetting folds double layers | One fold = 2 layers; two folds = 4 layers |
| Assuming order doesn't matter | Intuition says operations commute | Apply in stated order; track one feature |
| Guessing the whole figure | Eye jumps to a wrong conclusion | Track one feature at a time |

### 5.4 Mixed Practice Set (Q41–Q48)

**Q41.** A sheet of paper is folded in half vertically and then in half horizontally. A single hole is punched near the centre of the folded packet (not exactly on any fold line). How many holes appear on unfolding?
- (a) 1 (b) 2 (c) 4 (d) 8

**Q42.** The number 6 on a standard die is opposite which number?
- (a) 1 (b) 2 (c) 3 (d) 4

**Q43.** An arrow pointing UP is rotated 270° clockwise. Which way does it point finally?
- (a) UP (b) DOWN (c) LEFT (d) RIGHT

**Q44.** Which of the following is NOT a valid net of a cube?
- (a) Six squares in a cross: a row of four, with one square above the second and one below the second
- (b) Six squares forming a 2×3 rectangle
- (c) Six squares in a staircase: two squares, then two more offset by one, then two more offset again
- (d) A row of four, with one square above the second and one square below the third

**Q45.** A sheet is folded in half vertically, then in half horizontally. Two holes are punched through the packet, neither on a fold line. How many holes appear on unfolding?
- (a) 4 (b) 6 (c) 8 (d) 16

**Q46.** A square sheet is folded once along a diagonal. One hole is punched through both layers, not on the fold. How many holes appear?
- (a) 1 (b) 2 (c) 3 (d) 4

**Q47.** A 3×3×3 cube is painted on all its outer faces and then cut into 27 small cubes. How many small cubes have exactly two painted faces?
- (a) 6 (b) 8 (c) 12 (d) 24

**Q48.** In the same painted 3×3×3 cube, how many small cubes have exactly one painted face?
- (a) 6 (b) 8 (c) 12 (d) 1

---

# Part 6 — Complete Answer Key with Explanations

All 48 questions in this chapter are **original practice questions written for this guide**, in the style of GATE General Aptitude. None of them is a previous-year GATE question, and none is claimed to be one.

## 6.1 Quick Answer Table

| Q | Ans | Q | Ans | Q | Ans | Q | Ans |
|---|---|---|---|---|---|---|---|
| 1 | d | 13 | b | 25 | a | 37 | c |
| 2 | c | 14 | b | 26 | b | 38 | c |
| 3 | b | 15 | b | 27 | b | 39 | b |
| 4 | b | 16 | b | 28 | a | 40 | c |
| 5 | a | 17 | c | 29 | a | 41 | c |
| 6 | c | 18 | b | 30 | b | 42 | a |
| 7 | b | 19 | b | 31 | c | 43 | c |
| 8 | a | 20 | b | 32 | b | 44 | b |
| 9 | b | 21 | b | 33 | a | 45 | c |
| 10 | b | 22 | b | 34 | c | 46 | b |
| 11 | b | 23 | b | 35 | b | 47 | c |
| 12 | a | 24 | b | 36 | b | 48 | a |

---

## 6.2 Part 1 Solutions (Q1–Q10)

**Q1 — (d) RIGHT.** Picture a clock. A quarter turn clockwise takes the 12 o'clock direction to the 3 o'clock direction, that is, UP to RIGHT. The triangle keeps its shape and only its facing changes.

**Q2 — (c) Position only.** Translation slides the figure. Size, shape and orientation all stay the same. Only the coordinates change: every point $(x,y)$ becomes $(x+3, y+2)$.

**Q3 — (b) It is flipped left-right.** A vertical mirror line swaps left and right and keeps top and bottom. The letter F has its vertical stroke on the left; in the mirror image that stroke is on the right. The image is *not* upside down — that would be a rotation by 180° or a water image.

**Q4 — (b) Same result.** A half turn is a half turn. Turning 180° clockwise and turning 180° anticlockwise both land on the same place, because 180° clockwise plus 180° anticlockwise equals a full turn of 360°, which is no change. Only for 90° and 270° do the two directions differ.

**Q5 — (a) LEFT.** A vertical mirror swaps left and right. An arrow pointing right therefore points left in the image. Top and bottom do not change.

**Q6 — (c) Double.** Scaling by factor $k=2$ multiplies every length by 2. Angles stay the same, so the shape is similar, not distorted.

**Q7 — (b) Translation, rotation, or reflection.** These three are the **rigid** transformations: they keep all lengths and all angles. Scaling changes lengths, so it produces a *similar* figure, not a congruent one.

**Q8 — (a) LEFT.** Anticlockwise is the opposite of the clock's direction. From UP, a quarter turn anticlockwise goes to 9 o'clock, which is LEFT.

**Q9 — (b) Top and bottom.** A horizontal mirror line (a water image) swaps top and bottom and keeps left and right. A vertical mirror does the opposite.

**Q10 — (b) Top.** The axis of rotation is vertical, so it passes through the top and bottom faces. Those two faces spin in place; the four side faces exchange positions.

---

## 6.3 Part 2 Solutions (Q11–Q20)

**Q11 — (b) A rectangle.** Two identical right triangles joined along their hypotenuses form a quadrilateral with four right angles (each triangle contributes two right angles at opposite corners) and equal opposite sides. If the triangles are isosceles right triangles, the rectangle is a square — a square is a special rectangle, so (b) is still correct.

**Q12 — (a) Two congruent right triangles.** A diagonal of a rectangle splits it into two triangles of equal area and equal shape. Each has one right angle (a corner of the rectangle) and the diagonal as hypotenuse.

**Q13 — (b) A small square.** The missing piece must match the hole exactly in shape and size. A square hole needs a square piece.

**Q14 — (b) Circle.** Square, rectangle, rhombus and parallelogram are all quadrilaterals with straight sides and four vertices. The circle has a curved boundary and no vertices.

**Q15 — (b) Square, rectangle, rhombus, parallelogram.** All four are parallelograms, so both pairs of opposite sides are parallel. A trapezium has only one pair; a triangle and a circle have none.

**Q16 — (b) Shaded square.** The rule alternates shading: shaded, unshaded, shaded, unshaded. The next term is shaded. The shape itself never changes.

**Q17 — (c) Circle C.** C is outside the box (given) and touches B (given). A is inside the box, so it fails the first condition even though it touches B.

**Q18 — (b) A matching curved edge of the same shape.** Edges join only when their boundaries coincide. A curve can meet only an identical curve, in the matching direction.

**Q19 — (b) A rectangle.** Two congruent squares side by side make a rectangle twice as long as it is wide. It is a square only if the two squares are placed one on top of the other, which is not edge to edge.

**Q20 — (b) No inward dents.** A convex shape has every internal angle less than 180°, so a straight line between any two points of the shape stays inside it. A concave shape has at least one inward dent.

---

## 6.4 Part 3 Solutions (Q21–Q30)

**Q21 — (b) 2.** One fold gives 2 layers. One punch through both layers gives $1 \times 2^{1} = 2$ holes, mirrored across the crease.

**Q22 — (b) 4.** Two folds give $2^{2} = 4$ layers. One punch gives $1 \times 4 = 4$ holes. The punch is not on a crease, so no holes merge.

**Q23 — (b) Twice, symmetric about the fold.** A cut on the crease is copied to the other side of the crease. The two copies touch along the crease, so the result is one symmetric notch made of two mirrored halves.

**Q24 — (b) Two triangles symmetric about the fold.** The notch is cut through 2 layers, so it appears twice, mirrored across the crease. If the notch were cut exactly on the crease, the two halves would join into one diamond.

**Q25 — (a) The number of layers.** Each layer carries its own copy of the cut. With 2 folds there are 4 layers, so a corner cut can appear up to 4 times. Colour, scissors and lighting have no effect.

**Q26 — (b) 2.** One fold in half doubles the sheet into 2 layers.

**Q27 — (b) One hole.** The punch straddles the crease, so the two mirrored halves are not separate holes — they join into a single hole centred on the crease. This is the crease exception: $H = 1 \times 2^{1-1} = 1$.

**Q28 — (a) Symmetric about the diagonal.** A diagonal fold makes the diagonal a line of symmetry. The hole and its copy are mirror images across that diagonal, so their coordinates are swapped.

**Q29 — (a) Every fold line.** Unfolding mirrors the pattern across each crease in turn, starting with the last fold. So the final pattern is symmetric about every crease, not only the first or the last.

**Q30 — (b) A full circle.** The semicircle is cut with its flat side on the crease. Unfolding joins the two half-circles across the crease into one complete circle.

---

## 6.5 Part 4 Solutions (Q31–Q40)

**Q31 — (c) ←.** Each term is the previous term turned 90° clockwise: UP → RIGHT → DOWN → LEFT. After LEFT comes UP only on the fifth step; the fourth step is LEFT.

**Q32 — (b) 15.** The differences are 2, 3, 4, so the next difference is 5: $10 + 5 = 15$. These are the triangular numbers $\frac{n(n+1)}{2}$: 1, 3, 6, 10, 15.

**Q33 — (a) F.** Four quarter turns make one full turn of 360°, so the cube returns exactly to its starting position. The front face is F again.

**Q34 — (c) 3.** From a corner viewpoint you see three faces that meet at that corner: for example front, top and right. You can never see two opposite faces at once, so 4 or more is impossible.

**Q35 — (b) 5.** In the cross net, face 3 is adjacent to 2 (left), 4 (right), 1 (above) and 6 (below). That is four neighbours. A cube face has exactly four neighbours, so the only remaining face, 5, must be opposite 3. Shortcut: in a straight row, squares separated by exactly one square are opposite — 3 and 5 have 4 between them.

**Q36 — (b) 7.** Front faces: 3. Top faces: 3. Left end face: 1. The right end faces away from you, and the touching faces are hidden. Total $= 3 + 3 + 1 = 7$. For $n$ cubes in a row seen from front, top and one end, the count is $2n + 1$.

**Q37 — (c) 27.** The block is $3 \times 3 \times 3 = 27$ small cubes. Count layer by layer: 9 + 9 + 9.

**Q38 — (c) 11.** A cube has exactly 11 distinct nets, ignoring rotations and reflections of the net itself. Six squares can be arranged in 35 ways, but only 11 of those arrangements fold without overlap.

**Q39 — (b) 2.** A cuboid has three pairs of identical opposite faces: $4\times2$, $4\times3$ and $2\times3$. So the $4\times2$ face appears twice.

**Q40 — (c) 6.** Face 1 appears with 2 and 3 in view 1, and with 4 and 5 in view 2. So 1 is adjacent to 2, 3, 4 and 5 — four neighbours, which is the maximum. The only face left is 6, so 6 is opposite 1.

---

## 6.6 Part 5 Solutions (Q41–Q48)

**Q41 — (c) 4.** Two folds give $2^{2} = 4$ layers. The punch is not on a fold line, so no holes merge: $1 \times 4 = 4$ holes, one in each quarter, symmetric about both centre lines.

**Q42 — (a) 1.** On a standard die the opposite pairs are 1–6, 2–5 and 3–4. So 6 is opposite 1. A quick check: 6, 2 and 3 meet at one corner, and 1, 2 and 3 meet at another; 6 and 1 can never be seen together.

**Q43 — (c) LEFT.** Three quarter turns clockwise: UP → RIGHT (90°) → DOWN (180°) → LEFT (270°). Equivalently, 270° clockwise is the same as 90° anticlockwise.

**Q44 — (b) A 2×3 rectangle.** Six squares in a 2×3 block cannot fold into a cube: the four squares of the outer ring close into a tube of only four faces and the remaining two overlap. The other three options are all valid nets (the cross, the staircase, and the offset 1-4-1).

**Q45 — (c) 8.** Layers $= 2^{2} = 4$. Punches $= 2$, neither on a crease. $H = 2 \times 4 = 8$.

**Q46 — (b) 2.** A diagonal fold gives 2 layers. The punch is not on the crease, so $H = 1 \times 2 = 2$, mirrored across the diagonal.

**Q47 — (c) 12.** A small cube has exactly two painted faces only if it sits on an **edge** of the big cube but not at a corner. A $3\times3\times3$ cube has 12 edges, and each edge has exactly one such middle cube. So the answer is 12.

**Q48 — (a) 6.** A small cube has exactly one painted face only if it is the **centre** of a face of the big cube. There are 6 faces, so 6 such cubes. For completeness: 8 corner cubes have 3 painted faces, 12 edge cubes have 2, 6 face-centre cubes have 1, and the 1 cube at the very centre has 0. Check: $8 + 12 + 6 + 1 = 27$.

---

# Appendix A — Spatial Aptitude Quick Reference Card

### A.1 The four transformations

| Transformation | What changes | What stays the same | Effect on facing |
|---|---|---|---|
| Translation | Position | Size, shape, orientation | Unchanged |
| Rotation | Position and facing | Size, shape | Turns by the angle |
| Reflection | Position and handedness | Size, shape | Mirrored |
| Scaling | Size | Shape (angles), proportions | Unchanged |

### A.2 Rotation table (arrow pointing UP)

| Turn | Clockwise | Anticlockwise |
|---|---|---|
| 90° | RIGHT | LEFT |
| 180° | DOWN | DOWN |
| 270° | LEFT | RIGHT |
| 360° | UP | UP |

### A.3 Mirrors

| Mirror | Swaps | Keeps |
|---|---|---|
| Vertical mirror line (side mirror) | Left ↔ right | Top and bottom |
| Horizontal mirror line (water image) | Top ↔ bottom | Left and right |
| Diagonal mirror line | Swaps coordinates $(x,y) \to (y,x)$ | Points on the diagonal |

### A.4 Paper folding

- Layers after $n$ half-folds: $L = 2^{n}$.
- Holes: $H = p \times 2^{n-k}$, where $p$ = punches, $n$ = folds, $k$ = creases through the punch.
- Unfold in reverse order, mirroring across each crease.
- Crease = line of symmetry of the final pattern.
- Cut on a crease → one joined shape. Cut off a crease → separate copies.

### A.5 Cubes

- Faces 6, edges 12, vertices 8. Euler's formula: $V - E + F = 2$, so $8 - 12 + 6 = 2$.
- Opposite faces are never seen together; adjacent faces share an edge.
- Three faces meet at every corner, so at most 3 faces are visible in one view.
- 11 distinct nets; a valid net has 6 squares and folds without overlap.
- In a straight row of a net, squares with one square between them become opposite faces.
- Painted $n \times n \times n$ cube: corners $= 8$ (3 painted faces), edge cubes $= 12(n-2)$ (2 painted), face centres $= 6(n-2)^2$ (1 painted), hidden core $= (n-2)^3$ (0 painted).

### A.6 Counting visible faces of a row of cubes

For $n$ cubes in a row on a table, seen from the front, from above, and from one end: visible faces $= 2n + 1$.

---

# Appendix B — Pre-Exam Checklist

Before the exam, check that you can do each of these without drawing:

- [ ] Say which way an arrow points after 90°, 180° and 270° turns, in both directions.
- [ ] Tell a rotation from a reflection by tracking one asymmetric feature.
- [ ] Explain why 180° clockwise equals 180° anticlockwise.
- [ ] Give the mirror image and the water image of a simple letter or number.
- [ ] Count the lines of symmetry of a square, rectangle, equilateral triangle and circle.
- [ ] Join two triangles into a rectangle, a square, a parallelogram and a larger triangle.
- [ ] Find the odd one out by sides, symmetry, convexity or parallel sides.
- [ ] Compute layers and holes for 1, 2 and 3 folds, including punches on a crease.
- [ ] Locate holes by mirroring coordinates across vertical, horizontal and diagonal creases.
- [ ] Predict the unfolded shape after cutting a crease corner and an outer corner.
- [ ] Continue a 2D sequence by rotation, addition, shading or size change.
- [ ] Track one face of a cube through a rotation sequence.
- [ ] Name the opposite face from a net, and from two views of a cube.
- [ ] Draw the front, top and side views of a simple block arrangement.
- [ ] Count visible and hidden faces of a cube or a row of cubes.
- [ ] Solve the painted-cube counts for $n = 3$ and $n = 4$.

### Exam-room habits

1. Read the question twice: does it ask for the *number* of holes or the *pattern*?
2. Track one feature, not the whole figure.
3. Eliminate options that break symmetry about a crease.
4. If two options remain, track a second feature.
5. Do not spend more than about 90 seconds on one spatial question; mark it and return.

---

## References

### Official

1. **GATE 2027 Organising Institute — IIT Madras.** Official GATE portal, including the syllabus for each paper. <https://gate.iitm.ac.in/>
2. **GATE 2027 General Aptitude syllabus (Section 4: Spatial Aptitude).** The copy supplied with this project: `syllabus/GA_GATE2027_Syllabus.pdf`.

### Textbooks and Standard References

3. **Aggarwal, R. S.** *A Modern Approach to Verbal and Non-Verbal Reasoning.* S. Chand. The standard Indian practice book for series, analogy, paper folding, cube and dice problems.
4. **NCERT.** *Mathematics Textbook for Class VII* and *Class VIII* — chapters on symmetry and visualising solid shapes. National Council of Educational Research and Training. Free PDFs at <https://ncert.nic.in/textbook.php>.
5. **Coxeter, H. S. M., and Greitzer, S. L.** *Geometry Revisited.* Mathematical Association of America. For the formal treatment of congruence, similarity and symmetry.
6. **Epp, S. S.** *Discrete Mathematics with Applications.* Cengage. Chapter on functions and transformations, useful for the coordinate rules of translation, rotation and reflection.

### Enrichment (not required by the syllabus)

7. **Gardner, M.** *Mathematics, Magic and Mystery.* Dover. Paper folding, nets and dissection puzzles explained for a general reader.
8. **Wolfram MathWorld — Cube Net.** <https://mathworld.wolfram.com/CubeNet.html> Lists the 11 nets of a cube.

> **Note on sources.** All 48 practice questions in this chapter are original, written for this guide in the style of GATE General Aptitude. No previous-year GATE question is reproduced or claimed, and no weightage figure is asserted. The syllabus quotation in Part 0 is taken from the official GATE General Aptitude syllabus supplied with this project.

---

### How to Use This Chapter From Now On

| Week | Task |
|---|---|
| 1 | Part 0 and Part 1 (§1.1–§1.6), then Q1–Q6 |
| 2 | Part 1 (§1.7–§1.10), then Q7–Q10 |
| 3 | Part 2, then Q11–Q20 |
| 4 | Part 3 (§3.1–§3.4), then Q21–Q26 |
| 5 | Part 3 (§3.5–§3.7), then Q27–Q30 and Q45–Q46 |
| 6 | Part 4, then Q31–Q40 |
| 7 | Part 5 and Q41–Q44, Q47–Q48 |
| 8 | Appendix A and B; redo all 48 questions under time |


