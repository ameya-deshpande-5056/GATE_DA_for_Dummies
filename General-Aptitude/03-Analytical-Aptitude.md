# GATE DA General Aptitude — Analytical Aptitude: A Complete Beginner's Guide

> **Who this chapter is for.** A student preparing for GATE Data Science and Artificial Intelligence (DA) 2027 who has never studied "reasoning" as a subject, who finds words like *premise*, *validity* and *analogy* vague, and who wants every idea built from zero with examples that show each step.
>
> **What this chapter covers.** The official GATE General Aptitude syllabus names Section 3 as: **"Logic: deduction and induction, Analogy, Numerical relations and reasoning."** This chapter covers that line completely, and adds the small amount of supporting material you need to use it (statements and conclusions, assumptions, arguments, fallacies, necessary and sufficient conditions, cause and effect, contradictions, classification and odd-one-out).
>
> **How to read it.** Part 0 tells you what the section asks of you. Part 1 builds logic. Part 2 builds analogy skills. Part 3 builds number-series and number-puzzle skills. Part 4 is a one-page method sheet. Part 5 has 56 practice questions. Part 6 has the full solutions. Read Part 4 only after Parts 1–3; it is a summary, not a substitute.

---

## Table of Contents

- [Part 0 — What Analytical Aptitude Is, and How GATE Tests It](#part-0--what-analytical-aptitude-is-and-how-gate-tests-it)
  - [0.1 The Three Skills in This Section](#01-the-three-skills-in-this-section)
  - [0.2 What "Reasoning" Means, and Why It Is Tested](#02-what-reasoning-means-and-why-it-is-tested)
  - [0.3 How the Questions Look](#03-how-the-questions-look)
  - [0.4 The Universal Four-Step Method](#04-the-universal-four-step-method)
- [Part 1 — Logical Reasoning](#part-1--logical-reasoning)
  - [1.1 Introduction: What Logic Is For](#11-introduction-what-logic-is-for)
  - [1.2 Statements, Premises, Conclusions](#12-statements-premises-conclusions)
  - [1.3 Arguments](#13-arguments)
  - [1.4 Deductive Reasoning](#14-deductive-reasoning)
  - [1.5 Inductive Reasoning](#15-inductive-reasoning)
  - [1.6 Deduction vs Induction: A Side-by-Side View](#16-deduction-vs-induction-a-side-by-side-view)
  - [1.7 Assumptions](#17-assumptions)
  - [1.8 Necessary and Sufficient Conditions](#18-necessary-and-sufficient-conditions)
  - [1.9 Cause and Effect](#19-cause-and-effect)
  - [1.10 Contradictions and Consistency](#110-contradictions-and-consistency)
  - [1.11 Logical Fallacies at a Basic Level](#111-logical-fallacies-at-a-basic-level)
  - [1.12 Worked Examples](#112-worked-examples)
  - [1.13 Common Mistakes in Logic Questions](#113-common-mistakes-in-logic-questions)
- [Part 2 — Analogy](#part-2--analogy)
  - [2.1 What an Analogy Is](#21-what-an-analogy-is)
  - [2.2 The Sentence-Bridge Method](#22-the-sentence-bridge-method)
  - [2.3 Verbal Analogy: The Relationship Catalogue](#23-verbal-analogy-the-relationship-catalogue)
  - [2.4 Relationship-Based Analogy and Direction of the Relation](#24-relationship-based-analogy-and-direction-of-the-relation)
  - [2.5 Numerical Analogy](#25-numerical-analogy)
  - [2.6 Classification and Odd-One-Out](#26-classification-and-odd-one-out)
  - [2.7 Worked Examples](#27-worked-examples)
  - [2.8 Common Mistakes in Analogy Questions](#28-common-mistakes-in-analogy-questions)
- [Part 3 — Numerical Relations and Reasoning](#part-3--numerical-relations-and-reasoning)
  - [3.1 Why Number Series Are Tested](#31-why-number-series-are-tested)
  - [3.2 The Difference-Table Method](#32-the-difference-table-method)
  - [3.3 Pattern Library: The Twelve Families](#33-pattern-library-the-twelve-families)
  - [3.4 Constant Difference Series (Arithmetic)](#34-constant-difference-series-arithmetic)
  - [3.5 Constant Ratio Series (Geometric)](#35-constant-ratio-series-geometric)
  - [3.6 Square, Cube, Prime and Factorial Series](#36-square-cube-prime-and-factorial-series)
  - [3.7 Second- and Third-Difference Series](#37-second--and-third-difference-series)
  - [3.8 Mixed and Alternating Series](#38-mixed-and-alternating-series)
  - [3.9 Two-Series-in-One (Interleaved Series)](#39-two-series-in-one-interleaved-series)
  - [3.10 Rule-of-the-Form $ax+b$ Series](#310-rule-of-the-form-axb-series)
  - [3.11 Missing Numbers in Figures](#311-missing-numbers-in-figures)
  - [3.12 Symbol-Based Reasoning](#312-symbol-based-reasoning)
  - [3.13 Multi-Step Numerical Puzzles](#313-multi-step-numerical-puzzles)
  - [3.14 Traps and Misleading Patterns](#314-traps-and-misleading-patterns)
- [Part 4 — Method Sheet: What to Do in the Exam](#part-4--method-sheet-what-to-do-in-the-exam)
- [Part 5 — Practice Questions (Q1–Q56)](#part-5--practice-questions-q1q56)
- [Part 6 — Complete Solutions](#part-6--complete-solutions)
- [References](#references)

---

# Part 0 — What Analytical Aptitude Is, and How GATE Tests It

## 0.1 The Three Skills in This Section

The syllabus line is short. It has three parts, and each part is a different skill:

| Syllabus phrase | What it asks you to do | Where it appears in this chapter |
|---|---|---|
| Logic: deduction | Start from statements given as true, and find what **must** follow | Part 1, §1.4 |
| Logic: induction | Look at examples or evidence, and find what **probably** follows, or what rule they suggest | Part 1, §1.5 |
| Analogy | Find the relationship inside one pair, and apply the same relationship to a new pair | Part 2 |
| Numerical relations and reasoning | Find the rule behind a list of numbers or a number figure | Part 3 |

The syllabus also mentions logic broadly. That brings in the supporting vocabulary — statements, premises, conclusions, assumptions, arguments, fallacies — which §1.2 to §1.11 explain from the start.

## 0.2 What "Reasoning" Means, and Why It Is Tested

A **reasoning** question gives you some information and asks you to produce a *new* piece of information that the given information supports. That is all it is. No memorised fact will help you. You must move from what is given to what follows.

Here is the difference between a memory question and a reasoning question:

> **Memory question:** "What is the capital of France?" — You either know it or you do not.
>
> **Reasoning question:** "Amit lives in the capital of France. Which city does Amit live in?" — You must *use* the first sentence to reach "Paris".

GATE tests reasoning because an engineer or a data scientist constantly must do exactly this: read a set of facts, a specification, or a result table, and then decide what conclusion is justified. A person who concludes too much makes wrong decisions. A person who concludes too little cannot act. The exam checks that you can find the exact boundary between the two.

A second reason: reasoning questions are **language-independent mathematics**. They need no formula and no calculator. So they are cheap to set and hard to guess, which makes them attractive to an examiner.

## 0.3 How the Questions Look

In GATE General Aptitude, the question types you will meet are:

1. **Multiple choice (MCQ)** — four options, exactly one correct. Negative marking applies.
2. **Multiple select (MSQ)** — more than one option can be correct. No negative marking for MSQ.
3. **Numerical answer type (NAT)** — you type a number. No negative marking, and no options to check against.

For this section, MCQs are the most common. NAT questions appear mostly in the numerical-part (sequences, puzzles). Two consequences follow, and both matter:

- In an **MCQ**, the four options are extra information. Always test your rule against all four options before you answer. This is the single biggest time-saver in analogy and series questions.
- In an **NAT**, no options exist, so the pattern must be unambiguous. If two rules fit, the simplest rule is the intended one (this is explained in §3.14).

A note on honesty about weightage: this document will not claim a number of marks for this section. The official syllabus does not give a per-topic mark split, and inventing one would be a guess. What is certain is that General Aptitude is a fixed part of the paper (it carries a fixed share of the total marks, set out in the official GATE information brochure for your year), and that Analytical Aptitude is one of its four named sections. Check the current brochure on the official GATE 2027 website (see References) for the exact mark distribution in your exam year.

## 0.4 The Universal Four-Step Method

Every question in this chapter — logic, analogy, series, puzzle — yields to the same four steps. Learn the steps now; the rest of the chapter is detail.

```mermaid
flowchart TD
    A["STEP 1 — Read the question and mark what is GIVEN"] --> B["STEP 2 — Name the TYPE of question: deduction / induction / analogy / series / figure"]
    B --> C["STEP 3 — Find the RULE or the RELATIONSHIP, and say it out loud in one sentence"]
    C --> D["STEP 4 — Apply the rule, then CHECK it against all options or against the given data"]
    D --> E{Does the rule fit every given item?}
    E -- No --> F["Reject the rule. Try the next simplest rule."]
    F --> C
    E -- Yes --> G["Mark the answer"]
```

Why step 4 exists: most wrong answers in these questions come from a rule that fits *some* of the data. For example, in the series $2, 3, 5, 9, 17$ a student may see $2+1=3$, $3+2=5$ and conclude "add $1,2,3,4$", giving $9+3=12 \ne 9$. The rule fails on the third step, so it is dead. Checking the rule against **every** term is not optional.

---

# Part 1 — Logical Reasoning

## 1.1 Introduction: What Logic Is For

### What logic is

**Logic** is the study of which conclusions follow from which starting information. It is not the study of what is true in the world. It is the study of *connections*: if these sentences are true, what else must be true?

That distinction is the heart of the whole chapter, so here it is again in a sharper form:

- **Truth** is a property of a single sentence. "All fishes can fly" is false.
- **Validity** is a property of a *link* between sentences. "All fishes can fly; a shark is a fish; therefore a shark can fly" is a **valid** link, even though the sentences are false.

A valid link with false parts still gives a false result, so why care? Because in the exam you are almost never asked "is this true in the real world?" You are asked "does the conclusion follow?" Those are different questions, and mixing them up is the number-one error in this section.

### Why we need it

Three reasons, all practical:

1. **To avoid being misled.** Advertisements, news headlines and political speeches are full of arguments that look correct but are not. Logic gives you the vocabulary to point at the exact broken step.
2. **To reason about systems.** In computer science, "if the input is valid then the program returns a result" is a logical statement. Debugging is largely the art of finding the step where an argument fails.
3. **To reason about evidence.** In data science you constantly move from observations to general claims. Induction (§1.5) is exactly that move, and knowing its limits is the difference between a careful analyst and an overconfident one.

### Where it appears in the exam

- Given two or three statements, choose the conclusion that follows.
- Given an argument, choose the assumption it rests on.
- Given a passage, decide whether a proposed conclusion is valid, invalid, or merely possible.
- Given an argument, name or identify the fallacy.
- Given "P only if Q"-type sentences, deduce what must hold.

### The problem logic solves

Logic solves the problem of **disagreement**. If two people accept the same facts but reach different conclusions, at least one of them made an invalid step. Logic lets you find that step without shouting.

---

## 1.2 Statements, Premises, Conclusions

### Prerequisites: what a sentence must do to be a statement

In logic, a **statement** (also called a **proposition**) is a sentence that is either true or false — not both, and not "neither".

| Sentence | Statement? | Why |
|---|---|---|
| "Delhi is in India." | Yes | True. |
| "Delhi is in Nepal." | Yes | False, but still a statement. |
| "Close the door." | No | A command. Neither true nor false. |
| "What time is it?" | No | A question. |
| "Wow!" | No | An exclamation. |
| "This sentence is false." | No (in this course) | It can be neither consistently true nor false. Such self-referential puzzles are outside the syllabus. |

Notice: **false sentences are still statements.** This is where beginners slip. Logic does not filter out falsehood at the door; it tracks it.

### Premise

A **premise** is a statement offered as a *reason* to accept something else. It is the starting information. Premises are also called *given statements*, *evidence*, or *data*.

### Conclusion

A **conclusion** is the statement that the premises are supposed to support. It is the destination.

### Indicator words: how to find premises and conclusions in a paragraph

Examiners write arguments in ordinary prose, so you must locate the parts. English gives you signposts:

| Words that usually introduce a **premise** | Words that usually introduce a **conclusion** |
|---|---|
| because, since, for, as, given that, in view of, firstly, secondly | therefore, hence, thus, so, consequently, it follows that, we may conclude that, accordingly |

**Example.** *"Since every square is a rectangle, and every rectangle has four sides, therefore every square has four sides."*

- Premise 1: Every square is a rectangle.
- Premise 2: Every rectangle has four sides.
- Conclusion: Every square has four sides.
- The words "since" and "therefore" point to each part.

### A warning about "therefore" in real life

Sometimes writers state a conclusion first and give reasons afterwards: *"The library should stay open later, because students have no quiet place to study at night."* Here the word "because" comes second, but the conclusion is the *first* sentence. So do not simply follow the order of sentences. Look for the word that marks the direction of support.

### Facts, opinions and hypotheses

A statement may be a fact ("Water boils at 100 °C at sea level"), an opinion ("This is the best college"), or a hypothesis ("There is life on Mars"). Logic treats all three identically: they are just statements that may be true or false. Which one is *actually* true is a separate question, and the exam usually tells you to accept the given statements as true.

> **Exam convention.** When a question says "Assume the statements are true", you must not argue with them, even if you know them to be false. Bullet points often start with "In the question below, the given statements are to be taken as true." Follow that instruction, always.

---

## 1.3 Arguments

### Definition

An **argument** is a group of statements in which some (the premises) are claimed to support another (the conclusion).

Two facts follow from that definition and both are examinable:

1. An argument needs **at least one premise and exactly one conclusion**. A single sentence is not an argument.
2. An argument is not the same as a *quarrel* or a *dispute*. In everyday English "he started an argument" means a fight. In logic, an argument can be calm and friendly; it is simply a piece of reasoning.

### The anatomy of an argument

```
        PREMISES                     INFERENCE                CONCLUSION
   (given information)  ------->  (the step you take)  ------->  (what you claim)
   "All humans are mortal"                                     "Socrates is mortal"
   "Socrates is a human"
```

Draw this picture every time you analyse a question. Then ask the only two questions that ever matter:

- **Question A (structure):** If the premises were true, would the conclusion *have to* be true? If yes → the argument is **valid**. If no → it is **invalid**. This is deduction.
- **Question B (support strength):** If the premises are true, how *likely* is the conclusion? Highly likely → **strong induction**. Weakly likely → **weak induction**. This is induction.

Notice that Question A never asks whether the premises are actually true. This is the single most important convention in the whole chapter.

### "Argument" versus "explanation"

An explanation also has a "because", but it does not try to prove anything. It tries to tell you why something happened.

- **Argument:** "The road must be wet, because it rained all night." (Reasoning towards a claim.)
- **Explanation:** "The road is wet because it rained all night." (Takes the wetness as already known, and gives the cause.)

The same words can serve both. The test is: **is the second half offered as proof of the first, or as a cause of the first?** GATE questions on this distinction are rare, but the confusion causes many errors in the "assumption" questions in §1.7.

### Descriptive versus prescriptive premises

Another small distinction that examiners use. A **descriptive** premise says what *is* the case. A **prescriptive** (or normative) premise says what *ought* to be the case. A valid deduction cannot create a prescriptive conclusion from purely descriptive premises. So:

> "Corporal punishment is used in many schools. Therefore, it should be used in all schools."

This is invalid: the premises describe, the conclusion prescribes. To reach "should", you need a hidden prescriptive premise such as "Whatever is common is right". That hidden premise is exactly what §1.7 calls an assumption.

---

## 1.4 Deductive Reasoning

### A. Introduction

**Deduction** (adjective: **deductive**) is reasoning in which the conclusion is *guaranteed* by the premises. If you accept the premises, you have no choice about the conclusion. There is no "probably" in deduction.

Where is it used? In mathematics (every proof is deductive), in programming (type checking, loop invariants), in law (applying a statute to facts), and in every GATE question of the form "which conclusion necessarily follows".

The problem it solves: it lets you transfer certainty. If the starting facts are certain, the conclusion is certain too, and no further evidence is needed.

### B. Prerequisites

You need only §1.2 and §1.3: you must be able to pick out premises from a conclusion. Nothing else.

### C. Intuitive explanation

Think of a **funnel**. You pour in wide facts at the top; a narrower fact comes out at the bottom. Nothing new is *invented*; the conclusion was already hidden inside the premises. In deduction you only **unpack** information that was already there.

A second analogy: a **vending machine**. Insert a valid coin (true premises) and the machine *must* deliver the item (the conclusion). There is no chance of a different outcome.

A third, closer analogy for a computer science student: deduction is like **function evaluation**. The premises are the inputs and the rule; the conclusion is the output computed by the rule. Given the same inputs, the output is fixed.

### D. Formal explanation

**Definition (validity).** An argument is **valid** if it is impossible for all its premises to be true while its conclusion is false. Otherwise it is **invalid**.

Unpack that sentence, because each word is load-bearing:

- "impossible" = in no possible situation, not just in the actual one.
- "all its premises true" = every single premise, not just one.
- "while the conclusion is false" = a situation where the conclusion fails.

So an argument is valid exactly when there is **no counterexample situation** — no situation in which the premises hold and the conclusion fails.

**Definition (soundness).** An argument is **sound** if it is (i) valid and (ii) all its premises are actually true.

Validity and soundness are different, and the table below shows the four possible combinations. Note that only sound arguments give you a guaranteed-true conclusion. But the exam almost always asks about **validity**, because validity is a structural property that you can check without knowing any facts.

| | All premises true | At least one premise false |
|---|---|---|
| **Valid** | Sound. Conclusion is true. | Valid but unsound. Conclusion may be false. |
| **Invalid** | Unsound. Conclusion may still be *accidentally* true. | Unsound. Conclusion may be false. |

The bottom-left cell is the trap. An invalid argument can have a true conclusion. Example:

> "All cats are animals. Some animals are black. Therefore all cats are black."

Invalid, yet the conclusion "all cats are black" is false in reality, so the argument happens to end badly — but try instead "All dogs are animals. Some animals are furry. Therefore all dogs are furry" — invalid argument, and the conclusion is *true*. Truth of the conclusion does not repair an invalid argument.

### E. Forms and their derivation

Many arguments share a shape. Logic names the shapes, and once you know a shape you can judge any argument of that shape without thinking about its content. These named shapes are formally called **argument forms** or **rules of inference**.

Let $P$ and $Q$ stand for any statements. The symbol $\to$ means "if … then", read as **implication**: $P \to Q$ means "if $P$ then $Q$".

#### (i) Modus ponens — "the mode that affirms"

$$
\frac{P \to Q,\quad P}{\therefore Q}
$$

The line means "from the statements above, infer the statement below". Read it as: *If P then Q. P is true. Therefore Q.*

Why is it valid? Because $P \to Q$ says precisely that the situation "$P$ true and $Q$ false" cannot occur. Premise 2 says $P$ is true. So the forbidden situation would need $P$ true and $Q$ false — but $Q$ false is not allowed. Therefore $Q$ is true.

**Example.** "If it rains, the ground gets wet. It is raining. Therefore the ground is getting wet." Valid.

#### (ii) Modus tollens — "the mode that denies"

$$
\frac{P \to Q,\quad \lnot Q}{\therefore \lnot P}
$$

The symbol $\lnot$ means **not**.

Why valid? Same forbidden situation. If $P$ were true, then $Q$ would be true (by $P \to Q$). But premise 2 says $Q$ is false. Contradiction. So $P$ cannot be true; hence $\lnot P$.

**Example.** "If it rains, the ground gets wet. The ground is not wet. Therefore it is not raining." Valid.

Note the asymmetry: from $P \to Q$ and $\lnot Q$ you *can* conclude $\lnot P$, but from $P \to Q$ and $Q$ you *cannot* conclude $P$. That invalid shape is discussed below.

#### (iii) Hypothetical syllogism — chaining

$$
\frac{P \to Q,\quad Q \to R}{\therefore P \to R}
$$

"Chain" reasoning. If rain implies wet ground, and wet ground implies slippery roads, then rain implies slippery roads.

#### (iv) Disjunctive syllogism — eliminating an alternative

$$
\frac{P \lor Q,\quad \lnot P}{\therefore Q}
$$

The symbol $\lor$ means **or** (in the inclusive sense: at least one). If at least one of $P$, $Q$ holds, and $P$ fails, then $Q$ must hold.

**Example.** "The fault is in the cable or in the router. It is not in the cable. Therefore it is in the router."

#### (v) Contrapositive

From $P \to Q$ you may always infer $\lnot Q \to \lnot P$. These two are **logically equivalent**: they are true in exactly the same situations.

$$
(P \to Q) \;\equiv\; (\lnot Q \to \lnot P)
$$

You can verify this with a **truth table** — a table that lists every possible combination of true/false for the parts and computes the truth value of the whole. Writing T for true and F for false:

| $P$ | $Q$ | $P \to Q$ | $\lnot Q$ | $\lnot P$ | $\lnot Q \to \lnot P$ |
|---|---|---|---|---|---|
| T | T | T | F | F | T |
| T | F | F | T | F | F |
| F | T | T | F | T | T |
| F | F | T | T | T | T |

Columns 3 and 6 are identical. That is what "logically equivalent" means: same truth value in every row.

The **converse** $Q \to P$ is *not* equivalent to $P \to Q$, and neither is the **inverse** $\lnot P \to \lnot Q$. Check row 3 ($P$ false, $Q$ true): then $P \to Q$ is T but $Q \to P$ is F. So they are different.

Summary of the four related forms, with the running example "If it rains, the ground is wet":

| Name | Form | Example | Equivalent to original? |
|---|---|---|---|
| Original | $P \to Q$ | If it rains, the ground is wet. | — |
| Converse | $Q \to P$ | If the ground is wet, it rained. | **No** |
| Inverse | $\lnot P \to \lnot Q$ | If it does not rain, the ground is not wet. | **No** |
| Contrapositive | $\lnot Q \to \lnot P$ | If the ground is not wet, it did not rain. | **Yes** |

The converse example is false in real life: a water tanker could wet the ground. This is exactly why the converse is not a valid inference.

#### (vi) Categorical syllogism

A **categorical statement** says something about the members of a category. There are four standard shapes; here $A$ and $B$ are categories:

| Name | Form | English | Diagram |
|---|---|---|---|
| Universal affirmative (A) | All $A$ are $B$ | All dogs are animals. | $A$ inside $B$ |
| Universal negative (E) | No $A$ are $B$ | No dogs are reptiles. | $A$ and $B$ disjoint |
| Particular affirmative (I) | Some $A$ are $B$ | Some students are singers. | overlap exists |
| Particular negative (O) | Some $A$ are not $B$ | Some students are not singers. | part of $A$ outside $B$ |

Now draw each as a picture. A category is a circle, and "inside" means "is a member of":

```
   ALL A ARE B                 NO A ARE B
   _______________            _______     _______
  /      ___      \          /       \   /       \
 |      /   \      |        |    A    | |    B    |
 |     |  A  |     |         \_______/   \_______/
 |      \___/      |           (no overlap)
  \_______________/
        B
```

```
   SOME A ARE B                SOME A ARE NOT B
   _______     _______         _______     _______
  /       \   /       \       /       \   /       \
 |    A    | |    B    |     |    A    | |    B    |
  \_______/   \_______/      |  shaded |  \_______/
        \___/                 \_______/
      (they overlap)         (this part of A is outside B)
```

With these pictures you can decide a syllogism in seconds. **Rule:** draw the premises so that they are *consistent*, allowing every possible arrangement the premises permit; then check whether the conclusion is true in *every* such drawing. If yes, valid.

**Example.** Premises: All dogs are mammals. All mammals are animals. Conclusion: All dogs are animals.

```
Animals:   ____________________________
          /  Mammals:  ______________  \
         |            /   Dogs:     \  |
         |           |    ______     | |
         |           |   /      \    | |
         |           |  |  dogs  |   | |
         |           |   \______/    | |
         |            \_____________/  |
          \___________________________/
```

Dogs sit inside mammals, mammals inside animals, so dogs are inside animals. The conclusion cannot fail. **Valid.**

**Example (the classic trap).** Premises: All dogs are mammals. Some mammals are black. Conclusion: Some dogs are black.

Here is a drawing that makes both premises true and the conclusion false:

```
  Mammals: ______________________
          /          ___         \
         |          /   \         |
         |         | dogs |       |   <- all of it non-black
         |          \___/         |
         |    *** black ones ***  |
          \______________________/
```

The premises hold, yet no dog is black. So the conclusion does not follow. **Invalid.**

### F. The two famous invalid forms

These two appear again and again in exams. Learn to recognise them by shape.

**(a) Affirming the consequent.**

$$
\frac{P \to Q,\quad Q}{\therefore P}\qquad\text{(INVALID)}
$$

"All rain makes the ground wet. The ground is wet. Therefore it rained." Invalid: a tanker could have wet the ground.

**(b) Denying the antecedent.**

$$
\frac{P \to Q,\quad \lnot P}{\therefore \lnot Q}\qquad\text{(INVALID)}
$$

"If you score 90%, you get a prize. You did not score 90%. Therefore you get no prize." Invalid: the prize may have other routes.

The cure for both is mechanical: **write the rule in the form "if $P$ then $Q$", then check that what you have is exactly $P$ (→ infer $Q$) or exactly $\lnot Q$ (→ infer $\lnot P$). Anything else is a guess, not a deduction.**

### G. Worked examples in deduction

**Example 1 (basic).** Statements: All metals conduct electricity. Copper is a metal. Conclusion: Copper conducts electricity.

Step 1: Form: All $A$ are $B$; $x$ is $A$; therefore $x$ is $B$. This is the "all" version of modus ponens. Step 2: It is a valid form, and $x$ = copper, $A$ = metal, $B$ = conductor. Step 3: The premises are assumed true, so the conclusion holds. **Valid.**

**Example 2 (intermediate).** Statements: No honest person cheats. Some students cheat. Conclusion: Some students are not honest.

Step 1: "No honest person cheats" means honest and cheat never meet: the sets are disjoint. Step 2: "Some students cheat" gives us at least one student $s$ who cheats. That $s$ cannot be honest, because honest people never cheat. Step 3: So $s$ is a student and is not honest, i.e. some students are not honest. **Valid.**

**Example 3 (GATE-level style, three premises).** Statements:
(i) If the software is tested, it is reliable.
(ii) The software is reliable only if the requirements are frozen.
(iii) The requirements are not frozen.

Question: Which conclusion follows?

Step 1: Translate (i) as $\text{tested} \to \text{reliable}$. Step 2: "A only if B" means $A \to B$ (see §1.8). So (ii) is $\text{reliable} \to \text{frozen}$. Step 3: Chain them: $\text{tested} \to \text{reliable} \to \text{frozen}$, i.e. $\text{tested} \to \text{frozen}$. Step 4: (iii) says $\lnot \text{frozen}$. By modus tollens on the chain, $\lnot \text{tested}$. **Conclusion: the software is not tested.**

Note what does *not* follow: "the software is not reliable" does follow here (because reliable → frozen and frozen is false, so reliable is false), but "the software is tested and unreliable" does not. Write out what you need, and check each option separately.

**Example 4 (tricky).** Statements: Every student who passes the exam gets a certificate. Ravi did not get a certificate.

Naive answer: "Ravi did not pass the exam." That is correct — by modus tollens with $P = $ passes, $Q = $ gets certificate. But now change premise 2 to "Ravi got a certificate". Then you may **not** conclude "Ravi passed", because nothing says certificates are given *only* to passers — Ravi might have received one for a competition. Unless the sentence said "gets a certificate **only if** he passes", the converse fails. This is the most common single error in this chapter.

---

## 1.5 Inductive Reasoning

### A. Introduction

**Induction** (adjective: **inductive**) is reasoning in which the premises make the conclusion *probable* but not certain. You generalise, predict, or explain. The conclusion goes *beyond* the information given.

Where is it used? In science (from experiments to laws), in medicine (from trials to treatment), in machine learning (from training data to a model), in daily life (from past sunrises to tomorrow's sunrise), and in the "analogy" and "series" parts of this exam, which are induction in miniature: you see several instances of a pattern and predict the next one.

The problem it solves: the world gives us samples, not guarantees. Induction is how we act sensibly on incomplete information.

### B. Prerequisites

§1.2 and §1.3 again, plus the idea from §1.4 that validity is about structure. The new ingredient is the notion of *strength*: how much support the premises give.

### C. Intuitive explanation

Deduction is a funnel that narrows. Induction is a **widening funnel**: you pour in a few observations and out comes a broad general claim.

```
                 observations: the sun rose on Mon, Tue, Wed ...
                              |
                              v
        general claim: the sun rises every day
                              |
                              v
        prediction: the sun will rise tomorrow
```

The general claim contains more than the observations. That extra content is the "risk" of induction. It might be wrong, and no amount of past data can prove it right. The philosopher David Hume made this point sharply in the 18th century: induction itself cannot be justified deductively without assuming that the future resembles the past, which is itself an inductive assumption. You do not need Hume for GATE, but the practical lesson is examinable: **inductive conclusions are always open to a counterexample.**

### D. Formal explanation

**Definition (inductive strength).** An inductive argument is **strong** if, assuming the premises are true, the conclusion is highly likely. It is **weak** if the conclusion remains unlikely. Strength comes in degrees; there is no sharp line, unlike validity.

Four standard inductive patterns:

**(1) Generalisation.** From a sample to a whole population.
*"In a random sample of 500 voters, 62% support the bill. Therefore about 62% of all voters support it."*
Strong **if** the sample is random and large enough. Weak if the sample is self-selected (for example, people who chose to answer an online poll) — that is the classic *biased sample* error.

**(2) Prediction.** From past regularity to a future case.
*"Every observed emu has been flightless; the next emu will be flightless."*

**(3) Argument from analogy.** From similarity in known respects to similarity in a new respect.
*"This drug worked in mice; it will probably work in humans."*
Strength depends on how relevant the similarities are. Mice and humans share much physiology (relevant) but differ in metabolism (relevant too), so the argument is moderate, not strong.

**(4) Inference to the best explanation.** Choose the hypothesis that best explains the evidence.
*"The floor is wet, the window is open, and there are water marks on the sill. Best explanation: it rained in."*
This is the pattern used by doctors, detectives and debuggers. It is inductive: a better explanation may appear later.

**Definition (counterexample).** A single case that contradicts a general claim. In induction, one counterexample *destroys* a universal generalisation, no matter how many confirming cases exist. "All swans are white" survived thousands of observations and died with one black swan in Australia.

That asymmetry — a million confirmations give probability, one exception gives refutation — is the most important practical fact about induction, and examiners test it directly.

### E. Worked examples in induction

**Example 1 (basic).** "The last four buses arrived late. The next bus will arrive late." Inductive prediction. Reasonable but not certain; a strong argument if the lateness had a persistent cause (road work), weak if the four late buses were during a festival week only.

**Example 2 (intermediate — sample bias).** "A survey of readers of a fitness magazine found that 80% exercise daily. Therefore 80% of adults exercise daily." The sample is not representative: magazine readers are already interested in fitness. This is *biased sample* / *hasty generalisation*. The correct conclusion is only about that readership.

**Example 3 (GATE-level — deduction or induction?).** "The first 1000 digits of $\pi$ contain no run of seven 7s. Therefore $\pi$ contains no such run."

This is induction, and it is *weak* despite 1000 confirming cases, because $\pi$ is infinite and the property is about all of it. A proof needs mathematics, not counting. If the question asks "the argument is", the answer is "inductive and weak", not "deductive".

**Example 4 (tricky — the trap of "proves").** "Ten experiments confirmed the theory. Therefore the theory is proved."

Answer: invalid as a deduction. Experiments can *support* a theory, never prove it, because the next experiment can refute it. If an option says "the theory is proved", it is almost always wrong; the correct option will say "the theory is supported" or "the evidence increases confidence".

---

## 1.6 Deduction vs Induction: A Side-by-Side View

| Feature | Deduction | Induction |
|---|---|---|
| Direction | General → specific (unpacking) | Specific → general (widening) |
| Conclusion strength | **Certain**, if premises true | **Probable** only |
| Can the conclusion add new information? | No | Yes |
| Judged by | Valid / invalid | Strong / weak |
| Effect of new evidence | None; validity is fixed by form | Changes strength |
| One counterexample | Shows a premise is false, not the form | Destroys a universal conclusion |
| Typical wording | "must", "necessarily", "it follows that" | "probably", "likely", "tends to", "suggests" |
| Classic example | All men are mortal; Socrates is a man; ∴ Socrates is mortal | Every observed raven is black; ∴ all ravens are black |

```mermaid
flowchart TD
    S["A piece of reasoning"] --> Q1{"If the premises are true,<br/>can the conclusion still be false?"}
    Q1 -- "No, impossible" --> D["DEDUCTIVE — check the FORM.<br/>Valid or invalid."]
    Q1 -- "Yes, possible" --> I["INDUCTIVE — check the STRENGTH.<br/>Strong or weak."]
    D --> D2["Then ask: are the premises true?<br/>If yes: sound."]
    I --> I2["Then ask: is the sample representative<br/>and the analogy relevant?"]
```

**A GATE-specific warning.** Many questions ask "Which of the following is an example of inductive reasoning?" Students lose marks by choosing a sentence that merely *sounds* like science. Use the mechanical test in the flowchart: could the conclusion be false while all premises are true? If yes, it is inductive, whatever the subject matter.

**Why both matter to a data scientist.** Deduction is the logic of *proof* (a theorem, a type system, a correctness argument). Induction is the logic of *learning* (a model fitted to data). A machine-learning model is an inductive generalisation: it predicts beyond the training set and can always be wrong there. This is why "the model has 99% training accuracy" does not prove it will work on new data — the same sample-bias reasoning as Example 2 above.

---

## 1.7 Assumptions

### A. Introduction

An **assumption** is a statement that is not stated in the argument, but is *needed* for the argument to work. It is the hidden load-bearing wall.

Why do we need the concept? Because arguments in real prose leave things out. The exam asks you to find the missing piece. In GATE, the usual question is: *"Which of the following is an assumption made in the argument above?"*

### B. Intuitive explanation

Imagine a table with a missing leg. The top looks fine until you put weight on it. An assumption is that missing leg: unmentioned, but necessary for the conclusion to stand.

**Example.** "You should buy this laptop; it has the longest battery life in its price range."

What is hidden? That **battery life matters to you**. If you only ever use it plugged in, the argument collapses. The argument also assumes that the price range is one you can afford, and that the battery-life claim is accurate. All three are assumptions; the first is the most essential.

### C. Formal explanation and the negation test

**Definition.** A statement $A$ is a **necessary assumption** of an argument if the argument fails (its conclusion no longer follows) when $A$ is false.

That definition gives a mechanical test, and it is the best tool in this section:

> **The Negation Test.** Negate the candidate assumption. If the argument still works, the candidate is **not** an assumption. If the argument falls apart, it **is** one.

**Worked use of the test.** Argument: "Recycling paper saves trees, so we should recycle paper."

Candidate 1: "Trees are worth saving." Negate: "Trees are not worth saving." Now "saves trees, so we should recycle" fails, because saving trees is no longer a reason to act. So this **is** an assumption.

Candidate 2: "Recycling paper is easy." Negate: "Recycling paper is hard." The argument "saves trees, so we should recycle" still has its force (it may be outweighed, but it is not broken). So this is **not** a necessary assumption.

### D. Types of assumption

| Type | Meaning | Test |
|---|---|---|
| **Necessary assumption** | Without it, the conclusion fails | Negation test as above |
| **Sufficient assumption** | With it, the conclusion definitely follows | Add it; does the conclusion become certain? |
| **Hidden premise** | An unstated general rule the argument uses | Ask "what general rule is being applied?" |
| **Explicit but unstated definition** | The argument silently fixes the meaning of a term | Ask "does a word shift meaning mid-argument?" |

The last one is called **equivocation** and is a fallacy (§1.11).

### E. Worked examples

**Example 1 (basic).** "The new teaching method raised average marks from 60 to 70, so all schools should adopt it."

Assumption: the rise was caused by the method, not by something else (an easier paper, a better cohort, more teaching hours). Negate that and the argument dies. This assumption is exactly the "cause and effect" issue of §1.9.

**Example 2 (intermediate).** "Since the metro reduces travel time, the city should build more metro lines."

Hidden premises: (a) reduced travel time is a benefit worth the cost; (b) the city can afford the construction; (c) the new lines will also reduce travel time. Any of these, negated, weakens the argument. In an MCQ, the option that matches one of these is the answer; options that merely *restate* the premise ("the metro reduces travel time") are never assumptions, because an assumption must be *unstated*.

**Example 3 (GATE-level).** "Applicants who submit their forms online are processed faster than those who submit paper forms. Therefore, to reduce processing delays, all applicants should be forced to apply online."

Two assumptions hide here. First: the speed difference is caused by the *medium*, not by the *types of applicants* who choose online (perhaps online applicants are younger and fill forms correctly, which is what makes processing fast). Second: forcing everyone online will not create new delays (for example, from people who cannot use computers). The option that captures either is correct. Notice how the same "correlation is not causation" idea from §1.9 reappears — the topics in this chapter are not separate boxes.

---

## 1.8 Necessary and Sufficient Conditions

### A. Introduction

This is the most examinable piece of pure logic in General Aptitude, because it changes the meaning of a sentence completely depending on one word.

- **"A is necessary for B"** — you cannot have $B$ without $A$.
- **"A is sufficient for B"** — having $A$ is enough to get $B$.

### B. Intuitive explanation

Think of **rain** and **wet ground**.

- Rain is **sufficient** for a wet ground: if it rains, the ground is wet. (The ground is wet *whenever* it rains.)
- Rain is **not necessary** for a wet ground: a water tanker can wet the ground too.
- Oxygen is **necessary** for fire: no oxygen, no fire. But oxygen is **not sufficient**: oxygen alone does not start a fire; you also need fuel and heat.

This example shows the two conditions are independent. A thing can be necessary, sufficient, both, or neither.

### C. Formal explanation

Let $A$ and $B$ be conditions (properties or events). Write $A \to B$ for "if $A$ then $B$".

- **$A$ is sufficient for $B$** iff $A \to B$.
- **$A$ is necessary for $B$** iff $B \to A$, equivalently $\lnot A \to \lnot B$.

Check the second line with oxygen: "fire → oxygen", i.e. there is no fire without oxygen. Right.

So the two conditions are **converses** of each other. That single fact answers most exam questions:

| English sentence | Logical form | What you may conclude |
|---|---|---|
| If $A$ then $B$ | $A \to B$ | $A$ is sufficient for $B$; $B$ is necessary for $A$ |
| $A$ only if $B$ | $A \to B$ | same as above |
| $A$ if $B$ | $B \to A$ | $B$ is sufficient for $A$ |
| $A$ is necessary for $B$ | $B \to A$ | — |
| $A$ is sufficient for $B$ | $A \to B$ | — |
| $A$ unless $B$ | $\lnot B \to A$, equivalently $\lnot A \to B$ | $B$ is necessary for $\lnot A$ |
| $A$ if and only if $B$ | $A \leftrightarrow B$ | both directions |

The three entries that decide most marks are worth repeating slowly:

1. **"$A$ only if $B$"** means $A \to B$: $B$ is **necessary** for $A$. (You get admission *only if* you qualify → no qualification, no admission.)
2. **"$A$ if $B$"** means $B \to A$: $B$ is **sufficient** for $A$.
3. **"$A$ unless $B$"** means "if not $B$, then $A$": the exception $B$ is the only escape from $A$.

A memory aid: **"only if" points backwards.** The clause after "only if" is the *necessary* one, and it sits on the right of the arrow.

### D. Worked examples

**Example 1 (basic).** "Being a square is sufficient for being a rectangle." True: every square is a rectangle. "Being a rectangle is necessary for being a square." Also true, and it is the same fact stated the other way.

**Example 2 (intermediate).** "Passing the written test is necessary but not sufficient for getting a driving licence." Consequences: fail the test → no licence (modus tollens). Pass the test → licence *not* guaranteed (denying the antecedent is invalid here).

**Example 3 (GATE-level).** "A number is divisible by 6 only if it is divisible by 3."

Which is true?
(a) Divisible by 3 is sufficient for divisible by 6.
(b) Divisible by 3 is necessary for divisible by 6.
(c) Divisible by 6 is necessary for divisible by 3.
(d) The sentence says nothing about necessity.

Step 1: "$A$ only if $B$" with $A$ = divisible by 6, $B$ = divisible by 3, gives $6 \mid n \to 3 \mid n$. Step 2: That is precisely "$B$ is necessary for $A$", i.e. divisible by 3 is necessary for divisible by 6. That is option **(b)**. Check (a): false — 9 is divisible by 3 but not by 6, so 3-divisibility is not sufficient. Check (c): false — 6-divisibility is *sufficient* for 3-divisibility, and sufficiency plus necessity run in opposite directions.

**Example 4 (tricky).** "Unless the server is rebooted, the update will fail."

Restate: "If the server is not rebooted, the update will fail." So rebooting is **necessary** for the update to succeed — but not sufficient, because the update may fail for other reasons (bad package, no disk space). An option claiming "rebooting guarantees success" is wrong. This is the standard trap.

---

## 1.9 Cause and Effect

### A. Introduction

Much reasoning in the exam is about *why* something happened. The dangerous step is the leap from "these two things happen together" to "one causes the other".

**Correlation** means two things occur together (or vary together). **Causation** means one produces the other. Correlation is necessary for causation, but not sufficient.

### B. Intuitive explanation

Ice-cream sales and drowning deaths rise together every summer. Does ice cream cause drowning? No. A third factor — hot weather — causes both people to buy ice cream and people to swim. Such a third factor is called a **confounder** (a variable that influences both).

```
        hot weather  (confounder)
         /           \
        v             v
  ice-cream sales  ->  drowning deaths
        (correlated, but not cause and effect)
```

### C. The four ways a causal claim can go wrong

| Error | What happens | Example |
|---|---|---|
| **Reverse causation** | The effect is mistaken for the cause | "People who own big houses are richer" — but also, rich people buy big houses. Which way does it run? |
| **Confounding** | A third variable drives both | Ice cream and drowning (weather) |
| **Coincidence** | The pattern is accidental | A stock index and a football team both rise; no link |
| **Selection effect** | The sample itself creates the pattern | Hospital patients who are healthier are discharged early, so long-stay patients look sicker |

### D. How to test a causal claim

Four questions, in order. They also serve as the standard answer options in "which of the following would weaken the argument" questions:

1. **Time order:** Did the supposed cause come before the effect?
2. **Mechanism:** Is there a plausible process by which $A$ produces $B$? (Correlation with no mechanism is suspect.)
3. **Alternative explanation:** Is there a confounder that explains both?
4. **Dose–response:** Does more of $A$ produce more of $B$? A real cause often shows this.

The strongest evidence for causation is a **controlled experiment** (also called a randomised controlled trial): randomly split similar subjects into a group that receives the treatment and a group that does not, and change nothing else. Randomisation distributes confounders evenly between the groups, so a difference in outcome can be attributed to the treatment. This single idea is the reason clinical trials are designed the way they are, and it is the reason "observational studies suggest" is weaker language than "trials show".

### E. Worked example

**Argument.** "Students who eat breakfast score higher marks. Therefore eating breakfast raises marks."

Analysis. Step 1 (time order): plausible. Step 2 (mechanism): plausible (attention, energy). Step 3 (alternatives): many. Students who eat breakfast may come from more organised households, may have more money, may sleep better, may have parents who push them. All of these could raise marks on their own. Step 4 (dose–response): unknown.

**Verdict:** the conclusion is not established; it is a plausible hypothesis. The correct exam answer will say something like "the argument assumes that no other factor explains the difference" — an assumption question in cause-and-effect clothing (§1.7 Example 1).

---

## 1.10 Contradictions and Consistency

### A. Introduction

A **contradiction** is a pair of statements that cannot both be true. A **consistent** set of statements is one in which all of them can be true together. **Inconsistent** means at least two of them cannot.

Why it matters: in logic questions you are often given three or four statements with a condition such as "exactly one is false" or "which pair contradicts each other". You must find the clash.

### B. The three relationships between statements

Let $P$ be any statement.

| Relationship | Meaning | Example | Can both be true? | Can both be false? |
|---|---|---|---|---|
| **Contradictory** | $P$ and $\lnot P$ | "All birds fly" / "Some birds do not fly" | No | No |
| **Contrary** | Two universals that cannot both hold | "All birds fly" / "No birds fly" | No | Yes |
| **Subcontrary** | Two particulars that cannot both fail | "Some birds fly" / "Some birds do not fly" | Yes | No |

The pattern is worth seeing as a square — the traditional **square of opposition**. Vertices are the four categorical statement types from §1.4(E)(vi):

```
                 ALL A ARE B  (A)  <--contrary-->  NO A ARE B  (E)
                    /      \                          /      \
      contradictory/        \        subaltern    /        \contradictory
                  /          \                     /          \
        SOME A ARE B (I) <---subcontrary---> SOME A ARE NOT B (O)
```

Two facts you can read off it and use directly:

- **A and O are contradictory**: if "all $A$ are $B$" is true, "some $A$ are not $B$" is false, and vice versa. Same for **E and I**.
- **A and E can both be false** ("all birds fly" and "no birds fly" are both false, since some birds fly and some do not). So a contradiction is stronger than a mere clash of universals: with a contradiction, *exactly one* of the two is true.

### C. Method for consistency puzzles

1. Write each statement in symbols or in a short form ("B is 2nd").
2. Look for a pair that cannot both hold — that pair must contain the false statement (if the puzzle says one is false).
3. Test each member of the pair against the remaining statements.
4. Confirm that the answer makes **every** statement's status correct.

### D. Worked examples

**Example 1 (contradictory pair).** Three statements about an object $x$, and exactly one of them is true:

(i) $x$ is white. (ii) $x$ is not white. (iii) $x$ is heavy.

Step 1: (i) and (ii) are **contradictory**, so exactly one of them is true. Step 2: That already accounts for the one true statement, so (iii) must be **false**: $x$ is not heavy. Step 3: But we cannot say whether $x$ is white, because either member of a contradictory pair could be the true one. **Result: (iii) is false, and $x$ may or may not be white.** Fixing the contradictory pair first gives one truth value for free — that is the whole method.

**Example 2 (a complete puzzle with a unique answer).** For a positive integer $n$, consider the three statements

(i) $n$ is even. (ii) $n$ is a multiple of 4. (iii) $n$ is odd.

Exactly one of the three is false. Which one, and what can you say about $n$?

Step 1: Note the **implication** between (ii) and (i): if $n$ is a multiple of 4, then $n$ is even. So (ii) cannot be true while (i) is false.

Step 2: Suppose (iii) is true. Then $n$ is odd, so $n$ is not even (so (i) is false) and $n$ is not a multiple of 4 (so (ii) is false). That gives two false statements, which breaks "exactly one is false". So (iii) cannot be true.

Step 3: Therefore (iii) is the false statement, and (i), (ii) are both true. So $n$ is a multiple of 4 — for example $n = 4, 8, 12, \dots$

Step 4: Check the answer: with $n = 8$, statements (i) and (ii) are true and (iii) is false. Exactly one false ✓.

The lesson: **use the implication, not just the pairs.** Here the useful relation was "(ii) implies (i)", which is not a contradiction but still removes a case.

---

## 1.11 Logical Fallacies at a Basic Level

A **fallacy** is a pattern of reasoning that looks convincing but is not valid. Learning a dozen names is useful for two reasons: exams ask you to identify the fallacy in a short argument, and recognising the pattern in your own thinking prevents errors.

| # | Fallacy | What goes wrong | Example | Why it fails |
|---|---|---|---|---|
| 1 | **Ad hominem** ("to the person") | Attacks the speaker, not the claim | "You cannot trust his climate data; he drives a big car." | The claim's truth does not depend on the speaker's habits |
| 2 | **Appeal to authority** | Accepts a claim because an authority said it | "A famous actor says this medicine works." | Acting is not expertise in medicine; even experts can be wrong |
| 3 | **Appeal to popularity** | Accepts a claim because many believe it | "Millions use it, so it must be good." | Popularity is not evidence of truth |
| 4 | **False dilemma (false dichotomy)** | Presents two options when more exist | "Either you support the plan or you want the company to fail." | A third option exists (support it with changes) |
| 5 | **Slippery slope** | Claims a small step leads to an extreme end, with no evidence for the chain | "Allow phones in class and soon no one will study at all." | Each link of the chain needs support |
| 6 | **Circular reasoning (begging the question)** | The conclusion is used as a premise | "This book is true because it says so on page 1." | Assumes what it tries to prove |
| 7 | **Straw man** | Attacks a distorted version of the opponent's claim | "She wants shorter meetings, so she wants no communication at all." | The real claim is untouched |
| 8 | **Hasty generalisation** | Generalises from too small or biased a sample | "Two taxis were rude, so taxi drivers are rude." | Sample size and representativeness |
| 9 | **False cause (post hoc)** | Assumes that because $A$ came before $B$, $A$ caused $B$ | "The rooster crowed, then the sun rose; the crowing caused the sunrise." | Sequence is not causation (§1.9) |
| 10 | **Equivocation** | Uses one word in two senses | "A feather is light. What is light cannot be dark. So a feather cannot be dark." | "Light" changes meaning |
| 11 | **Composition / division** | Assumes the whole has the parts' properties, or the reverse | "Every player is excellent, so the team is excellent." | Team quality also depends on coordination |
| 12 | **Red herring** | Changes the subject | "Why discuss the budget? Think of the children!" | Irrelevant to the claim |
| 13 | **Loaded question** | Presumes an unproven point | "Have you stopped cheating on tests?" | Any answer concedes cheating |
| 14 | **Appeal to ignorance** | Treats absence of proof as proof | "No one has proved ghosts are unreal, so they exist." | Absence of evidence is not evidence of absence |

**How to identify a fallacy in an exam.** Do not hunt for the name first. Instead, ask: *what exactly is the gap between the premises and the conclusion?* Then match the gap to the list. The gap types are:

- gap about the **person** → ad hominem,
- gap about **what others think** → popularity,
- gap about **options** → false dilemma,
- gap about **the chain of events** → slippery slope,
- gap about **the reason given** → circular,
- gap about **the opponent's claim** → straw man,
- gap about **how many cases** → hasty generalisation,
- gap about **order in time** → false cause,
- gap about **word meaning** → equivocation,
- gap about **part and whole** → composition/division,
- gap about **relevance** → red herring.

---

## 1.12 Worked Examples

**Example 1 (basic — valid form).** "All prime numbers greater than 2 are odd. 17 is a prime number greater than 2. Therefore 17 is odd."
Form: All $A$ are $B$; $x$ is $A$; ∴ $x$ is $B$. Valid. Numerical check: 17 is odd, correct.

**Example 2 (intermediate — the hidden converse).** "Anyone who understands recursion can write this function. Meera can write this function. Therefore Meera understands recursion."
Step 1: $P$ = understands recursion, $Q$ = can write this function. Premise 1 is $P \to Q$. Step 2: Premise 2 is $Q$. Step 3: Concluding $P$ from $P\to Q$ and $Q$ is *affirming the consequent*. **Invalid.** Meera may have copied the function.

**Example 3 (GATE-level — mixed).** "Every student who attends all lectures passes. Rahul did not pass. Therefore Rahul did not attend all lectures."
Step 1: $P$ = attends all lectures, $Q$ = passes. Premise: $P \to Q$. Step 2: Premise: $\lnot Q$. Step 3: Modus tollens gives $\lnot P$. **Valid.** This is the mirror image of Example 2, and it is valid precisely because it denies the consequent instead of affirming it.

**Example 4 (tricky — necessity versus sufficiency in words).** "To win the match, it is enough that the team scores more goals than the opponent."
What does "enough" mean here? It means *sufficient*: scoring more goals is sufficient for winning. It follows that a team that scores more goals wins. It does **not** follow that a team that wins must have scored more goals in a way that is immune to rules (a match can be awarded on a penalty decision). Under normal football rules, both directions happen to hold, but from the sentence alone only sufficiency follows. If a question asks what the sentence *guarantees*, choose the sufficiency direction only.

**Example 5 (contradiction hunting).** Statements: (i) If the alarm sounds, the door opens. (ii) The alarm sounded. (iii) The door did not open.
Step 1: (i) and (ii) together imply the door opened (modus ponens). Step 2: That contradicts (iii). So the three statements cannot all be true: the set is **inconsistent**. This is the shape of "which statement must be false" questions.

---

## 1.13 Common Mistakes in Logic Questions

1. **Judging truth instead of validity.** If the question asks whether the conclusion *follows*, do not reject it because you think the premise is factually wrong. Accept the premises as given.
2. **Confusing "valid" with "true".** A valid argument can have a false conclusion if a premise is false.
3. **Affirming the consequent.** From "$P \to Q$" and "$Q$", concluding "$P$". This is the most frequent single error.
4. **Denying the antecedent.** From "$P \to Q$" and "$\lnot P$", concluding "$\lnot Q$".
5. **Reversing "only if".** "$A$ only if $B$" is $A \to B$, not $B \to A$.
6. **Treating "some" as "all" or as "many".** "Some $A$ are $B$" means *at least one*; it says nothing more.
7. **Assuming "some" excludes "all".** If all $A$ are $B$, then it is also true that some $A$ are $B$ (provided $A$ is not empty). In strict logic, "some" is compatible with "all".
8. **Choosing an option that restates a premise.** A restatement is never a conclusion or an assumption; it adds nothing.
9. **Choosing a conclusion that is merely *possible*.** The question usually asks what *must* be true. A possible outcome is not a conclusion.
10. **Ignoring the word "except" or "not".** "Which of the following does NOT weaken the argument" flips the task. Underline negatives.
11. **Not reading the assumption as *unstated*.** If the option appears in the passage, it is not an assumption.
12. **Mixing deduction with induction in the answer.** "Therefore it is proved" is a deduction word; if the reasoning is inductive, the option is wrong.

### Practice for this part

Logic questions Q7, Q8, Q11, Q15, Q28, Q39, Q44, Q51, Q55, Q56 in Part 5 cover these points.

---

# Part 2 — Analogy

## 2.1 What an Analogy Is

### A. Introduction

An **analogy** is a statement that two pairs of things share the same relationship. Written in the standard exam format:

$$
\text{A} : \text{B} :: \text{C} : \text{D}
$$

The symbol "$::$" is read "is to … as … is to". In words: "$A$ is to $B$ as $C$ is to $D$".

The exam gives you three of the four items and asks for the fourth.

- **Verbal analogy:** the items are words. `HAND : GLOVE :: FOOT : ?`
- **Numerical analogy:** the items are numbers. `4 : 16 :: 7 : ?`
- **Letter/character analogy** (a variant of verbal): `AB : CD :: EF : ?`

### B. Why this is tested

Because it tests **relational thinking**. Anyone can memorise a fact; the useful skill is seeing structure. The same skill underlies *learning by analogy* — "this new problem is like the one I solved last week, so the same approach may work" — which is how experienced engineers solve unfamiliar problems.

There is also a deep scientific use: reasoning by analogy produced the idea of the atom (the solar system as a model), the design of aircraft wings (from birds), and neural networks (from neurons). Analogy is not a party trick; it is a tool of invention.

### C. The core principle

**The relationship matters; the objects do not.** Almost any two words are related in some way if you look hard enough. The exam asks for the *most natural, most specific* relationship.

This is why guessing by "feel" fails. "Apple is to fruit" and "apple is to red" are both true; which one you need depends on the pair you must complete. You must find the relationship *inside the complete pair* and then apply exactly that.

---

## 2.2 The Sentence-Bridge Method

This is the single technique you need. It is mechanical, and it works.

### The method

1. Write a **sentence** that connects the first two items and uses up the relationship precisely.
   `PEN : WRITE` → "A pen is used **to** write."
2. Make the sentence **as specific as the pair allows**. Add direction words: *used to*, *is a type of*, *is a part of*, *is made of*, *is the young of*, *is the place where … are kept*, *lacks*.
3. Apply the **same sentence** to the third item, filling in a blank.
   "A knife is used to ___." → cut.
4. **Check the direction.** Subject and object must stay in the same positions. `WRITE : PEN` needs "writing is done **by means of** a pen", which is a different sentence. Getting this backwards is the most common failure.
5. If the sentence does not produce exactly one option, the sentence is too vague. Make it more specific and try again.

### Worked demonstration

`DOCTOR : HOSPITAL :: TEACHER : ?`

- Sentence attempt 1: "A doctor works in a hospital." → "A teacher works in a ___." Options: (a) book (b) school (c) student (d) exam. Answer: school. The sentence was specific enough.

`CAR : GARAGE :: AEROPLANE : ?`

- Sentence: "A car is kept in a garage (when not in use)." → "An aeroplane is kept in a ___." Options: (a) runway (b) airport (c) hangar (d) sky.
- Here **runway** and **airport** are near misses. The sentence "kept in" is what selects **hangar**: an aeroplane is *stored* in a hangar, just as a car is *stored* in a garage. A runway is where it moves; the sky is where it flies. So be careful: a sentence that is *too loose* ("aeroplane is found at an airport") allows two answers. Sharpen it until one option remains.

### The sharpening table

Use these phrase templates to sharpen your sentence. They correspond to the standard relationship types in §2.3.

| If the relation is | Use this sentence template |
|---|---|
| Function | "A ___ is used to ___." |
| Category | "A ___ is a kind of ___." |
| Part–whole | "A ___ is a part of a ___." |
| Material | "A ___ is made of ___." |
| Product | "A ___ produces ___." |
| Container | "A ___ holds ___." |
| Place of work | "A ___ works in a ___." |
| Storage | "A ___ is kept in a ___." |
| Offspring | "A ___ is the young one of a ___." |
| Gender | "A ___ is the male/female form of a ___." |
| Tool–user | "A ___ is used by a ___." |
| Lack | "A ___ has no ___." |
| Degree | "A ___ is a stronger/weaker form of ___." |
| Cause | "A ___ causes ___." |
| Sequence | "A ___ comes before/after ___." |
| Unit | "A ___ is a unit of ___." |

---

## 2.3 Verbal Analogy: The Relationship Catalogue

Learn these sixteen relationships. They cover almost every verbal analogy in competitive exams.

**1. Function (tool → purpose).**
`PEN : WRITE`, `KNIFE : CUT`, `SCISSORS : CUT`, `TELESCOPE : MAGNIFY`, `MICROSCOPE : MAGNIFY SMALL OBJECTS`.
Note that a knife and scissors share a function; when two options both fit the function, look for a further distinction (a knife cuts with one blade; scissors have two).

**2. Category (member → class).**
`ROSE : FLOWER`, `SPARROW : BIRD`, `COPPER : METAL`, `TRIANGLE : POLYGON`.

**3. Part → whole.**
`WHEEL : CAR`, `PAGE : BOOK`, `PETAL : FLOWER`, `FINGER : HAND`.
The reverse direction (whole → part) needs the reversed sentence: `CAR : WHEEL :: BOOK : PAGE`.

**4. Whole → part is not the same as part → whole.** If the given pair is `WHEEL : CAR` (part first), then for `PAGE : ?` you need `BOOK`. If you use the wrong direction you will pick "page : word" and be wrong.

**5. Material (object → what it is made of).**
`RING : GOLD`, `WALL : BRICK`, `WINDOW : GLASS`.

**6. Product (maker → product).**
`BEE : HONEY`, `COW : MILK`, `SPIDER : WEB`, `SILKWORM : SILK`.

**7. Container (container → contents, or the reverse).**
`BOTTLE : WATER`, `BASKET : FRUIT`, `JAR : JAM`.

**8. Place of work or activity.**
`DOCTOR : HOSPITAL`, `TEACHER : SCHOOL`, `CHEF : KITCHEN`, `JUDGE : COURT`.

**9. Storage or home of animals / things.**
`BIRD : NEST`, `BEE : HIVE`, `LION : DEN`, `HORSE : STABLE`, `CAR : GARAGE`.

**10. Offspring (adult → young).**
`DOG : PUPPY`, `CAT : KITTEN`, `COW : CALF`, `HORSE : FOAL`, `SHEEP : LAMB`, `FROG : TADPOLE`, `BUTTERFLY : CATERPILLAR`.
Careful: `BUTTERFLY : CATERPILLAR` is a *life-stage* relation (larva), which is slightly different from "young of the same form". Both are accepted as "young stage", but do not mix them with `HEN : EGG` (adult → what it lays).

**11. Gender pair.**
`KING : QUEEN`, `COCK : HEN`, `BULL : COW`, `RAM : EWE`, `ACTOR : ACTRESS`.
Note `BULL : COW` also works as male/female of cattle, so if the given pair is `BULL : COW`, then `HORSE : MARE` (male : female) fits and `HORSE : FOAL` does not.

**12. Lack or absence (a very common GATE pattern).**
`BLIND : SIGHT`, `DEAF : HEARING`, `POVERTY : MONEY`, `DESERT : WATER`.
This is really "the second is what the first lacks". The sentence is "A blind person lacks sight."

**13. Degree or intensity.**
`ANNOYED : FURIOUS`, `COOL : FREEZING`, `WARM : HOT`. The relation is "second is a stronger degree of the first".

**14. Cause → effect.**
`FIRE : SMOKE`, `RAIN : FLOOD`, `STUDY : KNOWLEDGE`, `GERM : DISEASE`.

**15. Sequence / time order.**
`MONDAY : TUESDAY`, `DAWN : NOON`, `SEED : PLANT`, `EGG : LARVA`.
The sentence is "the first comes immediately before the second".

**16. Unit or measure.**
`LITRE : VOLUME`, `METRE : LENGTH`, `SECOND : TIME`, `KILOGRAM : MASS`.
Also "sub-unit to unit": `PAISE : RUPEE`, `CENTIMETRE : METRE`.

**17. Symbol or tool of a profession.**
`SOLDIER : GUN`, `FARMER : PLOUGH`, `DOCTOR : STETHOSCOPE`, `PAINTER : BRUSH`.

**18. Synonym and antonym.**
`BRAVE : COURAGEOUS` (same meaning), `HONEST : DISHONEST` (opposite).
Watch out: if the given pair is a synonym pair, the answer must also be a synonym pair. Choosing an antonym pair by accident is a standard trap, and examiners deliberately place one of each among the options.

**A caution on very common pairs.** Pairs like `HOT : COLD` can be read as antonyms, or as "opposite ends of a scale". When two options fit both readings, the exam intends only one relation and the other option will differ in *kind* (for example, one option may be a synonym pair, which cannot be the answer if the given pair is an antonym pair).

---

## 2.4 Relationship-Based Analogy and Direction of the Relation

### Two things can be related in both directions

`TEACHER : STUDENT` — a teacher teaches a student. Also, a student is taught by a teacher. Both sentences are true. So the *pair* does not fully fix the direction; the **order of the items** does.

```
        TEACHER  -->  teaches  -->  STUDENT
        STUDENT  -->  is taught by  -->  TEACHER
```

Rule: the arrow must point the same way in your answer as in the given pair.

Example. `TEACHER : STUDENT :: DOCTOR : ?` — The arrow goes "professional → the person served". Answer: **patient**. The near-miss option "nurse" is a *co-worker*, which is a different relation, and "hospital" is a *place*. Both are deliberately placed to catch careless solvers.

### The multi-relation problem

Some pairs satisfy two relationships at once. Example: `CUBE : SQUARE`.

- "A cube's faces are squares" (part/face relation),
- "A cube is the 3-D version of a square" (dimensional relation).

Both are true. Now the third item decides. If the third item is `SPHERE`, the intended relation is likely dimensional (… but a sphere's "2-D version" is a circle, so the answer may be `CIRCLE`). If the third item is `TETRAHEDRON`, the intended relation is "number of faces" (`CUBE : 6 :: TETRAHEDRON : 4`). So:

> **The third item chooses the relation.** Generate candidate relations from the given pair, then keep only those that produce a clean answer for the third item.

This is the most important strategic idea in Part 2, and it is what separates a solver from a guesser.

---

## 2.5 Numerical Analogy

### A. Introduction

In a **numerical analogy**, the items are numbers and the relation is arithmetic. Format: `a : b :: c : ?`.

Because the relation is hidden, you must search the standard operations **in order**, from simplest to most complex. This ordered search is what makes the problem quick.

### B. The ordered search

For the pair $(a, b)$ compute, in this order, and stop at the first relation that also works for the third item:

| Step | Relation | Test on `9 : 80` | Works? |
|---|---|---|---|
| 1 | $b = a + k$ (constant difference) | $80 - 9 = 71$ | Gives $b = a+71$; try on 11: $11+71=82$. Possible but ugly |
| 2 | $b = k a$ (constant multiple) | $80/9$ not an integer | No |
| 3 | $b = a^2 \pm k$ | $9^2 = 81$, so $b = a^2 - 1$ | Yes, $k=1$ |
| 4 | $b = a^3 \pm k$ | $9^3 = 729$, far away | No |
| 5 | $b = k a \pm m$ with small $k, m$ | — | — |
| 6 | $b = a(a \pm 1)$ | $9 \times 8 = 72$, $9\times 10 = 90$ | No |
| 7 | digit operations (sum/product of digits of $a$) | — | Not needed |

Step 3 succeeds and is simple, so the rule is $b = a^2 - 1$, giving $11^2 - 1 = 120$.

**Why this order?** Because examiners use simple rules. If a complicated rule is needed, the numbers will be chosen to force it (for example, $a$ and $b$ both odd and far apart, which rules out squares). Occam's razor — prefer the simplest rule that fits — is the governing principle, and it is also the correct answer convention in these exams.

### C. The standard numerical relations

| Relation | Example | Note |
|---|---|---|
| $b = a^2$ | $7 : 49$ | perfect squares |
| $b = a^3$ | $5 : 125$ | perfect cubes |
| $b = a^2 - 1$ | $9 : 80$ | one less than a square |
| $b = a^2 + 1$ | $5 : 26$ | one more than a square |
| $b = a^2 + a$ | $6 : 42$ | product of consecutive integers |
| $b = a^2 - a$ | $6 : 30$ | same, shifted |
| $b = 2a$ | $7 : 14$ | doubling |
| $b = 2a + 1$ | $5 : 11$ | doubling and one more |
| $b = 3a - 1$ | $4 : 11$ | linear with offset |
| $b = a/2$ | $12 : 6$ | halving |
| $b = a!$ | $5 : 120$ | factorial: $5! = 5\cdot4\cdot3\cdot2\cdot1$ |
| $b = \text{sum of digits of } a$ | $47 : 11$ | digit sum |
| $b = \text{sum of squares of digits}$ | $12 : 5 = 1^2+2^2$ | digit squares |
| $b = a(a+1)(a+2)$ | $3 : 60$ | product of three consecutive |
| $b = $ (digit reversal) $\times k$ | $12 : 21$ | reversal |

### D. Worked example with a trap

`4 : 27 :: 5 : ?`

- Step 1: difference $27 - 4 = 23$. Then $5 + 23 = 28$. Plausible? It is *a* rule, but arbitrary, so park it.
- Step 3: $4^2 = 16$, not 27. But $4^2 + 11$? Ugly.
- Step 4: $3^3 = 27$. And $4$ is not $3$… unless the relation is "position of the number in the sequence of cubes": $4$ is not a cube. Hmm.
- Look again: $27 = 3^3$ and $4 = 3+1$. So the rule might be $b = (a-1)^3$. Check: $a=4 \Rightarrow 3^3 = 27$. ✓. Apply to 5: $(5-1)^3 = 64$.
- Alternative rule: $b = a^2 + 11$: $16+11 = 27$ ✓, gives $36+11 = 47$. So two rules fit the given pair. Which is intended?

**Resolve it with the options.** If 64 is an option and 47 is not, the intended rule is the cube rule. If both appear, the *simpler* rule wins — $(a-1)^3$ uses one operation tied to the number itself, while $+11$ borrows an unexplained constant. In a NAT question with no options, the examiners avoid this ambiguity by design; if you meet one in practice, prefer the rule with no "magic constant".

This example shows why the search is ordered and why you must check the options.

### E. A second worked example, fully stepped

`3 : 18 :: 5 : ?`

Step 1: $18 / 3 = 6$. So $b = 6a$. Then for $a = 5$: $30$.
Step 2: Is there a *more natural* rule? $18 = 3^2 + 9$? $18 = 3 \times 6$? Also $18 = 3 \times (3+3)$ and $18 = 3 ^ 2 \times 2$. Also $18 = 3! \times 3 = 18$. So many rules fit one pair.

**Lesson:** one pair is never enough. In a numerical analogy with a single pair, choose the **simplest** relation, then confirm against the options. With $b = 6a$, the answer is $30$; with $b = 2a^2$, the answer is $50$; with $b = a^3 - 9$ it is $116$. The options tell you which was intended. This is exactly why "check the options" is rule 4 of the universal method.

---

## 2.6 Classification and Odd-One-Out

### A. Introduction

In a **classification** question, four or five items are given and you must find the one that does not belong. The other items share a property, and the odd item lacks it.

This is the inverse of analogy. Analogy asks "what is the relation?"; classification asks "what is the common property?"

### B. The strategy hierarchy

Check these properties in order. Stop at the first that separates exactly one item.

**For words:**

1. **Category** (animate/inanimate, living/non-living, natural/man-made).
2. **Class** (fruit, vegetable, metal, bird, animal, colour, shape).
3. **Function** (all used for cutting).
4. **Material** (all made of wood).
5. **Habitat or location** (all found in water).
6. **Part of speech / linguistic form** (all nouns, all verbs, all palindromes).
7. **Number of letters, syllables, or a letter property.**
8. **Sound or spelling pattern.**

**For numbers:**

1. **Parity** (odd vs even).
2. **Primality** (prime vs composite).
3. **Perfect square, cube, or power.**
4. **Divisibility** (by 3, by 4, by 9).
5. **Digit property** (sum of digits, repeated digits, ascending digits).
6. **Number of digits.**
7. **Belonging to a named sequence** (Fibonacci, triangular, factorial).
8. **Representation property** (palindromic, ends in 0).

### C. Worked examples

**Example 1 (words).** Apple, Mango, Carrot, Banana.
Category check: three are fruits, one is a vegetable. **Carrot** is odd.
*Why the alternative "Mango, Banana, Apple are sweet" fails:* that property is not a clean class boundary, and carrot can also be sweet. Always prefer the property that gives an exact, rule-like split.

**Example 2 (numbers).** 4, 9, 16, 25, 30.
Squares check: $2^2, 3^2, 4^2, 5^2$ are squares; 30 is not. **30** is odd.

**Example 3 (numbers, harder).** 8, 27, 64, 100, 216.
Cubes: $2^3, 3^3, 4^3, 6^3$; 100 is not a cube (it is $10^2$). **100** is odd.

**Example 4 (the double-property trap).** 121, 144, 169, 182, 196.
All except 182 are perfect squares ($11^2, 12^2, 13^2, 14^2$). **182** is odd. Notice that 182 is also the only even-looking exception… no: 144, 196 are even too. So the only clean split is the square property. Good — this shows how checking a second property can confirm your choice.

**Example 5 (words, language property).** Level, Radar, Madam, Table.
Three are palindromes (read the same in both directions). **Table** is odd. Note that this requires the *spelling* property, not the meaning — classification sometimes needs formal, not semantic, properties.

**Example 6 (mixed).** Dog, Cat, Lion, Crow.
Three are mammals, one is a bird. **Crow** is odd. Careful: "cat, dog are pets" gives a 2–2 split, which is useless; a valid classification must leave exactly one item out.

### D. The rule that saves you

**The common property must leave exactly one item out.** If a candidate property splits the list 2–2, it is not the intended answer. Test your property in this way before you choose:

```
Property P: "is a prime number"       List: 3, 5, 7, 9, 11   -> 9 out (1 item)  ✔ good
Property Q: "is greater than 6"       List: 3, 5, 7, 9, 11   -> 3,5 out (2 items) ✘ useless
```

---

## 2.7 Worked Examples

**Example 1 (basic, verbal).** `BIRD : NEST :: BEE : ?`
Sentence: "A bird lives in a nest." Apply: "A bee lives in a ___." → **hive**.
Options might include "honey", "flower", "sting". Honey is what a bee *makes*, flower is where it *visits*, sting is a *part*. Only "hive" matches "lives in".

**Example 2 (intermediate, direction).** `CAR : GARAGE :: AEROPLANE : ?`
Sentence: "A car is parked/kept in a garage when not in use." → **hangar**.
Why not runway: a runway is used for take-off, not storage. Why not airport: too broad, and "kept in an airport" is not how we speak.

**Example 3 (GATE-level, numerical with a twist).** `11 : 121 :: 13 : ?`
Step 1: $11^2 = 121$. Step 2: Rule $b = a^2$. Step 3: $13^2 = 169$. **169.**
Trap: an option such as 143 ($13 \times 11$) is placed for students who pick "multiply by 11", a rule that fits only the first pair by coincidence. Check that your rule reproduces $121$ from $11$ *and* is not a coincidence of the digits.

**Example 4 (tricky, multi-relation).** `EGG : HEN :: MILK : ?`
Sentence: "A hen produces/lays an egg." Two candidate sentences:
(a) "A hen lays an egg" → subject is the animal, object is the product. Then "a cow gives milk" fits → **cow**.
(b) "An egg comes from a hen" → the source. Then "milk comes from a cow" → **cow**.
Both give cow. Notice the items in the pair are reversed relative to `HEN : EGG`, so the answer's position must also be reversed. This is the direction trap in its most common form.

**Example 5 (tricky, classification).** Which is the odd one: 2, 3, 5, 7, 9?
9 is the only composite. But notice 2 is the only even number, and 2 is also the only prime followed by a non-prime… Multiple properties single out multiple items. Resolve with the property that is most "classified": here "prime" describes four of the five, so 9 is the intended odd one. When two odd ones are arguable, prefer the property that groups **all but one** and is a standard mathematical class (prime, square, cube) over a weak property (parity) that happens to separate one item. Examiners design the list so only one clean split exists; if you find two, re-read the list for a third property that unites the rest.

---

## 2.8 Common Mistakes in Analogy Questions

1. **Guessing by association.** "Ball is related to play, so…" Association is not a relationship. Always build the sentence.
2. **Ignoring direction.** `TEACHER : STUDENT` is not the same as `STUDENT : TEACHER`.
3. **Using a vague sentence.** "Doctor is connected with hospital" is too vague; "works in" is sharp. Vague sentences let two options fit.
4. **Stopping at the first relation.** With a multi-relation pair, the third item may require a different relation. Generate two or three candidate sentences before choosing.
5. **Choosing a synonym when the pair is an antonym, or the reverse.** Read the given pair for "same meaning" or "opposite meaning" before looking at options.
6. **Forgetting that "part" and "type" differ.** A wheel is a *part* of a car; a car is a *type* of vehicle. Mixing these produces the wrong answer.
7. **Ignoring word class.** If the given pair is noun : noun, an option of verb : noun is likely wrong even if the meaning fits.
8. **In classification, choosing a property that splits the list evenly.** Two-two splits are never the answer.
9. **In numerical analogy, choosing the first arithmetic rule you find.** Check the options; prefer the simplest rule with no magic constant.
10. **Not reading the options at all.** In MCQs the options often contain two plausible answers that differ by exactly one distinction — usually direction, or part-versus-type. The distinction is the point of the question.

### Practice for this part

Analogy and classification questions in Part 5: Q5, Q9, Q13, Q21, Q27 (analogy) and Q6, Q12, Q22 (odd-one-out).

---

# Part 3 — Numerical Relations and Reasoning

## 3.1 Why Number Series Are Tested

A **sequence** (or **series**, in exam language) is an ordered list of numbers produced by a rule. The exam gives you the first few terms and asks for the next one, or removes one term and asks you to restore it.

This tests the ability to **infer a rule from data** — pure induction (§1.5), in numerical form. It is also the same skill as recognising a pattern in a data table, or guessing the functional form behind a scatter plot. In a data-science context, a series question is "fit the simplest model to these points and extrapolate" in miniature.

The exam does not tell you the rule. Your job is to find the simplest rule that fits **all** the given terms.

## 3.2 The Difference-Table Method

This is the master technique. Use it first, always, for any series of numbers.

### How it works

Write the terms in a row. Below them, write the differences between consecutive terms. Below those, the differences of the differences. Repeat until a row is constant or until a pattern appears.

Example: $2, 6, 12, 20, 30, ?$

```
Terms:            2     6    12    20    30    ?
1st differences:     4     6     8    10
2nd differences:        2     2     2
```

The second differences are constant (all 2), which means the series is **quadratic**: the rule is of the form $a n^2 + b n + c$.

### Why constant second differences mean a quadratic

If a sequence is given by $f(n) = an^2 + bn + c$, then
$$
f(n+1) - f(n) = a(n+1)^2 + b(n+1) + c - (an^2 + bn + c) = 2an + a + b,
$$
which is a *linear* expression in $n$. Its own differences are therefore constant, equal to $2a$. So:

$$
\text{constant second difference} = 2a \quad\Longrightarrow\quad a = \frac{\text{second difference}}{2}.
$$

This is exactly the calculus idea that the second derivative of a quadratic is constant. You do not need to remember the algebra; you need to remember the **fact**: repeated differencing reduces the degree by one, so a constant row at level $k$ means a polynomial of degree $k$.

### The shortcut for a quadratic series

Find $a$ from the second difference, then find $b$ and $c$ from the first two terms. For $2, 6, 12, 20, 30$:

1. Second difference $= 2$, so $a = 2/2 = 1$. So $f(n) = n^2 + bn + c$.
2. $n = 1$: $1 + b + c = 2$.
3. $n = 2$: $4 + 2b + c = 6$.
4. Subtract: $(4 + 2b + c) - (1 + b + c) = b + 3 = 4$, so $b = 1$.
5. Then $c = 2 - 1 - 1 = 0$. So $f(n) = n^2 + n = n(n+1)$.
6. Next term: $n = 6$: $36 + 6 = 42$.

Check: $n=5$ gives $25+5 = 30$. ✓. The formula method also proves the answer, which is valuable in a NAT question.

### When differencing fails

If no row becomes constant and no pattern appears in two or three steps, the series is probably **multiplicative** (ratios, not differences) or **mixed**. Then switch to the ratio test: divide each term by the previous one. If the ratios are constant, it is geometric (§3.5); if the ratios form a pattern, it is a mixed rule (§3.10).

---

## 3.3 Pattern Library: The Twelve Families

Keep this list in your head. Most questions are one of these.

| Family | Rule | Example | Next |
|---|---|---|---|
| 1. Constant difference | $+d$ each step | $7, 12, 17, 22$ | $27$ |
| 2. Constant ratio | $\times r$ each step | $3, 6, 12, 24$ | $48$ |
| 3. Increasing difference | $+1, +2, +3, +4, \dots$ | $2, 3, 5, 8, 12$ | $17$ |
| 4. Second difference constant | quadratics | $2, 6, 12, 20$ | $30$ |
| 5. Squares | $n^2$ | $1, 4, 9, 16$ | $25$ |
| 6. Squares $\pm k$ | $n^2+1$, $n^2-1$ | $2, 5, 10, 17$ | $26$ |
| 7. Cubes $\pm k$ | $n^3$, $n^3-1$ | $0, 7, 26, 63$ | $124$ |
| 8. Primes | prime numbers | $2, 3, 5, 7, 11$ | $13$ |
| 9. Factorials | $n!$ | $1, 2, 6, 24, 120$ | $720$ |
| 10. Fibonacci-type | each = sum of previous two | $1, 1, 2, 3, 5, 8$ | $13$ |
| 11. Powers | $2^n$, $3^n$ | $2, 4, 8, 16$ | $32$ |
| 12. Alternating / interleaved | two rules alternate | $2, 5, 4, 10, 8, 20$ | $16$ |

Two more that appear less often but are worth knowing:

- **$n(n+1)$**: $2, 6, 12, 20, 30, 42$ (products of consecutive integers).
- **$n^n$ or $n^{n-1}$**: $1, 2, 9, 64, 625$ (from $n^{n-1}$: $1^0, 2^1, 3^2, 4^3, 5^4$).

---

## 3.4 Constant Difference Series (Arithmetic)

**Definition.** A sequence with $a_{n+1} - a_n = d$ for a fixed $d$ is an **arithmetic progression** (AP). The $n$-th term is
$$
a_n = a_1 + (n-1)d.
$$

**Example.** $3, 8, 13, 18, 23, ?$ — here $d = 5$, $a_1 = 3$. Then $a_6 = 3 + 5 \times 5 = 28$.

**Check:** $23 + 5 = 28$. ✓

**Exam note.** A pure AP is too easy for GATE, so it appears mostly as *part* of a harder series (for example, the odd-position terms form an AP). Still, recognising it saves time.

---

## 3.5 Constant Ratio Series (Geometric)

**Definition.** A sequence with $a_{n+1} / a_n = r$ (fixed $r$) is a **geometric progression** (GP). Then
$$
a_n = a_1 r^{\,n-1}.
$$

**Example.** $81, 27, 9, 3, ?$ — ratio $1/3$ each time, so next is $1$, then $1/3$.

**Example with a fraction.** $64, 32, 16, 8, ?$ — $r = 1/2$, so next is $4$.

**How to spot it.** Look at the ratio between consecutive terms. If the terms fall or rise fast and the ratios are equal (or form a clean pattern), it is geometric. A GP with $|r| < 1$ *decreases*; a GP with $|r| > 1$ increases quickly. A series like $5, 11, 23, 47$ increases faster than any AP, which is a clue to look at ratios or at "double and add".

---

## 3.6 Square, Cube, Prime and Factorial Series

These are recognition series. You do not derive them; you memorise the base sequences and then look at small offsets.

### Squares

$$
1, 4, 9, 16, 25, 36, 49, 64, 81, 100, 121, 144, 169, 196, 225, \dots
$$
(from $1^2$ to $15^2$). Differences: $3, 5, 7, 9, 11, \dots$ — consecutive odd numbers. That is a useful fact: **a series of perfect squares has consecutive odd differences.**

### Cubes

$$
1, 8, 27, 64, 125, 216, 343, 512, 729, 1000, \dots
$$
Differences: $7, 19, 37, 61, \dots$ — these grow quickly.

### Primes

$$
2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, \dots
$$
A **prime** is a whole number greater than 1 whose only positive divisors are 1 and itself. $1$ is not prime; $2$ is the only even prime.

### Factorials

$$
1! = 1,\quad 2! = 2,\quad 3! = 6,\quad 4! = 24,\quad 5! = 120,\quad 6! = 720.
$$
Recall $n! = n \times (n-1) \times \cdots \times 2 \times 1$, and $0! = 1$ by convention.

### Offsets: the crucial move

Examiners love to shift a known sequence by a small constant:

| Series | Base | Offset | Rule |
|---|---|---|---|
| $2, 5, 10, 17, 26$ | $1, 4, 9, 16, 25$ | $+1$ | $n^2 + 1$ |
| $0, 3, 8, 15, 24$ | $1, 4, 9, 16, 25$ | $-1$ | $n^2 - 1$ |
| $2, 12, 36, 80, 150$ | $2, 12, 36, 80, 150 = n^3+n^2$ | — | see below |
| $0, 7, 26, 63$ | $1, 8, 27, 64$ | $-1$ | $n^3 - 1$ |
| $2, 9, 28, 65$ | $1, 8, 27, 64$ | $+1$ | $n^3 + 1$ |
| $1, 2, 6, 24, 120$ | — | — | $n!$ |
| $2, 6, 12, 20, 30$ | — | — | $n(n+1)$ |

**How to detect an offset series.** Ask: "is each term close to a familiar number?" If $26$ is close to $25 = 5^2$, and $17$ is close to $16 = 4^2$, and $10$ close to $9 = 3^2$, then you have found $n^2+1$.

**Example.** $2, 12, 36, 80, 150, ?$
Step 1: Compare with cubes: $1, 8, 27, 64, 125$. Step 2: Differences: $2-1=1$, $12-8=4$, $36-27=9$, $80-64=16$, $150-125=25$. Step 3: The differences are $1, 4, 9, 16, 25 = n^2$. So the rule is
$$
a_n = n^3 + n^2 = n^2(n+1).
$$
Step 4: For $n = 6$: $216 + 36 = 252$. **Answer 252.**

Notice how the difference table would *also* solve this (third differences constant), but the comparison with cubes is faster and explains the structure. Both routes are legitimate; the cube-comparison route is a shortcut that rests on the same polynomial reasoning (§3.2).

---

## 3.7 Second- and Third-Difference Series

When the first differences form a recognisable sequence (not a constant), look at that sequence rather than at the terms.

**Example 1.** $1, 5, 14, 30, 55, ?$

```
Terms:            1    5    14   30   55    ?
1st differences:     4    9    16   25
```

The first differences are $2^2, 3^2, 4^2, 5^2$. So the next difference is $6^2 = 36$, and the answer is $55 + 36 = 91$.

**Example 2.** $6, 11, 21, 36, 56, ?$

```
Terms:            6    11   21   36   56    ?
1st differences:     5    10   15   20
```

Differences are multiples of 5: $5, 10, 15, 20$, so next is $25$, and the answer is $56 + 25 = 81$.

**Example 3 (third differences).** $2, 12, 36, 80, 150, ?$ by differences:

```
Terms:             2    12    36    80    150     ?
1st differences:      10    24    44    70
2nd differences:          14    20    26
3rd differences:              6     6
```

Third differences are constant (6), so the series is a cubic, and continuing the table upwards gives second difference $26+6=32$, first difference $70+32=102$, answer $150+102=252$. Same answer as before. **Always continue the table from the bottom row upward** — that is where students make sign and order mistakes.

---

## 3.8 Mixed and Alternating Series

A **mixed** series combines two operations in a repeating pattern, such as "$\times 2$, then $+1$, then $\times 2$, then $+1$". Detection: neither differences nor ratios are clean, but a short repeating pattern of operations exists.

**Example 1.** $4, 9, 19, 39, 79, ?$

Test operations: $4 \times 2 + 1 = 9$; $9 \times 2 + 1 = 19$; $19 \times 2 + 1 = 39$; $39 \times 2 + 1 = 79$. The rule is $\times 2 + 1$ every time. Next: $79 \times 2 + 1 = 159$.

**Example 2.** $2, 3, 7, 16, 32, 57, ?$

```
Terms:            2    3    7    16    32    57    ?
1st differences:     1    4    9    16    25
```

Differences are $1, 4, 9, 16, 25$ — perfect squares. Next difference $36$, answer $57 + 36 = 93$.

**Example 3 (two-step mixed).** $3, 7, 6, 14, 12, 28, ?$
Look at the operations in order: $+4$, $-1$, $+8$, $-2$, $+16$. The additions double ($4, 8, 16$); the subtractions double ($1, 2, 4$). So the next operation is $-4$, giving $28 - 4 = 24$.

This is a good example of an **alternating** series: two different patterns take turns. Write the operations in a row underneath the terms and read them; that is the reliable way to see it.

---

## 3.9 Two-Series-in-One (Interleaved Series)

Sometimes the odd-position terms follow one rule and the even-position terms another. Detection: the terms jump around in a way that a single monotone rule cannot explain.

**Method.** Split the terms into two rows (odd positions, even positions) and solve each separately.

**Example 1.** $2, 5, 4, 10, 8, 20, 16, ?$

```
Odd positions:  2, 4, 8, 16   -> x2 each time -> next odd term 32
Even positions: 5, 10, 20, ?  -> x2 each time -> next even term 40
```

The 8th term is in the even row, so the answer is **40**.

**Example 2.** $1, 4, 2, 8, 4, 16, ?$

```
Odd positions:  1, 2, 4, ?  -> x2  -> 8
Even positions: 4, 8, 16    -> x2
```

The 7th term is an odd position, so the answer is **8**.

**Example 3 (harder).** $3, 10, 5, 12, 7, 14, ?$

```
Odd:  3, 5, 7, ?   -> +2 -> 9
Even: 10, 12, 14   -> +2
```

7th term is odd, so the answer is **9**. Here both sub-series are APs with the same difference, which makes the whole series look like a *single* series interrupted by jumps.

**A warning.** Do not use the interleaved method when a single simple rule already explains the data. Two rules are more complicated than one, and the simplest rule wins (§3.14). Use interleaving only when the single-rule search has failed on the difference table.

---

## 3.10 Rule-of-the-Form $ax+b$ Series

Many series follow $a_{n+1} = a \cdot a_n + b$ for fixed $a$ and $b$. The pattern can look odd at first because the differences grow geometrically.

**How to detect.** If the terms roughly double (or triple), compute $a_{n+1} - a \cdot a_n$ for a guessed $a$ and see whether the leftover is constant.

**Example.** $5, 11, 23, 47, 95, ?$
Try $a = 2$: $2 \times 5 = 10$, and $11 - 10 = 1$. Next: $2\times 11 = 22$, $23 - 22 = 1$. Next: $2\times 23 = 46$, $47 - 46 = 1$. So $a = 2, b = 1$: the rule is $\times 2 + 1$. Answer: $2 \times 95 + 1 = 191$.

**Example with a different multiplier.** $4, 7, 13, 25, 49, ?$
Try $a = 2$: $2\times4 = 8$, $7-8 = -1$. Next: $2 \times 7 = 14$, $13 - 14 = -1$. So the rule is $\times 2 - 1$. Answer: $2 \times 49 - 1 = 97$.

**A warning from a near-miss.** Consider $2, 5, 16, 49, ?$ Here $5 \to 16$ is $\times 3 + 1$, and $16 \to 49$ is also $\times 3 + 1$. But the first step $2 \to 5$ is only $\times 2 + 1$. The rule therefore fails on the very first pair, so $\times 3+1$ is **not** the rule for this series, however well it fits the rest. (In fact the differences are $3, 11, 33$, which grow by roughly a factor of 3, so this series may be genuinely irregular.) The lesson: **a rule must fit the first pair as well as the last**. Students often start checking from the middle of a series, where the numbers are bigger and the pattern is more visible, and so miss a first-term exception. Start at the left.

---

## 3.11 Missing Numbers in Figures

A **figure puzzle** puts numbers in a grid, circle, triangle or star and asks for the missing one. The rule is usually applied **row-wise**, **column-wise**, or **around the figure**.

### Method

1. **Count the entries.** A $3\times3$ grid with one blank usually means each row (or each column) follows the same rule.
2. **Test row rules in this order:** sum, difference, product, sum of squares, $(a+b)\times c$, $a^2 - b$, and so on. Use the completed rows to test each candidate.
3. **Confirm with two rows.** A rule that works for only one row is not the rule.
4. **For circular figures**, test: opposite entries, adjacent entries, corner sums, and products.

### Example 1 (row-wise squares)

$$
\begin{array}{ccc}
4 & 9 & 16\\
25 & 36 & 49\\
64 & 81 & ?\\
\end{array}
$$

Read the entries as a sequence: $4, 9, 16, 25, 36, 49, 64, 81$ are $2^2$ through $9^2$. The next square is $10^2 = 100$. Also visible column-wise: column 1 is $2^2, 5^2, 8^2$ (bases $+3$), column 3 is $4^2, 7^2, ?$ (bases $+3$) → $10^2 = 100$. Two independent readings agree, which makes the answer safe. **Answer 100.**

### Example 2 (row-wise arithmetic with two operations)

$$
\begin{array}{ccc}
2 & 3 & 11\\
4 & 5 & 29\\
6 & 7 & ?\\
\end{array}
$$

Where $a$ is the first entry, $b$ the second, and $c$ the third of each row. Test candidates on row 1 ($a=2, b=3, c=11$), then confirm on row 2 ($a=4, b=5, c=29$):

| Candidate rule | Row 1 check | Row 2 check | Verdict |
|---|---|---|---|
| $c = a + b$ | $5 \ne 11$ | — | Reject |
| $c = ab$ | $6 \ne 11$ | — | Reject |
| $c = a^2 + b$ | $7 \ne 11$ | — | Reject |
| $c = a^2 + b^2 - 2$ | $4+9-2 = 11$ ✓ | $16+25-2 = 39 \ne 29$ | Reject (fails row 2) |
| $c = ab + 5$ | $6+5 = 11$ ✓ | $20+5 = 25 \ne 29$ | Reject (fails row 2) |
| $c = a + b^2$ | $2+9 = 11$ ✓ | $4+25 = 29$ ✓ | **Accept** |

So the rule is $c = a + b^2$: square the middle entry, then add the first. Row 3: $a = 6$, $b = 7$, so $c = 6 + 49 = 55$. **Answer 55.**

This table is the whole method in one picture. Two candidates fitted row 1, and row 2 eliminated both. That is why **a rule must be confirmed on a second complete row**: one row is never enough evidence (§1.5 says the same thing about induction).

### Example 3 (circular figure)

In a circle, two numbers are given at each end of a diameter and the result in the centre. Pattern: centre = sum of squares of the two given numbers. With pairs $(3,4)$ giving $25$, $(5,12)$ giving $169$, and $(6,8)$ to be found: $36 + 64 = 100$. (These are the Pythagorean triples $3,4,5$; $5,12,13$; $6,8,10$ — a reminder that "sum of squares" often hides a squares pattern.)

### A caution about figure puzzles

Figure puzzles are the most ambiguity-prone type in this section, because the search space is huge. Protect yourself with these rules:

1. **The rule must use all the given numbers in the figure** (or all numbers in a row), not just some.
2. **The rule must work on every complete row/column**, not one.
3. **Prefer a rule that names one operation per step.** "$b^2 + a$" beats "$2a + 3b - 7$" because the second has two unexplained constants.

---

## 3.12 Symbol-Based Reasoning

A **symbol-based** question defines a new operation using a symbol, and asks you to evaluate an expression. Example: "If $a \star b = a^2 + ab$, find $3 \star 4$."

These questions test *following a definition exactly*, which is a genuinely useful skill (it is what a compiler does). There is no trick; there is only care.

### Method

1. **Rewrite the definition** with the symbol replaced by its expression.
2. **Substitute left number for the first variable, right number for the second.** Order matters when the definition is not symmetric.
3. **Follow the usual order of operations:** brackets, then powers, then multiplication/division, then addition/subtraction.
4. **If the expression contains the symbol again, evaluate the inner one first** (innermost brackets first, exactly as in arithmetic).

### Example 1 (basic). $a \star b = a^2 + b^2$; find $3 \star 4$.
$3^2 + 4^2 = 9 + 16 = 25$.

### Example 2 (asymmetric, order matters). $a \bullet b = a^2 - b$; find $5 \bullet 2$ and $2 \bullet 5$.
$5 \bullet 2 = 25 - 2 = 23$. $2 \bullet 5 = 4 - 5 = -1$. Different, because the definition is not symmetric. **Never swap the order.**

### Example 3 (nested). $P \% Q = P^2 - Q$. Find $(3 \% 5) \% 2$.
Inner: $3 \% 5 = 9 - 5 = 4$. Outer: $4 \% 2 = 16 - 2 = 14$. **Answer 14.**

### Example 4 (solve for the unknown). $a @ b = 2a + 3b$. If $x @ 2 = 20$, find $x$.
Substitute: $2x + 3(2) = 20$, so $2x + 6 = 20$, so $2x = 14$, so $x = 7$.

### Example 5 (two symbols in one question). If $a \triangle b = a + b$ and $a \square b = ab - a$, find $(2 \triangle 3) \square 4$.
Inner: $2 \triangle 3 = 5$. Then $5 \square 4 = 20 - 5 = 15$.

---

## 3.13 Multi-Step Numerical Puzzles

A **multi-step** problem needs two or more ideas in sequence. The exam uses these to test whether you can *plan*, not just pattern-match.

### Strategy

1. **Identify the destination.** What exactly is asked (a term, a sum, a count, a relation)?
2. **Find the rule for each sub-part.** Often a series splits into two, or a figure rule has two steps.
3. **Write the intermediate results down.** Never hold three numbers in your head under time pressure.
4. **Check the final answer against the question.** Did it ask for the 10th term or the 5th? For a sum or a single value?

### Example 1. In the series $3, 6, 11, 18, 27, \dots$, which term equals $66$?
Step 1: rule. Differences $3, 5, 7, 9$ → differences are $2n+1$, so $a_n = n^2 + 2$. Check: $n=1$: 3 ✓; $n=2$: 6 ✓; $n=3$: 11 ✓.
Step 2: solve $n^2 + 2 = 66$ → $n^2 = 64$ → $n = 8$. **The 8th term.**

### Example 2. Find the sum of the first 5 terms of $2, 6, 12, 20, 30, \dots$
Rule: $a_n = n(n+1)$. Terms: $2, 6, 12, 20, 30$. Sum: $2+6 = 8$; $+12 = 20$; $+20 = 40$; $+30 = 70$. **70.**
(Formula check: $\sum_{n=1}^{5} n(n+1) = \sum n^2 + \sum n = 55 + 15 = 70$. ✓ The summation formulas are $\sum_{n=1}^{N} n = \frac{N(N+1)}{2}$ and $\sum_{n=1}^{N} n^2 = \frac{N(N+1)(2N+1)}{6}$.)

### Example 3. The 3rd term of a series is 12 and the 6th term is 96. If it is geometric, find the 8th term.
Step 1: For a GP, $a_n = a r^{n-1}$. Step 2: $a r^2 = 12$ and $a r^5 = 96$. Step 3: Divide: $r^3 = 8$, so $r = 2$. Step 4: $a \cdot 4 = 12$, so $a = 3$. Step 5: $a_8 = 3 \cdot 2^7 = 3 \cdot 128 = 384$.

---

## 3.14 Traps and Misleading Patterns

1. **A rule that fits some terms but not all.** Check every term before you commit. The difference table is your safety net.
2. **Two rules fit.** Prefer the simpler one, and in an MCQ check which rule produces an available option.
3. **Arithmetic mean vs common difference.** "$+5$ each step" is not the same as "terms are around 5". Read the differences, not the terms.
4. **Sign errors in a descending series.** In $100, 96, 88, 76, 60$, the differences are $-4, -8, -12, -16$; the next is $-20$, giving $40$. Students who treat the magnitudes as increasing additions get $80$. Write the signs down.
5. **Continuing the difference table in the wrong direction.** Always continue from the **bottom-most constant row upward**. If you start from the top, you will add differences to differences.
6. **Off-by-one in $n$.** $n^2 + 1$ indexed from $n = 1$ gives $2$, but indexed from $n = 0$ gives $1$. Decide the index before computing the answer, and check with a known term.
7. **Confusing cube and square offsets.** $26 = 5^2 + 1$ and $26 = 3^3 - 1$. Both are valid descriptions of a *single* number. Only a whole series decides which pattern is real. Never generalise from one term.
8. **Assuming alternation when a simple rule exists.** Interleaving is the last resort, not the first.
9. **Ignoring the options in an MCQ.** The options often eliminate ambiguity for you. Use them.
10. **Forgetting units and the exact question.** "How many terms" is not "which term"; "the sum" is not "the term".
11. **Overfitting a figure rule.** In a $3\times3$ grid, several rules will fit the rows you can see. Require that the rule uses all the numbers and works on at least two complete rows.
12. **Symbol questions with reversed variables.** $a \bullet b$ and $b \bullet a$ can differ. Substitute in the stated order.

### Practice for this part

Numerical questions in Part 5: Q1–Q4, Q10, Q14, Q16–Q26, Q29–Q38, Q40–Q43, Q45–Q54.

---

# Part 4 — Method Sheet: What to Do in the Exam

This page is a summary. If you have not read Parts 1–3, go back; the sheet will look like a list of unexplained orders.

## 4.1 The decision tree

```mermaid
flowchart TD
    A["Read the question"] --> B{"Are there words<br/>and statements?"}
    B -- "Yes, a paragraph of claims" --> C{"Does it ask what MUST follow?"}
    C -- Yes --> C1["DEDUCTION: translate to if-then,<br/>use modus ponens / tollens,<br/>or draw set diagrams"]
    C -- "No: asks what is likely,<br/>or what the evidence suggests" --> C2["INDUCTION: judge sample size,<br/>representativeness, relevance"]
    C -- "Asks what is assumed / what weakens" --> C3["ASSUMPTION: negation test;<br/>hunt for the unstated link"]
    B -- "No: words in a pair" --> D{"Type?"}
    D -- "A : B :: C : ?" --> D1["ANALOGY: sentence bridge,<br/>keep direction, check all options"]
    D -- "One item does not belong" --> D2["CLASSIFICATION: test property<br/>hierarchy; must leave exactly one out"]
    D -- "Numbers in order" --> E["SERIES: difference table first,<br/>then ratios, then pattern library"]
    D -- "Numbers in a figure" --> F["FIGURE: row rule, then column rule;<br/>must work on 2 complete rows"]
    D -- "New symbol with a definition" --> G["SYMBOL: substitute in the<br/>stated order, innermost first"]
```

## 4.2 Time budget

The General Aptitude paper is short and the questions are small. Suggested discipline for this section:

| Step | Time per question | Action |
|---|---|---|
| First pass | about 60–90 seconds | If the rule appears, answer. If not, mark and move on |
| Second pass | about 2 minutes | Return to marked questions with the option-checking shortcut |
| Never | more than 3 minutes | A stubborn series or figure is worth one mark, not five minutes |

The reason for the strict limit: **the options are information**. Spending 30 seconds testing options is usually faster than spending two minutes searching for a rule. If the options are (a) 91 (b) 93 (c) 95 (d) 97, you know the answer is close to 90, which immediately suggests "differences are squares" or "add 25, 36". Read the options *early*, not last.

## 4.3 Six checklists

**Logic checklist**
1. Which words are the premises? Which is the conclusion?
2. Is the question about validity (structure) or truth (facts)?
3. Is it "if P then Q"? Then only P or not-Q may be used.
4. Is it "only if"? The clause after "only if" is necessary.
5. Does the conclusion need a hidden premise? That is the assumption.
6. Is "some" being stretched into "all"?

**Assumption checklist**
1. Is the option already stated? If yes, reject it.
2. Negate the option. Does the argument break? If yes, it is the answer.
3. Does the argument rely on a causal claim? Then the assumption is "no other cause".
4. Does the argument rely on a survey? Then the assumption is "the sample is representative".

**Analogy checklist**
1. Write the sentence. Say it aloud.
2. Does it fix both items exactly (not vaguely)?
3. Does the arrow point the same way?
4. Does the sentence produce exactly one option?
5. If not, generate a second relation from the pair, and let the third item choose.

**Classification checklist**
1. Category, then function, then material, then form.
2. Does the property leave exactly one item out?
3. Do two properties compete? Prefer the standard class (prime, square, cube).

**Series checklist**
1. Write the differences. Continue the table.
2. If no constant row, write the ratios.
3. Compare with the pattern library (squares, cubes, primes, factorial, Fibonacci).
4. If terms jump, split into odd and even positions.
5. If the terms roughly double, test $\times 2 \pm 1$ or $\times 2 \pm$ constant.
6. Check the answer against the options.

**Figure/symbol checklist**
1. Does the rule use every number in the row (or figure)?
2. Does it work on two complete rows?
3. Is the rule simpler than the alternative?
4. In symbol questions, did I substitute in the stated order?

## 4.4 The three most valuable habits

1. **Say the rule in one sentence before you compute.** If you cannot state it, you do not have it — you have a coincidence.
2. **Write down intermediate values.** Working memory fails under time pressure, not intelligence.
3. **Check the rule on every given item.** One failed term kills the rule.

---

# Part 5 — Practice Questions (Q1–Q56)

All questions below are **original GATE-style practice questions** written for this chapter. They are not previous-year GATE questions, and they are not reproduced from any paper. The style (single-correct MCQ, four options) matches GATE General Aptitude MCQs. Solutions are in Part 6, in the same numbering; do not look until you have attempted the set.

Attempt the levels in order. Write your answer and your *reason* for each question; the reason is what the exam tests.

## Level 1 — Basic understanding (Q1–Q15)

**Q1.** Find the next term: $3,\ 8,\ 13,\ 18,\ 23,\ ?$
(a) 26  (b) 27  (c) 28  (d) 30

**Q2.** Find the next term: $64,\ 32,\ 16,\ 8,\ ?$
(a) 0  (b) 2  (c) 4  (d) 6

**Q3.** Find the next term: $1,\ 4,\ 9,\ 16,\ 25,\ ?$
(a) 30  (b) 32  (c) 36  (d) 49

**Q4.** Find the next term: $2,\ 3,\ 5,\ 7,\ 11,\ 13,\ ?$
(a) 15  (b) 16  (c) 17  (d) 19

**Q5.** $\text{CAT} : \text{KITTEN} :: \text{HORSE} : ?$
(a) Pony  (b) Foal  (c) Calf  (d) Cub

**Q6.** Which number does **not** belong: $4,\ 9,\ 16,\ 25,\ 30$?
(a) 4  (b) 9  (c) 25  (d) 30

**Q7.** Statements: All roses are flowers. All flowers have petals. Which conclusion follows?
(a) All roses have petals
(b) All flowers are roses
(c) Some roses have no petals
(d) All petals are roses

**Q8.** Which of the following is a **necessary** condition for a whole number to be divisible by 6?
(a) It is divisible by 3
(b) It is divisible by 12
(c) It is divisible by 36
(d) It is divisible by 4

**Q9.** $5 : 30 :: 7 : ?$
(a) 42  (b) 49  (c) 56  (d) 60

**Q10.** Find the next term: $2,\ 6,\ 12,\ 20,\ 30,\ ?$
(a) 36  (b) 40  (c) 42  (d) 44

**Q11.** "Every time the rooster crows, the sun rises soon after. Therefore the crowing causes the sunrise." This reasoning is best described as which fallacy?
(a) Ad hominem
(b) False cause
(c) False dilemma
(d) Circular reasoning

**Q12.** Which word does **not** belong: Apple, Mango, Carrot, Banana?
(a) Apple  (b) Mango  (c) Carrot  (d) Banana

**Q13.** $\text{PEN} : \text{WRITE} :: \text{KNIFE} : ?$
(a) Sharp  (b) Cut  (c) Metal  (d) Kitchen

**Q14.** Find the next term: $7,\ 14,\ 21,\ 28,\ ?$
(a) 32  (b) 35  (c) 36  (d) 42

**Q15.** Statements: All engineers are graduates. Some graduates are rich. Which conclusion follows **necessarily**?
(a) Some engineers are rich
(b) All engineers are rich
(c) No engineer is rich
(d) None of these follows necessarily

## Level 2 — Application (Q16–Q30)

**Q16.** Find the next term: $5,\ 11,\ 23,\ 47,\ 95,\ ?$
(a) 185  (b) 189  (c) 191  (d) 193

**Q17.** Find the next term: $2,\ 5,\ 10,\ 17,\ 26,\ ?$
(a) 35  (b) 36  (c) 37  (d) 38

**Q18.** Find the next term: $1,\ 8,\ 27,\ 64,\ 125,\ ?$
(a) 196  (b) 200  (c) 216  (d) 225

**Q19.** Find the next term: $4,\ 9,\ 19,\ 39,\ 79,\ ?$
(a) 149  (b) 155  (c) 159  (d) 163

**Q20.** Find the next term: $100,\ 96,\ 88,\ 76,\ 60,\ ?$
(a) 20  (b) 40  (c) 44  (d) 48

**Q21.** $9 : 80 :: 11 : ?$
(a) 110  (b) 120  (c) 122  (d) 132

**Q22.** Which number does **not** belong: $121,\ 144,\ 169,\ 182,\ 196$?
(a) 121  (b) 144  (c) 182  (d) 196

**Q23.** Find the next term: $1,\ 1,\ 2,\ 3,\ 5,\ 8,\ 13,\ ?$
(a) 18  (b) 20  (c) 21  (d) 26

**Q24.** For whole numbers, define $a \oplus b = a^2 + b^2$. Then $3 \oplus 4 = ?$
(a) 7  (b) 12  (c) 25  (d) 49

**Q25.** Define $a \bigstar b = ab - (a+b)$. Then $5 \bigstar 3 = ?$
(a) 2  (b) 7  (c) 8  (d) 15

**Q26.** Find the next term: $6,\ 11,\ 21,\ 36,\ 56,\ ?$
(a) 76  (b) 81  (c) 86  (d) 91

**Q27.** $\text{LIBRARY} : \text{BOOKS} :: \text{MUSEUM} : ?$
(a) Visitors  (b) Artefacts  (c) Tickets  (d) Guards

**Q28.** "Take the new bridge; it is shorter." Which of the following is an **assumption** of this advice?
(a) The new bridge leads where the traveller needs to go
(b) The old bridge is closed for repair
(c) The new bridge is beautifully designed
(d) The new bridge was expensive to build

**Q29.** Find the next term: $3,\ 6,\ 11,\ 18,\ 27,\ ?$
(a) 36  (b) 38  (c) 39  (d) 40

**Q30.** Find the next term: $5,\ 6,\ 9,\ 14,\ 21,\ ?$
(a) 28  (b) 29  (c) 30  (d) 36

## Level 3 — GATE-level (Q31–Q44)

**Q31.** Find the next term: $2,\ 12,\ 36,\ 80,\ 150,\ ?$
(a) 240  (b) 252  (c) 270  (d) 294

**Q32.** Find the next term: $4,\ 7,\ 13,\ 25,\ 49,\ ?$
(a) 93  (b) 95  (c) 97  (d) 99

**Q33.** Find the next term: $2,\ 5,\ 4,\ 10,\ 8,\ 20,\ 16,\ ?$
(a) 24  (b) 32  (c) 36  (d) 40

**Q34.** Find the next term: $1,\ 4,\ 2,\ 8,\ 4,\ 16,\ ?$
(a) 6  (b) 8  (c) 12  (d) 32

**Q35.** Find the missing entry:

$$
\begin{array}{ccc}
4 & 9 & 16\\
25 & 36 & 49\\
64 & 81 & ?\\
\end{array}
$$

(a) 90  (b) 99  (c) 100  (d) 121

**Q36.** In each pair below, the value written after the arrow is obtained from the two numbers by the same rule:

$$(3,4) \to 25, \qquad (5,12) \to 169, \qquad (6,8) \to ?$$

(a) 84  (b) 96  (c) 100  (d) 144

**Q37.** Find the next term: $17,\ 19,\ 23,\ 29,\ 31,\ ?$
(a) 33  (b) 35  (c) 37  (d) 39

**Q38.** Find the missing term: $7,\ 12,\ 19,\ ?,\ 39,\ 52$
(a) 26  (b) 27  (c) 28  (d) 30

**Q39.** A is the brother of B. B is the sister of C. C is the father of D. How is A related to D?
(a) Father  (b) Uncle  (c) Brother  (d) Grandfather

**Q40.** Find the next term: $3,\ 10,\ 29,\ 66,\ ?$
(a) 125  (b) 127  (c) 128  (d) 133

**Q41.** Find the next term: $1,\ 5,\ 14,\ 30,\ 55,\ ?$
(a) 85  (b) 89  (c) 91  (d) 100

**Q42.** Find the next term: $0,\ 7,\ 26,\ 63,\ ?$
(a) 121  (b) 124  (c) 126  (d) 128

**Q43.** Define $a @ b = 2a + 3b$. If $x @ 2 = 20$, then $x = ?$
(a) 5  (b) 6  (c) 7  (d) 8

**Q44.** Statements: No reptiles have fur. All snakes are reptiles. Which conclusion follows?
(a) No snakes have fur
(b) Some snakes have fur
(c) All furry animals are reptiles
(d) Nothing follows

## Level 4 — Challenging (Q45–Q56)

**Q45.** Find the next term: $2,\ 3,\ 7,\ 16,\ 32,\ 57,\ ?$
(a) 87  (b) 91  (c) 93  (d) 95

**Q46.** Find the next term: $5,\ 6,\ 11,\ 17,\ 28,\ 45,\ ?$
(a) 68  (b) 71  (c) 73  (d) 75

**Q47.** Find the next term: $12,\ 13,\ 15,\ 19,\ 27,\ 43,\ ?$
(a) 59  (b) 65  (c) 75  (d) 85

**Q48.** In a certain code, $16 \to 68$ and $20 \to 84$, using the same rule. Then $25 \to ?$
(a) 100  (b) 104  (c) 108  (d) 112

**Q49.** Find the missing number in the third row:

$$
\begin{array}{ccc}
5 & 3 & 128\\
4 & 7 & 71\\
6 & 2 & ?\\
\end{array}
$$

(a) 214  (b) 216  (c) 218  (d) 220

**Q50.** For whole numbers, define $P \% Q = P^2 - Q$. Then $(3 \% 5) \% 2 = ?$
(a) 12  (b) 14  (c) 16  (d) 44

**Q51.** A is taller than B. C is shorter than B. D is taller than A. Who is the tallest?
(a) A  (b) B  (c) C  (d) D

**Q52.** Find the next term: $1,\ 2,\ 9,\ 64,\ 625,\ ?$
(a) 1296  (b) 3125  (c) 4096  (d) 7776

**Q53.** Find the next term: $2,\ 4,\ 12,\ 48,\ 240,\ ?$
(a) 960  (b) 1200  (c) 1440  (d) 1920

**Q54.** Find the next term: $3,\ 7,\ 6,\ 14,\ 12,\ 28,\ ?$
(a) 22  (b) 24  (c) 26  (d) 56

**Q55.** "You can enter the hall only if you have a ticket." Raj entered the hall. Which statement follows?
(a) Raj had a ticket
(b) Raj did not have a ticket
(c) Everyone who had a ticket entered
(d) Nothing follows

**Q56.** "If it rains, the ground gets wet." Which statement must be true?
(a) If the ground is wet, it rained
(b) If the ground is not wet, it did not rain
(c) If it does not rain, the ground is not wet
(d) Rain always causes floods

---

# Part 6 — Complete Solutions

Each solution states the rule, shows the arithmetic, and explains why the tempting wrong options fail. Read the solution even when you were right: the *reason* is the examinable part.

## Level 1 solutions

**Q1 → (c) 28.**
Difference table:

```
3    8    13   18   23   ?
  5    5    5    5
```

The first differences are constant, $d = 5$. This is an arithmetic progression (§3.4), so $a_6 = a_5 + 5 = 23 + 5 = 28$.
*Why not (a) 26:* guessing "add 3" fits nothing. *Why not (d) 30:* 30 would need $d = 7$ from the fourth term onward, but the fourth difference is 5, not 7.

**Q2 → (c) 4.**
Ratios: $32/64 = 1/2$, $16/32 = 1/2$, $8/16 = 1/2$. Constant ratio $r = 1/2$ (geometric, §3.5). Next: $8 \times \tfrac12 = 4$.
*Why not (b) 2:* that would halve twice. *Why not (a) 0:* halving never reaches 0 in this series; the pattern is multiplicative, not "subtract decreasing amounts".

**Q3 → (c) 36.**
The terms are $1^2, 2^2, 3^2, 4^2, 5^2$, so the next is $6^2 = 36$.
*Shortcut check:* the differences are $3, 5, 7, 9$ (consecutive odd numbers), so the next difference is 11 and $25 + 11 = 36$ ✓ — two routes, same answer. *Why not (d) 49:* 49 is $7^2$ and would skip a term.

**Q4 → (c) 17.**
The terms are the primes: $2, 3, 5, 7, 11, 13$. The next prime is 17 (13's next candidates are 14, 15, 16 — all composite — then 17). *Why not (a) 15:* 15 = 3 × 5 is composite. *Why not (b) 16:* 16 is composite. This is the trap: the differences $1, 2, 2, 4, 2$ look meaningless, which is exactly the sign that the rule is "prime numbers" and not arithmetic (§3.6).

**Q5 → (b) Foal.**
Sentence bridge: "A kitten is the young one of a cat." Apply: "A ___ is the young one of a horse." → foal (§2.3, relationship 10). *Why not (a) Pony:* a pony is a small *adult* horse breed, not a young horse. *Why not (c) Calf:* the young of a cow (or elephant, whale). *Why not (d) Cub:* the young of a lion, bear, fox.

**Q6 → (d) 30.**
$4 = 2^2$, $9 = 3^2$, $16 = 4^2$, $25 = 5^2$; 30 is not a perfect square. The property "perfect square" leaves exactly one item out, so it satisfies the classification rule (§2.6). *Why not (a) 4:* 4 is the only even square here, but "even" splits 4 and 16 from the rest — a 2–3 split, which is not a valid classification. Perfect-square is the intended class.

**Q7 → (a) All roses have petals.**
Form: All $A$ are $B$; all $B$ are $C$; therefore all $A$ are $C$ (hypothetical syllogism with universal statements, §1.4(E)(iii)). Draw it: roses inside flowers, flowers inside "has petals", so roses are inside "has petals".
*Why not (b):* that is the converse of premise 1 and does not follow. *Why not (c):* directly contradicts the conclusion that does follow. *Why not (d):* reversing the direction — the conclusion is about roses, not about petals.

**Q8 → (a) It is divisible by 3.**
A condition $X$ is *necessary* for "divisible by 6" if every multiple of 6 satisfies $X$ (that is, $6 \mid n \Rightarrow X(n)$). Every multiple of 6 is even and a multiple of 3, so divisibility by 3 is necessary. Check each option with a counterexample:
- (b) 12: $n = 6$ is divisible by 6 but not by 12 → not necessary (it is sufficient).
- (c) 36: $n = 6$ is not divisible by 36 → not necessary (sufficient, in fact).
- (d) 4: $n = 6$ is not divisible by 4 → not necessary.
*The trap:* options (b) and (c) are *sufficient* conditions. "Sufficient" and "necessary" run in opposite directions (§1.8).

**Q9 → (c) 56.**
Bridge: $5 \to 30$ is $5 \times 6$, and $6 = 5+1$. So the rule is $n \mapsto n(n+1)$ (product of consecutive integers). Apply to 7: $7 \times 8 = 56$.
*Why not (a) 42:* that is $7 \times 6$, which uses $n(n-1)$ — it does not reproduce $5 \to 30$ (that would give $5\times4 = 20$). *Why not (b) 49:* that is $7^2$, but $5^2 = 25 \ne 30$. *Why not (d) 60:* $5\times12$; the multiplier 12 has no link to 5.

**Q10 → (c) 42.**
Differences: $4, 6, 8, 10$ — increasing by 2, so the next difference is 12 and the answer is $30 + 12 = 42$. Equivalently, $a_n = n(n+1)$ (§3.2, quadratic with second difference 2).
*Why not (b) 40:* that would use constant difference 10 (arithmetic after the first step only), but the differences are not constant. *Why not (a) 36:* that ignores the growth of the differences.

**Q11 → (b) False cause.**
The argument uses *time order* (crowing before sunrise) as proof of *causation*. This is the *post hoc ergo propter hoc* ("after this, therefore because of this") fallacy, a form of false cause (§1.9, §1.11 item 9). The solar system does not wait for a bird.
*Why not (a):* ad hominem attacks a person. *Why not (c):* false dilemma offers two options. *Why not (d):* circular reasoning uses the conclusion as a premise.

**Q12 → (c) Carrot.**
Apple, mango and banana are fruits; carrot is a root vegetable. "Fruit" is a standard class and leaves exactly one item out (§2.6).
*Why not (a) Apple:* all four are edible plants, so the class must be narrower. "Sweet" would also separate banana and mango, so it is not the intended property — the sharpest class is fruit versus vegetable.

**Q13 → (b) Cut.**
Bridge: "A pen is used to write." → "A knife is used to ___." → cut (§2.3, relationship 1).
*Why not (a) Sharp:* that is a property of the knife, not a function. *Why not (c) Metal:* that is the material, and the given pair is function, not material. *Why not (d) Kitchen:* that is a place, again a different relation.

**Q14 → (b) 35.**
Multiples of 7: $7 \times 1, 7 \times 2, 7 \times 3, 7 \times 4$. Next is $7 \times 5 = 35$. Difference table: constant $d = 7$ (§3.4).
*Why not (a) 32 or (c) 36:* both break the constant difference. *Why not (d) 42:* that is $7 \times 6$, one step too far — a classic off-by-one (§3.14 item 6).

**Q15 → (d) None of these follows necessarily.**
Draw the sets. "All engineers are graduates" puts engineers inside graduates. "Some graduates are rich" says the rich region overlaps graduates — but the overlap may be entirely *outside* the engineers. So no engineer need be rich, and it is also not forced that none is rich. Both (a) and (c) claim more than the premises give.

```
  Graduates: ____________________
            /    ______          \
           |    | engi- |         |
           |    | neers |         |
           |     \_____/          |
           |   *** rich ***       |
            \____________________/
```
*Why not (b):* nothing supports "all". *This is the same shape as the classic trap in §1.4(E)(vi).*

## Level 2 solutions

**Q16 → (c) 191.**
Test the "double and add" form (§3.10): $2 \times 5 + 1 = 11$ ✓; $2\times11+1 = 23$ ✓; $2\times23+1 = 47$ ✓; $2\times47+1 = 95$ ✓. So the rule is $a_{n+1} = 2a_n + 1$. Next: $2 \times 95 + 1 = 191$.
*Why not (b) 189:* that is $2\times95 - 1$, which would give $2\times47-1 = 93 \ne 95$. *Why not (a) 185:* would need the rule "double then subtract 5", which fails on the first pair.

**Q17 → (c) 37.**
Compare with squares: $2 = 1+1$, $5 = 4+1$, $10 = 9+1$, $17 = 16+1$, $26 = 25+1$. So $a_n = n^2 + 1$ (§3.6, offsets). For $n = 6$: $36 + 1 = 37$.
*Why not (a) 35:* that would be $36 - 1 = n^2 - 1$, but $n^2-1$ starts $0, 3, 8, 15, 24$, not our terms. *Why not (b) 36:* that is the square itself; every term here is one *more* than a square.

**Q18 → (c) 216.**
The terms are $1^3, 2^3, 3^3, 4^3, 5^3$. Next: $6^3 = 216$.
*Why not (a) 196:* that is $14^2$, a square, not the next cube. *Why not (d) 225:* $15^2$. The check that decides: cube differences are $7, 19, 37, 61$, which grow quickly — a signature of cubes (§3.6).

**Q19 → (c) 159.**
Test $\times 2 + 1$: $4 \to 9$ ✓ ($8+1$); $9 \to 19$ ✓ ($18+1$); $19 \to 39$ ✓; $39 \to 79$ ✓. Next: $2\times79+1 = 159$.
*Why not (b) 155:* that would come from "add 76", a rule with no pattern. *Why not (a) 149:* $2\times79 - 9$; the constant 9 does not appear anywhere else.

**Q20 → (b) 40.**
Difference table with signs:

```
100   96   88   76   60   ?
   -4   -8   -12  -16
```

The differences are $-4, -8, -12, -16$, decreasing by 4 each time, so the next is $-20$: $60 - 20 = 40$.
*Why not (d) 20 or (c) 44:* (d) subtracts 40, treating the differences as doubling; (c) adds 44, which reverses the sign. Sign handling is the trap here (§3.14 item 4).

**Q21 → (b) 120.**
$9^2 = 81$, and $80 = 81 - 1$, so the rule is $b = a^2 - 1$. Apply: $11^2 - 1 = 121 - 1 = 120$ (§2.5 table).
*Why not (a) 110:* that is $11 \times 10$, a "product of consecutive numbers" rule that fails for the first pair ($9\times10 = 90 \ne 80$). *Why not (c) 122:* that is $11^2 + 1$, but the given pair has $-1$. *Why not (d) 132:* $11 \times 12$, again a rule that does not fit the given pair.

**Q22 → (c) 182.**
$121 = 11^2$, $144 = 12^2$, $169 = 13^2$, $196 = 14^2$; 182 is not a perfect square (it lies between $13^2 = 169$ and $14^2 = 196$). Perfect square is the property that isolates exactly one item (§2.6).
*Why not (a) 121 or (b) 144 or (d) 196:* all are squares, so none of them can be the odd one under the class "perfect square". Checking a second candidate property (parity) splits the list 3–2, which is not a valid classification.

**Q23 → (c) 21.**
Each term equals the sum of the previous two (§3.3, Fibonacci-type): $1+1=2$, $1+2=3$, $2+3=5$, $3+5=8$, $5+8=13$. Next: $8+13 = 21$.
*Why not (a) 18:* adding 5 to 13 works only for one step; check $13 = 8+5$? The rule is "sum of the two previous", and $8+5$ uses 5, which is *three* terms back. *Why not (d) 26:* doubling 13, which does not fit $8 \to 13$.

**Q24 → (c) 25.**
Substitute in the stated order: $3 \oplus 4 = 3^2 + 4^2 = 9 + 16 = 25$.
*Why not (a) 7:* that is $3+4$, the plain sum; the symbol means sum of *squares*. *Why not (d) 49:* that is $(3+4)^2$, squaring the sum instead of summing the squares. *Why not (b) 12:* $3\times4$, a different operation.

**Q25 → (b) 7.**
$a \bigstar b = ab - (a+b)$. With $a = 5$, $b = 3$: $5 \times 3 - (5+3) = 15 - 8 = 7$.
*Why not (c) 8:* that is just $a+b$. *Why not (d) 15:* that is just $ab$ — the subtraction was skipped. *Why not (a) 2:* $15 - 13$ comes from a wrong bracket expansion.

**Q26 → (b) 81.**
Differences: $5, 10, 15, 20$. Next difference $25$; $56 + 25 = 81$ (§3.7, Example 2).
*Why not (d) 91:* that is $56 + 35$, skipping the 25 step. *Why not (a) 76:* that adds 20 again, ignoring the growth. Always extend the *differences*, not the terms.

**Q27 → (b) Artefacts.**
Bridge: "A library is a place that keeps/holds books (for public viewing)." Apply: "A museum is a place that keeps/holds ___." → artefacts (§2.3, relationship 7/9).
*Why not (a) Visitors:* visitors are the people who come, not what is kept. *Why not (c) Tickets:* tickets are sold, not collected as the museum's content. *Why not (d) Guards:* staff, not content. The sentence "keeps/holds" is what eliminates all three.

**Q28 → (a) The new bridge leads where the traveller needs to go.**
Apply the negation test (§1.7). Negate (a): "the new bridge does not lead where the traveller needs to go." Then "take it, it is shorter" is useless advice — the argument collapses. So (a) is a necessary assumption.
Negate (b): "the old bridge is open." The advice still makes sense (shorter is better), so (b) is not needed. Negate (c): the bridge is ugly — advice still stands. Negate (d): it was cheap — advice still stands. Only (a) breaks the argument.

**Q29 → (b) 38.**
Differences: $3, 5, 7, 9$ — consecutive odd numbers, so the next is 11 and the answer is $27 + 11 = 38$. Equivalently $a_n = n^2 + 2$ (§3.7).
*Why not (a) 36:* that adds 9 again. *Why not (c) 39:* that adds 12, breaking the odd-difference pattern.

**Q30 → (c) 30.**
Differences: $1, 3, 5, 7$ — odd numbers again, so the next difference is 9: $21 + 9 = 30$. Equivalently $a_n = n^2 - n + 5$; either way the arithmetic gives 30.
*Why not (a) 28:* adds 7 again. *Why not (d) 36:* adds 15, which does not continue the odd sequence.

## Level 3 solutions

**Q31 → (b) 252.**
Compare with cubes (§3.6):

```
Cubes:    1    8    27    64    125
Terms:    2    12   36    80    150
Diff:     1    4    9     16    25   = n^2
```

So $a_n = n^3 + n^2 = n^2(n+1)$. For $n = 6$: $216 + 36 = 252$.
*Independent check by differences:* first differences $10, 24, 44, 70$; second $14, 20, 26$; third $6, 6$ (constant), so cubic, and continuing upward gives $26+6 = 32$, $70+32 = 102$, $150+102 = 252$ ✓.
*Why not (c) 270:* that is $6^3 + 6^2 + 18$; no rule supports the extra 18. *Why not (a) 240:* 240 is $n^2(n+1)$ for $n$ between 5 and 6 — a rounding-style error.

**Q32 → (c) 97.**
Test $\times 2 - 1$: $2\times4-1 = 7$ ✓; $2\times7-1 = 13$ ✓; $2\times13-1 = 25$ ✓; $2\times25-1 = 49$ ✓. Next: $2\times49-1 = 97$.
*Why not (b) 95:* that is $2\times49-3$; the constant must be the same every step. *Why not (a) 93 or (d) 99:* neither continues the verified rule.

**Q33 → (d) 40.**
Split into odd and even positions (§3.9):

```
Positions 1,3,5,7:  2, 4, 8, 16   -> x2  (7th term = 16)
Positions 2,4,6,8:  5, 10, 20, ?  -> x2  (8th term = 40)
```

The 8th term is in the even row, so the answer is 40.
*Why not (b) 32:* that continues the *odd* row, i.e. it gives the 9th term, not the 8th. This off-by-one is the designed trap. *Why not (a) 24:* no rule gives 24 from 28 or 16.

**Q34 → (b) 8.**
Odd positions: $1, 2, 4, ?$ (positions 1, 3, 5, 7), doubling each time, so the 7th term is 8. Even positions: $4, 8, 16$, also doubling, which confirms the pattern.
*Why not (d) 32:* 32 is the next *even*-position value (the 8th term), not the 7th. *Why not (a) 6 or (c) 12:* neither fits the doubling sequence in the odd positions.

**Q35 → (c) 100.**
Reading the entries in order gives $4, 9, 16, 25, 36, 49, 64, 81$, which are $2^2$ through $9^2$. The next square is $10^2 = 100$. Column check confirms: column 1 is $2^2, 5^2, 8^2$ (bases $+3$); column 3 is $4^2, 7^2, ?$ (bases $+3$) → $10^2 = 100$ (§3.11).
*Why not (d) 121:* that is $11^2$ and skips a term. *Why not (b) 99:* not a square. Two independent readings agree on 100, which is what makes it safe.

**Q36 → (c) 100.**
Rule: output = $($first$)^2 + ($second$)^2$. Check: $3^2+4^2 = 9+16 = 25$ ✓; $5^2+12^2 = 25+144 = 169$ ✓. Apply: $6^2+8^2 = 36+64 = 100$. (The pairs are the Pythagorean triples $3,4,5$; $5,12,13$; $6,8,10$.)
*Why not (a) 84:* that is $6 \times 14$ or $6\times8 + 36$; no consistent rule. *Why not (d) 144:* that is $(6+8)^2 - 52$; also the square of 12, which is not produced from 6 and 8 by one operation. *Why not (b) 96:* $6\times8\times2$, a rule that fails the first pair ($3\times4\times2 = 24 \ne 25$).

**Q37 → (c) 37.**
The terms are the primes from 17 onward, skipping none: $17, 19, 23, 29, 31, 37$ (§3.6). *Why not (a) 33:* $33 = 3\times11$, composite. *Why not (b) 35 and (d) 39:* both composite (35 = 5×7, 39 = 3×13). The differences $2, 4, 6, 2$ look random — which is the signal to test "primes".

**Q38 → (c) 28.**
Differences: $12-7 = 5$, $19-12 = 7$; the missing term then $39 - ?$ and $52 - 39 = 13$. The differences are $5, 7, 9, 11, 13$ — consecutive odd numbers. So the missing term is $19 + 9 = 28$, and check: $28 + 11 = 39$ ✓, $39 + 13 = 52$ ✓. **Verification from both sides is what makes a missing-middle answer safe.**
*Why not (d) 30:* then differences would be $5, 7, 11, 9, 13$ — the order breaks. *Why not (a) 26:* differences $5, 7, 7, 13, 13$ — two repeated steps, not a pattern.

**Q39 → (b) Uncle.**
Step 1: A is male (brother) and is a sibling of B. Step 2: B is a sibling of C, so A, B, C are all siblings. Step 3: C is D's father, and A is C's brother, so A is D's father's brother, i.e. D's uncle.
*Why not (a) Father:* C is the father, and A is a different person. *Why not (c) Brother:* that would need A and D to share parents, which the statements do not say. *Why not (d) Grandfather:* that would be C's father (or D's mother's father), not C's brother. Draw the tree:

```
      (parents)
      /   |    \
     A    B    C
               |
               D
```

**Q40 → (b) 127.**
Compare with cubes: $3 = 1+2$, $10 = 8+2$, $29 = 27+2$, $66 = 64+2$. So $a_n = n^3 + 2$. For $n = 5$: $125 + 2 = 127$ (§3.6).
*Why not (a) 125:* that is the cube alone; the $+2$ is in all four given terms. *Why not (c) 128:* that is $2^7$, and it would need the offset to be $+3$ on the last step. *Why not (d) 133:* no consistent offset.

**Q41 → (c) 91.**
Differences: $4, 9, 16, 25 = 2^2, 3^2, 4^2, 5^2$. Next difference $6^2 = 36$; $55 + 36 = 91$ (§3.7, Example 1).
*Why not (b) 89:* no rule gives 34 as the next difference. *Why not (a) 85:* adds 30, which is not a square. Note that 30 *is* a term of another series ($n(n+1)$); mixing pattern families is the trap.

**Q42 → (b) 124.**
Compare with cubes: $0 = 1-1$, $7 = 8-1$, $26 = 27-1$, $63 = 64-1$. So $a_n = n^3 - 1$. For $n = 5$: $125 - 1 = 124$.
*Why not (a) 121:* that is $11^2$; the series is cubic, not quadratic. *Why not (c) 126 or (d) 128:* different offsets. A useful cross-check: cube differences are $7, 19, 37$, whose second differences are $12, 18$ — consistent with a cubic. Squares would give much smaller differences (here $5^2 \to 6^2$ differences would be 9, 11, not 19, 37).

**Q43 → (c) 7.**
Substitute: $x @ 2 = 2x + 3(2) = 2x + 6$. Set equal to 20: $2x + 6 = 20$, so $2x = 14$, so $x = 7$ (§3.12, Example 4).
*Why not (d) 8:* $2(8)+6 = 22 \ne 20$. *Why not (a) 5:* $10 + 6 = 16$. *Why not (b) 6:* $12+6 = 18$. Always substitute back to check.

**Q44 → (a) No snakes have fur.**
"No reptiles have fur" and "all snakes are reptiles" put snakes strictly inside reptiles, which are strictly outside "furry things". Hence no snake is furry. Form: No $A$ are $B$; all $C$ are $A$; therefore no $C$ are $B$ — a valid categorical syllogism (§1.4(E)(vi)).

```
   Reptiles:  ______________________
             /    ______            \
            |    |snakes|            |
            |     \____/             |
             \______________________/
                   (fur is entirely outside)
```
*Why not (b):* contradicts the conclusion that follows. *Why not (c):* this reverses the direction and is not supported. *Why not (d):* a valid conclusion does exist, so "nothing follows" is false.

## Level 4 solutions

**Q45 → (c) 93.**
Differences: $1, 4, 9, 16, 25 = 1^2, 2^2, 3^2, 4^2, 5^2$. Next difference $36$; $57 + 36 = 93$ (§3.8, Example 2).
*Why not (b) 91:* that adds 34, which is not the next square. *Why not (a) 87:* adds 30, a term from the $n(n+1)$ family — the wrong family. Verify the rule on all six given terms before answering: $2+1=3$ ✓, $3+4=7$ ✓, $7+9=16$ ✓, $16+16=32$ ✓, $32+25=57$ ✓.

**Q46 → (c) 73.**
Each term is the sum of the two previous terms: $5+6 = 11$ ✓, $6+11 = 17$ ✓, $11+17 = 28$ ✓, $17+28 = 45$ ✓. Next: $28+45 = 73$.
*Why not (d) 75:* that is $2\times45 - 15$; no such rule. *Why not (b) 71:* no rule gives it. The check that matters: the sum rule must fit *four* independent pairs, and it does — so it is not a coincidence.

**Q47 → (c) 75.**
Differences: $1, 2, 4, 8, 16$ — doubling each time. Next difference $32$; $43 + 32 = 75$ (§3.7 with a geometric difference row).
*Why not (b) 65:* that adds 22. *Why not (d) 85:* that adds 42, breaking the doubling. Notice the series *looks* like "add increasing amounts", so the doubling is easy to miss; the difference table makes it visible at once.

**Q48 → (b) 104.**
Find the rule from the two examples. $16 \to 68$: $68 = 4\times16 + 4 = 64+4$. Check $20 \to 84$: $4\times20 + 4 = 84$ ✓. So the rule is $4n + 4$. Apply: $4\times25 + 4 = 104$.
*Why not (a) 100:* that is $4\times25$, i.e. the rule without the $+4$ — but the $+4$ is present in both examples. *Why not (c) 108 / (d) 112:* they need constants $+8$ or $+12$, which fail the given examples. This is the "use every given example" rule (§3.11 caution).

**Q49 → (c) 218.**
Rows are (first, second, third). Test "cube the first, add the second": $5^3 + 3 = 125+3 = 128$ ✓; $4^3 + 7 = 64+7 = 71$ ✓. Apply to row 3: $6^3 + 2 = 216+2 = 218$.
*Why not (b) 216:* that is the cube alone, ignoring the second column. *Why not (d) 220:* no rule gives $+4$. The rule must use every number in the row — a rule that ignores a column is not the rule (§3.11).

**Q50 → (b) 14.**
Inner bracket first: $3 \% 5 = 3^2 - 5 = 9 - 5 = 4$. Then the outer: $4 \% 2 = 4^2 - 2 = 16 - 2 = 14$ (§3.12, Example 3).
*Why not (a) 12:* no consistent reading. *Why not (d) 44:* that comes from $3^2 - (5^2-2) = 9-23$ — wrong nesting. *Why not (c) 16:* that forgets the final $-2$. The order of evaluation is the whole question.

**Q51 → (d) D.**
Write the chain: D > A > B > C. Derivation: "A taller than B" gives A > B; "C shorter than B" gives B > C; "D taller than A" gives D > A. Combining: D > A > B > C. The tallest is D.
*Why not (a) A:* A is taller than B and C, but D beats A. *Why not (b) B or (c) C:* both are below A. **Rewrite "shorter than" as "less than" before chaining** — mixing the two directions is the trap.

**Q52 → (d) 7776.**
Write each term as a power: $1 = 1^0$, $2 = 2^1$, $9 = 3^2$, $64 = 4^3$, $625 = 5^4$. The rule is $a_n = n^{\,n-1}$. Next: $6^5 = 7776$.
*Why not (b) 3125:* that is $5^5$ — it repeats the base 5 instead of moving to base 6. *Why not (c) 4096:* that is $4^6$ — base and exponent swapped. *Why not (a) 1296:* that is $6^4$, again the wrong exponent. Write the powers out; do not compute in your head.

**Q53 → (c) 1440.**
Ratios: $4/2 = 2$, $12/4 = 3$, $48/12 = 4$, $240/48 = 5$. The multipliers are $2, 3, 4, 5$, so the next multiplier is 6: $240 \times 6 = 1440$.
*Why not (a) 960:* that multiplies by 4 again. *Why not (d) 1920:* that multiplies by 8, skipping 6 and 7. *Why not (b) 1200:* that adds 960; the operation is multiplicative, not additive (§3.14 item 3).

**Q54 → (b) 24.**
Write the operations under the terms:

```
Terms:   3   7   6   14   12   28   ?
Ops:       +4   -1   +8   -2   +16   -4?
```

The additions double ($4, 8, 16$) and the subtractions double ($1, 2, 4$), so the next operation is $-4$: $28 - 4 = 24$ (§3.8, Example 3).
*Why not (d) 56:* that doubles 28; but 28 is followed by a *subtraction* in the pattern, not a doubling. *Why not (a) 22 or (c) 26:* neither follows the doubling pattern of the subtractions ($1, 2, 4$).

**Q55 → (a) Raj had a ticket.**
"$A$ only if $B$" means $A \to B$ (§1.8). Here $A$ = you enter the hall, $B$ = you have a ticket. So entering implies having a ticket. Raj entered, so by modus ponens Raj had a ticket.
*Why not (c):* that is the converse ($B \to A$), which does not follow — some ticket-holders may have been turned away. *Why not (b):* contradicts the conclusion. *Why not (d):* a conclusion does follow.

**Q56 → (b) If the ground is not wet, it did not rain.**
Option (b) is the **contrapositive** of the given statement, and a statement and its contrapositive are logically equivalent (§1.4(E)(v), truth table).
*Why not (a):* that is the converse. A water tanker could wet the ground, so (a) is not guaranteed.
*Why not (c):* that is the inverse. Rain may be absent while a sprinkler wets the ground, so (c) is not guaranteed.
*Why not (d):* floods are mentioned nowhere; the option adds content. Comparing converse, inverse and contrapositive is the standard shape of this question; only the contrapositive survives.

---

## Score guide

| Score (out of 56) | What it means | What to do next |
|---|---|---|
| 45–56 | Strong. Rules are found reliably. | Work on speed: 60–75 s per MCQ. Redo Level 4 only. |
| 33–44 | Good base, uneven. | Reread the parts behind your wrong answers; redo the difference-table drills (§3.2, §3.7). |
| 22–32 | Patterns are being guessed, not derived. | Reread Part 3 §§3.2–3.10 and rewrite every missed series as a difference table by hand. |
| below 22 | Foundational gaps. | Start again at Part 1 §1.2 and Part 2 §2.2; do the Level 1 and 2 sets twice before Level 3. |

A note on the score: this is a practice set written for learning, not a mock exam with calibrated difficulty. Use it to find weak topics, not to predict your GATE score.

---

# References

## Official sources (syllabus and exam rules)

1. **GATE 2027 official website**, Indian Institute of Technology Madras (organising institute). <https://gate2027.iitm.ac.in/> — the authoritative source for exam dates, pattern, and mark distribution.
2. **GATE 2027 Examination Papers and Syllabus**, official syllabus page. <https://gate2027.iitm.ac.in/exam_papers_and_syllabus> — the General Aptitude (GA) syllabus, whose Section 3 is "Analytical Aptitude: Logic: deduction and induction, Analogy, Numerical relations and reasoning", is the basis of this chapter.
3. **IIT Madras press release on GATE 2027**, 20 July 2026. <https://www.iitm.ac.in/happenings/press-releases-and-coverages/iit-madras-announces-dates-syllabus-revision-new-paper> — confirms the organising institute, exam dates and syllabus revision.

## Logic, reasoning and fallacy references (supporting material)

4. Stanford Encyclopedia of Philosophy, **"Aristotle's Logic"**. <https://plato.stanford.edu/entries/aristotle-logic/> — the origin of the categorical syllogism and the square of opposition used in §1.4 and §1.10.
5. Stanford Encyclopedia of Philosophy, **"Fallacies"**. <https://plato.stanford.edu/entries/fallacies/> — the scholarly treatment of what a fallacy is; supports §1.11.
6. Stanford Encyclopedia of Philosophy, **"Necessary and Sufficient Conditions"**. <https://plato.stanford.edu/entries/necessary-sufficient/> — supports §1.8.
7. Stanford Encyclopedia of Philosophy, **"Inductive Logic"**. <https://plato.stanford.edu/entries/logic-inductive/> — supports §1.5 and §1.6.
8. Stanford Encyclopedia of Philosophy, **"Informal Logic"**. <https://plato.stanford.edu/entries/logic-informal/> — on argument, validity and premise–conclusion structure.
9. Internet Encyclopedia of Philosophy, **"Fallacies"**, Bradley Dowden. <https://iep.utm.edu/fallacy/> — a compact catalogue that matches the list in §1.11.
10. Copi, Irving M., Cohen, Carl, and McMahon, Kenneth. *Introduction to Logic*, 14th edition. Pearson, 2013. — the standard textbook for validity, soundness, syllogisms and fallacies. (Print book; no stable free URL. Check your library.)
11. Rosen, Kenneth H. *Discrete Mathematics and Its Applications*, 8th edition. McGraw-Hill, 2018. Chapters 1 and 2. — truth tables, rules of inference, and quantified statements; supports §1.4.

## Pattern and sequence references

12. **OEIS — The On-Line Encyclopedia of Integer Sequences**. <https://oeis.org/> — a searchable database of integer sequences. If a series in practice resists you, enter its first few terms here to see whether it is a known sequence.
13. Hardy, G. H. *A Course of Pure Mathematics*, 10th edition. Cambridge University Press, 1952. — for arithmetic and geometric progressions and their sums (§3.4, §3.5, §3.13).

## How to use these references

- Items 1–3 are **official**: they define what you must know.
- Items 4–11 are **supporting**: they explain the concepts in Part 1 more deeply than the exam requires. Read them if a point is still unclear; you do not need them for the exam.
- Items 12–13 are **enrichment**: useful for extra practice and for checking a sequence, not required reading.

All URLs above were checked for this chapter. If a link later changes, search the site for the title.

---

*End of chapter. You now have the full Analytical Aptitude syllabus — logic (deduction and induction), analogy, and numerical relations and reasoning — built from first principles, with 56 original practice questions and full solutions.*
