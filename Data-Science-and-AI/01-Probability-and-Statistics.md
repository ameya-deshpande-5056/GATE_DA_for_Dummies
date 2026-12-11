# Probability and Statistics for GATE DA — A Complete Beginner's Guide

> **Who this chapter is for.** A student preparing for GATE Data Science and Artificial Intelligence (DA) 2027 who has little or no background in probability. Every idea is built from zero: first the small counting puzzles you already solve by hand, then the notation that describes them, then the formulas. Nothing is assumed except school arithmetic — addition, multiplication, fractions, squares, and square roots.
>
> **How to read it.** Read Part 0 first; it teaches the notation used everywhere else. Then work through Parts 1 to 7 in order. Each part opens with intuition, moves to formal definitions, derives the formulas, works examples with every arithmetic step shown, lists traps, and ends with practice questions. The answers are all in Part 10, so you can attempt a set without seeing the solution.
>
> **What this chapter covers.** The complete Probability and Statistics section of the official GATE 2027 DA syllabus: counting, probability axioms, conditional and joint probability, Bayes' theorem, random variables and their functions, expectation and variance, covariance and correlation, the named distributions, the Central Limit Theorem, confidence intervals, and the z-test, t-test and chi-squared test.
>
> **Labelling convention.** Every practice question in this chapter was written for this book. None is a previous-year GATE question. Where a question imitates the *style* of a GATE question, it is marked **[GATE-style]**. This chapter makes no claim about how many questions a topic has carried in past papers.

---

## Table of Contents

