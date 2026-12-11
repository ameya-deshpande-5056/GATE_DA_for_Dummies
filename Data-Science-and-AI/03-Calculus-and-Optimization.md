# Calculus and Optimization: A Complete Beginner's Guide for GATE DA

**Target Exam:** GATE Data Science and Artificial Intelligence (DA) 2027  
**Prerequisites:** Basic high-school arithmetic and algebra (fractions, exponents, factoring quadratics, solving linear equations)  
**Scope:** Complete coverage of the official GATE DA *Calculus and Optimization* syllabus, built from first principles.

---

## How to Use This Chapter

This chapter is designed as a **self-contained textbook**. Even if you have never studied calculus before—or if you studied it years ago and forgot everything—you can read this from start to finish without needing an external textbook.

### Syllabus Scope Distinction

To help you focus your exam preparation, every concept in this chapter falls into one of three categories:

1. **Official Syllabus Core:** Topics explicitly listed in the GATE DA *Calculus and Optimization* syllabus (functions of a single variable, limit, continuity and differentiability, Taylor series, maxima and minima, optimization involving a single variable).
2. **Supporting Prerequisite Knowledge:** Foundational algebra, trigonometry, and number-line concepts required to understand the core calculus topics (for example, factoring polynomials, exponent/logarithm laws, and interval notation).
3. **Additional Enrichment & DA Connections:** Brief connections to how calculus powers Machine Learning (such as gradient-based loss minimization) so you understand *why* GATE DA tests these topics.

---

## Table of Contents

