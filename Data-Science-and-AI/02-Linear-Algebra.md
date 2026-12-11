# Linear Algebra for GATE DA — A Complete Beginner's Guide

> **Who this chapter is for.** A student preparing for GATE Data Science and Artificial Intelligence (DA) 2027 who has little or no background in mathematics beyond school arithmetic. Every idea is built from zero. First you will see a real problem that needs the idea. Then you will see the idea in plain English. Then you will see the formal definition, the formula, and a fully worked calculation. Nothing is assumed except addition, subtraction, multiplication, division, squares and square roots.
>
> **How to read it.** Read Part 0. It teaches the notation that the rest of the chapter uses. Then read Parts 1 to 11 in order, because each part uses the words defined in the parts before it. Every part has the same shape: intuition, formal definition, formulas and derivations, worked examples with every arithmetic step shown, common mistakes, and practice questions. The full solutions to all 80 practice questions are in Part 15, so you can attempt any question without seeing the answer.
>
> **What this chapter covers.** The complete Linear Algebra section of the official GATE DA syllabus: mathematical foundations, vector spaces, matrices, special matrices (projection, orthogonal, idempotent, partitioned), determinants, systems of linear equations, rank and nullity, eigenvalues and eigenvectors, quadratic forms, LU decomposition and singular value decomposition, and projections with their least-squares connection.
>
> **Labelling convention.** Every practice question in this chapter was written for this book. None of them is a previous-year GATE question, and this chapter does not claim that any named problem is one. Questions that imitate the *style* of a GATE question are marked **[GATE-style]**. No claim is made about how many marks a topic has carried in past papers, because reliable public data on that is not available.
>
> **What is official and what is supporting material.** Parts 2 to 11 cover the official syllabus. Part 0 and the geometry inside Part 1 are supporting prerequisite knowledge, included because the syllabus assumes them without stating them. Short passages marked *Enrichment* go a little beyond what GATE asks; they are there to connect ideas and you may skip them on a first reading.

---

## Table of Contents

**Foundations**