- [Part 0 — The Toolkit: Sets, Notation, and the Language of Uncertainty](#part-0--the-toolkit-sets-notation-and-the-language-of-uncertainty)
  - [0.1 Why probability needs its own language](#01-why-probability-needs-its-own-language)
  - [0.2 Sets and set notation](#02-sets-and-set-notation)
  - [0.3 The Greek letters you will meet](#03-the-greek-letters-you-will-meet)
  - [0.4 Sigma notation (the summation sign)](#04-sigma-notation-the-summation-sign)
  - [0.5 Fractions, decimals, and percentages](#05-fractions-decimals-and-percentages)
  - [0.6 Reading a graph](#06-reading-a-graph)
  - [0.7 The map of this chapter](#07-the-map-of-this-chapter)
- [Part 1 — Counting: Permutations and Combinations](#part-1--counting-permutations-and-combinations)
  - [1.1 Why counting comes before probability](#11-why-counting-comes-before-probability)
  - [1.2 The fundamental counting principle](#12-the-fundamental-counting-principle)
  - [1.3 The addition principle](#13-the-addition-principle)
  - [1.4 Factorials](#14-factorials)
  - [1.5 Permutations: when order matters](#15-permutations-when-order-matters)
  - [1.6 Combinations: when order does not matter](#16-combinations-when-order-does-not-matter)
  - [1.7 Permutations with repetition](#17-permutations-with-repetition)
  - [1.8 Combinations with repetition (stars and bars)](#18-combinations-with-repetition-stars-and-bars)
  - [1.9 Arrangements with restrictions](#19-arrangements-with-restrictions)
  - [1.10 Counting by complementary cases](#110-counting-by-complementary-cases)
  - [1.11 Counting identities](#111-counting-identities)
  - [1.12 Worked examples](#112-worked-examples)
  - [1.13 Common mistakes in counting](#113-common-mistakes-in-counting)
  - [1.14 Practice: counting (Q1–Q12)](#114-practice-counting-q1q12)
- [Part 2 — Probability Fundamentals](#part-2--probability-fundamentals)
  - [2.1 Random experiments and sample spaces](#21-random-experiments-and-sample-spaces)
  - [2.2 Events](#22-events)
  - [2.3 The axioms of probability](#23-the-axioms-of-probability)
  - [2.4 Complementary events](#24-complementary-events)
  - [2.5 Union, intersection, and the addition rule](#25-union-intersection-and-the-addition-rule)
  - [2.6 Mutually exclusive events](#26-mutually-exclusive-events)
  - [2.7 Independent events](#27-independent-events)
  - [2.8 Dependent events and the multiplication rule](#28-dependent-events-and-the-multiplication-rule)
  - [2.9 Joint, marginal, and conditional probability](#29-joint-marginal-and-conditional-probability)
  - [2.10 Bayes' theorem](#210-bayes-theorem)
  - [2.11 Worked examples](#211-worked-examples)
  - [2.12 Common mistakes in probability](#212-common-mistakes-in-probability)
  - [2.13 Practice: probability (Q13–Q28)](#213-practice-probability-q13q28)
- [Part 3 — Random Variables](#part-3--random-variables)
  - [3.1 From outcomes to numbers](#31-from-outcomes-to-numbers)
  - [3.2 Discrete random variables and the PMF](#32-discrete-random-variables-and-the-pmf)
  - [3.3 Continuous random variables and the PDF](#33-continuous-random-variables-and-the-pdf)
  - [3.4 The CDF](#34-the-cdf)
  - [3.5 PMF vs PDF vs CDF](#35-pmf-vs-pdf-vs-cdf)
  - [3.6 Conditional distributions](#36-conditional-distributions)
  - [3.7 Worked examples](#37-worked-examples)
  - [3.8 Common mistakes about random variables](#38-common-mistakes-about-random-variables)
  - [3.9 Practice: random variables (Q29–Q36)](#39-practice-random-variables-q29q36)
- [Part 4 — Expectation, Variance, Covariance and Correlation](#part-4--expectation-variance-covariance-and-correlation)
  - [4.1 Expected value](#41-expected-value)
  - [4.2 Properties of expectation](#42-properties-of-expectation)
  - [4.3 Variance and standard deviation](#43-variance-and-standard-deviation)
  - [4.4 Properties of variance](#44-properties-of-variance)
  - [4.5 Conditional expectation and conditional variance](#45-conditional-expectation-and-conditional-variance)
  - [4.6 Covariance](#46-covariance)
  - [4.7 Correlation](#47-correlation)
  - [4.8 Mean, median, mode and standard deviation of data](#48-mean-median-mode-and-standard-deviation-of-data)
  - [4.9 Worked examples](#49-worked-examples)
  - [4.10 Common mistakes](#410-common-mistakes)
  - [4.11 Practice: expectation and variance (Q37–Q46)](#411-practice-expectation-and-variance-q37q46)
- [Part 5 — Probability Distributions](#part-5--probability-distributions)
  - [5.1 What a distribution is](#51-what-a-distribution-is)
  - [5.2 Discrete uniform](#52-discrete-uniform)
  - [5.3 Bernoulli](#53-bernoulli)
  - [5.4 Binomial](#54-binomial)
  - [5.5 Poisson](#55-poisson)
  - [5.6 Continuous uniform](#56-continuous-uniform)
  - [5.7 Exponential](#57-exponential)
  - [5.8 Normal](#58-normal)
  - [5.9 Standard normal and the z-table](#59-standard-normal-and-the-z-table)
  - [5.10 Student's t-distribution](#510-students-t-distribution)
  - [5.11 Chi-squared distribution](#511-chi-squared-distribution)
  - [5.12 Choosing the right distribution](#512-choosing-the-right-distribution)
  - [5.13 Practice: distributions (Q47–Q56)](#513-practice-distributions-q47q56)
- [Part 6 — The Central Limit Theorem](#part-6--the-central-limit-theorem)
  - [6.1 Sampling distributions](#61-sampling-distributions)
  - [6.2 The theorem](#62-the-theorem)
  - [6.3 Standardization](#63-standardization)
  - [6.4 Worked examples](#64-worked-examples)
  - [6.5 Misconceptions](#65-misconceptions)
  - [6.6 Practice: CLT (Q57–Q58)](#66-practice-clt-q57q58)
- [Part 7 — Statistical Inference](#part-7--statistical-inference)
  - [7.1 Population, sample, parameter, statistic](#71-population-sample-parameter-statistic)
  - [7.2 Point estimation](#72-point-estimation)
  - [7.3 Confidence intervals](#73-confidence-intervals)
  - [7.4 Hypothesis testing: the logic](#74-hypothesis-testing-the-logic)
  - [7.5 Errors: Type I and Type II](#75-errors-type-i-and-type-ii)
  - [7.6 The p-value](#76-the-p-value)
  - [7.7 The z-test](#77-the-z-test)
  - [7.8 The t-test](#78-the-t-test)
  - [7.9 The chi-squared test](#79-the-chi-squared-test)
  - [7.10 Which test to use](#710-which-test-to-use)
  - [7.11 Practice: inference (Q59–Q64)](#711-practice-inference-q59q64)
- [Part 8 — Comprehensive Formula Sheet](#part-8--comprehensive-formula-sheet)
- [Part 9 — Distribution Comparison Table](#part-9--distribution-comparison-table)
- [Part 10 — Answers and Full Solutions](#part-10--answers-and-full-solutions)
- [References](#references)

---

## Part 0 — The Toolkit: Sets, Notation, and the Language of Uncertainty

### 0.1 Why probability needs its own language

Suppose a friend says: "There is a 30% chance of rain tomorrow." You understand this sentence completely. You do not need any formula. So why does a GATE syllabus spend a whole section on probability?

The answer is that everyday language cannot handle **combinations of events**. Consider this question:

> A medical test is 99% accurate. You test positive. What is the chance you actually have the disease?

Most people say 99%. The correct answer, for a rare disease, is often near 2%. Everyday intuition fails badly here. Probability gives us a *method* that does not fail: write the situation in symbols, apply set rules and the axioms, and the answer falls out.

Probability is also the foundation of machine learning. A classifier that says "this email is spam" is really computing a conditional probability. A model that outputs 0.87 is estimating a probability. Bayes' theorem, which you will meet in Part 2, is the engine inside the naive Bayes classifier of the ML syllabus. So this section is not an isolated island — it is the floor on which later sections stand.

Three words recur constantly, so define them now:

- **Experiment** — an action with an uncertain result, such as tossing a coin.
- **Outcome** — one possible result, such as "heads".
- **Probability** — a number between 0 and 1 measuring how likely an outcome or event is.

### 0.2 Sets and set notation

A **set** is a collection of distinct objects. Probability is written almost entirely in set language, so learn this table now. It will save you hours later.

| Symbol | Read as | Meaning | Example |
|---|---|---|---|
| $\{a, b, c\}$ | "the set of a, b, c" | A collection listed inside braces | $\{1,2,3,4,5,6\}$ |
| $x \in A$ | "x is in A" | $x$ is an element (member) of set $A$ | $3 \in \{1,2,3\}$ |
| $x \notin A$ | "x is not in A" | $x$ is not a member | $7 \notin \{1,2,3\}$ |
| $A \cup B$ | "A union B" | Everything in $A$, or in $B$, or in both | $\{1,2\}\cup\{2,3\}=\{1,2,3\}$ |
| $A \cap B$ | "A intersect B" | Only what is in both | $\{1,2\}\cap\{2,3\}=\{2\}$ |
| $A^c$ or $\overline{A}$ | "A complement" | Everything not in $A$ | If $S=\{1,2,3\}$, $A=\{1\}$, then $A^c=\{2,3\}$ |
| $A \subseteq B$ | "A is a subset of B" | Every element of $A$ is in $B$ | $\{1\}\subseteq\{1,2\}$ |
| $A \cap B = \varnothing$ | "A and B are disjoint" | They share no element; $\varnothing$ is the empty set | $\{1\}\cap\{2\}=\varnothing$ |
| $\lvert A \rvert$ | "size of A" | Number of elements in $A$ | $\lvert\{1,2,3\}\rvert = 3$ |

Two set rules are used constantly. Learn them as pictures, not words.

**Rule 1 (De Morgan):** the complement of a union is the intersection of the complements.

$$(A \cup B)^c = A^c \cap B^c, \qquad (A \cap B)^c = A^c \cup B^c$$

In words: "not (A or B)" means "neither A nor B".

**Rule 2 (distribution):** intersection distributes over union.

$$A \cap (B \cup C) = (A \cap B) \cup (A \cap C)$$

#### The Venn diagram, in ASCII

A Venn diagram draws sets as overlapping circles. The overlap region is the intersection.

```
        Sample space S (a rectangle)
   +-----------------------------------+
   |            A                      |
   |     .-------------.               |
   |    /   A only      \              |
   |   |   +---------+   |    B        |
   |   |   |  A and B |   |  .-------. |
   |   |   | (A ∩ B)  |   | / B only  \|
   |    \   +---------+   |/           |
   |     '-------------'  |            |
   |                      '-----------'|
   |         neither A nor B           |
   |         = (A ∪ B)^c               |
   +-----------------------------------+
```

There are exactly four regions here, and they never overlap: A only, B only, both, neither. Many probability problems become easy once you decide which region a question asks about.

### 0.3 The Greek letters you will meet

Textbooks use Greek letters for parameters. This is the single most common source of beginner confusion, so here is the full list used in this chapter.

| Letter | Name | Used for |
|---|---|---|
| $\mu$ | mu | population mean (average) |
| $\sigma$ | sigma | population standard deviation |
| $\sigma^2$ | sigma squared | population variance |
| $\lambda$ | lambda | rate parameter (Poisson, exponential) |
| $\theta$ | theta | a general parameter |
| $\Phi$ | capital phi | CDF of the standard normal distribution |
| $\alpha$ | alpha | significance level |
| $\chi^2$ | chi-squared | the chi-squared statistic or distribution |
| $\Sigma$ | capital sigma | summation sign ("add these up") |
| $\infty$ | infinity | "goes on forever" |
| $\approx$ | | "approximately equal to" |
| $\propto$ | | "proportional to" |

Read $\approx$ as "is about". So $1/3 \approx 0.333$.

### 0.4 Sigma notation (the summation sign)

You cannot read probability formulas without this. The symbol $\Sigma$ (capital sigma) means "add up a list of terms".

$$\sum_{i=1}^{n} x_i = x_1 + x_2 + x_3 + \cdots + x_n$$

Read it as: "start at $i=1$, stop at $i=n$, and add the values $x_i$".

**Example 0.1.** Let $x_1=2,\ x_2=5,\ x_3=3$. Then

$$\sum_{i=1}^{3} x_i = 2+5+3 = 10, \qquad \sum_{i=1}^{3} x_i^2 = 2^2+5^2+3^2 = 4+25+9 = 38.$$

Note carefully: $\sum x_i^2$ squares first, then adds. But $\left(\sum x_i\right)^2 = 10^2 = 100$. These two are different — this is a classic trap, and it appears again in the variance formula.

Two handy facts, each easy to check with the example above:

$$\sum_{i=1}^{n} c = nc \quad (\text{adding a constant } n \text{ times}), \qquad \sum_{i=1}^{n} c\,x_i = c \sum_{i=1}^{n} x_i \quad (\text{a constant factor comes out}).$$

For $n=3$, $c=4$: $\sum_{i=1}^{3} 4 = 4+4+4 = 12 = 3\cdot 4$. ✓

### 0.5 Fractions, decimals, and percentages

Probability answers are written as fractions, decimals, or percentages, and you must move between them instantly.

- Fraction to decimal: divide. $3/8 = 0.375$.
- Decimal to percentage: multiply by 100. $0.375 = 37.5\%$.
- Percentage to decimal: divide by 100. $40\% = 0.4$.

Keep these equalities in memory; they appear in nearly every GATE probability question:

$$\frac{1}{2}=0.5,\quad \frac{1}{3}\approx0.333,\quad \frac{1}{4}=0.25,\quad \frac{1}{5}=0.2,\quad \frac{1}{6}\approx0.167,\quad \frac{1}{8}=0.125,\quad \frac{1}{12}\approx0.0833.$$

Two useful powers: $e \approx 2.71828$, and $e^{-1}\approx 0.3679$, $e^{-2}\approx 0.1353$, $e^{-3}\approx 0.0498$. You will use these for Poisson and exponential questions. GATE provides an on-screen calculator, but a memorised $e^{-\lambda}$ saves a minute per question.

### 0.6 Reading a graph

Some questions give a graph instead of a formula. You will meet three shapes.

**Histogram (discrete data).** Vertical bars, one per value. The *height* of a bar is a probability.

```
P(X=x)
 0.4 |        █
 0.3 |        █
 0.2 |   █    █
 0.1 |   █    █    █
     +------------------
       0    1    2    x
```

**Density curve (continuous data).** A smooth curve above a horizontal axis. The *area under the curve* between two points is a probability. Area is never a height.

```
 f(x)
   |        ___
   |      /     \
   |    /         \
   |  /             \
   +--+----+----+----+---- x
      a    b
      |____|  <-- this shaded area = P(a < X < b)
```

**CDF curve.** Always starts near 0 on the left, rises (never falls), and approaches 1 on the right.

```
F(x)
 1 |            ___________
   |        ___/
0.5|    ___/
   | __/
 0 +-------------------- x
```

If you can read these three pictures, you can answer a large share of distribution questions without any algebra.

### 0.7 The map of this chapter

Almost every probability question is solved by this pipeline. Return to it whenever you feel lost.

```mermaid
flowchart TD
    A[Read the problem] --> B{Can I list the outcomes?}
    B -- Yes --> C[Count total outcomes]
    B -- No, too many --> D[Use multiplication / trees]
    C --> E[Count favourable outcomes]
    D --> E
    E --> F[Divide: P = favourable / total]
    F --> G{New information given?}
    G -- Yes --> H[Conditional probability / Bayes]
    G -- No --> I[Answer]
    H --> I
    I --> J{Random variable involved?}
    J -- Yes --> K[Find PMF/PDF then mean and variance]
    J -- No --> L[Done]
```

The order matches the parts of this chapter: counting (Part 1) → probability (Part 2) → random variables (Part 3) → summaries of random variables (Part 4) → named distributions (Part 5) → sampling (Part 6) → inference (Part 7).

---

## Part 1 — Counting: Permutations and Combinations

### 1.1 Why counting comes before probability

Here is the definition you will use more than any other in this chapter:

$$P(\text{event}) = \frac{\text{number of favourable outcomes}}{\text{number of total outcomes}},$$

provided all outcomes are **equally likely**.

So "find a probability" often means "count two things and divide". If you cannot count, you cannot compute probabilities. That is why the syllabus puts counting first.

The good news: counting is not advanced mathematics. It is organised common sense. Every rule below is a way of avoiding the error of counting the same thing twice or missing something.

### 1.2 The fundamental counting principle

> **If a task is done in stages, and stage 1 can happen in $m$ ways and stage 2 in $n$ ways, then doing both stages takes $m \times n$ ways.**

The word "and" (both stages) signals **multiply**.

**Why it is true.** Draw a grid. Each choice in stage 1 opens a row of $n$ possibilities; $m$ rows give $m \times n$ cells.

```
stage 2 options ->  1   2   3
stage 1 = A      |  A1  A2  A3
stage 1 = B      |  B1  B2  B3
```

Two rows, three columns, six boxes: $2 \times 3 = 6$.

**Example 1.1.** A restaurant offers 3 starters and 4 main courses. A meal is one starter and one main. Number of possible meals $= 3 \times 4 = 12$.

**Example 1.2.** A password is 4 characters: first a letter (26 choices), then three digits (10 each). Total $= 26 \times 10 \times 10 \times 10 = 26{,}000$.

**Example 1.3 (larger).** How many 4-letter strings can be made from the 26 English letters if letters may repeat?

Each of the 4 positions is independent, with 26 choices: $26^4 = 456{,}976$.

Note the phrase "may repeat". If repetition is allowed, every position has the same number of choices. If repetition is not allowed, the count shrinks as you go — see permutations below.

### 1.3 The addition principle

> **If a task can be done in one of several mutually exclusive ways, add the counts.**

The word "or" (one way or another, not both) signals **add**.

**Example 1.4.** A student may take one elective: 5 from the CS list or 3 from the maths list. Ways to choose one elective $= 5 + 3 = 8$.

The two principles are easy to confuse. Use this table:

| English word | Principle | Action | Example |
|---|---|---|---|
| and, then, followed by | multiplication | multiply counts | starter **and** main |
| or, either, one of | addition | add counts | CS elective **or** maths elective |

**Example 1.5 (both together).** A menu has 3 veg starters, 2 non-veg starters, 4 veg mains, 5 non-veg mains. A *vegetarian* meal is (veg starter) AND (veg main): $3\times 4 = 12$. A *non-vegetarian* meal: $2 \times 5 = 10$. A meal that is either fully vegetarian OR fully non-vegetarian: $12+10 = 22$.

**Caution.** The addition principle needs the cases to be disjoint. If two categories overlap, adding double-counts the overlap — this is the counting version of the inclusion–exclusion rule in Part 2.

### 1.4 Factorials

A **factorial** is a product of all whole numbers from 1 up to some number, written with an exclamation mark:

$$n! = n \times (n-1) \times (n-2) \times \cdots \times 2 \times 1, \qquad 0! = 1.$$

Read $n!$ as "$n$ factorial". Two conventions look strange but are needed to make formulas work: $0!=1$ and $1!=1$.

| $n$ | $n!$ | Value |
|---|---|---|
| 0 | $0!$ | 1 |
| 1 | $1!$ | 1 |
| 2 | $2!$ | 2 |
| 3 | $3!$ | 6 |
| 4 | $4!$ | 24 |
| 5 | $5!$ | 120 |
| 6 | $6!$ | 720 |
| 7 | $7!$ | 5040 |
| 8 | $8!$ | 40,320 |
| 10 | $10!$ | 3,628,800 |

**Where factorials come from.** How many ways can 5 people sit in 5 labelled chairs? Chair 1 has 5 choices, then chair 2 has 4, then 3, then 2, then 1. By the multiplication principle:

$$5 \times 4 \times 3 \times 2 \times 1 = 5! = 120.$$

So $n!$ counts **arrangements of $n$ distinct objects in $n$ places**.

**Cancelling factorials.** The key skill is to stop the product early instead of computing huge numbers:

$$\frac{7!}{5!} = \frac{7\times 6\times 5!}{5!} = 7\times 6 = 42, \qquad \frac{n!}{(n-2)!} = n(n-1).$$

Never compute $10!$ and $8!$ separately — write out the top until it matches the bottom and cancel.

### 1.5 Permutations: when order matters

**A permutation is an arrangement in which order matters.**

Start with a concrete question. Three runners A, B, C finish a race. How many finishing orders are possible?

```
1st place: 3 choices
2nd place: 2 choices (one runner already placed)
3rd place: 1 choice
Total: 3 × 2 × 1 = 6
```

List them: ABC, ACB, BAC, BCA, CAB, CBA. Six. So with 3 distinct objects, there are $3!=6$ orders.

Now change the question: 8 runners, but only the **first three** places matter. How many podiums (gold, silver, bronze) are possible?

$$8 \times 7 \times 6 = 336.$$

This product is a **permutation**, written

$${}^nP_r = P(n,r) = \frac{n!}{(n-r)!}.$$

**Meaning of each symbol:** $n$ is the number of distinct items available; $r$ is how many you select *and arrange*; ${}^nP_r$ (also written $P(n,r)$) is the count. Read it "permutations of $n$ taken $r$ at a time".

**Derivation.** Fill $r$ slots. Slot 1: $n$ choices. Slot 2: $n-1$. Continue to slot $r$, which has $n-(r-1)=n-r+1$ choices.

$${}^nP_r = n(n-1)(n-2)\cdots(n-r+1).$$

Multiply and divide by $(n-r)!$:

$$n(n-1)\cdots(n-r+1) = \frac{n(n-1)\cdots(n-r+1)\,(n-r)!}{(n-r)!} = \frac{n!}{(n-r)!}.$$

**Check with the runners:** ${}^8P_3 = \dfrac{8!}{5!} = 8\times 7\times 6 = 336.$ ✓

**Special case:** ${}^nP_n = \dfrac{n!}{0!} = n!$ — arranging all $n$ items.

### 1.6 Combinations: when order does not matter

**A combination is a selection in which order does not matter.**

Question: from 8 runners, choose 3 to represent the college. The team {A, B, C} is the *same team* as {B, C, A}. Order is irrelevant.

So take the 336 ordered podiums and group them. Each 3-person team was counted $3! = 6$ times, once for every internal order:

$$336 / 6 = 56.$$

That is a **combination**:

$$\binom{n}{r} = {}^nC_r = \frac{n!}{r!\,(n-r)!}.$$

**Meaning of each symbol:** $\binom{n}{r}$ is read "$n$ choose $r$". It is the number of ways to pick $r$ items from $n$ when order is irrelevant. Note $\binom{n}{r} = \binom{n}{n-r}$ (choosing what to keep equals choosing what to leave).

**Derivation from permutations.** Ordered selections overcount unordered ones by exactly $r!$, because any set of $r$ items can be internally ordered in $r!$ ways:

$$\binom{n}{r} = \frac{{}^nP_r}{r!} = \frac{n!}{r!\,(n-r)!}.$$

**The core distinction, in one line:**

> Permutation = choose **and arrange**. Combination = choose **only**.

#### Deciding which one to use

Ask: *if I swap two chosen items, is the result a different case?*

- Swap = different result → order matters → permutation.
- Swap = same result → order does not matter → combination.

| Situation | Order matters? | Method |
|---|---|---|
| Podium positions (gold/silver/bronze) | Yes | $P(8,3)=336$ |
| Committee of 3 from 8 | No | $\binom{8}{3}=56$ |
| Password characters | Yes | multiplication principle |
| Hand of 5 cards | No | $\binom{52}{5}$ |
| Seating people in labelled chairs | Yes | permutation |
| Choosing toppings on a pizza | No | combination |
| Arranging books on a shelf | Yes | permutation |
| Selecting 4 questions out of 10 to answer | No | combination |

**Small check (do this by hand once).** From {a, b, c}, choose 2.

- Ordered: ab, ba, ac, ca, bc, cb → 6 = $P(3,2)$.
- Unordered: {a,b}, {a,c}, {b,c} → 3 = $\binom{3}{2}$.

$$\binom{3}{2} = \frac{3!}{2!\,1!} = \frac{6}{2}=3. \checkmark$$

**Useful values to memorise:**

$$\binom{n}{0}=\binom{n}{n}=1,\quad \binom{n}{1}=n,\quad \binom{n}{2}=\frac{n(n-1)}{2},\quad \binom{5}{2}=10,\quad \binom{6}{3}=20,\quad \binom{10}{2}=45.$$

### 1.7 Permutations with repetition

Two different situations carry this name. Keep them apart.

**Situation A — items may repeat across slots.** Example 1.3: a 4-letter string from 26 letters, repetition allowed. Then each slot has full freedom, so the answer is $26^4$. In general, $r$ slots each with $n$ options give $n^r$.

Number of ways to form a length-$r$ sequence from $n$ symbols with repetition allowed $= n^r$.

**Situation B — the items themselves contain repeated letters.** How many distinct arrangements does the word BANANA have?

BANANA has 6 letters, so a naive answer is $6!=720$. But the letters are not distinct: there are 3 A's and 2 N's. Swapping two A's does not create a new word.

**Repair.** Pretend all 6 letters are distinct by labelling them: A₁A₂A₃. Then $6!$ arrangements are distinct. But every visible word was counted $3!$ times (the ways to order the three A's internally) and $2!$ times (the ways to order the two N's). Divide out the overcount:

$$\text{distinct arrangements} = \frac{6!}{3!\,2!} = \frac{720}{6\times 2} = \frac{720}{12} = 60.$$

**General formula.** For $n$ objects where one type repeats $n_1$ times, another $n_2$ times, and so on (with $n_1+n_2+\cdots+n_k=n$):

$$\frac{n!}{n_1!\,n_2!\cdots n_k!}.$$

**Example 1.6.** Arrange the letters of MISSISSIPPI. Count: M=1, I=4, S=4, P=2, total 11.

$$\frac{11!}{1!\,4!\,4!\,2!} = \frac{39{,}916{,}800}{24 \times 24 \times 2} = \frac{39{,}916{,}800}{1152} = 34{,}650.$$

**Example 1.7 (binary strings).** How many 10-bit strings have exactly 3 ones? Choose the 3 positions for ones:

$$\binom{10}{3} = \frac{10!}{3!\,7!} = \frac{10\times 9\times 8}{6} = 120.$$

This is the same formula in disguise: $\frac{10!}{3!\,7!}$ — three identical 1s and seven identical 0s. **Recognise this pattern**: "number of binary strings with $k$ ones in $n$ positions" is always $\binom{n}{k}$, and it reappears as the binomial coefficient in Part 5.

### 1.8 Combinations with repetition (stars and bars)

So far, combinations chose *distinct* items. Now allow repeats: a shop sells 3 flavours of ice cream, unlimited stock. How many ways can you buy 5 scoops? Here you may take 5 of one flavour, or 2 of one and 3 of another, and so on. Order in the cone does not matter.

This is "combinations with repetition", and the method is called **stars and bars**.

**The method.** Write the scoop counts for the 3 flavours as a row of stars, with bars separating flavours. Buying 2 vanilla, 0 chocolate, 3 strawberry becomes:

```
★★ |  | ★★★
 V     C    S
```

Five stars (the scoops) and 2 bars (to make 3 groups) — 7 symbols in a row. Every purchase corresponds to exactly one arrangement of these 7 symbols, and every arrangement corresponds to exactly one purchase. So

$$\text{number of ways} = \binom{5+3-1}{3-1} = \binom{7}{2} = 21.$$

**General formula.** The number of ways to distribute $n$ identical items among $k$ distinct boxes (boxes may stay empty) is

$$\binom{n+k-1}{k-1} = \binom{n+k-1}{n}.$$

**Why $\binom{n+k-1}{k-1}$?** There are $n$ stars and $k-1$ bars, so $n+k-1$ positions in total. Choose which $k-1$ of them are bars; the stars fill the rest. Choosing positions is a combination because swapping two star positions changes nothing visible.

**Example 1.8.** Non-negative integer solutions of $x_1+x_2+x_3=7$. Think of 7 items in 3 boxes: $\binom{7+3-1}{3-1}=\binom{9}{2}=36$.

**Example 1.9 (positive solutions).** If each $x_i \ge 1$, first give 1 to each box (uses 3), leaving 4 to distribute freely among 3 boxes: $\binom{4+3-1}{3-1}=\binom{6}{2}=15$.

**Trap check.** "At least one" problems convert to "non-negative" problems by pre-distributing one item. This single trick solves a whole family of GATE numerical-answer questions.

### 1.9 Arrangements with restrictions

Restrictions ("the two friends must sit together", "no two vowels adjacent") are handled with three standard techniques.

**Technique 1 — glue (block) method.** If certain items must stay together, tie them into one bundle, arrange the bundle with the others, then arrange inside the bundle.

**Example 1.10.** 4 boys and 2 girls sit in a row; the two girls must sit together. Glue the girls into one block G. Now arrange 4 boys + 1 block = 5 units: $5! = 120$ ways. Inside the block the girls can swap: $2!=2$. Total $120\times 2 = 240$.

**Technique 2 — gap method.** If certain items must *not* be adjacent, arrange the others first, then insert the restricted items into the gaps.

**Example 1.11.** Arrange the letters of "SING" so that no two vowels are adjacent. Actually SING has one vowel (I), so this is trivial. Use a better example: 4 consonants and 3 vowels, all distinct, vowels never adjacent.

Arrange the 4 consonants: $4! = 24$ ways. This creates 5 gaps (before, between, after):

```
_ C _ C _ C _ C _
1 2 3 4 5
```

Choose 3 of these 5 gaps for the 3 vowels and arrange the vowels: $\binom{5}{3}\times 3! = 10 \times 6 = 60$.

Total $= 24 \times 60 = 1440$.

**Technique 3 — fix a person.** For circular seating, seat one person first to remove rotation duplicates; then arrange the rest.

**Example 1.12.** 6 people around a round table: fix person 1, arrange the other 5: $5! = 120$ arrangements.

**Example 1.13 (alternating).** 3 men and 3 women in a row, alternating genders. Two patterns: MWMWMW or WMWMWM. For each, arrange the 3 men ($3!=6$) and the 3 women ($3!=6$):

$$2 \times 6 \times 6 = 72.$$

### 1.10 Counting by complementary cases

Sometimes counting the cases you *want* is messy, while counting the cases you *do not* want is easy. Then count the complement and subtract.

$$\text{favourable} = \text{total} - \text{unfavourable}.$$

**Example 1.14.** How many 3-digit numbers (100 to 999) have at least one repeated digit?

Total 3-digit numbers: $999-100+1 = 900$.

Numbers with *all digits different*: first digit 1–9 (9 choices), second digit 0–9 except the first (9 choices), third digit except the first two (8 choices):

$$9 \times 9 \times 8 = 648.$$

A 3-digit number cannot start with 0, and that is already handled by giving the first position only 9 choices.

Answer: $900 - 648 = 252$.

**Example 1.15.** From 10 people, how many committees of 3 have at least 2 women, if there are 4 women and 6 men? Direct count is fine here: exactly 2 women + exactly 3 women $= \binom{4}{2}\binom{6}{1} + \binom{4}{3}\binom{6}{0} = 6\times 6 + 4 = 40$. This shows *both* approaches; choose the one that needs fewer cases. Complement here would be "0 or 1 woman" $= \binom{4}{0}\binom{6}{3}+\binom{4}{1}\binom{6}{2}=20+60=80$, and $120-80=40$. ✓ Both agree, which is a useful self-check.

### 1.11 Counting identities

These appear in GATE as short conceptual questions, and they save work in binomial and combinatorial proofs.

**1. Symmetry:** $\binom{n}{r} = \binom{n}{n-r}$. Choosing which $r$ to keep is the same as choosing which $n-r$ to leave. Check: $\binom{9}{2} = \binom{9}{7} = 36$.

**2. Pascal's rule:** $\binom{n}{r} = \binom{n-1}{r-1} + \binom{n-1}{r}$. Split all choices by "does item 1 appear?".

**3. Sum of all combinations:** $\sum_{r=0}^{n}\binom{n}{r} = 2^n$. Every subset of an $n$-element set is either size 0, 1, …, $n$; also every element is in or out (2 choices each). Check $n=3$: $1+3+3+1=8=2^3$. ✓

**4. Sum of odd or even sized subsets:** $\sum_{r \text{ even}}\binom{n}{r} = \sum_{r \text{ odd}}\binom{n}{r} = 2^{n-1}$ for $n\ge 1$.

**5. Vandermonde:** $\sum_{k}\binom{m}{k}\binom{n}{r-k} = \binom{m+n}{r}$.

**6. Absorption:** $r\binom{n}{r} = n\binom{n-1}{r-1}$. Useful when a sum has an extra $r$ factor.

**7. $\binom{n}{2} = \frac{n(n-1)}{2}$**: the number of handshakes among $n$ people, and the number of edges in a complete graph on $n$ vertices (a link to the graph theory section).

### 1.12 Worked examples

**Example 1.16 (basic).** A class has 12 students. How many ways to choose a class representative and a deputy?

Order matters — the two roles differ.

$$12 \times 11 = 132 \quad\text{or}\quad P(12,2)=\frac{12!}{10!}=132.$$

**Example 1.17 (intermediate).** A 4-card hand is drawn from a standard 52-card deck. How many hands contain exactly 2 kings?

Choose 2 of the 4 kings, and 2 of the remaining 48 cards:

$$\binom{4}{2}\times\binom{48}{2} = 6 \times \frac{48\times 47}{2} = 6 \times 1128 = 6768.$$

**Example 1.18 [GATE-style].** A committee of 5 is formed from 5 men and 4 women, with at most 2 women. How many committees?

"At most 2 women" means 0, 1, or 2 women — add the disjoint cases:

$$\binom{4}{0}\binom{5}{5}+\binom{4}{1}\binom{5}{4}+\binom{4}{2}\binom{5}{3} = 1\cdot1 + 4\cdot5 + 6\cdot10 = 1+20+60 = 81.$$

Alternative check via complement: total $\binom{9}{5}=126$; committees with 3 women $\binom{4}{3}\binom{5}{2}=4\times10=40$; with 4 women $\binom{4}{4}\binom{5}{1}=5$. So $126-40-5=81.$ ✓

**Example 1.19 (tricky).** A box has 5 red and 4 blue balls, all distinct. In how many ways can 3 balls be drawn so that at least one is red?

Total ways to draw 3 of 9: $\binom{9}{3} = 84$.

Ways with no red ball (all blue): $\binom{4}{3} = 4$.

Answer: $84-4 = 80$.

The trap: students write $\binom{5}{1}\binom{8}{2}=140$, which exceeds the total 84. The error is that this counts each hand multiple times when it has more than one red ball. **Rule: never use "choose the required ones first, then anyone" — it double-counts.**

### 1.13 Common mistakes in counting

| Mistake | What goes wrong | Fix |
|---|---|---|
| Using $P$ when order is irrelevant | Answer too large by a factor of $r!$ | Ask "does swapping change the case?" |
| Using $C$ when order matters | Answer too small | Same test |
| Adding when you should multiply | Undercount | "and/then" → multiply |
| Multiplying when you should add | Overcount | "or/either" → add |
| Forgetting the "at most" cases | Missing committees | At most 2 = 0, 1, or 2 |
| "Choose one then anyone" constructions | Double counting | Split into disjoint cases |
| Forgetting $0!=1$ | Formula breaks at $r=n$ | Memorise it |
| Repeated letters in a word | Overcount by repeated factorials | Divide by $n_1!n_2!\cdots$ |
| Letting a 3-digit number start with 0 | Count too large | Give the first position 9 choices |
| Treating stars and bars as ordinary combinations | Wrong base | Use $\binom{n+k-1}{k-1}$ |
| Mixing "identical items" with "distinct items" | Wrong method | Identical → stars and bars |

### 1.14 Practice: counting (Q1–Q12)

Do these before reading the solutions. Answers are in Part 10.

**Q1.** Evaluate (a) $6!$, (b) $\dfrac{7!}{4!}$, (c) $\binom{8}{3}$, (d) $P(6,2)$.

**Q2.** How many 4-letter strings can be formed from the 26 letters if (a) repetition is allowed, (b) repetition is not allowed?

**Q3.** In how many ways can 6 distinct books be arranged on a shelf?

**Q4.** A committee of 3 is chosen from 10 students. In how many ways can this be done?

**Q5.** How many distinct arrangements are there of the letters of the word BANANA?

**Q6.** How many 5-card hands can be dealt from a standard 52-card deck?

**Q7.** Find the number of non-negative integer solutions to $x_1+x_2+x_3=7$, and the number of positive integer solutions.

**Q8.** 3 men and 3 women sit in a row so that genders alternate. How many arrangements are possible?

**Q9.** How many 3-digit numbers have at least one repeated digit?

**Q10.** A function maps each of 3 distinct inputs to one of 4 possible outputs. How many such functions exist?

**Q11.** In how many ways can 10 identical candies be distributed among 4 children so that every child gets at least one?

**Q12.** A password of length 4 uses uppercase letters (26) and digits (10). It must contain at least one digit. How many passwords are valid?

---
## Part 2 — Probability Fundamentals

### 2.1 Random experiments and sample spaces

A **random experiment** is a procedure where:

1. You know all possible results in advance.
2. You do not know which result will occur before you run it.
3. You could, in principle, repeat it under the same conditions.

Tossing a coin, rolling a die, drawing a card, and measuring the height of a random student are all random experiments.

The **sample space**, written $S$ (or $\Omega$), is the set of *all* possible outcomes. Writing it down properly is the single most valuable habit in this chapter, because most errors come from an incomplete or wrongly modelled sample space.

**Example 2.1.** One die. $S = \{1,2,3,4,5,6\}$, so $|S| = 6$.

**Example 2.2.** Two dice, one red and one blue. Write the outcome as an ordered pair (red, blue):

$$S = \{(1,1), (1,2), \ldots, (6,6)\}, \qquad |S| = 6\times 6 = 36.$$

**Example 2.3.** Two coins.

- Correct model: $S = \{HH, HT, TH, TT\}$, four equally likely outcomes.
- Wrong model: $S = \{2\text{ heads}, 1\text{ head}, 0\text{ heads}\}$. These three are **not equally likely** (1 head occurs with probability $1/2$, the others with $1/4$). If you use the formula "favourable/total" here you will get a wrong answer.

> **Critical rule.** The formula $P = \frac{\text{favourable}}{\text{total}}$ is valid only when the outcomes in $S$ are **equally likely**. When they are not, you must compute with the axioms or build a correct model.

**Example 2.4.** A coin is tossed until the first head appears. The sample space is infinite:

$$S = \{H, TH, TTH, TTTH, \ldots\}.$$

This is a **discrete but infinite** sample space. Note that the probabilities still sum to 1: $\tfrac12 + \tfrac14 + \tfrac18 + \cdots = 1$.

**Example 2.5 (continuous).** A bus arrives at a random time between 8:00 and 8:30. Then $S = [0, 30]$ (minutes after 8:00). This set has infinitely many values and cannot be listed — it is **uncountable**. For such sample spaces, the probability of any single exact point is zero, and we compute probabilities of *intervals* instead. Part 3 makes this precise.

### 2.2 Events

An **event** is a subset of the sample space — a collection of outcomes you care about. Events are usually written with capital letters $A, B, C$.

**Example 2.6.** Roll one die.

- $A$ = "even number" $= \{2,4,6\}$.
- $B$ = "number greater than 4" $= \{5,6\}$.
- $A \cap B = \{6\}$ — even *and* greater than 4.
- $A \cup B = \{2,4,5,6\}$ — even *or* greater than 4.
- $A^c = \{1,3,5\}$ — not even.

**Special events:**

- The **impossible event** is $\varnothing$, and $P(\varnothing)=0$.
- The **certain event** is $S$ itself, and $P(S)=1$.

An event with exactly one outcome is called an **elementary event** (or simple event).

### 2.3 The axioms of probability

An **axiom** is a starting assumption that we accept without proof. The whole of probability theory is built from three axioms, stated by Andrey Kolmogorov in 1933. Everything else — the addition rule, Bayes' theorem, the variance formulas — is a *consequence*.

A probability function $P$ assigns to each event $A$ a real number $P(A)$ such that:

**Axiom 1 (non-negativity):**
$$P(A) \ge 0 \quad \text{for every event } A.$$

**Axiom 2 (normalization):**
$$P(S) = 1.$$

**Axiom 3 (countable additivity):** if $A_1, A_2, \ldots$ are **pairwise mutually exclusive** events (no two share an outcome), then
$$P(A_1 \cup A_2 \cup \cdots) = P(A_1)+P(A_2)+\cdots$$

**In plain words:** probabilities are never negative, the total is 1, and probabilities of non-overlapping cases add up.

**What follows immediately (and is worth memorising):**

$$P(A) \le 1, \qquad P(\varnothing)=0, \qquad P(A^c) = 1 - P(A).$$

*Proof of $P(\varnothing)=0$:* $S$ and $\varnothing$ are disjoint and $S\cup\varnothing = S$, so by Axiom 3, $P(S) = P(S)+P(\varnothing)$, giving $P(\varnothing)=0$.

*Proof of $P(A^c)=1-P(A)$:* $A$ and $A^c$ are disjoint and $A\cup A^c=S$. So $1 = P(S) = P(A)+P(A^c)$.

### 2.4 Complementary events

$A^c$ is the **complement** of $A$: the event that $A$ does not happen. Since exactly one of $A$ and $A^c$ must occur,

$$P(A^c) = 1 - P(A).$$

This is the most useful single line in the subject, because many "at least one" questions are almost impossible directly but trivial via the complement.

**How to spot it.** The words **"at least one"**, **"at least once"**, **"some"** usually signal a complement. The complement of "at least one success" is "zero successes", which is one specific case and easy to compute.

**Example 2.7.** A fair die is rolled 4 times. What is the probability of at least one 6?

Direct count would need "exactly one 6 or exactly two or …". Instead:

$$P(\text{no 6 in 4 rolls}) = \left(\frac56\right)^4 = \frac{625}{1296} \approx 0.4823.$$

Each roll is independent, so we multiply. Therefore

$$P(\text{at least one 6}) = 1 - \frac{625}{1296} = \frac{671}{1296} \approx 0.5177.$$

Sanity check: slightly more than half. With 4 rolls and a $1/6$ chance each, that feels right.

### 2.5 Union, intersection, and the addition rule

The **union** $A\cup B$ means "$A$ or $B$ or both". The **intersection** $A\cap B$ means "both $A$ and $B$".

**The addition rule (general):**

$$P(A\cup B) = P(A) + P(B) - P(A\cap B).$$

**Why subtract?** In $P(A)+P(B)$, the outcomes in the overlap $A\cap B$ are counted twice — once in $A$, once in $B$. Subtract once to fix the double count.

```
   A only      both      B only
  [ P(A)-P(A∩B) ][ P(A∩B) ][ P(B)-P(A∩B) ]

  Sum of three regions = P(A∪B)  ✓
```

**Check:** $[P(A)-P(A\cap B)] + P(A\cap B) + [P(B)-P(A\cap B)] = P(A)+P(B)-P(A\cap B)$. ✓

**Three events (inclusion–exclusion):**

$$P(A\cup B\cup C) = P(A)+P(B)+P(C) - P(A\cap B)-P(B\cap C)-P(A\cap C) + P(A\cap B\cap C).$$

Pattern: add singles, subtract pairs, add the triple.

**Example 2.8.** A card is drawn from 52. $A$ = king, $B$ = heart.

- $P(A) = 4/52$, $P(B)=13/52$, $P(A\cap B)=1/52$ (the king of hearts).
- $P(A\cup B) = \frac{4}{52}+\frac{13}{52}-\frac{1}{52} = \frac{16}{52} = \frac{4}{13} \approx 0.3077$.

### 2.6 Mutually exclusive events

Two events are **mutually exclusive** (or **disjoint**) if they cannot both happen:

$$A \cap B = \varnothing \quad\Longleftrightarrow\quad P(A\cap B)=0.$$

Then the addition rule simplifies to

$$P(A\cup B) = P(A)+P(B).$$

**Intuition.** Rolling a die, "gets 2" and "gets 5" cannot both happen. They are disjoint. But "gets an even number" and "gets a number less than 4" *can* both happen (2), so they are not disjoint.

```
   Disjoint:                   Not disjoint:
   +-------+  +-------+        +-----------+
   |   A   |  |   B   |        |  A  ( B ) |   overlap exists
   +-------+  +-------+        +-----------+
     A∩B = ∅                     A∩B ≠ ∅
```

**Important warning.** $P(A\cap B)=0$ does not always mean $A\cap B=\varnothing$ in the continuous case. If $X$ is a continuous random variable, $P(X=5)=0$, yet the event $\{X=5\}$ is not empty. For finite/discrete sample spaces the two are equivalent. Know both statements.

### 2.7 Independent events

Two events are **independent** if knowing that one happened tells you nothing about the other. Formally:

$$P(A\cap B) = P(A)\,P(B).$$

Equivalently (when $P(B)>0$), $P(A\mid B)=P(A)$.

**Intuition.** Toss a coin twice. The second toss has no memory of the first. Independence is a property of the *experiment's structure*, not of the numbers: you check it by testing whether the product equality holds, or by reasoning that the physical processes are unrelated.

**Example 2.9.** $P(A)=0.4$, $P(B)=0.5$, independent. Then

- $P(A\cap B) = 0.4\times 0.5 = 0.2$.
- $P(A\cup B) = 0.4+0.5-0.2 = 0.7$.
- $P(\text{neither}) = P(A^c\cap B^c) = 0.6\times 0.5 = 0.3$. Check: $1-0.7=0.3$. ✓

**Useful fact.** If $A$ and $B$ are independent, then so are $A$ and $B^c$, $A^c$ and $B$, and $A^c$ and $B^c$. So "independent" survives complementation.

**Example 2.10 (independence of three events).** $A,B,C$ are mutually independent only if *all* of these hold: each pair is independent **and** $P(A\cap B\cap C)=P(A)P(B)P(C)$. Pairwise independence alone is not enough — a classic GATE conceptual trap.

**Example 2.11 (the trap).** Toss two fair coins. $A$ = first coin heads, $B$ = second coin heads, $C$ = the two coins match. Then $P(C)=1/2$ and each pair satisfies the product rule, so all three are pairwise independent. But $P(A\cap B\cap C) = P(HH) = 1/4$, while $P(A)P(B)P(C) = 1/8$. So the three are **not** mutually independent.

### 2.8 Dependent events and the multiplication rule

Events are **dependent** when one changes the chance of the other. The multiplication rule in general form is:

$$P(A\cap B) = P(A)\,P(B\mid A) = P(B)\,P(A\mid B).$$

**Derivation.** By definition of conditional probability, $P(B\mid A)=\frac{P(A\cap B)}{P(A)}$; multiply both sides by $P(A)$.

This rule is the backbone of "draw without replacement" problems, and of probability trees.

**Example 2.12.** Draw 2 cards without replacement from 52. Probability both are aces:

$$P(\text{first ace}) = \frac{4}{52}, \qquad P(\text{second ace}\mid\text{first ace}) = \frac{3}{51}.$$

$$P(\text{both aces}) = \frac{4}{52}\times\frac{3}{51} = \frac{12}{2652} = \frac{1}{221} \approx 0.00452.$$

Note the second denominator 51: one card is already gone. **Without replacement always changes the denominator.**

**The chain rule** for three events:

$$P(A\cap B\cap C) = P(A)\,P(B\mid A)\,P(C\mid A\cap B).$$

**Example 2.13.** Three cards without replacement, all aces:

$$\frac{4}{52}\times\frac{3}{51}\times\frac{2}{50} = \frac{24}{132{,}600} = \frac{1}{5525} \approx 0.000181.$$

### 2.9 Joint, marginal, and conditional probability

These three words describe *which* probability you are computing. Confusing them is the most common source of error in multi-part questions, so learn the differences with one table.

| Type | Notation | Question it answers | Uses how many variables? |
|---|---|---|---|
| **Joint** | $P(A\cap B)$, or $P(X=x, Y=y)$ | "Both happen together" | Two (or more) |
| **Marginal** | $P(A)$, or $P(X=x)$ | "One variable alone, ignoring the other" | One |
| **Conditional** | $P(A\mid B)$ | "$A$ given that $B$ already happened" | Two, but renormalised |

**The conditional probability definition:**

$$P(A\mid B) = \frac{P(A\cap B)}{P(B)}, \qquad P(B)>0.$$

**Why divide by $P(B)$?** Once we know $B$ happened, the world shrinks: only outcomes in $B$ remain possible. Those outcomes now must carry total probability 1, so every probability is rescaled by dividing by $P(B)$.

```
Before conditioning:        After conditioning on B:
+------------------------+  +------------------------+
|   A     B              |  |      B                 |
|  ###   ####            |  |   ###|####             |
|  ###   ####            |  |  A∩B |                 |
+------------------------+  +------------------------+
                             B is now the whole world
```

**Marginal probability from a joint table.** If you know the joint distribution, you get marginals by **summing over the other variable** ("summing out").

**Example 2.14.** A joint table for two binary variables, rain ($R$) and umbrella ($U$):

|  | $U=1$ (umbrella) | $U=0$ | **Marginal $P(R)$** |
|---|---|---|---|
| $R=1$ (rain) | 0.20 | 0.05 | **0.25** |
| $R=0$ (no rain) | 0.10 | 0.65 | **0.75** |
| **Marginal $P(U)$** | **0.30** | **0.70** | **1.00** |

Read off:

- Joint: $P(R=1, U=1) = 0.20$.
- Marginal: $P(U=1) = 0.20+0.10 = 0.30$ (add down the column).
- Conditional: $P(U=1\mid R=1) = \dfrac{0.20}{0.25} = 0.8$.

The margins always sum to 1, which is a quick arithmetic check.

**Independence in table form.** The variables are independent iff every joint entry equals the product of its margins. Here $0.25\times0.30 = 0.075 \ne 0.20$, so rain and umbrella are dependent — which matches everyday experience.

**A rule that catches many mistakes:**

$$P(A\mid B) \ne P(B\mid A) \quad\text{in general.}$$

"The chance of a positive test given disease" and "the chance of disease given a positive test" are different numbers. They are linked by Bayes' theorem, which is the next topic.

### 2.10 Bayes' theorem

**Why we need it.** In practice we often know $P(\text{evidence}\mid\text{cause})$ but we want $P(\text{cause}\mid\text{evidence})$. A test tells us how often it is positive in sick people; the patient wants to know how likely sickness is, given a positive result. Bayes' theorem converts one into the other.

**Step 1 — the law of total probability.** Partition the sample space into disjoint cases $B_1, B_2, \ldots, B_k$ that cover everything. Then for any event $A$:

$$P(A) = \sum_{i=1}^{k} P(A\mid B_i)\,P(B_i).$$

In words: the overall chance of $A$ is a weighted average of the chance of $A$ in each scenario, weighted by how likely each scenario is.

```
            A
      +-----+-----+
      |  A∩B1     |
   B1 |-----+     |  B2
      |     | A∩B2|
      +-----+-----+
   P(A) = sum of the pieces
```

**Step 2 — Bayes' theorem.** Start from the multiplication rule in both directions:

$$P(B_i\cap A) = P(A\mid B_i)P(B_i) = P(B_i\mid A)P(A).$$

Divide by $P(A)$:

$$\boxed{P(B_i\mid A) = \frac{P(A\mid B_i)\,P(B_i)}{\sum_{j} P(A\mid B_j)\,P(B_j)}}$$

**Vocabulary:**

- $P(B_i)$ is the **prior** — belief before seeing evidence.
- $P(A\mid B_i)$ is the **likelihood** — how well the cause explains the evidence.
- $P(B_i\mid A)$ is the **posterior** — belief after seeing evidence.
- The denominator is the **evidence**, the total probability of $A$.

**The base-rate trap.** When the prior $P(B_i)$ is tiny, the posterior stays small even with a very accurate test. This is why mass screening for rare diseases produces many false alarms. Work the next example carefully — it is the single most examined application of Bayes' theorem.

**Example 2.15 (medical testing).** A disease affects 1% of a population. A test has:

- **Sensitivity** 99%: $P(+\mid D) = 0.99$ (a sick person tests positive 99% of the time).
- **Specificity** 95%: $P(-\mid D^c) = 0.95$, hence $P(+\mid D^c) = 0.05$ (a healthy person falsely tests positive 5% of the time).

You test positive. What is $P(D\mid +)$?

**Step 1 — priors.** $P(D)=0.01$, $P(D^c)=0.99$.

**Step 2 — total probability of a positive test.**

$$P(+) = P(+\mid D)P(D) + P(+\mid D^c)P(D^c) = (0.99)(0.01) + (0.05)(0.99).$$

$$= 0.0099 + 0.0495 = 0.0594.$$

**Step 3 — Bayes.**

$$P(D\mid +) = \frac{0.0099}{0.0594} = \frac{99}{594} = \frac{1}{6} \approx 0.1667.$$

So a positive result means only about a **16.7%** chance of disease, not 99%. The reason: healthy people are 99 times more numerous, and 5% of them is a very large group compared with 99% of the sick group.

```
100,000 people
|
+-- 1,000 sick ------> 990 test positive, 10 test negative
|
+-- 99,000 healthy ---> 4,950 test positive (false alarm), 94,050 negative

Among 990 + 4,950 = 5,940 positives, only 990 are truly sick
990 / 5,940 = 1/6
```

This "natural frequency" picture is the safest way to avoid the base-rate error in an exam. Draw the 100,000-person tree whenever a Bayes question involves percentages.

### 2.11 Worked examples

**Example 2.16 (basic).** A fair die is rolled. Find $P(\text{even} \mid \text{greater than 3})$.

Greater than 3: $\{4,5,6\}$ (3 outcomes). Even and greater than 3: $\{4,6\}$ (2 outcomes).

$$P = \frac{2}{3}.$$

Using the formula: $P(\text{even}\cap >3) = 2/6$, $P(>3)=3/6$, so $\frac{2/6}{3/6}=\frac23$. ✓

**Example 2.17 (intermediate).** Two urns. Urn 1 has 3 red and 2 blue; Urn 2 has 1 red and 4 blue. An urn is picked at random, then a ball is drawn. Given the ball is red, what is the probability it came from Urn 1?

$P(U_1)=P(U_2)=1/2$. $P(R\mid U_1)=3/5$, $P(R\mid U_2)=1/5$.

$$P(R) = \tfrac12\cdot\tfrac35 + \tfrac12\cdot\tfrac15 = \frac{3}{10}+\frac{1}{10}=\frac{4}{10}=\frac25.$$

$$P(U_1\mid R) = \frac{(1/2)(3/5)}{2/5} = \frac{3/10}{4/10} = \frac34 = 0.75.$$

**Example 2.18 [GATE-style].** A box contains 5 defective and 15 good items. Two are drawn without replacement. Find the probability that exactly one is defective.

Two disjoint cases: (D then G) or (G then D).

$$P(DG) = \frac{5}{20}\cdot\frac{15}{19} = \frac{75}{380}, \qquad P(GD) = \frac{15}{20}\cdot\frac{5}{19} = \frac{75}{380}.$$

$$P(\text{exactly one}) = \frac{150}{380} = \frac{15}{38} \approx 0.3947.$$

Combination check: $\dfrac{\binom51\binom{15}1}{\binom{20}2} = \dfrac{75}{190} = \dfrac{15}{38}$. ✓ Both methods agree; use whichever is faster.

**Example 2.19 (tricky).** A family has two children. Given that at least one is a boy, what is the probability that both are boys? Assume each child is equally likely to be a boy or girl, independently.

The trap answer is $1/2$ ("the other child is a boy or a girl"). It is wrong because of *how* the information arrived.

Sample space: $S=\{BB, BG, GB, GG\}$, each with probability $1/4$.

Condition on "at least one boy": $\{BB, BG, GB\}$ — three equally likely outcomes. Of these, only $BB$ has two boys:

$$P = \frac{1}{3}.$$

**Contrast:** if instead you are told "the elder child is a boy", the space becomes $\{BB, BG\}$ and the answer is $1/2$. The conditioning event is different, so the answer is different. Always write the conditioning event as a set.

### 2.12 Common mistakes in probability

| Mistake | Why it is wrong | Correct approach |
|---|---|---|
| Assuming all outcomes are equally likely | The formula needs it | Check the model, e.g. two coins give 4 outcomes, not 3 |
| Adding probabilities of overlapping events | Double counts | Subtract $P(A\cap B)$ |
| Treating independent as mutually exclusive | Disjoint events are usually *dependent*: if one happens, the other cannot | Keep the two ideas separate |
| $P(A\mid B) = P(B\mid A)$ | The two condition on different things | Use Bayes' theorem |
| Forgetting to change the denominator without replacement | The pool shrank | Use $n-1$, $n-2$, … |
| Multiplying without replacement | Draws are dependent | Use conditional factors |
| Ignoring the base rate | Prior dominates the posterior | Draw the natural-frequency tree |
| $P(A \cup B) = P(A)+P(B)$ for independent events | This is the disjoint rule | Use $P(A)+P(B)-P(A)P(B)$ |
| "$P(A\cap B)=0$ means impossible" (continuous case) | Probability zero ≠ empty event | Only equivalent for discrete spaces |
| Rounding too early | Error accumulates | Keep fractions until the last step |

#### Independence vs mutual exclusivity — the table to memorise

| | **Mutually exclusive** | **Independent** |
|---|---|---|
| Meaning | Cannot happen together | Do not influence each other |
| Formula | $P(A\cap B)=0$ | $P(A\cap B)=P(A)P(B)$ |
| Venn picture | Separate circles | Overlapping circles |
| Consequence | $P(A\cup B)=P(A)+P(B)$ | $P(A\mid B)=P(A)$ |
| Can both hold? | Only if $P(A)=0$ or $P(B)=0$ | — |
| Typical example | "rolls a 2" and "rolls a 5" | "heads on coin 1" and "heads on coin 2" |

Read the "can both hold" line carefully: two events with positive probability cannot be both disjoint and independent. If they are disjoint and $P(A)>0$, then $P(A\mid B)=0\ne P(A)$, so they are dependent.

### 2.13 Practice: probability (Q13–Q28)

**Q13.** A fair die is rolled. Find the probability of an even number.

**Q14.** Two fair dice are rolled. Find the probability that the sum is 7.

**Q15.** Two fair dice are rolled. Find the probability that the sum is at least 10.

**Q16.** One card is drawn from a standard deck. Find the probability that it is a king or a heart.

**Q17.** $P(A)=0.4$, $P(B)=0.5$, and $A,B$ are independent. Find $P(A\cup B)$ and $P(A^c\cap B^c)$.

**Q18.** $P(A)=0.3$, $P(B)=0.4$, and $A,B$ are mutually exclusive. Find $P(A\cup B)$ and $P(A\cap B)$.

**Q19.** $P(A)=0.5$, $P(B)=0.4$, $P(A\cap B)=0.2$. Find $P(A\mid B)$ and decide whether $A$ and $B$ are independent.

**Q20.** A bag has 5 red and 3 blue balls. Two are drawn without replacement. Find the probability that both are red.

**Q21.** A disease has prevalence 1%. A test has sensitivity 99% and specificity 95%. Find $P(\text{disease}\mid\text{positive})$.

**Q22.** $P(A)=0.6$, $P(B)=0.5$, $P(A\cap B)=0.3$. Find $P(A\cup B)$, $P(A\mid B)$, and $P(B\mid A)$.

**Q23.** A fair die is rolled 4 times. Find the probability of at least one 6.

**Q24.** A card is drawn from a standard deck and is known to be red. Find the probability that it is a heart.

**Q25.** Three cards are drawn without replacement from 52. Find the probability that all three are aces.

**Q26.** Two coins are tossed. $E$ = "at least one head". Find $P(E)$ and $P(E^c)$.

**Q27.** Urn 1 has 3 red, 2 blue; Urn 2 has 1 red, 4 blue. An urn is chosen at random and a red ball is drawn. Find the probability it came from Urn 1.

**Q28.** A factory has two machines. Machine A makes 60% of the output with a 2% defect rate; Machine B makes 40% with a 5% defect rate. A defective item is found. Find the probability it came from Machine A.

---
## Part 3 — Random Variables

### 3.1 From outcomes to numbers

So far, outcomes have been symbols: heads, tails, king of hearts. Mathematics works better with numbers. A **random variable** is a rule that assigns a *number* to each outcome of a random experiment.

**Notation.** Capital letters ($X$, $Y$, $Z$) denote the random variable — the rule. Lower-case letters ($x$, $y$) denote a specific value it takes. So "$X = 3$" is an event, and $P(X=3)$ is its probability.

**Example 3.1.** Toss two coins. Let $X$ = number of heads.

| Outcome | $X$ value | Probability |
|---|---|---|
| TT | 0 | $1/4$ |
| HT | 1 | $1/4$ |
| TH | 1 | $1/4$ |
| HH | 2 | $1/4$ |

The random variable compresses four outcomes into three values. Note that $P(X=1) = 1/4+1/4 = 1/2$: several outcomes can map to the same value, so we add their probabilities.

**Why random variables exist.** They let us compute averages, spreads, and probabilities with formulas instead of case-by-case reasoning. "Expected number of heads" is a question about $X$, not about coins.

**Two kinds:**

- **Discrete** — the possible values can be listed (0, 1, 2, …). Counts, numbers of successes.
- **Continuous** — the possible values form an interval (any real number in a range). Times, heights, weights.

The distinction matters because discrete variables use sums and continuous variables use integrals.

### 3.2 Discrete random variables and the PMF

For a discrete random variable $X$, the **probability mass function** (PMF) gives the probability of each value:

$$p_X(x) = P(X = x).$$

**Properties every PMF must satisfy:**

1. $p_X(x) \ge 0$ for all $x$ (no negative probabilities).
2. $\displaystyle\sum_{x} p_X(x) = 1$ (the total is 1).
3. $P(X \in A) = \displaystyle\sum_{x \in A} p_X(x)$ (add the masses of the values you want).

**Example 3.2.** Roll a fair die, $X$ = face value.

$$p_X(x) = \frac16 \quad \text{for } x \in \{1,2,3,4,5,6\}.$$

Check: $6 \times \frac16 = 1$. ✓

**Example 3.3 (finding an unknown constant).** Let

$$p_X(x) = kx \quad \text{for } x = 1,2,3,4,$$

and zero otherwise. Find $k$.

Use property 2:

$$\sum_{x=1}^{4} kx = k(1+2+3+4) = 10k = 1 \implies k = \frac{1}{10} = 0.1.$$

Then $P(X \ge 3) = p(3)+p(4) = 0.3+0.4 = 0.7$.

**The PMF as a bar chart.** Heights are probabilities; the heights must total 1.

```
P(X=x)
0.4 |            █
0.3 |        █   █
0.2 |    █   █   █
0.1 |█   █   █   █
    +----------------
     1   2   3   4   x
```

### 3.3 Continuous random variables and the PDF

For a continuous variable, the chance of any *exact* value is zero: $P(X = 2.000000\ldots)=0$. There are uncountably many values, and each gets a vanishing share of the total probability of 1. So we cannot use a mass function.

Instead we use a **probability density function** (PDF), $f_X(x)$, with this meaning:

$$P(a \le X \le b) = \int_a^b f_X(x)\,dx = \text{area under the curve from } a \text{ to } b.$$

**Properties every PDF must satisfy:**

1. $f_X(x) \ge 0$ everywhere.
2. $\displaystyle\int_{-\infty}^{\infty} f_X(x)\,dx = 1$ (total area is 1).
3. $P(a \le X \le b) = \displaystyle\int_a^b f_X(x)\,dx$.
4. $P(X = a) = 0$ for any single point $a$.

**Critical warning.** $f_X(x)$ is **not** a probability. It is a *density*, and it can exceed 1. For example, the uniform PDF on $[0, 0.5]$ has height $f(x) = 2$ on that interval. Only areas are probabilities, and areas are always between 0 and 1.

**Why density can exceed 1.** Think of a metal rod of mass 1 kg and length 0.5 m. Its linear density is 2 kg/m — a density above 1 is perfectly normal. Probability works the same way: probability per unit length.

**Example 3.4.** $f(x) = cx$ for $0 \le x \le 2$, zero elsewhere. Find $c$, then $P(X > 1)$.

**Step 1 — normalise.** Total area must be 1:

$$\int_0^2 cx\,dx = c\left[\frac{x^2}{2}\right]_0^2 = c\cdot\frac{4}{2} = 2c = 1 \implies c = \frac12.$$

So $f(x) = \frac{x}{2}$ on $[0,2]$.

**Step 2 — integrate the wanted region.**

$$P(X>1) = \int_1^2 \frac{x}{2}\,dx = \frac12\left[\frac{x^2}{2}\right]_1^2 = \frac12\left(\frac{4}{2}-\frac{1}{2}\right) = \frac12\cdot\frac32 = \frac34.$$

**Geometric check.** The region under $f(x)=x/2$ from 1 to 2 is a trapezium with parallel sides $f(1)=0.5$ and $f(2)=1$, height 1:

$$\text{area} = \frac{0.5+1}{2}\times 1 = 0.75. \checkmark$$

Whenever the PDF is a straight line, use the trapezium area instead of integrating — it is faster and less error-prone.

**Example 3.5 (uniform).** $f(x) = \frac{1}{4}$ for $2 \le x \le 6$. Then

$$P(3 < X < 5) = \int_3^5 \frac14\,dx = \frac{5-3}{4} = \frac12.$$

For a uniform distribution, probability is just (length of interval) / (total length).

### 3.4 The CDF

The **cumulative distribution function** (CDF) answers "what is the chance the value is at most $x$?":

$$F_X(x) = P(X \le x).$$

**For discrete $X$:** $F_X(x) = \displaystyle\sum_{t \le x} p_X(t)$ — add all masses up to $x$.

**For continuous $X$:** $F_X(x) = \displaystyle\int_{-\infty}^{x} f_X(t)\,dt$ — accumulate area from the far left.

**Properties of every CDF:**

1. $0 \le F_X(x) \le 1$.
2. $F_X$ is **non-decreasing**: if $a < b$ then $F_X(a) \le F_X(b)$. (Accumulated probability can only grow.)
3. $\displaystyle\lim_{x\to-\infty}F_X(x) = 0$ and $\displaystyle\lim_{x\to+\infty}F_X(x) = 1$.
4. $F_X$ is **right-continuous** (a technical property; for the distributions in this syllabus it is simply continuous, except for jumps at discrete values).
5. $P(a < X \le b) = F_X(b) - F_X(a)$.

**Recovering the PDF from the CDF.** Differentiate:

$$f_X(x) = \frac{d}{dx}F_X(x).$$

**Recovering the PMF from a discrete CDF.** Take the jumps:

$$p_X(x) = F_X(x) - F_X(x^-),$$

where $F_X(x^-)$ is the value just before $x$.

**Example 3.6 (discrete CDF).** Roll a die, $X$ = face.

| $x$ | $F_X(x)$ |
|---|---|
| $x<1$ | 0 |
| $1 \le x < 2$ | $1/6$ |
| $2 \le x < 3$ | $2/6$ |
| $3 \le x < 4$ | $3/6$ |
| $4 \le x < 5$ | $4/6$ |
| $5 \le x < 6$ | $5/6$ |
| $x \ge 6$ | 1 |

This is a **staircase**: flat between values, jumping at each value. The jump height at $x$ equals $p_X(x)$.

```
F(x)
 1 |              +-----
   |           +--+
5/6|        +--+
   |     +--+
2/3|  +--+
   |--+
 0 +--+--+--+--+--+-- x
    1  2  3  4  5  6
```

**Example 3.7 (continuous CDF).** For $f(x)=x/2$ on $[0,2]$:

$$F(x) = \int_0^x \frac{t}{2}\,dt = \frac{x^2}{4}, \quad 0\le x\le 2.$$

Check: $F(2) = 4/4 = 1$. ✓ And $P(X>1) = 1-F(1) = 1-\frac14 = \frac34$, matching Example 3.4. ✓

**Why the CDF is often easier.** $P(a<X<b) = F(b)-F(a)$ needs no integration once $F$ is known. In exam questions where $F$ is given, never integrate — just subtract.

### 3.5 PMF vs PDF vs CDF

This comparison is examined directly, so learn it as a table.

| | **PMF** (discrete) | **PDF** (continuous) | **CDF** (both) |
|---|---|---|---|
| Symbol | $p(x)=P(X=x)$ | $f(x)$ | $F(x)=P(X\le x)$ |
| Is it a probability? | Yes | **No** (a density) | Yes |
| Can it exceed 1? | No | Yes | No |
| Total | $\sum p(x)=1$ | $\int f(x)dx=1$ | $F(\infty)=1$ |
| Get probability of interval | Add masses | Integrate (area) | $F(b)-F(a)$ |
| Graph shape | Bars | Curve | Rising curve / staircase |
| Relation | $p(x)=F(x)-F(x^-)$ | $f(x)=F'(x)$ | $F(x)=\int_{-\infty}^x f$ |

**One-line memory aid:**

> PMF gives **heights** at points. PDF gives **area** over intervals. CDF gives **running totals**.

**Example 3.8 (converting).** Suppose $F(x) = 1-e^{-2x}$ for $x \ge 0$. Find the PDF.

$$f(x) = \frac{d}{dx}\left(1-e^{-2x}\right) = 2e^{-2x}, \quad x\ge 0.$$

This is the exponential distribution with rate 2 (Part 5). Then

$$P(1 < X < 2) = F(2)-F(1) = (1-e^{-4})-(1-e^{-2}) = e^{-2}-e^{-4} \approx 0.1353-0.0183 = 0.1170.$$

### 3.6 Conditional distributions

Just as events can be conditioned, so can random variables. Conditioning on information changes the distribution.

**Discrete case.** For a fixed value $y$ with $P(Y=y)>0$:

$$p_{X\mid Y}(x\mid y) = P(X=x \mid Y=y) = \frac{P(X=x,\,Y=y)}{P(Y=y)}.$$

**Continuous case.** Conditioning on an exact value has probability zero, so we condition on an interval and take a limit. The result is the **conditional PDF**:

$$f_{X\mid Y}(x\mid y) = \frac{f_{X,Y}(x,y)}{f_Y(y)}, \qquad f_Y(y)>0,$$

where $f_{X,Y}$ is the **joint PDF** (the continuous analogue of the joint table) and $f_Y(y)=\int f_{X,Y}(x,y)\,dx$ is the **marginal PDF**.

**Interpretation.** Slice the joint distribution at $Y=y$ and rescale so the slice has area 1. The shape of the slice is the conditional distribution.

```
Joint density seen from above:

   y
   |   ~~~~~~
   |  ~~~~~~~~        <-- slice at y = y0
   | ~~~~~~~~~~
   +-------------- x
        |
        v  rescale this slice to area 1
      f(x | y0)
```

**Example 3.9 (discrete conditional).** Roll a fair die. Let $X$ = face value, and let $Y=1$ if the face is even, $Y=0$ otherwise. Find the conditional distribution of $X$ given $Y=1$.

Given the roll is even, the possible faces are $\{2,4,6\}$, each equally likely:

$$P(X=x\mid Y=1) = \frac13 \quad\text{for } x\in\{2,4,6\}.$$

Note the support shrank from 6 values to 3, and the probabilities were rescaled from $1/6$ to $1/3$ so they sum to 1.

**Example 3.10 (conditional mean preview).** Using Example 3.9,

$$E[X\mid Y=1] = 2\cdot\tfrac13 + 4\cdot\tfrac13 + 6\cdot\tfrac13 = \frac{12}{3} = 4.$$

Compare with the unconditional $E[X]=3.5$. Conditioning on "even" raised the average, as expected. Part 4 develops this idea.

**Independence of random variables.** $X$ and $Y$ are independent iff

$$f_{X,Y}(x,y) = f_X(x)f_Y(y) \quad\text{(continuous)}, \qquad P(X=x,Y=y)=p_X(x)p_Y(y)\quad\text{(discrete)}.$$

Equivalently, $f_{X\mid Y}(x\mid y) = f_X(x)$: knowing $Y$ tells you nothing about $X$.

### 3.7 Worked examples

**Example 3.11 (basic).** A random variable has the PMF below. Find $k$, then $P(X\le 1)$.

| $x$ | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| $p(x)$ | 0.1 | 0.2 | $k$ | 0.4 |

Sum must be 1: $0.1+0.2+k+0.4 = 1 \Rightarrow k = 0.3$.

$P(X \le 1) = 0.1+0.2 = 0.3$.

**Example 3.12 (intermediate).** $f(x) = c(1-x^2)$ for $-1\le x\le 1$. Find $c$ and $P(|X| \le 0.5)$.

**Step 1.**

$$\int_{-1}^{1} c(1-x^2)\,dx = c\left[x - \frac{x^3}{3}\right]_{-1}^{1} = c\left[\left(1-\frac13\right)-\left(-1+\frac13\right)\right] = c\left[\frac23+\frac23\right] = \frac{4c}{3}.$$

Set $\frac{4c}{3}=1 \Rightarrow c = \frac34$.

**Step 2.** By symmetry,

$$P(|X|\le 0.5) = 2\int_0^{0.5}\frac34(1-x^2)\,dx = \frac32\left[x-\frac{x^3}{3}\right]_0^{0.5} = \frac32\left(0.5 - \frac{0.125}{3}\right).$$

$$= \frac32\left(0.5-0.041667\right) = \frac32(0.458333) = 0.6875 = \frac{11}{16}.$$

**Example 3.13 [GATE-style].** The CDF of $X$ is

$$F(x) = \begin{cases}0, & x<0\\ x^2, & 0\le x\le 1\\ 1, & x>1\end{cases}$$

Find the PDF and $P(0.25 < X < 0.5)$.

PDF: $f(x)=F'(x)=2x$ on $[0,1]$, zero elsewhere. Check area: $\int_0^1 2x\,dx = 1$. ✓

$$P(0.25<X<0.5) = F(0.5)-F(0.25) = 0.25 - 0.0625 = 0.1875 = \frac{3}{16}.$$

**Example 3.14 (tricky).** $X$ has PDF $f(x)=2x$ on $[0,1]$. Find $P(X = 0.5)$ and $P(X \le 0.5)$.

$P(X=0.5)=0$ — a single point has zero area.

$P(X\le 0.5) = F(0.5) = 0.25$.

This is why, for continuous variables, $P(a\le X\le b) = P(a<X<b)$: the endpoints contribute nothing.

### 3.8 Common mistakes about random variables

| Mistake | Correction |
|---|---|
| Treating $f(x)$ as a probability | Only areas are probabilities; $f$ may exceed 1 |
| Writing $P(X=x)>0$ for continuous $X$ | It is always 0 |
| Forgetting to normalise | Always check $\sum p = 1$ or $\int f = 1$ first |
| Using $\sum$ for a continuous variable | Use integrals (or areas) |
| Thinking $F$ can decrease | A CDF never decreases |
| Confusing $F(x)$ with $1-F(x)$ | $P(X>x)=1-F(x)$, not $F(x)$ |
| Ignoring the support | $f(x)=0$ outside its stated interval |
| Mixing up $P(X\le a)$ and $P(X<a)$ | Equal for continuous, different for discrete |

### 3.9 Practice: random variables (Q29–Q36)

**Q29.** A discrete random variable has $p(x)=k$ for $x=1,2,3,4$ and 0 otherwise. Find $k$ and $P(X\ge 3)$.

**Q30.** $p(x) = c\,x$ for $x=1,2,3$. Find $c$, $P(X=2)$, and $P(X \le 2)$.

**Q31.** $f(x)=cx$ on $[0,2]$, zero elsewhere. Find $c$ and $P(X>1)$.

**Q32.** $f(x)=2x$ on $[0,1]$. Find $F(x)$ and $P(0.2<X<0.6)$.

**Q33.** $X$ is uniform on $[2,6]$. Find $P(3<X<5)$ and $P(X>4.5)$.

**Q34.** A fair die is rolled. Given that the result is greater than 3, find the conditional distribution of the face value and its conditional mean.

**Q35.** $F(x)=1-e^{-3x}$ for $x\ge0$. Find the PDF and $P(X>1)$.

**Q36.** Decide whether each is a valid PDF on the stated support: (a) $f(x)=0.5$ on $[0,2]$; (b) $f(x)=1.5$ on $[0,1]$; (c) $f(x)=x$ on $[0,1]$; (d) $f(x)=2-x$ on $[0,2]$.

---
## Part 4 — Expectation, Variance, Covariance and Correlation

### 4.1 Expected value

The **expected value** (or **expectation**, or **mean**) of a random variable is its long-run average. It is *not* the value you expect to see on one trial — it is the value the average settles near after many trials.

**Definition for a discrete variable:**

$$E[X] = \mu_X = \sum_{x} x\,p_X(x).$$

**Definition for a continuous variable:**

$$E[X] = \mu_X = \int_{-\infty}^{\infty} x\,f_X(x)\,dx.$$

**Reading the formula.** Multiply each value by its probability, then add. Values that occur often pull the average toward them.

**Why this is the right definition.** Run the experiment $N$ times and average the results. If value $x$ occurs $N_x$ times, the average is

$$\frac{1}{N}\sum_x x N_x = \sum_x x\cdot\frac{N_x}{N}.$$

As $N$ grows, $N_x/N \to p_X(x)$, so the average tends to $\sum_x x\,p_X(x)$. This is the **law of large numbers**, and it is the reason expectation is meaningful.

**Example 4.1 (die).**

$$E[X] = 1\cdot\tfrac16 + 2\cdot\tfrac16 + \cdots + 6\cdot\tfrac16 = \frac{1+2+3+4+5+6}{6} = \frac{21}{6} = 3.5.$$

Note 3.5 is not a possible face. That is fine: an average need not be an attainable value.

**Example 4.2 (a non-symmetric variable).**

| $x$ | 0 | 1 | 2 |
|---|---|---|---|
| $p(x)$ | 0.5 | 0.3 | 0.2 |

$$E[X] = 0(0.5)+1(0.3)+2(0.2) = 0.3+0.4 = 0.7.$$

**Example 4.3 (continuous).** $f(x)=2x$ on $[0,1]$.

$$E[X] = \int_0^1 x\cdot 2x\,dx = 2\int_0^1 x^2\,dx = 2\cdot\frac{1}{3} = \frac23 \approx 0.667.$$

Sanity check: the density rises toward 1, so the mass sits right of centre; $0.667 > 0.5$. ✓

**The expected value of a function.** If $Y = g(X)$, then

$$E[g(X)] = \sum_x g(x)p_X(x) \quad\text{or}\quad \int g(x)f_X(x)\,dx.$$

You do **not** need the distribution of $Y$ — just weight $g(x)$ by the probability of $x$. This is sometimes called the **law of the unconscious statistician**, and it is what makes the variance formula work.

### 4.2 Properties of expectation

These are used in almost every GATE question on expectation.

**1. Expectation of a constant.** $E[c] = c$.

**2. Scaling and shifting.** $E[aX+b] = aE[X]+b$.

*Proof:* $\sum_x (ax+b)p(x) = a\sum_x xp(x) + b\sum_x p(x) = aE[X]+b\cdot 1$.

**3. Linearity (the most important property).**

$$E[X+Y] = E[X]+E[Y] \quad\text{always, whether or not } X,Y \text{ are independent.}$$

This is remarkable: no independence needed. It extends to any number of variables:

$$E\left[\sum_{i=1}^{n} X_i\right] = \sum_{i=1}^{n} E[X_i].$$

**Why linearity is powerful.** It turns hard problems into easy ones. Example: expected number of fixed points in a random permutation of $n$ items. Let $X_i=1$ if item $i$ stays in place. Then $E[X_i]=1/n$, so $E[\text{fixed points}] = n\cdot\frac1n = 1$, for every $n$. No case analysis needed.

**4. Product rule (needs independence).**

$$E[XY] = E[X]\,E[Y] \quad\text{if } X,Y \text{ are independent.}$$

The converse is false: $E[XY]=E[X]E[Y]$ does not prove independence.

**5. Expectation of a sum of indicators.** If $X$ counts how many of the events $A_1,\ldots,A_n$ occur, then $X=\sum I_i$ where $I_i$ is 1 when $A_i$ occurs, so

$$E[X] = \sum_{i=1}^{n} P(A_i).$$

This "indicator method" is the fastest route for many counting expectations.

**Example 4.4.** A fair die is rolled. Let $X$ be the face. Find $E[2X+3]$.

$$E[2X+3] = 2E[X]+3 = 2(3.5)+3 = 10.$$

**Example 4.5 (linearity without independence).** Two cards are drawn without replacement from 52. Find the expected number of aces.

Let $X_1=1$ if the first card is an ace, $X_2=1$ if the second is. Then $P(X_1=1)=4/52$ and, by symmetry, $P(X_2=1)=4/52$ (the second card is equally likely to be any of the 52 cards). So

$$E[X_1+X_2] = \frac{4}{52}+\frac{4}{52} = \frac{8}{52} = \frac{2}{13} \approx 0.1538.$$

The draws are dependent, but linearity does not care. This is exactly the kind of question where students wrongly try to use independence.

### 4.3 Variance and standard deviation

The mean tells you the centre. It says nothing about spread: the data sets $\{5,5,5\}$ and $\{0,5,10\}$ have the same mean. **Variance** measures how far values typically sit from the mean.

**Definition:**

$$\operatorname{Var}(X) = \sigma_X^2 = E\left[(X-\mu_X)^2\right].$$

**Reading it.** Take each value, find its distance from the mean, square it (so that positive and negative deviations do not cancel), and average.

**The computational formula** (much easier to use):

$$\operatorname{Var}(X) = E[X^2] - (E[X])^2.$$

**Derivation.** Expand the square and use linearity:

$$E[(X-\mu)^2] = E[X^2 - 2\mu X + \mu^2] = E[X^2] - 2\mu E[X] + \mu^2.$$

Since $E[X]=\mu$:

$$= E[X^2] - 2\mu^2 + \mu^2 = E[X^2]-\mu^2. \qquad\blacksquare$$

**Standard deviation:**

$$\sigma_X = \sqrt{\operatorname{Var}(X)}.$$

Why keep both? Variance is in *squared* units (rupees squared, for example), which is hard to interpret. Standard deviation returns to the original units. Variance is easier to compute with; standard deviation is easier to interpret.

**Example 4.6 (die).** $E[X]=3.5$. Next,

$$E[X^2] = \frac{1^2+2^2+3^2+4^2+5^2+6^2}{6} = \frac{1+4+9+16+25+36}{6} = \frac{91}{6} \approx 15.1667.$$

$$\operatorname{Var}(X) = \frac{91}{6} - \left(\frac{7}{2}\right)^2 = \frac{91}{6}-\frac{49}{4} = \frac{182-147}{12} = \frac{35}{12} \approx 2.9167.$$

$$\sigma_X = \sqrt{2.9167} \approx 1.708.$$

**Example 4.7 (using the definition directly).** For the table in Example 4.2, $\mu = 0.7$.

| $x$ | $p(x)$ | $x-\mu$ | $(x-\mu)^2$ | $(x-\mu)^2p(x)$ |
|---|---|---|---|---|
| 0 | 0.5 | $-0.7$ | 0.49 | 0.245 |
| 1 | 0.3 | 0.3 | 0.09 | 0.027 |
| 2 | 0.2 | 1.3 | 1.69 | 0.338 |

$$\operatorname{Var}(X) = 0.245+0.027+0.338 = 0.61.$$

Check with the shortcut: $E[X^2] = 0(0.5)+1(0.3)+4(0.2)=1.1$; then $1.1-0.49 = 0.61$. ✓

### 4.4 Properties of variance

**1. Variance of a constant.** $\operatorname{Var}(c)=0$. A constant does not vary.

**2. Shifting does nothing.** $\operatorname{Var}(X+b) = \operatorname{Var}(X)$. Adding a constant moves every value equally, so the spread is unchanged.

**3. Scaling is squared.** $\operatorname{Var}(aX) = a^2\operatorname{Var}(X)$.

*Proof:* $E[(aX - a\mu)^2] = E[a^2(X-\mu)^2] = a^2E[(X-\mu)^2]$.

Combining 2 and 3:

$$\operatorname{Var}(aX+b) = a^2\operatorname{Var}(X).$$

**4. Sum of independent variables.**

$$\operatorname{Var}(X+Y) = \operatorname{Var}(X)+\operatorname{Var}(Y) \quad\text{if } X,Y \text{ independent.}$$

**5. Difference of independent variables.** Note the plus sign:

$$\operatorname{Var}(X-Y) = \operatorname{Var}(X)+\operatorname{Var}(Y) \quad\text{if independent.}$$

Subtracting random quantities *adds* uncertainty, because errors can go either way.

**6. General sum (with dependence).**

$$\operatorname{Var}(X+Y) = \operatorname{Var}(X)+\operatorname{Var}(Y)+2\operatorname{Cov}(X,Y).$$

**7. Variance of a sample mean.** For independent observations each with variance $\sigma^2$:

$$\operatorname{Var}(\bar X) = \operatorname{Var}\left(\frac{1}{n}\sum X_i\right) = \frac{1}{n^2}\cdot n\sigma^2 = \frac{\sigma^2}{n}.$$

This is why averaging reduces noise, and it is the engine of the Central Limit Theorem in Part 6.

**Example 4.8.** $E[X]=2$, $E[X^2]=9$. Then $\operatorname{Var}(X)=9-4=5$ and $\sigma_X=\sqrt5\approx2.236$.

**Example 4.9.** $X$ has mean 10 and variance 4. Find the mean and variance of $Y=3X-5$.

$$E[Y] = 3(10)-5 = 25, \qquad \operatorname{Var}(Y) = 3^2\cdot 4 = 36.$$

### 4.5 Conditional expectation and conditional variance

**Conditional expectation** $E[X\mid Y=y]$ is the mean of $X$ computed inside the conditional distribution. It answers: "given that $Y=y$, what is the average of $X$?"

**Discrete:** $E[X\mid Y=y] = \displaystyle\sum_x x\,P(X=x\mid Y=y)$.

**Continuous:** $E[X\mid Y=y] = \displaystyle\int x\,f_{X\mid Y}(x\mid y)\,dx$.

**Conditional variance:**

$$\operatorname{Var}(X\mid Y=y) = E[X^2\mid Y=y] - \left(E[X\mid Y=y]\right)^2.$$

**The law of total expectation** (also called the tower rule):

$$E[X] = E\left[E[X\mid Y]\right] = \sum_y E[X\mid Y=y]\,P(Y=y).$$

In words: average the conditional averages, weighted by how likely each condition is.

**The law of total variance:**

$$\operatorname{Var}(X) = E\left[\operatorname{Var}(X\mid Y)\right] + \operatorname{Var}\left(E[X\mid Y]\right).$$

In words: total spread = average spread *within* groups + spread *between* group means. This decomposition is the idea behind analysis of variance (ANOVA) and behind the bias–variance trade-off in machine learning.

**Example 4.10 (total expectation).** A factory has two machines. Machine A produces 60% of items with mean length 10 cm; Machine B produces 40% with mean length 12 cm. Find the overall mean length.

$$E[L] = 0.6(10)+0.4(12) = 6+4.8 = 10.8 \text{ cm}.$$

**Example 4.11 (conditional expectation from a table).** Using the rain/umbrella table of Example 2.14, let $R=1$ for rain. Find $E[U\mid R=1]$.

Given rain, $P(U=1\mid R=1)=0.8$ and $P(U=0\mid R=1)=0.2$. So

$$E[U\mid R=1] = 1(0.8)+0(0.2) = 0.8.$$

Unconditionally, $E[U]=P(U=1)=0.30$. Rain raises the expected umbrella count from 0.30 to 0.80.

**Example 4.12 (total variance, small case).** Two groups. Group 1 (60% of items) has mean 10 and variance 4; Group 2 (40%) has mean 20 and variance 9.

$$E[\operatorname{Var}(X\mid G)] = 0.6(4)+0.4(9) = 2.4+3.6 = 6.$$

$$E[X\mid G] \text{ takes } 10 \text{ with prob } 0.6,\ 20 \text{ with prob } 0.4 \Rightarrow E = 14.$$

$$\operatorname{Var}(E[X\mid G]) = 0.6(10-14)^2+0.4(20-14)^2 = 0.6(16)+0.4(36) = 9.6+14.4 = 24.$$

$$\operatorname{Var}(X) = 6+24 = 30.$$

Direct check: $E[X^2] = 0.6(4+100)+0.4(9+400) = 62.4+163.6 = 226$; then $226-14^2 = 226-196 = 30$. ✓

### 4.6 Covariance

**Covariance** measures whether two variables tend to move together:

$$\operatorname{Cov}(X,Y) = E\left[(X-\mu_X)(Y-\mu_Y)\right] = E[XY]-E[X]E[Y].$$

**How to read the sign.** Look at the product $(X-\mu_X)(Y-\mu_Y)$:

- Both above their means, or both below: product positive.
- One above, one below: product negative.

So a **positive** covariance means the variables rise and fall together; a **negative** covariance means one rises while the other falls.

**Properties:**

1. $\operatorname{Cov}(X,X) = \operatorname{Var}(X)$.
2. $\operatorname{Cov}(X,Y)=\operatorname{Cov}(Y,X)$ (symmetric).
3. $\operatorname{Cov}(aX+b,\,cY+d) = ac\,\operatorname{Cov}(X,Y)$. Shifts do not matter; scales multiply.
4. $\operatorname{Cov}(X,Y)=0$ if $X,Y$ are independent. The converse fails: zero covariance does not imply independence (only *no linear* relationship).
5. Bilinearity: $\operatorname{Cov}(X+Y,Z) = \operatorname{Cov}(X,Z)+\operatorname{Cov}(Y,Z)$.

**Example 4.13 (from a joint table).** Let $X,Y\in\{0,1\}$ with:

| $X \backslash Y$ | 0 | 1 | Marginal $P(X)$ |
|---|---|---|---|
| 0 | 0.3 | 0.1 | 0.4 |
| 1 | 0.1 | 0.5 | 0.6 |
| Marginal $P(Y)$ | 0.4 | 0.6 | 1.0 |

**Step 1 — means.** $E[X] = 0(0.4)+1(0.6)=0.6$. $E[Y]=0(0.4)+1(0.6)=0.6$.

**Step 2 — $E[XY]$.** The product $xy$ is nonzero only when both are 1:

$$E[XY] = 1\cdot P(X=1,Y=1) = 0.5.$$

**Step 3 — covariance.**

$$\operatorname{Cov}(X,Y) = 0.5 - (0.6)(0.6) = 0.5-0.36 = 0.14.$$

Positive: $X$ and $Y$ tend to be 1 together.

**Step 4 — variances.** $E[X^2]=0.6$, so $\operatorname{Var}(X)=0.6-0.36=0.24$. By symmetry $\operatorname{Var}(Y)=0.24$.

### 4.7 Correlation

Covariance has a units problem: if $X$ is in centimetres, $\operatorname{Cov}(X,Y)$ is in centimetre-units of $Y$. Change the units and the number changes. **Correlation** removes the units by dividing by the standard deviations:

$$\rho_{XY} = \operatorname{Corr}(X,Y) = \frac{\operatorname{Cov}(X,Y)}{\sigma_X\,\sigma_Y}, \qquad -1 \le \rho \le 1.$$

**Properties:**

1. $\rho$ is unit-free, so it is comparable across problems.
2. $\rho = 1$: perfect positive linear relationship ($Y = aX+b$ with $a>0$).
3. $\rho = -1$: perfect negative linear relationship.
4. $\rho = 0$: no *linear* relationship. Independence implies $\rho=0$, but not conversely.
5. $\rho$ is unchanged by shifting or by positive scaling: $\rho(aX+b, cY+d)=\rho(X,Y)$ for $a,c>0$.

**Example 4.14 (continuing 4.13).**

$$\rho = \frac{0.14}{\sqrt{0.24}\sqrt{0.24}} = \frac{0.14}{0.24} = \frac{7}{12} \approx 0.583.$$

A moderate positive linear association.

**Covariance vs correlation — the comparison table:**

| | **Covariance** | **Correlation** |
|---|---|---|
| Symbol | $\operatorname{Cov}(X,Y)$ | $\rho_{XY}$ |
| Units | Product of the units of $X$ and $Y$ | None |
| Range | Any real number | $[-1,1]$ |
| Sensitive to scale | Yes | No |
| Measures | Direction of joint movement | Strength and direction of *linear* relation |
| Zero means | No linear co-movement | No linear relation |

**The classic trap.** Correlation measures **linear** association only. The variables $X$ and $Y=X^2$ with $X$ symmetric about 0 have $\rho=0$, yet $Y$ is completely determined by $X$. Also, correlation does not imply causation: ice-cream sales correlate with drowning deaths, but neither causes the other (both follow temperature).

### 4.8 Mean, median, mode and standard deviation of data

The syllabus also asks for these for a *data set* (a sample), not just for a random variable. The formulas are the same idea with equal weights.

**Mean (average).** For data $x_1,\ldots,x_n$:

$$\bar x = \frac{1}{n}\sum_{i=1}^{n} x_i.$$

**Median.** Sort the data. If $n$ is odd, the median is the middle value. If $n$ is even, it is the average of the two middle values. The median is **robust**: extreme values do not move it much.

**Mode.** The most frequent value. A data set can have no mode, one mode, or several. For grouped or continuous data, the mode is the peak of the density.

**Variance of data.** Two versions, and you must know which is which:

$$s^2 = \frac{1}{n-1}\sum_{i=1}^{n}(x_i-\bar x)^2 \quad\text{(sample variance, divisor } n-1),$$

$$\sigma^2 = \frac{1}{n}\sum_{i=1}^{n}(x_i-\bar x)^2 \quad\text{(population variance, divisor } n).$$

**Why $n-1$?** The deviations are measured from $\bar x$, which was itself computed from the data. That makes the deviations slightly too small on average. Dividing by $n-1$ instead of $n$ corrects this bias. This is **Bessel's correction**. Use $n-1$ when the data are a sample used to estimate a population variance; use $n$ when the data are the whole population.

**Example 4.15.** Data: 2, 4, 4, 6, 9.

- Mean: $\bar x = 25/5 = 5$.
- Sorted: 2, 4, 4, 6, 9. Median = 4 (third value).
- Mode = 4 (appears twice).
- Deviations: $-3, -1, -1, 1, 4$; squares: $9, 1, 1, 1, 16$; sum $= 28$.
- Population variance: $28/5 = 5.6$; population sd $=\sqrt{5.6}\approx 2.366$.
- Sample variance: $28/4 = 7$; sample sd $=\sqrt7 \approx 2.646$.

**Mean vs median — when they differ.** For symmetric data they are close. For skewed data they separate:

```
Right-skewed (a long tail to the right):

      █
    █ █ █
  █ █ █ █ █ █          █
  -------------------------
    mode  median  mean
```

In a right-skewed distribution, **mean > median > mode**. In a left-skewed one the order reverses. GATE asks this as a one-line conceptual question.

**Empirical rule (68–95–99.7).** For roughly bell-shaped data:

- about 68% of values lie within $\mu\pm\sigma$,
- about 95% within $\mu\pm2\sigma$,
- about 99.7% within $\mu\pm3\sigma$.

This follows from the normal distribution in Part 5.

### 4.9 Worked examples

**Example 4.16 (basic).** $X$ has the PMF: $P(0)=0.2$, $P(1)=0.5$, $P(2)=0.3$. Find $E[X]$, $\operatorname{Var}(X)$, $\sigma_X$.

$$E[X] = 0(0.2)+1(0.5)+2(0.3) = 0.5+0.6 = 1.1.$$

$$E[X^2] = 0(0.2)+1(0.5)+4(0.3) = 0.5+1.2 = 1.7.$$

$$\operatorname{Var}(X) = 1.7 - 1.21 = 0.49, \qquad \sigma_X = 0.7.$$

**Example 4.17 (intermediate).** $X$ is uniform on $\{1,2,\ldots,n\}$. Show $E[X]=\frac{n+1}{2}$ and $\operatorname{Var}(X)=\frac{n^2-1}{12}$.

$$E[X] = \frac{1}{n}\cdot\frac{n(n+1)}{2} = \frac{n+1}{2}.$$

For the variance, use $\sum_{k=1}^{n}k^2 = \frac{n(n+1)(2n+1)}{6}$:

$$E[X^2] = \frac{1}{n}\cdot\frac{n(n+1)(2n+1)}{6} = \frac{(n+1)(2n+1)}{6}.$$

$$\operatorname{Var}(X) = \frac{(n+1)(2n+1)}{6} - \frac{(n+1)^2}{4} = (n+1)\left[\frac{2n+1}{6}-\frac{n+1}{4}\right].$$

Common denominator 12:

$$= (n+1)\cdot\frac{2(2n+1)-3(n+1)}{12} = (n+1)\cdot\frac{4n+2-3n-3}{12} = \frac{(n+1)(n-1)}{12} = \frac{n^2-1}{12}.$$

For a die, $n=6$: $\operatorname{Var} = 35/12$, matching Example 4.6. ✓

**Example 4.18 [GATE-style].** $X$ and $Y$ are independent with $E[X]=3$, $\operatorname{Var}(X)=4$, $E[Y]=1$, $\operatorname{Var}(Y)=9$. Find $E[2X-3Y+5]$ and $\operatorname{Var}(2X-3Y+5)$.

$$E[2X-3Y+5] = 2(3)-3(1)+5 = 6-3+5 = 8.$$

Independence makes the covariance zero, so variances add with squared coefficients:

$$\operatorname{Var}(2X-3Y+5) = 4\operatorname{Var}(X)+9\operatorname{Var}(Y) = 4(4)+9(9) = 16+81 = 97.$$

**Example 4.19 (tricky).** $X$ and $Y$ have $\operatorname{Var}(X)=4$, $\operatorname{Var}(Y)=9$, $\rho=0.5$. Find $\operatorname{Var}(X+Y)$ and $\operatorname{Var}(X-Y)$.

First get the covariance: $\operatorname{Cov}(X,Y)=\rho\sigma_X\sigma_Y = 0.5\cdot 2\cdot 3 = 3$.

$$\operatorname{Var}(X+Y) = 4+9+2(3) = 19, \qquad \operatorname{Var}(X-Y) = 4+9-2(3) = 7.$$

Note that $\operatorname{Var}(X-Y) \ne \operatorname{Var}(X)-\operatorname{Var}(Y)$; variances never subtract.

### 4.10 Common mistakes

| Mistake | Correction |
|---|---|
| Thinking $E[X]$ must be a possible value | It is an average; 3.5 is fine for a die |
| $E[X^2] = (E[X])^2$ | False. $E[X^2] = \operatorname{Var}(X)+(E[X])^2$ |
| $\operatorname{Var}(aX+b)=a^2\operatorname{Var}(X)+b$ | The $+b$ does not belong; shifts do not change spread |
| $\operatorname{Var}(X-Y)=\operatorname{Var}(X)-\operatorname{Var}(Y)$ | Variances add for independent variables |
| Using independence for $E[X+Y]$ | Linearity needs no independence |
| Using linearity for $\operatorname{Var}(X+Y)$ | Variance *does* need independence (or the covariance term) |
| $\operatorname{Cov}=0$ implies independence | Only the reverse is true |
| $\rho$ outside $[-1,1]$ | An arithmetic error; check the division |
| Dividing by $n$ when a sample variance is wanted | Use $n-1$ for a sample |
| Confusing $\sigma$ and $\sigma^2$ | sd is the square root of variance |

### 4.11 Practice: expectation and variance (Q37–Q46)

**Q37.** A fair die is rolled. Find $E[X]$, $\operatorname{Var}(X)$, and $\sigma_X$.

**Q38.** $X$ takes values 0, 1, 2 with probabilities 0.2, 0.5, 0.3. Find $E[X]$ and $\operatorname{Var}(X)$.

**Q39.** $E[X]=4$ and $E[X^2]=25$. Find $\operatorname{Var}(X)$ and $\sigma_X$.

**Q40.** $E[X]=5$. Find $E[3X-7]$ and $E[X^2]$ if $\operatorname{Var}(X)=6$.

**Q41.** Using the joint table of Example 4.13, find $\operatorname{Cov}(X,Y)$ and $\rho_{XY}$.

**Q42.** $\operatorname{Var}(X)=16$, $\operatorname{Var}(Y)=25$, $\operatorname{Cov}(X,Y)=8$. Find $\rho$ and $\operatorname{Var}(2X+Y)$.

**Q43.** $X$ has mean 10 and variance 9. Find the mean and variance of $Y = 4-2X$.

**Q44.** $X$ and $Y$ are independent with variances 5 and 7. Find $\operatorname{Var}(3X-2Y)$.

**Q45.** Data: 3, 7, 7, 9, 14. Find the mean, median, mode, population variance, and sample standard deviation.

**Q46.** For a right-skewed distribution, state the order of mean, median, and mode.

---
## Part 5 — Probability Distributions

### 5.1 What a distribution is

A **probability distribution** is a complete description of a random variable: every possible value together with its probability. Naming a distribution means saying "this variable follows a known pattern", which immediately gives you its PMF/PDF, mean, variance, and shortcuts.

Why bother? Because a small number of patterns covers a huge range of real situations. Counting successes in repeated trials, counting rare events in time, measuring a random duration, and averaging many observations all follow standard patterns. Learn the patterns and you stop deriving everything from scratch.

**The three questions to ask about any distribution:**

1. Is the variable **discrete** (countable values) or **continuous** (interval)?
2. What is the **support** — the set of allowed values?
3. What are the **parameters** — the few numbers that pin down the shape?

**A note on notation.** "$X \sim \text{Binomial}(n,p)$" is read "$X$ is distributed as Binomial with parameters $n$ and $p$". The symbol $\sim$ means "is distributed as".

### 5.2 Discrete uniform

**Definition.** $X$ takes each of $n$ values with equal probability.

$$p_X(x) = \frac{1}{n}, \quad x \in \{a, a+1, \ldots, b\}, \qquad n = b-a+1.$$

**Intuition.** A fair die. Every face is equally likely. No value is favoured.

**Parameters.** The endpoints $a$ and $b$ (or just $n$).

**Support.** The integers from $a$ to $b$.

**Mean and variance.**

$$E[X] = \frac{a+b}{2}, \qquad \operatorname{Var}(X) = \frac{n^2-1}{12} = \frac{(b-a+1)^2-1}{12}.$$

**Derivation of the mean.** By symmetry, the average of the smallest and largest values is the centre: $\frac{a+b}{2}$. Formally, $\frac1n\sum_{k=a}^{b}k = \frac{a+b}{2}$.

**Derivation of the variance.** Shift to $\{1,\ldots,n\}$ (shifting does not change variance), then use Example 4.17: $\frac{n^2-1}{12}$.

**Properties.** Symmetric. All values equally likely. The CDF is a staircase with equal steps.

**Applications.** Fair dice, random selection of a numbered item, random seeds, uniform random integers in simulation.

**Worked example 5.1.** A fair die: $a=1$, $b=6$, $n=6$.

$$E[X] = \frac{1+6}{2}=3.5, \qquad \operatorname{Var}(X) = \frac{36-1}{12} = \frac{35}{12}\approx 2.917.$$

**How to identify it.** "Each outcome is equally likely" and the outcomes are a finite list of numbers.

### 5.3 Bernoulli

**Definition.** A single trial with exactly two outcomes: success (1) with probability $p$, failure (0) with probability $1-p$.

$$p_X(1)=p, \qquad p_X(0)=1-p, \qquad x\in\{0,1\}.$$

Equivalently, $p_X(x) = p^x(1-p)^{1-x}$ for $x\in\{0,1\}$.

**Intuition.** One coin toss, one yes/no question, one shot at a target. The Bernoulli distribution is the atom from which the binomial is built.

**Parameter.** $p \in [0,1]$, the probability of success.

**Support.** $\{0,1\}$.

**Mean and variance.**

$$E[X] = p, \qquad \operatorname{Var}(X) = p(1-p).$$

**Derivation of the mean.** $E[X] = 1\cdot p + 0\cdot(1-p) = p$.

**Derivation of the variance.** $E[X^2] = 1^2\cdot p + 0^2(1-p) = p$ (because $0^2=0$ and $1^2=1$). So

$$\operatorname{Var}(X) = E[X^2]-(E[X])^2 = p-p^2 = p(1-p).$$

**Properties.** Variance is largest at $p=0.5$ (maximum uncertainty) and zero at $p=0$ or $p=1$ (no uncertainty).

**Applications.** Any yes/no event: a click or no click, a defective or good item, a correct or wrong answer.

**Worked example 5.2.** A biased coin has $P(H)=0.7$. Let $X=1$ for heads.

$$E[X]=0.7, \qquad \operatorname{Var}(X)=0.7\times 0.3 = 0.21, \qquad \sigma = \sqrt{0.21}\approx 0.458.$$

**How to identify it.** Exactly one trial, exactly two outcomes.

### 5.4 Binomial

**Definition.** $X$ = number of successes in $n$ **independent** Bernoulli trials, each with the same success probability $p$.

$$P(X=k) = \binom{n}{k}p^k(1-p)^{n-k}, \qquad k = 0,1,\ldots,n.$$

**Intuition.** Toss a coin $n$ times and count heads. Or inspect $n$ items and count defectives.

**Where the formula comes from.** Take one specific sequence with $k$ successes and $n-k$ failures, for example S S F S F …:

$$P(\text{that exact sequence}) = \underbrace{p\cdot p\cdots p}_{k}\cdot\underbrace{(1-p)\cdots(1-p)}_{n-k} = p^k(1-p)^{n-k}.$$

Independence lets us multiply. Every sequence with $k$ successes has the same probability. How many such sequences are there? Choose which $k$ of the $n$ positions hold successes: $\binom{n}{k}$. Add the probabilities of these disjoint sequences:

$$P(X=k) = \binom{n}{k}p^k(1-p)^{n-k}. \qquad\blacksquare$$

**Parameters.** $n$ (number of trials, a positive integer) and $p$ (success probability).

**Support.** $\{0,1,\ldots,n\}$.

**Mean and variance.**

$$E[X]=np, \qquad \operatorname{Var}(X)=np(1-p).$$

**Derivation of the mean (indicator method).** Write $X=X_1+\cdots+X_n$ where $X_i$ is the Bernoulli indicator of success on trial $i$. Then $E[X_i]=p$, so by linearity

$$E[X] = \sum_{i=1}^{n}E[X_i] = np.$$

**Derivation of the variance.** The trials are independent, so variances add:

$$\operatorname{Var}(X) = \sum_{i=1}^{n}\operatorname{Var}(X_i) = n\,p(1-p).$$

**Properties.**

1. Symmetry: if $p=0.5$, the PMF is symmetric about $n/2$.
2. Sum of independent binomials with the same $p$: if $X\sim\text{Bin}(n_1,p)$ and $Y\sim\text{Bin}(n_2,p)$ are independent, then $X+Y\sim\text{Bin}(n_1+n_2,p)$.
3. The probabilities sum to 1 by the binomial theorem: $\sum_k \binom{n}{k}p^k(1-p)^{n-k} = (p+(1-p))^n = 1$.

**Applications.** Number of defective items in a batch, number of correct guesses, number of patients who recover, number of clicks on an ad.

**Worked example 5.3.** $X\sim\text{Bin}(10, 0.3)$. Find $P(X=2)$, $E[X]$, $\operatorname{Var}(X)$.

$$P(X=2) = \binom{10}{2}(0.3)^2(0.7)^8 = 45 \times 0.09 \times 0.05764801.$$

Compute step by step: $45\times 0.09 = 4.05$; then $4.05\times 0.05764801 = 0.23347$.

$$P(X=2)\approx 0.2335.$$

$$E[X] = 10(0.3)=3, \qquad \operatorname{Var}(X)=10(0.3)(0.7)=2.1.$$

**Worked example 5.4 (at least one).** $X\sim\text{Bin}(5,0.2)$. Find $P(X\ge 1)$.

$$P(X\ge1) = 1-P(X=0) = 1-\binom50(0.2)^0(0.8)^5 = 1-0.32768 = 0.67232.$$

**Worked example 5.5 (cumulative).** $X\sim\text{Bin}(5,0.5)$. Find $P(X\ge3)$.

$$P(X=3)=\binom53/32 = 10/32,\quad P(X=4)=5/32,\quad P(X=5)=1/32.$$

$$P(X\ge3) = \frac{10+5+1}{32} = \frac{16}{32} = 0.5.$$

Symmetric check: with $p=0.5$ and $n=5$, $P(X\ge3)=P(X\le2)$ by symmetry, and both must sum to 1, so each is 0.5. ✓

**How to identify it.** Fixed number of trials, two outcomes per trial, constant $p$, independent trials, counting successes.

**Trap.** "At most 2" means $k=0,1,2$; "at least 2" means $k=2,\ldots,n$. Read the boundary word carefully — it changes the answer.

### 5.5 Poisson

**Definition.** $X$ counts the number of events in a fixed interval of time, length, or space, when events occur independently at a constant average rate.

$$P(X=k) = \frac{e^{-\lambda}\lambda^k}{k!}, \qquad k=0,1,2,\ldots$$

**Intuition.** Count the calls arriving at a help desk in one hour. The average is $\lambda$ calls per hour, but any particular hour may have more or fewer. The Poisson distribution describes that variability.

**Where the formula comes from (sketch).** Split the hour into $n$ tiny slices. Each slice either contains an event (probability $p=\lambda/n$) or not, independently — that is binomial. Let $n\to\infty$:

$$P(X=k) = \lim_{n\to\infty}\binom{n}{k}\left(\frac{\lambda}{n}\right)^k\left(1-\frac{\lambda}{n}\right)^{n-k} = \frac{\lambda^k}{k!}\lim_{n\to\infty}\left(1-\frac{\lambda}{n}\right)^{n} = \frac{e^{-\lambda}\lambda^k}{k!}.$$

The limit $\left(1-\frac{\lambda}{n}\right)^n\to e^{-\lambda}$ is the standard definition of $e$. This is why Poisson is the "rare event" limit of the binomial.

**Parameter.** $\lambda>0$, the average number of events per interval. It is dimensionless in the sense that it must match the interval: if the rate is 3 per hour, then for 2 hours use $\lambda=6$.

**Support.** $\{0,1,2,\ldots\}$ — unbounded.

**Mean and variance.**

$$E[X]=\lambda, \qquad \operatorname{Var}(X)=\lambda.$$

**Derivation of the mean.**

$$E[X] = \sum_{k=0}^{\infty} k\frac{e^{-\lambda}\lambda^k}{k!} = e^{-\lambda}\sum_{k=1}^{\infty}\frac{\lambda^k}{(k-1)!}.$$

Let $j=k-1$:

$$= e^{-\lambda}\lambda\sum_{j=0}^{\infty}\frac{\lambda^j}{j!} = e^{-\lambda}\lambda e^{\lambda} = \lambda.$$

**Derivation of the variance.** Similarly, $E[X(X-1)]=\lambda^2$, so $E[X^2]=\lambda^2+\lambda$ and $\operatorname{Var}=\lambda^2+\lambda-\lambda^2=\lambda$.

**Properties.**

1. **Mean equals variance.** This is the signature of the Poisson distribution, and a favourite exam fact.
2. Additivity: if $X\sim\text{Pois}(\lambda_1)$ and $Y\sim\text{Pois}(\lambda_2)$ are independent, then $X+Y\sim\text{Pois}(\lambda_1+\lambda_2)$.
3. **Poisson approximation to binomial:** if $n$ is large and $p$ is small with $np=\lambda$ moderate, then $\text{Bin}(n,p)\approx\text{Pois}(\lambda)$. Rule of thumb: $n\ge 20$ and $p\le 0.05$.

**Applications.** Calls per hour, radioactive decays, typos per page, accidents per day, arrivals at a queue.

**Worked example 5.6.** Calls arrive at an average of 3 per hour. Find $P(X=2)$ in a given hour.

$$P(X=2) = \frac{e^{-3}3^2}{2!} = \frac{0.049787\times 9}{2} = \frac{0.448083}{2} \approx 0.2240.$$

**Worked example 5.7.** With $\lambda=2$, find $P(X\le1)$.

$$P(X=0)=e^{-2}=0.1353, \qquad P(X=1)=e^{-2}\cdot 2 = 0.2707.$$

$$P(X\le1) = 0.1353+0.2707 = 0.4060.$$

**Worked example 5.8 (approximation).** A book has 1000 pages with 2 misprints on average. Find the probability that a page has no misprint.

Model: $\lambda=2$ per page. $P(X=0)=e^{-2}=0.1353$.

If instead you modelled each of 1000 characters with $p=0.002$: $\text{Bin}(1000,0.002)$ gives $(0.998)^{1000}\approx 0.1351$. Nearly identical — this is the approximation at work.

**How to identify it.** Counting events in a fixed interval, a known average rate, no fixed upper limit on the count, events independent.

**Trap.** Do not use Poisson when the number of trials is fixed and known — that is binomial. Also, always rescale $\lambda$ to the interval in the question.

### 5.6 Continuous uniform

**Definition.** $X$ is equally likely to fall anywhere in $[a,b]$.

$$f(x) = \frac{1}{b-a}, \quad a\le x\le b, \qquad f(x)=0 \text{ otherwise}.$$

**Intuition.** A bus arrives at a uniformly random time in a 30-minute window. The density is a flat rectangle, so probability is proportional to length.

**Parameters.** $a<b$.

**Support.** $[a,b]$.

**Mean and variance.**

$$E[X] = \frac{a+b}{2}, \qquad \operatorname{Var}(X) = \frac{(b-a)^2}{12}.$$

**Derivation of the mean.**

$$E[X] = \int_a^b x\cdot\frac{1}{b-a}\,dx = \frac{1}{b-a}\left[\frac{x^2}{2}\right]_a^b = \frac{b^2-a^2}{2(b-a)} = \frac{(b-a)(b+a)}{2(b-a)} = \frac{a+b}{2}.$$

**Derivation of the variance.** Shift to $[0,L]$ with $L=b-a$. Then

$$E[X^2] = \int_0^L \frac{x^2}{L}dx = \frac{L^2}{3}, \qquad \operatorname{Var} = \frac{L^2}{3}-\left(\frac{L}{2}\right)^2 = \frac{L^2}{3}-\frac{L^2}{4} = \frac{L^2}{12}.$$

**CDF.**

$$F(x) = \frac{x-a}{b-a}, \quad a\le x\le b.$$

**Properties.** Probability of an interval depends only on its length: $P(c<X<d)=\frac{d-c}{b-a}$. The PDF can exceed 1 when $b-a<1$.

**Applications.** Random number generators, rounding errors, random arrival times.

**Worked example 5.9.** $X\sim U(2,6)$. Find $P(3<X<5)$ and $P(X>4.5)$.

$$P(3<X<5) = \frac{5-3}{6-2} = \frac{2}{4} = 0.5.$$

$$P(X>4.5) = \frac{6-4.5}{4} = \frac{1.5}{4} = 0.375.$$

Mean $=4$, variance $=16/12 = 1.3333$.

**How to identify it.** "Equally likely anywhere in an interval", or a flat density.

### 5.7 Exponential

**Definition.** $X$ is the waiting time until the next event in a Poisson process with rate $\lambda$.

$$f(x) = \lambda e^{-\lambda x}, \quad x\ge 0, \qquad f(x)=0 \text{ for } x<0.$$

**Intuition.** If calls arrive at 3 per hour on average, how long until the next call? Usually short, occasionally long. The density is highest at 0 and decays.

```
f(x)
 |
 |*
 | *
 |  *
 |   * *
 |      * * *
 +-------------- x
```

**Parameter.** $\lambda>0$, the rate (events per unit time). Note: $\lambda$ is a rate, not a mean.

**Support.** $[0,\infty)$.

**Mean and variance.**

$$E[X] = \frac{1}{\lambda}, \qquad \operatorname{Var}(X) = \frac{1}{\lambda^2}, \qquad \sigma_X = \frac{1}{\lambda}.$$

**Derivation of the mean.** Integrate by parts:

$$E[X] = \int_0^\infty x\lambda e^{-\lambda x}dx.$$

Let $u=x$, $dv=\lambda e^{-\lambda x}dx$, so $du=dx$ and $v=-e^{-\lambda x}$:

$$= \left[-xe^{-\lambda x}\right]_0^\infty + \int_0^\infty e^{-\lambda x}dx = 0 + \left[-\frac{e^{-\lambda x}}{\lambda}\right]_0^\infty = \frac{1}{\lambda}.$$

**CDF.**

$$F(x) = 1-e^{-\lambda x}, \quad x\ge0.$$

**Survival function** (probability of waiting longer than $x$):

$$P(X>x) = 1-F(x) = e^{-\lambda x}.$$

**Memorylessness.** For $s,t\ge0$:

$$P(X>s+t \mid X>s) = P(X>t).$$

*Proof:* $\dfrac{P(X>s+t)}{P(X>s)} = \dfrac{e^{-\lambda(s+t)}}{e^{-\lambda s}} = e^{-\lambda t}$. ✓

Meaning: having already waited $s$ minutes tells you nothing about how much longer you must wait. This property is unique to the exponential among continuous distributions, and it is a favourite conceptual question.

**Applications.** Time between arrivals, lifetime of a component with constant failure rate, duration of a phone call.

**Worked example 5.10.** Calls arrive at $\lambda=0.5$ per minute. Find the probability of waiting more than 3 minutes.

$$P(X>3) = e^{-0.5\times3} = e^{-1.5} \approx 0.2231.$$

Mean waiting time $=1/0.5 = 2$ minutes; variance $=1/0.25 = 4$.

**How to identify it.** Waiting time between events, constant rate, memoryless.

**Trap.** Do not confuse $\lambda$ with the mean. Mean $=1/\lambda$. If a question says "mean lifetime is 5 years", then $\lambda=0.2$ per year.

### 5.8 Normal

**Definition.** The **normal** (Gaussian) distribution is the symmetric bell curve.

$$f(x) = \frac{1}{\sigma\sqrt{2\pi}}\exp\left(-\frac{(x-\mu)^2}{2\sigma^2}\right), \quad -\infty<x<\infty.$$

**Intuition.** Heights of people, measurement errors, and sums of many small random effects all cluster around a centre with symmetric spread. The bell shape is what "random noise added together" looks like.

**Parameters.** $\mu$ (centre) and $\sigma>0$ (spread).

**Support.** $(-\infty,\infty)$.

**Mean and variance.**

$$E[X]=\mu, \qquad \operatorname{Var}(X)=\sigma^2.$$

**Properties.**

1. Symmetric about $\mu$: $f(\mu-x)=f(\mu+x)$, so $P(X<\mu)=P(X>\mu)=0.5$.
2. The mean, median, and mode all equal $\mu$.
3. The curve has inflection points at $\mu\pm\sigma$.
4. **68–95–99.7 rule:** $P(\mu-\sigma<X<\mu+\sigma)\approx0.6827$, $P(\mu-2\sigma<X<\mu+2\sigma)\approx0.9545$, $P(\mu-3\sigma<X<\mu+3\sigma)\approx0.9973$.
5. **Linear transformation:** if $X\sim N(\mu,\sigma^2)$ then $aX+b\sim N(a\mu+b, a^2\sigma^2)$.
6. **Sums:** if $X,Y$ are independent normal, $X+Y$ is normal with mean $\mu_X+\mu_Y$ and variance $\sigma_X^2+\sigma_Y^2$.

**Applications.** Measurement error, test scores, heights, and — through the Central Limit Theorem — sample means.

**Worked example 5.11.** Scores are $N(70,100)$, so $\mu=70$, $\sigma=10$. Find $P(X>85)$.

Standardise:

$$z = \frac{85-70}{10} = 1.5.$$

From the table, $\Phi(1.5)=0.9332$, so

$$P(X>85) = 1-0.9332 = 0.0668.$$

About 6.7% of students score above 85.

**How to identify it.** Symmetric bell shape, or a sum/average of many independent effects, or the problem states "normally distributed".

### 5.9 Standard normal and the z-table

The **standard normal** distribution is the normal with $\mu=0$ and $\sigma=1$, written $Z\sim N(0,1)$. Its CDF is denoted $\Phi(z)$:

$$\Phi(z) = P(Z\le z).$$

**Standardization** converts any normal to the standard normal:

$$Z = \frac{X-\mu}{\sigma}.$$

*Why it works:* $Z$ has mean $\frac{\mu-\mu}{\sigma}=0$ and variance $\frac{\sigma^2}{\sigma^2}=1$, and a linear transform of a normal is normal.

Then

$$P(X\le x) = P\left(Z\le \frac{x-\mu}{\sigma}\right) = \Phi\left(\frac{x-\mu}{\sigma}\right).$$

**Using the table.** The table gives $\Phi(z)$ for $z\ge0$. For negative $z$, use symmetry:

$$\Phi(-z) = 1-\Phi(z).$$

**Table of $\Phi(z)$ (selected values):**

| $z$ | 0.00 | 0.50 | 1.00 | 1.28 | 1.50 | 1.645 | 1.96 | 2.00 | 2.33 | 2.58 | 3.00 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| $\Phi(z)$ | 0.5000 | 0.6915 | 0.8413 | 0.8997 | 0.9332 | 0.9500 | 0.9750 | 0.9772 | 0.9901 | 0.9951 | 0.9987 |

**The four numbers to memorise:**

| Confidence level | $z$ value | $\Phi(z)$ |
|---|---|---|
| 90% | 1.645 | 0.95 |
| 95% | 1.96 | 0.975 |
| 99% | 2.576 | 0.995 |

These reappear in confidence intervals in Part 7.

**Worked example 5.12.** $Z\sim N(0,1)$. Find $P(-1<Z<1)$.

$$P(-1<Z<1) = \Phi(1)-\Phi(-1) = \Phi(1)-[1-\Phi(1)] = 2\Phi(1)-1 = 2(0.8413)-1 = 0.6826.$$

This is the 68% in the 68–95–99.7 rule.

**Worked example 5.13.** $X\sim N(50, 25)$ (so $\sigma=5$). Find $P(45<X<60)$.

$$z_1 = \frac{45-50}{5} = -1, \qquad z_2 = \frac{60-50}{5} = 2.$$

$$P = \Phi(2)-\Phi(-1) = 0.9772-(1-0.8413) = 0.9772-0.1587 = 0.8185.$$

**Worked example 5.14 (inverse).** $X\sim N(100, 225)$, $\sigma=15$. Find the value exceeded by only 5% of the distribution.

We need $x$ with $P(X>x)=0.05$, i.e. $\Phi(z)=0.95$, so $z=1.645$.

$$x = \mu+z\sigma = 100+1.645(15) = 100+24.675 = 124.675.$$

### 5.10 Student's t-distribution

**Definition.** If $Z\sim N(0,1)$ and $V\sim\chi^2_\nu$ are independent, then

$$T = \frac{Z}{\sqrt{V/\nu}}$$

follows a **t-distribution with $\nu$ degrees of freedom** (written $t_\nu$).

**Why it exists.** In practice $\sigma$ (the population standard deviation) is unknown; we only have the sample standard deviation $s$. Replacing $\sigma$ by $s$ adds extra uncertainty, and the t-distribution accounts for it. It is the correct distribution for a standardized sample mean when $\sigma$ is estimated.

**Intuition.** A bell curve that is slightly lower in the middle and fatter in the tails than the normal. The fatter tails mean "be more cautious when the sample is small".

**Parameter.** $\nu$ = degrees of freedom, usually $n-1$ for a one-sample problem.

**Support.** $(-\infty,\infty)$.

**Mean and variance.**

$$E[T]=0 \ (\nu>1), \qquad \operatorname{Var}(T)=\frac{\nu}{\nu-2} \ (\nu>2).$$

**Properties.**

1. Symmetric about 0, like the normal.
2. Heavier tails than the normal.
3. As $\nu\to\infty$, $t_\nu\to N(0,1)$. In practice, for $\nu>30$ the two are nearly identical.
4. For $\nu=1$ it is the Cauchy distribution, whose mean does not exist.

```
        normal
          /\
         /  \        t (small df): lower peak,
        /    \       fatter tails
   ____/      \____
  t:  /        \
  ___/          \___
```

**Applications.** Small-sample confidence intervals and tests for a mean when $\sigma$ is unknown; comparing two means.

**Critical values (two-tailed 5%, i.e. $\alpha/2=0.025$ in each tail):**

| df | 1 | 2 | 3 | 5 | 9 | 10 | 15 | 20 | 30 | $\infty$ |
|---|---|---|---|---|---|---|---|---|---|---|
| $t_{0.025}$ | 12.706 | 4.303 | 3.182 | 2.571 | 2.262 | 2.228 | 2.131 | 2.086 | 2.042 | 1.960 |

**One-tailed 5% values:**

| df | 1 | 2 | 3 | 5 | 9 | 10 | 15 | 20 | 30 | $\infty$ |
|---|---|---|---|---|---|---|---|---|---|---|
| $t_{0.05}$ | 6.314 | 2.920 | 2.353 | 2.015 | 1.833 | 1.812 | 1.753 | 1.725 | 1.697 | 1.645 |

**Worked example 5.15.** A sample of $n=10$ has $\bar x = 12$, $s=3$. Test $H_0:\mu=10$ at $\alpha=0.05$ (two-tailed).

$$t = \frac{\bar x-\mu_0}{s/\sqrt n} = \frac{12-10}{3/\sqrt{10}} = \frac{2}{0.9487} \approx 2.108.$$

Degrees of freedom $=n-1=9$. Critical value $t_{0.025,9}=2.262$. Since $2.108<2.262$, we **fail to reject** $H_0$. (Part 7 explains the decision logic.)

**How to identify it.** Small sample, population standard deviation unknown, testing or estimating a mean.

### 5.11 Chi-squared distribution

**Definition.** If $Z_1,\ldots,Z_\nu$ are independent standard normal variables, then

$$\chi^2 = Z_1^2+Z_2^2+\cdots+Z_\nu^2$$

follows a **chi-squared distribution with $\nu$ degrees of freedom**.

**Intuition.** Add up squared standardized deviations. Each squared deviation is a non-negative contribution; the sum is therefore non-negative and right-skewed. It measures "how much total deviation from expectation".

**Parameter.** $\nu$ = degrees of freedom.

**Support.** $[0,\infty)$.

**Mean and variance.**

$$E[\chi^2]=\nu, \qquad \operatorname{Var}(\chi^2)=2\nu.$$

*Derivation of the mean:* each $Z_i^2$ has mean 1 (since $\operatorname{Var}(Z_i)=E[Z_i^2]=1$), and means add.

*Derivation of the variance:* $\operatorname{Var}(Z_i^2)=2$ for a standard normal, and variances add for independent terms.

**Properties.**

1. Right-skewed; approaches a normal shape as $\nu$ grows.
2. Additivity: independent chi-squareds add, with degrees of freedom adding.
3. If $S^2$ is the sample variance from a normal sample of size $n$, then $\dfrac{(n-1)S^2}{\sigma^2}\sim\chi^2_{n-1}$.
4. The square of a standard normal is $\chi^2_1$.

**Applications.** Goodness-of-fit tests, tests of independence in contingency tables, variance tests, and the denominator of the t-statistic.

**Critical values (upper tail 5%):**

| df | 1 | 2 | 3 | 4 | 5 | 6 | 8 | 10 |
|---|---|---|---|---|---|---|---|---|
| $\chi^2_{0.05,\nu}$ | 3.841 | 5.991 | 7.815 | 9.488 | 11.070 | 12.592 | 15.507 | 18.307 |

**Worked example 5.16.** A die is rolled 120 times. Expected count per face is 20. Observed counts: 18, 22, 20, 20, 20, 20. Compute the chi-squared statistic.

$$\chi^2 = \sum \frac{(O_i-E_i)^2}{E_i} = \frac{(18-20)^2}{20}+\frac{(22-20)^2}{20}+0+0+0+0 = \frac{4}{20}+\frac{4}{20} = 0.4.$$

Degrees of freedom $=6-1=5$. Critical value $11.070$. Since $0.4<11.070$, the data are consistent with a fair die.

**How to identify it.** Counts in categories, comparing observed with expected frequencies.

### 5.12 Choosing the right distribution

Use this decision flow. It covers every distribution in the syllabus.

```mermaid
flowchart TD
    A[What are you counting or measuring?] --> B{Discrete or continuous?}
    B -- Discrete --> C{Fixed number of trials n?}
    C -- Yes --> D{Two outcomes per trial?}
    D -- Yes --> E[Binomial n, p]
    D -- No, more than two categories --> F[Multinomial - not in syllabus]
    C -- No --> G{Counting events in an interval?}
    G -- Yes --> H[Poisson lambda]
    G -- No --> I[Discrete uniform if all values equally likely]
    B -- Continuous --> J{Waiting time between events?}
    J -- Yes --> K[Exponential lambda]
    J -- No --> L{Equally likely over an interval?}
    L -- Yes --> M[Continuous uniform a, b]
    L -- No --> N{Symmetric bell shape?}
    N -- Yes --> O{Is sigma known?}
    O -- Yes --> P[Normal]
    O -- No, small sample --> Q[t-distribution]
    N -- No, sum of squared normals --> R[Chi-squared]
```

**Quick comparison of the discrete distributions:**

| Feature | Discrete uniform | Bernoulli | Binomial | Poisson |
|---|---|---|---|---|
| Counts | A value from a list | One success/failure | Successes in $n$ trials | Events in an interval |
| Parameters | $a,b$ | $p$ | $n,p$ | $\lambda$ |
| Support | $\{a,\ldots,b\}$ | $\{0,1\}$ | $\{0,\ldots,n\}$ | $\{0,1,2,\ldots\}$ |
| Mean | $(a+b)/2$ | $p$ | $np$ | $\lambda$ |
| Variance | $(n^2-1)/12$ | $p(1-p)$ | $np(1-p)$ | $\lambda$ |
| Upper bound | $b$ | 1 | $n$ | none |

**Quick comparison of the continuous distributions:**

| Feature | Uniform | Exponential | Normal | $t$ | $\chi^2$ |
|---|---|---|---|---|---|
| Shape | Flat | Decaying | Bell | Bell, fat tails | Right-skewed |
| Support | $[a,b]$ | $[0,\infty)$ | $(-\infty,\infty)$ | $(-\infty,\infty)$ | $[0,\infty)$ |
| Parameters | $a,b$ | $\lambda$ | $\mu,\sigma$ | $\nu$ | $\nu$ |
| Mean | $(a+b)/2$ | $1/\lambda$ | $\mu$ | 0 | $\nu$ |
| Variance | $(b-a)^2/12$ | $1/\lambda^2$ | $\sigma^2$ | $\nu/(\nu-2)$ | $2\nu$ |
| Symmetric | Yes | No | Yes | Yes | No |

**Binomial vs Poisson — the decision.** Binomial needs a *known, finite* number of trials. Poisson needs only a *rate* over an interval. "20 coin tosses" is binomial. "Calls in an hour" is Poisson. If $n$ is large and $p$ is tiny, binomial can be approximated by Poisson with $\lambda=np$.

**Normal vs t — the decision.** Both are bell-shaped. Use $t$ when $\sigma$ is unknown and the sample is small. Use normal when $\sigma$ is known, or when $n$ is large (then $s\approx\sigma$ and $t\approx z$).

### 5.13 Practice: distributions (Q47–Q56)

**Q47.** $X\sim\text{Bin}(10,0.3)$. Find $P(X=2)$ and $P(X\le 1)$.

**Q48.** $X\sim\text{Bin}(5,0.2)$. Find $P(X\ge1)$ and $E[X]$.

**Q49.** $X\sim\text{Pois}(3)$. Find $P(X=2)$ and $P(X=0)$.

**Q50.** $X\sim\text{Pois}(2)$. Find $P(X\le1)$ and $\operatorname{Var}(X)$.

**Q51.** $X\sim\text{Exp}(0.5)$. Find $P(X>3)$, the mean, and the variance.

**Q52.** $X\sim N(70,100)$. Find $P(X<80)$ and $P(60<X<80)$.

**Q53.** $Z\sim N(0,1)$. Find $P(-1<Z<1)$ and $P(Z>1.96)$.

**Q54.** $X\sim U(0,10)$. Find $P(2<X<7)$, $E[X]$, and $\operatorname{Var}(X)$.

**Q55.** A die is rolled 60 times. Expected counts are 10 each. Observed: 12, 8, 10, 10, 9, 11. Compute the chi-squared statistic and the degrees of freedom.

**Q56.** Identify the most suitable distribution for each: (a) number of heads in 20 tosses of a biased coin; (b) time until the next bus when buses arrive at 4 per hour on average; (c) number of typos on a page with an average of 1.5; (d) a randomly chosen point in $[0,1]$; (e) the average of 40 independent observations with unknown $\sigma$.

---
## Part 6 — The Central Limit Theorem

### 6.1 Sampling distributions

Suppose you want the average height of all 1 million students in a state. You cannot measure everyone, so you take a sample of 100, compute the average, and use it as your estimate.

Now imagine repeating this: take a different sample of 100, compute another average. A third sample, a third average. These averages differ from each other. So the sample mean $\bar X$ is itself a **random variable** — it has a distribution.

**Definitions.**

- **Population:** the entire collection of units you care about.
- **Sample:** the subset you actually observe.
- **Sampling distribution:** the probability distribution of a statistic (such as $\bar X$) over all possible samples of a given size.

**Why this matters.** To say how accurate an estimate is, you need to know how much $\bar X$ varies. That is exactly the sampling distribution. Every confidence interval and every test in Part 7 is built on it.

**Key facts about the sample mean.** For independent observations $X_1,\ldots,X_n$ from a population with mean $\mu$ and variance $\sigma^2$:

$$E[\bar X] = \mu, \qquad \operatorname{Var}(\bar X) = \frac{\sigma^2}{n}, \qquad \text{standard error} = \frac{\sigma}{\sqrt n}.$$

*Derivation of the mean:* $\bar X = \frac1n\sum X_i$, so $E[\bar X]=\frac1n\sum E[X_i]=\frac1n(n\mu)=\mu$.

*Derivation of the variance:* independence gives $\operatorname{Var}(\bar X)=\frac{1}{n^2}\sum\operatorname{Var}(X_i)=\frac{n\sigma^2}{n^2}=\frac{\sigma^2}{n}$.

The **standard error** (SE) is the standard deviation of a statistic. It measures the typical distance between the estimate and the truth. Note the $\sqrt n$: to halve the error you need four times the data.

### 6.2 The theorem

**Statement.** Let $X_1,\ldots,X_n$ be independent and identically distributed (i.i.d.) random variables with mean $\mu$ and finite variance $\sigma^2$. Then, as $n\to\infty$, the standardized sample mean converges in distribution to the standard normal:

$$\frac{\bar X-\mu}{\sigma/\sqrt n} \xrightarrow{d} N(0,1).$$

Equivalently, for large $n$:

$$\bar X \approx N\left(\mu, \frac{\sigma^2}{n}\right), \qquad \sum_{i=1}^{n}X_i \approx N(n\mu, n\sigma^2).$$

**In plain words.** Add up many independent random quantities, and the total (or the average) looks like a bell curve — *whatever* the original distribution was.

**Why this is surprising and useful.** The original population can be uniform, skewed, bimodal, or discrete. The average still becomes normal. So one table (the standard normal table) handles an enormous range of problems.

**Assumptions.**

1. **Independence** (or at least weak dependence). This is the crucial one.
2. **Identically distributed** — usually assumed; a more general version allows different distributions with a condition on the variances.
3. **Finite variance.** Heavy-tailed distributions with infinite variance break the theorem.
4. **Large enough $n$.** "Large" depends on the skew: $n\ge30$ is the usual rule of thumb, but a very skewed population may need $n\ge100$ or more. If the population is already normal, the theorem holds exactly for every $n$.

**Visual intuition.** Start with a very non-normal population (say, a die roll, which is flat). Average 1 roll: flat. Average 2 rolls: triangular. Average 5 rolls: bell-shaped. Average 30 rolls: indistinguishable from a bell.

```
n = 1        n = 2         n = 5          n = 30
____         /\            .-.            .-.
|  |        /  \          /   \          /   \
|  |       /    \        /     \        /     \
+--+      +------+      +-------+      +-------+
flat      triangular    rounded        normal
```

**The standard error in words.** With $n$ observations, the sample mean typically sits about $\sigma/\sqrt n$ away from the true mean. This is why bigger samples give better estimates — but with diminishing returns.

### 6.3 Standardization

To use the normal table, convert to a $z$-score:

$$z = \frac{\bar x - \mu}{\sigma/\sqrt n}.$$

**Meaning of the $z$-score.** "How many standard errors is my sample mean away from the claimed mean?" This single number drives every test in Part 7.

**The four-step CLT procedure.** Use this every time:

1. Identify $\mu$, $\sigma$, and $n$.
2. Compute the standard error $\sigma/\sqrt n$.
3. Convert the boundary to a $z$-score.
4. Read the probability from the normal table.

### 6.4 Worked examples

**Example 6.1 (basic).** A population has $\mu=50$, $\sigma=10$. A sample of $n=25$ is taken. Find the mean and standard error of $\bar X$.

$$E[\bar X]=50, \qquad SE = \frac{10}{\sqrt{25}} = \frac{10}{5} = 2.$$

**Example 6.2 (probability).** Continuing Example 6.1, find $P(\bar X>52)$.

$$z = \frac{52-50}{2} = 1.$$

$$P(\bar X>52) = P(Z>1) = 1-\Phi(1) = 1-0.8413 = 0.1587.$$

**Example 6.3 (an interval).** Same population, $n=25$. Find $P(48<\bar X<52)$.

$$z = \frac{48-50}{2}=-1, \qquad z=\frac{52-50}{2}=1.$$

$$P = \Phi(1)-\Phi(-1) = 0.8413-0.1587 = 0.6826.$$

**Example 6.4 (effect of sample size).** Same population, but $n=100$. Find $P(\bar X>52)$.

$$SE = \frac{10}{10}=1, \qquad z=\frac{52-50}{1}=2, \qquad P(Z>2)=0.0228.$$

Compare with Example 6.2: 0.1587 at $n=25$ versus 0.0228 at $n=100$. A larger sample makes a 2-unit deviation much less likely. This is the CLT in action.

**Example 6.5 (sum, not mean).** A die is rolled 100 times. Find the approximate probability that the total exceeds 370.

For one roll: $\mu=3.5$, $\sigma^2=35/12\approx2.9167$, so $\sigma\approx1.7078$.

For the sum $S$ of 100 rolls: $E[S]=350$, $\operatorname{Var}(S)=100(2.9167)=291.67$, so $SD(S)=\sqrt{291.67}\approx17.078$.

$$z = \frac{370-350}{17.078} = \frac{20}{17.078}\approx 1.171.$$

$$P(S>370)\approx P(Z>1.171)\approx 1-0.8790 = 0.121.$$

(Using $\Phi(1.17)\approx0.8790$.) About 12%.

**Example 6.6 [GATE-style].** A population is strongly right-skewed with mean 40 and standard deviation 12. A sample of 64 is taken. Find $P(\bar X<43)$.

The CLT applies because $n=64$ is large, even though the population is skewed.

$$SE = \frac{12}{8}=1.5, \qquad z=\frac{43-40}{1.5}=2.$$

$$P(\bar X<43)=\Phi(2)=0.9772.$$

### 6.5 Misconceptions

| Misconception | Truth |
|---|---|
| "The data become normal as $n$ grows" | The **sample mean** becomes normal, not the individual data |
| "CLT needs a normal population" | It works for any population with finite variance |
| "CLT needs $n\ge30$ always" | 30 is a rough guide; heavy skew needs more, a normal population needs none |
| "The sample mean equals the population mean" | It is *close*, with error about $\sigma/\sqrt n$ |
| "Larger samples make individual values more typical" | They make the *average* more predictable |
| "CLT applies to any statistic" | It applies to sums and means; other statistics need their own theory |
| "The standard error is $\sigma$" | It is $\sigma/\sqrt n$ |
| "Doubling $n$ halves the error" | It divides the error by $\sqrt2$; you need $4n$ to halve it |

### 6.6 Practice: CLT (Q57–Q58)

**Q57.** A population has $\mu=50$, $\sigma=10$. A sample of 25 is taken. Find the standard error of $\bar X$ and $P(\bar X>52)$.

**Q58.** A population has $\mu=200$, $\sigma=40$. A sample of 64 is taken. Find $P(\bar X<210)$ and $P(190<\bar X<210)$.

---

## Part 7 — Statistical Inference

### 7.1 Population, sample, parameter, statistic

Statistical inference means using a sample to say something about a population. Four words organise the whole subject.

| Word | Meaning | Symbol | Example |
|---|---|---|---|
| **Population** | All units of interest | — | All 1 million students |
| **Sample** | The observed subset | $n$ = size | 100 students |
| **Parameter** | A number describing the population (unknown, fixed) | $\mu,\sigma,p$ | True mean height |
| **Statistic** | A number computed from the sample (known, random) | $\bar x, s, \hat p$ | Sample mean height |

**The core idea.** The parameter is fixed but unknown. The statistic is known but random (it changes with the sample). Inference reasons *backwards* from the statistic to the parameter.

```
   Population (unknown mu)
        |
        | random sampling
        v
   Sample (known x-bar)
        |
        | inference (CI or test)
        v
   Conclusion about mu
```

**Sampling variability.** Different samples give different statistics. This is not an error in your work — it is inherent. Inference quantifies it.

### 7.2 Point estimation

A **point estimate** is a single number used as a guess for a parameter.

| Parameter | Point estimate | Formula |
|---|---|---|
| Population mean $\mu$ | Sample mean $\bar x$ | $\frac1n\sum x_i$ |
| Population variance $\sigma^2$ | Sample variance $s^2$ | $\frac{1}{n-1}\sum(x_i-\bar x)^2$ |
| Population proportion $p$ | Sample proportion $\hat p$ | $x/n$ |

**Desirable properties of an estimator.**

- **Unbiased:** its average over all samples equals the parameter. $E[\bar X]=\mu$, so $\bar x$ is unbiased. This is why $s^2$ divides by $n-1$: with divisor $n$ the estimate would be biased low.
- **Consistent:** it gets closer to the parameter as $n$ grows. $\bar X$ is consistent because $\operatorname{Var}(\bar X)=\sigma^2/n\to0$.
- **Efficient:** among unbiased estimators, it has the smallest variance.

**Standard error of the estimate.** The uncertainty of a point estimate is its standard error:

$$SE(\bar x) = \frac{\sigma}{\sqrt n} \approx \frac{s}{\sqrt n}, \qquad SE(\hat p) = \sqrt{\frac{\hat p(1-\hat p)}{n}}.$$

A point estimate alone is incomplete — it needs an uncertainty statement. That is what a confidence interval provides.

### 7.3 Confidence intervals

**The problem with a point estimate.** Saying "the mean is 20" hides the fact that another sample might give 19.4. A **confidence interval** (CI) gives a range that is likely to contain the parameter.

**General form:**

$$\text{estimate} \pm \text{margin of error}.$$

**Margin of error** for a mean with known $\sigma$:

$$E = z_{\alpha/2}\cdot\frac{\sigma}{\sqrt n}.$$

**The 95% CI for a mean (σ known):**

$$\bar x \pm 1.96\frac{\sigma}{\sqrt n}.$$

**Derivation.** By the CLT, $\bar X$ is approximately normal with mean $\mu$ and standard error $\sigma/\sqrt n$. So

$$P\left(-1.96 < \frac{\bar X-\mu}{\sigma/\sqrt n} < 1.96\right) = 0.95.$$

Rearrange the inequality for $\mu$: multiply by the SE, then add $\bar X$:

$$P\left(\bar X - 1.96\frac{\sigma}{\sqrt n} < \mu < \bar X + 1.96\frac{\sigma}{\sqrt n}\right)=0.95.$$

That is the interval. Note the randomness is in $\bar X$, not in $\mu$.

**Confidence level.** The **confidence level** $1-\alpha$ is the long-run success rate of the procedure. A 95% CI means: if we repeated the sampling many times, about 95% of the intervals we build would contain $\mu$.

**The correct interpretation — and the wrong one.**

- Correct: "The procedure that produced this interval captures $\mu$ in 95% of repeated samples."
- Wrong: "There is a 95% probability that $\mu$ lies in *this* interval." Once computed, the interval either contains $\mu$ or does not; $\mu$ is fixed, not random.

```
Many samples, many intervals:

sample 1  [====|====]        contains mu  ✓
sample 2    [====|====]      contains mu  ✓
sample 3       [====|====]   contains mu  ✓
sample 4  [==|==]            misses mu    ✗
...
about 95 out of 100 contain mu
```

**Effect of the pieces:**

| Change | Effect on the interval |
|---|---|
| Higher confidence level | Wider (larger $z$) |
| Larger sample $n$ | Narrower (smaller SE) |
| Larger $\sigma$ | Wider |
| Lower confidence level | Narrower |

**Sample size for a target margin of error.** Solve $E=z\sigma/\sqrt n$ for $n$:

$$n = \left(\frac{z\sigma}{E}\right)^2, \quad \text{rounded up.}$$

**When σ is unknown: use t.** Replace $\sigma$ by $s$ and $z$ by $t_{n-1}$:

$$\bar x \pm t_{\alpha/2,\,n-1}\cdot\frac{s}{\sqrt n}.$$

**CI for a proportion** (large $n$):

$$\hat p \pm z_{\alpha/2}\sqrt{\frac{\hat p(1-\hat p)}{n}}.$$

**Worked example 7.1.** $\bar x = 20$, $\sigma=4$, $n=64$. Find the 95% CI.

$$SE = \frac{4}{8}=0.5, \qquad E = 1.96(0.5)=0.98.$$

$$CI = [20-0.98,\ 20+0.98] = [19.02,\ 20.98].$$

**Worked example 7.2 (sample size).** How large a sample is needed for a margin of error of 2, with $\sigma=10$ and 95% confidence?

$$n = \left(\frac{1.96\times10}{2}\right)^2 = (9.8)^2 = 96.04 \implies n=97.$$

Always round **up**: 96 gives a slightly larger error than requested.

**Worked example 7.3 (t interval).** $n=16$, $\bar x=14.5$, $s=2.5$. Find the 95% CI.

$$SE = \frac{2.5}{4}=0.625, \qquad t_{0.025,15}=2.131.$$

$$E = 2.131(0.625)=1.3319.$$

$$CI = [14.5-1.3319,\ 14.5+1.3319] = [13.168,\ 15.832].$$

### 7.4 Hypothesis testing: the logic

A **hypothesis test** asks whether the data are consistent with a specific claim.

**The two hypotheses.**

- **Null hypothesis** $H_0$: the default, "no effect", "no difference", "the mean equals 50". It always contains an equality.
- **Alternative hypothesis** $H_1$ (or $H_a$): what you suspect, "the mean is not 50", "the mean is greater than 50".

**The logic, in plain words.** This is a *proof by contradiction*, run probabilistically.

1. Assume $H_0$ is true.
2. Ask: how likely are data like mine, if $H_0$ were true?
3. If that likelihood is very small, the assumption is implausible, so reject $H_0$.
4. Otherwise, say you failed to reject $H_0$.

**Important:** failing to reject $H_0$ is **not** proof that $H_0$ is true. It only means the data do not contradict it.

**The court analogy.** A defendant is presumed innocent ($H_0$). Evidence is examined. "Guilty" is declared only if the evidence is very unlikely under innocence. Otherwise the verdict is "not guilty" — which is not the same as "innocent".

**The significance level $\alpha$.** Chosen before the test. It is the maximum probability of rejecting $H_0$ when it is actually true. Common values: 0.05, 0.01, 0.10.

**One-tailed vs two-tailed.**

- Two-tailed ($H_1: \mu\ne\mu_0$): reject for extreme values in *either* direction. Split $\alpha$ between the two tails.
- One-tailed ($H_1: \mu>\mu_0$ or $\mu<\mu_0$): reject only in one direction. All of $\alpha$ goes into that tail.

```
Two-tailed (alpha = 0.05):        One-tailed (alpha = 0.05):
  2.5%      95%      2.5%            95%        5%
  <--+-------[ ]-------+-->        [ ]----------+-->
```

**The five-step procedure.** Use it every time.

1. State $H_0$ and $H_1$.
2. Choose $\alpha$.
3. Compute the test statistic.
4. Find the critical value (or the p-value).
5. Compare and conclude, in the language of the problem.

### 7.5 Errors: Type I and Type II

Two things can go wrong, and they trade off against each other.

| | $H_0$ is true | $H_0$ is false |
|---|---|---|
| **Reject $H_0$** | **Type I error** (probability $\alpha$) | Correct decision (probability $1-\beta$, the **power**) |
| **Fail to reject $H_0$** | Correct decision (probability $1-\alpha$) | **Type II error** (probability $\beta$) |

**Type I error:** rejecting a true null. "Convicting an innocent person." Its probability is $\alpha$, which you control directly.

**Type II error:** failing to reject a false null. "Letting a guilty person go." Its probability is $\beta$, which depends on the true value, the sample size, and $\alpha$.

**Power** $=1-\beta$: the chance of detecting a real effect. Power increases with larger $n$, larger effect size, and larger $\alpha$.

**The trade-off.** Lowering $\alpha$ (to avoid false alarms) raises $\beta$ (more missed effects). The only way to reduce both is to increase the sample size.

**Memory aid:** Type I is the "false positive", Type II is the "false negative". In a medical test, Type I = telling a healthy person they are sick; Type II = telling a sick person they are healthy.

### 7.6 The p-value

The **p-value** is the probability of observing data at least as extreme as ours, *assuming $H_0$ is true*.

$$p = P(\text{data this extreme or more} \mid H_0 \text{ true}).$$

**Decision rule:** reject $H_0$ if $p < \alpha$.

**What the p-value is not:**

- It is **not** the probability that $H_0$ is true.
- It is **not** the probability that the result is due to chance alone.
- It does **not** measure the size or importance of an effect.

**Small p-value means:** the data are unlikely under $H_0$. That is all.

**Example 7.4.** A two-tailed z-test gives $z=2.5$. Find the p-value.

$$p = 2\,P(Z>2.5) = 2(1-\Phi(2.5)) = 2(1-0.9938) = 2(0.0062) = 0.0124.$$

Since $0.0124<0.05$, reject $H_0$ at $\alpha=0.05$. At $\alpha=0.01$, do not reject.

### 7.7 The z-test

**Purpose.** Test a claim about a population mean when the population standard deviation $\sigma$ is **known**, or when $n$ is large.

**Assumptions.** Random sample; independent observations; $\sigma$ known (or $n\ge30$ so $s$ can replace $\sigma$); population normal or $n$ large.

**Test statistic:**

$$z = \frac{\bar x-\mu_0}{\sigma/\sqrt n}.$$

**Why this form.** It measures the distance between the observed mean and the claimed mean, in units of standard errors. Under $H_0$, it has a standard normal distribution.

**Critical values:**

| Test type | $\alpha=0.10$ | $\alpha=0.05$ | $\alpha=0.01$ |
|---|---|---|---|
| Two-tailed | $\pm1.645$ | $\pm1.96$ | $\pm2.576$ |
| One-tailed (upper) | 1.282 | 1.645 | 2.326 |

**Worked example 7.5.** A machine fills bottles with a mean of 500 ml, $\sigma=10$ ml. A sample of 25 bottles has $\bar x=504$ ml. Test at $\alpha=0.05$ whether the mean has changed.

**Step 1.** $H_0:\mu=500$; $H_1:\mu\ne500$ (two-tailed, because "changed" is non-directional).

**Step 2.** $\alpha=0.05$, critical values $\pm1.96$.

**Step 3.**

$$z = \frac{504-500}{10/\sqrt{25}} = \frac{4}{2} = 2.$$

**Step 4.** $|2|>1.96$, so the statistic lies in the rejection region.

**Step 5.** Reject $H_0$. There is significant evidence at the 5% level that the mean fill differs from 500 ml.

**p-value check:** $p = 2(1-\Phi(2)) = 2(0.0228) = 0.0456 < 0.05$. ✓ Consistent.

**Worked example 7.6 (one-tailed).** Same data, but the claim is "the mean is *greater* than 500". Then $H_1:\mu>500$, critical value $1.645$, and $z=2>1.645$, so reject. The p-value is $0.0228$, half the two-tailed value. One-tailed tests are more powerful but must be justified *before* seeing the data.

### 7.8 The t-test

**Purpose.** Test a claim about a mean when $\sigma$ is **unknown** and the sample is small.

**Assumptions.** Random sample; independent observations; population approximately normal (important for small $n$).

**One-sample t statistic:**

$$t = \frac{\bar x-\mu_0}{s/\sqrt n}, \qquad \text{df}=n-1.$$

**Degrees of freedom.** "Degrees of freedom" counts the independent pieces of information. Here, once $\bar x$ is fixed, only $n-1$ of the deviations can vary freely (the last is forced, because the deviations sum to zero). Hence $n-1$.

**Two-sample t-test (equal variances assumed):**

$$t = \frac{\bar x_1-\bar x_2}{s_p\sqrt{\frac{1}{n_1}+\frac{1}{n_2}}}, \qquad s_p^2 = \frac{(n_1-1)s_1^2+(n_2-1)s_2^2}{n_1+n_2-2}, \qquad \text{df}=n_1+n_2-2.$$

Here $s_p$ is the **pooled** standard deviation — a weighted average of the two sample variances.

**Paired t-test.** When the same units are measured twice, work with the differences $d_i$ and run a one-sample t-test on them with $\text{df}=n-1$.

**Worked example 7.7.** A sample of $n=16$ gives $\bar x=14.5$, $s=2.5$. Test $H_0:\mu=15$ against $H_1:\mu\ne15$ at $\alpha=0.05$.

$$t = \frac{14.5-15}{2.5/\sqrt{16}} = \frac{-0.5}{0.625} = -0.8.$$

$\text{df}=15$, critical value $t_{0.025,15}=2.131$. Since $|-0.8|=0.8<2.131$, **fail to reject** $H_0$. The data are consistent with a mean of 15.

**Worked example 7.8 (two-sample).** Group 1: $n_1=10$, $\bar x_1=52$, $s_1=6$. Group 2: $n_2=10$, $\bar x_2=46$, $s_2=8$. Test $H_0:\mu_1=\mu_2$ at $\alpha=0.05$.

$$s_p^2 = \frac{9(36)+9(64)}{18} = \frac{324+576}{18} = \frac{900}{18} = 50, \qquad s_p = \sqrt{50}\approx 7.071.$$

$$t = \frac{52-46}{7.071\sqrt{0.1+0.1}} = \frac{6}{7.071\sqrt{0.2}} = \frac{6}{7.071(0.4472)} = \frac{6}{3.162}\approx 1.897.$$

$\text{df}=18$, critical value $t_{0.025,18}=2.101$. Since $1.897<2.101$, fail to reject $H_0$.

### 7.9 The chi-squared test

The chi-squared test works with **counts in categories**, not with means. Two versions appear in the syllabus.

#### (a) Goodness-of-fit test

**Purpose.** Check whether observed counts match a claimed distribution.

**Statistic:**

$$\chi^2 = \sum_{i=1}^{k}\frac{(O_i-E_i)^2}{E_i}, \qquad \text{df}=k-1-m,$$

where $O_i$ is the observed count in category $i$, $E_i$ is the expected count under $H_0$, $k$ is the number of categories, and $m$ is the number of parameters estimated from the data (usually 0).

**Why the form.** Each term is a squared deviation divided by the expected size — a standardized squared error. Summing gives total discrepancy. Large values mean the data do not fit.

**Assumptions.** Random sample; independent observations; each expected count at least 5 (a common rule of thumb).

**Worked example 7.9.** A die is rolled 120 times. Observed: 18, 22, 20, 20, 20, 20. Test fairness at $\alpha=0.05$.

$H_0$: the die is fair, so $E_i=20$ for all six faces.

$$\chi^2 = \frac{(18-20)^2}{20}+\frac{(22-20)^2}{20}+0+0+0+0 = 0.2+0.2 = 0.4.$$

$\text{df}=6-1=5$, critical value $\chi^2_{0.05,5}=11.070$. Since $0.4<11.070$, fail to reject. The die is consistent with fairness.

#### (b) Test of independence (contingency table)

**Purpose.** Check whether two categorical variables are associated.

**Expected count** for cell $(i,j)$:

$$E_{ij} = \frac{(\text{row } i \text{ total})\times(\text{column } j \text{ total})}{\text{grand total}}.$$

**Degrees of freedom:**

$$\text{df} = (r-1)(c-1),$$

where $r$ is the number of rows and $c$ the number of columns.

**Worked example 7.10.** 100 people are classified by gender and product preference.

| | Prefer A | Prefer B | Row total |
|---|---|---|---|
| Male | 30 | 20 | 50 |
| Female | 20 | 30 | 50 |
| **Column total** | **50** | **50** | **100** |

**Step 1 — expected counts.** Each cell: $\frac{50\times50}{100}=25$.

**Step 2 — statistic.**

$$\chi^2 = \frac{(30-25)^2}{25}+\frac{(20-25)^2}{25}+\frac{(20-25)^2}{25}+\frac{(30-25)^2}{25} = 4\times\frac{25}{25} = 4.$$

**Step 3 — df.** $(2-1)(2-1)=1$. Critical value $\chi^2_{0.05,1}=3.841$.

**Step 4 — decision.** $4>3.841$, so reject $H_0$ at $\alpha=0.05$. There is evidence of an association between gender and preference.

**Note the direction of the test.** The chi-squared test is always **right-tailed**: only large values of $\chi^2$ indicate a poor fit or an association. There is no "less than" rejection region.

### 7.10 Which test to use

```mermaid
flowchart TD
    A[What kind of data?] --> B{Numbers or counts?}
    B -- Numbers, testing a mean --> C{Is sigma known?}
    C -- Yes --> D[z-test]
    C -- No --> E{Sample size?}
    E -- Small, n < 30 --> F[t-test]
    E -- Large, n >= 30 --> G[z-test with s]
    B -- Counts in categories --> H{One variable or two?}
    H -- One variable --> I[Chi-squared goodness of fit]
    H -- Two variables --> J[Chi-squared test of independence]
```

**The comparison table:**

| | **z-test** | **t-test** | **Chi-squared test** |
|---|---|---|---|
| Data type | Numeric mean | Numeric mean | Counts in categories |
| $\sigma$ known? | Yes | No | Not applicable |
| Sample size | Any (large preferred) | Small | Large enough that $E_i\ge5$ |
| Statistic | $\frac{\bar x-\mu_0}{\sigma/\sqrt n}$ | $\frac{\bar x-\mu_0}{s/\sqrt n}$ | $\sum\frac{(O-E)^2}{E}$ |
| Distribution | Standard normal | $t_{n-1}$ | $\chi^2$ |
| df | None | $n-1$ | $k-1$ or $(r-1)(c-1)$ |
| Tails used | One or two | One or two | Right only |
| Typical question | "Has the mean changed?" | "Is the mean 15?" (small sample) | "Is the die fair?" / "Are the variables related?" |

**The most common exam error here:** using a z-test when $\sigma$ is unknown and $n$ is small. If the problem gives $s$ and a small $n$, it wants a t-test.

### 7.11 Practice: inference (Q59–Q64)

**Q59.** $\bar x=20$, $\sigma=4$, $n=64$. Find the 95% confidence interval.

**Q60.** A 95% CI has margin of error 2 with $\sigma=10$. Find the required sample size.

**Q61.** A sample of 25 has $\bar x=52$; the population $\sigma=10$ and the claimed mean is 50. Run a two-tailed z-test at $\alpha=0.05$ and state the p-value.

**Q62.** A sample of 16 has $\bar x=14.5$, $s=2.5$. Test $H_0:\mu=15$ against $H_1:\mu\ne15$ at $\alpha=0.05$.

**Q63.** A test gives $p=0.03$. State the decision at $\alpha=0.05$ and at $\alpha=0.01$, and explain what the p-value means.

**Q64.** In a 3×2 contingency table, find the degrees of freedom. Then, for the table in Worked example 7.10, state the conclusion at $\alpha=0.01$.

---
## Part 8 — Comprehensive Formula Sheet

Use this as a revision card. Each formula is followed by the condition under which it holds — that condition is often the point of the question.

### 8.1 Counting

| Formula | Meaning | Condition |
|---|---|---|
| $m\times n$ | Two-stage task | Stages independent in count |
| $m+n$ | One of two disjoint ways | Cases do not overlap |
| $n!$ | Arrange $n$ distinct objects | All distinct |
| ${}^nP_r = \dfrac{n!}{(n-r)!}$ | Arrange $r$ of $n$ | Order matters, no repetition |
| $\dbinom{n}{r}=\dfrac{n!}{r!(n-r)!}$ | Choose $r$ of $n$ | Order irrelevant |
| $n^r$ | Fill $r$ slots from $n$ symbols | Repetition allowed |
| $\dfrac{n!}{n_1!n_2!\cdots n_k!}$ | Arrange with repeated items | $\sum n_i=n$ |
| $\dbinom{n+k-1}{k-1}$ | Distribute $n$ identical items into $k$ boxes | Boxes may be empty |
| $\dbinom{n-1}{k-1}$ | Same, each box at least 1 | Positive solutions |
| $2^n$ | Number of subsets | — |
| $\dbinom{n}{r}=\dbinom{n}{n-r}$ | Symmetry | — |
| $\dbinom{n}{r}=\dbinom{n-1}{r-1}+\dbinom{n-1}{r}$ | Pascal's rule | — |
| $\sum_r \dbinom{n}{r}=2^n$ | All subsets | — |

### 8.2 Probability

| Formula | Meaning | Condition |
|---|---|---|
| $P(A)=\dfrac{\lvert A\rvert}{\lvert S\rvert}$ | Classical probability | Equally likely outcomes |
| $P(A^c)=1-P(A)$ | Complement | Always |
| $P(A\cup B)=P(A)+P(B)-P(A\cap B)$ | Addition rule | Always |
| $P(A\cup B)=P(A)+P(B)$ | Addition rule | $A,B$ disjoint |
| $P(A\cap B)=P(A)P(B)$ | Multiplication rule | $A,B$ independent |
| $P(A\cap B)=P(A)P(B\mid A)$ | Multiplication rule | Always |
| $P(A\mid B)=\dfrac{P(A\cap B)}{P(B)}$ | Conditional | $P(B)>0$ |
| $P(A)=P(A\mid B)P(B)+P(A\mid B^c)P(B^c)$ | Total probability | $B,B^c$ partition |
| $P(B\mid A)=\dfrac{P(A\mid B)P(B)}{P(A)}$ | Bayes | $P(A)>0$ |
| $P(A\cup B\cup C)$ inclusion–exclusion | Three events | Always |

### 8.3 Random variables

| Formula | Meaning |
|---|---|
| $\sum_x p(x)=1$ | PMF normalisation |
| $\int f(x)dx=1$ | PDF normalisation |
| $F(x)=P(X\le x)$ | CDF definition |
| $f(x)=F'(x)$ | PDF from CDF |
| $P(a<X<b)=F(b)-F(a)$ | Interval from CDF |
| $f_{X\mid Y}(x\mid y)=\dfrac{f_{X,Y}(x,y)}{f_Y(y)}$ | Conditional PDF |

### 8.4 Expectation and variance

| Formula | Meaning |
|---|---|
| $E[X]=\sum x\,p(x)$ or $\int x f(x)dx$ | Mean |
| $E[g(X)]=\sum g(x)p(x)$ | Function of a variable |
| $E[aX+b]=aE[X]+b$ | Linear transform |
| $E[X+Y]=E[X]+E[Y]$ | Linearity (always) |
| $E[XY]=E[X]E[Y]$ | Independent only |
| $\operatorname{Var}(X)=E[X^2]-(E[X])^2$ | Computational form |
| $\operatorname{Var}(aX+b)=a^2\operatorname{Var}(X)$ | Scaling |
| $\operatorname{Var}(X\pm Y)=\operatorname{Var}(X)+\operatorname{Var}(Y)$ | Independent only |
| $\operatorname{Var}(X+Y)=\operatorname{Var}(X)+\operatorname{Var}(Y)+2\operatorname{Cov}(X,Y)$ | General |
| $\operatorname{Cov}(X,Y)=E[XY]-E[X]E[Y]$ | Covariance |
| $\rho=\dfrac{\operatorname{Cov}(X,Y)}{\sigma_X\sigma_Y}$ | Correlation, $-1\le\rho\le1$ |
| $E[X]=E[E[X\mid Y]]$ | Total expectation |
| $\operatorname{Var}(X)=E[\operatorname{Var}(X\mid Y)]+\operatorname{Var}(E[X\mid Y])$ | Total variance |
| $\bar x=\frac1n\sum x_i$ | Sample mean |
| $s^2=\frac{1}{n-1}\sum(x_i-\bar x)^2$ | Sample variance |
| $\sigma^2=\frac1n\sum(x_i-\bar x)^2$ | Population variance |

### 8.5 Distributions

| Distribution | PMF / PDF | Mean | Variance |
|---|---|---|---|
| Discrete uniform $(a,b)$ | $\frac{1}{b-a+1}$ | $\frac{a+b}{2}$ | $\frac{n^2-1}{12}$ |
| Bernoulli$(p)$ | $p^x(1-p)^{1-x}$ | $p$ | $p(1-p)$ |
| Binomial$(n,p)$ | $\binom nk p^k(1-p)^{n-k}$ | $np$ | $np(1-p)$ |
| Poisson$(\lambda)$ | $\frac{e^{-\lambda}\lambda^k}{k!}$ | $\lambda$ | $\lambda$ |
| Uniform$(a,b)$ | $\frac{1}{b-a}$ | $\frac{a+b}{2}$ | $\frac{(b-a)^2}{12}$ |
| Exponential$(\lambda)$ | $\lambda e^{-\lambda x}$ | $\frac1\lambda$ | $\frac{1}{\lambda^2}$ |
| Normal$(\mu,\sigma^2)$ | $\frac{1}{\sigma\sqrt{2\pi}}e^{-(x-\mu)^2/2\sigma^2}$ | $\mu$ | $\sigma^2$ |
| Standard normal | as above with $\mu=0,\sigma=1$ | 0 | 1 |
| $t_\nu$ | — | 0 | $\frac{\nu}{\nu-2}$ |
| $\chi^2_\nu$ | — | $\nu$ | $2\nu$ |

### 8.6 Sampling and inference

| Formula | Meaning |
|---|---|
| $SE(\bar x)=\dfrac{\sigma}{\sqrt n}$ | Standard error of the mean |
| $z=\dfrac{\bar x-\mu}{\sigma/\sqrt n}$ | z-score for a sample mean |
| $CI=\bar x\pm z_{\alpha/2}\dfrac{\sigma}{\sqrt n}$ | Confidence interval ($\sigma$ known) |
| $CI=\bar x\pm t_{\alpha/2,n-1}\dfrac{s}{\sqrt n}$ | Confidence interval ($\sigma$ unknown) |
| $n=\left(\dfrac{z\sigma}{E}\right)^2$ | Sample size for a margin of error |
| $z=\dfrac{\bar x-\mu_0}{\sigma/\sqrt n}$ | z-test statistic |
| $t=\dfrac{\bar x-\mu_0}{s/\sqrt n}$ | One-sample t statistic, df $=n-1$ |
| $\chi^2=\sum\dfrac{(O-E)^2}{E}$ | Chi-squared statistic |
| $E_{ij}=\dfrac{(\text{row total})(\text{col total})}{\text{grand total}}$ | Expected count |
| $p< \alpha$ | Reject $H_0$ |

### 8.7 Numbers worth memorising

| Quantity | Value |
|---|---|
| $e^{-1}$ | 0.3679 |
| $e^{-2}$ | 0.1353 |
| $e^{-3}$ | 0.0498 |
| $\Phi(1)$ | 0.8413 |
| $\Phi(1.645)$ | 0.95 |
| $\Phi(1.96)$ | 0.975 |
| $\Phi(2)$ | 0.9772 |
| $\Phi(2.576)$ | 0.995 |
| $z_{0.05}$ two-tailed | 1.96 |
| $z_{0.05}$ one-tailed | 1.645 |
| $\chi^2_{0.05,1}$ | 3.841 |
| $\chi^2_{0.05,5}$ | 11.070 |

---

## Part 9 — Distribution Comparison Table

This single table is the fastest revision tool in the chapter. Read it column by column, not row by row: the columns are the questions a GATE problem asks you.

| Distribution | Type | Parameters | Support | PMF or PDF | Mean | Variance | Shape | Identify it by | Typical use |
|---|---|---|---|---|---|---|---|---|---|
| **Discrete uniform** | Discrete | $a,b$ | $\{a,\ldots,b\}$ | $\frac{1}{b-a+1}$ | $\frac{a+b}{2}$ | $\frac{n^2-1}{12}$ | Flat bars | "Equally likely" finite list | Fair die |
| **Bernoulli** | Discrete | $p$ | $\{0,1\}$ | $p^x(1-p)^{1-x}$ | $p$ | $p(1-p)$ | Two bars | One trial, two outcomes | Single yes/no |
| **Binomial** | Discrete | $n,p$ | $\{0,\ldots,n\}$ | $\binom nk p^k(1-p)^{n-k}$ | $np$ | $np(1-p)$ | Bell-ish, bounded | Fixed $n$ trials, count successes | Defectives in a batch |
| **Poisson** | Discrete | $\lambda$ | $\{0,1,2,\ldots\}$ | $\frac{e^{-\lambda}\lambda^k}{k!}$ | $\lambda$ | $\lambda$ | Right-skewed, unbounded | Events per interval, mean = variance | Calls per hour |
| **Continuous uniform** | Continuous | $a,b$ | $[a,b]$ | $\frac{1}{b-a}$ | $\frac{a+b}{2}$ | $\frac{(b-a)^2}{12}$ | Rectangle | "Equally likely in an interval" | Random arrival |
| **Exponential** | Continuous | $\lambda$ | $[0,\infty)$ | $\lambda e^{-\lambda x}$ | $\frac1\lambda$ | $\frac{1}{\lambda^2}$ | Decaying | Waiting time, memoryless | Time to next event |
| **Normal** | Continuous | $\mu,\sigma$ | $\mathbb{R}$ | $\frac{1}{\sigma\sqrt{2\pi}}e^{-(x-\mu)^2/2\sigma^2}$ | $\mu$ | $\sigma^2$ | Symmetric bell | Bell shape, sums of effects | Measurement error |
| **Standard normal** | Continuous | none | $\mathbb{R}$ | $\frac{1}{\sqrt{2\pi}}e^{-z^2/2}$ | 0 | 1 | Symmetric bell | $Z$-score, table lookup | All normal calculations |
| **Student's $t$** | Continuous | $\nu$ | $\mathbb{R}$ | (no simple closed form) | 0 | $\frac{\nu}{\nu-2}$ | Bell, fat tails | Small sample, $\sigma$ unknown | Mean tests |
| **Chi-squared** | Continuous | $\nu$ | $[0,\infty)$ | (no simple closed form) | $\nu$ | $2\nu$ | Right-skewed | Sum of squared normals, counts | Goodness of fit |

**Three facts that separate similar-looking distributions:**

1. **Poisson vs binomial:** Poisson has no upper bound and mean = variance; binomial is bounded by $n$ and has variance $np(1-p)<np$.
2. **Exponential vs Poisson:** Poisson counts events in a fixed interval; exponential measures the *time* until the next event. They are two views of the same process.
3. **Normal vs t:** identical in shape at large $\nu$; the t has heavier tails, which widens intervals when $n$ is small.

---

## Part 10 — Answers and Full Solutions

Each solution shows the reasoning, not just the number. If your answer differs, find the first line where it diverges.

### Counting (Q1–Q12)

**Q1.** (a) $6! = 6\times5\times4\times3\times2\times1 = 720$.
(b) $\dfrac{7!}{4!} = 7\times6\times5 = 210$ (cancel $4!$).
(c) $\dbinom83 = \dfrac{8!}{3!\,5!} = \dfrac{8\times7\times6}{3\times2\times1} = \dfrac{336}{6} = 56$.
(d) $P(6,2) = \dfrac{6!}{4!} = 6\times5 = 30$.

**Q2.** (a) Repetition allowed: each of 4 positions has 26 choices, so $26^4 = 456{,}976$.
(b) No repetition: $26\times25\times24\times23 = 358{,}800$.

**Q3.** Arranging all 6 distinct books: $6! = 720$.

**Q4.** Order does not matter (a committee has no internal ranking): $\dbinom{10}{3} = \dfrac{10\times9\times8}{6} = 120$.

**Q5.** BANANA has 6 letters: 3 A's, 2 N's, 1 B.

$$\frac{6!}{3!\,2!\,1!} = \frac{720}{6\times2} = 60.$$

**Q6.** A hand is unordered: $\dbinom{52}{5} = \dfrac{52\times51\times50\times49\times48}{120} = 2{,}598{,}960$.

**Q7.** Non-negative solutions: stars and bars with $n=7$, $k=3$: $\dbinom{7+3-1}{3-1} = \dbinom92 = 36$.
Positive solutions: give 1 to each variable first, leaving 4: $\dbinom{4+3-1}{2} = \dbinom62 = 15$.

**Q8.** Two alternating patterns (MWMWMW, WMWMWM). For each: arrange men ($3!=6$) and women ($3!=6$). Total $2\times6\times6 = 72$.

**Q9.** Total 3-digit numbers: 900. All digits different: $9\times9\times8 = 648$. At least one repeat: $900-648 = 252$.

**Q10.** Each of the 3 inputs independently chooses one of 4 outputs: $4^3 = 64$.

**Q11.** Give each child 1 candy first (4 used), leaving 6 to distribute freely among 4 children: $\dbinom{6+4-1}{4-1} = \dbinom93 = 84$.

**Q12.** Total 4-character passwords: $36^4 = 1{,}679{,}616$. Passwords with no digit (letters only): $26^4 = 456{,}976$. Valid: $1{,}679{,}616-456{,}976 = 1{,}222{,}640$.

### Probability (Q13–Q28)

**Q13.** Even faces: $\{2,4,6\}$, three of six: $P = 3/6 = 1/2$.

**Q14.** Sum 7 occurs for $(1,6),(2,5),(3,4),(4,3),(5,2),(6,1)$: 6 of 36 outcomes. $P = 6/36 = 1/6$.

**Q15.** Sum 10: 3 ways; sum 11: 2 ways; sum 12: 1 way. Total 6. $P = 6/36 = 1/6$.

**Q16.** $P(\text{king}) = 4/52$, $P(\text{heart}) = 13/52$, $P(\text{both}) = 1/52$.

$$P = \frac{4+13-1}{52} = \frac{16}{52} = \frac{4}{13} \approx 0.3077.$$

**Q17.** Independence: $P(A\cap B) = 0.4\times0.5 = 0.2$.

$$P(A\cup B) = 0.4+0.5-0.2 = 0.7.$$

$$P(A^c\cap B^c) = P((A\cup B)^c) = 1-0.7 = 0.3.$$

**Q18.** Disjoint: $P(A\cap B)=0$, so $P(A\cup B) = 0.3+0.4 = 0.7$.

**Q19.** $P(A\mid B) = \dfrac{0.2}{0.4} = 0.5$. Also $P(A)P(B) = 0.5\times0.4 = 0.2 = P(A\cap B)$, so the events **are independent**. (Note $P(A\mid B)=P(A)=0.5$, consistent.)

**Q20.** Without replacement:

$$P = \frac58\times\frac47 = \frac{20}{56} = \frac{5}{14}\approx 0.3571.$$

**Q21.** $P(+) = (0.99)(0.01)+(0.05)(0.99) = 0.0099+0.0495 = 0.0594$.

$$P(D\mid +) = \frac{0.0099}{0.0594} = \frac16 \approx 0.1667.$$

**Q22.** $P(A\cup B) = 0.6+0.5-0.3 = 0.8$.
$P(A\mid B) = 0.3/0.5 = 0.6$. $P(B\mid A) = 0.3/0.6 = 0.5$.

**Q23.** $P(\text{no 6}) = (5/6)^4 = 625/1296$. So $P(\text{at least one}) = 1-625/1296 = 671/1296 \approx 0.5177$.

**Q24.** Given red, the sample space is the 26 red cards; 13 are hearts: $P = 13/26 = 1/2$.

**Q25.** $\dfrac{4}{52}\times\dfrac{3}{51}\times\dfrac{2}{50} = \dfrac{24}{132{,}600} = \dfrac{1}{5525}\approx 0.000181$.

**Q26.** $S=\{HH,HT,TH,TT\}$; $E=\{HH,HT,TH\}$: $P(E)=3/4$, $P(E^c)=1/4$.

**Q27.** $P(R) = \tfrac12\cdot\tfrac35+\tfrac12\cdot\tfrac15 = \tfrac{3}{10}+\tfrac{1}{10} = \tfrac25$.

$$P(U_1\mid R) = \frac{(1/2)(3/5)}{2/5} = \frac{3/10}{4/10} = \frac34 = 0.75.$$

**Q28.** $P(D) = 0.6(0.02)+0.4(0.05) = 0.012+0.020 = 0.032$.

$$P(A\mid D) = \frac{0.012}{0.032} = 0.375.$$

### Random variables (Q29–Q36)

**Q29.** $\sum p = 4k = 1 \Rightarrow k = 0.25$. $P(X\ge3) = 0.25+0.25 = 0.5$.

**Q30.** $\sum cx = c(1+2+3) = 6c = 1 \Rightarrow c = 1/6$.
$P(X=2) = 2/6 = 1/3$. $P(X\le2) = (1+2)/6 = 0.5$.

**Q31.** $\int_0^2 cx\,dx = 2c = 1 \Rightarrow c = 1/2$.

$$P(X>1) = \int_1^2 \frac{x}{2}dx = \frac12\left(\frac{4}{2}-\frac12\right) = \frac34.$$

**Q32.** $F(x) = \int_0^x 2t\,dt = x^2$ on $[0,1]$.

$$P(0.2<X<0.6) = 0.6^2-0.2^2 = 0.36-0.04 = 0.32.$$

**Q33.** $P(3<X<5) = (5-3)/4 = 0.5$. $P(X>4.5) = (6-4.5)/4 = 0.375$.

**Q34.** Given $>3$, the outcomes are $\{4,5,6\}$, each with probability $1/3$.

$$E[X\mid X>3] = \frac{4+5+6}{3} = 5.$$

**Q35.** $f(x) = \dfrac{d}{dx}(1-e^{-3x}) = 3e^{-3x}$ for $x\ge0$.

$$P(X>1) = 1-F(1) = e^{-3}\approx 0.0498.$$

**Q36.** (a) Area $=0.5\times2 = 1$: **valid**.
(b) Area $=1.5\times1 = 1.5\ne1$: **invalid**.
(c) Area $=\int_0^1 x\,dx = 0.5\ne1$: **invalid**.
(d) Area $=\int_0^2(2-x)dx = [2x-x^2/2]_0^2 = 4-2 = 2\ne1$: **invalid**.

### Expectation and variance (Q37–Q46)

**Q37.** $E[X]=3.5$; $E[X^2]=91/6$; $\operatorname{Var}=91/6-49/4 = 35/12\approx2.9167$; $\sigma=\sqrt{2.9167}\approx1.708$.

**Q38.** $E[X] = 0(0.2)+1(0.5)+2(0.3) = 1.1$.
$E[X^2] = 0+0.5+4(0.3) = 1.7$. $\operatorname{Var} = 1.7-1.21 = 0.49$.

**Q39.** $\operatorname{Var} = 25-16 = 9$; $\sigma = 3$.

**Q40.** $E[3X-7] = 3(5)-7 = 8$. $E[X^2] = \operatorname{Var}+(E[X])^2 = 6+25 = 31$.

**Q41.** From Example 4.13: $E[X]=E[Y]=0.6$, $E[XY]=0.5$, so $\operatorname{Cov}=0.5-0.36=0.14$. Variances are $0.24$ each, so

$$\rho = \frac{0.14}{0.24} = \frac{7}{12}\approx 0.583.$$

**Q42.** $\sigma_X=4$, $\sigma_Y=5$, so $\rho = \dfrac{8}{4\times5} = 0.4$.

$$\operatorname{Var}(2X+Y) = 4(16)+25+2(2)(8) = 64+25+32 = 121.$$

**Q43.** $E[Y] = 4-2(10) = -16$. $\operatorname{Var}(Y) = (-2)^2(9) = 36$.

**Q44.** $\operatorname{Var}(3X-2Y) = 9(5)+4(7) = 45+28 = 73$.

**Q45.** Mean $=40/5 = 8$. Sorted: 3, 7, 7, 9, 14; median $=7$; mode $=7$.
Deviations: $-5,-1,-1,1,6$; squares: $25,1,1,1,36$; sum $=64$.
Population variance $=64/5 = 12.8$. Sample sd $=\sqrt{64/4} = \sqrt{16} = 4$.

**Q46.** Mean > median > mode.

### Distributions (Q47–Q56)

**Q47.** $P(X=2) = 45(0.09)(0.7)^8 = 45(0.09)(0.057648) \approx 0.2335$.

$$P(X\le1) = (0.7)^{10}+10(0.3)(0.7)^9 = 0.02825+0.12106 = 0.1493.$$

**Q48.** $P(X\ge1) = 1-(0.8)^5 = 1-0.32768 = 0.67232$. $E[X] = 5(0.2) = 1$.

**Q49.** $P(X=2) = e^{-3}3^2/2 = 0.049787(4.5)\approx 0.2240$. $P(X=0) = e^{-3}\approx 0.0498$.

**Q50.** $P(X\le1) = e^{-2}(1+2) = 0.1353(3) = 0.4060$. $\operatorname{Var}(X)=\lambda=2$.

**Q51.** $P(X>3) = e^{-0.5(3)} = e^{-1.5}\approx 0.2231$. Mean $=1/0.5 = 2$; variance $=1/0.25 = 4$.

**Q52.** $\sigma=10$. $P(X<80)$: $z=1$, so $0.8413$.
$P(60<X<80)$: $z=-1$ to $1$, so $2(0.8413)-1 = 0.6826$.

**Q53.** $P(-1<Z<1) = 2(0.8413)-1 = 0.6826$. $P(Z>1.96) = 1-0.975 = 0.025$.

**Q54.** $P(2<X<7) = 5/10 = 0.5$. $E[X]=5$. $\operatorname{Var} = 100/12 = 8.3333$.

**Q55.** Deviations: $+2,-2,0,0,-1,+1$; squares: $4,4,0,0,1,1$; each divided by 10:

$$\chi^2 = \frac{4+4+0+0+1+1}{10} = 1.0, \qquad \text{df}=6-1=5.$$

**Q56.** (a) Binomial$(20,p)$. (b) Exponential with rate 4 per hour. (c) Poisson$(\lambda=1.5)$. (d) Continuous uniform on $[0,1]$. (e) $t$-distribution (the sample mean with unknown $\sigma$; for $n=40$ the normal is a close approximation).

### CLT (Q57–Q58)

**Q57.** $SE = 10/\sqrt{25} = 2$. $z = (52-50)/2 = 1$.

$$P(\bar X>52) = 1-\Phi(1) = 0.1587.$$

**Q58.** $SE = 40/\sqrt{64} = 5$. For 210: $z = 10/5 = 2$, so $P(\bar X<210) = 0.9772$.
For the interval: $z = -2$ to $2$, so $P = 0.9772-0.0228 = 0.9544$.

### Inference (Q59–Q64)

**Q59.** $SE = 4/8 = 0.5$; margin $= 1.96(0.5) = 0.98$.

$$CI = [19.02,\ 20.98].$$

**Q60.** $n = \left(\dfrac{1.96\times10}{2}\right)^2 = (9.8)^2 = 96.04$, so $n = 97$ (round up).

**Q61.** $H_0:\mu=50$, $H_1:\mu\ne50$. $SE = 10/5 = 2$.

$$z = \frac{52-50}{2} = 1.$$

Critical values $\pm1.96$; $|1|<1.96$, so **fail to reject** $H_0$.
$p = 2(1-\Phi(1)) = 2(0.1587) = 0.3174$. Since $0.3174>0.05$, the conclusion agrees.

**Q62.** $SE = 2.5/4 = 0.625$.

$$t = \frac{14.5-15}{0.625} = -0.8, \qquad \text{df}=15.$$

Critical value $t_{0.025,15}=2.131$. Since $0.8<2.131$, **fail to reject** $H_0$. The data are consistent with $\mu=15$.

**Q63.** At $\alpha=0.05$: $0.03<0.05$, so **reject** $H_0$.
At $\alpha=0.01$: $0.03>0.01$, so **fail to reject** $H_0$.
Meaning: if $H_0$ were true, data at least as extreme as ours would occur about 3% of the time. It is *not* the probability that $H_0$ is true.

**Q64.** For a 3×2 table: $\text{df} = (3-1)(2-1) = 2$.
For the table in Worked example 7.10: $\chi^2=4$ with $\text{df}=1$. At $\alpha=0.01$ the critical value is $\chi^2_{0.01,1}=6.635$. Since $4<6.635$, **fail to reject** at the 1% level — the association found at 5% is not significant at 1%. This illustrates that the conclusion depends on $\alpha$.

---

## References

**Official syllabus**

- GATE 2027 Data Science and Artificial Intelligence (DA) syllabus, Organizing Institute: IIT Madras. The syllabus PDF is included in this repository at `syllabus/DA_GATE2027_Syllabus.pdf`. Organizing institute site: <https://gate.iitm.ac.in/>

**Textbooks (standard references for the material in this chapter)**

- Sheldon Ross, *A First Course in Probability*, 10th edition, Pearson. Chapters on counting, conditional probability, random variables, and the standard distributions.
- George Casella and Roger L. Berger, *Statistical Inference*, 2nd edition, Duxbury. The reference for estimation, confidence intervals, and hypothesis tests.
- Joseph K. Blitzstein and Jessica Hwang, *Introduction to Probability*, 2nd edition, CRC Press. Companion site with free materials: <https://projects.iq.harvard.edu/stat110/home>
- Douglas C. Montgomery and George C. Runger, *Applied Statistics and Probability for Engineers*, Wiley. Strong on the z, t, and chi-squared tests with worked engineering examples.

**Free, reputable online references**

- OpenStax, *Introductory Statistics 2e*, Rice University: <https://openstax.org/details/books/introductory-statistics-2e> — free textbook covering descriptive statistics, distributions, confidence intervals, and hypothesis testing at an introductory level.
- NIST/SEMATECH, *e-Handbook of Statistical Methods*: <https://www.itl.nist.gov/div898/handbook/> — authoritative tables of normal, t, and chi-squared critical values, plus clear explanations of test assumptions.
- MIT OpenCourseWare, *18.05 Introduction to Probability and Statistics*: <https://ocw.mit.edu/courses/18-05-introduction-to-probability-and-statistics-spring-2022/> — full lecture notes and problem sets.
- Khan Academy, *Statistics and Probability*: <https://www.khanacademy.org/math/statistics-probability> — short video explanations of counting, probability, and inference basics.

**How to use these sources.** The syllabus PDF defines what can be examined. The textbooks give the rigorous derivations. The online references are best for tables and for a second explanation of a topic you found difficult. Nothing in this chapter depends on an external link: every formula and example is complete here.

---

*End of chapter. Every practice question above was written for this guide; none is a previous-year GATE question.*