1. [Topic 1: Functions of a Single Variable](#topic-1-functions-of-a-single-variable)
2. [Topic 2: Limits](#topic-2-limits)
3. [Topic 3: Continuity](#topic-3-continuity)
4. [Topic 4: Differentiability and Derivatives](#topic-4-differentiability-and-derivatives)
5. [Topic 5: Taylor Series](#topic-5-taylor-series)
6. [Topic 6: Maxima and Minima](#topic-6-maxima-and-minima)
7. [Topic 7: Single-Variable Optimization](#topic-7-single-variable-optimization)
8. [Quick Reference Sheets](#quick-reference-sheets)
   - [Standard Limits Reference Sheet](#standard-limits-reference-sheet)
   - [Differentiation Formula Sheet](#differentiation-formula-sheet)
   - [Taylor Series Reference Table](#taylor-series-reference-table)
   - [Common Differentiation and Optimization Mistakes](#common-differentiation-and-optimization-mistakes)
9. [Practice Questions (55 Original GATE-Style Problems)](#practice-questions-55-original-gate-style-problems)
10. [Detailed Solutions](#detailed-solutions)
11. [References](#references)

---

## Learning Roadmap

Calculus is not a bag of disconnected formulas—it is one continuous story. Each topic builds directly on the previous one:

```mermaid
flowchart LR
    F["1. Functions (Input-Output Rules)"] --> L["2. Limits (Approaching a Value)"]
    L --> C["3. Continuity (No Breaks or Jumps)"]
    L --> D["4. Derivatives (Instantaneous Rate of Change)"]
    C --> D
    D --> T["5. Taylor Series (Polynomial Approximations)"]
    D --> M["6. Maxima & Minima (Peaks and Valleys)"]
    M --> O["7. Single-Variable Optimization (Best Real-World Decision)"]
```

---

## Topic 1: Functions of a Single Variable

### A. Introduction

**What is a function?**  
A function is a precise rule that takes an input number, processes it, and produces **exactly one** output number.

**Why do we need it?**  
In science, engineering, and Data Science, we constantly model how one quantity depends on another:
- How does a house's price depend on its square footage?
- How does a neural network's error (loss) depend on a weight parameter?
- How does the distance traveled by a car depend on time?

Functions give us a universal mathematical language to write down these relationships, analyze them, and optimize them.

**What problem does it solve?**  
Without functions, we could only describe relationships using tables of specific numbers or vague sentences. A function captures *every possible input-output pair* in a single compact rule.

---

### B. Prerequisites

Before working with functions, make sure you are comfortable with **sets of numbers** and **interval notation**:

| Symbol / Notation | Meaning | Example |
| :--- | :--- | :--- |
| $\mathbb{R}$ | Set of all real numbers (every point on the number line) | $-3.5, 0, \sqrt{2}, \pi, 100$ |
| $\mathbb{Z}$ | Set of all integers | $\dots, -2, -1, 0, 1, 2, \dots$ |
| $(a, b)$ | **Open interval:** all $x$ strictly between $a$ and $b$ ($a < x < b$) | $(1, 5)$ includes $1.01$ and $4.99$, **not** $1$ or $5$ |
| $[a, b]$ | **Closed interval:** all $x$ from $a$ to $b$ inclusive ($a \le x \le b$) | $[1, 5]$ includes $1, 5$, and everything between |
| $[a, b)$ or $(a, b]$ | **Half-open interval:** one endpoint included, one excluded | $[0, \infty)$ means $x \ge 0$ |
| $\in$ | "Belongs to" or "is an element of" | $x \in \mathbb{R}$ means $x$ is a real number |
| $\cup$ | **Union:** combines two sets or intervals | $(-\infty, 0) \cup (0, \infty)$ means all $x \neq 0$ |

> **Note:** Infinity ($\infty$ and $-\infty$) is a concept, not a number, so we **always** use round parentheses `(` or `)` next to $\infty$ or $-\infty$, never square brackets.

---

### C. Intuitive Explanation

Think of a function $f$ as a **vending machine**:
1. You put in a valid **input** (say, a number $x$).
2. Inside the machine, a fixed rule operates on $x$ (for example, "square the number and add $1$").
3. Out comes **one unambiguous output**, called $f(x)$.

```
                 +-----------------------+
  Input x -----> |   Machine f: x^2 + 1  | -----> Output f(x)
                 +-----------------------+
  If x = 3  ---> |     3^2 + 1 = 10      | -----> 10
  If x = -3 ---> |    (-3)^2 + 1 = 10    | -----> 10
```

Notice two crucial things about this vending machine:
- **One input cannot give two different outputs.** If you press button `3` and sometimes get `10` and sometimes get `7`, the machine is broken—it is *not* a function.
- **Two different inputs *can* give the same output.** Both $x = 3$ and $x = -3$ give $10$. That is completely fine!

---

### D. Formal Explanation

Let $D$ and $Y$ be two non-empty sets of real numbers. A **function** $f: D \to Y$ is a rule that assigns to **each** element $x \in D$ a **unique** element $y = f(x) \in Y$.

#### Key Terminology

1. **Independent Variable ($x$):** The input variable that we are free to choose (from the allowed inputs).
2. **Dependent Variable ($y$):** The output variable, whose value *depends* on the chosen $x$, written $y = f(x)$.
3. **Function Notation ($f(x)$):** Read as "$f$ of $x$". **Warning:** $f(x)$ does *not* mean "$f$ multiplied by $x$". It means "the output of function $f$ when the input is $x$".
4. **Domain:** The set of all valid inputs $x$ for which $f(x)$ produces a real, defined output.
   - *Two golden rules for finding the domain of real functions:*
     1. **Never divide by zero:** Any denominator $\neq 0$.
     2. **Never take an even root (like $\sqrt{\phantom{x}}$) of a negative number:** The expression inside $\sqrt{\phantom{x}}$ must be $\ge 0$.
     3. *(For logarithms)* **Never take $\ln(\text{something})$ or $\log(\text{something})$ of zero or a negative number:** The argument must be $> 0$.
5. **Codomain ($Y$):** The target set into which outputs land (usually $\mathbb{R}$).
6. **Range:** The set of all **actual** output values $f(x)$ produced as $x$ varies over the entire domain. (The range is always a subset of the codomain.)

#### Evaluating Functions

To evaluate $f(a)$, replace every occurrence of $x$ in the formula for $f(x)$ with $a$ (wrapping $a$ in parentheses so you don't make sign errors!).

**Example:** If $f(x) = x^2 - 3x + 2$, then:
- $f(4) = (4)^2 - 3(4) + 2 = 16 - 12 + 2 = 6$.
- $f(-2) = (-2)^2 - 3(-2) + 2 = 4 + 6 + 2 = 12$.
- $f(a + h) = (a + h)^2 - 3(a + h) + 2 = a^2 + 2ah + h^2 - 3a - 3h + 2$.

---

### E. Types of Functions, Properties, and Graphs

#### 1. Polynomial Functions
A polynomial of degree $n$ (where $n \ge 0$ is an integer) has the form:
$$P(x) = a_n x^n + a_{n-1} x^{n-1} + \dots + a_1 x + a_0 \quad (a_n \neq 0)$$
- **Domain:** $(-\infty, \infty)$ (all real numbers—no division, no roots, no logs).
- **Examples:**
  - Constant: $f(x) = 5$ (degree 0, horizontal line).
  - Linear: $f(x) = mx + c$ (degree 1, straight line with slope $m$ and $y$-intercept $c$).
  - Quadratic: $f(x) = ax^2 + bx + c$ (degree 2, parabola; opens upward if $a > 0$, downward if $a < 0$).
  - Cubic: $f(x) = x^3$ (degree 3, S-shaped curve).

```
  Quadratic: y = x^2               Cubic: y = x^3
        y                                y
        |     *         *                |          *
        |      *       *                 |        *
        |       *     *                  |       *
  ------+----------*-------+ x     ------+------*--------+ x
        |                                |     *
        |                                |   *
        |                                | *
```

#### 2. Rational Functions
A ratio of two polynomials:
$$f(x) = \frac{P(x)}{Q(x)}, \quad Q(x) \neq 0$$
- **Domain:** All real numbers $x$ *except* the roots of $Q(x) = 0$.
- **Example:** $f(x) = \frac{1}{x}$. Domain is $\mathbb{R} \setminus \{0\} = (-\infty, 0) \cup (0, \infty)$. Range is also $\mathbb{R} \setminus \{0\}$. As $x \to 0^+$, $f(x) \to +\infty$; as $x \to 0^-$, $f(x) \to -\infty$.

#### 3. Exponential Functions
An exponential function has the variable $x$ **in the exponent**:
$$f(x) = a^x \quad (a > 0, \; a \neq 1)$$
The most important base in calculus and Machine Learning is Euler's number $e \approx 2.71828$:
$$f(x) = e^x = \exp(x)$$
- **Domain:** $(-\infty, \infty)$.
- **Range:** $(0, \infty)$ — **exponential outputs are ALWAYS strictly positive** ($e^x > 0$ for every real $x$).
- **Key properties:**
  - $a^0 = 1$ (every exponential curve passes through $(0, 1)$).
  - $a^{x+y} = a^x \cdot a^y$, $\quad a^{x-y} = \frac{a^x}{a^y}$, $\quad (a^x)^k = a^{kx}$.
  - If $a > 1$ (like $e^x$), the function grows rapidly as $x$ increases. If $0 < a < 1$ (like $(0.5)^x = 2^{-x}$), it decays toward $0$.

#### 4. Logarithmic Functions
The **logarithm** $\log_a(x)$ answers the question: *"To what power must I raise $a$ to get $x$?"*
$$y = \log_a(x) \iff a^y = x \quad (a > 0, \; a \neq 1)$$
In calculus, we almost exclusively use the **natural logarithm**, written $\ln(x)$, which has base $e$:
$$\ln(x) = \log_e(x)$$
- **Domain:** $(0, \infty)$ — **you can only take the log of a strictly positive number** ($x > 0$).
- **Range:** $(-\infty, \infty)$.
- **Key properties (for $x, y > 0$):**
  - $\ln(1) = 0$ (since $e^0 = 1$) and $\ln(e) = 1$ (since $e^1 = e$).
  - $\ln(xy) = \ln(x) + \ln(y)$ *(turns multiplication into addition)*.
  - $\ln\!\left(\frac{x}{y}\right) = \ln(x) - \ln(y)$ *(turns division into subtraction)*.
  - $\ln(x^k) = k \ln(x)$ *(brings exponents down in front)*.
  - **Change of base:** $\log_a(x) = \frac{\ln(x)}{\ln(a)}$.

```
  Exponential & Logarithm (Mirror images across y = x)
        y
        |      * y = e^x
        |    *        / y = x
        |  *        /
     1 -*         /     * * * y = ln(x)
        |       /   *
  ------+-----/---*---------+ x
        |   /    1
        | /     *
        |      *
```

#### 5. Trigonometric Functions
Trigonometric functions relate angles (measured in **radians** in calculus!) to coordinates on the unit circle ($x^2 + y^2 = 1$). For an angle $\theta$ in radians:
- $\sin(\theta)$ = $y$-coordinate on the unit circle. Domain: $\mathbb{R}$, Range: $[-1, 1]$.
- $\cos(\theta)$ = $x$-coordinate on the unit circle. Domain: $\mathbb{R}$, Range: $[-1, 1]$.
- $\tan(\theta) = \frac{\sin(\theta)}{\cos(\theta)}$. Domain: $\mathbb{R} \setminus \left\{\frac{\pi}{2} + k\pi : k \in \mathbb{Z}\right\}$, Range: $(-\infty, \infty)$.
- $\csc(\theta) = \frac{1}{\sin\theta}$, $\sec(\theta) = \frac{1}{\cos\theta}$, $\cot(\theta) = \frac{\cos\theta}{\sin\theta}$.

> **GATE Tip (Always Use Radians):** In calculus, $\sin(x)$ and $\cos(x)$ **always** assume $x$ is in radians ($180^\circ = \pi$ radians). All derivative and limit formulas like $\lim_{x \to 0} \frac{\sin x}{x} = 1$ and $\frac{d}{dx}(\sin x) = \cos x$ **fail** if $x$ is in degrees!

**Essential Trig Values & Identities:**
- $\sin(0) = 0$, $\sin(\pi/6) = \frac{1}{2}$, $\sin(\pi/4) = \frac{\sqrt{2}}{2}$, $\sin(\pi/3) = \frac{\sqrt{3}}{2}$, $\sin(\pi/2) = 1$.
- $\cos(0) = 1$, $\cos(\pi/6) = \frac{\sqrt{3}}{2}$, $\cos(\pi/4) = \frac{\sqrt{2}}{2}$, $\cos(\pi/3) = \frac{1}{2}$, $\cos(\pi/2) = 0$.
- Pythagorean identity: $\sin^2 x + \cos^2 x = 1$.
- Double-angle identities: $\sin(2x) = 2\sin x \cos x$, $\quad \cos(2x) = \cos^2 x - \sin^2 x = 1 - 2\sin^2 x = 2\cos^2 x - 1$.

#### 6. Composite Functions
A **composite function** plugs the output of one function $g$ directly into another function $f$. It is written $(f \circ g)(x)$ and defined as:
$$(f \circ g)(x) = f(g(x))$$
Think of it as two machines connected in series:
$$x \longrightarrow [ \; g \; ] \longrightarrow g(x) \longrightarrow [ \; f \; ] \longrightarrow f(g(x))$$

- **Order matters!** In general, $f(g(x)) \neq g(f(x))$.
  For example, if $f(x) = x^2$ and $g(x) = x + 1$:
  - $f(g(x)) = f(x + 1) = (x + 1)^2 = x^2 + 2x + 1$.
  - $g(f(x)) = g(x^2) = x^2 + 1$.
- **Domain of $f(g(x))$:** $x$ must be in the domain of $g$, **and** $g(x)$ must be in the domain of $f$.

#### 7. Inverse Functions
An **inverse function**, written $f^{-1}(x)$, *undoes* what $f$ does.
- **Notation warning:** $f^{-1}(x)$ means the *inverse function* of $f$, **NOT** $\frac{1}{f(x)}$! (We write $[f(x)]^{-1}$ for $\frac{1}{f(x)}$.)
- **Defining property:** $f^{-1}(f(x)) = x$ for all $x$ in the domain of $f$, and $f(f^{-1}(y)) = y$ for all $y$ in the domain of $f^{-1}$.
- **When does an inverse exist?** Only when $f$ is **one-to-one** (injective)—meaning no two different inputs produce the same output (graphically, it passes the **Horizontal Line Test**).
  - For example, $f(x) = e^x$ is one-to-one, and its inverse is $f^{-1}(x) = \ln(x)$.
  - $f(x) = x^2$ on all of $\mathbb{R}$ is *not* one-to-one (since $(-2)^2 = 2^2 = 4$), so it has no inverse unless we restrict its domain to $x \ge 0$, where $f^{-1}(x) = \sqrt{x}$.
- **How to find $f^{-1}(x)$:**
  1. Write $y = f(x)$.
  2. Solve the equation for $x$ in terms of $y$.
  3. Swap $x$ and $y$ to write $y = f^{-1}(x)$.
- **Domain/Range swap:** $\text{Domain}(f^{-1}) = \text{Range}(f)$ and $\text{Range}(f^{-1}) = \text{Domain}(f)$.

#### 8. Graphs of Functions & Vertical Line Test
The **graph** of $f$ is the set of all points $(x, f(x))$ in the $xy$-plane.
- **Vertical Line Test:** A curve in the $xy$-plane is the graph of a function if and only if *every* vertical line crosses it at most once. (A circle $x^2 + y^2 = 1$ fails this test, so $y$ is not a single function of $x$.)
- **Even and Odd Functions:**
  - **Even:** $f(-x) = f(x)$ (symmetric about the $y$-axis, e.g., $x^2, \cos x, |x|$).
  - **Odd:** $f(-x) = -f(x)$ (symmetric about the origin, e.g., $x^3, \sin x, x$).

---

### F. Worked Examples

#### Example 1.1 (Basic): Domain and Evaluation
Find the domain of $f(x) = \frac{\sqrt{x - 2}}{x - 5}$ and evaluate $f(6)$.

**Solution:**
1. **Check the square root:** We need the expression inside $\sqrt{x - 2}$ to be $\ge 0$:
   $$x - 2 \ge 0 \implies x \ge 2$$
2. **Check the denominator:** We cannot divide by zero:
   $$x - 5 \neq 0 \implies x \neq 5$$
3. **Combine both conditions:** $x$ must be at least $2$, excluding $5$.
   $$\text{Domain} = [2, 5) \cup (5, \infty)$$
4. **Evaluate $f(6)$:** Since $6$ is in the domain,
   $$f(6) = \frac{\sqrt{6 - 2}}{6 - 5} = \frac{\sqrt{4}}{1} = 2.$$

---

#### Example 1.2 (Intermediate): Domain of a Logarithmic Composite Function
Find the domain of $h(x) = \ln(9 - x^2)$.

**Solution:**
1. Here $h(x) = f(g(x))$ where $f(u) = \ln(u)$ and $g(x) = 9 - x^2$.
2. For $\ln(u)$ to be defined, we need $u > 0$:
   $$9 - x^2 > 0$$
3. Rewrite as $x^2 < 9$, which means $-3 < x < 3$.
4. Thus, $\text{Domain} = (-3, 3)$.
   *(Check endpoints: at $x = 3$, $9 - 3^2 = 0$, and $\ln(0)$ is undefined, so parentheses are required.)*

---

#### Example 1.3 (GATE-Level): Finding an Inverse Function and Its Domain
Let $f(x) = \frac{2x + 1}{x - 3}$ for $x \neq 3$. Find $f^{-1}(x)$ and state its domain and range.

**Solution:**
1. Set $y = \frac{2x + 1}{x - 3}$.
2. Multiply both sides by $(x - 3)$ to clear the denominator:
   $$y(x - 3) = 2x + 1 \implies yx - 3y = 2x + 1$$
3. Collect all terms containing $x$ on the left and all other terms on the right:
   $$yx - 2x = 3y + 1$$
4. Factor out $x$:
   $$x(y - 2) = 3y + 1 \implies x = \frac{3y + 1}{y - 2}$$
5. Swap $x$ and $y$:
   $$f^{-1}(x) = \frac{3x + 1}{x - 2}$$
6. **Domain of $f^{-1}$:** Denominator $x - 2 \neq 0 \implies x \neq 2$, so $\mathbb{R} \setminus \{2\}$.
7. **Range of $f^{-1}$:** Equals the domain of $f$, which is $\mathbb{R} \setminus \{3\}$.

---

### G. Common Mistakes

1. **Confusing $f^{-1}(x)$ with $\frac{1}{f(x)}$:** For $f(x) = 2x + 1$, $f^{-1}(x) = \frac{x - 1}{2}$, whereas $\frac{1}{f(x)} = \frac{1}{2x + 1}$.
2. **Forgetting $\ge 0$ vs $> 0$ in domains:**
   - $\sqrt{x}$ allows $x = 0$ ($\sqrt{0} = 0$), so domain is $[0, \infty)$.
   - $\frac{1}{\sqrt{x}}$ does **not** allow $x = 0$ (division by zero), so domain is $(0, \infty)$.
   - $\ln(x)$ does **not** allow $x = 0$, so domain is $(0, \infty)$.
3. **Treating $\sqrt{x^2}$ as $x$:** In reality, $\sqrt{x^2} = |x|$. For instance, $\sqrt{(-3)^2} = \sqrt{9} = 3 \neq -3$.
4. **Assuming $(f \circ g)(x) = (g \circ f)(x)$:** Function composition is not commutative.
5. **Distributing functions linearly:** $f(a + b)$ is almost never $f(a) + f(b)$ (e.g., $(a+b)^2 \neq a^2 + b^2$, and $\sin(a+b) \neq \sin a + \sin b$).

---

## Topic 2: Limits

### A. Introduction

**What is a limit?**  
A limit describes the value that a function $f(x)$ **gets closer and closer to** as the input $x$ approaches a particular number $a$ (or grows infinitely large).

**Why do we need it?**  
Sometimes a function has a "hole" or breaks down at a specific point $x = a$ (for example, dividing $0$ by $0$). Even if $f(a)$ itself is undefined, we still want to know what is happening *right next to* $a$.

**What problem does it solve?**  
Every major idea in calculus is built on limits:
- **Continuity** asks whether a function's limit matches its actual value.
- **Derivatives** (instantaneous speed/slope) are limits of average rates of change as the time interval shrinks to zero.
- **Taylor series** use limits of polynomials of higher and higher degree.

---

### B. Prerequisites

- Evaluating functions at numbers very close to a target (e.g., $1.9, 1.99, 1.999$ and $2.1, 2.01, 2.001$).
- Factoring quadratics and using algebraic identities such as:
  - $a^2 - b^2 = (a - b)(a + b)$
  - $a^3 - b^3 = (a - b)(a^2 + ab + b^2)$
  - Rationalizing conjugates: $(\sqrt{A} - \sqrt{B})(\sqrt{A} + \sqrt{B}) = A - B$.

---

### C. Intuitive Explanation (Graphical First!)

Consider the function:
$$f(x) = \frac{x^2 - 1}{x - 1}$$

What happens at $x = 1$? If we plug in $x = 1$, we get $\frac{1 - 1}{1 - 1} = \frac{0}{0}$, which is **undefined**! There is a tiny missing pixel (a hole) in the graph at $x = 1$.

However, for every $x \neq 1$, we can factor $x^2 - 1 = (x - 1)(x + 1)$ and cancel $(x - 1)$:
$$f(x) = x + 1 \quad \text{for all } x \neq 1$$

Look at what the graph looks like:

```
    y
  4 |            /
  3 |          /
  2 |--------o         <-- Hole at (1, 2): f(1) is undefined,
  1 |      / |             but as x approaches 1 from left or right,
    |    /   |             the y-values approach 2!
  --+--/-----+-----> x
    | 0      1
```

Let's check numbers close to $1$ from **both sides**:

| $x$ from the left ($x < 1$) | $f(x)$ | $x$ from the right ($x > 1$) | $f(x)$ |
| :---: | :---: | :---: | :---: |
| $0.9$ | $1.9$ | $1.1$ | $2.1$ |
| $0.99$ | $1.99$ | $1.01$ | $2.01$ |
| $0.999$ | $1.999$ | $1.001$ | $2.001$ |

As $x$ gets arbitrarily close to $1$ (without ever equaling $1$), $f(x)$ gets arbitrarily close to $2$. We write:
$$\lim_{x \to 1} \frac{x^2 - 1}{x - 1} = 2$$

**Key Moral:** A limit cares about **where you are heading**, NOT **what happens when you arrive** at $x = a$.

---

### D. Formal Explanation

#### 1. Limit Notation
We write:
$$\lim_{x \to a} f(x) = L$$
and read it as: *"The limit of $f(x)$ as $x$ approaches $a$ equals $L$."*
Informally (and accurately for GATE DA), this means we can make $f(x)$ as close to the single finite real number $L$ as we want by choosing $x$ sufficiently close to $a$ (with $x \neq a$).

#### 2. Left-Hand Limit (LHL) and Right-Hand Limit (RHL)
There are two directions from which $x$ can approach $a$ on the number line:
- **Left-Hand Limit (LHL):** $x$ approaches $a$ from values strictly **less than** $a$ ($x < a$).
  $$\text{LHL} = \lim_{x \to a^-} f(x)$$
- **Right-Hand Limit (RHL):** $x$ approaches $a$ from values strictly **greater than** $a$ ($x > a$).
  $$\text{RHL} = \lim_{x \to a^+} f(x)$$

#### 3. Existence of a Limit
The two-sided limit $\lim_{x \to a} f(x)$ **exists and equals $L$** if and only if:
1. $\lim_{x \to a^-} f(x)$ exists (is a finite number),
2. $\lim_{x \to a^+} f(x)$ exists (is a finite number), and
3. Both one-sided limits are equal:
   $$\lim_{x \to a^-} f(x) = \lim_{x \to a^+} f(x) = L$$

If $\text{LHL} \neq \text{RHL}$, or if either side blows up to $\pm\infty$ or oscillates wildly (like $\sin(1/x)$ as $x \to 0$), then the limit **does not exist (DNE)**.

```
  Case 1: LHL != RHL (Limit DNE)       Case 2: Blows up to +inf (Limit DNE)
        y                                    y
        |      o--->                         |       | |
      3 |                                    |      /   \
        |                                    |     /     \
      1 |<---*                               |   /         \
  ------+----+-------> x               ------+-------+-------> x
             a                                       a
```

#### 4. Limits at Infinity
We write $\lim_{x \to \infty} f(x) = L$ if $f(x)$ gets arbitrarily close to $L$ as $x$ grows larger and larger without bound (horizontal asymptote $y = L$). Similarly for $x \to -\infty$.
- Fundamental building block: For any $p > 0$,
  $$\lim_{x \to \infty} \frac{1}{x^p} = 0 \quad \text{and} \quad \lim_{x \to -\infty} \frac{1}{x^p} = 0 \; (\text{when } x^p \text{ is real}).$$

---

### E. Limit Laws, Standard Limits, and Indeterminate Forms

#### 1. Basic Limit Laws
Suppose $\lim_{x \to a} f(x) = L$ and $\lim_{x \to a} g(x) = M$ both exist (as finite numbers), and $c$ is a constant:

1. **Constant:** $\lim_{x \to a} c = c$
2. **Sum / Difference:** $\lim_{x \to a} [f(x) \pm g(x)] = L \pm M$
3. **Constant Multiple:** $\lim_{x \to a} [c \cdot f(x)] = c \cdot L$
4. **Product:** $\lim_{x \to a} [f(x) \cdot g(x)] = L \cdot M$
5. **Quotient:** $\lim_{x \to a} \frac{f(x)}{g(x)} = \frac{L}{M}$, **provided $M \neq 0$**
6. **Power / Root:** $\lim_{x \to a} [f(x)]^n = L^n$ (and $\lim_{x \to a} \sqrt[n]{f(x)} = \sqrt[n]{L}$ when defined)

#### 2. Direct Substitution Property (Polynomials, Rationals, Exponentials, Logs)
- **Polynomials:** For any polynomial $P(x)$, $\lim_{x \to a} P(x) = P(a)$.
- **Rational Functions:** For $\frac{P(x)}{Q(x)}$, if $Q(a) \neq 0$, then $\lim_{x \to a} \frac{P(x)}{Q(x)} = \frac{P(a)}{Q(a)}$.
- **Exponentials & Logs:**
  - $\lim_{x \to a} e^{f(x)} = e^{\lim_{x \to a} f(x)}$ (when the inner limit exists).
  - $\lim_{x \to a} \ln(f(x)) = \ln\!\left(\lim_{x \to a} f(x)\right)$ (when the inner limit is $> 0$).
  - Key infinite behaviors: $\lim_{x \to \infty} e^x = \infty$, $\lim_{x \to -\infty} e^x = 0$, $\lim_{x \to 0^+} \ln(x) = -\infty$, $\lim_{x \to \infty} \ln(x) = \infty$.

#### 3. Indeterminate Forms (At a Basic Level)
When direct substitution produces one of the following **7 indeterminate forms**, the limit is *not* immediately known—it could be $0$, a finite non-zero number, $\infty$, or DNE. You must do algebraic work first:
$$\frac{0}{0}, \quad \frac{\infty}{\infty}, \quad \infty - \infty, \quad 0 \cdot \infty, \quad 1^\infty, \quad 0^0, \quad \infty^0$$

> **Important Distinction:** $\frac{5}{0}$ (non-zero divided by zero) is **NOT** indeterminate! Its magnitude goes to $\infty$ (check signs of LHL and RHL to see if $+\infty$, $-\infty$, or DNE). Only $\frac{0}{0}$ is indeterminate.

#### 4. Standard Limits (Must Memorize & Understand)
1. **Trigonometric ($x$ in radians):**
   $$\lim_{x \to 0} \frac{\sin x}{x} = 1, \qquad \lim_{x \to 0} \frac{\tan x}{x} = 1, \qquad \lim_{x \to 0} \frac{1 - \cos x}{x^2} = \frac{1}{2}$$
2. **Exponential & Logarithmic:**
   $$\lim_{x \to 0} \frac{e^x - 1}{x} = 1, \qquad \lim_{x \to 0} \frac{a^x - 1}{x} = \ln(a) \; (a > 0), \qquad \lim_{x \to 0} \frac{\ln(1 + x)}{x} = 1$$
3. **Euler's Number ($1^\infty$ form):**
   $$\lim_{x \to \infty} \left(1 + \frac{1}{x}\right)^x = e, \qquad \lim_{x \to 0} (1 + x)^{1/x} = e, \qquad \lim_{x \to \infty} \left(1 + \frac{k}{x}\right)^x = e^k$$
4. **Algebraic Power Limit:**
   $$\lim_{x \to a} \frac{x^n - a^n}{x - a} = n a^{n-1}$$

#### 5. Algebraic Techniques for Evaluating Limits
1. **Direct Substitution:** Always try plugging in $x = a$ first. If you get a clean finite number, you are done!
2. **Factoring & Canceling ($\frac{0}{0}$):** Factor numerator and denominator to cancel the offending $(x - a)$ term.
3. **Rationalizing ($\frac{0}{0}$ or $\infty - \infty$ with square roots):** Multiply numerator and denominator by the conjugate (e.g., $\sqrt{x+4} + 2$).
4. **Dividing by Highest Power ($\frac{\infty}{\infty}$ for rational functions as $x \to \pm\infty$):** Divide every term in numerator and denominator by $x^k$, where $k$ is the highest power of $x$ in the denominator.
5. **Transforming $1^\infty$ Forms:** If $\lim f(x) = 1$ and $\lim g(x) = \infty$, then:
   $$\lim_{x \to a} [f(x)]^{g(x)} = \exp\!\left(\lim_{x \to a} g(x) \cdot [f(x) - 1]\right)$$

---

### F. Worked Examples

#### Example 2.1 (Basic): Piecewise Function and Existence of Limit
Let:
$$f(x) = \begin{cases} x^2 + 1 & \text{if } x < 2 \\ 7 & \text{if } x = 2 \\ 3x - 1 & \text{if } x > 2 \end{cases}$$
Does $\lim_{x \to 2} f(x)$ exist? If so, what is it?

**Solution:**
1. **Find LHL ($x \to 2^-$):** When $x < 2$, we use $f(x) = x^2 + 1$.
   $$\lim_{x \to 2^-} (x^2 + 1) = 2^2 + 1 = 5$$
2. **Find RHL ($x \to 2^+$):** When $x > 2$, we use $f(x) = 3x - 1$.
   $$\lim_{x \to 2^+} (3x - 1) = 3(2) - 1 = 5$$
3. **Compare LHL and RHL:** Since $\text{LHL} = 5 = \text{RHL}$, the limit **exists** and:
   $$\lim_{x \to 2} f(x) = 5.$$
   *(Notice that $f(2) = 7$ is irrelevant to the limit! The limit is $5$, even though $f(2) = 7$.)*

---

#### Example 2.2 (Intermediate): Rationalization Technique
Evaluate $\lim_{x \to 0} \frac{\sqrt{x + 9} - 3}{x}$.

**Solution:**
1. **Try direct substitution:** $\frac{\sqrt{0 + 9} - 3}{0} = \frac{3 - 3}{0} = \frac{0}{0}$ (indeterminate).
2. **Multiply by the conjugate** $(\sqrt{x + 9} + 3)$ in both numerator and denominator:
   $$\lim_{x \to 0} \frac{\sqrt{x + 9} - 3}{x} \cdot \frac{\sqrt{x + 9} + 3}{\sqrt{x + 9} + 3}$$
3. **Use $(A - B)(A + B) = A^2 - B^2$ in the numerator:**
   $$= \lim_{x \to 0} \frac{(x + 9) - 9}{x(\sqrt{x + 9} + 3)} = \lim_{x \to 0} \frac{x}{x(\sqrt{x + 9} + 3)}$$
4. **Cancel $x$** (allowed since $x \to 0$ means $x \neq 0$):
   $$= \lim_{x \to 0} \frac{1}{\sqrt{x + 9} + 3}$$
5. **Substitute $x = 0$:**
   $$= \frac{1}{\sqrt{9} + 3} = \frac{1}{3 + 3} = \frac{1}{6}.$$

---

#### Example 2.3 (GATE-Level): Standard Trigonometric & Exponential Limits
Evaluate $\lim_{x \to 0} \frac{e^{3x} - 1}{\sin(5x)}$.

**Solution:**
1. Direct substitution gives $\frac{e^0 - 1}{\sin 0} = \frac{0}{0}$.
2. Divide numerator and denominator by $x$ (and create the exact matching arguments $3x$ and $5x$):
   $$\frac{e^{3x} - 1}{\sin(5x)} = \frac{\frac{e^{3x} - 1}{3x} \cdot 3}{\frac{\sin(5x)}{5x} \cdot 5}$$
3. As $x \to 0$, both $3x \to 0$ and $5x \to 0$. Using $\lim_{u \to 0} \frac{e^u - 1}{u} = 1$ and $\lim_{v \to 0} \frac{\sin v}{v} = 1$:
   $$\lim_{x \to 0} \frac{e^{3x} - 1}{\sin(5x)} = \frac{1 \cdot 3}{1 \cdot 5} = \frac{3}{5}.$$

---

#### Example 2.4 (GATE-Level): Limit at Infinity and $1^\infty$ Form
Evaluate (a) $\lim_{x \to \infty} \frac{4x^3 - 2x + 1}{2x^3 + 5x^2 - 7}$ and (b) $\lim_{x \to \infty} \left(1 + \frac{3}{x}\right)^{2x}$.

**Solution:**
**(a)** Both numerator and denominator are polynomials of degree $3$, giving $\frac{\infty}{\infty}$. Divide every term by $x^3$:
$$\lim_{x \to \infty} \frac{4 - \frac{2}{x^2} + \frac{1}{x^3}}{2 + \frac{5}{x} - \frac{7}{x^3}} = \frac{4 - 0 + 0}{2 + 0 - 0} = \frac{4}{2} = 2.$$

**(b)** As $x \to \infty$, $1 + \frac{3}{x} \to 1$ and $2x \to \infty$, so this is a $1^\infty$ indeterminate form. Using the $1^\infty$ formula $\exp\!\left(\lim_{x \to \infty} g(x)[f(x) - 1]\right)$:
$$\lim_{x \to \infty} 2x \left[\left(1 + \frac{3}{x}\right) - 1\right] = \lim_{x \to \infty} 2x \left(\frac{3}{x}\right) = \lim_{x \to \infty} 6 = 6.$$
Therefore, the limit is $e^6$.

---

### G. Common Mistakes

1. **Assuming $1^\infty = 1$:** In limits, if the base *approaches* $1$ (it's not exact $1$) and the exponent goes to $\infty$, it is indeterminate! For instance, $(1 + 1/x)^x \to e \approx 2.718 \neq 1$.
2. **Evaluating $\lim_{x \to 0} \frac{|x|}{x}$ as $1$:** Check both sides! For $x > 0$, $\frac{|x|}{x} = \frac{x}{x} = 1$. For $x < 0$, $\frac{|x|}{x} = \frac{-x}{x} = -1$. Since $\text{LHL} = -1 \neq 1 = \text{RHL}$, the limit **does not exist**.
3. **Forgetting to check both sides at a boundary:** Especially in piecewise functions or $\frac{1}{x - a}$, always check $a^-$ and $a^+$.
4. **Using $\lim_{x \to \infty} \frac{\sin x}{x} = 1$:** False! $\frac{\sin x}{x} \to 1$ holds ONLY as $x \to 0$. As $x \to \infty$, $\sin x$ stays trapped between $-1$ and $1$ while $x$ grows to $\infty$, so $\lim_{x \to \infty} \frac{\sin x}{x} = 0$.

---

## Topic 3: Continuity

### A. Introduction

**What is continuity?**  
Intuitively, a function is continuous if you can draw its graph **without lifting your pen from the paper**—no holes, no jumps, and no vertical breaks.

**Why do we need it?**  
Most real-world physical quantities (temperature, position, cost, neural network activation functions) change smoothly without teleporting. Mathematically, continuity guarantees nice behavior: for example, if a continuous curve starts below the $x$-axis and ends above it, it *must* cross the $x$-axis somewhere in between.

---

### B. Prerequisites

- Evaluating functions $f(a)$.
- Computing left-hand limits $\lim_{x \to a^-} f(x)$ and right-hand limits $\lim_{x \to a^+} f(x)$.

---

### C. Intuitive Explanation

Imagine walking along a road (the graph of $f(x)$). For the road to be unbroken at $x = a$, three common-sense things must hold:
1. There must actually be a piece of road at $x = a$ (no missing manhole cover).
2. As you walk toward $x = a$ from the left and from the right, both sides must meet at the same height (no cliff/step).
3. The manhole cover at $x = a$ must sit flush at that exact same height (not floating in the air above the road!).

---

### D. Formal Explanation

#### 1. Continuity at a Point
A function $f(x)$ is **continuous at $x = a$** if and only if **all three** of the following conditions are satisfied:

1. **$f(a)$ is defined** (i.e., $a$ is in the domain of $f$).
2. **$\lim_{x \to a} f(x)$ exists** (i.e., $\lim_{x \to a^-} f(x) = \lim_{x \to a^+} f(x) = L$, a finite number).
3. **The limit equals the function value:**
   $$\lim_{x \to a} f(x) = f(a)$$

If **any one** of these three conditions fails, $f$ is **discontinuous at $x = a$**.

#### 2. Continuity Over an Interval
- **On an open interval $(a, b)$:** $f$ is continuous on $(a, b)$ if it is continuous at *every* point $c \in (a, b)$.
- **On a closed interval $[a, b]$:** $f$ is continuous on $[a, b]$ if:
  1. It is continuous on the open interval $(a, b)$,
  2. It is **right-continuous** at $a$: $\lim_{x \to a^+} f(x) = f(a)$, and
  3. It is **left-continuous** at $b$: $\lim_{x \to b^-} f(x) = f(b)$.

#### 3. Relationship Between Limits and Continuity
- Every continuous function at $a$ has a limit at $a$ (namely $f(a)$).
- **Converse is FALSE:** A function can have a limit at $a$ without being continuous at $a$ (e.g., if $f(a)$ is undefined or defined to be a different number).
- **Everyday continuous functions (continuous everywhere on their domains):** Polynomials, rational functions, $e^x$, $\ln(x)$, $\sin(x)$, $\cos(x)$, $|x|$, and sums, products, quotients (where denominator $\neq 0$), and compositions of continuous functions.

#### 4. Types of Discontinuities

```
  1. Removable (Hole)        2. Jump Discontinuity      3. Infinite (Essential)
        y                          y                          y
        |      * (float)           |      o--->               |     | |
      3 |                        3 |                          |    /   \
      2 |----o----               1 |<---*                     |   /     \
  ------+----+----> x        ------+----+----> x        ------+-----+-----> x
             a                          a                           a
   Limit exists, != f(a)       LHL != RHL (finite)        One/both sides -> +-inf
```

1. **Removable Discontinuity:** $\lim_{x \to a} f(x)$ exists (finite), but either $f(a)$ is undefined or $f(a) \neq \lim_{x \to a} f(x)$. Called "removable" because redefining the single point $f(a) = \lim_{x \to a} f(x)$ fixes the break.
2. **Jump Discontinuity:** Both $\text{LHL}$ and $\text{RHL}$ exist as finite numbers, but $\text{LHL} \neq \text{RHL}$. The graph "jumps" from one height to another.
3. **Infinite (or Essential) Discontinuity:** At least one of $\text{LHL}$ or $\text{RHL}$ goes to $+\infty$ or $-\infty$ (a vertical asymptote, like $\frac{1}{x}$ at $x = 0$), or oscillates infinitely (like $\sin(1/x)$ at $x = 0$).

#### 5. Intermediate Value Theorem (IVT) — Key Consequence
If $f$ is continuous on $[a, b]$ and $k$ is any number between $f(a)$ and $f(b)$, then there exists at least one $c \in (a, b)$ such that $f(c) = k$.  
*(Common use: If $f(a)$ and $f(b)$ have opposite signs, there is at least one root $f(c) = 0$ in $(a, b)$.)*

---

### E. Worked Examples

#### Example 3.1 (Basic): Checking Continuity of a Piecewise Function
Determine whether $f(x)$ is continuous at $x = 1$:
$$f(x) = \begin{cases} 2x + 3 & \text{if } x < 1 \\ 5 & \text{if } x = 1 \\ x^2 + 4 & \text{if } x > 1 \end{cases}$$

**Solution:**
1. **Condition 1 ($f(1)$ defined?):** Yes, $f(1) = 5$.
2. **Condition 2 ($\lim_{x \to 1} f(x)$ exists?):**
   - $\text{LHL} = \lim_{x \to 1^-} (2x + 3) = 2(1) + 3 = 5$.
   - $\text{RHL} = \lim_{x \to 1^+} (x^2 + 4) = 1^2 + 4 = 5$.
   - Since $\text{LHL} = \text{RHL} = 5$, $\lim_{x \to 1} f(x) = 5$.
3. **Condition 3 ($\lim_{x \to 1} f(x) = f(1)$?):** Yes, $5 = 5$.
4. **Conclusion:** $f(x)$ is **continuous** at $x = 1$.

---

#### Example 3.2 (GATE-Level): Finding Unknown Constants for Continuity
Find the values of $a$ and $b$ so that the following function is continuous everywhere on $\mathbb{R}$:
$$f(x) = \begin{cases} x + 1 & \text{if } x \le 1 \\ ax + b & \text{if } 1 < x < 3 \\ 7 & \text{if } x \ge 3 \end{cases}$$

**Solution:**
Each piece is a polynomial (linear or constant), so $f$ is automatically continuous everywhere except possibly at the junction points $x = 1$ and $x = 3$.

1. **Continuity at $x = 1$:**
   - $\text{LHL} = f(1) = 1 + 1 = 2$.
   - $\text{RHL} = \lim_{x \to 1^+} (ax + b) = a(1) + b = a + b$.
   - Set $\text{LHL} = \text{RHL}$:
     $$a + b = 2 \quad \text{(Equation 1)}$$

2. **Continuity at $x = 3$:**
   - $\text{LHL} = \lim_{x \to 3^-} (ax + b) = 3a + b$.
   - $\text{RHL} = f(3) = 7$.
   - Set $\text{LHL} = \text{RHL}$:
     $$3a + b = 7 \quad \text{(Equation 2)}$$

3. **Solve the linear system:** Subtract Equation 1 from Equation 2:
   $$(3a + b) - (a + b) = 7 - 2 \implies 2a = 5 \implies a = \frac{5}{2} = 2.5$$
   Substitute $a = 2.5$ into Equation 1:
   $$2.5 + b = 2 \implies b = -0.5 = -\frac{1}{2}.$$

---

#### Example 3.3 (GATE-Level): Classifying Discontinuities
Classify the discontinuities of $g(x) = \frac{x^2 - 4}{x^2 - 2x}$ at $x = 0$ and $x = 2$.

**Solution:**
Factor numerator and denominator:
$$g(x) = \frac{(x - 2)(x + 2)}{x(x - 2)}$$
- **At $x = 0$:** For $x \neq 2$, $g(x) = \frac{x + 2}{x}$. As $x \to 0^+$, $g(x) \to +\infty$; as $x \to 0^-$, $g(x) \to -\infty$. Thus $x = 0$ is an **infinite discontinuity**.
- **At $x = 2$:** $g(2)$ is undefined ($\frac{0}{0}$), but $\lim_{x \to 2} g(x) = \lim_{x \to 2} \frac{x + 2}{x} = \frac{4}{2} = 2$ (finite). Thus $x = 2$ is a **removable discontinuity**.

---

### F. Common Mistakes

1. **Checking only $\text{LHL} = \text{RHL}$ and forgetting $f(a)$:** A function with a hole has $\text{LHL} = \text{RHL}$, yet it is *discontinuous* if $f(a)$ is undefined or unequal to the limit.
2. **Assuming $\frac{x^2 - 4}{x - 2}$ is equal to $x + 2$ everywhere:** They are equal everywhere *except* at $x = 2$, where $\frac{x^2 - 4}{x - 2}$ is undefined!
3. **Thinking a function with a sharp corner (like $|x|$ at $x = 0$) is discontinuous:** $|x|$ has no break or jump; it is **continuous** at $x = 0$ (even though it is not *differentiable* there, as we will see next!).

---

## Topic 4: Differentiability and Derivatives

### A. Introduction

**What is a derivative?**  
The derivative of a function $f(x)$ measures **how fast $f(x)$ is changing at an exact instant** $x$. Geometrically, it is the **slope of the tangent line** touching the curve at that point.

**Why do we need it?**  
- In physics, if $s(t)$ is position, its derivative $s'(t)$ is **instantaneous velocity**.
- In Data Science and Machine Learning, if $L(w)$ is the error (loss) of a model as a function of weight $w$, the derivative $L'(w)$ tells us **which direction to nudge $w$** to reduce the error (this is the heart of Gradient Descent!).

**What problem does it solve?**  
Average rate of change over an interval $[x, x+h]$ is easy: $\frac{\text{change in } y}{\text{change in } x}$. But how do you find the rate of change at a *single instant* where $\Delta x = 0$ (which would give $\frac{0}{0}$)? Derivatives solve this using a **limit**!

---

### B. Prerequisites

- Slope of a straight line between two points $(x_1, y_1)$ and $(x_2, y_2)$:
  $$m = \frac{y_2 - y_1}{x_2 - x_1}$$
- Evaluating limits of $\frac{0}{0}$ indeterminate forms.
- Exponent and logarithm laws.

---

### C. Intuitive & Geometric Explanation

Suppose you are driving a car. If you travel $120\text{ km}$ in $2\text{ hours}$, your **average speed** is $\frac{120}{2} = 60\text{ km/h}$.  
On a graph of position vs. time, that average speed is the slope of the **secant line** connecting $(0, 0)$ and $(2, 120)$.

But your speedometer doesn't show your 2-hour average—it shows your **instantaneous speed** *right now*! How do we find that? We measure the distance traveled over smaller and smaller time windows $h$: $1\text{ minute}$, $1\text{ second}$, $0.001\text{ seconds}$, letting $h \to 0$.

```
    y
    |                     * (x+h, f(x+h))  <-- Secant line connects these two points
    |                   / |
    |                 /   | f(x+h) - f(x)
    |               /     |
    |    Tangent  /-------+
    |       \   * (x, f(x))   <-- As h -> 0, the secant line pivots into
    |         / \                 the TANGENT line at (x, f(x))!
  --+--------+---+----------> x
             x  x+h
             |<->|
               h
```

As $h \to 0$, the second point slides down the curve toward $(x, f(x))$, and the **secant line** becomes the **tangent line**—the straight line that just kisses the curve at $x$ and has the exact same direction as the curve at that point.

---

### D. Formal Explanation

#### 1. Derivative from First Principles (Limit Definition)
The **derivative** of $f$ at $x$, denoted $f'(x)$ or $\frac{dy}{dx}$, is defined as:
$$f'(x) = \lim_{h \to 0} \frac{f(x + h) - f(x)}{h}$$
provided this limit exists as a finite real number.

**Common Notations:** If $y = f(x)$, all of these mean the same thing:
$$f'(x) = y' = \frac{dy}{dx} = \frac{df}{dx} = \frac{d}{dx}[f(x)]$$
At a specific point $x = a$, we write $f'(a)$ or $\left.\frac{dy}{dx}\right|_{x=a}$.

#### 2. Differentiability at a Point (LHD and RHD)
Since $f'(a)$ is a limit as $h \to 0$, it exists if and only if both one-sided derivatives exist (finite) and are equal:
- **Left-Hand Derivative (LHD):** $f'_-(a) = \lim_{h \to 0^-} \frac{f(a + h) - f(a)}{h}$
- **Right-Hand Derivative (RHD):** $f'_+(a) = \lim_{h \to 0^+} \frac{f(a + h) - f(a)}{h}$

$f$ is **differentiable at $x = a$** $\iff$ $\text{LHD} = \text{RHD}$ (and both are finite).

#### 3. Relationship Between Differentiability and Continuity
This is one of the most frequently tested conceptual theorems in GATE:

> **Theorem:** If $f$ is **differentiable** at $x = a$, then $f$ **must be continuous** at $x = a$.
> $$\text{Differentiable at } a \implies \text{Continuous at } a$$
> *(Contrapositive: If $f$ is NOT continuous at $a$, it CANNOT be differentiable at $a$.)*

> **Crucial Warning (Converse is FALSE!):**  
> Being **continuous** at $x = a$ does **NOT** guarantee that $f$ is differentiable at $x = a$!

**Classic Counterexample: $f(x) = |x|$ at $x = 0$**
- Is $|x|$ continuous at $0$? **Yes!** $\lim_{x \to 0} |x| = 0 = f(0)$.
- Is $|x|$ differentiable at $0$? **No!**
  - $\text{LHD} = \lim_{h \to 0^-} \frac{|0 + h| - |0|}{h} = \lim_{h \to 0^-} \frac{-h}{h} = -1$.
  - $\text{RHD} = \lim_{h \to 0^+} \frac{|0 + h| - |0|}{h} = \lim_{h \to 0^+} \frac{h}{h} = +1$.
  - Since $\text{LHD} = -1 \neq +1 = \text{RHD}$, $f'(0)$ **does not exist**.

```
  4 Ways a Function Fails to Be Differentiable at x = a:
  1. Corner (e.g. |x| at 0)       2. Cusp (e.g. x^(2/3) at 0)
        \   /                             \ /
         \ /                               *
          * (LHD != RHD)               (LHD -> -inf, RHD -> +inf)

  3. Vertical Tangent (x^(1/3))   4. Any Discontinuity (jump/hole/asymptote)
          |                                o--->
          *                            <---*
     (slope = +-inf)
```

---

### E. Differentiation Rules and Formulas

#### 1. Basic Rules
Let $c$ be a constant, and $u = f(x)$, $v = g(x)$ be differentiable functions:
1. **Constant Rule:** $\frac{d}{dx}(c) = 0$ *(a flat horizontal line has slope $0$)*.
2. **Constant Multiple Rule:** $\frac{d}{dx}[c \cdot u] = c \cdot \frac{du}{dx}$.
3. **Sum / Difference Rule:** $\frac{d}{dx}[u \pm v] = \frac{du}{dx} \pm \frac{dv}{dx}$.
4. **Power Rule:** For any real number $n$,
   $$\frac{d}{dx}(x^n) = n x^{n - 1}$$
   *(Works for positive integers, negative powers like $x^{-2}$, and fractional powers like $\sqrt{x} = x^{1/2}$!)*

#### 2. Product Rule
$$\frac{d}{dx}[u \cdot v] = u \frac{dv}{dx} + v \frac{du}{dx} \qquad \text{(or } (uv)' = u'v + uv' \text{)}$$
> **Warning:** $(uv)' \neq u'v'$! You cannot just differentiate each factor separately.

#### 3. Quotient Rule
$$\frac{d}{dx}\left[\frac{u}{v}\right] = \frac{v \frac{du}{dx} - u \frac{dv}{dx}}{v^2} \qquad \text{(or } \left(\frac{u}{v}\right)' = \frac{u'v - uv'}{v^2} \text{)}$$
Memory aid: *"Low d-High minus High d-Low, over Low squared."*

#### 4. Chain Rule (For Composite Functions)
If $y = f(g(x))$ (outer function $f$, inner function $g$), then:
$$\frac{d}{dx}[f(g(x))] = f'(g(x)) \cdot g'(x)$$
Or, letting $u = g(x)$ so $y = f(u)$:
$$\frac{dy}{dx} = \frac{dy}{du} \cdot \frac{du}{dx}$$
Think of peeling an onion: differentiate the **outer** layer (keeping the inner expression untouched), then multiply by the derivative of the **inner** expression.

#### 5. Derivatives of Exponential, Logarithmic, and Trigonometric Functions
| Function $f(x)$ | Derivative $f'(x)$ | Chain Rule Form $\frac{d}{dx}[f(u)]$ |
| :--- | :--- | :--- |
| $e^x$ | $e^x$ | $e^u \cdot u'$ |
| $a^x$ ($a > 0$) | $a^x \ln(a)$ | $a^u \ln(a) \cdot u'$ |
| $\ln(x)$ ($x > 0$) | $\frac{1}{x}$ | $\frac{u'}{u}$ |
| $\log_a(x)$ ($x > 0$) | $\frac{1}{x \ln(a)}$ | $\frac{u'}{u \ln(a)}$ |
| $\sin(x)$ | $\cos(x)$ | $\cos(u) \cdot u'$ |
| $\cos(x)$ | $-\sin(x)$ | $-\sin(u) \cdot u'$ |
| $\tan(x)$ | $\sec^2(x)$ | $\sec^2(u) \cdot u'$ |
| $\cot(x)$ | $-\csc^2(x)$ | $-\csc^2(u) \cdot u'$ |
| $\sec(x)$ | $\sec(x)\tan(x)$ | $\sec(u)\tan(u) \cdot u'$ |
| $\csc(x)$ | $-\csc(x)\cot(x)$ | $-\csc(u)\cot(u) \cdot u'$ |

*(Notice the pattern: every "co-" trig function—$\cos, \cot, \csc$—has a **negative** sign in its derivative!)*

#### 6. Higher-Order Derivatives
Differentiating $f'(x)$ gives the **second derivative** $f''(x) = \frac{d^2 y}{dx^2}$ (which measures acceleration / curvature). Differentiating again gives $f'''(x) = \frac{d^3 y}{dx^3}$, and in general the **$n$-th derivative** is $f^{(n)}(x) = \frac{d^n y}{dx^n}$.

#### 7. Implicit Differentiation
Sometimes $x$ and $y$ are mixed together in an equation (like a circle $x^2 + y^2 = 25$) where it is hard or impossible to isolate $y = f(x)$.  
**Method:**
1. Differentiate **both sides** with respect to $x$.
2. Whenever you differentiate a term containing $y$, treat $y$ as a function of $x$ and apply the **Chain Rule**—multiply by $\frac{dy}{dx}$ (e.g., $\frac{d}{dx}(y^2) = 2y \frac{dy}{dx}$).
3. Algebraically solve the resulting equation for $\frac{dy}{dx}$.

---

### F. Worked Examples

#### Example 4.1 (Basic): Derivative from First Principles
Use the limit definition to find the derivative of $f(x) = x^2 + 3x$.

**Solution:**
1. Compute $f(x + h)$:
   $$f(x + h) = (x + h)^2 + 3(x + h) = x^2 + 2xh + h^2 + 3x + 3h$$
2. Subtract $f(x)$:
   $$f(x + h) - f(x) = (x^2 + 2xh + h^2 + 3x + 3h) - (x^2 + 3x) = 2xh + h^2 + 3h$$
3. Divide by $h$ (factoring $h$ out first):
   $$\frac{f(x + h) - f(x)}{h} = \frac{h(2x + h + 3)}{h} = 2x + h + 3 \quad (h \neq 0)$$
4. Take the limit as $h \to 0$:
   $$f'(x) = \lim_{h \to 0} (2x + h + 3) = 2x + 3.$$

---

#### Example 4.2 (Intermediate): Product, Quotient, and Chain Rules
Differentiate:
(a) $y = x^3 e^{2x}$  
(b) $y = \frac{\ln(x)}{x^2 + 1}$  
(c) $y = \sin(x^2 + 5)$

**Solution:**
**(a)** Use Product Rule with $u = x^3$ ($u' = 3x^2$) and $v = e^{2x}$ ($v' = e^{2x} \cdot 2 = 2e^{2x}$ by Chain Rule):
$$y' = (3x^2)e^{2x} + x^3(2e^{2x}) = x^2 e^{2x}(3 + 2x).$$

**(b)** Use Quotient Rule with $u = \ln(x)$ ($u' = \frac{1}{x}$) and $v = x^2 + 1$ ($v' = 2x$):
$$y' = \frac{(x^2 + 1)\left(\frac{1}{x}\right) - \ln(x)(2x)}{(x^2 + 1)^2} = \frac{x^2 + 1 - 2x^2 \ln(x)}{x(x^2 + 1)^2}.$$

**(c)** Use Chain Rule: outer function $\sin(u)$ has derivative $\cos(u)$; inner function $u = x^2 + 5$ has derivative $2x$:
$$y' = \cos(x^2 + 5) \cdot 2x = 2x\cos(x^2 + 5).$$

---

#### Example 4.3 (GATE-Level): Differentiability of a Piecewise Function
Find the values of $a$ and $b$ so that $f(x)$ is differentiable at $x = 1$:
$$f(x) = \begin{cases} x^2 + 3x + a & \text{if } x \le 1 \\ bx + 2 & \text{if } x > 1 \end{cases}$$

**Solution:**
Remember: **Differentiable at $1 \implies$ Continuous at $1$!** We get two equations: one from continuity, one from matching derivatives.

1. **Continuity at $x = 1$:**
   - $\text{LHL} = f(1) = 1^2 + 3(1) + a = 4 + a$.
   - $\text{RHL} = \lim_{x \to 1^+} (bx + 2) = b + 2$.
   - Setting $\text{LHL} = \text{RHL}$:
     $$4 + a = b + 2 \implies b - a = 2 \quad \text{(Equation 1)}$$

2. **Match LHD and RHD at $x = 1$:**
   - For $x < 1$, $f'(x) = 2x + 3$, so $\text{LHD} = 2(1) + 3 = 5$.
   - For $x > 1$, $f'(x) = b$, so $\text{RHD} = b$.
   - Setting $\text{LHD} = \text{RHD}$:
     $$b = 5$$

3. **Solve for $a$:** Substitute $b = 5$ into Equation 1:
   $$5 - a = 2 \implies a = 3.$$
   Thus $a = 3, b = 5$.

---

#### Example 4.4 (GATE-Level): Implicit Differentiation
Find $\frac{dy}{dx}$ for the curve $x^2 + xy + y^3 = 7$ at the point $(1, 2)$.

**Solution:**
1. Check that $(1, 2)$ is on the curve: $1^2 + (1)(2) + 2^3 = 1 + 2 + 8 = 11$? Wait—let's check: $1 + 2 + 8 = 11$, so let's evaluate at $(1, 2)$ for $x^2 + xy + y^3 = 11$ or let's use $(2, 1)$ for $x^2 + xy + y^3 = 7$ since $2^2 + 2(1) + 1^3 = 4 + 2 + 1 = 7$. Let's use $(2, 1)$!
2. Differentiate both sides with respect to $x$ (using Product Rule on $xy$ and Chain Rule on $y^3$):
   $$2x + \left(x \frac{dy}{dx} + y \cdot 1\right) + 3y^2 \frac{dy}{dx} = 0$$
3. Group terms with $\frac{dy}{dx}$ on the left and move the rest to the right:
   $$(x + 3y^2)\frac{dy}{dx} = -2x - y$$
4. Solve for $\frac{dy}{dx}$:
   $$\frac{dy}{dx} = \frac{-2x - y}{x + 3y^2}$$
5. Plug in $(x, y) = (2, 1)$:
   $$\left.\frac{dy}{dx}\right|_{(2, 1)} = \frac{-2(2) - 1}{2 + 3(1)^2} = \frac{-5}{5} = -1.$$

---

### G. Common Mistakes

1. **Forgetting the Chain Rule:** Writing $\frac{d}{dx}(e^{2x}) = e^{2x}$ instead of $2e^{2x}$, or $\frac{d}{dx}(\sin(3x)) = \cos(3x)$ instead of $3\cos(3x)$.
2. **Applying the Power Rule to $a^x$ or $x^x$:**
   - $\frac{d}{dx}(2^x) \neq x \cdot 2^{x-1}$! The base is constant and the exponent is variable, so $\frac{d}{dx}(2^x) = 2^x \ln 2$.
   - For $x^x$ (both base and exponent vary), use **logarithmic differentiation**: $y = x^x \implies \ln y = x \ln x \implies \frac{y'}{y} = \ln x + 1 \implies y' = x^x(\ln x + 1)$.
3. **Assuming $\text{LHD} = \text{RHD}$ is enough without checking continuity:** Always check continuity first! A jump discontinuity can have equal slopes on both sides (e.g., $f(x) = x$ for $x < 0$ and $f(x) = x + 5$ for $x \ge 0$ has $\text{LHD} = \text{RHD} = 1$, yet it is NOT differentiable at $0$ because it isn't continuous at $0$).

---

## Topic 5: Taylor Series

### A. Introduction

**What is a Taylor series?**  
A Taylor series lets us rewrite complicated functions—like $e^x$, $\sin(x)$, or $\ln(1 + x)$—as **infinitely long polynomials**. If we chop off the infinite series after a few terms, we get a **Taylor polynomial**, which is an easy-to-compute approximation of the function near a chosen point.

**Why do we need it?**  
Computers can only add, subtract, multiply, and divide. When you ask Python or a calculator for $\sin(0.2)$ or $e^{0.1}$, it doesn't have a giant lookup table—it evaluates a polynomial!  
In **Machine Learning and Optimization**, Taylor series are the foundation of:
- **Gradient Descent** (1st-order Taylor approximation: approximate the loss surface locally by a tangent line), and
- **Newton's Method** (2nd-order Taylor approximation: approximate the loss surface locally by a parabola).

---

### B. Prerequisites

- Higher-order derivatives: $f'(x), f''(x), f'''(x), \dots, f^{(n)}(x)$.
- **Factorials ($n!$):** For a non-negative integer $n$:
  $$0! = 1, \quad 1! = 1, \quad 2! = 2, \quad 3! = 6, \quad 4! = 24, \quad n! = n \cdot (n-1) \cdots 2 \cdot 1.$$

---

### C. Intuitive Explanation

Suppose you know everything about a smooth curve $f(x)$ at a single point $x = a$ (its height $f(a)$, its slope $f'(a)$, its curvature $f''(a)$, etc.), and you want to guess $f(x)$ at a nearby point:

1. **0th-order approximation (Constant):** Assume $f(x) \approx f(a)$. Accurate only right at $x = a$.
2. **1st-order approximation (Tangent Line):** Match both height and slope:
   $$P_1(x) = f(a) + f'(a)(x - a)$$
   Now our line follows the curve's direction!
3. **2nd-order approximation (Parabola):** Match height, slope, and curvature:
   $$P_2(x) = f(a) + f'(a)(x - a) + \frac{f''(a)}{2!}(x - a)^2$$
   Now our curve bends the same way $f(x)$ bends!

```
  Approximating y = cos(x) near x = 0:
    y
  1 +------*------   <-- P_0(x) = 1 (flat line)
    |    /   \
    |   /     \      <-- P_2(x) = 1 - x^2/2 (parabola hugs cos(x) closely!)
    |  *       *
  --+--+-------+--> x
       -pi/2   pi/2
```

Each extra derivative term makes the polynomial hug the true curve over a wider interval around $a$.

---

### D. Formal Explanation

#### 1. What is a Series?
- A **sequence** is an ordered list of numbers: $a_0, a_1, a_2, \dots$.
- An **infinite series** is the sum of the terms of a sequence:
  $$\sum_{n=0}^{\infty} a_n = a_0 + a_1 + a_2 + a_3 + \dots$$
- The **$N$-th partial sum** is $S_N = \sum_{n=0}^{N} a_n$. If $\lim_{N \to \infty} S_N = S$ (a finite number), we say the series **converges** to $S$; otherwise it **diverges**.

#### 2. Power Series
A **power series centered at $x = a$** is an infinite series with powers of $(x - a)$:
$$\sum_{n=0}^{\infty} c_n (x - a)^n = c_0 + c_1(x - a) + c_2(x - a)^2 + c_3(x - a)^3 + \dots$$
where $c_n$ are constant coefficients. Every power series has a **radius of convergence** $R \ge 0$ such that it converges for $|x - a| < R$ and diverges for $|x - a| > R$ (for some functions like $e^x$, $\sin x$, $\cos x$, $R = \infty$, meaning it converges for all $x \in \mathbb{R}$).

#### 3. Taylor Series and Maclaurin Series
Suppose $f(x)$ is infinitely differentiable at $x = a$. Its **Taylor series centered at $x = a$** is:
$$f(x) = \sum_{n=0}^{\infty} \frac{f^{(n)}(a)}{n!}(x - a)^n = f(a) + f'(a)(x - a) + \frac{f''(a)}{2!}(x - a)^2 + \frac{f'''(a)}{3!}(x - a)^3 + \dots$$

When we choose the center **$a = 0$**, the Taylor series gets a special name—the **Maclaurin series**:
$$f(x) = \sum_{n=0}^{\infty} \frac{f^{(n)}(0)}{n!} x^n = f(0) + f'(0)x + \frac{f''(0)}{2!}x^2 + \frac{f'''(0)}{3!}x^3 + \dots$$

#### 4. Taylor Polynomial
Truncating the Taylor series at degree $n$ gives the **$n$-th degree Taylor polynomial** $P_n(x)$:
$$P_n(x) = \sum_{k=0}^{n} \frac{f^{(k)}(a)}{k!}(x - a)^k$$

---

### E. Derivation, Standard Expansions, and Remainder

#### 1. Step-by-Step Derivation of the Taylor Formula
Suppose $f(x)$ can be written as a power series centered at $a$:
$$f(x) = c_0 + c_1(x - a) + c_2(x - a)^2 + c_3(x - a)^3 + c_4(x - a)^4 + \dots$$
How do we find $c_0, c_1, c_2, \dots$?
- **Plug in $x = a$:** Every $(x - a)$ term becomes $0$, leaving:
  $$f(a) = c_0 \implies c_0 = \frac{f(a)}{0!}.$$
- **Differentiate once and plug in $x = a$:**
  $$f'(x) = c_1 + 2c_2(x - a) + 3c_3(x - a)^2 + \dots \implies f'(a) = c_1 \implies c_1 = \frac{f'(a)}{1!}.$$
- **Differentiate twice and plug in $x = a$:**
  $$f''(x) = 2c_2 + 3\cdot 2 c_3(x - a) + \dots \implies f''(a) = 2! \, c_2 \implies c_2 = \frac{f''(a)}{2!}.$$
- **In general, differentiate $n$ times and plug in $x = a$:**
  $$f^{(n)}(a) = n! \, c_n \implies c_n = \frac{f^{(n)}(a)}{n!}.$$
That's why the $n!$ appears in the denominator—it cancels the $n!$ brought down by differentiating $(x - a)^n$ repeatedly!

#### 2. Common Standard Maclaurin Expansions ($a = 0$)
| Function | Expansion | Interval of Convergence |
| :--- | :--- | :--- |
| $e^x$ | $1 + x + \frac{x^2}{2!} + \frac{x^3}{3!} + \frac{x^4}{4!} + \dots$ | All $x \in \mathbb{R}$ |
| $\sin(x)$ | $x - \frac{x^3}{3!} + \frac{x^5}{5!} - \frac{x^7}{7!} + \dots$ *(odd powers)* | All $x \in \mathbb{R}$ |
| $\cos(x)$ | $1 - \frac{x^2}{2!} + \frac{x^4}{4!} - \frac{x^6}{6!} + \dots$ *(even powers)* | All $x \in \mathbb{R}$ |
| $\frac{1}{1 - x}$ | $1 + x + x^2 + x^3 + x^4 + \dots$ *(geometric series)* | $|x| < 1$ |
| $\ln(1 + x)$ | $x - \frac{x^2}{2} + \frac{x^3}{3} - \frac{x^4}{4} + \dots$ *(no factorials!)* | $-1 < x \le 1$ |
| $(1 + x)^k$ | $1 + kx + \frac{k(k-1)}{2!}x^2 + \frac{k(k-1)(k-2)}{3!}x^3 + \dots$ | $|x| < 1$ (all $x$ if $k \in \mathbb{Z}_{\ge 0}$) |

#### 3. Error and Remainder (Lagrange Form)
When we approximate $f(x)$ by $P_n(x)$, the exact error is $R_n(x) = f(x) - P_n(x)$.  
**Taylor's Theorem (Lagrange Remainder):** If $f$ has $n + 1$ continuous derivatives on an interval containing $a$ and $x$, then there exists some number $c$ strictly between $a$ and $x$ such that:
$$R_n(x) = \frac{f^{(n+1)}(c)}{(n + 1)!}(x - a)^{n+1}$$
If we know an upper bound $|f^{(n+1)}(t)| \le M$ for all $t$ between $a$ and $x$, then the **maximum possible error** is bounded by:
$$|R_n(x)| \le \frac{M}{(n + 1)!}|x - a|^{n+1}.$$

---

### F. Worked Examples

#### Example 5.1 (Basic): Deriving a Taylor Polynomial Centered at $a \neq 0$
Find the 2nd-degree Taylor polynomial $P_2(x)$ for $f(x) = \sqrt{x}$ centered at $a = 4$, and use it to approximate $\sqrt{4.2}$.

**Solution:**
1. Compute $f(x)$ and its derivatives at $a = 4$:
   - $f(x) = x^{1/2} \implies f(4) = \sqrt{4} = 2$.
   - $f'(x) = \frac{1}{2}x^{-1/2} \implies f'(4) = \frac{1}{2(2)} = \frac{1}{4} = 0.25$.
   - $f''(x) = -\frac{1}{4}x^{-3/2} \implies f''(4) = -\frac{1}{4(4^{3/2})} = -\frac{1}{4(8)} = -\frac{1}{32}$.
2. Write $P_2(x)$:
   $$P_2(x) = f(4) + f'(4)(x - 4) + \frac{f''(4)}{2!}(x - 4)^2 = 2 + \frac{1}{4}(x - 4) - \frac{1}{64}(x - 4)^2.$$
3. Plug in $x = 4.2$ (so $x - 4 = 0.2$):
   $$P_2(4.2) = 2 + 0.25(0.2) - \frac{1}{64}(0.2)^2 = 2 + 0.05 - \frac{0.04}{64} = 2.05 - 0.000625 = 2.049375.$$
   *(For comparison, the true value is $\sqrt{4.2} \approx 2.049390$, accurate to 4 decimal places!)*

---

#### Example 5.2 (Intermediate): Using Standard Series to Evaluate a Limit
Evaluate $\lim_{x \to 0} \frac{e^x - 1 - x}{x^2}$ using Maclaurin series.

**Solution:**
1. Substitute $e^x = 1 + x + \frac{x^2}{2!} + \frac{x^3}{3!} + \dots$ into the numerator:
   $$e^x - 1 - x = \left(1 + x + \frac{x^2}{2} + \frac{x^3}{6} + \dots\right) - 1 - x = \frac{x^2}{2} + \frac{x^3}{6} + \dots$$
2. Divide by $x^2$:
   $$\frac{e^x - 1 - x}{x^2} = \frac{1}{2} + \frac{x}{6} + \dots$$
3. Let $x \to 0$: all terms with $x$ vanish, leaving $\frac{1}{2}$.

---

#### Example 5.3 (GATE-Level): Error Bound with Lagrange Remainder
Approximate $e^{0.1}$ using the 2nd-degree Maclaurin polynomial $P_2(x) = 1 + x + \frac{x^2}{2}$, and find an upper bound on the error $|R_2(0.1)|$ (using $e^{0.1} < 3$).

**Solution:**
1. **Approximation:**
   $$P_2(0.1) = 1 + 0.1 + \frac{(0.1)^2}{2} = 1 + 0.1 + 0.005 = 1.105.$$
2. **Error Bound ($n = 2, a = 0, x = 0.1$):**
   $$R_2(0.1) = \frac{f^{(3)}(c)}{3!}(0.1)^3 \quad \text{for some } c \in (0, 0.1).$$
   Since $f(x) = e^x$, $f^{(3)}(c) = e^c$. For $c \in (0, 0.1)$, $e^c < e^{0.1} < 3$.
   $$|R_2(0.1)| \le \frac{3}{6} (0.1)^3 = 0.5 \times 0.001 = 0.0005.$$
   So $1.105$ is guaranteed to be within $0.0005$ of the true value of $e^{0.1}$!

---

### G. Common Mistakes

1. **Forgetting the $n!$ in the denominator:** In $P_2(x)$, the coefficient of $(x - a)^2$ is $\frac{f''(a)}{2}$, *not* $f''(a)$.
2. **Confusing $\ln(1 + x)$ with $e^x$:** In $\ln(1 + x) = x - \frac{x^2}{2} + \frac{x^3}{3} - \dots$, the denominators are $1, 2, 3, 4$ (NOT $1!, 2!, 3!, 4!$).
3. **Using a Maclaurin series far away from $x = 0$ (or outside its interval of convergence):** For example, $\frac{1}{1-x} = 1 + x + x^2 + \dots$ is completely invalid at $x = 2$ (where $1 + 2 + 4 + \dots \to \infty$, while $\frac{1}{1-2} = -1$).

---

## Topic 6: Maxima and Minima

### A. Introduction

**What are maxima and minima?**  
They are the **peaks** (highest points) and **valleys** (lowest points) of a function.

**Why do we need them?**  
Almost every problem in engineering, economics, and AI comes down to finding the "best" value:
- **Maximize** profit, accuracy, battery life, or likelihood.
- **Minimize** cost, fuel consumption, travel time, or machine learning loss (error).

---

### B. Prerequisites

- Computing first derivatives $f'(x)$ and second derivatives $f''(x)$.
- Solving equations like $f'(x) = 0$.
- Determining where an expression is positive ($> 0$) or negative ($< 0$).

---

### C. Intuitive Explanation

Imagine hiking along a mountain trail whose elevation is $f(x)$:
- At the top of a hill (a **local maximum**), the trail briefly flattens out horizontally before going back down. Flat ground means **slope $= 0$**, i.e., $f'(x) = 0$.
- At the bottom of a valley (a **local minimum**), the trail also briefly flattens out ($f'(x) = 0$) before going back up.
- **Wait!** Could the trail flatten out ($f'(x) = 0$) and *still* keep going up (like a flat resting ledge on a steep climb, as in $y = x^3$ at $x = 0$)? **Yes!** That's why finding where $f'(x) = 0$ is **NOT** enough—you must *prove* whether the flat spot is a peak, a valley, or neither!
- What if the trail has a sharp V-shaped spike (like $f(x) = |x|$)? There the slope jumps from $-1$ to $+1$, so $f'(0)$ is **undefined**, yet it is still a valley!
- Finally, if your hike starts at $x = a$ and ends at $x = b$, the highest or lowest point of the entire hike could simply be at the **start or end boundary** ($x = a$ or $x = b$).

```
    y
    |   Global Max (boundary)
    |   *
    |    \        Local Max (f'=0)          * Global/Local Max?
    |     \          *                     /
    |      \       /   \                 /
    |       \    /       \    Inflection/
    |        \ /           \  (flat)   /
    |         *              *-------*
    |      Local Min        (f'=0, f''=0)
  --+---------+------+-------+-------+------> x
    a        c1     c2      c3       b
```

---

### D. Formal Explanation

#### 1. Local vs. Global Extrema
Let $D$ be the domain of $f$:
- **Local (Relative) Maximum:** $f(c)$ is a local maximum if $f(c) \ge f(x)$ for all $x$ in some open interval around $c$.
- **Local (Relative) Minimum:** $f(c)$ is a local minimum if $f(c) \le f(x)$ for all $x$ in some open interval around $c$.
- **Global (Absolute) Maximum:** $f(c)$ is the global maximum if $f(c) \ge f(x)$ for **all** $x \in D$.
- **Global (Absolute) Minimum:** $f(c)$ is the global minimum if $f(c) \le f(x)$ for **all** $x \in D$.

#### 2. Stationary Points vs. Critical Points
Be very careful with these two definitions—GATE questions often test the distinction:
- **Stationary Point:** An interior point $c$ where **$f'(c) = 0$**.
- **Critical Point:** An interior point $c$ where **either $f'(c) = 0$ OR $f'(c)$ does not exist** (while $f(c)$ is defined).

> Every stationary point is a critical point, but a critical point (like $x = 0$ for $|x|$) might not be a stationary point.

#### 3. Crucial Distinction: Finding Candidates vs. Proving Max/Min

> **IMPORTANT RULE:** Solving $f'(x) = 0$ **ONLY finds candidate (stationary) points**. It does **NOT** prove that a point is a maximum or a minimum!
>
> You must always follow a **Two-Stage Process**:
> - **Stage 1 (Find Candidates):** Find all critical points ($f'(x) = 0$ or $f'(x)$ DNE) and boundary endpoints.
> - **Stage 2 (Classify / Prove):** Use the **First Derivative Test**, **Second Derivative Test**, or **direct value comparison** (on a closed interval) to *prove* whether each candidate is a maximum, minimum, or neither (a saddle/inflection point).

#### 4. Concavity, Convexity, and Inflection Points
Look at how the curve bends:
- **Convex (Concave Up) on an interval:** The curve bends **upward** like a cup ($\cup$). Tangent lines lie *below* the curve, and slopes $f'(x)$ are increasing.
  - Test: **$f''(x) \ge 0$** (strictly convex if $f''(x) > 0$).
- **Concave (Concave Down) on an interval:** The curve bends **downward** like a frown ($\cap$). Tangent lines lie *above* the curve, and slopes $f'(x)$ are decreasing.
  - Test: **$f''(x) \le 0$** (strictly concave if $f''(x) < 0$).
- **Inflection Point:** A point $(c, f(c))$ where the curve **changes concavity** (from concave up to concave down, or vice versa).
  - At an inflection point (if $f''$ exists), **$f''(c) = 0$** and **$f''(x)$ changes sign** across $c$. *(Warning: $f''(c) = 0$ alone does NOT guarantee an inflection point—for example, $f(x) = x^4$ has $f''(0) = 0$, but $f''(x) = 12x^2 \ge 0$ on both sides, so it stays concave up and $x = 0$ is a minimum, not an inflection point!)*

---

### E. Tests for Maxima and Minima & Boundary Conditions

#### 1. First Derivative Test (Always Works for Continuous Functions)
Suppose $c$ is a critical point of a continuous function $f$:
- If $f'(x)$ changes sign from **positive ($+$) to negative ($-$)** as $x$ passes through $c$ (rising then falling): $c$ is a **local maximum**.
- If $f'(x)$ changes sign from **negative ($-$) to positive ($+$)** as $x$ passes through $c$ (falling then rising): $c$ is a **local minimum**.
- If $f'(x)$ does **not** change sign (e.g., $+$ to $+$, or $-$ to $-$): $c$ is **neither** a local max nor a local min (e.g., $x^3$ at $x = 0$).

#### 2. Second Derivative Test (Fastest When $f''$ Is Easy to Compute)
Suppose $f'(c) = 0$ (a stationary point) and $f''$ is continuous near $c$:
- If **$f''(c) < 0$** (concave down $\cap$): $c$ is a **local maximum**.
- If **$f''(c) > 0$** (concave up $\cup$): $c$ is a **local minimum**.
- If **$f''(c) = 0$**: The test is **INCONCLUSIVE**! (Could be a local max like $-x^4$, local min like $x^4$, or neither like $x^3$.) You *must* fall back to the First Derivative Test or check higher derivatives.

#### 3. Boundary Conditions (Extreme Value Theorem)
If $f$ is continuous on a **closed, bounded interval $[a, b]$**, it is guaranteed to attain both a global maximum and a global minimum on $[a, b]$.  
**Closed Interval Method:**
1. Find all critical points of $f$ strictly inside $(a, b)$.
2. Evaluate $f(x)$ at every interior critical point **AND at both endpoints $a$ and $b$**.
3. The largest value is the **global maximum**; the smallest value is the **global minimum**.

---

### F. Worked Examples

#### Example 6.1 (Basic): Finding and Proving Local Extrema
Find and classify all stationary points of $f(x) = x^3 - 3x^2 - 9x + 5$.

**Solution:**
1. **Stage 1 — Find stationary points ($f'(x) = 0$):**
   $$f'(x) = 3x^2 - 6x - 9 = 3(x^2 - 2x - 3) = 3(x - 3)(x + 1)$$
   Setting $f'(x) = 0$ gives $x = -1$ and $x = 3$.
2. **Stage 2 — Prove max or min using Second Derivative Test:**
   $$f''(x) = 6x - 6$$
   - At $x = -1$: $f''(-1) = 6(-1) - 6 = -12 < 0 \implies$ **Local Maximum** at $x = -1$, with value $f(-1) = (-1)^3 - 3(-1)^2 - 9(-1) + 5 = 10$.
   - At $x = 3$: $f''(3) = 6(3) - 6 = 12 > 0 \implies$ **Local Minimum** at $x = 3$, with value $f(3) = 27 - 27 - 27 + 5 = -22$.
3. **Inflection Point:** Set $f''(x) = 0 \implies 6x - 6 = 0 \implies x = 1$. Since $f''$ changes from negative ($x < 1$) to positive ($x > 1$), $(1, -6)$ is an inflection point.

---

#### Example 6.2 (Intermediate): Closed Interval with Boundary Conditions
Find the global maximum and global minimum of $f(x) = x^3 - 3x + 1$ on the closed interval $[0, 2]$.

**Solution:**
1. **Find interior critical points in $(0, 2)$:**
   $$f'(x) = 3x^2 - 3 = 3(x - 1)(x + 1) = 0 \implies x = 1 \text{ or } x = -1.$$
   Only $x = 1$ lies inside $[0, 2]$ (discard $x = -1$ because it is outside our interval!).
2. **Evaluate $f$ at critical point and both boundaries:**
   - Left boundary: $f(0) = 0 - 0 + 1 = 1$.
   - Critical point: $f(1) = 1 - 3 + 1 = -1$.
   - Right boundary: $f(2) = 8 - 6 + 1 = 3$.
3. **Compare:**
   - **Global Minimum** is $-1$ (at $x = 1$).
   - **Global Maximum** is $3$ (at the boundary $x = 2$).

---

#### Example 6.3 (GATE-Level): Inconclusive Second Derivative Test
Classify the stationary points of $f(x) = x^4 - 4x^3$.

**Solution:**
1. $f'(x) = 4x^3 - 12x^2 = 4x^2(x - 3) = 0 \implies x = 0$ and $x = 3$.
2. Compute $f''(x) = 12x^2 - 24x$:
   - At $x = 3$: $f''(3) = 12(9) - 24(3) = 36 > 0 \implies$ **Local Minimum**.
   - At $x = 0$: $f''(0) = 0 \implies$ Second Derivative Test is **inconclusive**!
3. **Use First Derivative Test around $x = 0$:** Note $4x^2 > 0$ for all $x \neq 0$.
   - For $x = -0.1$: $f'(-0.1) = 4(0.01)(-3.1) < 0$.
   - For $x = +0.1$: $f'(0.1) = 4(0.01)(-2.9) < 0$.
   - Since $f'(x)$ stays negative on both sides of $0$ (no sign change), $x = 0$ is **neither** a maximum nor a minimum (it is an **inflection point**, since $f''$ changes from $+$ to $-$ at $0$).

---

### G. Common Mistakes

1. **Stopping after solving $f'(x) = 0$:** Never assume a stationary point is a max or min without running a derivative test!
2. **Thinking $f''(c) = 0$ means "inflection point":** As seen in $f(x) = x^4$ at $x = 0$, $f''(0) = 0$ can still be a local minimum! Always check if $f''$ *changes sign*.
3. **Forgetting to check boundary endpoints on $[a, b]$:** In Example 6.2, the global maximum occurred at $x = 2$, where $f'(2) \neq 0$.
4. **Keeping critical points outside the given domain/interval:** Always check whether a root of $f'(x) = 0$ actually lies inside the allowed interval.

---

## Topic 7: Single-Variable Optimization

### A. Introduction

**What is single-variable optimization?**  
Optimization is the process of finding the **single best choice** (input $x$) that maximizes or minimizes a quantity of interest (like profit, area, cost, or prediction error), while obeying real-world limits (**constraints**).

---

### B. Intuitive Real-World Problem (Before Formal Math)

Imagine you are a farmer with **$100\text{ meters}$ of fencing**, and you want to enclose a **rectangular garden** against a straight stone wall (so you only need to fence **three** sides: two widths $x$ and one length $y$). What dimensions give the **largest possible area**?

```
  ====================================== (Existing Stone Wall)
         |                      |
       x |     Area = x * y     | x
         |                      |
         +----------------------+
                    y
```

Let's think:
- If you make the garden very narrow ($x = 1\text{ m}$), then $y = 100 - 2(1) = 98\text{ m}$, giving $\text{Area} = 1 \times 98 = 98\text{ m}^2$.
- If you make $x = 25\text{ m}$, then $y = 100 - 2(25) = 50\text{ m}$, giving $\text{Area} = 25 \times 50 = 1250\text{ m}^2$!
- If you make $x = 45\text{ m}$, then $y = 100 - 2(45) = 10\text{ m}$, giving $\text{Area} = 45 \times 10 = 450\text{ m}^2$.

Notice how the area goes up, hits a peak, and goes back down! Instead of guessing values forever, calculus lets us find the **exact** peak in three lines of algebra:
1. **Objective:** Maximize $A = x \cdot y$.
2. **Constraint:** $2x + y = 100 \implies y = 100 - 2x$.
3. **Substitute constraint into objective** to get a single-variable function:
   $$A(x) = x(100 - 2x) = 100x - 2x^2, \quad \text{for } x \in [0, 50].$$
4. **Differentiate and set to $0$:**
   $$A'(x) = 100 - 4x = 0 \implies x = 25\text{ m}.$$
5. **Prove it's a maximum:** $A''(x) = -4 < 0$ (concave down everywhere!), so $x = 25\text{ m}$ (with $y = 50\text{ m}$) gives the **maximum** area $1250\text{ m}^2$. (At boundaries $x = 0$ and $x = 50$, $A = 0$.)

---

### C. Formal Formulation & Step-by-Step Method

A general **single-variable optimization problem** has three components:
1. **Decision Variable:** The quantity $x$ we control.
2. **Objective Function:** $f(x)$, the quantity to maximize or minimize:
   $$\max_{x \in D} f(x) \quad \text{or} \quad \min_{x \in D} f(x)$$
3. **Constraints:** Restrictions on $x$ (e.g., $a \le x \le b$, $x > 0$, or a relation between two variables $g(x, y) = c$ that lets us eliminate $y$).

#### Universal 5-Step Optimization Recipe
1. **Understand & Draw:** Identify what is given and what needs to be maximized/minimized.
2. **Formulate:** Write the objective function and any constraint equations.
3. **Reduce to One Variable:** Use constraints to express the objective strictly as $f(x)$, and determine the valid **feasible interval** (domain/boundaries) for $x$.
4. **Find Candidates:** Compute $f'(x)$ and find all critical points ($f'(x) = 0$ or $f'(x)$ DNE) inside the feasible interval.
5. **Prove Optimality & Check Boundaries:** Use the Second Derivative Test, First Derivative Test, or Closed Interval comparison (including endpoints!) to confirm the global optimum, then answer the exact question asked.

---

### D. Worked Examples

#### Example 7.1 (Basic — Geometry/Manufacturing): Minimizing Material
An open-top square-based box must have a volume of $32\text{ cm}^3$. Find the side length $x$ of the square base that **minimizes the total surface area** of material used.

**Solution:**
1. **Variables:** Let base side $= x$ ($x > 0$) and height $= h$ ($h > 0$).
2. **Objective (Surface Area):** Base area ($x^2$) + 4 side walls ($4xh$):
   $$S = x^2 + 4xh$$
3. **Constraint (Volume):** $x^2 h = 32 \implies h = \frac{32}{x^2}$.
4. **Reduce to one variable ($x > 0$):**
   $$S(x) = x^2 + 4x\left(\frac{32}{x^2}\right) = x^2 + \frac{128}{x} = x^2 + 128 x^{-1}$$
5. **Find critical points:**
   $$S'(x) = 2x - \frac{128}{x^2} = 0 \implies 2x = \frac{128}{x^2} \implies x^3 = 64 \implies x = 4\text{ cm}.$$
6. **Prove it's a minimum:**
   $$S''(x) = 2 + \frac{256}{x^3}.$$
   At $x = 4$, $S''(4) = 2 + \frac{256}{64} = 6 > 0$, so $x = 4\text{ cm}$ is a **local (and global, since $S''(x) > 0$ for all $x > 0$) minimum**. The minimum surface area is $4^2 + \frac{128}{4} = 48\text{ cm}^2$.

---

#### Example 7.2 (Intermediate — Data Science / ML Loss Minimization): Optimal Constant Predictor
Suppose we have 4 observed data points: $y_1 = 2, y_2 = 5, y_3 = 6, y_4 = 11$. We want to pick a single number $w \in \mathbb{R}$ that minimizes the **Mean Squared Error (MSE)** loss:
$$L(w) = \frac{1}{4}\left[(w - 2)^2 + (w - 5)^2 + (w - 6)^2 + (w - 11)^2\right]$$

**Solution:**
1. **Differentiate $L(w)$ with respect to $w$** (using the Chain Rule on each square):
   $$L'(w) = \frac{1}{4}\left[2(w - 2) + 2(w - 5) + 2(w - 6) + 2(w - 11)\right] = \frac{1}{2}\left[(w - 2) + (w - 5) + (w - 6) + (w - 11)\right]$$
   $$L'(w) = \frac{1}{2}(4w - 24) = 2w - 12.$$
2. **Set $L'(w) = 0$:**
   $$2w - 12 = 0 \implies w = 6.$$
3. **Prove it's a global minimum:**
   $$L''(w) = 2 > 0 \quad \text{for all } w \in \mathbb{R}.$$
   Since $L''(w) > 0$ everywhere, $L(w)$ is strictly convex and $w = 6$ is the **unique global minimum**!  
   *(Notice: $\frac{2 + 5 + 6 + 11}{4} = 6$—this proves why the **sample mean** is the exact minimizer of squared error!)*

---

#### Example 7.3 (GATE-Level — Constrained Interval Optimization):
Find the maximum and minimum values of $f(x) = x + \frac{4}{x}$ on the interval $[1, 4]$.

**Solution:**
1. **Check domain:** $f$ is continuous and differentiable on $[1, 4]$.
2. **Find interior critical points:**
   $$f'(x) = 1 - \frac{4}{x^2} = 0 \implies x^2 = 4 \implies x = 2 \text{ or } x = -2.$$
   Only $x = 2$ lies in $[1, 4]$.
3. **Evaluate at critical point and boundaries:**
   - $f(1) = 1 + \frac{4}{1} = 5$.
   - $f(2) = 2 + \frac{4}{2} = 4$.
   - $f(4) = 4 + \frac{4}{4} = 5$.
4. **Conclusion:**
   - **Global Minimum** is $4$ (at $x = 2$, where $f''(2) = \frac{8}{2^3} = 1 > 0$).
   - **Global Maximum** is $5$ (attained at **both** boundary endpoints $x = 1$ and $x = 4$).

---

## Quick Reference Sheets

### Standard Limits Reference Sheet

| Category | Limit Formula | Condition / Note |
| :--- | :--- | :--- |
| **Power / Polynomial** | $\lim_{x \to \infty} \frac{1}{x^p} = 0$ | $p > 0$ |
| **Algebraic** | $\lim_{x \to a} \frac{x^n - a^n}{x - a} = n a^{n-1}$ | Any rational $n$ ($a > 0$ if $n$ non-integer) |
| **Trig (Sine)** | $\lim_{x \to 0} \frac{\sin x}{x} = 1$ | $x$ in radians |
| **Trig (Tangent)** | $\lim_{x \to 0} \frac{\tan x}{x} = 1$ | $x$ in radians |
| **Trig (Cosine)** | $\lim_{x \to 0} \frac{1 - \cos x}{x^2} = \frac{1}{2}$ | Also $\lim_{x \to 0} \frac{1 - \cos x}{x} = 0$ |
| **Exponential ($e$)** | $\lim_{x \to 0} \frac{e^x - 1}{x} = 1$ | Base $e$ |
| **Exponential ($a$)** | $\lim_{x \to 0} \frac{a^x - 1}{x} = \ln(a)$ | $a > 0$ |
| **Logarithmic** | $\lim_{x \to 0} \frac{\ln(1 + x)}{x} = 1$ | Natural log |
| **Euler ($1^\infty$)** | $\lim_{x \to \infty} \left(1 + \frac{k}{x}\right)^x = e^k$ | Equivalent: $\lim_{x \to 0} (1 + kx)^{1/x} = e^k$ |
| **General $1^\infty$** | $\lim_{x \to a} [f(x)]^{g(x)} = \exp\!\left(\lim_{x \to a} g(x)[f(x)-1]\right)$ | When $f(x) \to 1$ and $g(x) \to \infty$ |

---

### Differentiation Formula Sheet

| Rule / Function | Formula |
| :--- | :--- |
| **Constant / Multiple** | $(c)' = 0$, $\quad (cu)' = c u'$ |
| **Sum / Difference** | $(u \pm v)' = u' \pm v'$ |
| **Power Rule** | $\frac{d}{dx}(x^n) = n x^{n-1}$ |
| **Product Rule** | $(uv)' = u'v + uv'$ |
| **Quotient Rule** | $\left(\frac{u}{v}\right)' = \frac{u'v - uv'}{v^2}$ |
| **Chain Rule** | $\frac{d}{dx}[f(g(x))] = f'(g(x)) \cdot g'(x)$ |
| **Exponentials** | $(e^x)' = e^x$, $\quad (a^x)' = a^x \ln(a)$ |
| **Logarithms** | $(\ln x)' = \frac{1}{x}$, $\quad (\log_a x)' = \frac{1}{x \ln(a)}$ |
| **Trigonometric** | $(\sin x)' = \cos x$, $\quad (\cos x)' = -\sin x$, $\quad (\tan x)' = \sec^2 x$ |
| **Reciprocal Trig** | $(\cot x)' = -\csc^2 x$, $\quad (\sec x)' = \sec x \tan x$, $\quad (\csc x)' = -\csc x \cot x$ |
| **Inverse Trig (Bonus)** | $(\arcsin x)' = \frac{1}{\sqrt{1-x^2}}$, $\quad (\arccos x)' = \frac{-1}{\sqrt{1-x^2}}$, $\quad (\arctan x)' = \frac{1}{1+x^2}$ |

---

### Taylor Series Reference Table

- **General Taylor Series at $x = a$:**
  $$f(x) = \sum_{n=0}^{\infty} \frac{f^{(n)}(a)}{n!}(x - a)^n$$
- **Lagrange Remainder:** $R_n(x) = \frac{f^{(n+1)}(c)}{(n+1)!}(x - a)^{n+1}$ for some $c$ between $a$ and $x$.

| Function | Maclaurin Series ($a = 0$) | Valid For |
| :--- | :--- | :--- |
| $e^x$ | $1 + x + \frac{x^2}{2!} + \frac{x^3}{3!} + \frac{x^4}{4!} + \dots$ | $x \in \mathbb{R}$ |
| $\sin(x)$ | $x - \frac{x^3}{3!} + \frac{x^5}{5!} - \frac{x^7}{7!} + \dots$ | $x \in \mathbb{R}$ |
| $\cos(x)$ | $1 - \frac{x^2}{2!} + \frac{x^4}{4!} - \frac{x^6}{6!} + \dots$ | $x \in \mathbb{R}$ |
| $\frac{1}{1 - x}$ | $1 + x + x^2 + x^3 + x^4 + \dots$ | $|x| < 1$ |
| $\frac{1}{1 + x}$ | $1 - x + x^2 - x^3 + x^4 - \dots$ | $|x| < 1$ |
| $\ln(1 + x)$ | $x - \frac{x^2}{2} + \frac{x^3}{3} - \frac{x^4}{4} + \dots$ | $-1 < x \le 1$ |
| $(1 + x)^k$ | $1 + kx + \frac{k(k-1)}{2!}x^2 + \frac{k(k-1)(k-2)}{3!}x^3 + \dots$ | $|x| < 1$ |

---

### Common Differentiation and Optimization Mistakes

1. **$(uv)' \neq u'v'$:** Always use Product Rule $u'v + uv'$.
2. **Forgetting Chain Rule:** $\frac{d}{dx}[f(g(x))]$ is $f'(g(x)) \cdot g'(x)$, never just $f'(g(x))$.
3. **Treating $a^x$ as $x^a$:** $\frac{d}{dx}(3^x) = 3^x \ln 3$, NOT $x 3^{x-1}$.
4. **Assuming $f'(c) = 0 \implies$ local max/min:** $f'(c) = 0$ only finds a *stationary point*. You must prove max/min via First or Second Derivative Test (e.g., $x^3$ at $0$ is neither).
5. **Stopping when $f''(c) = 0$:** $f''(c) = 0$ means the Second Derivative Test is *inconclusive*—never automatically conclude "inflection point" or "no extremum" without checking $f'(x)$ sign changes!
6. **Ignoring boundary endpoints on $[a, b]$:** Global extrema on $[a, b]$ often occur at $x = a$ or $x = b$ where $f'(x) \neq 0$.
7. **Ignoring non-differentiable critical points:** A function like $|x - 2|$ has its minimum at $x = 2$ even though $f'(2)$ does not exist!

---

## Practice Questions (55 Original GATE-Style Problems)

> **Note:** All 55 problems below are **original GATE-style practice questions** (including MCQ, MSQ, and Numerical Answer Type [NAT] formats). Complete step-by-step solutions are in the [Detailed Solutions](#detailed-solutions) section—try solving each problem before checking!

### Level 1: Basic Understanding (Questions 1–14)

**Q1.** Find the domain of the real-valued function $f(x) = \frac{1}{\sqrt{x - 4}}$.  
(A) $[4, \infty)$  
(B) $(4, \infty)$  
(C) $(-\infty, 4)$  
(D) $\mathbb{R} \setminus \{4\}$

**Q2.** If $f(x) = x^2 - 2x + 5$, what is the value of $f(-3)$? *(NAT)*

**Q3.** Which of the following functions is **even** (satisfies $f(-x) = f(x)$ for all $x \in \mathbb{R}$)?  
(A) $f(x) = x^3 + x$  
(B) $f(x) = e^x$  
(C) $f(x) = x^2 \cos(x)$  
(D) $f(x) = \sin(x)$

**Q4.** Evaluate $\lim_{x \to 3} (2x^2 - 4x + 1)$. *(NAT)*

**Q5.** Evaluate $\lim_{x \to 2} \frac{x^2 - 4}{x - 2}$. *(NAT)*

**Q6.** Let $f(x) = \begin{cases} 3x - 1 & \text{if } x < 2 \\ 10 & \text{if } x = 2 \\ x + 3 & \text{if } x > 2 \end{cases}$. What is $\lim_{x \to 2} f(x)$?  
(A) $5$  
(B) $10$  
(C) $6$  
(D) Does not exist

**Q7.** For the function $f(x)$ in **Q6**, is $f(x)$ continuous at $x = 2$?  
(A) Yes, because LHL $=$ RHL.  
(B) No, it has a jump discontinuity.  
(C) No, it has a removable discontinuity.  
(D) No, it has an infinite discontinuity.

**Q8.** What is the derivative of $f(x) = 5x^4 - 3x^2 + 7$ at $x = 1$? *(NAT)*

**Q9.** Differentiate $f(x) = e^x + \ln(x)$ for $x > 0$.  
(A) $e^x + \frac{1}{x}$  
(B) $x e^{x-1} + \frac{1}{x}$  
(C) $e^x + \ln(x)$  
(D) $e^x - \frac{1}{x^2}$

**Q10.** Which statement is **always true** for a real-valued function $f(x)$ at $x = a$?  
(A) If $f$ is continuous at $a$, then $f$ is differentiable at $a$.  
(B) If $f$ is differentiable at $a$, then $f$ is continuous at $a$.  
(C) If $\lim_{x \to a} f(x)$ exists, then $f$ is continuous at $a$.  
(D) If $f'(a) = 0$, then $a$ is a local maximum or local minimum.

**Q11.** In the Maclaurin series of $\cos(x)$, what is the coefficient of $x^4$?  
(A) $\frac{1}{4}$  
(B) $-\frac{1}{24}$  
(C) $\frac{1}{24}$  
(D) $\frac{1}{12}$

**Q12.** What is the 1st-degree Taylor polynomial (linear approximation) $P_1(x)$ of $f(x) = e^x$ centered at $a = 0$?  
(A) $1$  
(B) $1 + x$  
(C) $x$  
(D) $1 + x + \frac{x^2}{2}$

**Q13.** Find the stationary point of $f(x) = x^2 - 6x + 11$. *(NAT)*

**Q14.** If $f'(c) = 0$ and $f''(c) < 0$, then $x = c$ is a:  
(A) Local minimum  
(B) Local maximum  
(C) Inflection point  
(D) Inconclusive point

---

### Level 2: Application (Questions 15–28)

**Q15.** Let $f(x) = 2x + 3$ and $g(x) = x^2 - 1$. What is $(f \circ g)(2)$? *(NAT)*

**Q16.** Find the inverse function $f^{-1}(x)$ of $f(x) = 3x - 7$.  
(A) $\frac{x + 7}{3}$  
(B) $\frac{x - 7}{3}$  
(C) $\frac{1}{3x - 7}$  
(D) $3x + 7$

**Q17.** Evaluate $\lim_{x \to 0} \frac{\sqrt{x + 16} - 4}{x}$.  
(A) $0$  
(B) $\frac{1}{4}$  
(C) $\frac{1}{8}$  
(D) Does not exist

**Q18.** Evaluate $\lim_{x \to \infty} \frac{6x^2 + 3x - 5}{2x^2 - 7x + 1}$. *(NAT)*

**Q19.** Evaluate $\lim_{x \to 0} \frac{\sin(4x)}{x}$. *(NAT)*

**Q20.** Find the value of $k$ that makes the following function continuous at $x = 3$:
$$f(x) = \begin{cases} \frac{x^2 - 9}{x - 3} & \text{if } x \neq 3 \\ k & \text{if } x = 3 \end{cases}$$
*(NAT)*

**Q21.** Find the derivative of $y = x^2 \sin(x)$.  
(A) $2x \cos(x)$  
(B) $2x \sin(x) + x^2 \cos(x)$  
(C) $2x \sin(x) - x^2 \cos(x)$  
(D) $x^2 \cos(x)$

**Q22.** Find $f'(1)$ for $f(x) = \frac{x}{x + 1}$. *(NAT)*

**Q23.** Find $f'(0)$ for $f(x) = e^{3x} + \cos(2x)$. *(NAT)*

**Q24.** Compute the second derivative $f''(x)$ of $f(x) = \ln(x)$ at $x = 2$.  
(A) $\frac{1}{2}$  
(B) $-\frac{1}{2}$  
(C) $-\frac{1}{4}$  
(D) $\frac{1}{4}$

**Q25.** Using the 2nd-degree Maclaurin polynomial of $\cos(x)$, approximate $\cos(0.2)$. *(NAT, answer to 2 decimal places)*

**Q26.** Find the **local minimum value** of $f(x) = x^3 - 12x + 5$. *(NAT)*

**Q27.** On which interval is $f(x) = x^3 - 6x^2 + 5$ **concave up** (convex)?  
(A) $(-\infty, 2)$  
(B) $(2, \infty)$  
(C) $(-\infty, 4)$  
(D) $(0, \infty)$

**Q28.** A rectangle has a fixed perimeter of $40\text{ m}$. What is its **maximum possible area** in $\text{m}^2$? *(NAT)*

---

### Level 3: GATE-Level (Questions 29–44)

**Q29.** Find the domain of $f(x) = \ln(x^2 - 5x + 6)$.  
(A) $(2, 3)$  
(B) $(-\infty, 2) \cup (3, \infty)$  
(C) $[2, 3]$  
(D) $(-\infty, 2] \cup [3, \infty)$

**Q30.** Evaluate $\lim_{x \to 0} \frac{1 - \cos(4x)}{x^2}$. *(NAT)*

**Q31.** Evaluate $\lim_{x \to \infty} \left(1 + \frac{5}{x}\right)^{2x}$.  
(A) $e^5$  
(B) $e^7$  
(C) $e^{10}$  
(D) $1$

**Q32.** Evaluate $\lim_{x \to 0} \frac{\ln(1 + 7x)}{e^{2x} - 1}$.  
(A) $\frac{7}{2}$  
(B) $\frac{2}{7}$  
(C) $1$  
(D) $0$

**Q33.** Find $a$ and $b$ such that $f(x) = \begin{cases} a x^2 + b & \text{if } x \le 1 \\ 2x + 1 & \text{if } x > 1 \end{cases}$ is **differentiable** at $x = 1$.  
(A) $a = 1, b = 2$  
(B) $a = 2, b = 1$  
(C) $a = 1, b = 1$  
(D) $a = 2, b = 2$

**Q34.** For the curve $x^2 + y^2 = 25$, find $\frac{dy}{dx}$ at the point $(3, 4)$.  
(A) $\frac{3}{4}$  
(B) $-\frac{3}{4}$  
(C) $\frac{4}{3}$  
(D) $-\frac{4}{3}$

**Q35.** If $y = e^{2x} \cos(x)$, what is $y''(0)$? *(NAT)*

**Q36.** Using the derivative of $\frac{1}{1 - x}$, or directly from Taylor's formula, what is the coefficient of $x^3$ in the Maclaurin series of $f(x) = \frac{1}{1 + 2x}$?  
(A) $8$  
(B) $-8$  
(C) $-4$  
(D) $\frac{8}{3}$

**Q37.** Find the 2nd-degree Taylor polynomial $P_2(x)$ of $f(x) = \ln(x)$ centered at $a = 1$.  
(A) $(x - 1) - \frac{(x - 1)^2}{2}$  
(B) $(x - 1) + \frac{(x - 1)^2}{2}$  
(C) $1 + (x - 1) - \frac{(x - 1)^2}{2}$  
(D) $(x - 1) - (x - 1)^2$

**Q38.** Evaluate $\lim_{x \to 0} \frac{\sin(x) - x + \frac{x^3}{6}}{x^5}$ using Maclaurin series.  
(A) $\frac{1}{24}$  
(B) $\frac{1}{120}$  
(C) $-\frac{1}{120}$  
(D) $0$

**Q39.** Find the **global maximum** value of $f(x) = x^3 - 3x^2 + 2$ on the closed interval $[-1, 3]$. *(NAT)*

**Q40.** Find the **global minimum** value of $f(x) = x^3 - 3x^2 + 2$ on the closed interval $[-1, 3]$. *(NAT)*

**Q41.** Which of the following statements about $f(x) = x^4 - 4x^3 + 10$ are **TRUE**? *(MSQ — Multiple Select Question)*  
(A) $x = 0$ is a stationary point.  
(B) $x = 0$ is a local minimum.  
(C) $x = 3$ is a local minimum.  
(D) $x = 0$ is an inflection point.

**Q42.** Find the $x$-coordinate of the point on the line $y = 2x - 5$ that is closest to the origin $(0, 0)$. *(NAT)*

**Q43.** A manufacturer's total cost to produce $x$ units ($x > 0$) is $C(x) = 100 + 4x + \frac{25}{x}$. How many units $x$ minimize the total cost? *(NAT)*

**Q44.** Consider the function $f(x) = |x - 3| + 2$. Which of the following is true at $x = 3$?  
(A) $f$ is discontinuous at $x = 3$.  
(B) $f$ is differentiable at $x = 3$ with $f'(3) = 0$.  
(C) $f$ has a global minimum at $x = 3$, even though $f'(3)$ does not exist.  
(D) $x = 3$ is a stationary point.

---

### Level 4: Challenging Problems (Questions 45–55)

**Q45.** Evaluate $\lim_{x \to \infty} \left(\sqrt{x^2 + 6x} - x\right)$. *(NAT)*

**Q46.** Evaluate $\lim_{x \to 0} \frac{e^{x^2} - \cos(x)}{x^2}$.  
(A) $\frac{1}{2}$  
(B) $1$  
(C) $\frac{3}{2}$  
(D) $2$

**Q47.** Let $f(x) = x |x|$. Which of the following is true at $x = 0$?  
(A) $f$ is discontinuous at $0$.  
(B) $f$ is continuous at $0$, but not differentiable at $0$.  
(C) $f$ is differentiable at $0$ with $f'(0) = 0$.  
(D) $f''(0)$ exists and equals $0$.

**Q48.** Let $f(x) = \begin{cases} x^2 \sin(1/x) & \text{if } x \neq 0 \\ 0 & \text{if } x = 0 \end{cases}$. Is $f$ differentiable at $x = 0$, and if so, what is $f'(0)$?  
(A) Not differentiable because $\sin(1/x)$ oscillates.  
(B) Differentiable with $f'(0) = 1$.  
(C) Differentiable with $f'(0) = 0$.  
(D) Not continuous at $0$.

**Q49.** If $y = x^x$ for $x > 0$, what is $\frac{dy}{dx}$ at $x = 1$? *(NAT)*

**Q50.** Using Lagrange's remainder formula for $P_2(x)$ of $f(x) = \sin(x)$ centered at $a = 0$, what is the guaranteed upper bound on the error $|R_2(0.1)|$? (Note: $f'''(x) = -\cos(x)$, and $|\cos(c)| \le 1$.)  
(A) $\frac{1}{6000}$  
(B) $\frac{1}{2000}$  
(C) $\frac{1}{600}$  
(D) $\frac{1}{24000}$

**Q51.** For what value of $w \in \mathbb{R}$ is the regularized squared loss function $L(w) = (w - 4)^2 + 2(w - 1)^2 + 3w^2$ minimized? *(NAT)*

**Q52.** Find the maximum value of $f(x) = x e^{-x}$ for $x \in [0, \infty)$.  
(A) $0$  
(B) $e^{-1}$  
(C) $e$  
(D) $2e^{-2}$

**Q53.** A cylindrical can (closed at both top and bottom) must have a volume of $16\pi\text{ cm}^3$. What radius $r$ (in cm) minimizes the total surface area $S = 2\pi r^2 + 2\pi r h$? *(NAT)*

**Q54.** For $f(x) = x^3 - 3px + 5$, for which values of the parameter $p$ does $f(x)$ have **no** local maxima or minima on $\mathbb{R}$?  
(A) $p > 0$  
(B) $p \le 0$  
(C) $p = 1$  
(D) All $p \in \mathbb{R}$

**Q55.** Let $f(x) = \frac{\ln(x)}{x}$ for $x > 0$. At what value of $x$ does $f(x)$ attain its **global maximum**?  
(A) $1$  
(B) $e$  
(C) $e^2$  
(D) $\frac{1}{e}$

---

## Detailed Solutions

### Level 1 Solutions (Q1–Q14)

1. **Answer: (B) $(4, \infty)$**  
   We need $x - 4 \ge 0$ for the square root, and $\sqrt{x - 4} \neq 0$ because it is in the denominator. Combining these gives $x - 4 > 0 \implies x > 4$, which is $(4, \infty)$.

2. **Answer: $20$**  
   $f(-3) = (-3)^2 - 2(-3) + 5 = 9 + 6 + 5 = 20$.

3. **Answer: (C) $f(x) = x^2 \cos(x)$**  
   Check $f(-x) = (-x)^2 \cos(-x) = x^2 \cos(x) = f(x)$ (since $\cos$ is even). Options (A) and (D) are odd, and (B) is neither.

4. **Answer: $7$**  
   Since $2x^2 - 4x + 1$ is a polynomial, use direct substitution: $2(3)^2 - 4(3) + 1 = 18 - 12 + 1 = 7$.

5. **Answer: $4$**  
   Direct substitution gives $\frac{0}{0}$. Factor the numerator: $\lim_{x \to 2} \frac{(x - 2)(x + 2)}{x - 2} = \lim_{x \to 2} (x + 2) = 2 + 2 = 4$.

6. **Answer: (A) $5$**  
   $\text{LHL} = \lim_{x \to 2^-} (3x - 1) = 3(2) - 1 = 5$. $\text{RHL} = \lim_{x \to 2^+} (x + 3) = 2 + 3 = 5$. Since $\text{LHL} = \text{RHL} = 5$, the limit is $5$.

7. **Answer: (C) No, it has a removable discontinuity.**  
   $\lim_{x \to 2} f(x) = 5$ exists, but $f(2) = 10 \neq 5$. Because the limit exists and is finite, it is a removable discontinuity.

8. **Answer: $14$**  
   $f'(x) = 20x^3 - 6x$. At $x = 1$, $f'(1) = 20(1)^3 - 6(1) = 14$.

9. **Answer: (A) $e^x + \frac{1}{x}$**  
   By the sum rule, $\frac{d}{dx}(e^x) + \frac{d}{dx}(\ln x) = e^x + \frac{1}{x}$.

10. **Answer: (B)**  
    Differentiability at $a$ always implies continuity at $a$. The converse (A) fails for $|x|$ at $0$; (C) fails for removable discontinuities; (D) fails for $x^3$ at $0$.

11. **Answer: (C) $\frac{1}{24}$**  
    $\cos(x) = 1 - \frac{x^2}{2!} + \frac{x^4}{4!} - \dots$. The coefficient of $x^4$ is $\frac{1}{4!} = \frac{1}{24}$.

12. **Answer: (B) $1 + x$**  
    $P_1(x) = f(0) + f'(0)x = e^0 + e^0 x = 1 + x$.

13. **Answer: $3$**  
    $f'(x) = 2x - 6 = 0 \implies x = 3$.

14. **Answer: (B) Local maximum**  
    By the Second Derivative Test, $f'(c) = 0$ and $f''(c) < 0$ (concave down) implies $c$ is a local maximum.

---

### Level 2 Solutions (Q15–Q28)

15. **Answer: $9$**  
    $(f \circ g)(2) = f(g(2))$. First, $g(2) = 2^2 - 1 = 3$. Then $f(3) = 2(3) + 3 = 9$.

16. **Answer: (A) $\frac{x + 7}{3}$**  
    Write $y = 3x - 7 \implies 3x = y + 7 \implies x = \frac{y + 7}{3}$. Swap $x$ and $y$ to get $f^{-1}(x) = \frac{x + 7}{3}$.

17. **Answer: (C) $\frac{1}{8}$**  
    Multiply by the conjugate $\frac{\sqrt{x + 16} + 4}{\sqrt{x + 16} + 4}$:
    $$\lim_{x \to 0} \frac{(x + 16) - 16}{x(\sqrt{x + 16} + 4)} = \lim_{x \to 0} \frac{1}{\sqrt{x + 16} + 4} = \frac{1}{4 + 4} = \frac{1}{8}.$$

18. **Answer: $3$**  
    Divide numerator and denominator by $x^2$: $\lim_{x \to \infty} \frac{6 + 3/x - 5/x^2}{2 - 7/x + 1/x^2} = \frac{6}{2} = 3$.

19. **Answer: $4$**  
    $\lim_{x \to 0} \frac{\sin(4x)}{x} = \lim_{x \to 0} 4 \cdot \frac{\sin(4x)}{4x} = 4 \cdot 1 = 4$.

20. **Answer: $6$**  
    For continuity at $x = 3$, we need $k = f(3) = \lim_{x \to 3} \frac{x^2 - 9}{x - 3} = \lim_{x \to 3} (x + 3) = 6$.

21. **Answer: (B) $2x \sin(x) + x^2 \cos(x)$**  
    By the Product Rule with $u = x^2$ and $v = \sin(x)$: $y' = (2x)\sin(x) + x^2(\cos x)$.

22. **Answer: $0.25$ (or $\frac{1}{4}$)**  
    By the Quotient Rule: $f'(x) = \frac{(x + 1)(1) - x(1)}{(x + 1)^2} = \frac{1}{(x + 1)^2}$. At $x = 1$, $f'(1) = \frac{1}{2^2} = 0.25$.

23. **Answer: $3$**  
    Using the Chain Rule: $f'(x) = 3e^{3x} - 2\sin(2x)$. At $x = 0$, $f'(0) = 3e^0 - 2\sin(0) = 3$.

24. **Answer: (C) $-\frac{1}{4}$**  
    $f'(x) = x^{-1}$, so $f''(x) = -x^{-2} = -\frac{1}{x^2}$. At $x = 2$, $f''(2) = -\frac{1}{4}$.

25. **Answer: $0.98$**  
    $P_2(x) = 1 - \frac{x^2}{2}$. Thus $\cos(0.2) \approx 1 - \frac{(0.2)^2}{2} = 1 - \frac{0.04}{2} = 0.98$.

26. **Answer: $-11$**  
    $f'(x) = 3x^2 - 12 = 0 \implies x = \pm 2$. $f''(x) = 6x$. At $x = 2$, $f''(2) = 12 > 0$ (local min). The local minimum value is $f(2) = 2^3 - 12(2) + 5 = 8 - 24 + 5 = -11$.

27. **Answer: (B) $(2, \infty)$**  
    $f'(x) = 3x^2 - 12x$, $f''(x) = 6x - 12$. Concave up requires $f''(x) > 0 \implies 6x - 12 > 0 \implies x > 2$.

28. **Answer: $100$**  
    Let sides be $x$ and $y$. Constraint: $2x + 2y = 40 \implies y = 20 - x$. Objective: $A(x) = x(20 - x) = 20x - x^2$. $A'(x) = 20 - 2x = 0 \implies x = 10$ ($A''(x) = -2 < 0$). Maximum area $= 10(20 - 10) = 100\text{ m}^2$.

---

### Level 3 Solutions (Q29–Q44)

29. **Answer: (B) $(-\infty, 2) \cup (3, \infty)$**  
    We require $x^2 - 5x + 6 > 0 \implies (x - 2)(x - 3) > 0$. Both factors are negative for $x < 2$ and both are positive for $x > 3$.

30. **Answer: $8$**  
    Rewrite using $\lim_{u \to 0} \frac{1 - \cos u}{u^2} = \frac{1}{2}$ with $u = 4x$:
    $$\lim_{x \to 0} \frac{1 - \cos(4x)}{(4x)^2} \cdot 16 = \frac{1}{2} \cdot 16 = 8.$$

31. **Answer: (C) $e^{10}$**  
    This is a $1^\infty$ form. Using $\exp\!\left(\lim_{x \to \infty} 2x \cdot \frac{5}{x}\right) = e^{10}$.

32. **Answer: (A) $\frac{7}{2}$**  
    Divide numerator and denominator by $x$:
    $$\lim_{x \to 0} \frac{7 \cdot \frac{\ln(1 + 7x)}{7x}}{2 \cdot \frac{e^{2x} - 1}{2x}} = \frac{7 \cdot 1}{2 \cdot 1} = \frac{7}{2}.$$

33. **Answer: (A) $a = 1, b = 2$**  
    - Continuity at $x = 1$: $a(1)^2 + b = 2(1) + 1 \implies a + b = 3$.
    - Differentiability at $x = 1$: $\text{LHD} = 2a(1) = 2a$, $\text{RHD} = 2$. Setting $2a = 2 \implies a = 1$, so $b = 3 - 1 = 2$.

34. **Answer: (B) $-\frac{3}{4}$**  
    Differentiate implicitly: $2x + 2y \frac{dy}{dx} = 0 \implies \frac{dy}{dx} = -\frac{x}{y}$. At $(3, 4)$, $\frac{dy}{dx} = -\frac{3}{4}$.

35. **Answer: $3$**  
    - $y' = 2e^{2x}\cos x + e^{2x}(-\sin x) = e^{2x}(2\cos x - \sin x)$.
    - $y'' = 2e^{2x}(2\cos x - \sin x) + e^{2x}(-2\sin x - \cos x) = e^{2x}(3\cos x - 4\sin x)$.
    - At $x = 0$: $y''(0) = e^0(3\cos 0 - 4\sin 0) = 3$.

36. **Answer: (B) $-8$**  
    Substitute $-2x$ for $x$ in $\frac{1}{1 - x} = 1 + x + x^2 + x^3 + \dots$:
    $$\frac{1}{1 + 2x} = 1 - 2x + 4x^2 - 8x^3 + \dots$$
    The coefficient of $x^3$ is $-8$.

37. **Answer: (A) $(x - 1) - \frac{(x - 1)^2}{2}$**  
    $f(1) = \ln 1 = 0$, $f'(x) = \frac{1}{x} \implies f'(1) = 1$, $f''(x) = -\frac{1}{x^2} \implies f''(1) = -1$. Thus $P_2(x) = 0 + 1(x - 1) + \frac{-1}{2!}(x - 1)^2 = (x - 1) - \frac{(x - 1)^2}{2}$.

38. **Answer: (B) $\frac{1}{120}$**  
    Since $\sin x = x - \frac{x^3}{6} + \frac{x^5}{120} - \dots$, the numerator becomes $\frac{x^5}{120} - \frac{x^7}{5040} + \dots$. Dividing by $x^5$ and taking $x \to 0$ gives $\frac{1}{120}$.

39. **Answer: $2$**  
    (See Q40 solution below.)

40. **Answer: $-2$**  
    For $f(x) = x^3 - 3x^2 + 2$ on $[-1, 3]$: $f'(x) = 3x^2 - 6x = 3x(x - 2) = 0 \implies x = 0, 2$ (both inside $[-1, 3]$). Evaluate at critical points and boundaries:
    - $f(-1) = -1 - 3 + 2 = -2$
    - $f(0) = 2$
    - $f(2) = 8 - 12 + 2 = -2$
    - $f(3) = 27 - 27 + 2 = 2$
    Global maximum is $2$; global minimum is $-2$.

41. **Answer: (A), (C), (D)**  
    $f'(x) = 4x^3 - 12x^2 = 4x^2(x - 3) = 0 \implies x = 0, 3$ are stationary points (A is true). $f''(x) = 12x^2 - 24x$: at $x = 3$, $f''(3) = 36 > 0 \implies$ local min (C is true). At $x = 0$, $f''(0) = 0$, and $f''(x) = 12x(x - 2)$ changes sign from $+$ (for $x < 0$) to $-$ (for $0 < x < 2$), so $x = 0$ is an inflection point (D is true, B is false).

42. **Answer: $2$**  
    Minimize squared distance $D(x) = x^2 + y^2 = x^2 + (2x - 5)^2 = 5x^2 - 20x + 25$. $D'(x) = 10x - 20 = 0 \implies x = 2$. Since $D''(x) = 10 > 0$, $x = 2$ minimizes distance.

43. **Answer: $2.5$**  
    $C'(x) = 4 - \frac{25}{x^2} = 0 \implies x^2 = \frac{25}{4} \implies x = 2.5$ (since $x > 0$). Also $C''(x) = \frac{50}{x^3} > 0$, confirming a minimum.

44. **Answer: (C)**  
    $f(x) = |x - 3| + 2$ is continuous everywhere, has a sharp corner at $x = 3$ (so $f'(3)$ DNE—meaning $x = 3$ is a critical point, *not* a stationary point), and satisfies $f(x) \ge 2 = f(3)$ for all $x$.

---

### Level 4 Solutions (Q45–Q55)

45. **Answer: $3$**  
    Rationalize the $\infty - \infty$ form:
    $$\lim_{x \to \infty} \frac{(x^2 + 6x) - x^2}{\sqrt{x^2 + 6x} + x} = \lim_{x \to \infty} \frac{6x}{x\sqrt{1 + 6/x} + x} = \lim_{x \to \infty} \frac{6}{\sqrt{1 + 6/x} + 1} = \frac{6}{1 + 1} = 3.$$

46. **Answer: (C) $\frac{3}{2}$**  
    Use Maclaurin series: $e^{x^2} = 1 + x^2 + \frac{x^4}{2} + \dots$ and $\cos x = 1 - \frac{x^2}{2} + \frac{x^4}{24} - \dots$.
    $$\frac{e^{x^2} - \cos x}{x^2} = \frac{(1 + x^2 + \dots) - (1 - \frac{x^2}{2} + \dots)}{x^2} = \frac{\frac{3}{2}x^2 + \dots}{x^2} \xrightarrow{x \to 0} \frac{3}{2}.$$

47. **Answer: (C)**  
    $f(x) = x^2$ for $x \ge 0$ and $-x^2$ for $x < 0$. It is continuous at $0$. Computing one-sided derivatives: $\text{LHD} = \lim_{h \to 0^-} \frac{-h^2 - 0}{h} = 0$ and $\text{RHD} = \lim_{h \to 0^+} \frac{h^2 - 0}{h} = 0$. Thus $f'(0) = 0$. (However, $f'(x) = 2|x|$, so $f''(0)$ does not exist.)

48. **Answer: (C)**  
    By definition, $f'(0) = \lim_{h \to 0} \frac{h^2 \sin(1/h) - 0}{h} = \lim_{h \to 0} h \sin(1/h)$. Since $-|h| \le h\sin(1/h) \le |h|$ and $\lim_{h \to 0} |h| = 0$, the limit is $0$. Thus $f$ is differentiable at $0$ with $f'(0) = 0$.

49. **Answer: $1$**  
    Take logs: $\ln y = x \ln x$. Differentiate implicitly: $\frac{1}{y} \frac{dy}{dx} = 1 \cdot \ln x + x \cdot \frac{1}{x} = \ln x + 1$, so $\frac{dy}{dx} = x^x(\ln x + 1)$. At $x = 1$, $y'(1) = 1^1(0 + 1) = 1$.

50. **Answer: (A) $\frac{1}{6000}$**  
    By Lagrange's remainder, $|R_2(0.1)| = \left|\frac{f'''(c)}{3!}(0.1)^3\right| \le \frac{1}{6} \cdot 0.001 = \frac{1}{6000}$ (since $|f'''(c)| = |-\cos c| \le 1$).

51. **Answer: $1$**  
    $L'(w) = 2(w - 4) + 4(w - 1) + 6w = 2w - 8 + 4w - 4 + 6w = 12w - 12$. Setting $L'(w) = 0$ gives $w = 1$. Since $L''(w) = 12 > 0$, $w = 1$ is the global minimum.

52. **Answer: (B) $e^{-1}$**  
    $f'(x) = e^{-x} - x e^{-x} = e^{-x}(1 - x) = 0 \implies x = 1$. Since $f'(x) > 0$ on $(0, 1)$ and $f'(x) < 0$ on $(1, \infty)$, $x = 1$ is the global maximum on $[0, \infty)$, with value $f(1) = 1 \cdot e^{-1} = e^{-1}$ (whereas $f(0) = 0$ and $\lim_{x \to \infty} f(x) = 0$).

53. **Answer: $2$**  
    Constraint: $\pi r^2 h = 16\pi \implies h = \frac{16}{r^2}$. Substitute into $S$:
    $$S(r) = 2\pi r^2 + 2\pi r \left(\frac{16}{r^2}\right) = 2\pi r^2 + \frac{32\pi}{r}.$$
    Differentiate: $S'(r) = 4\pi r - \frac{32\pi}{r^2} = 0 \implies 4\pi r^3 = 32\pi \implies r^3 = 8 \implies r = 2\text{ cm}$. Since $S''(r) = 4\pi + \frac{64\pi}{r^3} > 0$, $r = 2$ minimizes $S$.

54. **Answer: (B) $p \le 0$**  
    $f'(x) = 3x^2 - 3p = 3(x^2 - p)$.
    - If $p < 0$, $x^2 - p > 0$ for all $x$, so $f'(x) > 0$ everywhere (strictly increasing, no extrema).
    - If $p = 0$, $f'(x) = 3x^2 \ge 0$ everywhere ($f'$ never changes sign, so $x = 0$ is an inflection point, not an extremum).
    - If $p > 0$, $f'$ changes sign at $x = \pm\sqrt{p}$, giving a local max and local min.

55. **Answer: (B) $e$**  
    By the Quotient Rule: $f'(x) = \frac{x(1/x) - \ln(x)(1)}{x^2} = \frac{1 - \ln(x)}{x^2}$. Setting $f'(x) = 0$ gives $\ln(x) = 1 \implies x = e$. For $0 < x < e$, $1 - \ln(x) > 0$ ($f$ increasing); for $x > e$, $1 - \ln(x) < 0$ ($f$ decreasing). Thus $x = e$ is the global maximum.

---

## References

1. **GATE Data Science and Artificial Intelligence (DA) Official Syllabus** — *Calculus and Optimization*: Functions of a single variable, limit, continuity and differentiability, Taylor series, maxima and minima, optimization involving a single variable. ([https://gate2025.iitr.ac.in/](https://gate2025.iitr.ac.in/))
2. **James Stewart**, *Calculus: Early Transcendentals* (8th/9th Edition), Cengage Learning — Standard reference for functions, limits, continuity, derivatives, Taylor series, and single-variable optimization.
3. **Gilbert Strang**, *Calculus* (MIT OpenCourseWare / Wellesley-Cambridge Press) — Intuitive and geometric treatment of calculus and optimization. ([https://ocw.mit.edu/courses/res-18-001-calculus-online-textbook-spring-2005/](https://ocw.mit.edu/courses/res-18-001-calculus-online-textbook-spring-2005/))
4. **Thomas, Weir, Hass**, *Thomas' Calculus* (14th Edition), Pearson — Standard university reference for limits, differentiability, and Lagrange remainder theorem.