- [Part 0 — The Toolkit: Numbers, Symbols, and Summation](#part-0--the-toolkit-numbers-symbols-and-summation)
- [Part 1 — Vectors: Lists of Numbers That Have Direction](#part-1--vectors-lists-of-numbers-that-have-direction)

**The syllabus core**

- [Part 2 — Vector Spaces: The Rules Behind All of Linear Algebra](#part-2--vector-spaces-the-rules-behind-all-of-linear-algebra)
- [Part 3 — Matrices: Arrays That Move Space](#part-3--matrices-arrays-that-move-space)
- [Part 4 — Special Matrices: Projection, Orthogonal, Idempotent, Partitioned](#part-4--special-matrices-projection-orthogonal-idempotent-partitioned)
- [Part 5 — Determinants: The Volume Scaling Number](#part-5--determinants-the-volume-scaling-number)
- [Part 6 — Systems of Linear Equations](#part-6--systems-of-linear-equations)
- [Part 7 — Rank and Nullity: How Much Information a Matrix Carries](#part-7--rank-and-nullity-how-much-information-a-matrix-carries)
- [Part 8 — Eigenvalues and Eigenvectors: The Directions That Do Not Turn](#part-8--eigenvalues-and-eigenvectors-the-directions-that-do-not-turn)
- [Part 9 — Quadratic Forms: Curves and Bowls Written as Matrices](#part-9--quadratic-forms-curves-and-bowls-written-as-matrices)
- [Part 10 — Matrix Decompositions: Breaking a Matrix into Understandable Pieces](#part-10--matrix-decompositions-breaking-a-matrix-into-understandable-pieces)
- [Part 11 — Projections: The Closest Point in a Subspace](#part-11--projections-the-closest-point-in-a-subspace)

**Reference and practice**

- [Part 12 — Matrix Operation Reference Sheet](#part-12--matrix-operation-reference-sheet)
- [Part 13 — Identities, Properties, and Comparison Tables](#part-13--identities-properties-and-comparison-tables)
- [Part 14 — Exam Strategy and Question Patterns](#part-14--exam-strategy-and-question-patterns)
- [Part 15 — Answers and Full Solutions](#part-15--answers-and-full-solutions)
- [References](#references)

---

## Part 0 — The Toolkit: Numbers, Symbols, and Summation

### 0.1 What linear algebra is, and why a data scientist needs it

Linear algebra is the mathematics of **straight-line relationships** and of **arrays of numbers**. That sounds small. It is not. Almost every computation in machine learning is a matrix multiplication, a dot product, or a projection.

Here are four concrete jobs that linear algebra does in the GATE DA syllabus:

1. **A dataset is a matrix.** If you measure the height and weight of 1000 people, you have 1000 rows and 2 columns. That is a matrix. Every operation you do on data — centring, scaling, fitting a model — is an operation on that matrix.
2. **A model's parameters are a vector.** A linear regression model with 5 inputs has 5 weights stored as a vector $w$. Predicting an output is a dot product $w^\top x$.
3. **Dimensionality reduction is a decomposition.** Principal Component Analysis (PCA) is the singular value decomposition, which you will meet in Part 10, applied to a data matrix.
4. **Solving equations is inversion and elimination.** Training some models reduces to solving $Ax=b$. Part 6 does this by hand, and Part 7 explains when a solution exists at all.

So the subject is not abstract for its own sake. Each abstract definition in this chapter exists because it makes one of those jobs easy to reason about. When you meet a definition, ask: *what problem does this definition let me solve?* The chapter will always tell you.

### 0.2 The three objects: scalar, vector, matrix

All of linear algebra is built from three kinds of object. Learn them now.

| Object | Plain meaning | Example | Symbol style |
|---|---|---|---|
| **Scalar** | A single number | $3$, $-1.5$, $\pi$, $\lambda$ | lowercase letter, often Greek: $a, x, \lambda, \alpha$ |
| **Vector** | An ordered list of numbers | $(2, 5, -1)$ | bold lowercase $\mathbf{v}$, or $v$ with an arrow $\vec{v}$; this book also writes $x$ |
| **Matrix** | A rectangular grid of numbers | $\begin{bmatrix}1&2\\3&4\end{bmatrix}$ | capital letter: $A, B, M$ |

The word **scalar** comes from *scale*. A scalar scales things: it stretches or shrinks a vector. It carries size but no direction.

A **vector** carries both size and direction, or more generally, it is a list of measurements in a fixed order. The order matters: $(2,5)$ and $(5,2)$ are different vectors.

A **matrix** is a stack of vectors. Its columns and its rows are each vectors. Most of this chapter is about the surprising fact that a grid of numbers can be understood as a *function* that moves vectors around.

**Notation you will see everywhere.**

- $x \in \mathbb{R}$ means "$x$ is a real number". $\mathbb{R}$ is the set of all real numbers.
- $x \in \mathbb{R}^n$ means "$x$ is a vector with $n$ real entries". $\mathbb{R}^3$ is ordinary three-dimensional space.
- $A \in \mathbb{R}^{m \times n}$ means "$A$ is a matrix with $m$ rows and $n$ columns, all real".
- $n!$ means $n$ factorial: $4! = 4\cdot3\cdot2\cdot1 = 24$.

### 0.3 Coordinate systems: the idea that makes geometry algebraic

A **coordinate system** is a rule that turns a location into a list of numbers. This idea is the bridge between pictures and algebra, so it deserves care.

Draw two perpendicular lines. Call the horizontal one the $x$-axis and the vertical one the $y$-axis. Their crossing point is the **origin** $O=(0,0)$. Any point in the plane is now named by two numbers: how far right, and how far up.

```
        y
        ^
      4 |        . (3,3)
      3 |      /
      2 |     *  (2,2)
      1 |    /
        |   /
  ------+--+--------> x
     -1 |  1  2  3  4
     -1 |
```

The point $(3,3)$ means: move 3 units right, 3 units up. Going left or down uses negative numbers.

**Why this matters.** Once points have coordinates, geometry becomes arithmetic. "The midpoint of $A$ and $B$" becomes "average the coordinates". "A line" becomes "a set of points whose coordinates satisfy an equation". Every vector-space idea in Part 2 is a generalisation of this picture to $n$ dimensions, where $n$ can be 2, 3, 100, or 50 000.

**Points versus vectors.** A point is a *location*. A vector is a *displacement*: an instruction "go 3 right, 2 up". We draw both as an arrow from the origin, so in practice they look the same. Keep the difference in mind, because it explains later statements such as "a subspace must contain the origin" — a subspace is a set of *displacements*, and the zero displacement must be allowed.

**Degrees of freedom.** The plane needs exactly 2 numbers to name a location, so we say it is **2-dimensional**. Ordinary space needs 3. A dataset with 7 features is 7-dimensional in exactly the same sense: each record is one point in $\mathbb{R}^7$. You cannot draw it, but every formula in this chapter works in the same way.

### 0.4 Mathematical notation, decoded

Textbooks lose students mostly through symbols, not ideas. Here is the notation this chapter uses. Refer back to this table whenever a symbol is unfamiliar.

| Symbol | Read as | Meaning |
|---|---|---|
| $=$ | equals | The two sides are the same number |
| $\approx$ | is approximately | Close but not exact |
| $\neq$ | is not equal to | Different values |
| $\Rightarrow$ | implies / therefore | If the left is true, the right is true |
| $\Leftrightarrow$ | if and only if | Each side implies the other |
| $\in$ | is an element of | $3 \in \mathbb{R}$: 3 is a real number |
| $\notin$ | is not an element of | |
| $\forall$ | for all / for every | $\forall x \in \mathbb{R}$: for every real $x$ |
| $\exists$ | there exists | $\exists x$: some $x$ exists |
| $\mathbb{R}$ | the reals | All numbers on the number line |
| $\mathbb{R}^n$ | R-n | All lists of $n$ real numbers |
| $\mathbb{C}$ | the complex numbers | Numbers of the form $a+bi$ with $i^2=-1$ |
| $\{ \}$ | the set of | $\{1,2,3\}$: the set with those three elements |
| $\subseteq$ | is a subset of | Every element of the left is in the right |
| $\cap$ | intersection | Elements in both sets |
| $\cup$ | union | Elements in either set |
| $\emptyset$ | the empty set | A set with no elements |
| $\sum$ | sigma / sum of | Add up a list (Section 0.5) |
| $\prod$ | pi / product of | Multiply a list |
| $\sqrt{\;}$ | square root | $\sqrt{9}=3$ |
| $\|v\|$ | norm of v | Length of the vector $v$ |
| $\det(A)$ or $|A|$ | determinant of A | A single number computed from $A$ (Part 5) |
| $A^\top$ | A transpose | Rows and columns swapped (Part 3) |
| $A^{-1}$ | A inverse | The matrix that undoes $A$ (Part 3) |
| $\lambda$ | lambda | A scalar, very often an eigenvalue |
| $\mu$ | mu | A scalar, often a mean or a multiplicity |
| $\sigma$ | sigma | A scalar, often a singular value |
| $\perp$ | perpendicular / orthogonal | $u \perp v$: the vectors meet at $90^\circ$ |
| $\cong$ | is isomorphic to | Same structure, different costume |

Two conventions save confusion:

- A **subscript** picks an entry: $a_{23}$ is the entry of $A$ in row 2, column 3. Counting starts at 1, never at 0, in this chapter.
- A **superscript** on a matrix is an operation, not a power, unless it is a number: $A^\top$ is transpose, $A^{-1}$ is inverse, but $A^2 = A\cdot A$ is genuinely a product.

### 0.5 Summation notation

Linear algebra is full of sums. The sigma sign $\sum$ makes long sums short.

$$\sum_{i=1}^{n} a_i = a_1 + a_2 + \cdots + a_n.$$

Read it out loud as: "the sum, for $i$ running from 1 to $n$, of $a_i$". The letter $i$ is the **index** (also called the dummy variable). It takes each integer value from the lower limit to the upper limit in turn, and you add the results.

**Example 0.1.** Compute $\sum_{i=1}^{4} (2i+1)$.

Step by step, write one line per value of $i$:

$$\begin{aligned}
i=1:&\quad 2(1)+1 = 3\\
i=2:&\quad 2(2)+1 = 5\\
i=3:&\quad 2(3)+1 = 7\\
i=4:&\quad 2(4)+1 = 9
\end{aligned}$$

Total: $3+5+7+9 = 24$. $\;\blacksquare$

**Four rules** let you compute sums without listing every term.

1. **Constant factor:** $\sum_{i=1}^{n} c\,a_i = c \sum_{i=1}^{n} a_i$. You may pull a constant outside.
2. **Sum of sums:** $\sum (a_i + b_i) = \sum a_i + \sum b_i$. Split a sum into parts.
3. **Sum of a constant:** $\sum_{i=1}^{n} c = nc$, because you add $c$ exactly $n$ times.
4. **Useful closed forms:**
$$\sum_{i=1}^{n} i = \frac{n(n+1)}{2}, \qquad \sum_{i=1}^{n} i^2 = \frac{n(n+1)(2n+1)}{6}.$$

**Why the first closed form is true.** Write the sum forwards and backwards:

$$\begin{aligned}
S &= 1 + 2 + 3 + \cdots + n\\
S &= n + (n-1) + (n-2) + \cdots + 1
\end{aligned}$$

Add the two lines column by column. Each column adds to $n+1$, and there are $n$ columns. So $2S = n(n+1)$, hence $S = n(n+1)/2$. This trick (pairing the smallest with the largest) is worth remembering; it is the same trick that proves many formulas.

**Double sums.** $\sum_{i=1}^{m}\sum_{j=1}^{n} a_{ij}$ adds over a grid: for each $i$, add across all $j$, then add those row totals. In matrix language this is "sum of all entries". If the expression separates as $a_{ij}=b_i c_j$, then the double sum factors:

$$\sum_{i=1}^{m}\sum_{j=1}^{n} b_i c_j = \left(\sum_{i=1}^{m} b_i\right)\left(\sum_{j=1}^{n} c_j\right).$$

This factoring is exactly why the dot product and matrix multiplication have the forms they do.

**The Kronecker delta.** A tiny but very useful symbol:

$$\delta_{ij} = \begin{cases}1 & \text{if } i=j\\ 0 & \text{if } i \neq j\end{cases}$$

It means "1 when the two indices match, 0 otherwise". The identity matrix (Part 3) is exactly the array $\delta_{ij}$.

### 0.6 Algebra you must be fluent in

Linear algebra constantly reuses five school skills. If any of these feel shaky, practise them now — every later difficulty in this chapter traces back to one of them.

**(a) Expanding brackets.** $a(b+c) = ab+ac$, and $(a+b)(c+d)=ac+ad+bc+bd$. In particular $(a+b)^2 = a^2+2ab+b^2$. Matrix algebra looks the same but *order matters*, and Part 3 shows why.

**(b) Solving a linear equation in one unknown.** $3x+7=22 \Rightarrow 3x = 15 \Rightarrow x=5$. The rule: do the same operation to both sides.

**(c) Solving two equations in two unknowns by substitution.** Solve $2x+y=5$ and $x+3y=10$.

From the second, $x = 10-3y$. Substitute into the first:

$$2(10-3y)+y = 5 \;\Rightarrow\; 20-6y+y=5 \;\Rightarrow\; -5y=-15 \;\Rightarrow\; y=3.$$

Then $x = 10-3(3) = 1$. Check in equation 1: $2(1)+3 = 5$. Correct.

**(d) Factoring a quadratic.** To factor $x^2-5x+6$, look for two numbers that multiply to $+6$ and add to $-5$: they are $-2$ and $-3$, so $x^2-5x+6=(x-2)(x-3)$. The roots are $x=2$ and $x=3$.

**(e) The quadratic formula.** For $ax^2+bx+c=0$ with $a\neq 0$:

$$x = \frac{-b \pm \sqrt{b^2-4ac}}{2a}.$$

You will use this in Part 8 to find eigenvalues of $2\times 2$ matrices. The part under the square root, $b^2-4ac$, is called the **discriminant**. If it is negative, the roots are complex numbers; that is allowed for eigenvalues.

### 0.7 Sets, logic, and the word "if and only if"

A **set** is a collection of distinct objects, written in braces. $\{1,2,3\}$ has three elements. The order of writing does not matter, and repeats do not count: $\{1,1,2\}=\{1,2\}$.

Important sets in this chapter:

- $\mathbb{R}$: all real numbers.
- $\mathbb{R}^2$: all pairs $(x,y)$. This is the plane.
- $\mathbb{R}^n$: all lists of $n$ real numbers.
- $\mathbb{R}^{m\times n}$: all $m\times n$ real matrices.
- $\mathbb{P}_2$: all polynomials of degree at most 2, such as $3x^2-x+7$. (Enrichment: you will see this used as an example of a vector space.)

**A statement with "if and only if"** claims two directions at once. "A matrix is invertible if and only if $\det(A)\neq 0$" means: invertible implies non-zero determinant, *and* non-zero determinant implies invertible. GATE questions often test only one direction, so make sure you know both.

**"For all" versus "there exists".** Read $\forall$ as "for every case, no exception" and $\exists$ as "at least one case exists". The order changes the meaning. "For every student there exists a book they like" is believable. "There exists a book that every student likes" is a much stronger claim.

### 0.8 The map of this chapter

```mermaid
flowchart TD
    A["Numbers, vectors, coordinates<br/>Part 0-1"] --> B["Vector spaces<br/>Part 2"]
    B --> C["Matrices and operations<br/>Part 3"]
    C --> D["Special matrices<br/>Part 4"]
    C --> E["Determinants<br/>Part 5"]
    E --> F["Linear systems<br/>Part 6"]
    F --> G["Rank and nullity<br/>Part 7"]
    G --> H["Eigenvalues and eigenvectors<br/>Part 8"]
    H --> I["Quadratic forms<br/>Part 9"]
    H --> J["Decompositions: LU, SVD<br/>Part 10"]
    I --> K["Projections and least squares<br/>Part 11"]
    J --> K
```

Read the arrows as "you need this before that". The diagram also shows why the order of the chapter is not arbitrary: rank comes from elimination, eigenvalues come from determinants, and decompositions reuse everything.

### 0.9 Practice: foundations (Q1–Q5)

**Q1.** Evaluate $\displaystyle\sum_{i=1}^{4}(3i-1)$.

**Q2.** Evaluate $\displaystyle\sum_{i=1}^{3}\sum_{j=1}^{2}(2i-j)$.

**Q3.** Make $y$ the subject of $2x+3y=6$.

**Q4.** Expand $(a+b)^2$ and $(a-b)(a+b)$.

**Q5.** Find the distance between the points $(1,2)$ and $(4,6)$.

*Solutions for Q1–Q5 are in Part 15.*

---

## Part 1 — Vectors: Lists of Numbers That Have Direction

### 1.1 What a vector is, and what you can do with it

**A.** Think of a vector as a way to record several numbers that belong together. Your position on a football field is two numbers: distance along the touchline, distance across it. A player's speed and direction of movement is another vector. A shopper's basket of 3 apples, 2 loaves and 1 milk carton is a vector $(3,2,1)$ in a "goods" space.

**B. Prerequisites.** Coordinates from Section 0.3, Pythagoras' theorem, and square roots.

**C. Intuition.** Two operations feel natural for arrows, and they are the *only* two operations linear algebra allows.

*Add two displacements.* Walk 3 km east, then 2 km north. The net result is the same as one walk to the point 3 east and 2 north. In symbols, $(3,0)+(0,2)=(3,2)$. In a picture, place the tail of the second arrow at the head of the first, then draw the arrow from the start to the end.

```
            (3,2)
              *
             /|
            / | 2 up
           /  |
  (0,0)---+---+ (3,0)
     3 right
```

*Multiply by a scalar.* Walking the same route twice doubles the displacement: $2\cdot(3,2)=(6,4)$. Multiplying by $-1$ reverses the direction. Multiplying by $0.5$ halves the length.

**D. Formal definition.** A vector in $\mathbb{R}^n$ is an ordered list of $n$ real numbers,

$$v = (v_1, v_2, \ldots, v_n), \quad v_i \in \mathbb{R}.$$

The number $v_i$ is the $i$-th **component**. Two vectors are equal when they have the same length and equal components in the same positions.

Addition and scalar multiplication act **component by component**:

$$u+v = (u_1+v_1,\; u_2+v_2,\;\ldots,\; u_n+v_n), \qquad c\,u = (c\,u_1,\; c\,u_2,\;\ldots,\; c\,u_n).$$

There is no operation that multiplies two vectors "component by component" in the main theory. The two products that matter are the **dot product** (which gives a number) and, later, the action of a matrix.

**E. Formulas of vector geometry.**

*Length (norm).* By Pythagoras in two dimensions, the length of $(x,y)$ is $\sqrt{x^2+y^2}$. In $n$ dimensions the same reasoning applies, one coordinate at a time:

$$\|v\| = \sqrt{v_1^2+v_2^2+\cdots+v_n^2} = \sqrt{\sum_{i=1}^{n}v_i^{2}}.$$

The norm is never negative, and $\|v\|=0$ only for $v=0$.

*A unit vector* is a vector of length 1. To get the unit vector in the direction of $v$, divide by its length: $\hat{v} = v/\|v\|$. This is called **normalising**.

*Distance between two vectors.* $d(u,v) = \|u-v\|$. Subtract first (the displacement from $u$ to $v$), then measure its length.

*Dot product (inner product).*

$$u\cdot v = \sum_{i=1}^{n} u_i v_i = u_1v_1+u_2v_2+\cdots+u_nv_n.$$

The dot product eats two vectors and returns a single number. That is unusual, and it is the reason it is so useful: it compresses a comparison into one number.

*Angle between two vectors.* The dot product satisfies

$$u \cdot v = \|u\|\,\|v\|\cos\theta,$$

so

$$\cos\theta = \frac{u\cdot v}{\|u\|\,\|v\|}.$$

*Why this is true, in two dimensions.* Place $u$ and $v$ with their tails at the origin. The third side of the triangle is $u-v$, of length $\|u-v\|$. The **law of cosines** says

$$\|u-v\|^2 = \|u\|^2+\|v\|^2 - 2\|u\|\|v\|\cos\theta.$$

Expand the left side with the definition of norm:

$$\|u-v\|^2 = \sum_i (u_i-v_i)^2 = \sum_i u_i^2 - 2\sum_i u_i v_i + \sum_i v_i^2 = \|u\|^2+\|v\|^2 - 2(u\cdot v).$$

Comparing the two expressions: $-2(u\cdot v) = -2\|u\|\|v\|\cos\theta$, so $u\cdot v = \|u\|\|v\|\cos\theta$. The dot product formula is therefore not arbitrary; it encodes the cosine rule.

*Orthogonality.* Two vectors are **orthogonal** (perpendicular) exactly when $u\cdot v = 0$ (assuming neither is the zero vector). Reason: $\cos 90^\circ = 0$.

*Properties of the dot product.* For all $u,v,w$ and scalars $c$:

| Property | Statement | Why it holds |
|---|---|---|
| Symmetry | $u\cdot v = v\cdot u$ | Multiplication of numbers commutes |
| Linearity | $u\cdot(v+w) = u\cdot v+u\cdot w$ | Expand and regroup terms |
| Homogeneity | $(cu)\cdot v = c(u\cdot v)$ | Factor the constant out of the sum |
| Positive definiteness | $u\cdot u = \|u\|^2 \ge 0$, zero only if $u=0$ | A sum of squares is never negative |

**F. Worked examples.**

**Example 1.1 (basic).** Let $u=(1,2)$, $v=(3,-1)$. Find $u+v$, $3u$, $u\cdot v$, $\|u\|$, and the angle between them.

$$u+v = (1+3,\;2-1) = (4,1), \qquad 3u = (3,6).$$
$$u\cdot v = (1)(3)+(2)(-1) = 3-2 = 1.$$
$$\|u\| = \sqrt{1+4} = \sqrt{5} \approx 2.236, \qquad \|v\|=\sqrt{9+1}=\sqrt{10}\approx 3.162.$$
$$\cos\theta = \frac{1}{\sqrt{5}\sqrt{10}} = \frac{1}{\sqrt{50}} = \frac{1}{7.071} \approx 0.1414 \;\Rightarrow\; \theta \approx 81.87^\circ.$$

The positive dot product tells you the angle is acute (less than $90^\circ$), which matches the calculation. $\;\blacksquare$

**Example 1.2 (intermediate).** Find all $c$ such that $(1,c,2)$ is orthogonal to $(2,-1,3)$.

Orthogonality means dot product zero:

$$1\cdot 2 + c\cdot(-1) + 2\cdot 3 = 0 \;\Rightarrow\; 2 - c + 6 = 0 \;\Rightarrow\; c = 8. \;\blacksquare$$

**Example 1.3 (GATE-style).** Let $u=(1,1,1)$ and $v=(1,-1,2)$.

(a) $u\cdot v = 1-1+2 = 2$.
(b) $\|u\|=\sqrt{3}$, $\|v\|=\sqrt{1+1+4}=\sqrt{6}$.
(c) $\cos\theta = 2/\sqrt{18} = 2/(3\sqrt{2}) \approx 0.4714$, so $\theta \approx 61.87^\circ$.

Because $\cos\theta > 0$ and is well below 1, the vectors point in roughly similar, but not identical, directions. $\;\blacksquare$

**Example 1.4 (tricky, conceptual).** Show that $\|u+v\|^2+\|u-v\|^2 = 2\|u\|^2+2\|v\|^2$ (the **parallelogram law**).

$$\|u+v\|^2 = (u+v)\cdot(u+v) = u\cdot u + 2u\cdot v + v\cdot v.$$
$$\|u-v\|^2 = (u-v)\cdot(u-v) = u\cdot u - 2u\cdot v + v\cdot v.$$

Adding the two lines, the $2u\cdot v$ terms cancel:

$$\|u+v\|^2+\|u-v\|^2 = 2(u\cdot u)+2(v\cdot v) = 2\|u\|^2+2\|v\|^2.$$

Geometrically: in a parallelogram, the sum of the squares of the diagonals equals the sum of the squares of the four sides. Notice how the whole proof is just "expand and cancel" — the workhorse technique for every identity in this chapter. $\;\blacksquare$

**G. Common mistakes.**

1. **Forgetting that the dot product gives a number.** Writing "$u\cdot v = (1,1)$" is wrong. It is a single scalar.
2. **Misreading $\|v\|$ as "absolute value of each entry".** The norm is one number for the whole vector.
3. **Assuming orthogonality means "shares no coordinates".** $(1,1)$ and $(1,-1)$ share no non-zero coordinates *and* are orthogonal, but $(1,0)$ and $(1,1)$ share a coordinate and are not orthogonal. Always compute the dot product.
4. **Saying "perpendicular" for vectors without noticing one is the zero vector.** The zero vector gives dot product 0 with everything; it is orthogonal to all vectors, and it has no direction.
5. **Sign slips.** Write the products in a column and add them; do not do it in your head.

### 1.8 Practice: vectors and dot products (Q6–Q11)

**Q6.** For $u=(2,-1,2)$ and $v=(1,4,-1)$, compute $u+v$, $3u-2v$, $\|u\|$, and $u\cdot v$.

**Q7.** Find the unit vector in the direction of $v=(3,-4,0)$.

**Q8.** Find the angle $\theta$ between $u=(1,1,0)$ and $v=(0,1,1)$.

**Q9.** For which value of $k$ are $u=(2,k,-1)$ and $v=(3,1,4)$ orthogonal?

**Q10.** Using the Cauchy–Schwarz inequality $|u\cdot v| \le \|u\|\,\|v\|$, find the maximum possible value of $2x+3y+6z$ given that $x^2+y^2+z^2=4$. **[GATE-style]**

**Q11.** Verify the triangle inequality $\|u+v\|\le\|u\|+\|v\|$ for $u=(3,0)$ and $v=(0,4)$, and state when equality holds in general.

*Solutions for Q6–Q11 are in Part 15.*

---

## Part 2 — Vector Spaces: The Rules Behind All of Linear Algebra

### 2.1 Why we need the idea

You have just seen that arrows in the plane can be added and scaled. Now notice something strange: *so can other things*. You can add two polynomials, and you can multiply a polynomial by a number. You can add two $2\times2$ matrices. You can scale a function.

Mathematicians noticed that the *same theorems* hold in all these settings: the same arguments about spanning, independence, basis and dimension work for arrows, polynomials, matrices and functions. So they wrote down the short list of rules that all these systems share, and proved every theorem once, from the rules alone.

That list of rules is the definition of a **vector space**. This is the single most important idea in the chapter, because it lets one proof cover a hundred applications.

**Why GATE cares.** Questions on "is this set a subspace?" and "what is the dimension of this space of matrices?" appear because they test whether you understand the *rules* rather than one particular picture. You cannot answer them by drawing arrows.

### 2.2 The formal definition

Let $V$ be a set of objects, called **vectors**, and let $\mathbb{R}$ supply the **scalars**. We need two operations:

- **Vector addition:** takes two vectors $u,v \in V$ and produces $u+v \in V$.
- **Scalar multiplication:** takes a scalar $c\in\mathbb{R}$ and a vector $v\in V$ and produces $cv \in V$.

$V$ is a **vector space over $\mathbb{R}$** if the following ten rules (the **axioms**) hold for all $u,v,w \in V$ and all $c,d\in\mathbb{R}$.

| # | Axiom | Statement | What it means in plain words |
|---|---|---|---|
| 1 | Closure under addition | $u+v \in V$ | Adding two vectors never leaves the set |
| 2 | Commutativity | $u+v = v+u$ | Order of addition does not matter |
| 3 | Associativity | $(u+v)+w = u+(v+w)$ | Grouping does not matter |
| 4 | Zero vector | $\exists\,0 \in V$ with $v+0=v$ | There is a "do nothing" vector |
| 5 | Additive inverse | $\exists\,(-v)$ with $v+(-v)=0$ | Every vector can be cancelled |
| 6 | Closure under scaling | $cv \in V$ | Scaling never leaves the set |
| 7 | Distributivity over vector sum | $c(u+v) = cu+cv$ | Scaling distributes over addition |
| 8 | Distributivity over scalar sum | $(c+d)v = cv+dv$ | Adding scalars first is fine |
| 9 | Compatibility | $c(dv) = (cd)v$ | Two scalings combine by multiplying |
| 10 | Unit scalar | $1v = v$ | Scaling by 1 changes nothing |

**Reading the axioms.** You do not need to memorise all ten for the exam. You need to know that axioms 1 and 6 (closure) are the ones almost always violated by a "fake" vector space, and that axioms 4 and 5 force the set to contain the zero vector and to be symmetric about it. The other six are inherited automatically in every example you will meet.

**An important consequence.** Take axiom 8 with $c=1$, $d=-1$: $(1-1)v = 1v + (-1)v$, so $0\cdot v = v + (-1)v = 0$. In every vector space, **scalar zero times any vector is the zero vector**. You will use this to show that a set without the zero vector cannot be a vector space.

### 2.3 Examples of vector spaces

**Example 2.1. $\mathbb{R}^n$.** All $n$-tuples with componentwise operations. This is the model example. $n=1$ is the number line, $n=2$ the plane, $n=3$ space.

**Example 2.2. Matrices $\mathbb{R}^{m\times n}$.** Add entry by entry and scale entry by entry. The zero matrix plays the role of $0$. Dimension count: there are $mn$ independent entries.

**Example 2.3. Polynomials of degree at most 2.** Write $\mathbb{P}_2$ for all expressions $a+bx+cx^2$ with real $a,b,c$. Add by adding coefficients; scale by scaling them. The zero polynomial is $0+0x+0x^2$. This is a vector space of dimension 3 — and note that a "vector" here is a *function*, not an arrow. Theorem: "degree at most 2" is essential. The set of polynomials of degree **exactly** 2 is not a vector space, because $x^2 + (-x^2) = 0$, whose degree is not 2, so the set is not closed under addition.

**Example 2.4. Functions.** All real-valued functions on $[0,1]$, with $(f+g)(x)=f(x)+g(x)$ and $(cf)(x)=cf(x)$, form a vector space. It is infinite-dimensional.

**Example 2.5. Not a vector space.** The set $\{(x,y): x\ge 0\}$ (the right half-plane). Scaling $(1,0)$ by $-1$ gives $(-1,0)$, which is outside. Closure fails.

**Why so many examples?** Because the theorems are proved from the axioms, they hold in all of them at once. When you prove "every spanning set contains a basis" for arrows, you have proved it for polynomials and matrices for free.

### 2.4 Linear combinations

**D. Definition.** A **linear combination** of vectors $v_1,\ldots,v_k$ is any expression

$$c_1v_1 + c_2v_2 + \cdots + c_kv_k,$$

where the $c_i$ are scalars, called **coefficients**.

Plain English: pick a vector, stretch or shrink it, then do the same for the others and add the results. A linear combination is a recipe with amounts.

**Example 2.6.** Is $(5,7)$ a linear combination of $(1,1)$ and $(1,2)$? We need $a,b$ with

$$a(1,1)+b(1,2) = (5,7).$$

This gives two equations, one per coordinate:

$$a+b = 5, \qquad a+2b = 7.$$

Subtract the first from the second: $b=2$. Then $a = 5-2 = 3$. Check: $3(1,1)+2(1,2) = (3,3)+(2,4) = (5,7)$. Yes.

**Why "one equation per coordinate"?** Because vector equality is componentwise equality. This reduction is the single most used move in the whole subject: *a vector equation becomes a system of scalar equations.*

### 2.5 Span

**Definition.** The **span** of a set of vectors $\{v_1,\ldots,v_k\}$ is the set of *all* their linear combinations:

$$\operatorname{span}(v_1,\ldots,v_k) = \left\{\sum_{i=1}^{k} c_iv_i \;:\; c_i \in \mathbb{R}\right\}.$$

**Geometric meaning.**

```
span of one nonzero vector   ->  a line through the origin
span of two non-parallel     ->  a plane through the origin
span of three "independent"  ->  all of 3-D space
```

The words "through the origin" are not decoration. Every span contains $c_1=\cdots=c_k=0$, which gives the zero vector. So a span is always a set of displacements from the origin, never a line that misses the origin.

**Example 2.7.** $\operatorname{span}\{(1,0),(0,1)\} = \mathbb{R}^2$, because any $(x,y) = x(1,0)+y(0,1)$.

**Example 2.8.** $\operatorname{span}\{(1,2),(2,4)\}$ is only a line, because $(2,4)=2(1,2)$: the second vector adds nothing new. Every combination has the form $(c_1+2c_2)(1,2)$, which is a multiple of $(1,2)$.

**Example 2.9.** Describe $\operatorname{span}\{(1,0,0),(0,1,0)\}$ in $\mathbb{R}^3$. Every combination is $(c_1,c_2,0)$: the $xy$-plane. It is a 2-dimensional flat surface inside a 3-dimensional space. That is the picture to hold for a subspace.

### 2.6 Linear dependence and independence

**Why the idea exists.** If one vector in your set is a combination of the others, it is redundant: it adds no new direction. We want a precise way to say "no redundancy", because a non-redundant generating set is a *basis*, and basis is the concept that gives us dimension and coordinates.

**Definition (the one to use in exams).** The vectors $v_1,\ldots,v_k$ are **linearly independent** if the only solution of

$$c_1v_1+c_2v_2+\cdots+c_kv_k = 0$$

is $c_1=c_2=\cdots=c_k=0$. If some *other* choice of coefficients also gives zero, they are **linearly dependent**.

The bookkeeping version: independence is "the zero vector has only the trivial recipe", dependence is "the zero vector has a non-trivial recipe".

**Reading it geometrically.**

- Two vectors are dependent exactly when they lie on the same line through the origin (one is a multiple of the other).
- Three vectors in $\mathbb{R}^3$ are dependent exactly when they lie in a common plane through the origin.
- Any set containing the zero vector is dependent, because $1\cdot 0 = 0$ with coefficient 1.

**The test that always works.** Put the vectors as the *columns* of a matrix $A$ and solve $Ac=0$. Independence means the only solution is $c=0$; dependence means there are free variables. Equivalent: the number of **pivots** (non-zero rows in row echelon form) equals the number of vectors. For $n$ vectors in $\mathbb{R}^n$, an even quicker test is $\det(A)\neq 0$, but that only applies to square matrices of the same size.

**Example 2.10.** Are $(1,2,3)$ and $(2,4,6)$ independent? No: $(2,4,6) = 2(1,2,3)$, so $2(1,2,3) - 1(2,4,6) = 0$ with non-zero coefficients. Dependent. $\;\blacksquare$

**Example 2.11.** Are $(1,0,0)$, $(0,1,0)$, $(1,1,0)$ independent? Solve

$$c_1(1,0,0)+c_2(0,1,0)+c_3(1,1,0) = (0,0,0).$$

Coordinates give $c_1+c_3=0$, $c_2+c_3=0$, and $0=0$. Choose $c_3=1$: then $c_1=c_2=-1$ and the combination gives $-(1,0,0)-(0,1,0)+(1,1,0)=(0,0,0)$. So they are dependent. The intuition matches: all three live in the $xy$-plane, so one is redundant. $\;\blacksquare$

**Example 2.12 (the determinant shortcut).** For $(1,1,1)$, $(1,2,3)$, $(2,3,k)$, form the matrix with these as **rows**, and ask when the determinant vanishes.

$$\det\begin{bmatrix}1&1&1\\1&2&3\\2&3&k\end{bmatrix} = 1(2k-9) - 1(k-6) + 1(3-4) = 2k-9-k+6-1 = k-4.$$

So the vectors are dependent exactly when $k-4=0$, that is $k=4$. Check: at $k=4$, $(2,3,4) = 1\cdot(1,1,1)+1\cdot(1,2,3)$, so the third is a combination of the first two. $\;\blacksquare$

### 2.7 Basis and dimension

**Definition.** A **basis** of a vector space $V$ is a set of vectors that (i) spans $V$ and (ii) is linearly independent.

Unpacking: "spans" means every vector in $V$ can be built; "independent" means no vector is wasted. A basis is a *minimal complete kit*.

**Theorem (the key fact).** Any two bases of the same vector space have the same number of vectors. That common number is the **dimension** of $V$, written $\dim V$.

**Why this is surprising and useful.** It says "dimension" is a property of the space, not of the basis you happened to pick. You may compute dimension with whichever basis is convenient.

**Standard bases.**

| Space | Standard basis | Dimension |
|---|---|---|
| $\mathbb{R}^2$ | $(1,0),(0,1)$ | 2 |
| $\mathbb{R}^n$ | $e_1,\ldots,e_n$ | $n$ |
| $\mathbb{R}^{m\times n}$ | matrices with a single 1 | $mn$ |
| Symmetric $2\times2$ matrices | $\begin{bmatrix}1&0\\0&0\end{bmatrix},\begin{bmatrix}0&1\\1&0\end{bmatrix},\begin{bmatrix}0&0\\0&1\end{bmatrix}$ | 3 |
| Skew-symmetric $2\times2$ | $\begin{bmatrix}0&1\\-1&0\end{bmatrix}$ | 1 |
| $\mathbb{P}_2$ | $1, x, x^2$ | 3 |

The notation $e_i$ means the vector with a 1 in position $i$ and 0 elsewhere; these are called **standard basis vectors**.

**How to read the symmetric count.** A $2\times2$ symmetric matrix has the form $\begin{bmatrix}a&b\\b&c\end{bmatrix}$: three free numbers $a,b,c$. Dimension 3. A skew-symmetric one has the form $\begin{bmatrix}0&b\\-b&0\end{bmatrix}$: one free number. Dimension 1.

**Coordinate systems relative to a basis.** If $B=\{v_1,\ldots,v_n\}$ is a basis, every vector $x$ has a *unique* representation

$$x = c_1v_1+\cdots+c_nv_n.$$

The numbers $(c_1,\ldots,c_n)$ are the **coordinates of $x$ in the basis $B$**. Uniqueness is the payoff of independence: with redundancy there would be several recipes, and coordinates would be ambiguous.

**Example 2.13.** In $\mathbb{R}^2$ with basis $B=\{(1,1),(1,2)\}$, find the coordinates of $(5,7)$.

We solved this in Example 2.6: $(5,7)=3(1,1)+2(1,2)$, so the coordinate vector is $(3,2)_B$. Note that the coordinates are *not* the usual ones. Changing basis is changing the description, not the object. $\;\blacksquare$

### 2.8 Subspaces

**Why the idea exists.** In $\mathbb{R}^3$ we care about special flat pieces: lines through the origin, planes through the origin, and the whole space. Each is a vector space inside a bigger one. A **subspace** is exactly that: a subset that is itself a vector space, using the same operations.

**Definition.** A subset $W \subseteq V$ is a **subspace** of $V$ if $W$ is a vector space under the operations inherited from $V$.

**The subspace test (use this, not the ten axioms).** $W$ is a subspace of $V$ if and only if:

1. **Non-empty:** $W$ contains the zero vector. (Equivalently, $W\neq\emptyset$.)
2. **Closed under addition:** if $u,w\in W$ then $u+w\in W$.
3. **Closed under scalar multiplication:** if $w\in W$ and $c\in\mathbb{R}$ then $cw\in W$.

The other eight axioms are inherited free of charge, because they hold in the bigger space.

**A fast check.** If $W$ is given by linear equations, test the equations directly. For "all $(x,y,z)$ with $x+2y-z=0$", take two solutions $u,w$ and check the sum satisfies the equation, and a multiple does too:

$$(u_1+2u_2-u_3) + (w_1+2w_2-w_3) = 0+0 = 0, \qquad c(u_1+2u_2-u_3) = c\cdot 0 = 0.$$

So it is a subspace. The equation is **homogeneous** (right side zero), and that is what makes it work.

**The geometric rule that answers most exam questions.**

```
Lines/planes THROUGH the origin   ->  subspaces
Lines/planes NOT through origin   ->  NOT subspaces
Any set defined by "= 1" or "= 5" ->  NOT subspaces (zero vector fails)
Any set defined by "= 0"         ->  usually a subspace (check linearity)
```

**Example 2.14.** Which of these are subspaces of $\mathbb{R}^2$?

(a) $W_1 = \{(x,y): x+y=1\}$. Test zero: $0+0=0\neq 1$. Not a subspace. Geometrically: a line that misses the origin.

(b) $W_2 = \{(x,y): x = 2y\}$. Zero works ($0=0$). If $x_1=2y_1$ and $x_2=2y_2$, then $x_1+x_2 = 2(y_1+y_2)$ ✓. Scaling: $cx_1 = 2(cy_1)$ ✓. Subspace (a line through the origin).

(c) $W_3 = \{(x,y): x^2+y^2=1\}$. Zero fails. Also not closed: $(1,0)$ and $(-1,0)$ are in it, their sum $(0,0)$ is not. Not a subspace.

(d) $W_4 = \{(x,y): xy=0\}$. Contains zero ✓. But $(1,0)\in W_4$ and $(0,1)\in W_4$, while $(1,0)+(0,1)=(1,1)$ has $xy=1\neq0$. Not closed under addition, so not a subspace. It is the union of the two axes — a cross, not a flat piece. $\;\blacksquare$

**Example 2.15 (GATE-style).** Show that the set of all $2\times2$ matrices with trace zero is a subspace of $\mathbb{R}^{2\times2}$, and find its dimension.

Recall $\operatorname{tr}\begin{bmatrix}a&b\\c&d\end{bmatrix} = a+d$. The set is $W=\{A: \operatorname{tr}(A)=0\}$. The zero matrix has trace 0. Trace is *linear*: $\operatorname{tr}(A+B)=\operatorname{tr}(A)+\operatorname{tr}(B)$ and $\operatorname{tr}(cA)=c\,\operatorname{tr}(A)$. Hence sums and multiples of trace-zero matrices have trace zero. Subspace.

Dimension: the general element is $\begin{bmatrix}a&b\\c&-a\end{bmatrix} = a\begin{bmatrix}1&0\\0&-1\end{bmatrix}+b\begin{bmatrix}0&1\\0&0\end{bmatrix}+c\begin{bmatrix}0&0\\1&0\end{bmatrix}$.

Three free parameters, three basis matrices, so $\dim W = 3$. (In general, for $n\times n$ matrices, trace-zero has dimension $n^2-1$.) $\;\blacksquare$

**Important: span equals column space equals subspace.** If you start with vectors and take their span, you get a subspace. Every subspace arises this way. So "is $W$ a subspace?" and "is $W$ a span?" ask the same kind of question.

### 2.9 Summary of Part 2, and how the words connect

```
vectors  --(all combinations)-->  span  -->  a subspace
                          |
                    linearly independent?
                          |
          unexpected dependence -> redundancy -> remove it
                          |
                  independent + spanning = BASIS
                          |
                   number of basis vectors = DIMENSION
```

Every later part uses this chain. The rank of a matrix (Part 7) is the dimension of its column span. The nullity is the dimension of a solution space. Eigenvalues (Part 8) exist only where a matrix has an eigen-direction. Keep the chain in mind and the vocabulary stops feeling arbitrary.

**G. Common mistakes in Part 2.**

1. **Checking only closure.** A set must contain the zero vector; a line $x+y=1$ is the classic trap.
2. **Confusing "independent" with "different".** $(1,2)$ and $(2,4)$ are different vectors but dependent.
3. **Thinking a subspace must be all of $\mathbb{R}^n$.** A plane inside $\mathbb{R}^3$ is a perfectly good subspace.
4. **Counting equations instead of free parameters.** Dimension is the number of *free* parameters, not the number of constraints. In $\mathbb{R}^3$, one independent equation $x+y+z=0$ leaves $3-1=2$ dimensions.
5. **Assuming a union of subspaces is a subspace.** It almost never is (Example 2.14(d)). Intersections, however, always are.

### 2.10 Practice: vector spaces (Q12–Q22)

**Q12.** Which of these are subspaces of $\mathbb{R}^2$? (a) $x+y=1$; (b) $x=2y$; (c) $x^2+y^2=1$; (d) $xy=0$.

**Q13.** Is $(3,5)$ in $\operatorname{span}\{(1,2),(2,1)\}$?

**Q14.** For which value of $k$ are $(1,1,1)$, $(1,2,3)$, $(2,3,k)$ linearly dependent?

**Q15.** Find a basis and the dimension of the solution space of $x+y+z=0$ in $\mathbb{R}^3$.

**Q16.** Are $(1,0,0)$, $(0,1,0)$, $(1,1,0)$ a basis of $\mathbb{R}^3$?

**Q17.** Find the dimension of the space of $2\times2$ symmetric matrices, and of $2\times2$ skew-symmetric matrices.

**Q18.** Does $(2,1,3)$ lie in $\operatorname{span}\{(1,0,1),(0,1,1)\}$?

**Q19.** Extend the independent set $\{(1,1,0),(0,0,1)\}$ to a basis of $\mathbb{R}^3$ by adding one vector.

**Q20.** Show that the set of $2\times2$ matrices with trace zero is a subspace, and give a basis.

**Q21.** Is the set of $2\times2$ matrices with $\det(A)=0$ a subspace? Justify.

**Q22.** Find the coordinates of $(5,7)$ in the basis $\{(1,1),(1,2)\}$ of $\mathbb{R}^2$.

*Solutions for Q12–Q22 are in Part 15.*

---

## Part 3 — Matrices: Arrays That Move Space

### 3.1 What a matrix is, and the one question that makes it easy

**A. Introduction.** A **matrix** is a rectangular array of numbers. That is the whole definition. The interesting part is what it *does*.

The best way to understand a matrix is to ask: **what does it do to a vector?** Take the matrix

$$A = \begin{bmatrix} 2 & 1 \\ 1 & 3 \end{bmatrix} \qquad\text{and}\qquad x = \begin{bmatrix} 1 \\ 2 \end{bmatrix}.$$

Define $Ax$ by multiplying rows of $A$ with the vector $x$:

$$Ax = \begin{bmatrix} 2(1)+1(2) \\ 1(1)+3(2)\end{bmatrix} = \begin{bmatrix}4\\7\end{bmatrix}.$$

So $A$ took the arrow pointing to $(1,2)$ and moved it to the arrow pointing to $(4,7)$. A matrix is a **rule that transforms vectors**. This viewpoint — matrix as function — organises everything that follows.

**Where it is used.** Every layer of a neural network is a matrix multiplication. Every linear regression prediction is $\hat{y} = Xw$. Every rotation of an image, every change of basis, every projection in least squares is a matrix acting on a vector.

### 3.2 Notation and dimensions

**Dimensions.** A matrix with $m$ rows and $n$ columns is an $m\times n$ matrix. Rows are counted from top to bottom, columns from left to right.

$$A = \begin{bmatrix}
a_{11} & a_{12} & \cdots & a_{1n}\\
a_{21} & a_{22} & \cdots & a_{2n}\\
\vdots & \vdots & \ddots & \vdots\\
a_{m1} & a_{m2} & \cdots & a_{mn}
\end{bmatrix}$$

The entry $a_{ij}$ sits in **row $i$, column $j$**. Always row first, then column. A useful memory aid: **R**oman-**C**olumn, alphabetical, and $a_{ij}$ follows the same order as $xy$ coordinates.

**A matrix is a stack of vectors, two ways.** The **rows** of $A$ are $m$ vectors in $\mathbb{R}^n$. The **columns** of $A$ are $n$ vectors in $\mathbb{R}^m$. This double reading is the source of two of the most important facts in the chapter:

> **Fact 1 (row picture).** $Ax$ computes one dot product per row: the $i$-th entry of $Ax$ is (row $i$ of $A$)$\cdot x$.
>
> **Fact 2 (column picture).** $Ax$ is a linear combination of the **columns** of $A$, with the entries of $x$ as coefficients.

Both are true, and each is useful in a different situation. Fact 1 is how you compute. Fact 2 is how you understand: **the output of $A$ can only ever be a combination of its columns**, which is why the column space (Part 7) matters.

**Example 3.1.** For $A=\begin{bmatrix}1&2&3\\4&5&6\end{bmatrix}$ (a $2\times3$ matrix) and $x=(1,0,2)$:

*Row picture:* entry 1 is $1(1)+2(0)+3(2)=7$; entry 2 is $4(1)+5(0)+6(2)=16$. So $Ax=(7,16)$.

*Column picture:* $1\cdot\begin{bmatrix}1\\4\end{bmatrix}+0\cdot\begin{bmatrix}2\\5\end{bmatrix}+2\cdot\begin{bmatrix}3\\6\end{bmatrix} = \begin{bmatrix}1\\4\end{bmatrix}+\begin{bmatrix}6\\12\end{bmatrix}=\begin{bmatrix}7\\16\end{bmatrix}$. Same answer, as it must be. $\;\blacksquare$

### 3.3 Types of matrices (first pass)

| Name | Shape or pattern | Example |
|---|---|---|
| Row vector | $1\times n$ | $[1,2,3]$ |
| Column vector | $m\times1$ | $\begin{bmatrix}1\\2\\3\end{bmatrix}$ |
| Square | $n\times n$ | $\begin{bmatrix}1&2\\3&4\end{bmatrix}$ |
| Zero matrix $O$ | all entries 0 | $\begin{bmatrix}0&0\\0&0\end{bmatrix}$ |
| Identity $I_n$ | 1 on the diagonal, 0 elsewhere | $\begin{bmatrix}1&0\\0&1\end{bmatrix}$ |
| Diagonal | non-zero only on the diagonal | $\begin{bmatrix}2&0\\0&5\end{bmatrix}$ |
| Scalar matrix | diagonal with equal entries | $\begin{bmatrix}4&0\\0&4\end{bmatrix}=4I$ |
| Upper triangular | zeros below the diagonal | $\begin{bmatrix}1&2\\0&3\end{bmatrix}$ |
| Lower triangular | zeros above the diagonal | $\begin{bmatrix}1&0\\4&3\end{bmatrix}$ |
| Symmetric | $A^\top = A$ | $\begin{bmatrix}1&2\\2&3\end{bmatrix}$ |
| Skew-symmetric | $A^\top = -A$ | $\begin{bmatrix}0&2\\-2&0\end{bmatrix}$ |

We will use these names constantly, so make sure each pattern is familiar before moving on.

### 3.4 Addition, subtraction, scalar multiplication

**Rule.** These are **entry by entry**. The matrices must have **exactly the same shape**.

$$(A+B)_{ij} = a_{ij}+b_{ij}, \qquad (cA)_{ij} = c\,a_{ij}.$$

**Example 3.2.** With $A=\begin{bmatrix}1&2\\3&4\end{bmatrix}$, $B=\begin{bmatrix}0&5\\-1&2\end{bmatrix}$:

$$A+B = \begin{bmatrix}1&7\\2&6\end{bmatrix}, \qquad A-B = \begin{bmatrix}1&-3\\4&2\end{bmatrix}, \qquad 3A = \begin{bmatrix}3&6\\9&12\end{bmatrix}. \;\blacksquare$$

**Properties** (for conformable $A,B,C$ and scalars $c,d$):

$$A+B = B+A, \quad (A+B)+C = A+(B+C), \quad A+O = A, \quad c(A+B) = cA+cB.$$

These all hold because they hold entry by entry. Nothing new can happen at this level.

### 3.5 Matrix multiplication: the one rule to get right

**B. Prerequisite: the dot product.** Multiplication reuses the dot product from Part 1.

**Definition.** If $A$ is $m\times n$ and $B$ is $n\times p$, then $AB$ is $m\times p$ and

$$(AB)_{ij} = \sum_{k=1}^{n} a_{ik}b_{kj} = \text{(row } i \text{ of } A)\cdot(\text{column } j \text{ of } B).$$

**The shape rule.** The **inner dimensions must match**, and the result takes the **outer dimensions**:

```
      A          B         AB
   (m x n) . (n x p)  =  (m x p)
            ^^^^^
        must be equal
```

If they do not match, the product is **undefined**. This is not a technicality: it reflects the fact that the output of $B$ must be an input that $A$ can accept.

**Step-by-step method.** Write $A$ on the left and $B$ on the right. For entry $(1,1)$: cover everything except row 1 of $A$ and column 1 of $B$, multiply matching pairs, add. Move to the next column, then the next row.

```
  A:  [ a11 a12 ]      B:  [ b11 b12 ]
      [ a21 a22 ]           [ b21 b22 ]

  AB = [ a11*b11 + a12*b21   a11*b12 + a12*b22 ]
       [ a21*b11 + a22*b21   a21*b12 + a22*b22 ]
        \_____ row 1 _____/  \_____ row 1 _____/
```

**Example 3.3 (basic).** $A=\begin{bmatrix}1&2\\3&4\end{bmatrix}$, $B=\begin{bmatrix}0&1\\1&0\end{bmatrix}$.

$$AB = \begin{bmatrix} 1(0)+2(1) & 1(1)+2(0)\\ 3(0)+4(1) & 3(1)+4(0)\end{bmatrix} = \begin{bmatrix}2&1\\4&3\end{bmatrix}.$$

$$BA = \begin{bmatrix} 0(1)+1(3) & 0(2)+1(4)\\ 1(1)+0(3) & 1(2)+0(4)\end{bmatrix} = \begin{bmatrix}3&4\\1&2\end{bmatrix}.$$

$AB\neq BA$. **Matrix multiplication does not commute.** This is the single most important structural difference from ordinary numbers. $B$ here is a **swap matrix**: it exchanges the two entries of a vector, and doing the swap before or after $A$ gives different results. $\;\blacksquare$

**Example 3.4 (GATE-style).** Compute $AB$ for $A=\begin{bmatrix}1&2&3\\4&5&6\end{bmatrix}$ ($2\times3$) and $B=\begin{bmatrix}1&0\\0&1\\1&1\end{bmatrix}$ ($3\times2$). Result is $2\times2$.

$$AB = \begin{bmatrix}1(1)+2(0)+3(1) & 1(0)+2(1)+3(1)\\ 4(1)+5(0)+6(1) & 4(0)+5(1)+6(1)\end{bmatrix} = \begin{bmatrix}4&5\\10&11\end{bmatrix}.$$

$BA$ would be $3\times3$: a different shape, so the two products cannot even be compared. When students ask "is $AB=BA$?", the first check is whether both products exist *and* have the same size. $\;\blacksquare$

**Why is multiplication defined this way?** Because a matrix is a function, and $AB$ must mean "do $B$, then do $A$":

$$(AB)x = A(Bx).$$

Check with numbers: $Bx$ first moves $x$, then $A$ moves the result. The entry-by-entry formula is forced by this requirement. Here is the proof sketch for the $2\times2$ case. Let $Bx = y$, so $y_j=\sum_k b_{jk}x_k$. Then

$$(A(Bx))_i = \sum_j a_{ij}y_j = \sum_j a_{ij}\sum_k b_{jk}x_k = \sum_k\left(\sum_j a_{ij}b_{jk}\right)x_k = \sum_k (AB)_{ik}x_k.$$

The inner bracket is exactly the definition of $(AB)_{ik}$. Composition of functions *is* matrix multiplication.

**Properties of multiplication.**

| Property | Statement | Holds? |
|---|---|---|
| Associativity | $(AB)C = A(BC)$ | Always, when shapes allow |
| Distributivity | $A(B+C)=AB+AC$ | Always |
| Identity | $AI = IA = A$ | Always, for square $A$ |
| Commutativity | $AB=BA$ | **Not** in general |
| Cancellation | $AB=AC \Rightarrow B=C$ | **Not** in general |
| Zero divisors | $AB=O \Rightarrow A=O$ or $B=O$ | **Not** in general |

**Example 3.5 (zero divisors).** $A=\begin{bmatrix}1&0\\0&0\end{bmatrix}$, $B=\begin{bmatrix}0&0\\1&0\end{bmatrix}$. Then $AB=\begin{bmatrix}0&0\\0&0\end{bmatrix}$ although neither factor is zero. So a product can collapse to zero. This is why you may not "divide by a matrix" casually; only invertible matrices can be cancelled. $\;\blacksquare$

### 3.6 Transpose

**Definition.** The **transpose** $A^\top$ is obtained by turning rows into columns: $(A^\top)_{ij} = a_{ji}$. If $A$ is $m\times n$, then $A^\top$ is $n\times m$.

**Example 3.6.** $A=\begin{bmatrix}1&2&3\\4&5&6\end{bmatrix} \Rightarrow A^\top = \begin{bmatrix}1&4\\2&5\\3&6\end{bmatrix}$. $\;\blacksquare$

**The rules** (all provable by writing out entries):

$$(A^\top)^\top = A, \qquad (A+B)^\top = A^\top+B^\top, \qquad (cA)^\top = cA^\top, \qquad \boxed{(AB)^\top = B^\top A^\top}.$$

**The reversal rule** is the one to memorise. Transposing a product reverses the order, exactly like putting on socks and shoes: the reverse operation is "shoes off, then socks off". A GATE-favourite: $(ABC)^\top = C^\top B^\top A^\top$.

**Why the reversal is forced.** For the product to be defined on both sides, the shapes must line up. If $A$ is $m\times n$ and $B$ is $n\times p$, then $AB$ is $m\times p$ and $(AB)^\top$ is $p\times m$. Now $B^\top$ is $p\times n$ and $A^\top$ is $n\times m$, so $B^\top A^\top$ is $p\times m$. Only the reversed order has the right shape. Shape-checking catches most transpose errors before any arithmetic.

**Symmetric and skew-symmetric matrices.**

- $A$ is **symmetric** if $A^\top=A$, i.e. $a_{ij}=a_{ji}$: the entries mirror across the main diagonal.
- $A$ is **skew-symmetric** if $A^\top=-A$, i.e. $a_{ij}=-a_{ji}$.

**A skew-symmetric matrix must have zeros on its diagonal**, because $a_{ii}=-a_{ii}$ forces $a_{ii}=0$.

**A useful fact.** Every square matrix splits into a symmetric part plus a skew-symmetric part:

$$A = \underbrace{\tfrac12(A+A^\top)}_{\text{symmetric}} + \underbrace{\tfrac12(A-A^\top)}_{\text{skew-symmetric}}.$$

**Example 3.7.** For $A=\begin{bmatrix}1&2\\3&4\end{bmatrix}$: symmetric part $=\frac12\begin{bmatrix}2&5\\5&8\end{bmatrix}=\begin{bmatrix}1&2.5\\2.5&4\end{bmatrix}$, skew part $=\frac12\begin{bmatrix}0&-1\\1&0\end{bmatrix}=\begin{bmatrix}0&-0.5\\0.5&0\end{bmatrix}$. Adding them returns $A$. $\;\blacksquare$

**Example 3.8 (for which $k$?).** With $A=\begin{bmatrix}2&k\\3&4\end{bmatrix}$, symmetry needs $a_{12}=a_{21}$, so $k=3$. $\;\blacksquare$

**Why symmetric matrices matter so much.** Covariance matrices, correlation matrices, Gram matrices $A^\top A$, Hessians of loss functions, and the matrices of quadratic forms (Part 9) are all symmetric. Symmetric matrices have real eigenvalues and orthogonal eigenvectors, which makes them the best-behaved matrices in the subject.

### 3.7 The identity and zero matrices

$I_n$ is the $n\times n$ matrix with $1$s on the diagonal and $0$s elsewhere. It is the "do nothing" matrix: $Ix=x$ and $IA=AI=A$. In the Kronecker-delta notation of Section 0.5, $(I_n)_{ij}=\delta_{ij}$.

$O$ is the matrix of all zeros: $A+O=A$, $AO=O$. Note that $O$ is not a *number* zero, and pretending otherwise causes the errors listed in Section 3.11.

**Diagonal and triangular matrices.** A **diagonal** matrix $D=\operatorname{diag}(d_1,\ldots,d_n)$ has zeros off the diagonal. It acts on a vector by *stretching each coordinate separately*:

$$Dx = (d_1x_1,\, d_2x_2,\, \ldots,\, d_nx_n).$$

An **upper triangular** matrix has zeros below the diagonal; a **lower triangular** has zeros above it. Triangular matrices are what Gaussian elimination produces (Part 6), and their determinants are trivial (Part 5).

**Example 3.9.** $\begin{bmatrix}2&0\\0&5\end{bmatrix}\begin{bmatrix}3\\4\end{bmatrix}=\begin{bmatrix}6\\20\end{bmatrix}$: the first coordinate doubled, the second multiplied by 5. $\;\blacksquare$

### 3.8 Powers, polynomials and nilpotent matrices

**Powers** are repeated multiplication: $A^2=AA$, $A^3=AAA$. Powers are only defined for square matrices, because only then do the shapes allow repetition. $A^0=I$ by convention.

**Why powers matter.** $A^2$ means "do the transformation twice". In a Markov chain, $A^k$ gives the state after $k$ steps. In a recurrence, powers are the whole story.

**Nilpotent matrices.** A matrix is **nilpotent** if some power is the zero matrix.

$$N=\begin{bmatrix}0&1\\0&0\end{bmatrix}, \qquad N^2=\begin{bmatrix}0&0\\0&0\end{bmatrix}.$$

$N$ shears the plane; doing it twice flattens everything to zero. Nilpotent matrices are never invertible: if $A^k=O$, then $(\det A)^k=\det(A^k)=0$, so $\det A=0$.

**A handy identity.** If $N^2=O$, then

$$(I+N)(I-N) = I - N + N - N^2 = I,$$

so $(I+N)^{-1}=I-N$. This is the matrix version of $\frac{1}{1+x}\approx 1-x$, and it appears in numerical methods.

### 3.9 Inverse of a matrix

**Why we want it.** In ordinary algebra, $3x=12$ is solved by dividing by 3. For matrices, $Ax=b$ would be solved by "dividing by $A$" — if such a thing existed. It does, sometimes, and it is called the inverse.

**Definition.** For a square matrix $A$, the **inverse** $A^{-1}$ is the matrix satisfying

$$A^{-1}A = AA^{-1} = I.$$

If it exists, $A$ is **invertible** (also called **non-singular**). If not, $A$ is **singular**.

**The inverse is unique.** Suppose $B$ and $C$ both invert $A$. Then $B = BI = B(AC) = (BA)C = IC = C$. So there is at most one.

**When does it exist?** Exactly when $\det(A)\neq 0$. Part 5 proves this. Equivalently: when the columns are linearly independent, when the rank is full ($n$), when $Ax=0$ has only the trivial solution, and when no eigenvalue is zero. All these conditions are the same condition wearing different clothes — a point GATE loves to test.

**Formula for $2\times2$.** For $A=\begin{bmatrix}a&b\\c&d\end{bmatrix}$ with $\Delta = ad-bc \neq 0$:

$$A^{-1} = \frac{1}{ad-bc}\begin{bmatrix}d&-b\\-c&a\end{bmatrix}.$$

Pattern: swap the diagonal entries, negate the off-diagonal ones, divide by the determinant. Verify by multiplication:

$$\begin{bmatrix}a&b\\c&d\end{bmatrix}\begin{bmatrix}d&-b\\-c&a\end{bmatrix} = \begin{bmatrix}ad-bc & -ab+ab\\ cd-dc & -bc+ad\end{bmatrix} = (ad-bc)I. \;\checkmark$$

**Formula for $n\times n$ (cofactor / adjugate method).**

$$A^{-1} = \frac{1}{\det(A)}\,\operatorname{adj}(A),$$

where $\operatorname{adj}(A)$ is the **adjugate**: the transpose of the **cofactor matrix**. The cofactor of entry $(i,j)$ is

$$C_{ij} = (-1)^{i+j}M_{ij},$$

and $M_{ij}$ is the **minor**: the determinant of the matrix left after deleting row $i$ and column $j$.

The sign pattern $(-1)^{i+j}$ is a checkerboard:

$$\begin{bmatrix}+&-&+\\-&+&-\\+&-&+\end{bmatrix}$$

**Example 3.10 (basic, $2\times2$).** Invert $A=\begin{bmatrix}4&7\\2&6\end{bmatrix}$.

$\det = 4(6)-7(2) = 24-14 = 10 \neq 0$, so the inverse exists.

$$A^{-1} = \frac{1}{10}\begin{bmatrix}6&-7\\-2&4\end{bmatrix} = \begin{bmatrix}0.6&-0.7\\-0.2&0.4\end{bmatrix}.$$

Check entry $(1,1)$ of $AA^{-1}$: $4(0.6)+7(-0.2)=2.4-1.4=1$ ✓. Entry $(1,2)$: $4(-0.7)+7(0.4)=-2.8+2.8=0$ ✓. $\;\blacksquare$

**Example 3.11 (GATE-level, $3\times3$ by cofactors).** Invert $A=\begin{bmatrix}1&2&3\\0&1&4\\5&6&0\end{bmatrix}$.

*Step 1: determinant, expanding along row 1.*

$$\det A = 1\begin{vmatrix}1&4\\6&0\end{vmatrix} - 2\begin{vmatrix}0&4\\5&0\end{vmatrix} + 3\begin{vmatrix}0&1\\5&6\end{vmatrix}.$$

Each $2\times2$ determinant is $ad-bc$:

$$= 1(1\cdot0-4\cdot6) - 2(0\cdot0-4\cdot5) + 3(0\cdot6-1\cdot5) = -24 + 40 - 15 = 1.$$

*Step 2: the nine cofactors.*

$$\begin{aligned}
C_{11} &= +(1\cdot0-4\cdot6) = -24 & C_{12} &= -(0\cdot0-4\cdot5) = 20 & C_{13} &= +(0\cdot6-1\cdot5) = -5\\
C_{21} &= -(2\cdot0-3\cdot6) = 18 & C_{22} &= +(1\cdot0-3\cdot5) = -15 & C_{23} &= -(1\cdot6-2\cdot5) = 4\\
C_{31} &= +(2\cdot4-3\cdot1) = 5 & C_{32} &= -(1\cdot4-3\cdot0) = -4 & C_{33} &= +(1\cdot1-2\cdot0) = 1
\end{aligned}$$

*Step 3: transpose the cofactor matrix to get the adjugate.*

$$\operatorname{adj}(A) = \begin{bmatrix}-24&18&5\\20&-15&-4\\-5&4&1\end{bmatrix}.$$

*Step 4: divide by the determinant (which is 1).*

$$A^{-1} = \begin{bmatrix}-24&18&5\\20&-15&-4\\-5&4&1\end{bmatrix}.$$

*Check one entry:* row 2 of $A$ times column 1 of $A^{-1}$ is $0(-24)+1(20)+4(-5) = 0$ ✓, and row 3 times column 1 is $5(-24)+6(20)+0 = 0$ ✓. $\;\blacksquare$

**Properties of the inverse.**

$$(A^{-1})^{-1}=A, \qquad (AB)^{-1}=B^{-1}A^{-1}, \qquad (A^\top)^{-1}=(A^{-1})^\top, \qquad \det(A^{-1})=\frac{1}{\det A}.$$

Note the reversal in $(AB)^{-1}$, the same as in the transpose rule: to undo "first $B$ then $A$", you must undo $A$ first.

**Example 3.12 (using the inverse to solve a system).** Solve $2x+y=5$, $x+3y=10$.

In matrix form $\begin{bmatrix}2&1\\1&3\end{bmatrix}\begin{bmatrix}x\\y\end{bmatrix}=\begin{bmatrix}5\\10\end{bmatrix}$. The determinant is $6-1=5$, so

$$\begin{bmatrix}x\\y\end{bmatrix} = \frac{1}{5}\begin{bmatrix}3&-1\\-1&2\end{bmatrix}\begin{bmatrix}5\\10\end{bmatrix} = \frac{1}{5}\begin{bmatrix}15-10\\-5+20\end{bmatrix} = \frac{1}{5}\begin{bmatrix}5\\15\end{bmatrix}=\begin{bmatrix}1\\3\end{bmatrix}.$$

Check: $2(1)+3=5$ ✓ and $1+3(3)=10$ ✓. $\;\blacksquare$

**Warning.** For $3\times3$ and larger, the cofactor method takes about $n!$ operations, which is hopeless for $n=50$. Real software uses elimination (Part 6) or factorisation (Part 10). Learn cofactors for small hand calculations and to understand the theory; do not use them in code.

### 3.10 Properties of matrix operations: summary

| Operation | Rule | Trap |
|---|---|---|
| Addition | entrywise, same shape | shapes must match exactly |
| Scalar multiple | entrywise | forgets to multiply every entry |
| Multiplication | row $\cdot$ column, inner dims match | order matters; $AB\neq BA$ |
| Transpose | rows $\leftrightarrow$ columns | $(AB)^\top = B^\top A^\top$, not $A^\top B^\top$ |
| Inverse | $A^{-1}A=I$ | $(AB)^{-1}=B^{-1}A^{-1}$; exists iff $\det\neq0$ |
| Trace | sum of diagonal | $\operatorname{tr}(AB)=\operatorname{tr}(BA)$, so cyclic order moves freely |

The **trace** is the sum of the diagonal entries. Its two key properties are $\operatorname{tr}(A+B)=\operatorname{tr}A+\operatorname{tr}B$ and $\operatorname{tr}(AB)=\operatorname{tr}(BA)$. The second one holds even when $AB\neq BA$, and it implies you may cycle matrices inside a trace: $\operatorname{tr}(ABC)=\operatorname{tr}(BCA)=\operatorname{tr}(CAB)$.

**Example 3.13.** $A=\begin{bmatrix}1&2\\3&4\end{bmatrix}$, $B=\begin{bmatrix}1&0\\2&1\end{bmatrix}$. Then $\operatorname{tr}(AB)=\operatorname{tr}\begin{bmatrix}5&2\\11&4\end{bmatrix}=9$ and $\operatorname{tr}(BA)=\operatorname{tr}\begin{bmatrix}1&2\\5&8\end{bmatrix}=9$. Equal, though the matrices differ. $\;\blacksquare$

### 3.11 Common mistakes in Part 3

1. **Multiplying entrywise.** $\begin{bmatrix}1&2\\3&4\end{bmatrix}\begin{bmatrix}1&0\\0&1\end{bmatrix}$ is *not* $\begin{bmatrix}1&0\\0&4\end{bmatrix}$. Only diagonal-times-diagonal happens to look entrywise.
2. **Reversing the transpose rule.** $(AB)^\top=B^\top A^\top$. Write it with the same letter order as the reversal of socks and shoes.
3. **Assuming $(A+B)^2=A^2+2AB+B^2$.** Expand honestly: $(A+B)^2=A^2+AB+BA+B^2$, and the middle terms merge only if $AB=BA$.
4. **Assuming $AB=O$ forces $A=O$ or $B=O$.** Example 3.5 is a counterexample.
5. **Cancelling a matrix that may be singular.** $AB=AC$ gives $A(B-C)=O$, and $B=C$ follows only if $A$ is invertible.
6. **Forgetting that the inverse of a sum is not the sum of inverses.** In general $(A+B)^{-1}\neq A^{-1}+B^{-1}$.
7. **Using the cofactor matrix instead of its transpose.** $A^{-1}$ needs $\operatorname{adj}(A)=\text{(cofactor matrix)}^\top$. For symmetric matrices this error is invisible, which is exactly why it survives until an exam.
8. **Sign errors in cofactors.** Always write the checkerboard, and always recompute the determinant at the end: $A\cdot A^{-1}$ should give $I$.

### 3.12 Practice: matrices (Q23–Q32)

**Q23.** For $A=\begin{bmatrix}1&2\\3&4\end{bmatrix}$ and $B=\begin{bmatrix}0&1\\1&0\end{bmatrix}$, compute $AB$ and $BA$. Are they equal?

**Q24.** Find $k$ such that $A=\begin{bmatrix}2&k\\3&4\end{bmatrix}$ is symmetric.

**Q25.** Find the inverse of $\begin{bmatrix}4&7\\2&6\end{bmatrix}$.

**Q26.** Find the inverse of $\begin{bmatrix}1&2&3\\0&1&4\\5&6&0\end{bmatrix}$ by the cofactor method.

**Q27.** Solve $2x+y=5$, $x+3y=10$ using a matrix inverse.

**Q28.** With $A=\begin{bmatrix}1&2\\3&4\end{bmatrix}$ and $B=\begin{bmatrix}1&0\\2&1\end{bmatrix}$, verify that $(AB)^\top=B^\top A^\top$.

**Q29.** Show by counterexample that $(A+B)^2\neq A^2+2AB+B^2$ in general. **[GATE-style]**

**Q30.** For $N=\begin{bmatrix}0&1\\0&0\end{bmatrix}$, compute $N^2$ and $(I+N)^{-1}$.

**Q31.** Let $A=\begin{bmatrix}P&O\\O&Q\end{bmatrix}$ with $P=\begin{bmatrix}1&2\\0&1\end{bmatrix}$ and $Q=[2]$. Compute $A^2$.

**Q32.** Give a non-zero $2\times2$ matrix $A$ with $A^2=O$, and explain why such a matrix cannot be invertible.

*Solutions for Q23–Q32 are in Part 15.*

---

## Part 4 — Special Matrices: Projection, Orthogonal, Idempotent, Partitioned

### 4.1 Why these four families

Each of these families does one geometric job, and each has an algebraic signature that shows up instantly in an exam.

| Family | Algebraic signature | Geometric job |
|---|---|---|
| Projection matrix | $P^2=P$ and $P^\top=P$ | Drop a point onto a flat surface |
| Idempotent matrix | $A^2=A$ | Any transformation that does nothing the second time |
| Orthogonal matrix | $Q^\top Q=I$ | Rotate or reflect without stretching |
| Partitioned matrix | blocks arranged in a grid | Break a big problem into small ones |

Note carefully: **every projection matrix is idempotent, but not every idempotent matrix is a projection matrix.** A projection matrix must also be symmetric. The pair of examples in Sections 4.3 and 4.4 makes the difference concrete, and this is the single most tested distinction in this part.

### 4.2 Idempotent matrices

**D. Definition.** A square matrix $A$ is **idempotent** if

$$A^2 = A.$$

**C. Intuition.** "Idempotent" means "same power": applying the operation twice is the same as applying it once. A photocopy of a photocopy is a photocopy. Once you have projected a point onto a plane, the foot of the perpendicular is already on the plane, so projecting again leaves it alone.

**Properties.** Let $A\neq O$ be idempotent.

1. **Eigenvalues are only 0 and 1.** Proof: if $Av=\lambda v$ with $v\neq0$, then $A^2v=\lambda^2v$; but $A^2v=Av=\lambda v$; so $\lambda^2=\lambda$, i.e. $\lambda(\lambda-1)=0$.
2. **$\operatorname{tr}(A)=\operatorname{rank}(A)$.** The trace is the sum of the eigenvalues, and each eigenvalue is 0 or 1. So the trace counts the 1s, and the number of 1s equals the rank. Check: the projection in Section 4.3 has trace 1 and rank 1.
3. **$\det(A)$ is 0 or 1** (product of the eigenvalues).
4. **$A$ is diagonalisable** (its minimal polynomial $\lambda(\lambda-1)$ has distinct roots).
5. $I-A$ is also idempotent: $(I-A)^2 = I-2A+A^2 = I-2A+A = I-A$. Geometrically, $I-A$ projects onto the complementary direction.

**Example 4.1.** $A=\begin{bmatrix}1&0\\0&0\end{bmatrix}$: $A^2=A$. Eigenvalues 1 and 0, trace 1, rank 1, determinant 0. It keeps the $x$-coordinate and deletes the $y$-coordinate — projection onto the $x$-axis.

**Example 4.2.** $A=\begin{bmatrix}1&1\\0&0\end{bmatrix}$: $A^2=\begin{bmatrix}1&1\\0&0\end{bmatrix}=A$. Idempotent, but $A^\top=\begin{bmatrix}1&0\\1&0\end{bmatrix}\neq A$, so it is **not** a projection matrix in the strict sense. It is a *shear-and-collapse* operation: it maps everything onto the line $y=0$ but along slanted directions. Trace 1, rank 1, eigenvalues 1 and 0.

### 4.3 Projection matrices

**D. Definition.** A matrix $P$ is a **(orthogonal) projection matrix** if

$$P^2 = P \quad\text{and}\quad P^\top = P.$$

**C. Intuition.** Imagine the sun straight overhead and a flat sheet of paper. The shadow of your hand falls on the paper. Take the shadow and cast it again: it does not move. That is $P^2=P$. Now imagine the sun at an angle: the shadow still lies on the paper, but the direction of the light is slanted. That slanted shadow is still idempotent, but it is not an orthogonal projection.

**Formula (one dimension).** To project onto the line through the unit vector $u$, the matrix is $uu^\top$. To project onto the line through any non-zero $u$:

$$P = \frac{uu^\top}{u^\top u}.$$

**Why.** We want $Px$ to be the part of $x$ along $u$, namely $c\,u$ with $c=(u\cdot x)/(u\cdot u)$. Then $Px = u\,\frac{u^\top x}{u^\top u} = \frac{uu^\top}{u^\top u}x$. Fine. Check idempotence:

$$P^2 = \frac{uu^\top uu^\top}{(u^\top u)^2} = \frac{u\,(u^\top u)\,u^\top}{(u^\top u)^2} = \frac{uu^\top}{u^\top u}=P,$$

because $u^\top u$ is a *number* and can be moved to the front. Symmetry is clear since $(uu^\top)^\top = uu^\top$.

**Example 4.3 (basic).** Project onto the line through $u=(1,2)$ in $\mathbb{R}^2$.

$$P = \frac{1}{5}\begin{bmatrix}1\\2\end{bmatrix}[1\;\;2] = \frac{1}{5}\begin{bmatrix}1&2\\2&4\end{bmatrix} = \begin{bmatrix}0.2&0.4\\0.4&0.8\end{bmatrix}.$$

Apply it to $x=(3,1)$: $Px = \frac{1}{5}(3+2,\;6+4) = (1,2)$. Indeed the point $(1,2)$ is exactly the foot of the perpendicular from $(3,1)$ to the line $y=2x$. $\;\blacksquare$

**Example 4.4 (GATE-style, $3\times3$).** Project onto the line through $u=(1,2,2)$.

$u^\top u = 1+4+4=9$, so

$$P = \frac{1}{9}\begin{bmatrix}1&2&2\\2&4&4\\2&4&4\end{bmatrix}.$$

Checks: $P^\top=P$ ✓. $P^2$: every row of the un-scaled matrix is a multiple of $(1,2,2)$, so the product multiplies the factor $9$ — giving $P^2=P$ ✓. Trace $=(1+4+4)/9=1=$ rank ✓ (rank is 1 because every column is a multiple of $(1,2,2)$). Eigenvalues are $1,0,0$. $\;\blacksquare$

**Key facts about projection matrices.**

- Trace = rank = dimension of the target subspace.
- Eigenvalues are only 0 and 1; the 1-eigenvectors span the target, the 0-eigenvectors span the orthogonal complement.
- $P$ is symmetric and idempotent, hence positive semidefinite (Part 9).
- $I-P$ is the projection onto the orthogonal complement, and $P(I-P)=O$.
- If $P\neq O$ and $P\neq I$, then $P$ is singular (its determinant is 0), because it crushes at least one direction.

### 4.4 Orthogonal matrices

**D. Definition.** A square matrix $Q$ is **orthogonal** if

$$Q^\top Q = QQ^\top = I, \qquad\text{equivalently}\qquad Q^{-1}=Q^\top.$$

Columns of equal length 1 that are mutually perpendicular. That is the whole content: the columns form an **orthonormal set**:

$$q_i\cdot q_j = \delta_{ij} = \begin{cases}1 & i=j\\ 0 & i\neq j\end{cases}$$

**C. Intuition.** An orthogonal matrix is a **rigid motion**: a rotation, a reflection, or a combination. It never stretches, shrinks or shears. Lengths are preserved and angles are preserved, so a square stays a square and a circle stays a circle.

**Properties.**

1. $\|Qx\| = \|x\|$ for every $x$. Proof: $\|Qx\|^2 = (Qx)^\top(Qx) = x^\top Q^\top Q x = x^\top x = \|x\|^2$.
2. $(Qx)\cdot(Qy) = x\cdot y$: angles are preserved.
3. $\det(Q)=\pm1$. Proof: $\det(Q^\top Q)=\det(I)=1$ and $\det(Q^\top)=\det(Q)$, so $\det(Q)^2=1$.
   - $\det Q=+1$: a **rotation** (orientation preserved).
   - $\det Q=-1$: a **reflection** (orientation flipped).
4. $Q^{-1}=Q^\top$ is also orthogonal. Products of orthogonal matrices are orthogonal.
5. Eigenvalues have absolute value 1, and may be complex (e.g. a rotation by $90^\circ$ has eigenvalues $\pm i$).
6. An orthogonal matrix is diagonalisable over $\mathbb{C}$, and over $\mathbb{R}$ only if all eigenvalues are real (i.e. $\pm1$).

**Example 4.5.** The rotation by angle $\theta$:

$$R(\theta)=\begin{bmatrix}\cos\theta&-\sin\theta\\ \sin\theta&\cos\theta\end{bmatrix}.$$

Column 1 has length $\sqrt{\cos^2+\sin^2}=1$; column 2 likewise; their dot product is $-\cos\theta\sin\theta+\sin\theta\cos\theta=0$. So $R^\top R=I$, and $\det R = \cos^2\theta+\sin^2\theta=1$. For $\theta=90^\circ$: $R=\begin{bmatrix}0&-1\\1&0\end{bmatrix}$ maps $(1,0)\mapsto(0,1)$ — a quarter turn, exactly as expected. $\;\blacksquare$

**Example 4.6 (verifying a $3\times3$).** Is $Q=\frac13\begin{bmatrix}1&2&2\\2&1&-2\\-2&2&-1\end{bmatrix}$ orthogonal?

Compute the nine dot products of rows (each scaled by $\frac13$). Since the factor $\frac13$ appears in both rows, each dot product carries $\frac19$.

- Row 1 with row 1: $1+4+4=9 \Rightarrow 9/9=1$ ✓
- Row 2 with row 2: $4+1+4=9 \Rightarrow 1$ ✓
- Row 3 with row 3: $4+4+1=9 \Rightarrow 1$ ✓
- Row 1 with row 2: $2+2-4=0$ ✓
- Row 1 with row 3: $-2+4-2=0$ ✓
- Row 2 with row 3: $-4+2+2=0$ ✓

All six conditions hold, so $Q$ is orthogonal. Determinant of the integer matrix: expanding along row 1,

$$1(1\cdot(-1)-(-2)(2)) - 2(2(-1)-(-2)(-2)) + 2(2\cdot2-1(-2)) = 1(3)-2(-6)+2(6) = 3+12+12=27.$$

Dividing by $3^3=27$ gives $\det Q = 1$: it is a rotation (in fact by $180^\circ$ about some axis, since $Q$ is symmetric here). $\;\blacksquare$

**Example 4.7 (a trap).** Is $A=\frac12\begin{bmatrix}1&1\\1&1\end{bmatrix}$ orthogonal?

Many students compute $A^\top A$ and find $\frac14\begin{bmatrix}2&2\\2&2\end{bmatrix}=A\neq I$, so **no**. $A$ is idempotent ($A^2=A$) and symmetric, so it is a *projection*, not a rotation. Its determinant is 0, and no orthogonal matrix can have determinant 0 (only $\pm1$). The determinant check alone settles it in one second. $\;\blacksquare$

**The difference, in one table.**

| Question | Idempotent $A$ | Orthogonal $Q$ |
|---|---|---|
| Defining equation | $A^2=A$ | $Q^\top Q=I$ |
| Determinant | 0 or 1 | $+1$ or $-1$ |
| Eigenvalues | only 0 and 1 | unit modulus ($\pm1$, or complex) |
| Effect on lengths | usually shrinks | always preserves |
| Invertible? | only if $A=I$ | always |
| Trace | rank | sum of eigenvalues, $\in[-n,n]$ |
| Geometry | collapse onto a flat piece | rotate or reflect |
| Idempotent and orthogonal? | only $I$ (zero matrix $O$ is idempotent but not orthogonal) | only $I$ |

The last row is worth checking: if $A$ is both idempotent and orthogonal, then $A^2=A$ and $A^\top A=I$. Multiplying $A^2=A$ on the left by $A^\top$ gives $A^\top A^2 = A^\top A$, i.e. $A=I$ (since $A^\top A=I$ and $A^\top A^2=(A^\top A)A=A$). So the only matrix in both families is $I$.

### 4.5 Partitioned (block) matrices

**D. Definition.** A **partitioned** or **block** matrix is a matrix divided by horizontal and vertical lines into smaller matrices called **blocks**:

$$M = \left[\begin{array}{cc|c} 1&2&3\\ 4&5&6\\ \hline 7&8&9\end{array}\right] = \begin{bmatrix} A_{11} & A_{12}\\ A_{21} & A_{22}\end{bmatrix}, \quad A_{11}=\begin{bmatrix}1&2\\4&5\end{bmatrix},\; A_{12}=\begin{bmatrix}3\\6\end{bmatrix},\; A_{21}=[7\;\;8],\; A_{22}=[9].$$

**The rule that makes blocks useful.** Block matrices add and multiply **as if the blocks were single numbers**, provided the block sizes match up. Nothing new needs to be proved; it is just bookkeeping on the sums that define multiplication.

**Example 4.8 (block multiplication).** With $A=\begin{bmatrix}P&O\\O&Q\end{bmatrix}$ and $B=\begin{bmatrix}R&O\\O&S\end{bmatrix}$ of matching block shapes,

$$AB = \begin{bmatrix}PR&O\\O&QS\end{bmatrix}.$$

A block-diagonal matrix therefore acts on each block of coordinates *independently*: the first block of variables is transformed by $P$, the second by $Q$, and they never mix. $\;\blacksquare$

**Example 4.9 (powers).** $A=\begin{bmatrix}I&B\\O&I\end{bmatrix}$ with $B$ any matrix of the right shape. Then

$$A^2=\begin{bmatrix}I&B\\O&I\end{bmatrix}\begin{bmatrix}I&B\\O&I\end{bmatrix}=\begin{bmatrix}I&I\,B+B\,I\\O&I\end{bmatrix}=\begin{bmatrix}I&2B\\O&I\end{bmatrix}.$$

By induction $A^k=\begin{bmatrix}I&kB\\O&I\end{bmatrix}$: the shear grows linearly. This is a favourite exam construction. $\;\blacksquare$

**Block results worth knowing.**

1. **Determinant of block triangular:**
$$\det\begin{bmatrix}A&B\\O&D\end{bmatrix} = \det(A)\det(D).$$
Why: expanding along the zero block leaves only products that use the diagonal blocks. (Proof sketch: the matrix is the product $\begin{bmatrix}I&B\\O&D\end{bmatrix}\begin{bmatrix}A&O\\O&I\end{bmatrix}$, but an easier route is that a block upper-triangular matrix can be reduced to block diagonal by row operations of the form $R_i\to R_i + cR_j$ with $j$ below $i$; these leave the determinant unchanged, and block diagonal determinants multiply.)
2. **Determinant of block diagonal:** $\det\operatorname{diag}(A,D)=\det A\det D$.
3. **Inverse of block diagonal:** $\operatorname{diag}(A,D)^{-1}=\operatorname{diag}(A^{-1},D^{-1})$ if both blocks are invertible.
4. **Trace and rank split:** $\operatorname{tr}(M)=\operatorname{tr}(A)+\operatorname{tr}(D)$; for block diagonal, $\operatorname{rank}(M)=\operatorname{rank}(A)+\operatorname{rank}(D)$.

**Why partition at all?** Three reasons, all practical. (i) A big computation splits into smaller independent ones, which is how parallel hardware is used. (ii) Structure becomes visible: a block-diagonal matrix is clearly two separate transformations. (iii) Several algorithms — block LU, Strassen's matrix product, the Schur complement for solving systems — are written in block form.

### 4.6 Common mistakes in Part 4

1. **Treating idempotent as orthogonal.** They are different conditions with different consequences. Check $A^\top A=I$ for orthogonal, $A^2=A$ for idempotent.
2. **Forgetting the symmetry condition for a projection matrix.** $\begin{bmatrix}1&1\\0&0\end{bmatrix}$ is idempotent but not a projection.
3. **Saying an orthogonal matrix has determinant 1.** It may be $-1$ (reflection).
4. **Thinking $Q^\top Q=I$ implies $Q^\top=Q$.** No: $Q^\top$ is the *inverse*. Only for symmetric orthogonal matrices (like $\pm I$ and reflections) do transpose and inverse coincide in value.
5. **Block-multiplying with mismatched block boundaries.** The inner block dimensions must match, just as with scalars.
6. **Assuming the determinant of a block matrix is $\det A\det D$ when $B\neq O$ and $C\neq O$.** Not true in general.

### 4.7 Practice: special matrices (Q33–Q40)

**Q33.** Show that $P=\frac19\begin{bmatrix}1&2&2\\2&4&4\\2&4&4\end{bmatrix}$ is symmetric and idempotent, and find its rank, trace and eigenvalues.

**Q34.** Show that $A=\frac12\begin{bmatrix}1&1\\1&1\end{bmatrix}$ is idempotent but not orthogonal.

**Q35.** Show that $R(\theta)=\begin{bmatrix}\cos\theta&-\sin\theta\\ \sin\theta&\cos\theta\end{bmatrix}$ is orthogonal with determinant 1.

**Q36.** Verify that $Q=\frac13\begin{bmatrix}1&2&2\\2&1&-2\\-2&2&-1\end{bmatrix}$ is orthogonal, and find $\det Q$.

**Q37.** For which values of $k$ is $\begin{bmatrix}k&0\\0&1/k\end{bmatrix}$ orthogonal?

**Q38.** Prove that every eigenvalue of an idempotent matrix is 0 or 1. Hence find the trace of a $3\times3$ idempotent matrix of rank 2. **[GATE-style]**

**Q39.** For $u=(1,1,0)$, form $P=I-\frac{uu^\top}{u^\top u}$ and verify that $P$ is idempotent. Describe what $P$ does geometrically.

**Q40.** For $B$ a $2\times2$ block, compute $\begin{bmatrix}I&B\\O&I\end{bmatrix}^2$ and its determinant.

*Solutions for Q33–Q40 are in Part 15.*

---

## Part 5 — Determinants: The Volume Scaling Number

### 5.1 A. Introduction: what a determinant is for

A determinant is a single number computed from a square matrix. You could ask why we bother when the matrix already contains all the information. Three answers:

1. **It tells you whether the matrix is invertible.** $\det A = 0$ means singular; $\det A \neq 0$ means invertible. This one bit of information decides whether a linear system has a unique solution.
2. **It measures volume change.** The determinant of $A$ is the factor by which $A$ multiplies areas (in 2-D) or volumes (in 3-D). A determinant of 3 triples every area. A determinant of 0 means the transformation flattened the plane onto a line, destroying area entirely — and a flattened transformation cannot be undone.
3. **It appears in the formulas.** Eigenvalues come from $\det(A-\lambda I)=0$. The inverse contains $\frac{1}{\det A}$. The Jacobian in probability and in change of variables is a determinant.

**B. Prerequisites.** Matrix multiplication (Part 3), and the idea of a linear system (Part 6, but you only need the notion of "two equations in two unknowns" here).

### 5.2 C. The 2×2 case, derived from a geometric question

**Setup.** Take the matrix $A=\begin{bmatrix}a&b\\c&d\end{bmatrix}$ and ask: by what factor does $A$ change area?

The unit square has corners $(0,0),(1,0),(1,1),(0,1)$. The columns of $A$ are where the basis vectors land: $(1,0)\mapsto(a,c)$ and $(0,1)\mapsto(b,d)$. So the unit square becomes the **parallelogram** with sides $(a,c)$ and $(b,d)$.

```
 before:            after:
  +----+ (1,1)        (b,d) *--------*
  |    |                   /        /
  |    |                  /   area /
  +----+            (0,0)*--------* (a,c)
```

The area of a parallelogram with sides $u=(a,c)$ and $v=(b,d)$ is $|ad-bc|$. Here is why, without drawing:

**Derivation.** The area of the parallelogram equals (base) $\times$ (height). Take the side $(a,c)$ as the base; its length is $\sqrt{a^2+c^2}$. The height is the component of $(b,d)$ perpendicular to $(a,c)$. Rotating $(a,c)$ by $90^\circ$ gives $(-c,a)$, so the perpendicular component of $(b,d)$ has size $\frac{|(b,d)\cdot(-c,a)|}{\sqrt{a^2+c^2}} = \frac{|{-bc+ad}|}{\sqrt{a^2+c^2}}$. Multiplying base by height:

$$\text{area} = \sqrt{a^2+c^2}\cdot\frac{|ad-bc|}{\sqrt{a^2+c^2}} = |ad-bc|.$$

So the signed area is $ad-bc$, and this is the determinant. $\;\blacksquare$

**D. Definition for $2\times2$.**

$$\det\begin{bmatrix}a&b\\c&d\end{bmatrix} = \begin{vmatrix}a&b\\c&d\end{vmatrix} = ad-bc.$$

The vertical bars denote a determinant; do not confuse them with absolute value. The determinant can be negative — the sign records whether the transformation **flipped** orientation (like a reflection in a mirror).

**Example 5.1.** $\begin{vmatrix}3&1\\2&4\end{vmatrix} = 3(4)-1(2) = 12-2 = 10$. The transformation multiplies areas by 10.

**Example 5.2.** $\begin{vmatrix}1&2\\2&4\end{vmatrix} = 4-4=0$. The columns $(1,2)$ and $(2,4)$ are parallel, so the parallelogram is squashed onto a line: area zero. Singular matrix.

### 5.3 Determinants of 3×3 matrices: cofactor expansion

**The idea.** A $3\times3$ determinant is computed as a combination of $2\times2$ determinants. Each entry of one row (or column) is multiplied by the determinant of the $2\times2$ block left after deleting its row and column, and the signs alternate.

**D. Definition (expansion along row 1).**

$$\det\begin{bmatrix}a_{11}&a_{12}&a_{13}\\a_{21}&a_{22}&a_{23}\\a_{31}&a_{32}&a_{33}\end{bmatrix} = a_{11}\begin{vmatrix}a_{22}&a_{23}\\a_{32}&a_{33}\end{vmatrix} - a_{12}\begin{vmatrix}a_{21}&a_{23}\\a_{31}&a_{33}\end{vmatrix} + a_{13}\begin{vmatrix}a_{21}&a_{22}\\a_{31}&a_{32}\end{vmatrix}.$$

**Terminology.** For entry $(i,j)$, the **minor** $M_{ij}$ is the determinant left after deleting row $i$ and column $j$. The **cofactor** is $C_{ij}=(-1)^{i+j}M_{ij}$. So the determinant is $\sum_j a_{1j}C_{1j}$: "row entries times their cofactors, summed".

**The checkerboard signs** are essential:

$$\begin{bmatrix}+&-&+\\-&+&-\\+&-&+\end{bmatrix}$$

**E. Deriving the formula for a $3\times3$ from geometry (optional but illuminating).** The determinant of $A$ equals the signed volume of the box whose edges are the three columns. The volume of a box with edges $u,v,w$ is the absolute value of the **scalar triple product** $u\cdot(v\times w)$. Computing that triple product term by term gives exactly the expansion above, with the alternating signs appearing from the components of the cross product. You do not need the vector product for GATE; the point is that the alternating signs are not arbitrary but come from the geometry of oriented volume.

**A shortcut that works only for $3\times3$: the rule of Sarrus.** Copy the first two columns to the right of the matrix, then add the three "down-right" products and subtract the three "down-left" products:

$$\begin{vmatrix}a&b&c\\d&e&f\\g&h&i\end{vmatrix} = aei+bfg+cdh - ceg - afh - bdi.$$

```
 a b c | a b
 d e f | d e
 g h i | g h
  \ \ \      / / /
   + terms    - terms
```

**Warning.** Sarrus' rule works **only** for $3\times3$. It fails for $4\times4$. Use cofactor expansion or row reduction instead.

**Example 5.3 (basic).** Compute $\begin{vmatrix}2&3\\1&4\end{vmatrix}=8-3=5$.

**Example 5.4 (intermediate).** Compute

$$D=\begin{vmatrix}1&2&3\\0&1&4\\5&6&0\end{vmatrix}.$$

Expanding along row 1:

$$\begin{aligned}
D &= 1\begin{vmatrix}1&4\\6&0\end{vmatrix} - 2\begin{vmatrix}0&4\\5&0\end{vmatrix} + 3\begin{vmatrix}0&1\\5&6\end{vmatrix}\\
&= 1(1\cdot0-4\cdot6) - 2(0\cdot0-4\cdot5) + 3(0\cdot6-1\cdot5)\\
&= 1(0-24) - 2(0-20) + 3(0-5)\\
&= -24 + 40 - 15 = 1.
\end{aligned}$$

Cross-check with Sarrus: $1\cdot1\cdot0 + 2\cdot4\cdot5 + 3\cdot0\cdot6 = 0+40+0=40$; minus $3\cdot1\cdot5 + 1\cdot4\cdot6 + 2\cdot0\cdot0 = 15+24+0=39$. So $40-39=1$ ✓. $\;\blacksquare$

**Example 5.5 (GATE-level).** Compute $\begin{vmatrix}2&-1&3\\1&0&2\\4&1&-1\end{vmatrix}$.

Expanding along row 1:

$$\begin{aligned}
&= 2\begin{vmatrix}0&2\\1&-1\end{vmatrix} - (-1)\begin{vmatrix}1&2\\4&-1\end{vmatrix} + 3\begin{vmatrix}1&0\\4&1\end{vmatrix}\\
&= 2(0\cdot(-1)-2\cdot1) + 1(1\cdot(-1)-2\cdot4) + 3(1\cdot1-0\cdot4)\\
&= 2(-2) + 1(-1-8) + 3(1)\\
&= -4 - 9 + 3 = -10.
\end{aligned}$$

The negative answer means the transformation flips orientation and multiplies volumes by 10. $\;\blacksquare$

**Example 5.6 (Vandermonde).** Compute $\begin{vmatrix}1&1&1\\1&2&3\\1&4&9\end{vmatrix}$.

Using Sarrus: $1\cdot2\cdot9 + 1\cdot3\cdot1 + 1\cdot1\cdot4 = 18+3+4=25$. Minus: $1\cdot2\cdot1 + 1\cdot3\cdot4 + 1\cdot1\cdot9 = 2+12+9=23$. Result $25-23=2$.

The general pattern is the **Vandermonde determinant**:

$$\begin{vmatrix}1&1&1\\x_1&x_2&x_3\\x_1^2&x_2^2&x_3^2\end{vmatrix} = (x_2-x_1)(x_3-x_1)(x_3-x_2).$$

Here $x=(1,2,3)$: $(2-1)(3-1)(3-2)=1\cdot2\cdot1=2$ ✓. This formula is worth knowing because it immediately shows the determinant is zero exactly when two of the $x_i$ coincide — the fact behind "you cannot fit a unique polynomial through repeated points". $\;\blacksquare$

### 5.4 Properties of determinants

These properties are the working tools. Each is stated for an $n\times n$ matrix.

| # | Property | Statement | Reason |
|---|---|---|---|
| 1 | Identity | $\det I = 1$ | The identity does not change volume |
| 2 | Zero row/column | If a row or column is all zeros, $\det = 0$ | Volume collapses |
| 3 | Equal rows/columns | If two rows (or columns) are equal, $\det = 0$ | The box is flat |
| 4 | Row swap | Swapping two rows multiplies $\det$ by $-1$ | Orientation flips |
| 5 | Row scaling | Multiplying one row by $c$ multiplies $\det$ by $c$ | One edge grows by $c$ |
| 6 | Row addition | Adding a multiple of one row to another leaves $\det$ unchanged | Shearing does not change volume |
| 7 | Triangular | $\det$ of triangular (or diagonal) $=$ product of diagonal entries | All other terms contain a zero |
| 8 | Product | $\det(AB)=\det(A)\det(B)$ | Volume factors multiply |
| 9 | Scalar multiple | $\det(cA)=c^n\det(A)$ for $n\times n$ | Each of $n$ rows is scaled |
| 10 | Transpose | $\det(A^\top)=\det(A)$ | Rows and columns swap roles |
| 11 | Inverse | $\det(A^{-1})=1/\det(A)$ | From $\det(A)\det(A^{-1})=\det I=1$ |
| 12 | Power | $\det(A^k)=(\det A)^k$ | Apply property 8 repeatedly |
| 13 | Similarity | $\det(P^{-1}AP)=\det(A)$ | $\det P^{-1}\det A\det P=\det A$ |

**Property 9 is the classic trap.** For a $3\times3$ matrix, $\det(2A)=2^3\det A=8\det A$, not $2\det A$. The scalar multiplies *every* entry, which is the same as multiplying three rows, and each row contributes one factor.

**Why property 8 holds, in words.** Apply $B$ first: it scales volumes by $\det B$. Then apply $A$: it scales volumes by $\det A$. The total scaling is the product. A full proof builds both sides from the definition, but the volume argument is the honest one, and it is correct.

**Why property 7 holds.** In the cofactor expansion of an upper triangular matrix, the only term that avoids a zero is the product $a_{11}a_{22}\cdots a_{nn}$: any other selection must take an entry below the diagonal, which is zero.

**Why property 4 has the minus sign.** Swapping two rows changes the handedness of the box (like switching a right hand for a left hand), so the signed volume changes sign.

**Row-reduction strategy.** Because properties 4, 5 and 6 describe exactly what elimination does, you can compute a determinant by elimination:

1. Reduce to triangular form with row operations, tracking the effect on the determinant.
2. Multiply the diagonal entries of the result.
3. Adjust for any row swaps (each swap multiplies by $-1$).

For anything above $3\times3$ this is much faster than cofactor expansion.

**Example 5.7.** Compute $\begin{vmatrix}1&2&3\\2&5&8\\3&8&14\end{vmatrix}$ using elimination.

$R_2 \leftarrow R_2-2R_1$: $(0,1,2)$. Determinant unchanged.
$R_3 \leftarrow R_3-3R_1$: $(0,2,5)$. Unchanged.
$R_3 \leftarrow R_3-2R_2$: $(0,0,1)$. Unchanged.

Triangular form with diagonal $(1,1,1)$, so $\det = 1$? Let me verify by cofactor: $1(5\cdot14-8\cdot8) - 2(2\cdot14-8\cdot3) + 3(2\cdot8-5\cdot3) = 1(70-64) - 2(28-24) + 3(16-15) = 6-8+3=1$ ✓. $\;\blacksquare$

**Example 5.8 (determinant and invertibility).** For which $\lambda$ is $\begin{bmatrix}1&2\\3&\lambda\end{bmatrix}$ singular?

$\det = \lambda-6$. Singular when $\lambda-6=0$, so $\lambda=6$. Check: at $\lambda=6$, row 2 is $3\times$ row 1, so the rows are dependent. $\;\blacksquare$

**Example 5.9 (properties applied).** Suppose $A$ is $3\times3$ with $\det A=5$. Find (a) $\det(2A)$, (b) $\det(A^{-1})$, (c) $\det(A^\top)$, (d) $\det(A^3)$, (e) $\det(-A)$.

(a) $2^3\cdot5=40$. (b) $1/5$. (c) $5$. (d) $5^3=125$. (e) $(-1)^3\cdot5=-5$. $\;\blacksquare$

### 5.5 F. Geometric interpretation, complete

| $n$ | $\det A$ means |
|---|---|
| 1 | Signed length scaling factor |
| 2 | Signed area scaling factor |
| 3 | Signed volume scaling factor |
| $n$ | Signed $n$-dimensional volume scaling factor |

Consequences you can state in one line:

- $|\det A|=0$: the transformation destroys volume; some direction collapses to zero; $A$ is not invertible; the columns are dependent; the rank is less than $n$.
- $|\det A|=1$: volume is preserved (rotations, reflections, shears).
- $|\det A|<1$: the transformation contracts (a projection onto a subspace has determinant 0; a contraction like $0.5I$ has determinant $0.5^n$).
- The determinant of a projection matrix is 0 unless it is the identity — it flattens at least one dimension.

**Example 5.10 (area of a triangle).** Find the area of the triangle with vertices $(0,0)$, $(3,1)$, $(1,2)$.

The two edge vectors from the origin are $u=(3,1)$ and $v=(1,2)$. The parallelogram they span has area $|\det[u\;v]| = |3\cdot2-1\cdot1| = 5$. A triangle is half a parallelogram:

$$\text{area} = \tfrac12(5) = 2.5. \;\blacksquare$$

For a triangle with a vertex not at the origin, translate first: subtract one vertex from all three, then apply the formula. That is the standard surveyor's formula.

### 5.6 G. Common mistakes

1. **Using $|A|$ for absolute value.** In $\det$ notation, $|A|$ is the determinant and may be negative. Writing "$\det A = \pm 5$" when the computation gives $-5$ is wrong; $-5$ is the answer.
2. **Applying Sarrus to $4\times4$.** It gives a wrong number, silently. Use cofactor expansion or elimination.
3. **Forgetting the alternating signs in cofactor expansion.** Row 1 is $+,-,+$. Always write the checkerboard first.
4. **Wrong minor.** The minor $M_{ij}$ deletes row $i$ and **column $j$**, not row $j$ and column $i$. Delete the row and column of the entry you are multiplying.
5. **Thinking $\det(A+B)=\det A+\det B$.** It is not. Only products behave nicely: $\det(AB)=\det A\det B$.
6. **Thinking $\det(cA)=c\det A$.** It is $c^n\det A$.
7. **Thinking a zero determinant means "no solutions".** It means the matrix is singular: the system has either no solutions or infinitely many. Part 6 decides which.
8. **Forgetting that $\det A=0$ rules out invertibility**, and so rules out unique solutions, even when the equations "look" fine.

### 5.7 Practice: determinants (Q41–Q46)

**Q41.** Compute $\begin{vmatrix}2&-1&3\\1&0&2\\4&1&-1\end{vmatrix}$ by cofactor expansion, and check with Sarrus.

**Q42.** Compute the determinant of $\begin{bmatrix}2&7&-1\\0&3&5\\0&0&-1\end{bmatrix}$ without expanding.

**Q43.** $A$ is $3\times3$ with $\det A=5$. Find $\det(2A)$, $\det(A^{-1})$, $\det(A^\top)$, $\det(A^3)$ and $\det(-A)$.

**Q44.** For which $\lambda$ is $\begin{bmatrix}1&2\\3&\lambda\end{bmatrix}$ singular?

**Q45.** Compute $\begin{vmatrix}1&1&1\\1&2&3\\1&4&9\end{vmatrix}$ and explain why the answer equals $(2-1)(3-1)(3-2)$. **[GATE-style]**

**Q46.** Find the area of the triangle with vertices $(0,0)$, $(3,1)$, $(1,2)$.

*Solutions for Q41–Q46 are in Part 15.*

---

## Part 6 — Systems of Linear Equations

### 6.1 A. Introduction: the problem that started the subject

A **linear equation** is an equation in which every unknown appears to the first power and no unknowns are multiplied together:

$$2x + 3y - z = 7.$$

A **system of linear equations** is several such equations at once. A **solution** is a list of values for the unknowns that satisfies *every* equation simultaneously.

Linear algebra began here: Chinese, Babylonian and later European mathematicians needed to solve systems arising from trade, astronomy and surveying. The matrix and vector were invented as *bookkeeping devices* for these systems.

**Why it matters in data science.** Fitting a linear regression is solving a system $Xw=y$. Training a network with a squared loss is solving a (large, often approximate) linear system. Balancing chemical equations, analysing electrical circuits, and interpolating curves are all systems. And "does a solution even exist?" is the question behind the entire theory of rank in Part 7.

**How many solutions can a linear system have?** Exactly three possibilities, and no others:

```
  (1) No solution          (2) Exactly one solution      (3) Infinitely many
      parallel lines            lines cross once                lines coincide
         /  /                        \  /                        =====
        /  /                          \/                         =====
```

There is no case of "exactly two solutions". This is a theorem, and it is the reason Parts 6 and 7 are organised as a classification.

### 6.2 B. Matrix representation

The system

$$\begin{aligned}2x+y&=5\\ x+3y&=10\end{aligned}$$

becomes

$$\underbrace{\begin{bmatrix}2&1\\1&3\end{bmatrix}}_{A}\underbrace{\begin{bmatrix}x\\y\end{bmatrix}}_{x}=\underbrace{\begin{bmatrix}5\\10\end{bmatrix}}_{b}.$$

Terminology:

- $A$ is the **coefficient matrix**.
- $x$ is the **vector of unknowns**.
- $b$ is the **right-hand side**.
- $[\,A\mid b\,]$ is the **augmented matrix**: the coefficient matrix with $b$ glued on as an extra column.

$$[\,A\mid b\,] = \left[\begin{array}{cc|c}2&1&5\\1&3&10\end{array}\right]$$

The vertical line is only a reminder that the last column is not a coefficient. Row operations are performed on the whole augmented matrix, so that the equations stay equivalent.

**Two special kinds of system.**

- **Homogeneous:** $Ax=0$. The right side is all zeros. Such a system **always** has the **trivial solution** $x=0$. The only question is whether it has others.
- **Non-homogeneous:** $Ax=b$ with $b\neq0$. May have none, one, or infinitely many solutions.

**Why homogeneous systems always have $x=0$.** Every row reads $0=0$ when all unknowns are zero. So zero is always a solution, and "consistency" is automatic. This single fact drives much of Part 7: nullity counts the *extra* homogeneous solutions.

### 6.3 C. Geometrically, what is a solution?

- One equation in two unknowns: a **line**.
- Two equations: the intersection of two lines — a point, no point (parallel), or a whole line (coincident).
- One equation in three unknowns: a **plane**.
- Three equations in three unknowns: the intersection of three planes.

```
 Three planes in R^3:              Solutions
 -----------------------------------------------
 meet at one point                 unique
 share a common line               infinitely many (1 parameter)
 are the same plane                infinitely many (2 parameters)
 no common point                   inconsistent
```

The algebra will tell you which case holds. The geometry tells you what to expect. Keep both pictures.

### 6.4 D. Row operations and equivalence

Three operations may be applied to the augmented matrix. They change the *appearance* of the system but not its *solution set*, so the systems are called **equivalent**.

1. **Swap** two rows: $R_i \leftrightarrow R_j$.
2. **Scale** a row by a non-zero constant: $R_i \leftarrow cR_i$, $c\neq0$.
3. **Replace** a row by itself plus a multiple of another: $R_i \leftarrow R_i + cR_j$.

**Why these are safe.** Each operation can be undone: swapping twice, scaling by $1/c$, and subtracting the same multiple. Because each is reversible, no solution is created or destroyed.

**Why $c\neq0$ in operation 2 matters.** Multiplying a row by 0 would delete an equation and could create solutions that were not there.

### 6.5 E. Gaussian elimination, step by step

**Goal.** Turn the augmented matrix into **row echelon form (REF)**:

- all zero rows at the bottom;
- each leading entry (**pivot**) is to the right of the pivot above it;
- everything below a pivot is zero.

Then solve from the bottom up by **back substitution**.

**Definition of a pivot.** The **pivot** in a row is the first non-zero entry in that row, after elimination. The **pivot columns** are the columns that contain pivots; the other columns are **free columns**, and their variables are **free variables**.

**The algorithm.**

```
1. Work from the leftmost column to the right.
2. In the current column, find a non-zero entry at or below the current row.
   (If all are zero, move to the next column.)
3. Swap it up to the current row (pivot position).
4. Eliminate: for every row below, add a multiple of the pivot row
   to make that column zero.
5. Move down one row and right; repeat.
6. Back-substitute from the last pivot upwards.
```

**Example 6.1 (full worked elimination).** Solve

$$\begin{aligned}x+y+z &= 6\\ 2x-y+z &= 3\\ x+2y-z &= 2\end{aligned}$$

**Step 0: write the augmented matrix.**

$$\left[\begin{array}{ccc|c}1&1&1&6\\2&-1&1&3\\1&2&-1&2\end{array}\right]$$

**Step 1: pivot in row 1, column 1 is already 1.** Eliminate below it.

$R_2 \leftarrow R_2-2R_1$: row 2 becomes $(2-2,\;-1-2,\;1-2,\;3-12) = (0,-3,-1,-9)$.

$R_3 \leftarrow R_3-R_1$: row 3 becomes $(1-1,\;2-1,\;-1-1,\;2-6) = (0,1,-2,-4)$.

$$\left[\begin{array}{ccc|c}1&1&1&6\\0&-3&-1&-9\\0&1&-2&-4\end{array}\right]$$

**Step 2: use row 3 to eliminate in column 2, then swap.** It is convenient to swap $R_2$ and $R_3$ first so the pivot is $1$ (this is a row swap, so the *determinant* would change sign, but the solution set does not change):

$$\left[\begin{array}{ccc|c}1&1&1&6\\0&1&-2&-4\\0&-3&-1&-9\end{array}\right]$$

$R_3 \leftarrow R_3+3R_2$: $(0,\;-3+3,\;-1-6,\;-9-12) = (0,0,-7,-21)$.

$$\left[\begin{array}{ccc|c}1&1&1&6\\0&1&-2&-4\\0&0&-7&-21\end{array}\right]$$

This is REF. There are three pivots (columns 1, 2, 3), all variables are pivot variables, no free variables.

**Step 3: back substitution.** The last row says $-7z=-21$, so $z=3$. The second row says $y-2z=-4$, so $y = -4+2(3)=2$. The first row says $x+y+z=6$, so $x=6-2-3=1$.

**Solution: $(x,y,z)=(1,2,3)$.** Check in the original equations: $1+2+3=6$ ✓; $2-2+3=3$ ✓; $1+4-3=2$ ✓. $\;\blacksquare$

**Notice the shape of the work.** Each elimination step is one multiplication and one subtraction per entry. Write every intermediate row down. Most exam errors are arithmetic slips from doing two steps at once.

**Example 6.2 (a system with infinitely many solutions).** Solve $x+y+z=3$, $2x+2y+2z=6$.

The augmented matrix is

$$\left[\begin{array}{ccc|c}1&1&1&3\\2&2&2&6\end{array}\right] \xrightarrow{R_2-2R_1} \left[\begin{array}{ccc|c}1&1&1&3\\0&0&0&0\end{array}\right].$$

The second row is $0=0$: it carries no information and is discarded. There is one pivot (column 1) and two free variables $y,z$. Set $y=s$, $z=t$ (free parameters):

$$x = 3-s-t.$$

The solution set is

$$\begin{bmatrix}x\\y\\z\end{bmatrix} = \begin{bmatrix}3\\0\\0\end{bmatrix} + s\begin{bmatrix}-1\\1\\0\end{bmatrix} + t\begin{bmatrix}-1\\0\\1\end{bmatrix}, \qquad s,t\in\mathbb{R}.$$

Geometrically: a plane. Two free parameters, two dimensions of solutions. $\;\blacksquare$

**Example 6.3 (inconsistent).** Solve $x+y=2$, $2x+2y=5$.

$$\left[\begin{array}{cc|c}1&1&2\\2&2&5\end{array}\right] \xrightarrow{R_2-2R_1} \left[\begin{array}{cc|c}1&1&2\\0&0&1\end{array}\right].$$

The last row reads $0=1$: impossible. **No solution.** In geometric language, the lines $x+y=2$ and $2x+2y=5$ are parallel (same slope) but distinct (different intercepts). $\;\blacksquare$

**The rule for reading the answer off an augmented matrix.** After elimination:

- A row of the form $[0\;0\;\cdots\;0\mid c]$ with $c\neq0$ means **inconsistent** (no solution). Stop.
- Otherwise the system is **consistent**.
- If every column of $A$ has a pivot, the solution is **unique**.
- If some column of $A$ has no pivot (a free variable), there are **infinitely many** solutions, one dimension per free variable.

That single table answers almost every GATE question on this topic, and Part 7 will justify it with rank.

### 6.6 Reduced row echelon form (RREF)

**Definition.** A matrix is in **RREF** when:

1. It is in REF.
2. Every pivot equals $1$.
3. Every pivot is the *only* non-zero entry in its column.

RREF is unique: each matrix has exactly one RREF, no matter which row operations you use. That is why it is useful for comparing matrices and for reading off solutions without back substitution.

**Example 6.4.** Reduce $\begin{bmatrix}1&2&3\\2&4&7\end{bmatrix}$ to RREF.

$R_2 \leftarrow R_2-2R_1$: row 2 becomes $(0,0,1)$.

$$\begin{bmatrix}1&2&3\\0&0&1\end{bmatrix}$$

Now clear **above** the pivot in row 2: $R_1 \leftarrow R_1-3R_2$: row 1 becomes $(1,2,0)$.

$$\begin{bmatrix}1&2&0\\0&0&1\end{bmatrix}$$

This is RREF. Pivot columns are 1 and 3; column 2 is free. If this were an augmented matrix for a homogeneous system, we would read $x_1+2x_2=0$ and $x_3=0$, so the solution set is $x_1=-2x_2$, $x_3=0$, a line. $\;\blacksquare$

**Gauss-Jordan elimination** means continuing past REF all the way to RREF, which removes the need for back substitution:

$$\text{RREF: } x_1 = \text{(number)},\; x_2 = \text{(number)},\; \ldots$$

For an exam, REF plus back substitution is usually faster by hand. For reasoning about free variables and null spaces, RREF is clearer.

### 6.7 F. Worked examples of the classification

**Example 6.5 (GATE-level: parameter in the coefficient).** For which $k$ does the system $kx+y=1$, $x+ky=1$ have (a) a unique solution, (b) no solution, (c) infinitely many?

The coefficient matrix is $\begin{bmatrix}k&1\\1&k\end{bmatrix}$ with $\det = k^2-1=(k-1)(k+1)$.

- **$k\neq\pm1$:** $\det\neq0$, so the matrix is invertible and the solution is unique.
- **$k=1$:** the equations are both $x+y=1$. One independent equation, one free variable: **infinitely many** solutions $(x,y)=(1-t,t)$.
- **$k=-1$:** the equations are $-x+y=1$ and $x-y=1$. Adding gives $0=2$: **no solution**.

Note how the singular cases split into two different behaviours. "Determinant zero" does **not** by itself distinguish them; you must look at the augmented matrix. $\;\blacksquare$

**Example 6.6 (homogeneous systems).** For which $k$ does $\begin{bmatrix}1&k\\k&4\end{bmatrix}\begin{bmatrix}x\\y\end{bmatrix}=0$ have a non-trivial solution?

A homogeneous system always has $x=0$. A **non-trivial** solution (some unknown non-zero) exists exactly when the system has a free variable, which for a square matrix means $\det=0$:

$$4-k^2=0 \;\Rightarrow\; k=\pm2.$$

At $k=2$: $\begin{bmatrix}1&2\\2&4\end{bmatrix}$ has row 2 $=2\times$ row 1, so $x+2y=0$ and the solutions are $t(-2,1)$. $\;\blacksquare$

**Example 6.7 (over-determined, no solution).** Three equations in two unknowns: $x+y=1$, $x-y=3$, $2x=5$.

First two give $x=2, y=-1$. The third needs $x=2.5$. Contradiction: inconsistent. This is the typical situation when a model is over-specified; least squares (Part 11) is the tool that finds the best approximate answer instead. $\;\blacksquare$

### 6.8 G. Common mistakes

1. **Changing the augmented column.** Row operations must be applied to *all* columns, including the right-hand side. A common error is to update only the coefficient part.
2. **Scaling a row by zero.** This destroys information.
3. **Forgetting to swap when the pivot is zero.** If the pivot position holds 0, swap with a lower row. Only if the whole column below is zero do you move to the next column.
4. **Stopping at REF and reporting the answer without back substitution.** REF is not the solution.
5. **Reading "0 = 0" as a solution.** It is an identity: that row carries no information. It means a free variable exists, not that the system is inconsistent.
6. **Reading "0 = 1" as "no unknowns".** It means no solution.
7. **Concluding "infinitely many" from a zero determinant.** You must check consistency first.
8. **Adding equations that were already used.** Use one pivot row at a time; using a row you already modified leads to circular results.

### 6.9 Practice: systems (Q47–Q53)

**Q47.** Solve by Gaussian elimination: $x+y+z=6$, $2x-y+z=3$, $x+2y-z=2$.

**Q48.** Show that $x+y=2$, $2x+2y=5$ is inconsistent.

**Q49.** Solve $x+y+z=3$, $2x+2y+2z=6$ and describe the solution set geometrically.

**Q50.** Reduce $\begin{bmatrix}1&2&3\\2&4&7\end{bmatrix}$ to reduced row echelon form and identify the pivot columns.

**Q51.** Find all $k$ for which $x+ky=0$, $kx+4y=0$ has a non-trivial solution.

**Q52.** For the system $kx+y=1$, $x+ky=1$, determine the values of $k$ giving a unique solution, no solution, and infinitely many solutions. **[GATE-style]**

**Q53.** Three planes in $\mathbb{R}^3$ give a consistent system whose coefficient matrix has rank 2. Describe the solution set geometrically.

*Solutions for Q47–Q53 are in Part 15.*

---

## Part 7 — Rank and Nullity: How Much Information a Matrix Carries

### 7.1 A. Introduction: the idea of "effective size"

A $100\times100$ matrix looks big, but it may carry very little information: if every row is a copy of the first, it is really one row wearing 100 costumes. **Rank** is the number that counts the *genuinely independent* rows or columns. It is the effective size of the matrix.

**Where it is used.** Rank decides whether a system has a unique solution; it decides how much a model can learn; in SVD (Part 10) it is read off the singular values; in statistics, the rank of the design matrix decides whether regression coefficients are identifiable; in image compression, a low-rank approximation is exactly a compressed image.

**B. Prerequisites.** Span, independence, basis and dimension (Part 2), and row echelon form (Part 6).

### 7.2 D. Definitions

**Column space.** The **column space** of $A$ (written $\mathcal{C}(A)$ or $\operatorname{col}(A)$) is the span of its columns. It is the set of all possible outputs $Ax$. Its dimension is the **column rank**.

**Row space.** The span of the rows, with dimension the **row rank**.

**Rank.** $\operatorname{rank}(A)$ is the dimension of the column space.

**Null space (kernel).** The **null space** is the set of all solutions of $Ax=0$:

$$\mathcal{N}(A) = \{x : Ax = 0\}.$$

It is always a subspace (prove it: $A0=0$; if $Ax=0$ and $Ay=0$ then $A(x+y)=0$; if $Ax=0$ then $A(cx)=c\,Ax=0$). Its dimension is the **nullity**:

$$\operatorname{nullity}(A) = \dim\mathcal{N}(A).$$

**The rank theorem you must memorise.**

> **Row rank equals column rank.** For every matrix, the number of independent rows equals the number of independent columns. That common number is the rank. This is why "rank" needs no adjective.

**Why this is true (the short argument).** Row reduction by elementary operations does not change the row space (operations 1 and 3 do not; operation 2 just rescales a row within its own span). After reduction to RREF, the non-zero rows are clearly independent, so the row rank equals the number of pivots. The pivot columns of the RREF, read back in the original matrix, are independent, and every other column is a combination of them, so the column rank also equals the number of pivots. Both equal the pivot count.

**Practical consequence.** To find rank, row-reduce and count non-zero rows (equivalently, count pivots). You never need to compute a column rank separately.

### 7.3 E. Rank-nullity theorem

For an $m\times n$ matrix $A$:

$$\boxed{\operatorname{rank}(A) + \operatorname{nullity}(A) = n}$$

where $n$ is the number of **columns** (the number of unknowns).

**Why.** In RREF there are $n$ columns. Each pivot column corresponds to a basic (pivot) variable; each non-pivot column corresponds to a free variable. So

$$\#\text{pivot columns} + \#\text{free columns} = n,$$

and $\#$pivots $=\operatorname{rank}$, $\#$free $=\operatorname{nullity}$. The theorem is just a careful count.

**Read it as a conservation law.** The domain has $n$ dimensions. Each dimension either survives into the output (contributing to the rank) or is crushed to zero (contributing to the null space). None is lost, none is created. A matrix that crushes two directions has rank $n-2$.

**Check with an example.** $A=\begin{bmatrix}1&2&3\\2&4&6\end{bmatrix}$ is $2\times3$ ($n=3$). Row 2 is twice row 1, so there is 1 pivot: rank 1. Then nullity $=3-1=2$. The null space is a plane in $\mathbb{R}^3$.

**Important:** the theorem involves $n$, the number of columns. A frequent exam trap uses an $m\times n$ matrix and tests whether you use $m$ by mistake.

### 7.4 F. Finding the null space, with every step

**Example 7.1 (full working).** Find the rank, nullity and a basis of the null space of

$$A=\begin{bmatrix}1&2&3\\2&4&6\end{bmatrix}.$$

**Step 1: row reduce.** $R_2\leftarrow R_2-2R_1$ gives $(0,0,0)$.

$$\begin{bmatrix}1&2&3\\0&0&0\end{bmatrix}$$

**Step 2: count pivots.** One pivot, in column 1. So $\operatorname{rank}=1$.

**Step 3: rank-nullity.** $n=3$, so nullity $=3-1=2$.

**Step 4: write the equations and solve for the pivot variable.** Only one equation remains:

$$x_1+2x_2+3x_3=0 \;\Rightarrow\; x_1 = -2x_2-3x_3.$$

**Step 5: set each free variable to 1 in turn.** Free variables are $x_2,x_3$.

- $x_2=1, x_3=0$: $x_1=-2$, giving $v_1=(-2,1,0)$.
- $x_2=0, x_3=1$: $x_1=-3$, giving $v_2=(-3,0,1)$.

**Step 6: check and conclude.** $Av_1 = (1(-2)+2(1)+3(0),\; 2(-2)+4(1)+6(0)) = (0,0)$ ✓. Similarly $Av_2=0$. These two are independent (they are not multiples), so

$$\mathcal{N}(A)=\operatorname{span}\{(-2,1,0),\,(-3,0,1)\}, \qquad \operatorname{nullity}=2. \;\blacksquare$$

**The general recipe for a null-space basis.**

```
1. Row-reduce A (RREF is easiest).
2. Identify free columns.
3. For each free column j: set that free variable to 1,
   set all other free variables to 0, and solve for the pivot variables.
4. The resulting vectors are a basis of the null space.
```

Because step 3 uses one free variable at a time, the resulting vectors are automatically independent, and there are exactly (nullity) of them. That is why the recipe always produces a basis.

### 7.5 G. Rank and the solution set of $Ax=b$

The **Rouché-Capelli theorem** (also called the Kronecker-Capelli theorem) states the complete classification:

| Condition | Conclusion |
|---|---|
| $\operatorname{rank}(A) < \operatorname{rank}([A\mid b])$ | **Inconsistent**: no solution |
| $\operatorname{rank}(A) = \operatorname{rank}([A\mid b]) = n$ | **Unique** solution |
| $\operatorname{rank}(A) = \operatorname{rank}([A\mid b]) < n$ | **Infinitely many**, with $n-\operatorname{rank}$ free parameters |

**Why the first line works.** $b$ is in the column space of $A$ exactly when $Ax=b$ has a solution. Adding $b$ as a column increases the rank only if $b$ is *not* already in the column space. So "rank increases" means "$b$ is unreachable".

**Why the third line works.** If the system is consistent, pick one particular solution $x_p$. Every other solution is $x_p + x_h$ where $x_h\in\mathcal{N}(A)$, because $A(x_p+x_h)=b+0=b$. The null space has dimension $n-\operatorname{rank}$, so the solution set is a copy of the null space shifted away from the origin — a point, a line, a plane, and so on.

```
   solution set of Ax = b  =  (one particular solution)  +  null space

        *  x_p
         \
          \        +   -------------------  =   -------------------
           x_p            plane through 0        plane through x_p
```

This is why the solution set of an inconsistent-looking "almost parallel" system is described as "parallel to the null space".

**Example 7.2.** Classify $x+y+z=1$, $2x+2y+2z=2$.

Augmented matrix row 2 is exactly twice row 1, so both ranks are 1, $n=3$, and $1<3$: infinitely many solutions with $3-1=2$ parameters. Geometrically the two equations describe the same plane. $\;\blacksquare$

**Example 7.3.** Classify $x+y+z=1$, $2x+2y+2z=3$.

After $R_2-2R_1$, the second row reads $[0\;0\;0\mid1]$: rank $A=1$, rank $[A\mid b]=2$. Inconsistent. Two parallel planes. $\;\blacksquare$

### 7.6 Useful rank facts for exams

For matrices of compatible shapes:

1. $\operatorname{rank}(A)\le\min(m,n)$: you cannot have more independent rows than rows.
2. $\operatorname{rank}(A^\top)=\operatorname{rank}(A)$ (row rank equals column rank).
3. $\operatorname{rank}(AB)\le\min(\operatorname{rank}A,\operatorname{rank}B)$. Multiplying can only lose information.
4. $\operatorname{rank}(A+B)\le\operatorname{rank}(A)+\operatorname{rank}(B)$.
5. If $A$ is $n\times n$, then $\operatorname{rank}(A)=n \Leftrightarrow \det A\neq0 \Leftrightarrow A$ invertible.
6. $\operatorname{rank}(A)=\operatorname{rank}(A^\top A)=\operatorname{rank}(AA^\top)$ for real matrices. (This is why the normal equations in least squares never lose rank.)
7. A projection matrix has $\operatorname{rank}=\operatorname{tr}=$ dimension of its target subspace.
8. Rank equals the number of non-zero singular values (Part 10), and the number of non-zero eigenvalues counted with algebraic multiplicity is *not* the rank in general — but the number of non-zero eigenvalues counted **with multiplicity** does equal the rank for diagonalisable matrices. For a general matrix the safe statement is $\operatorname{rank}\ge$ number of non-zero eigenvalues.

**Example 7.4.** $A=\begin{bmatrix}0&1\\0&0\end{bmatrix}$ has rank 1 but both eigenvalues 0. So "rank = number of non-zero eigenvalues" is false in general. This is a standard trap. $\;\blacksquare$

### 7.7 H. Common mistakes

1. **Using $m$ instead of $n$ in rank-nullity.** Nullity counts free variables, which come from columns.
2. **Saying rank is the number of non-zero entries.** Rank counts independent rows, not non-zero numbers.
3. **Assuming $\operatorname{rank}(A+B)=\operatorname{rank}A+\operatorname{rank}B$.** False: $A=I$, $B=-I$ gives rank 0 from two rank-2 matrices.
4. **Assuming $\operatorname{rank}(AB)=\operatorname{rank}(BA)$.** They can differ, and $BA$ may not even exist.
5. **Thinking a null space can be empty.** It always contains 0, so it is never empty; its *dimension* may be 0.
6. **Confusing "nullity 0" with "no solution".** Nullity 0 means the homogeneous system has only the zero solution, i.e. the columns are independent. It says nothing about $Ax=b$ for $b\neq0$.

### 7.8 Practice: rank and nullity (Q54–Q58)

**Q54.** Find the rank of $\begin{bmatrix}1&2&3\\2&4&6\\1&1&1\end{bmatrix}$.

**Q55.** A $3\times5$ matrix has rank 2. Find its nullity and the dimension of its column space.

**Q56.** Find a basis for the null space of $\begin{bmatrix}1&2&3\\2&4&6\end{bmatrix}$ and state its nullity.

**Q57.** A $4\times4$ matrix has $\det=0$ and rank 3. What is its nullity, and what does the solution set of $Ax=0$ look like?

**Q58.** A system has 3 unknowns, $\operatorname{rank}(A)=\operatorname{rank}([A\mid b])=2$. How many solutions are there, and with how many free parameters? **[GATE-style]**

*Solutions for Q54–Q58 are in Part 15.*

---

## Part 8 — Eigenvalues and Eigenvectors: The Directions That Do Not Turn

### 8.1 A. Introduction: the question that creates eigenvalues

Apply a matrix $A$ to a vector $x$ and the vector usually both changes length and rotates. But for certain special vectors, the rotation part vanishes: the output points along exactly the same line as the input. Only the length changes.

$$Ax = \lambda x.$$

Such an $x$ is an **eigenvector**, and $\lambda$ (the factor by which it is stretched) is its **eigenvalue**. The word is German: *eigen* means "own" or "characteristic". An eigenvector is a direction the matrix treats as its own; along that direction the matrix degenerates into simple multiplication.

**Why this is the most useful idea in applied linear algebra.**

- It reveals what a transformation *really does*: rotate, stretch, or collapse. In the eigen-directions, a complicated matrix becomes a plain scaling.
- It powers PCA: the eigenvectors of a covariance matrix are the directions of maximum variance.
- It gives stability: a system $x_{t+1}=Ax_t$ explodes along eigenvectors with $|\lambda|>1$ and decays along those with $|\lambda|<1$.
- It explains invertibility, rank, determinants, and positive definiteness (Part 9).

**B. Prerequisites.** Matrix-vector multiplication, determinants (Part 5), and solving quadratics (Section 0.6e).

### 8.2 C. Geometric intuition before any algebra

Take $A=\begin{bmatrix}2&0\\0&3\end{bmatrix}$. It doubles every $x$-coordinate and triples every $y$-coordinate.

- $x=(1,0)\mapsto(2,0)=2\cdot(1,0)$: same direction, stretched by 2. Eigenvalue 2, eigenvector $(1,0)$.
- $x=(0,1)\mapsto(0,3)=3\cdot(0,1)$: same direction, stretched by 3. Eigenvalue 3, eigenvector $(0,1)$.
- $x=(1,1)\mapsto(2,3)$, which is *not* a multiple of $(1,1)$: not an eigenvector.

Now take a rotation by $90^\circ$: $R=\begin{bmatrix}0&-1\\1&0\end{bmatrix}$. Every non-zero vector turns by $90^\circ$, so *no real vector* keeps its direction. A rotation has **no real eigenvectors** (its eigenvalues are $\pm i$). This shows eigenvalues are a property of the *transformation*, not of any particular coordinate grid.

```
 Eigen-directions of a diagonal matrix:      A general matrix:

      ^ y                                          ^
      |   / eigenvector (1,1) of a shear           |  / output not parallel
      |  /                                         | /
      +-/-----------> x                            +/-----------> x
       /                                           /
```

**The picture to keep:** an eigenvector is a line through the origin that the matrix maps to itself. The eigenvalue says how it stretches that line (negative $\lambda$: it also reverses it; $|\lambda|<1$: it shrinks it; $\lambda=0$: it crushes it to the origin).

### 8.3 D. Formal definitions

Let $A$ be $n\times n$. A non-zero vector $v\in\mathbb{R}^n$ is an **eigenvector** with **eigenvalue** $\lambda$ if

$$Av = \lambda v.$$

Two conditions are part of the definition and are frequently forgotten:

1. $v\neq 0$. (The zero vector satisfies $A0=\lambda0$ for every $\lambda$, so it would make eigenvalues meaningless.)
2. $A$ must be square. Rectangular matrices have **singular values** instead (Part 10), not eigenvalues.

**Rewriting the equation.** Bring everything to one side:

$$Av-\lambda v = 0 \;\Rightarrow\; (A-\lambda I)v = 0.$$

Note that $\lambda v = \lambda I v$: you cannot subtract a scalar from a matrix, so you insert $I$.

The equation $(A-\lambda I)v=0$ is a **homogeneous system**. By Part 6, it has a **non-zero** solution exactly when the coefficient matrix is **singular**:

$$\det(A-\lambda I) = 0.$$

This is the **characteristic equation**. Its left side, expanded, is a polynomial in $\lambda$ of degree $n$, called the **characteristic polynomial**.

### 8.4 E. How to find eigenvalues and eigenvectors

**The three-step method.**

```
1. Form A - lambda*I  (subtract lambda from each diagonal entry).
2. Solve det(A - lambda*I) = 0  ->  characteristic polynomial  ->  eigenvalues.
3. For each eigenvalue, solve (A - lambda*I)v = 0 by row reduction
   ->  a basis of eigenvectors for that eigenvalue.
```

**Useful checks along the way.**

$$\text{sum of eigenvalues} = \operatorname{tr}(A), \qquad \text{product of eigenvalues} = \det(A).$$

For a $2\times2$ matrix these two facts let you *factor* the characteristic polynomial almost instantly, and they catch arithmetic errors.

**Example 8.1 (basic, diagonal).** $A=\begin{bmatrix}2&0\\0&3\end{bmatrix}$. Then $A-\lambda I=\begin{bmatrix}2-\lambda&0\\0&3-\lambda\end{bmatrix}$ and

$$\det = (2-\lambda)(3-\lambda)=0 \;\Rightarrow\; \lambda=2 \text{ or } \lambda=3.$$

Check: trace $=5=2+3$ ✓, determinant $=6=2\cdot3$ ✓.

Eigenvectors: for $\lambda=2$, $\begin{bmatrix}0&0\\0&1\end{bmatrix}v=0$ gives $v_2=0$, so $v=(t,0)=t(1,0)$. For $\lambda=3$: $\begin{bmatrix}-1&0\\0&0\end{bmatrix}v=0$ gives $v_1=0$, so $v=t(0,1)$. $\;\blacksquare$

**Example 8.2 (the standard $2\times2$).** Find the eigenvalues and eigenvectors of $A=\begin{bmatrix}4&1\\2&3\end{bmatrix}$.

**Step 1: form the characteristic matrix.**

$$A-\lambda I = \begin{bmatrix}4-\lambda&1\\2&3-\lambda\end{bmatrix}.$$

**Step 2: determinant.**

$$\det = (4-\lambda)(3-\lambda) - 1\cdot2 = 12-4\lambda-3\lambda+\lambda^2-2 = \lambda^2-7\lambda+10.$$

**Step 3: solve.** $\lambda^2-7\lambda+10=(\lambda-5)(\lambda-2)=0$, so $\lambda=5$ or $\lambda=2$. Two numbers that add to 7 (the trace) and multiply to 10 (the determinant) — visible immediately.

**Step 4: eigenvectors for $\lambda=5$.**

$$A-5I = \begin{bmatrix}-1&1\\2&-2\end{bmatrix}.$$

Row reduce: $R_2\leftarrow R_2+2R_1$ gives $(0,0)$. So only $-v_1+v_2=0$ remains, i.e. $v_1=v_2$. Taking $v_1=1$: $v=(1,1)$.

**Step 5: eigenvectors for $\lambda=2$.**

$$A-2I = \begin{bmatrix}2&1\\2&1\end{bmatrix}.$$

$R_2\leftarrow R_2-R_1$ gives $(0,0)$, so $2v_1+v_2=0$, i.e. $v_2=-2v_1$. Taking $v_1=1$: $v=(1,-2)$.

**Step 6: verify both.**

$$A\begin{bmatrix}1\\1\end{bmatrix} = \begin{bmatrix}4+1\\2+3\end{bmatrix}=\begin{bmatrix}5\\5\end{bmatrix}=5\begin{bmatrix}1\\1\end{bmatrix}\;\checkmark \qquad A\begin{bmatrix}1\\-2\end{bmatrix}=\begin{bmatrix}4-2\\2-6\end{bmatrix}=\begin{bmatrix}2\\-4\end{bmatrix}=2\begin{bmatrix}1\\-2\end{bmatrix}\;\checkmark$$

Checks: trace $7=5+2$ ✓, determinant $10=5\cdot2$ ✓. $\;\blacksquare$

**Example 8.3 (eigenvalues from a triangular matrix).** $A=\begin{bmatrix}3&7&1\\0&-2&5\\0&0&4\end{bmatrix}$.

$A-\lambda I$ is also triangular, and the determinant of a triangular matrix is the product of its diagonal entries:

$$\det(A-\lambda I) = (3-\lambda)(-2-\lambda)(4-\lambda)=0 \;\Rightarrow\; \lambda=3,-2,4.$$

No calculation needed. **The eigenvalues of a triangular matrix are its diagonal entries.** This single fact saves minutes in exams. $\;\blacksquare$

**Example 8.4 (a $3\times3$ with a repeated eigenvalue).** $A=\begin{bmatrix}2&1&0\\0&2&0\\0&0&3\end{bmatrix}$.

Triangular, so eigenvalues are the diagonal: $\lambda=2,2,3$. Now find eigenvectors.

For $\lambda=2$:

$$A-2I=\begin{bmatrix}0&1&0\\0&0&0\\0&0&1\end{bmatrix}.$$

Row 1 says $v_2=0$; row 3 says $v_3=0$; $v_1$ is free. So $v=t(1,0,0)$: only **one** independent eigenvector, even though the eigenvalue 2 appears **twice** as a root.

For $\lambda=3$:

$$A-3I=\begin{bmatrix}-1&1&0\\0&-1&0\\0&0&0\end{bmatrix}.$$

Row 1: $-v_1+v_2=0$. Row 2: $-v_2=0$, so $v_2=0$ and then $v_1=0$. $v_3$ is free: $v=t(0,0,1)$.

So there are only 2 independent eigenvectors for a $3\times3$ matrix: $A$ is **not diagonalisable**. $\;\blacksquare$

### 8.5 Algebraic and geometric multiplicity

**Definitions.** For an eigenvalue $\lambda$:

- **Algebraic multiplicity** $=$ the number of times $(\lambda-\lambda_0)$ appears as a factor of the characteristic polynomial.
- **Geometric multiplicity** $=$ the dimension of the eigenspace $\mathcal{N}(A-\lambda_0 I)$, i.e. the number of independent eigenvectors for that eigenvalue.

**The rule.**

$$1 \le \text{geometric multiplicity} \le \text{algebraic multiplicity}.$$

Always at least 1 (an eigenvalue by definition has an eigenvector) and never more than the algebraic count.

**Consequence.** A matrix is **diagonalisable** (can be written $A=PDP^{-1}$ with $D$ diagonal) exactly when, for every eigenvalue, geometric $=$ algebraic. Equivalently: when the eigenvectors together form a basis of $\mathbb{R}^n$.

Two easy special cases:

- **$n$ distinct eigenvalues:** automatically diagonalisable, because each contributes at least one independent eigenvector and $n$ independent vectors form a basis.
- **Symmetric matrix:** always diagonalisable, and moreover by an **orthogonal** matrix. This is the **spectral theorem**: $A=Q\Lambda Q^\top$ with $Q$ orthogonal and $\Lambda$ diagonal.

**Example 8.5.** In Example 8.4: for $\lambda=2$, algebraic $=2$ but geometric $=1$, so not diagonalisable. In Example 8.2: $\lambda=5,2$ distinct, so diagonalisable.

### 8.6 F. Properties of eigenvalues

| # | Situation | Eigenvalues |
|---|---|---|
| 1 | $A$ is triangular or diagonal | the diagonal entries |
| 2 | $A^k$ | $\lambda_i^k$ |
| 3 | $A^{-1}$ (if invertible) | $1/\lambda_i$ |
| 4 | $cA$ | $c\lambda_i$ |
| 5 | $A+cI$ | $\lambda_i+c$ |
| 6 | $A^\top$ | same as $A$ |
| 7 | $A$ idempotent | each $\lambda\in\{0,1\}$ |
| 8 | $A$ nilpotent | all $\lambda=0$ |
| 9 | $A$ orthogonal | $|\lambda|=1$ |
| 10 | $A$ projection | $\lambda\in\{0,1\}$ |
| 11 | $A$ symmetric | all $\lambda$ real; eigenvectors for distinct $\lambda$ are orthogonal |
| 12 | $A$ skew-symmetric | $\lambda$ purely imaginary or zero |

Plus the two master identities:

$$\sum_i \lambda_i = \operatorname{tr}(A), \qquad \prod_i \lambda_i = \det(A).$$

**Why property 2 holds.** If $Av=\lambda v$, then $A^2v = A(\lambda v) = \lambda Av = \lambda^2 v$. Induction gives $A^kv=\lambda^kv$: the *same* eigenvector, with the eigenvalue raised to the power.

**Why property 3 holds.** $Av=\lambda v$ with $\lambda\neq0$ (because $A$ is invertible, so no eigenvalue is 0). Apply $A^{-1}$: $v = \lambda A^{-1}v$, so $A^{-1}v = (1/\lambda)v$.

**Why property 5 holds.** $(A+cI)v = Av+cv = (\lambda+c)v$. The *eigenvectors do not change*; only the eigenvalues shift. This is exactly why shifting a matrix by $\lambda I$ makes it singular at an eigenvalue.

**Why eigenvectors for distinct eigenvalues are independent (the 2-vector case).** Suppose $\lambda_1\neq\lambda_2$ with $Av_1=\lambda_1v_1$, $Av_2=\lambda_2v_2$, and suppose $c_1v_1+c_2v_2=0$. Apply $A$:

$$c_1\lambda_1v_1+c_2\lambda_2v_2=0.$$

Multiply the first equation by $\lambda_1$: $c_1\lambda_1v_1+c_2\lambda_1v_2=0$. Subtract:

$$c_2(\lambda_2-\lambda_1)v_2=0.$$

Since $\lambda_2\neq\lambda_1$ and $v_2\neq0$, we get $c_2=0$, and then $c_1=0$. So they are independent. The general case is the same argument with more terms.

### 8.7 Diagonalisation

**Definition.** $A$ is **diagonalisable** if there exists an invertible $P$ and a diagonal $D$ with

$$A = PDP^{-1}, \qquad\text{equivalently}\qquad D=P^{-1}AP.$$

The columns of $P$ are the eigenvectors and the diagonal entries of $D$ are the matching eigenvalues.

**Why it works.** Write $P=[v_1\;\cdots\;v_n]$ and $D=\operatorname{diag}(\lambda_1,\ldots,\lambda_n)$. Then $AP = [Av_1\;\cdots\;Av_n] = [\lambda_1v_1\;\cdots\;\lambda_nv_n] = PD$.

**Why it is useful.** Powers become trivial:

$$A^k = PD^kP^{-1}, \qquad D^k=\operatorname{diag}(\lambda_1^k,\ldots,\lambda_n^k).$$

Computing $A^{100}$ directly needs 99 matrix products; with diagonalisation it needs two cheap diagonal powers and two multiplications.

**Geometric meaning.** $P^{-1}$ changes coordinates into the eigenvector basis, $D$ does the stretching, and $P$ returns to ordinary coordinates. Diagonalisation is "choose the grid in which the transformation is just stretching".

**Example 8.6 (fully worked diagonalisation).** Diagonalise $A=\begin{bmatrix}4&1\\2&3\end{bmatrix}$ from Example 8.2.

Eigenvectors: $v_1=(1,1)$ for $\lambda=5$ and $v_2=(1,-2)$ for $\lambda=2$. So

$$P=\begin{bmatrix}1&1\\1&-2\end{bmatrix}, \qquad D=\begin{bmatrix}5&0\\0&2\end{bmatrix}.$$

**Step 1: $\det P = 1(-2)-1(1)=-3\neq0$**, so $P$ is invertible.

**Step 2: $P^{-1}=\frac{1}{-3}\begin{bmatrix}-2&-1\\-1&1\end{bmatrix} = \frac13\begin{bmatrix}2&1\\1&-1\end{bmatrix}$.**

**Step 3: verify $AP=PD$.**

$$AP=\begin{bmatrix}4(1)+1(1) & 4(1)+1(-2)\\ 2(1)+3(1) & 2(1)+3(-2)\end{bmatrix}=\begin{bmatrix}5&2\\5&-4\end{bmatrix}, \qquad PD=\begin{bmatrix}5&2\\5&-4\end{bmatrix}\;\checkmark$$

$\;\blacksquare$

**Example 8.7 (spectral decomposition of a symmetric matrix).** For $A=\begin{bmatrix}2&1\\1&2\end{bmatrix}$:

$$\det(A-\lambda I) = (2-\lambda)^2-1 = \lambda^2-4\lambda+3 = (\lambda-3)(\lambda-1),$$

so $\lambda=3,1$. Eigenvectors: for $\lambda=3$, $\begin{bmatrix}-1&1\\1&-1\end{bmatrix}\Rightarrow v=(1,1)$; for $\lambda=1$, $\begin{bmatrix}1&1\\1&1\end{bmatrix}\Rightarrow v=(1,-1)$.

Note $(1,1)\cdot(1,-1)=0$: eigenvectors of a symmetric matrix for distinct eigenvalues are orthogonal, as the spectral theorem promises.

Normalise to unit length (divide by $\sqrt2$) and write the spectral decomposition:

$$A = 3\,u_1u_1^\top + 1\,u_2u_2^\top, \qquad u_1=\tfrac{1}{\sqrt2}\begin{bmatrix}1\\1\end{bmatrix},\; u_2=\tfrac{1}{\sqrt2}\begin{bmatrix}1\\-1\end{bmatrix}.$$

Check: $3\cdot\frac12\begin{bmatrix}1&1\\1&1\end{bmatrix} + 1\cdot\frac12\begin{bmatrix}1&-1\\-1&1\end{bmatrix} = \begin{bmatrix}1.5+0.5 & 1.5-0.5\\ 1.5-0.5 & 1.5+0.5\end{bmatrix}=\begin{bmatrix}2&1\\1&2\end{bmatrix}$ ✓.

This is the form used in PCA: each term is "an eigenvalue times a rank-one projection onto its eigen-direction". $\;\blacksquare$

**What to do if the matrix has complex eigenvalues.** A rotation has eigenvalues $a\pm bi$. Over $\mathbb{R}$ it is not diagonalisable, but it is still diagonalisable over $\mathbb{C}$. GATE occasionally asks for eigenvalues of a real matrix with a negative discriminant; the answer is a *pair of complex conjugates*, and the trace and determinant checks still work.

### 8.8 G. Common mistakes

1. **Calling the zero vector an eigenvector.** $A0=\lambda0$ for every $\lambda$, so a zero vector has no eigenvalue, and including it would make every $\lambda$ an eigenvalue.
2. **Forgetting to insert $I$.** $(A-\lambda)$ is undefined for a matrix $A$ and scalar $\lambda$. Write $A-\lambda I$.
3. **Computing $\det(A)-\lambda$ instead of $\det(A-\lambda I)$.** The first is a number minus a scalar, not a polynomial; the second is the characteristic determinant. For a $2\times2$ matrix $\begin{bmatrix}a&b\\c&d\end{bmatrix}$, the polynomial is $(a-\lambda)(d-\lambda)-bc = \lambda^2-(a+d)\lambda+(ad-bc)$.
4. **Scaling eigenvectors wrong.** Any non-zero multiple of an eigenvector is an eigenvector (the eigenspace is a whole line, or flat). Reporting $(2,2)$ instead of $(1,1)$ is fine; reporting $(1,1,1)$ is not.
5. **Assuming every matrix is diagonalisable.** See Example 8.4. Check multiplicities.
6. **Assuming eigenvectors for different eigenvalues are orthogonal for a non-symmetric matrix.** They are independent, but not necessarily orthogonal. Only symmetric (and more generally normal) matrices give orthogonality.
7. **Assuming rank equals the number of non-zero eigenvalues.** False for non-diagonalisable matrices (Example 7.4).
8. **For a triangular matrix, expanding the determinant by hand.** Read the diagonal instead.

### 8.9 Practice: eigenvalues (Q59–Q65)

**Q59.** Find the eigenvalues and a basis of eigenvectors of $A=\begin{bmatrix}4&1\\2&3\end{bmatrix}$, and verify with the trace and determinant.

**Q60.** Find the eigenvalues and eigenvectors of $\begin{bmatrix}0&1\\-2&-3\end{bmatrix}$.

**Q61.** For $A=\begin{bmatrix}2&1&0\\0&2&0\\0&0&3\end{bmatrix}$, find all eigenvalues, the geometric multiplicity of $\lambda=2$, and decide whether $A$ is diagonalisable. **[GATE-style]**

**Q62.** A $3\times3$ matrix has eigenvalues $1,2,3$. Find $\det A$, $\operatorname{tr}A$, and the eigenvalues of $A^{-1}$, $A^2$, $A+2I$, and $A^\top$.

**Q63.** Diagonalise $\begin{bmatrix}4&1\\2&3\end{bmatrix}$ and verify $AP=PD$.

**Q64.** Find the spectral decomposition of the symmetric matrix $\begin{bmatrix}2&1\\1&2\end{bmatrix}$.

**Q65.** Prove that eigenvectors belonging to distinct eigenvalues are linearly independent, for the case of two eigenvectors.

*Solutions for Q59–Q65 are in Part 15.*

---

## Part 9 — Quadratic Forms: Curves and Bowls Written as Matrices

### 9.1 A. Introduction: the shape of a function

A **quadratic form** is a function such as

$$Q(x,y) = 2x^2 + 4xy + 5y^2.$$

Every term is degree 2: $x^2$, $xy$, or $y^2$. No constants, no linear terms. Quadratic forms describe the *shape* of things: the level curve $Q=1$ is an ellipse or a hyperbola, and the graph $z=Q(x,y)$ is a bowl or a saddle.

**Why the syllabus asks for it.** Three reasons, all practical:

1. **Loss functions are quadratic.** The squared error $\|Ax-b\|^2$ in least squares is a quadratic form. Whether it has a unique minimum depends on whether the form is positive definite.
2. **Optimisation needs to know the shape.** "Positive definite" means a unique minimum; "indefinite" means a saddle point; "negative definite" means a maximum.
3. **Covariance matrices are symmetric, and \emph{$x^\top\Sigma x$} measures variance in a direction.** PCA chooses the direction that maximises it.

**B. Prerequisites.** Symmetric matrices (Part 3), eigenvalues (Part 8), and the leading-principal-minor idea (Part 5).

### 9.2 D. Matrix representation

A quadratic form in $n$ variables can always be written

$$Q(x) = x^\top A x$$

for a **symmetric** matrix $A$. Each diagonal entry $a_{ii}$ is the coefficient of $x_i^2$; each off-diagonal pair contributes $2a_{ij}$ to the coefficient of $x_ix_j$.

**Why the factor 2?** Expand $x^\top Ax = \sum_i\sum_j a_{ij}x_ix_j$. The term $x_ix_j$ appears twice for $i\neq j$: as $a_{ij}x_ix_j$ and as $a_{ji}x_jx_i$. Since $A$ is symmetric, these are equal, so the total is $2a_{ij}x_ix_j$.

**Why we may always assume symmetry.** If $A$ is not symmetric, only its symmetric part $\frac12(A+A^\top)$ contributes, because $x^\top Ax$ is a $1\times1$ matrix and equals its own transpose: $x^\top Ax = x^\top A^\top x$. So $x^\top Ax = x^\top\left(\frac{A+A^\top}{2}\right)x$. The skew part vanishes identically. Convention: **always write the symmetric $A$**.

**How to build $A$ from $Q$ — the recipe.**

1. Put the coefficient of $x_i^2$ at $a_{ii}$.
2. For each cross term $c\,x_ix_j$, put $c/2$ in both $a_{ij}$ and $a_{ji}$.

**Example 9.1 (basic).** $Q = 2x^2+4xy+5y^2$.

$2x^2 \Rightarrow a_{11}=2$. $5y^2 \Rightarrow a_{22}=5$. Cross term $4xy$: split as $4/2 = 2$ into $a_{12}=a_{21}=2$. So

$$A=\begin{bmatrix}2&2\\2&5\end{bmatrix}, \qquad x^\top Ax = [x\;y]\begin{bmatrix}2&2\\2&5\end{bmatrix}\begin{bmatrix}x\\y\end{bmatrix}.$$

Check by multiplying out: $x(2x+2y)+y(2x+5y)=2x^2+2xy+2xy+5y^2 = 2x^2+4xy+5y^2$ ✓. $\;\blacksquare$

**Example 9.2 ($3\times3$).** $Q = x_1^2+2x_2^2+3x_3^2+4x_1x_2-6x_2x_3$.

$$A=\begin{bmatrix}1&2&0\\2&2&-3\\0&-3&3\end{bmatrix}.$$

The coefficients $4$ and $-6$ became $2$ and $-3$, halved and placed symmetrically. The missing $x_1x_3$ term gives zeros. $\;\blacksquare$

### 9.3 The five classifications

Let $A$ be symmetric and let $Q(x)=x^\top Ax$ for $x\neq0$.

| Class | Condition on $Q$ | Condition on eigenvalues | Shape |
|---|---|---|---|
| **Positive definite (PD)** | $Q(x)>0$ for all $x\neq0$ | all $\lambda_i>0$ | bowl opening up, unique minimum |
| **Positive semidefinite (PSD)** | $Q(x)\ge0$ for all $x$ | all $\lambda_i\ge0$ | trough: flat in some directions |
| **Negative definite (ND)** | $Q(x)<0$ for all $x\neq0$ | all $\lambda_i<0$ | bowl opening down, unique maximum |
| **Negative semidefinite (NSD)** | $Q(x)\le0$ for all $x$ | all $\lambda_i\le0$ | inverted trough |
| **Indefinite** | $Q$ takes both signs | some $\lambda_i>0$ and some $<0$ | saddle |

**Why eigenvalues decide.** By the spectral theorem, $A=Q\Lambda Q^\top$ with $Q$ orthogonal. Put $y=Q^\top x$. Since $Q$ is orthogonal (hence invertible), $x\neq0 \Leftrightarrow y\neq0$, and $Q$ preserves lengths. Then

$$x^\top Ax = x^\top Q\Lambda Q^\top x = y^\top \Lambda y = \lambda_1y_1^2+\lambda_2y_2^2+\cdots+\lambda_ny_n^2.$$

A sum of squared real numbers weighted by the $\lambda_i$. The sign of this sum is decided entirely by the signs of the $\lambda_i$: all positive gives a positive sum, a mixture gives both signs (take $y$ supported on the positive directions, then on the negative ones). This is why the eigenvalue test is *complete* — it is not just a sufficient condition.

**The geometric picture.**

```
   PD (lambda > 0)        Indefinite (mixed signs)
       \   /                   \   /
        \ /                     \ /
    -----+-----             -----+-----
        / \                     / \
       /   \                   /   \
   ellipse contours         hyperbola contours
```

For PD, the level set $x^\top Ax=1$ is an ellipse (an ellipsoid in higher dimensions). For indefinite, it is a hyperbola. The axes of the ellipse point along the eigenvectors, and their lengths are $1/\sqrt{\lambda_i}$: large eigenvalue, short axis. That is the geometric content of the spectral theorem.

### 9.4 The three practical tests

**(1) Eigenvalue test.** Compute all eigenvalues; look at their signs. Always correct, but slow for $n\ge3$ by hand.

**(2) Leading principal minors (Sylvester's criterion).** For a symmetric $n\times n$ matrix, $A$ is **positive definite** if and only if all leading principal minors are positive:

$$\Delta_1=a_{11}>0, \quad \Delta_2=\begin{vmatrix}a_{11}&a_{12}\\a_{21}&a_{22}\end{vmatrix}>0, \quad \ldots, \quad \Delta_n=\det A>0.$$

A leading principal minor is the determinant of the top-left $k\times k$ block. **This criterion is only for positive definiteness.** For negative definite, apply it to $-A$ (i.e. require $\Delta_k$ to alternate in sign, starting negative).

**(3) Sign of $ax^2+bxy+cy^2$ directly, for two variables.** The form $ax^2+bxy+cy^2$ is:
- PD if $a>0$ and $4ac-b^2>0$;
- ND if $a<0$ and $4ac-b^2>0$;
- indefinite if $4ac-b^2<0$ (this is the discriminant of the quadratic in $x/y$, so it has two real roots and changes sign);
- semidefinite if $4ac-b^2=0$ (a perfect square times $a$).

**Where this comes from.** Complete the square:

$$ax^2+bxy+cy^2 = a\left(x+\frac{b}{2a}y\right)^2 + \left(c-\frac{b^2}{4a}\right)y^2 = a\left(x+\frac{b}{2a}y\right)^2 + \frac{4ac-b^2}{4a}y^2.$$

The first bracket squared is $\ge0$. So the sign is controlled by the signs of $a$ and of $4ac-b^2$. This completing-the-square view is the honest reason the criterion works, and it is worth being able to reproduce.

### 9.5 F. Worked examples

**Example 9.3 (PSD).** Classify $Q=x^2+2xy+y^2$.

$A=\begin{bmatrix}1&1\\1&1\end{bmatrix}$. Eigenvalues: trace 2, determinant 0, so $\lambda^2-2\lambda=0$, i.e. $\lambda=2,0$. Both $\ge0$, so **PSD**. Directly: $Q=(x+y)^2\ge0$, and $Q=0$ when $x=-y\neq0$, so it is not PD. Consistent. $\;\blacksquare$

**Example 9.4 (indefinite).** Classify $Q=x^2+4xy+y^2$.

$A=\begin{bmatrix}1&2\\2&1\end{bmatrix}$: trace 2, determinant $1-4=-3$, so $\lambda = \frac{2\pm\sqrt{4+12}}{2}=\frac{2\pm4}{2}=3,-1$. Mixed signs: **indefinite**. Check with points: $Q(1,1)=1+4+1=6>0$; $Q(1,-1)=1-4+1=-2<0$. Indeed both signs. $\;\blacksquare$

**Example 9.5 (PD).** Classify $Q=2x^2-2xy+2y^2$.

$A=\begin{bmatrix}2&-1\\-1&2\end{bmatrix}$: trace 4, determinant 3, so $\lambda^2-4\lambda+3=(\lambda-3)(\lambda-1)$, giving $\lambda=3,1$. Both positive: **PD**. Sylvester check: $\Delta_1=2>0$, $\Delta_2=4-1=3>0$ ✓. $\;\blacksquare$

**Example 9.6 (GATE-level parameter).** For which $k$ is $Q=x^2+2kxy+4y^2$ positive definite?

$A=\begin{bmatrix}1&k\\k&4\end{bmatrix}$. Sylvester: $\Delta_1=1>0$ ✓ and $\Delta_2=4-k^2>0$, i.e. $|k|<2$.

Check the boundary: at $k=2$, $Q=x^2+4xy+4y^2=(x+2y)^2$, which is PSD but not PD (zero at $x=-2y$). At $k=3$, $Q(1,-1)=1-6+4=-1<0$: indefinite. The strict inequality is exactly right. $\;\blacksquare$

**Example 9.7 ($3\times3$ Sylvester test).** Classify $Q$ with $A=\begin{bmatrix}1&0&0\\0&2&1\\0&1&2\end{bmatrix}$.

$$\Delta_1=1>0,\qquad \Delta_2=\begin{vmatrix}1&0\\0&2\end{vmatrix}=2>0,\qquad \Delta_3=1\cdot(4-1)=3>0.$$

All positive: **PD**. Eigenvalue check: the block $\begin{bmatrix}2&1\\1&2\end{bmatrix}$ has eigenvalues 3 and 1, and the matrix is block diagonal with a $[1]$, so the eigenvalues are $1,3,1$, all positive ✓. $\;\blacksquare$

### 9.6 G. Common mistakes

1. **Forgetting to halve the cross-term coefficient.** $Q=2x^2+4xy+5y^2$ gives $a_{12}=2$, not 4. The most common error in this topic, and it makes every later step wrong.
2. **Using a non-symmetric matrix.** The classification tests assume symmetry. Always symmetrise first.
3. **Thinking PSD means PD.** PSD allows zero in some direction. $(x+y)^2$ is the standard counterexample.
4. **Applying Sylvester's criterion to test PSD.** It does not work: all leading minors positive is *not* required for PSD, and all leading minors non-negative is not sufficient. Example: $\begin{bmatrix}0&0\\0&-1\end{bmatrix}$ has $\Delta_1=0$, $\Delta_2=0$, yet is neither PSD nor NSD. Use eigenvalues for semidefinite cases.
5. **Assuming all eigenvalues non-negative follows from all diagonal entries non-negative.** False: $\begin{bmatrix}1&2\\2&1\end{bmatrix}$ has positive diagonal but eigenvalues $3,-1$.
6. **Writing "positive definite" for a form that is zero at some non-zero point.** Check the strict inequality.

### 9.7 Practice: quadratic forms (Q66–Q70)

**Q66.** Classify $Q=x^2+2xy+y^2$ using its matrix and eigenvalues.

**Q67.** Classify $Q=x^2+4xy+y^2$.

**Q68.** Classify $Q=2x^2-2xy+2y^2$, and confirm with Sylvester's criterion.

**Q69.** For which $k$ is $x^2+2kxy+4y^2$ positive definite?

**Q70.** Classify the form with matrix $\begin{bmatrix}1&0&0\\0&2&1\\0&1&2\end{bmatrix}$ using Sylvester's criterion. **[GATE-style]**

*Solutions for Q66–Q70 are in Part 15.*

---

## Part 10 — Matrix Decompositions: Breaking a Matrix into Understandable Pieces

### 10.1 A. Why decompose at all

Numbers are easier to work with in factorised form: $3600 = 2^4\cdot3^2\cdot5^2$ tells you at a glance about divisibility and square roots. Matrices are the same. A **decomposition** writes a matrix as a product of simple matrices, each revealing one property:

| Decomposition | Form | What it reveals |
|---|---|---|
| LU | $A=LU$ | How elimination works; cheap repeated solves |
| PLU | $PA=LU$ | The same, with row swaps for stability |
| SVD | $A=U\Sigma V^\top$ | Rank, important directions, best low-rank approximation |
| Spectral | $A=Q\Lambda Q^\top$ | Eigen-directions of a symmetric matrix |

**Why it matters in data science.** Solving $Ax=b$ for many different $b$ is much faster once $A=LU$, because you reuse the factors. SVD is the engine of PCA, latent semantic analysis, recommender systems, image compression, and the pseudo-inverse used whenever a system has no exact solution.

### 10.2 LU decomposition

**D. Definition.** $A=LU$ where $L$ is **lower triangular with 1s on the diagonal** (unit lower triangular) and $U$ is **upper triangular**. This is **Doolittle's** form.

**C. Intuition.** Gaussian elimination performs a sequence of row operations. Each operation "subtract $m$ times row $i$ from row $j$" can itself be written as multiplication by a simple lower-triangular matrix. The product of all these is $L^{-1}$, so $A=LU$: $L$ stores the *multipliers* used during elimination, and $U$ is the resulting echelon form.

**The algorithm (Doolittle).**

```
For k = 1 to n:
   U[k][k..n] = A[k][k..n] - sum_{p<k} L[k][p]*U[p][k..n]
   For i = k+1 to n:
       L[i][k] = (A[i][k] - sum_{p<k} L[i][p]*U[p][k]) / U[k][k]
end
```

In practice you just run elimination and record the multipliers:

```
1. Eliminate below the first pivot; the multiplier used on row i
   becomes L[i][1].
2. Continue with the next pivot; multipliers become L[i][2], and so on.
3. U is the final upper triangular matrix.
```

**Example 10.1 (basic $2\times2$).** $A=\begin{bmatrix}2&1\\4&3\end{bmatrix}$.

Eliminate: $R_2\leftarrow R_2-2R_1$ with multiplier 2. New row 2: $(4-4,\;3-2)=(0,1)$.

$$U=\begin{bmatrix}2&1\\0&1\end{bmatrix}, \qquad L=\begin{bmatrix}1&0\\2&1\end{bmatrix}.$$

Check: $LU = \begin{bmatrix}1&0\\2&1\end{bmatrix}\begin{bmatrix}2&1\\0&1\end{bmatrix} = \begin{bmatrix}2&1\\4&2+1\end{bmatrix}=\begin{bmatrix}2&1\\4&3\end{bmatrix}$ ✓. $\;\blacksquare$

**Example 10.2 ($3\times3$, fully worked).** $A=\begin{bmatrix}1&2&3\\2&5&8\\3&8&14\end{bmatrix}$.

*Step 1: pivot $a_{11}=1$.* Multipliers: row 2 uses $2/1=2$; row 3 uses $3/1=3$.

$R_2\leftarrow R_2-2R_1$: $(0,\;5-4,\;8-6)=(0,1,2)$.
$R_3\leftarrow R_3-3R_1$: $(0,\;8-6,\;14-9)=(0,2,5)$.

$$\begin{bmatrix}1&2&3\\0&1&2\\0&2&5\end{bmatrix}$$

*Step 2: pivot $a_{22}=1$ (of the reduced matrix).* Multiplier: row 3 uses $2/1=2$.

$R_3\leftarrow R_3-2R_2$: $(0,0,\;5-4)=(0,0,1)$.

$$U=\begin{bmatrix}1&2&3\\0&1&2\\0&0&1\end{bmatrix}, \qquad L=\begin{bmatrix}1&0&0\\2&1&0\\3&2&1\end{bmatrix}.$$

The multipliers appear in $L$ in the order they were used. Check row 3 of $LU$: $3(1,2,3)+2(0,1,2)+1(0,0,1) = (3,\;6+2,\;9+4+1)=(3,8,14)$ ✓. $\;\blacksquare$

**Where LU is used.** To solve $Ax=b$: solve $Ly=b$ by forward substitution, then $Ux=y$ by back substitution. Both are cheap ($O(n^2)$ each), so once the factors are known, each new right-hand side costs little. This is why numerical libraries factorise once and solve many times.

**When does LU without swaps fail?** A zero pivot stops the process. Example: $A=\begin{bmatrix}0&1\\1&0\end{bmatrix}$ has $a_{11}=0$, but $A$ is perfectly invertible. The cure is to swap rows, which needs a permutation matrix.

### 10.3 Permutation matrices

**D. Definition.** A **permutation matrix** $P$ is the identity matrix with its rows rearranged. Each row and each column has exactly one 1, everything else is 0.

**What it does.** Multiplying $PA$ **permutes the rows** of $A$; multiplying $AP$ permutes the **columns**.

**Properties.**
- $P^\top P=I$, so $P^{-1}=P^\top$. A permutation matrix is orthogonal.
- $\det P = \pm1$: $+1$ for an even number of swaps, $-1$ for odd.
- Orthogonal, so it preserves lengths. It just relabels which coordinate is which.

**Example 10.3.** $P=\begin{bmatrix}0&1&0\\1&0&0\\0&0&1\end{bmatrix}$ swaps rows 1 and 2. Apply it to a $3\times2$ matrix:

$$P\begin{bmatrix}1&2\\3&4\\5&6\end{bmatrix} = \begin{bmatrix}3&4\\1&2\\5&6\end{bmatrix}. \;\blacksquare$$

Also $P^2=I$: swapping twice returns the original. That is why $P^{-1}=P=P^\top$ here.

**PLU / partial pivoting.** For a general matrix we compute

$$PA = LU.$$

During elimination, at each step swap the current row with the row below that has the **largest absolute value** in the pivot column. This is *partial pivoting*. It keeps multipliers small, which prevents catastrophic rounding error — the reason no numerical library factors a matrix without pivoting.

**Example 10.4.** $A=\begin{bmatrix}0&2\\1&3\end{bmatrix}$. The pivot position holds 0, so swap: $P=\begin{bmatrix}0&1\\1&0\end{bmatrix}$, and $PA=\begin{bmatrix}1&3\\0&2\end{bmatrix}$ which is already upper triangular. So $L=I$, $U=PA$, and $PA=LU$ holds trivially. $\;\blacksquare$

### 10.4 Singular Value Decomposition (SVD)

**D. Definition.** Every real $m\times n$ matrix $A$ (any shape, any rank) can be written

$$A = U\Sigma V^\top$$

where:
- $U$ is $m\times m$ **orthogonal**; its columns $u_1,\ldots,u_m$ are the **left singular vectors**.
- $V$ is $n\times n$ **orthogonal**; its columns $v_1,\ldots,v_n$ are the **right singular vectors**.
- $\Sigma$ is $m\times n$, diagonal in the rectangular sense, with entries $\sigma_1\ge\sigma_2\ge\cdots\ge\sigma_{\min(m,n)}\ge0$ called the **singular values**.

**Why this is remarkable.** Eigenvalues need a square matrix, and even then real eigenvectors may not exist (rotations). The SVD works for *every* matrix and always uses orthogonal matrices. It is the most robust decomposition in linear algebra, which is why it is the default tool in data science.

**How to compute it.**

1. Form $A^\top A$ ($n\times n$, symmetric, PSD).
2. Find its eigenvalues $\lambda_i$ and unit eigenvectors $v_i$. These are the right singular vectors.
3. $\sigma_i=\sqrt{\lambda_i}$ (non-negative square roots).
4. $u_i = Av_i/\sigma_i$ for each $\sigma_i>0$; fill any remaining $u$'s with an orthonormal basis of the orthogonal complement.

**Why $A^\top A$ has non-negative eigenvalues.** $A^\top A$ is symmetric, and $x^\top A^\top Ax = \|Ax\|^2\ge0$, so the quadratic form is PSD; hence eigenvalues $\ge0$, so the square roots exist.

**Example 10.5 (rank-one matrix, fully worked).** $A=\begin{bmatrix}1&1\\1&1\end{bmatrix}$.

$$A^\top A = \begin{bmatrix}1&1\\1&1\end{bmatrix}\begin{bmatrix}1&1\\1&1\end{bmatrix}=\begin{bmatrix}2&2\\2&2\end{bmatrix}.$$

Eigenvalues: trace 4, determinant 0, so $\lambda=4,0$. Singular values $\sigma_1=2$, $\sigma_2=0$.

Eigenvector for $\lambda=4$: $(A^\top A-4I)=\begin{bmatrix}-2&2\\2&-2\end{bmatrix}\Rightarrow v_1=\frac{1}{\sqrt2}(1,1)$.
Eigenvector for $\lambda=0$: $\begin{bmatrix}2&2\\2&2\end{bmatrix}\Rightarrow v_2=\frac{1}{\sqrt2}(1,-1)$.

Now $u_1 = Av_1/\sigma_1 = \frac{1}{2}\cdot\frac{1}{\sqrt2}(2,2) = \frac{1}{\sqrt2}(1,1)$. Take $u_2=\frac{1}{\sqrt2}(1,-1)$.

$$A = 2\,u_1u_1^\top = 2\cdot\frac12\begin{bmatrix}1&1\\1&1\end{bmatrix}=\begin{bmatrix}1&1\\1&1\end{bmatrix}\;\checkmark$$

The $\sigma_2=0$ term contributes nothing: this matrix is exactly one rank-one piece. $\;\blacksquare$

**Example 10.6 (a matrix with a negative eigenvalue but positive singular values).** $A=\begin{bmatrix}3&0\\0&-2\end{bmatrix}$.

Eigenvalues (of $A$ itself) are $3$ and $-2$. Singular values are the square roots of the eigenvalues of $A^\top A = \begin{bmatrix}9&0\\0&4\end{bmatrix}$, namely $\sigma_1=3$, $\sigma_2=2$. All singular values are non-negative — a key difference from eigenvalues.

Choose $v_1=(1,0)$, $v_2=(0,1)$. Then $u_1=Av_1/3=(1,0)$ and $u_2=Av_2/2=(0,-1)$.

$$A = 3\begin{bmatrix}1\\0\end{bmatrix}[1\;0] + 2\begin{bmatrix}0\\-1\end{bmatrix}[0\;1] = \begin{bmatrix}3&0\\0&0\end{bmatrix}+\begin{bmatrix}0&0\\0&-2\end{bmatrix}\;\checkmark$$

Note the minus sign moved into $u_2$; that is how the SVD handles negative eigenvalues. $\;\blacksquare$

### 10.5 Geometric interpretation of the SVD

The decomposition says: **any linear map can be performed in three steps, each of which is easy to understand.**

```
         V^T                    Sigma                   U
  x -----------> rotate     -----> stretch/squash  -----> rotate     Ax
                to align          along axes              into place
```

In formulas: $Ax = U(\Sigma(V^\top x))$.

1. $V^\top$ is a rotation (or reflection) that lines $x$ up with the coordinate axes.
2. $\Sigma$ scales axis $i$ by $\sigma_i$ and may delete dimensions ($\sigma_i=0$).
3. $U$ rotates the result into its final orientation.

**Consequence for shapes.** The unit circle is sent to an ellipse whose semi-axis lengths are the singular values. The image of the unit ball is an ellipsoid; the $\sigma_i$ are the semi-axis lengths and the $u_i$ are the axis directions. That is the cleanest mental picture of what a matrix does.

**Why $U$ and $V$ are orthogonal.** Any linear map is 'rotate, stretch, rotate'. The stretching happens in some special perpendicular frame (the $v_i$), and the output axes are perpendicular too (the $u_i$). Orthogonality is what lets the whole thing be described by pure scaling in between.

### 10.6 SVD, rank, and dimensionality reduction

**Rank.** The number of non-zero singular values equals $\operatorname{rank}(A)$. Proof sketch: $\operatorname{rank}(U\Sigma V^\top)=\operatorname{rank}(\Sigma)$ because $U$ and $V$ are invertible, and $\Sigma$ has exactly as many independent rows as it has non-zero diagonal entries.

**Null space and column space.** $\{v_i : \sigma_i=0\}$ spans the null space; $\{u_i: \sigma_i>0\}$ spans the column space. So the SVD displays the four fundamental subspaces at once.

**The rank-$k$ approximation (Eckart-Young theorem).** Keep only the $k$ largest singular values:

$$A_k = \sum_{i=1}^{k}\sigma_i u_iv_i^\top.$$

$A_k$ is the *best possible* rank-$k$ approximation of $A$ in both the Frobenius norm and the spectral norm. The error is

$$\|A-A_k\|_F^2 = \sum_{i>k}\sigma_i^2.$$

**This is exactly what PCA and image compression do.** A $1000\times1000$ image with only 20 significant singular values can be stored as $20$ numbers plus $20$ vectors of length 1000 each, instead of a million numbers. Truncating the series discards the directions the data barely uses.

**Condition number.** $\kappa(A)=\sigma_{\max}/\sigma_{\min}$. It measures how much a small change in $b$ can change the solution of $Ax=b$. If $\sigma_{\min}=0$, the matrix is singular and $\kappa$ is infinite. A large condition number means numerical trouble, not a wrong formula.

**Pseudo-inverse.** $A^{+}=V\Sigma^{+}U^\top$, where $\Sigma^{+}$ replaces each non-zero $\sigma_i$ by $1/\sigma_i$ and leaves zeros as zeros. Then $x=A^{+}b$ is the least-squares solution of minimum norm — the general solution even when $A$ is singular or rectangular. Part 11 connects this to projection.

**Example 10.7.** If the singular values are $5,3,0$, then $\operatorname{rank}=2$, nullity $=1$ (for a $3\times3$), the best rank-1 approximation keeps $5u_1v_1^\top$, and the condition number is infinite because $\sigma_{\min}=0$. If the singular values are $5,3,0.01$, the condition number is $500$: the matrix is invertible but numerically delicate. $\;\blacksquare$

### 10.7 G. Common mistakes

1. **Thinking singular values can be negative.** They are defined as non-negative square roots. Only eigenvalues can be negative.
2. **Confusing singular values with eigenvalues.** They agree for symmetric positive semidefinite matrices; otherwise they differ. Example 10.6: eigenvalues $3,-2$, singular values $3,2$.
3. **Thinking $L$ holds the row operations.** $L$ holds the *multipliers*; the row operations are the inverses.
4. **Forgetting the row swap.** Forgetting $P$ in $PA=LU$ gives a factorisation that does not multiply back to $A$.
5. **Assuming $A=U\Sigma V^\top$ has $\Sigma$ square.** It has the shape of $A$. For a $3\times2$ matrix, $\Sigma$ is $3\times2$ with two diagonal entries and one zero row.
6. **Forgetting that SVD needs $A^\top A$, not $AA^\top$, for the right vectors.** $AA^\top$ gives the left vectors. Both have the same non-zero eigenvalues.

### 10.8 Practice: decompositions (Q71–Q75)

**Q71.** Find the LU decomposition of $\begin{bmatrix}2&1\\4&3\end{bmatrix}$ and verify it.

**Q72.** Find the LU decomposition of $\begin{bmatrix}1&2&3\\2&5&8\\3&8&14\end{bmatrix}$ by recording the multipliers.

**Q73.** What does $P=\begin{bmatrix}0&1&0\\1&0&0\\0&0&1\end{bmatrix}$ do to $\begin{bmatrix}1&2\\3&4\\5&6\end{bmatrix}$? Give $P^2$ and $\det P$.

**Q74.** Compute the SVD of (a) $\begin{bmatrix}1&1\\1&1\end{bmatrix}$ and (b) $\begin{bmatrix}3&0\\0&-2\end{bmatrix}$.

**Q75.** A $3\times3$ matrix has singular values $5,3,0$. Find its rank, its nullity, its condition number, and describe its best rank-1 approximation. **[GATE-style]**

*Solutions for Q71–Q75 are in Part 15.*

---

## Part 11 — Projections: The Closest Point in a Subspace

### 11.1 A. Introduction: the problem every model solves

Suppose you have data points that do not lie exactly on a line, and you want the line that comes *closest*. Or suppose $Ax=b$ has no solution, and you want the $x$ that makes $Ax$ as close to $b$ as possible. Both are projection problems, and projection is the geometric core of least squares — the method behind linear regression.

**The single idea.** Given a point $b$ and a flat surface $S$ (a line, a plane, a subspace), the closest point in $S$ to $b$ is found by dropping a **perpendicular** from $b$ to $S$. That foot of the perpendicular is the **orthogonal projection** of $b$ onto $S$.

```
           b
           *
            \
             \  shortest path is perpendicular
              \
   ------------*----------------  S
              proj_S(b)
```

**Why perpendicular is shortest.** Take any other point $q$ in $S$. The triangle with corners $b$, the foot $p$, and $q$ is right-angled at $p$ (because $b-p\perp S$ and $q-p$ lies in $S$). Pythagoras gives $\|b-q\|^2=\|b-p\|^2+\|p-q\|^2\ge\|b-p\|^2$, with equality only when $q=p$. So $p$ is strictly the closest point.

### 11.2 B. Projection onto a vector

**Formula.** The projection of $b$ onto the line through $a$ (with $a\neq0$) is

$$\operatorname{proj}_a b = \frac{a^\top b}{a^\top a}\,a.$$

**Derivation, every step.** We want $\operatorname{proj}_a b = c\,a$ for some number $c$, such that the *error* $b-ca$ is perpendicular to $a$:

$$a^\top(b-ca)=0 \;\Rightarrow\; a^\top b - c\,a^\top a = 0 \;\Rightarrow\; c = \frac{a^\top b}{a^\top a}.$$

Note $a^\top a$ is a *number*, not a matrix, so division is allowed. That is the whole derivation: **orthogonality plus one division**.

The **scalar projection** (signed length of the shadow) is $a^\top b/\|a\|$; the **vector projection** is the scalar times the unit vector $\hat a$, which equals the formula above.

**Example 11.1 (basic).** Project $b=(3,1)$ onto $a=(1,2)$.

$$a^\top b = 3+2 = 5, \qquad a^\top a = 1+4=5, \qquad c = 5/5=1, \qquad \operatorname{proj}=1\cdot(1,2)=(1,2).$$

The error is $b-\operatorname{proj}=(2,-1)$, and $(2,-1)\cdot(1,2)=2-2=0$ ✓. $\;\blacksquare$

**Example 11.2.** Project $b=(3,1,2)$ onto $a=(1,1,1)$.

$$a^\top b = 3+1+2=6, \qquad a^\top a=3, \qquad c=2, \qquad \operatorname{proj}=(2,2,2).$$

Error: $(1,-1,0)$, which dots with $(1,1,1)$ to zero ✓. $\;\blacksquare$

### 11.3 Projection onto a subspace: the projection matrix

**Formula.** If the columns of $A$ (an $m\times n$ matrix with independent columns) span the subspace $S$, then the projection matrix onto $S$ is

$$P = A(A^\top A)^{-1}A^\top, \qquad \text{and}\qquad \operatorname{proj}_S(b) = Pb.$$

**Why.** We want $Pb = A\hat x$ for some coefficient vector $\hat x$, chosen so the error $b-A\hat x$ is perpendicular to *every* column of $A$. "Perpendicular to every column" is the single equation $A^\top(b-A\hat x)=0$, i.e.

$$A^\top A\hat x = A^\top b.$$

These are the **normal equations**. If $A$ has independent columns, $A^\top A$ is invertible, so $\hat x=(A^\top A)^{-1}A^\top b$ and $Pb=A\hat x=A(A^\top A)^{-1}A^\top b$.

**Checks that $P$ is a projection matrix.**

$$P^\top = A((A^\top A)^{-1})^\top A^\top = A(A^\top A)^{-1}A^\top = P \quad\text{(symmetric)}$$

since $A^\top A$ is symmetric, and

$$P^2 = A(A^\top A)^{-1}\underbrace{A^\top A(A^\top A)^{-1}}_{=I}A^\top = P.$$

So $P$ is symmetric and idempotent, exactly as Part 4 requires.

**Example 11.3 (line in $\mathbb{R}^2$, as a projection matrix).** Project onto the line through $u=(1,2)$.

$$P = \frac{1}{u^\top u}uu^\top = \frac15\begin{bmatrix}1&2\\2&4\end{bmatrix}.$$

Applied to $b=(3,1)$: $\frac15(3+2,\;6+4)=(1,2)$ ✓, matching Example 11.1.

Properties: $P^\top=P$, $P^2=P$, trace $=1=$ rank, eigenvalues $1,0$, and $\det P=0$. It loses the direction perpendicular to the line. $\;\blacksquare$

**Example 11.4 (projection onto a coordinate plane).** Project onto the $xy$-plane of $\mathbb{R}^3$, spanned by $e_1=(1,0,0)$ and $e_2=(0,1,0)$.

$A=[e_1\;e_2]$ so $A^\top A=I_2$ and

$$P = AA^\top = \begin{bmatrix}1&0\\0&1\\0&0\end{bmatrix}\begin{bmatrix}1&0&0\\0&1&0\end{bmatrix} = \begin{bmatrix}1&0&0\\0&1&0\\0&0&0\end{bmatrix}.$$

A projection simply deletes the $z$-coordinate. Check: $P(1,2,3)=(1,2,0)$ ✓, and $P^2=P$ ✓. $\;\blacksquare$

**Example 11.5 (a slanted plane, $2\times3$ case).** Project $b=(1,1,1)$ onto $S=\operatorname{span}\{(1,0,0),(0,1,1)\}$.

The second vector is already perpendicular to the first, and its length is $\sqrt2$. So an orthonormal basis is $q_1=(1,0,0)$, $q_2=\frac{1}{\sqrt2}(0,1,1)$. For orthonormal columns, $A^\top A=I$, so $P=AA^\top$:

$$P = q_1q_1^\top+q_2q_2^\top = \begin{bmatrix}1&0&0\\0&0&0\\0&0&0\end{bmatrix} + \frac12\begin{bmatrix}0&0&0\\0&1&1\\0&1&1\end{bmatrix} = \begin{bmatrix}1&0&0\\0&\tfrac12&\tfrac12\\0&\tfrac12&\tfrac12\end{bmatrix}.$$

$Pb = (1,\;1,\;1)$ — the point is already in $S$ (it equals $q_1+\sqrt2\,q_2$), so projection leaves it alone. That is $P^2=P$ in action. $\;\blacksquare$

### 11.4 Least squares: projection in disguise

**The problem.** $Ax=b$ usually has no exact solution when there are more equations than unknowns (an over-determined system, e.g. 100 data points and 2 regression coefficients). We settle for minimising

$$\|Ax-b\|^2.$$

**The solution.** The best $A\hat x$ is the projection of $b$ onto the column space of $A$. Therefore $\hat x$ solves the **normal equations**

$$A^\top A\,\hat x = A^\top b, \qquad \hat x = (A^\top A)^{-1}A^\top b, \qquad P = A(A^\top A)^{-1}A^\top.$$

**Why minimising the length is the same as projecting.** The shortest distance from $b$ to the subspace is along the perpendicular. Any $A x$ in the column space is a candidate; the closest one is the projection. The minimum value is the squared length of the residual $b-Pb$, i.e. $\|b\|^2-\|Pb\|^2$ (Pythagoras).

**Example 11.6 (the classic: best-fit line, every step).** Fit $y=a+bx$ to the points $(1,1)$, $(2,2)$, $(3,4)$.

**Step 1: set up the design matrix.** Each row is $[1\;x_i]$:

$$X=\begin{bmatrix}1&1\\1&2\\1&3\end{bmatrix}, \qquad y=\begin{bmatrix}1\\2\\4\end{bmatrix}.$$

**Step 2: form $X^\top X$.**

$$X^\top X = \begin{bmatrix}1&1&1\\1&2&3\end{bmatrix}\begin{bmatrix}1&1\\1&2\\1&3\end{bmatrix} = \begin{bmatrix}3 & 1+2+3\\ 1+2+3 & 1+4+9\end{bmatrix}=\begin{bmatrix}3&6\\6&14\end{bmatrix}.$$

**Step 3: form $X^\top y$.**

$$X^\top y = \begin{bmatrix}1&1&1\\1&2&3\end{bmatrix}\begin{bmatrix}1\\2\\4\end{bmatrix} = \begin{bmatrix}1+2+4\\1+4+12\end{bmatrix}=\begin{bmatrix}7\\17\end{bmatrix}.$$

**Step 4: solve the $2\times2$ system.** $\det(X^\top X)=3(14)-36=6$, so

$$(X^\top X)^{-1}=\frac16\begin{bmatrix}14&-6\\-6&3\end{bmatrix}.$$

$$\begin{bmatrix}a\\b\end{bmatrix} = \frac16\begin{bmatrix}14&-6\\-6&3\end{bmatrix}\begin{bmatrix}7\\17\end{bmatrix} = \frac16\begin{bmatrix}98-102\\-42+51\end{bmatrix}=\frac16\begin{bmatrix}-4\\9\end{bmatrix}=\begin{bmatrix}-2/3\\3/2\end{bmatrix}.$$

**Step 5: report and check.** The line is $y=-\tfrac23+\tfrac32x$. Predictions: $x=1\to5/6$, $x=2\to7/3$, $x=3\to23/6$. Residuals: $1-5/6=1/6$, $2-7/3=-1/3$, $4-23/6=1/6$. Their sum is $1/6-1/3+1/6=0$ ✓, as least squares with an intercept always gives (the normal equations include the column of ones). $\;\blacksquare$

**Why the residual is orthogonal to the column space.** $X^\top(y-X\hat b)=X^\top y-X^\top X\hat b=0$ by the normal equations. So the error is perpendicular to every column of $X$. Geometrically, the error is perpendicular to the fitted plane; algebraically, it is perpendicular to both the intercept direction and the $x$ direction, which is exactly why the residuals sum to zero and why they are uncorrelated with $x$.

### 11.5 G. Common mistakes

1. **Projecting onto a vector that is not normalised, by forgetting $a^\top a$.** The formula divides by $a^\top a$, not by $\|a\|$.
2. **Confusing "projection matrix" with "orthogonal matrix".** A projection is idempotent and singular; an orthogonal matrix is invertible. See the table in Part 4.
3. **Using $(A^\top A)^{-1}$ when the columns are dependent.** It does not exist. Then there are infinitely many least-squares solutions (though a unique projection); use the pseudo-inverse.
4. **Forgetting that the projection matrix is not $A^{-1}$.** $A$ is usually rectangular; it has no inverse.
5. **Minimising $\|Ax-b\|$ instead of $\|Ax-b\|^2$.** Same answer (squaring is monotone), but the derivative of the square is what produces the clean normal equations.
6. **Assuming the projection of a point already in the subspace changes it.** It does not: $Px=x$ for $x\in S$.

### 11.6 Practice: projections (Q76–Q80)

**Q76.** Project $b=(3,1,2)$ onto $a=(1,1,1)$.

**Q77.** Find the projection of $b=(1,2,3)$ onto the column space of $A=\begin{bmatrix}1&0\\0&1\\0&0\end{bmatrix}$.

**Q78.** Fit the line $y=a+bx$ to $(1,1),(2,2),(3,4)$ using the normal equations. **[GATE-style]**

**Q79.** Show that $P=\frac13J$, where $J$ is the $3\times3$ all-ones matrix, is a projection matrix, and state its rank and trace.

**Q80.** Find the least-squares constant $c$ that best fits the values $1,2,4$, and explain why it is the average.

*Solutions for Q76–Q80 are in Part 15.*

---

## Part 12 — Matrix Operation Reference Sheet

Use this sheet as a quick lookup while solving problems. Every operation lists the required dimensions, the output shape, and the exact rule.

| Operation | Inputs | Shape Condition | Output Shape | Formula / Rule |
|---|---|---|---|---|
| **Vector addition** | $u, v \in \mathbb{R}^n$ | Same length $n$ | $n \times 1$ | $(u+v)_i = u_i + v_i$ |
| **Dot product** | $u, v \in \mathbb{R}^n$ | Same length $n$ | $1 \times 1$ (scalar) | $u \cdot v = u^\top v = \sum_{i=1}^n u_i v_i$ |
| **Euclidean norm** | $v \in \mathbb{R}^n$ | Any $n \ge 1$ | Scalar $\ge 0$ | $\|v\| = \sqrt{v^\top v} = \sqrt{\sum_{i=1}^n v_i^2}$ |
| **Outer product** | $u \in \mathbb{R}^m, v \in \mathbb{R}^n$ | None | $m \times n$ | $(uv^\top)_{ij} = u_i v_j$ (rank $\le 1$) |
| **Matrix addition** | $A, B$ | Same size $m \times n$ | $m \times n$ | $(A+B)_{ij} = A_{ij} + B_{ij}$ |
| **Scalar multiplication** | $c \in \mathbb{R}$, $A_{m \times n}$ | None | $m \times n$ | $(cA)_{ij} = c\,A_{ij}$ |
| **Matrix-vector product** | $A_{m \times n}$, $x_{n \times 1}$ | $\text{cols}(A) = \text{len}(x)$ | $m \times 1$ | $(Ax)_i = \sum_{j=1}^n A_{ij} x_j$ |
| **Matrix multiplication** | $A_{m \times k}$, $B_{k \times n}$ | Inner dims equal ($k$) | $m \times n$ | $(AB)_{ij} = \sum_{r=1}^k A_{ir} B_{rj}$ |
| **Transpose** | $A_{m \times n}$ | None | $n \times m$ | $(A^\top)_{ij} = A_{ji}$ |
| **Trace** | $A_{n \times n}$ | Square ($n \times n$) | Scalar | $\operatorname{tr}(A) = \sum_{i=1}^n A_{ii} = \sum_{i=1}^n \lambda_i$ |
| **$2\times2$ Determinant** | $\begin{bmatrix}a&b\\c&d\end{bmatrix}$ | Square ($2 \times 2$) | Scalar | $\det(A) = ad - bc$ |
| **$2\times2$ Inverse** | $\begin{bmatrix}a&b\\c&d\end{bmatrix}$ | $ad - bc \ne 0$ | $2 \times 2$ | $A^{-1} = \frac{1}{ad-bc}\begin{bmatrix}d&-b\\-c&a\end{bmatrix}$ |
| **$n\times n$ Inverse** | $A_{n \times n}$ | $\det(A) \ne 0$ | $n \times n$ | $A^{-1} = \frac{1}{\det(A)}\operatorname{adj}(A)$, or $[A \mid I] \to [I \mid A^{-1}]$ |
| **Projection onto vector** | $b, a \in \mathbb{R}^m$ ($a\ne 0$) | Same length $m$ | $m \times 1$ | $\operatorname{proj}_a b = \frac{a^\top b}{a^\top a}a$ |
| **Projection matrix** | $A_{m \times n}$ (indep. cols) | $\operatorname{rank}(A) = n$ | $m \times m$ | $P = A(A^\top A)^{-1}A^\top$ |
| **Normal equations** | $A_{m \times n}$, $b_{m \times 1}$ | $\text{rows}(A) = \text{len}(b)$ | $n \times 1$ ($\hat{x}$) | $A^\top A \hat{x} = A^\top b$ |

### Quick Dimension Check Rule

Whenever you write a chain of matrix products $A_1 A_2 \cdots A_k$, write the dimensions underneath each matrix and check that adjacent inner numbers match:

$$\underbrace{A}_{m \times k} \;\underbrace{B}_{k \times p} \;\underbrace{C}_{p \times n} \;\longrightarrow\; \text{result is } m \times n.$$

If any two adjacent inner numbers disagree, the product is **undefined**.

---

## Part 13 — Identities, Properties, and Comparison Tables

### 13.1 Core Algebraic Identities

**Transpose ($A_{m\times n}, B_{m\times n}$ or conformable)**
1. $(A^\top)^\top = A$
2. $(A + B)^\top = A^\top + B^\top$
3. $(cA)^\top = cA^\top$
4. $(AB)^\top = B^\top A^\top$ *(order reverses!)*
5. $(A^{-1})^\top = (A^\top)^{-1}$ *(when $A$ is invertible)*

**Inverse ($A, B$ invertible $n \times n$)**
1. $(A^{-1})^{-1} = A$
2. $(AB)^{-1} = B^{-1}A^{-1}$ *(order reverses!)*
3. $(cA)^{-1} = \frac{1}{c}A^{-1}$ for $c \ne 0$
4. $(A^k)^{-1} = (A^{-1})^k$
5. $A$ is invertible $\iff \det(A) \ne 0 \iff \operatorname{rank}(A) = n \iff \operatorname{nullity}(A) = 0 \iff 0$ is not an eigenvalue of $A$.

**Determinant ($A, B$ are $n \times n$)**
1. $\det(I_n) = 1$
2. $\det(A^\top) = \det(A)$
3. $\det(AB) = \det(A)\det(B)$
4. $\det(cA) = c^n \det(A)$ *(factor $c$ comes out $n$ times, once per row!)*
5. $\det(A^{-1}) = \frac{1}{\det(A)}$
6. $\det(A^k) = (\det A)^k$
7. Swapping two rows multiplies $\det$ by $-1$; adding a multiple of one row to another leaves $\det$ unchanged; multiplying one row by $c$ multiplies $\det$ by $c$.
8. $\det(A) = \prod_{i=1}^n \lambda_i$ *(product of all $n$ eigenvalues, counting algebraic multiplicity)*.

**Trace ($A, B$ are $n \times n$)**
1. $\operatorname{tr}(A+B) = \operatorname{tr}(A) + \operatorname{tr}(B)$
2. $\operatorname{tr}(cA) = c\operatorname{tr}(A)$
3. $\operatorname{tr}(A^\top) = \operatorname{tr}(A)$
4. $\operatorname{tr}(AB) = \operatorname{tr}(BA)$ *(cyclic property: $\operatorname{tr}(ABC) = \operatorname{tr}(BCA) = \operatorname{tr}(CAB)$, even when $A$ is $m\times n$ and $B$ is $n\times m$)*
5. $\operatorname{tr}(A) = \sum_{i=1}^n \lambda_i$ *(sum of all $n$ eigenvalues, counting algebraic multiplicity)*.

**Rank and Nullity ($A$ is $m \times n$)**
1. $\operatorname{rank}(A) = \operatorname{rank}(A^\top) = \operatorname{rank}(A^\top A) = \operatorname{rank}(AA^\top)$
2. $\operatorname{rank}(A) + \operatorname{nullity}(A) = n$ *(number of columns)*
3. $\operatorname{rank}(A) \le \min(m, n)$
4. $\operatorname{rank}(AB) \le \min(\operatorname{rank}(A), \operatorname{rank}(B))$
5. $\operatorname{rank}(A + B) \le \operatorname{rank}(A) + \operatorname{rank}(B)$
6. If $P$ and $Q$ are invertible, $\operatorname{rank}(PAQ) = \operatorname{rank}(A)$.

**Eigenvalues and Singular Values**
1. If $Ax = \lambda x$ ($x \ne 0$), then:
   - $A^k x = \lambda^k x$
   - $(A + cI)x = (\lambda + c)x$
   - $A^{-1}x = \lambda^{-1}x$ (if $A$ is invertible)
   - $p(A)x = p(\lambda)x$ for any polynomial $p$
2. $A$ and $A^\top$ have the same eigenvalues (though not necessarily the same eigenvectors).
3. Similar matrices ($B = P^{-1}AP$) have the same characteristic polynomial, eigenvalues, trace, determinant, and rank.
4. Singular values $\sigma_i$ of $A$ are $\sqrt{\lambda_i(A^\top A)}$; the number of non-zero singular values equals $\operatorname{rank}(A)$.

### 13.2 Comparison Table of Special Matrices

| Matrix Type | Defining Condition | Eigenvalues | Determinant | Invertible? | Key Geometric / Structural Role |
|---|---|---|---|---|---|
| **Identity ($I_n$)** | $I_{ij} = 1$ if $i=j$, else $0$ | All $1$ | $1$ | Always ($I^{-1}=I$) | Does nothing: $Ix = x$ |
| **Zero ($O$)** | All entries $0$ | All $0$ | $0$ | Never ($n \ge 1$) | Collapses everything to $0$ |
| **Diagonal ($D$)** | $D_{ij}=0$ for $i \ne j$ | Diagonal entries $d_i$ | $\prod d_i$ | Iff all $d_i \ne 0$ | Scales each coordinate axis independently |
| **Upper/Lower Triangular** | $0$ below (or above) main diagonal | Diagonal entries $a_{ii}$ | $\prod a_{ii}$ | Iff all $a_{ii} \ne 0$ | Output of Gaussian elimination / LU |
| **Symmetric ($A$)** | $A^\top = A$ | Always **real**; distinct $\lambda \implies$ orthogonal eigenvectors | Real | Iff no $\lambda_i = 0$ | Quadratic forms, covariance matrices, PCA |
| **Skew-symmetric ($A$)** | $A^\top = -A$ | $0$ or purely **imaginary**; diagonal entries are $0$ | $0$ if $n$ is odd; $\ge 0$ if $n$ is even | Never if $n$ is odd | Infinitesimal rotations, cross products |
| **Orthogonal ($Q$)** | $Q^\top Q = QQ^\top = I$ ($Q^{-1}=Q^\top$) | $|\lambda| = 1$ (real ones are $\pm 1$) | $+1$ or $-1$ | Always ($Q^{-1}=Q^\top$) | Preserves lengths and angles (rotations/reflections) |
| **Idempotent ($A$)** | $A^2 = A$ | Only $0$ or $1$ | $0$ or $1$ ($1$ only if $A=I$) | Only if $A = I$ | Applying it twice is the same as once; $\operatorname{tr}(A)=\operatorname{rank}(A)$ |
| **Orthogonal Projection ($P$)** | $P^\top = P$ and $P^2 = P$ | Only $0$ or $1$ | $0$ (unless $P=I$) | Only if $P = I$ | Drops a perpendicular onto a subspace; $\operatorname{tr}(P)=\operatorname{rank}(P)$ |
| **Permutation ($P$)** | Exactly one $1$ per row and col, else $0$ | Roots of unity ($|\lambda|=1$) | $+1$ or $-1$ | Always ($P^{-1}=P^\top$) | Reorders rows (left mult.) or columns (right mult.) |
| **Positive Definite ($A$)** | $A^\top = A$ and $x^\top A x > 0$ for $x \ne 0$ | All $\lambda_i > 0$ | $> 0$ (all leading principal minors $>0$) | Always | Strictly convex bowl; unique minimum in optimization |

### 13.3 Orthogonal vs Idempotent vs Projection: The Classic Comparison

Beginners frequently mix up **orthogonal** and **idempotent** matrices because both appear in projection and decomposition topics. Keep these three completely separate:

| Property | Orthogonal ($Q^\top Q = I$) | Idempotent ($A^2 = A$) | Orthogonal Projection ($P^\top = P,\; P^2 = P$) |
|---|---|---|---|
| **Core equation** | $Q^\top = Q^{-1}$ | $A^2 = A$ | $P^\top = P$ and $P^2 = P$ |
| **Is it invertible?** | **Yes, always.** | **No** (except $A = I$). | **No** (except $P = I$). |
| **Possible eigenvalues** | $|\lambda| = 1$ (e.g. $\pm 1$ or $e^{\pm i\theta}$) | Only $0$ and $1$ | Only $0$ and $1$ |
| **Effect on vector length** | Preserves length: $\|Qx\| = \|x\|$ | Can shrink, stretch, or shear | Never increases length: $\|Px\| \le \|x\|$ |
| **Must it be symmetric?** | No (rotations are not symmetric) | No (oblique projections are not symmetric) | **Yes, always.** |
| **Intersection** | What is *both* orthogonal and idempotent? | Only $I_n$! (Proof: $Q^2=Q$ and $Q$ invertible $\implies Q=I$.) | Only $I_n$. |

---

## Part 14 — Exam Strategy and Question Patterns

GATE DA tests Linear Algebra through three question types: **MCQ** (single correct option), **MSQ** (one or more correct options), and **NAT** (Numerical Answer Type, where you type a number). Understanding the common patterns saves minutes and prevents silly errors.

### 14.1 High-Frequency Question Patterns

1. **"Find the eigenvalues / trace / determinant of $A^3 + 2A - I$"**
   - **Trap:** Computing $A^3$ by multiplying matrices three times.
   - **Fast method:** Find the eigenvalues $\lambda_1, \dots, \lambda_n$ of $A$ first (or use $\operatorname{tr}(A)$ and $\det(A)$ directly). Then the eigenvalues of $p(A)$ are $p(\lambda_i)$. Trace is $\sum p(\lambda_i)$; determinant is $\prod p(\lambda_i)$.

2. **"Find the eigenvalues of a rank-1 matrix $uv^\top$"**
   - **Fast method:** A rank-1 $n\times n$ matrix $uv^\top$ has $n-1$ eigenvalues equal to $0$, and its single remaining eigenvalue is $v^\top u = \operatorname{tr}(uv^\top)$! (Check: $(uv^\top)u = u(v^\top u) = (v^\top u)u$.)

3. **"For which value of $k$ does $Ax=b$ have no solution / unique solution / infinitely many solutions?"**
   - **Fast method for square $A$:** First check $\det(A) = 0$. Whenever $\det(A) \ne 0$, there is a **unique** solution for *every* $b$. Only at the roots of $\det(A) = 0$ can you get no solution or infinitely many solutions—plug those specific $k$ values into $[A \mid b]$ and row-reduce.

4. **"Rank and nullity of a rectangular matrix or product"**
   - **Fast method:** Remember $\operatorname{rank}(A) + \operatorname{nullity}(A) = n$ (number of **columns**, not rows!). And if $A$ has a non-zero $r \times r$ minor while all $(r+1)\times(r+1)$ minors are zero, $\operatorname{rank}(A) = r$.

5. **"Check if a quadratic form or matrix is positive definite"**
   - **Fast method:** First verify the matrix is **symmetric** (if not, symmetrise $A_{\text{sym}} = \frac12(A+A^\top)$). Then apply **Sylvester's criterion** (all leading principal minors $> 0$) for $2\times2$ or $3\times3$ matrices—it is much faster than solving a cubic characteristic equation!

6. **"Idempotent / Orthogonal / Projection MSQ questions"**
   - **Fast method:** Test statements on small concrete examples like $I_2$, $\begin{bmatrix}1&0\\0&0\end{bmatrix}$ (projection), $\begin{bmatrix}1&1\\0&0\end{bmatrix}$ (idempotent but not symmetric), and $\begin{bmatrix}0&-1\\1&0\end{bmatrix}$ (orthogonal with no real eigenvalues). Counterexamples eliminate false MSQ options in seconds.

### 14.2 Ten-Second Sanity Checks Before Submitting

- **Eigenvalues:** Does $\sum \lambda_i = \operatorname{tr}(A)$ and $\prod \lambda_i = \det(A)$? If not, stop and re-check.
- **Inverse:** Multiply one row of $A$ by one column of your $A^{-1}$. You should get $1$ on the diagonal and $0$ off the diagonal.
- **Gaussian elimination / Linear system:** Plug your final $(x, y, z)$ back into *all* original equations.
- **Projection:** Check that the error $b - Pb$ is orthogonal to every column of $A$ (dot product $= 0$).
- **LU decomposition:** Multiply $L$ and $U$ back together for at least the bottom-right entry.

## Part 15 — Answers and Full Solutions

### Solutions for Part 0 (Q1–Q5)

**Q1.** Substitute $i = 1, 2, 3, 4$ into $(3i - 1)$ and add:
$$\sum_{i=1}^4 (3i - 1) = (3(1)-1) + (3(2)-1) + (3(3)-1) + (3(4)-1) = 2 + 5 + 8 + 11 = 26.$$

**Q2.** Expand the inner sum over $j=1,2$ for each $i=1,2,3$:
- For $i=1$: $(2(1)-1) + (2(1)-2) = 1 + 0 = 1$.
- For $i=2$: $(2(2)-1) + (2(2)-2) = 3 + 2 = 5$.
- For $i=3$: $(2(3)-1) + (2(3)-2) = 5 + 4 = 9$.

Total: $1 + 5 + 9 = 15$.

**Q3.** Subtract $2x$ from both sides: $3y = 6 - 2x$. Divide by $3$:
$$y = 2 - \frac{2}{3}x.$$

**Q4.**
$$(a+b)^2 = (a+b)(a+b) = a^2 + ab + ba + b^2 = a^2 + 2ab + b^2.$$
$$(a-b)(a+b) = a^2 + ab - ba - b^2 = a^2 - b^2.$$

**Q5.** Use the distance formula $\sqrt{(x_2-x_1)^2 + (y_2-y_1)^2}$:
$$d = \sqrt{(4-1)^2 + (6-2)^2} = \sqrt{3^2 + 4^2} = \sqrt{9 + 16} = \sqrt{25} = 5.$$

---

### Solutions for Part 1 (Q6–Q11)

**Q6.**
- $u+v = (2+1,\; -1+4,\; 2+(-1)) = (3, 3, 1)$.
- $3u - 2v = (6, -3, 6) - (2, 8, -2) = (4, -11, 8)$.
- $\|u\| = \sqrt{2^2 + (-1)^2 + 2^2} = \sqrt{4 + 1 + 4} = \sqrt{9} = 3$.
- $u\cdot v = 2(1) + (-1)(4) + 2(-1) = 2 - 4 - 2 = -4$.

**Q7.** First compute the norm: $\|v\| = \sqrt{3^2 + (-4)^2 + 0^2} = \sqrt{9+16} = 5$. Divide $v$ by $\|v\|$:
$$\hat{v} = \frac{1}{5}(3, -4, 0) = \left(\frac{3}{5},\; -\frac{4}{5},\; 0\right).$$

**Q8.** Compute $u\cdot v = 1(0) + 1(1) + 0(1) = 1$. Both norms are $\|u\| = \sqrt{1^2+1^2+0^2} = \sqrt{2}$ and $\|v\| = \sqrt{0^2+1^2+1^2} = \sqrt{2}$. Thus
$$\cos\theta = \frac{u\cdot v}{\|u\|\,\|v\|} = \frac{1}{\sqrt{2}\cdot\sqrt{2}} = \frac{1}{2} \implies \theta = 60^\circ = \frac{\pi}{3}\text{ rad}.$$

**Q9.** Two vectors are orthogonal iff $u\cdot v = 0$:
$$2(3) + k(1) + (-1)(4) = 6 + k - 4 = k + 2 = 0 \implies k = -2.$$

**Q10.** Let $u = (2, 3, 6)$ and $v = (x, y, z)$. Then $u\cdot v = 2x + 3y + 6z$. We have $\|u\| = \sqrt{2^2 + 3^2 + 6^2} = \sqrt{4+9+36} = \sqrt{49} = 7$, and $\|v\| = \sqrt{x^2+y^2+z^2} = \sqrt{4} = 2$. By Cauchy–Schwarz:
$$|2x + 3y + 6z| = |u\cdot v| \le \|u\|\,\|v\| = 7 \times 2 = 14.$$
The maximum value $14$ is achieved when $v$ is a positive multiple of $u$, i.e., $v = \frac{2}{7}(2,3,6) = (\frac{4}{7}, \frac{6}{7}, \frac{12}{7})$.

**Q11.** Here $u+v = (3,4)$, so $\|u+v\| = \sqrt{3^2+4^2} = 5$. Meanwhile $\|u\| = 3$ and $\|v\| = 4$, so $\|u\| + \|v\| = 7$. Clearly $5 \le 7$, verifying the triangle inequality. In general, equality $\|u+v\| = \|u\| + \|v\|$ holds if and only if one vector is a non-negative scalar multiple of the other (they point in the same direction, or one is $0$).

---

### Solutions for Part 2 (Q12–Q22)

**Q12.** A subset of $\mathbb{R}^2$ is a subspace iff it contains $(0,0)$ and is closed under addition and scalar multiplication.
- (a) $x+y=1$: Does not contain $(0,0)$ since $0+0=0\ne 1$. **Not a subspace.**
- (b) $x=2y$: Contains $(0,0)$. If $x_1=2y_1$ and $x_2=2y_2$, then $(x_1+x_2) = 2(y_1+y_2)$ and $c x_1 = 2(c y_1)$. **Yes, a subspace** (a line through the origin).
- (c) $x^2+y^2=1$: Does not contain $(0,0)$ ($0 \ne 1$). **Not a subspace.**
- (d) $xy=0$: Contains $(0,0)$ and is closed under scaling, *but not closed under addition*: $(1,0)$ and $(0,1)$ both satisfy $xy=0$, yet their sum $(1,1)$ has $1\cdot 1 = 1 \ne 0$. **Not a subspace.**

**Q13.** We need scalars $c_1, c_2$ such that $c_1(1,2) + c_2(2,1) = (3,5)$, i.e.:
$$c_1 + 2c_2 = 3, \qquad 2c_1 + c_2 = 5.$$
From the first equation, $c_1 = 3 - 2c_2$. Substitute into the second: $2(3-2c_2) + c_2 = 5 \implies 6 - 3c_2 = 5 \implies c_2 = \frac{1}{3}$, and $c_1 = 3 - \frac{2}{3} = \frac{7}{3}$.
Check: $\frac{7}{3}(1,2) + \frac{1}{3}(2,1) = (\frac{9}{3}, \frac{15}{3}) = (3,5)$. **Yes**, it is in the span.

**Q14.** Three vectors in $\mathbb{R}^3$ are linearly dependent iff the determinant of the matrix formed by them is $0$:
$$\det\begin{bmatrix}1&1&1\\1&2&3\\2&3&k\end{bmatrix} = 1(2k-9) - 1(k-6) + 1(3-4) = 2k - 9 - k + 6 - 1 = k - 4.$$
Setting $k - 4 = 0$ gives $k = 4$. (Notice $(2,3,4) = (1,1,1) + (1,2,3)$.)

**Q15.** In $x+y+z=0$, $y$ and $z$ are free variables and $x = -y - z$:
$$\begin{bmatrix}x\\y\\z\end{bmatrix} = \begin{bmatrix}-y-z\\y\\z\end{bmatrix} = y\begin{bmatrix}-1\\1\\0\end{bmatrix} + z\begin{bmatrix}-1\\0\\1\end{bmatrix}.$$
The two vectors $(-1,1,0)$ and $(-1,0,1)$ are not scalar multiples of each other, so they are linearly independent and span the solution space. **Basis:** $\{(-1,1,0), (-1,0,1)\}$; **dimension:** $2$.

**Q16.** No. Notice $(1,1,0) = (1,0,0) + (0,1,0)$, so the three vectors are linearly dependent (and their third coordinate is always $0$, so they cannot span $\mathbb{R}^3$). Thus they are **not** a basis of $\mathbb{R}^3$.

**Q17.**
- A general $2\times2$ symmetric matrix has the form $\begin{bmatrix}a&b\\b&c\end{bmatrix} = a\begin{bmatrix}1&0\\0&0\end{bmatrix} + b\begin{bmatrix}0&1\\1&0\end{bmatrix} + c\begin{bmatrix}0&0\\0&1\end{bmatrix}$. There are $3$ independent parameters ($a,b,c$), so **dimension $= 3$**.
- A general $2\times2$ skew-symmetric matrix has $A^\top = -A$, forcing diagonal entries to be $0$ and $a_{21} = -a_{12}$: $\begin{bmatrix}0&b\\-b&0\end{bmatrix} = b\begin{bmatrix}0&1\\-1&0\end{bmatrix}$. There is $1$ parameter ($b$), so **dimension $= 1$**.

**Q18.** Solve $c_1(1,0,1) + c_2(0,1,1) = (2,1,3)$. Comparing the first two coordinates immediately forces $c_1 = 2$ and $c_2 = 1$. Now check the third coordinate: $c_1(1) + c_2(1) = 2 + 1 = 3$, which matches! **Yes**, $(2,1,3) = 2(1,0,1) + 1(0,1,1)$ lies in the span.

**Q19.** We need a third vector $v \in \mathbb{R}^3$ that is not a linear combination of $(1,1,0)$ and $(0,0,1)$. Any linear combination $a(1,1,0) + b(0,0,1) = (a,a,b)$ has its first two coordinates equal. Pick any vector whose first two coordinates are unequal, e.g. $(1,0,0)$. Check: $\det\begin{bmatrix}1&0&1\\1&0&0\\0&1&0\end{bmatrix} = 1 \ne 0$. So $\{(1,1,0), (0,0,1), (1,0,0)\}$ is a basis of $\mathbb{R}^3$.

**Q20.** Let $W = \{A \in M_{2\times2} : \operatorname{tr}(A) = 0\}$.
- Zero matrix: $\operatorname{tr}(O) = 0+0 = 0 \implies O \in W$.
- Closure under addition: $\operatorname{tr}(A+B) = \operatorname{tr}(A) + \operatorname{tr}(B) = 0 + 0 = 0$.
- Closure under scalar multiplication: $\operatorname{tr}(cA) = c\operatorname{tr}(A) = c\cdot 0 = 0$.
Thus $W$ is a subspace. Every $A \in W$ has $a_{22} = -a_{11}$, so
$$A = \begin{bmatrix}a&b\\c&-a\end{bmatrix} = a\begin{bmatrix}1&0\\0&-1\end{bmatrix} + b\begin{bmatrix}0&1\\0&0\end{bmatrix} + c\begin{bmatrix}0&0\\1&0\end{bmatrix}.$$
These three matrices are linearly independent, forming a **basis** of dimension $3$.

**Q21.** **No.** Take $A = \begin{bmatrix}1&0\\0&0\end{bmatrix}$ and $B = \begin{bmatrix}0&0\\0&1\end{bmatrix}$. Both have determinant $0$, so both are in the set. However, $A + B = \begin{bmatrix}1&0\\0&1\end{bmatrix} = I_2$, which has $\det(I_2) = 1 \ne 0$. The set is not closed under addition, so it is not a subspace.

**Q22.** Solve $c_1(1,1) + c_2(1,2) = (5,7)$:
$$c_1 + c_2 = 5, \qquad c_1 + 2c_2 = 7.$$
Subtract the first from the second: $c_2 = 2$. Then $c_1 = 5 - 2 = 3$. The coordinate vector is $(3, 2)^\top$.

---

### Solutions for Part 3 (Q23–Q32)

**Q23.**
$$AB = \begin{bmatrix}1&2\\3&4\end{bmatrix}\begin{bmatrix}0&1\\1&0\end{bmatrix} = \begin{bmatrix}2&1\\4&3\end{bmatrix}, \qquad BA = \begin{bmatrix}0&1\\1&0\end{bmatrix}\begin{bmatrix}1&2\\3&4\end{bmatrix} = \begin{bmatrix}3&4\\1&2\end{bmatrix}.$$
No, $AB \ne BA$. ($B$ swaps columns when on the right, and swaps rows when on the left.)

**Q24.** For $A$ to be symmetric, $A_{12} = A_{21}$, so $k = 3$.

**Q25.** $\det(A) = 4(6) - 7(2) = 24 - 14 = 10 \ne 0$. Using the $2\times2$ formula:
$$A^{-1} = \frac{1}{10}\begin{bmatrix}6&-7\\-2&4\end{bmatrix} = \begin{bmatrix}0.6&-0.7\\-0.2&0.4\end{bmatrix}.$$

**Q26.** Let $A = \begin{bmatrix}1&2&3\\0&1&4\\5&6&0\end{bmatrix}$. First, $\det(A) = 1(0-24) - 2(0-20) + 3(0-5) = -24 + 40 - 15 = 1$.
Now compute the 9 cofactors $C_{ij} = (-1)^{i+j}M_{ij}$:
- $C_{11} = +(0-24) = -24$, $\quad C_{12} = -(0-20) = 20$, $\quad C_{13} = +(0-5) = -5$.
- $C_{21} = -(0-18) = 18$, $\quad C_{22} = +(0-15) = -15$, $\quad C_{23} = -(6-10) = 4$.
- $C_{31} = +(8-3) = 5$, $\quad C_{32} = -(4-0) = -4$, $\quad C_{33} = +(1-0) = 1$.

The adjugate is the transpose of the cofactor matrix, and since $\det(A)=1$:
$$A^{-1} = \operatorname{adj}(A) = \begin{bmatrix}-24&18&5\\20&-15&-4\\-5&4&1\end{bmatrix}.$$
*(Check row 1 of $A$ times col 1 of $A^{-1}$: $1(-24)+2(20)+3(-5) = -24+40-15 = 1$ ✓.)*

**Q27.** Write as $Ax = b$ with $A = \begin{bmatrix}2&1\\1&3\end{bmatrix}$ and $b = \begin{bmatrix}5\\10\end{bmatrix}$. Here $\det(A) = 2(3)-1(1) = 5$, so
$$A^{-1} = \frac{1}{5}\begin{bmatrix}3&-1\\-1&2\end{bmatrix}, \qquad x = A^{-1}b = \frac{1}{5}\begin{bmatrix}3&-1\\-1&2\end{bmatrix}\begin{bmatrix}5\\10\end{bmatrix} = \frac{1}{5}\begin{bmatrix}5\\15\end{bmatrix} = \begin{bmatrix}1\\3\end{bmatrix}.$$
So $x = 1, y = 3$.

**Q28.**
$$AB = \begin{bmatrix}1&2\\3&4\end{bmatrix}\begin{bmatrix}1&0\\2&1\end{bmatrix} = \begin{bmatrix}5&2\\11&4\end{bmatrix} \implies (AB)^\top = \begin{bmatrix}5&11\\2&4\end{bmatrix}.$$
$$B^\top A^\top = \begin{bmatrix}1&2\\0&1\end{bmatrix}\begin{bmatrix}1&3\\2&4\end{bmatrix} = \begin{bmatrix}5&11\\2&4\end{bmatrix}.$$
They are equal.

**Q29.** Take $A = \begin{bmatrix}1&0\\0&0\end{bmatrix}$ and $B = \begin{bmatrix}0&1\\0&0\end{bmatrix}$. Then $A+B = \begin{bmatrix}1&1\\0&0\end{bmatrix}$, so
$$(A+B)^2 = \begin{bmatrix}1&1\\0&0\end{bmatrix}\begin{bmatrix}1&1\\0&0\end{bmatrix} = \begin{bmatrix}1&1\\0&0\end{bmatrix}.$$
Meanwhile, $A^2 = A$, $B^2 = O$, $AB = B$, and $BA = O$. Thus
$$A^2 + 2AB + B^2 = \begin{bmatrix}1&0\\0&0\end{bmatrix} + 2\begin{bmatrix}0&1\\0&0\end{bmatrix} + O = \begin{bmatrix}1&2\\0&0\end{bmatrix} \ne (A+B)^2.$$
The true identity is $(A+B)^2 = A^2 + AB + BA + B^2$, which equals $A^2 + 2AB + B^2$ only when $AB = BA$.

**Q30.**
$$N^2 = \begin{bmatrix}0&1\\0&0\end{bmatrix}\begin{bmatrix}0&1\\0&0\end{bmatrix} = \begin{bmatrix}0&0\\0&0\end{bmatrix} = O.$$
Since $N^2 = O$, notice $(I+N)(I-N) = I - N^2 = I$. Therefore
$$(I+N)^{-1} = I - N = \begin{bmatrix}1&-1\\0&1\end{bmatrix}.$$

**Q31.** For a block diagonal matrix, $A^2 = \begin{bmatrix}P^2&O\\O&Q^2\end{bmatrix}$.
$$P^2 = \begin{bmatrix}1&2\\0&1\end{bmatrix}\begin{bmatrix}1&2\\0&1\end{bmatrix} = \begin{bmatrix}1&4\\0&1\end{bmatrix}, \qquad Q^2 = [4].$$
Thus $A^2 = \begin{bmatrix}1&4&0\\0&1&0\\0&0&4\end{bmatrix}$.

**Q32.** Example: $A = \begin{bmatrix}0&1\\0&0\end{bmatrix} \ne O$, and $A^2 = O$. If $A$ were invertible, multiplying $A^2 = O$ on the left by $A^{-1}$ would give $A^{-1}A^2 = A^{-1}O \implies A = O$, a contradiction! (Alternatively, $(\det A)^2 = \det(A^2) = \det(O) = 0 \implies \det A = 0$, so $A$ is singular.)

---

### Solutions for Part 4 (Q33–Q40)

**Q33.**
- **Symmetric:** $P_{ij} = P_{ji}$ by inspection, so $P^\top = P$.
- **Idempotent:** Let $u = (1,2,2)^\top$, so $u^\top u = 1+4+4 = 9$ and $P = \frac{1}{9}uu^\top$. Then
  $$P^2 = \frac{1}{81}u(u^\top u)u^\top = \frac{9}{81}uu^\top = \frac{1}{9}uu^\top = P.$$
- **Rank, trace, eigenvalues:** Since $P = \frac{1}{9}uu^\top$ is a non-zero outer product, $\operatorname{rank}(P) = 1$. Its trace is $\frac{1+4+4}{9} = 1$. Because $P$ is $3\times3$ idempotent of rank $1$, its eigenvalues are $1, 0, 0$.

**Q34.**
- **Idempotent:** $A^2 = \frac{1}{4}\begin{bmatrix}1&1\\1&1\end{bmatrix}\begin{bmatrix}1&1\\1&1\end{bmatrix} = \frac{1}{4}\begin{bmatrix}2&2\\2&2\end{bmatrix} = \frac{1}{2}\begin{bmatrix}1&1\\1&1\end{bmatrix} = A$.
- **Not orthogonal:** $A^\top A = A^2 = A \ne I_2$ (also $\det(A) = 0 \ne \pm 1$).

**Q35.**
$$R(\theta)^\top R(\theta) = \begin{bmatrix}\cos\theta&\sin\theta\\-\sin\theta&\cos\theta\end{bmatrix}\begin{bmatrix}\cos\theta&-\sin\theta\\\sin\theta&\cos\theta\end{bmatrix} = \begin{bmatrix}\cos^2\theta+\sin^2\theta & 0 \\ 0 & \sin^2\theta+\cos^2\theta\end{bmatrix} = \begin{bmatrix}1&0\\0&1\end{bmatrix} = I_2.$$
And $\det R(\theta) = \cos^2\theta - (-\sin^2\theta) = \cos^2\theta + \sin^2\theta = 1$.

**Q36.** Check the columns of $Q$ (multiplied by $3$): $v_1=(1,2,-2)^\top$, $v_2=(2,1,2)^\top$, $v_3=(2,-2,-1)^\top$.
- Squared lengths: $\|v_1\|^2 = 1+4+4=9$, $\|v_2\|^2 = 4+1+4=9$, $\|v_3\|^2 = 4+4+1=9$. Dividing by $3$ makes each column a unit vector.
- Dot products: $v_1\cdot v_2 = 2+2-4=0$; $v_1\cdot v_3 = 2-4+2=0$; $v_2\cdot v_3 = 4-2-2=0$.
Since the columns are orthonormal, $Q^\top Q = I_3$, so $Q$ is orthogonal.
For $\det Q$:
$$\det Q = \frac{1}{27}\det\begin{bmatrix}1&2&2\\2&1&-2\\-2&2&-1\end{bmatrix} = \frac{1}{27}\big[1(-1+4) - 2(-2-4) + 2(4+2)\big] = \frac{1}{27}(3 + 12 + 12) = \frac{27}{27} = 1.$$

**Q37.** For a diagonal matrix $D = \begin{bmatrix}k&0\\0&1/k\end{bmatrix}$ to be orthogonal, we need $D^\top D = I_2$:
$$\begin{bmatrix}k^2&0\\0&1/k^2\end{bmatrix} = \begin{bmatrix}1&0\\0&1\end{bmatrix} \implies k^2 = 1 \implies k = 1 \text{ or } k = -1.$$

**Q38.** Let $A^2 = A$ and $Ax = \lambda x$ with $x \ne 0$. Apply $A$ again:
$$A^2 x = A(\lambda x) = \lambda(Ax) = \lambda^2 x.$$
Since $A^2 = A$, we have $\lambda^2 x = \lambda x \implies (\lambda^2 - \lambda)x = 0$. Since $x \ne 0$, $\lambda^2 - \lambda = \lambda(\lambda - 1) = 0$, so $\lambda \in \{0, 1\}$.
For a $3\times3$ idempotent matrix of rank $2$, its eigenvalues are $1, 1, 0$ (the number of $1$s equals the rank, since $A$ is diagonalisable over $\mathbb{C}$ with eigenvalues $0,1$). Therefore $\operatorname{tr}(A) = 1 + 1 + 0 = 2$.

**Q39.** Here $u^\top u = 1^2+1^2+0^2 = 2$, so
$$P = I_3 - \frac{1}{2}\begin{bmatrix}1&1&0\\1&1&0\\0&0&0\end{bmatrix} = \begin{bmatrix}1/2&-1/2&0\\-1/2&1/2&0\\0&0&1\end{bmatrix}.$$
Check idempotence:
$$P^2 = \left(I - \frac{uu^\top}{u^\top u}\right)^2 = I - 2\frac{uu^\top}{u^\top u} + \frac{u(u^\top u)u^\top}{(u^\top u)^2} = I - 2\frac{uu^\top}{u^\top u} + \frac{uu^\top}{u^\top u} = I - \frac{uu^\top}{u^\top u} = P.$$
Geometrically, $\frac{uu^\top}{u^\top u}$ projects onto the line spanned by $u=(1,1,0)$, so $P = I - \frac{uu^\top}{u^\top u}$ **projects every vector orthogonally onto the plane $x+y=0$** (the plane perpendicular to $u$).

**Q40.** Using block multiplication:
$$\begin{bmatrix}I&B\\O&I\end{bmatrix}\begin{bmatrix}I&B\\O&I\end{bmatrix} = \begin{bmatrix}I^2+BO & IB+BI \\ OI+IO & OB+I^2\end{bmatrix} = \begin{bmatrix}I&2B\\O&I\end{bmatrix}.$$
Since the matrix is upper block-triangular with $I$ on both diagonal blocks, its determinant is $\det(I)\cdot\det(I) = 1\cdot 1 = 1$ (equivalently, it is upper triangular with all diagonal entries $1$).

---

### Solutions for Part 5 (Q41–Q46)

**Q41.** Expand along row 2 (which has a $0$):
$$\det = -1\begin{vmatrix}-1&3\\1&-1\end{vmatrix} + 0 - 2\begin{vmatrix}2&-1\\4&1\end{vmatrix} = -1(1-3) - 2(2 - (-4)) = -1(-2) - 2(6) = 2 - 12 = -10.$$
Check by Sarrus:
- Down-right diagonals: $(2)(0)(-1) + (-1)(2)(4) + (3)(1)(1) = 0 - 8 + 3 = -5$.
- Up-right diagonals: $(4)(0)(3) + (1)(2)(2) + (-1)(1)(-1) = 0 + 4 + 1 = 5$.
- Difference: $-5 - 5 = -10$ ✓.

**Q42.** The matrix is upper triangular, so its determinant is the product of its diagonal entries:
$$\det = (2)(3)(-1) = -6.$$

**Q43.** Since $A$ is $3\times3$ ($n=3$) and $\det A = 5$:
- $\det(2A) = 2^3 \det A = 8 \times 5 = 40$.
- $\det(A^{-1}) = \frac{1}{\det A} = \frac{1}{5}$.
- $\det(A^\top) = \det A = 5$.
- $\det(A^3) = (\det A)^3 = 5^3 = 125$.
- $\det(-A) = (-1)^3 \det A = -5$.

**Q44.** A square matrix is singular iff $\det = 0$:
$$1(\lambda) - 2(3) = \lambda - 6 = 0 \implies \lambda = 6.$$

**Q45.** Compute directly (subtracting row 1 from rows 2 and 3):
$$\begin{vmatrix}1&1&1\\1&2&3\\1&4&9\end{vmatrix} = \begin{vmatrix}1&1&1\\0&1&2\\0&3&8\end{vmatrix} = 1(8 - 6) = 2.$$
This is a $3\times3$ **Vandermonde determinant** with nodes $x_1=1, x_2=2, x_3=3$. Its determinant is a degree-3 polynomial in $(x_1, x_2, x_3)$ that vanishes whenever any two nodes are equal (since two columns become identical), so it must be divisible by $(x_2-x_1)(x_3-x_1)(x_3-x_2) = (2-1)(3-1)(3-2) = 1\cdot 2\cdot 1 = 2$, and comparing the leading $1\cdot x_2 \cdot x_3^2$ term gives coefficient $1$.

**Q46.** With one vertex at $(0,0)$, the triangle area is $\frac{1}{2}|\det\begin{bmatrix}3&1\\1&2\end{bmatrix}|$:
$$\text{Area} = \frac{1}{2}|3(2) - 1(1)| = \frac{1}{2}|6 - 1| = \frac{5}{2} = 2.5.$$

---

### Solutions for Part 6 (Q47–Q53)

**Q47.** Form the augmented matrix and apply Gaussian elimination:
$$\left[\begin{array}{ccc|c}1&1&1&6\\2&-1&1&3\\1&2&-1&2\end{array}\right] \xrightarrow{R_2\leftarrow R_2-2R_1,\; R_3\leftarrow R_3-R_1} \left[\begin{array}{ccc|c}1&1&1&6\\0&-3&-1&-9\\0&1&-2&-4\end{array}\right].$$
Swap $R_2$ and $R_3$ for a clean pivot $1$:
$$\left[\begin{array}{ccc|c}1&1&1&6\\0&1&-2&-4\\0&-3&-1&-9\end{array}\right] \xrightarrow{R_3\leftarrow R_3+3R_2} \left[\begin{array}{ccc|c}1&1&1&6\\0&1&-2&-4\\0&0&-7&-21\end{array}\right].$$
Back-substitute:
- $-7z = -21 \implies z = 3$.
- $y - 2(3) = -4 \implies y = 2$.
- $x + 2 + 3 = 6 \implies x = 1$.

Solution: $(x, y, z) = (1, 2, 3)$.

**Q48.** Multiply the first equation by $2$: $2x + 2y = 4$. The second equation states $2x + 2y = 5$. Subtracting gives $0 = 1$, a contradiction. In row-reduction terms, $[A\mid b] \to \begin{bmatrix}1&1&|&2\\0&0&|&1\end{bmatrix}$, which has a pivot in the augmented column. Hence the system is **inconsistent** (two parallel lines that never meet).

**Q49.** The second equation is $2$ times the first, so row reduction gives $\begin{bmatrix}1&1&1&|&3\\0&0&0&|&0\end{bmatrix}$. Variables $y, z$ are free ($y=s, z=t$), and $x = 3 - s - t$:
$$\begin{bmatrix}x\\y\\z\end{bmatrix} = \begin{bmatrix}3\\0\\0\end{bmatrix} + s\begin{bmatrix}-1\\1\\0\end{bmatrix} + t\begin{bmatrix}-1\\0\\1\end{bmatrix}, \quad s, t \in \mathbb{R}.$$
Geometrically, this is a **plane** in $\mathbb{R}^3$ passing through $(3,0,0)$ with normal vector $(1,1,1)$.

**Q50.**
$$\begin{bmatrix}1&2&3\\2&4&7\end{bmatrix} \xrightarrow{R_2\leftarrow R_2-2R_1} \begin{bmatrix}1&2&3\\0&0&1\end{bmatrix} \xrightarrow{R_1\leftarrow R_1-3R_2} \begin{bmatrix}1&2&0\\0&0&1\end{bmatrix}.$$
This is the RREF. The leading $1$s are in **column 1 and column 3**, so the pivot columns are **columns 1 and 3** (column 2 is free).

**Q51.** A homogeneous square system $Ax=0$ has a non-trivial solution iff $\det(A) = 0$:
$$\det\begin{bmatrix}1&k\\k&4\end{bmatrix} = 4 - k^2 = 0 \implies k = 2 \text{ or } k = -2.$$

**Q52.** Here $\det(A) = k^2 - 1 = (k-1)(k+1)$.
- **Unique solution:** $\det(A) \ne 0 \iff k \ne 1$ and $k \ne -1$.
- **Check $k = 1$:** Both equations become $x + y = 1$ (identical lines), so there are **infinitely many solutions**.
- **Check $k = -1$:** The equations become $-x + y = 1$ and $x - y = 1$. Adding them gives $0 = 2$, so there is **no solution** (parallel distinct lines).

**Q53.** With $3$ unknowns and $\operatorname{rank}(A) = \operatorname{rank}([A\mid b]) = 2$, the nullity is $3 - 2 = 1$ (one free parameter). Geometrically, the three planes intersect along a **single straight line** in $\mathbb{R}^3$.

---

### Solutions for Part 7 (Q54–Q58)

**Q54.** Row-reduce $A$:
$$\begin{bmatrix}1&2&3\\2&4&6\\1&1&1\end{bmatrix} \xrightarrow{R_2\leftarrow R_2-2R_1,\; R_3\leftarrow R_3-R_1} \begin{bmatrix}1&2&3\\0&0&0\\0&-1&-2\end{bmatrix} \xrightarrow{R_2 \leftrightarrow R_3} \begin{bmatrix}1&2&3\\0&-1&-2\\0&0&0\end{bmatrix}.$$
There are $2$ non-zero rows (2 pivots), so $\operatorname{rank}(A) = 2$.

**Q55.** By the rank-nullity theorem, $\operatorname{rank}(A) + \operatorname{nullity}(A) = n$ (number of columns $= 5$):
- $\operatorname{nullity}(A) = 5 - 2 = 3$.
- $\dim(\operatorname{Col}(A)) = \operatorname{rank}(A) = 2$.

**Q56.** Row-reduce: $\begin{bmatrix}1&2&3\\2&4&6\end{bmatrix} \xrightarrow{R_2\leftarrow R_2-2R_1} \begin{bmatrix}1&2&3\\0&0&0\end{bmatrix}$.
Pivot is in column 1 ($x_1$); columns 2 and 3 ($x_2, x_3$) are free. From $x_1 + 2x_2 + 3x_3 = 0$, we get $x_1 = -2x_2 - 3x_3$:
$$\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix} = x_2\begin{bmatrix}-2\\1\\0\end{bmatrix} + x_3\begin{bmatrix}-3\\0\\1\end{bmatrix}.$$
**Basis for null space:** $\{(-2,1,0)^\top, (-3,0,1)^\top\}$; **nullity $= 2$**.

**Q57.** Here $n = 4$ and $\operatorname{rank}(A) = 3$, so $\operatorname{nullity}(A) = 4 - 3 = 1$. The solution set of $Ax = 0$ is a **1-dimensional subspace** (a line through the origin in $\mathbb{R}^4$).

**Q58.** Since $\operatorname{rank}(A) = \operatorname{rank}([A\mid b]) = 2$, the system is consistent. With $n = 3$ unknowns, the number of free parameters is $\operatorname{nullity}(A) = 3 - 2 = 1$. Because there is at least one free parameter, there are **infinitely many solutions** (forming a line in $\mathbb{R}^3$ with $1$ free parameter).

---

### Solutions for Part 8 (Q59–Q65)

**Q59.** Characteristic equation $\det(A - \lambda I) = 0$:
$$(4-\lambda)(3-\lambda) - 2(1) = \lambda^2 - 7\lambda + 10 = (\lambda - 5)(\lambda - 2) = 0 \implies \lambda_1 = 5,\; \lambda_2 = 2.$$
- Check trace & det: $\lambda_1 + \lambda_2 = 5+2 = 7 = \operatorname{tr}(A)$ ✓; $\lambda_1\lambda_2 = 5\cdot 2 = 10 = 12-2 = \det(A)$ ✓.
- For $\lambda_1 = 5$: $(A-5I)v = \begin{bmatrix}-1&1\\2&-2\end{bmatrix}\begin{bmatrix}x\\y\end{bmatrix} = 0 \implies x=y \implies v_1 = \begin{bmatrix}1\\1\end{bmatrix}$.
- For $\lambda_2 = 2$: $(A-2I)v = \begin{bmatrix}2&1\\2&1\end{bmatrix}\begin{bmatrix}x\\y\end{bmatrix} = 0 \implies 2x+y=0 \implies v_2 = \begin{bmatrix}1\\-2\end{bmatrix}$.

**Q60.** Characteristic equation:
$$\det\begin{bmatrix}-\lambda&1\\-2&-3-\lambda\end{bmatrix} = \lambda(\lambda+3) + 2 = \lambda^2 + 3\lambda + 2 = (\lambda+1)(\lambda+2) = 0 \implies \lambda_1 = -1,\; \lambda_2 = -2.$$
- For $\lambda_1 = -1$: $(A+I)v = \begin{bmatrix}1&1\\-2&-2\end{bmatrix}v = 0 \implies v_1 = \begin{bmatrix}1\\-1\end{bmatrix}$.
- For $\lambda_2 = -2$: $(A+2I)v = \begin{bmatrix}2&1\\-2&-1\end{bmatrix}v = 0 \implies v_2 = \begin{bmatrix}1\\-2\end{bmatrix}$.

**Q61.** $A$ is upper triangular, so its eigenvalues are its diagonal entries: $\lambda = 2$ (algebraic multiplicity $2$) and $\lambda = 3$ (algebraic multiplicity $1$).
For $\lambda = 2$:
$$A - 2I = \begin{bmatrix}0&1&0\\0&0&0\\0&0&1\end{bmatrix}.$$
This matrix has $2$ pivots (in columns 2 and 3), so $\operatorname{rank}(A-2I) = 2$ and $\operatorname{nullity}(A-2I) = 3 - 2 = 1$. Thus the **geometric multiplicity of $\lambda = 2$ is $1$**. Since geometric multiplicity ($1$) $<$ algebraic multiplicity ($2$), $A$ is **not diagonalisable**.

**Q62.** Given eigenvalues $1, 2, 3$:
- $\det(A) = 1 \times 2 \times 3 = 6$.
- $\operatorname{tr}(A) = 1 + 2 + 3 = 6$.
- Eigenvalues of $A^{-1}$: $1, \frac{1}{2}, \frac{1}{3}$.
- Eigenvalues of $A^2$: $1^2, 2^2, 3^2 = 1, 4, 9$.
- Eigenvalues of $A + 2I$: $1+2, 2+2, 3+2 = 3, 4, 5$.
- Eigenvalues of $A^\top$: $1, 2, 3$ (same as $A$).

**Q63.** From Q59, $\lambda_1=5, v_1=(1,1)^\top$ and $\lambda_2=2, v_2=(1,-2)^\top$. Set
$$P = \begin{bmatrix}1&1\\1&-2\end{bmatrix}, \qquad D = \begin{bmatrix}5&0\\0&2\end{bmatrix}.$$
Verify $AP = PD$:
$$AP = \begin{bmatrix}4&1\\2&3\end{bmatrix}\begin{bmatrix}1&1\\1&-2\end{bmatrix} = \begin{bmatrix}5&2\\5&-4\end{bmatrix}, \qquad PD = \begin{bmatrix}1&1\\1&-2\end{bmatrix}\begin{bmatrix}5&0\\0&2\end{bmatrix} = \begin{bmatrix}5&2\\5&-4\end{bmatrix}.$$
They match! (So $A = PDP^{-1}$.)

**Q64.** For $A = \begin{bmatrix}2&1\\1&2\end{bmatrix}$, $\det(A-\lambda I) = (2-\lambda)^2 - 1 = (\lambda-3)(\lambda-1) = 0 \implies \lambda_1=3, \lambda_2=1$.
- For $\lambda_1=3$: $(A-3I)v = \begin{bmatrix}-1&1\\1&-1\end{bmatrix}v=0 \implies$ unit eigenvector $q_1 = \frac{1}{\sqrt{2}}\begin{bmatrix}1\\1\end{bmatrix}$.
- For $\lambda_2=1$: $(A-I)v = \begin{bmatrix}1&1\\1&1\end{bmatrix}v=0 \implies$ unit eigenvector $q_2 = \frac{1}{\sqrt{2}}\begin{bmatrix}1\\-1\end{bmatrix}$.

Spectral decomposition $A = \lambda_1 q_1 q_1^\top + \lambda_2 q_2 q_2^\top$:
$$A = 3\cdot\frac{1}{2}\begin{bmatrix}1&1\\1&1\end{bmatrix} + 1\cdot\frac{1}{2}\begin{bmatrix}1&-1\\-1&1\end{bmatrix}.$$

**Q65.** Suppose $Av_1 = \lambda_1 v_1$ and $Av_2 = \lambda_2 v_2$ with $\lambda_1 \ne \lambda_2$ and $v_1, v_2 \ne 0$. Suppose $c_1 v_1 + c_2 v_2 = 0$ (*).
1. Multiply (*) by $A$: $c_1 \lambda_1 v_1 + c_2 \lambda_2 v_2 = 0$.
2. Multiply (*) by $\lambda_2$: $c_1 \lambda_2 v_1 + c_2 \lambda_2 v_2 = 0$.
Subtract (2) from (1): $c_1(\lambda_1 - \lambda_2)v_1 = 0$. Since $\lambda_1 \ne \lambda_2$ and $v_1 \ne 0$, we must have $c_1 = 0$. Substituting back into (*) gives $c_2 v_2 = 0 \implies c_2 = 0$. Thus $v_1, v_2$ are linearly independent.

---

### Solutions for Part 9 (Q66–Q70)

**Q66.** $Q = x^2 + 2xy + y^2 = \begin{bmatrix}x&y\end{bmatrix}\begin{bmatrix}1&1\\1&1\end{bmatrix}\begin{bmatrix}x\\y\end{bmatrix}$. The symmetric matrix $A = \begin{bmatrix}1&1\\1&1\end{bmatrix}$ has $\operatorname{tr}(A)=2$ and $\det(A)=0$, so its eigenvalues are $\lambda_1 = 2 > 0$ and $\lambda_2 = 0$. Since all eigenvalues are $\ge 0$ and one is $0$, $Q$ is **positive semidefinite** (indeed $Q = (x+y)^2 \ge 0$, vanishing along $x=-y$).

**Q67.** $A = \begin{bmatrix}1&2\\2&1\end{bmatrix}$. Its characteristic equation is $(1-\lambda)^2 - 4 = 0 \implies \lambda = 3$ and $\lambda = -1$. Since one eigenvalue is positive and one is negative, $Q$ is **indefinite**.

**Q68.** $A = \begin{bmatrix}2&-1\\-1&2\end{bmatrix}$.
- Eigenvalues: $(2-\lambda)^2 - 1 = 0 \implies \lambda_1 = 3 > 0, \lambda_2 = 1 > 0$.
- Sylvester's criterion: $\Delta_1 = 2 > 0$ and $\Delta_2 = \det(A) = 4 - 1 = 3 > 0$.
Both confirm $Q$ is **positive definite**.

**Q69.** Matrix is $A = \begin{bmatrix}1&k\\k&4\end{bmatrix}$. By Sylvester's criterion, $A$ is positive definite iff $\Delta_1 = 1 > 0$ (holds) and $\Delta_2 = 4 - k^2 > 0$. Thus $k^2 < 4$, i.e., **$-2 < k < 2$**.

**Q70.** Check the leading principal minors of $A = \begin{bmatrix}1&0&0\\0&2&1\\0&1&2\end{bmatrix}$:
- $\Delta_1 = 1 > 0$.
- $\Delta_2 = \det\begin{bmatrix}1&0\\0&2\end{bmatrix} = 2 > 0$.
- $\Delta_3 = \det(A) = 1(4 - 1) = 3 > 0$.
All leading principal minors are strictly positive, so the form is **positive definite**.

---

### Solutions for Part 10 (Q71–Q75)

**Q71.** Eliminate entry $(2,1)$ using multiplier $m_{21} = \frac{4}{2} = 2$: $R_2 \leftarrow R_2 - 2R_1$:
$$U = \begin{bmatrix}2&1\\0&1\end{bmatrix}, \qquad L = \begin{bmatrix}1&0\\2&1\end{bmatrix}.$$
Verify: $LU = \begin{bmatrix}1&0\\2&1\end{bmatrix}\begin{bmatrix}2&1\\0&1\end{bmatrix} = \begin{bmatrix}2&1\\4&3\end{bmatrix}$ ✓.

**Q72.** Perform Gaussian elimination without row swaps:
1. $m_{21} = 2/1 = 2$, $m_{31} = 3/1 = 3$:
   $$\begin{bmatrix}1&2&3\\0&1&2\\0&2&5\end{bmatrix}.$$
2. $m_{32} = 2/1 = 2$:
   $$U = \begin{bmatrix}1&2&3\\0&1&2\\0&0&1\end{bmatrix}, \qquad L = \begin{bmatrix}1&0&0\\2&1&0\\3&2&1\end{bmatrix}.$$
Verify: $LU = \begin{bmatrix}1&2&3\\2&5&8\\3&8&14\end{bmatrix}$ ✓.

**Q73.** Multiplying on the left by $P$ **swaps row 1 and row 2**:
$$P\begin{bmatrix}1&2\\3&4\\5&6\end{bmatrix} = \begin{bmatrix}3&4\\1&2\\5&6\end{bmatrix}.$$
Swapping rows 1 and 2 twice restores the original matrix, so $P^2 = I_3$. Since $P$ is formed by a single row swap from $I_3$, $\det(P) = -1$.

**Q74.**
(a) $A = \begin{bmatrix}1&1\\1&1\end{bmatrix}$ is symmetric with $A^\top A = \begin{bmatrix}2&2\\2&2\end{bmatrix}$, which has eigenvalues $4$ and $0$. Thus singular values are $\sigma_1 = \sqrt{4} = 2$ and $\sigma_2 = 0$.
Right singular vectors (unit eigenvectors of $A^\top A$): $v_1 = \frac{1}{\sqrt{2}}(1,1)^\top$, $v_2 = \frac{1}{\sqrt{2}}(1,-1)^\top$.
Left singular vectors: $u_1 = \frac{1}{\sigma_1}Av_1 = \frac{1}{2}\cdot\frac{1}{\sqrt{2}}(2,2)^\top = \frac{1}{\sqrt{2}}(1,1)^\top$, and $u_2 = \frac{1}{\sqrt{2}}(1,-1)^\top$ (unit vector orthogonal to $u_1$).
$$A = U\Sigma V^\top = \frac{1}{\sqrt{2}}\begin{bmatrix}1&1\\1&-1\end{bmatrix}\begin{bmatrix}2&0\\0&0\end{bmatrix}\frac{1}{\sqrt{2}}\begin{bmatrix}1&1\\1&-1\end{bmatrix}.$$

(b) $A = \begin{bmatrix}3&0\\0&-2\end{bmatrix}$. Here $A^\top A = \begin{bmatrix}9&0\\0&4\end{bmatrix}$, with eigenvalues $9, 4$, so singular values are $\sigma_1 = 3, \sigma_2 = 2$.
Take $V = I_2 = \begin{bmatrix}1&0\\0&1\end{bmatrix}$, $\Sigma = \begin{bmatrix}3&0\\0&2\end{bmatrix}$, and absorb the minus sign into $u_2$: $u_1 = (1,0)^\top$, $u_2 = \frac{1}{2}A v_2 = (0,-1)^\top$, so $U = \begin{bmatrix}1&0\\0&-1\end{bmatrix}$. Check: $U\Sigma V^\top = \begin{bmatrix}3&0\\0&-2\end{bmatrix}$ ✓.

**Q75.** Singular values $\sigma_1 = 5, \sigma_2 = 3, \sigma_3 = 0$ for a $3\times3$ matrix $A$:
- **Rank:** Number of non-zero singular values $= 2$.
- **Nullity:** $n - \operatorname{rank}(A) = 3 - 2 = 1$.
- **Condition number:** $\kappa(A) = \sigma_{\max}/\sigma_{\min} = 5/0 = \infty$ (since $A$ is singular).
- **Best rank-1 approximation:** $A_1 = \sigma_1 u_1 v_1^\top = 5 u_1 v_1^\top$ (by the Eckart–Young–Mirsky theorem).

---

### Solutions for Part 11 (Q76–Q80)

**Q76.** $a^\top b = 1(3) + 1(1) + 1(2) = 6$, and $a^\top a = 1^2 + 1^2 + 1^2 = 3$. Thus
$$\operatorname{proj}_a b = \frac{6}{3}(1,1,1) = 2(1,1,1) = (2,2,2).$$

**Q77.** The columns of $A$ are $e_1=(1,0,0)^\top$ and $e_2=(0,1,0)^\top$, spanning the $xy$-plane. Since $A^\top A = I_2$, the projection matrix is $P = AA^\top = \begin{bmatrix}1&0&0\\0&1&0\\0&0&0\end{bmatrix}$, so
$$Pb = (1, 2, 0)^\top.$$

**Q78.** This is Example 11.6: $X = \begin{bmatrix}1&1\\1&2\\1&3\end{bmatrix}$, $y = \begin{bmatrix}1\\2\\4\end{bmatrix}$.
$$X^\top X = \begin{bmatrix}3&6\\6&14\end{bmatrix}, \qquad X^\top y = \begin{bmatrix}7\\17\end{bmatrix}.$$
Solving $\begin{bmatrix}3&6\\6&14\end{bmatrix}\begin{bmatrix}a\\b\end{bmatrix} = \begin{bmatrix}7\\17\end{bmatrix}$ gives $a = -\frac{2}{3}$, $b = \frac{3}{2}$, so the best-fit line is $y = -\frac{2}{3} + \frac{3}{2}x$.

**Q79.**
- **Symmetric:** Every entry of $P = \frac{1}{3}J$ is $\frac{1}{3}$, so $P^\top = P$.
- **Idempotent:** Each entry of $J^2$ is $1+1+1 = 3$, so $J^2 = 3J$. Thus
  $$P^2 = \frac{1}{9}J^2 = \frac{1}{9}(3J) = \frac{1}{3}J = P.$$
Hence $P$ is an orthogonal projection matrix. Its **trace** is $\frac{1}{3} + \frac{1}{3} + \frac{1}{3} = 1$, and since $P$ is a projection matrix, **$\operatorname{rank}(P) = \operatorname{tr}(P) = 1$** (all columns are multiples of $(1,1,1)^\top$).

**Q80.** Fitting a constant $c$ means $X = \begin{bmatrix}1\\1\\1\end{bmatrix}$ and $y = \begin{bmatrix}1\\2\\4\end{bmatrix}$. The normal equation $X^\top X c = X^\top y$ becomes:
$$3c = 1 + 2 + 4 = 7 \implies c = \frac{7}{3}.$$
In general, for $n$ values $y_1, \dots, y_n$, $X = \mathbf{1}_n$ gives $X^\top X = n$ and $X^\top y = \sum_{i=1}^n y_i$, so $c = \frac{1}{n}\sum_{i=1}^n y_i$—the **sample mean** is always the constant that minimizes the sum of squared errors.

---

## References

1. **GATE 2027 Official Data Science and Artificial Intelligence (DA) Syllabus** — Linear Algebra section.
2. **Gilbert Strang**, *Introduction to Linear Algebra* (5th ed., Wellesley-Cambridge Press, 2016) — [MIT OpenCourseWare 18.06](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/).
3. **Sheldon Axler**, *Linear Algebra Done Right* (4th ed., Springer, 2024) — [Open-access book](https://linear.axler.net/).
4. **Marc Peter Deisenroth, A. Aldo Faisal, Cheng Soon Ong**, *Mathematics for Machine Learning* (Cambridge University Press, 2020) — [mml-book.github.io](https://mml-book.github.io/).
5. **Stephen Boyd and Lieven Vandenberghe**, *Introduction to Applied Linear Algebra: Vectors, Matrices, and Least Squares* (Cambridge University Press, 2018) — [vmls-book.stanford.edu](https://web.stanford.edu/~boyd/vmls/).
