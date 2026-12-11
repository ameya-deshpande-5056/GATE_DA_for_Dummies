# GATE DA General Aptitude — Quantitative Aptitude: A Complete Beginner's Guide

> **Who this chapter is for.** A student who wants to prepare for GATE Data Science and Artificial Intelligence (DA), who finds quantitative reasoning intimidating, and who wants every idea — from percentages to logarithms to mensuration — explained from zero, with clear examples and every calculation step shown.
>
> **How to read it.** Read the parts in order. Each part teaches one area of the syllabus, works through examples step by step, lists common traps, and ends with a practice set. Do the practice sets only after reading the rules. Then check the complete answer key at the end, which explains every solution in detail. Use the formula tables and the mental-calculation card as reference while you practise.

---

## Table of Contents

- [Part 0 — What Quantitative Aptitude Is, and How GATE Tests It](#part-0--what-quantitative-aptitude-is-and-how-gate-tests-it)
- [Part 1 — Data Interpretation](#part-1--data-interpretation)
- [Part 2 — Numerical Computation and Estimation](#part-2--numerical-computation-and-estimation)
- [Part 3 — Mensuration and Geometry](#part-3--mensuration-and-geometry)
- [Part 4 — Elementary Statistics and Probability](#part-4--elementary-statistics-and-probability)
- [Part 5 — Mixed Practice and Examination Strategy](#part-5--mixed-practice-and-examination-strategy)
- [Part 6 — Complete Answer Key with Explanations](#part-6--complete-answer-key-with-explanations)
- [Appendix A — Formula Reference Tables](#appendix-a--formula-reference-tables)
- [Appendix B — Mental Calculation and Estimation Card](#appendix-b--mental-calculation-and-estimation-card)
- [References](#references)

---

## Part 0 — What Quantitative Aptitude Is, and How GATE Tests It

### 0.1 The official syllabus, in plain words

The official GATE 2027 General Aptitude (GA) syllabus divides Quantitative Aptitude into three broad areas. This chapter covers all of them:

> "Data interpretation: data graphs (bar graphs, pie charts, and other graphs representing data), 2-and 3-dimensional plots, maps, and tables. Numerical computation and estimation: ratios, percentages, powers, exponents and logarithms, permutations and combinations, and series. Mensuration and geometry, Elementary statistics and probability."

In plain English, this means you must be able to:

- Read a table or a graph and pull out the numbers you need.
- Work with ratios, percentages, powers, exponents, logarithms, permutations, combinations, and number series.
- Compute lengths, areas, surface areas, and volumes of common shapes.
- Compute averages (mean, median, mode), simple probabilities, and measures of spread.

Two words matter here:

- **Computation** means carrying out a calculation correctly.
- **Estimation** means getting a good enough answer quickly, often without working out every digit.

GATE does not ask you to memorise a long list of formulas and recite them. It asks you to *use* them: to pick the right formula, substitute the right numbers, and decide which answer option is correct — often by estimating rather than by calculating exactly.

### 0.2 How the section is marked

General Aptitude is a compulsory part of every GATE paper. It carries **15 marks out of 100**, and it has about **10 questions** (a mix of 1-mark and 2-mark questions). Quantitative Aptitude is one part of General Aptitude; the rest is verbal, analytical, and spatial aptitude.

The quantitative questions are usually the most calculation-heavy part of GA, but they are also the most predictable. If you know the standard formulas and the standard traps, you can solve many of them quickly.

> **Note on weightage.** This chapter does not claim any exact number of quantitative questions per year. The paper pattern can change. Prepare the whole syllabus.

### 0.3 The question shapes you will meet

Almost every quantitative question is one of these:

| Shape | What it looks like | What it tests |
|---|---|---|
| **Direct computation** | "The value of $\log_2 32$ is..." | Knowing and applying a formula |
| **Data interpretation** | A table or graph followed by "What is the percentage increase...?" | Reading data, choosing the right numbers |
| **Percentage / ratio word problem** | "A's salary is 20% more than B's. By what percent is B's salary less than A's?" | Percentages, ratios, careful reading |
| **Permutation / combination** | "In how many ways can 5 books be arranged..." | Counting, order matters or not |
| **Series** | "Find the next term: 2, 6, 12, 20, __" | Spotting a pattern |
| **Mensuration** | "Find the volume of a cylinder of radius..." | Geometry formulas |
| **Probability** | "A card is drawn. What is the probability it is a king..." | Sample space, counting favourable cases |
| **Estimation / approximation** | "The value is closest to..." | Quick mental math, eliminating options |

### 0.4 Calculator policy

GATE provides an **on-screen virtual calculator** during the test. You may not bring your own calculator. This means:

- You should be comfortable doing simple arithmetic by hand or mentally.
- You should use the on-screen calculator only for longer computations, not for every step.
- Practise estimation so you can eliminate wrong options without touching the calculator.

### 0.5 How to use this chapter

1. Read each subsection in order. Do not skip the "intuition" part — it is where you build understanding.
2. Work through every worked example with a pen and paper. Do not just read the solution; reproduce it.
3. Attempt the practice set at the end of each part without looking at the answers.
4. Check your answers in Part 6. Read the explanation even for questions you got right, to confirm your reasoning.
5. Keep Appendix A (formulas) and Appendix B (mental math) open while you practise.

Now we begin with Part 1: Data Interpretation.

---

## Part 1 — Data Interpretation

### 1.1 What is data interpretation, and why do we need it?

**Data** is information in the form of numbers, categories, or measurements. **Data interpretation** means looking at that information — often shown as a table or a graph — and answering questions about it.

You need this skill because:
- Real-world information is rarely given as a single number. It is usually given as a table, a chart, or a graph.
- GATE wants to test whether you can find the *relevant* numbers quickly, ignore the irrelevant ones, and perform the right calculation.

#### The systematic method for any data-interpretation question

Always follow these four steps, in this order:

**Step 1 — Understand what is being asked.** Read the question first (before you study the graph). Decide whether you need a total, an average, a percentage, a ratio, or a comparison.

**Step 2 — Identify the relevant source.** Look at the table or graph. Note its title, the units (thousands, lakhs, crores, percent), and the axes or labels.

**Step 3 — Extract only the numbers you need.** Do not copy the whole table. Pick out the exact cells or points the question refers to.

**Step 4 — Perform the calculation.** Use the formula (percentage change, ratio, average, etc.) and compare with the options.

> **Golden rule:** The graph is not the answer. The graph only gives you numbers. The calculation gives you the answer.

### 1.2 Understanding numerical data

Before you read any graph, check these three things:

1. **The title:** What is the data about? (Example: "Exports of cotton, 2018–2023.")
2. **The units:** Are the numbers in thousands, lakhs, crores, percentages, or plain counts? A value of "50" could mean 50 rupees or 50 lakh rupees — the unit changes everything.
3. **The time period:** Is it yearly, monthly, quarterly? Are you comparing the same period across two charts?

### 1.3 Reading tables

A table arranges data in rows and columns. Each cell holds one value.

#### Example table

| Year | Rice production (million tonnes) | Wheat production (million tonnes) |
|:---:|:---:|:---:|
| 2018 | 110 | 95 |
| 2019 | 115 | 100 |
| 2020 | 120 | 105 |
| 2021 | 125 | 110 |
| 2022 | 130 | 115 |

#### Worked Example 1.1

**Question:** What was the total rice production in 2020 and 2021 combined?

**Solution:**
- Step 1: We need the sum of rice production for 2020 and 2021.
- Step 2: From the table, rice production in 2020 = 120 million tonnes; rice production in 2021 = 125 million tonnes.
- Step 3: Total = $120 + 125 = 245$ million tonnes.

**Answer:** 245 million tonnes.

#### Worked Example 1.2

**Question:** In which year was wheat production exactly 105 million tonnes?

**Solution:** Scan the "Wheat production" column: 95, 100, 105, 110, 115. The value 105 appears in row 2020.

**Answer:** 2020.

#### Common trap with tables

Students often read the wrong row or column. Always trace with your finger (or eyes): first go down the correct column, then across the correct row, and read the value at the intersection.

### 1.4 Bar graphs

A bar graph uses rectangular bars to compare quantities across categories. The height (or length) of each bar represents the value. Bars can be vertical or horizontal.

#### Simple bar graph

Each bar represents one category.

```
Exports (in crore rupees)
   |
100|           ___
   |          |   |
 80|    ___   |   |   ___
   |   |   |  |   |  |   |
 60|   |   |  |   |  |   |  ___
   |   |   |  |   |  |   |  | |
 40|___|   |  |   |  |   |  | | |
   | A   |  | B |  | C |  | D |  | E|
   +--------------------------------
        2018 2019 2020 2021 2022
```

#### Grouped bar graph

Bars for different groups are placed side by side within each category (for example, rice and wheat side by side for each year).

#### Stacked bar graph

One bar is divided into coloured segments, each segment representing a part of the whole. The total height is the sum of all segments.

#### Worked Example 1.3 (simple bar graph)

Suppose the bar heights for a product's sales over five years are:

| Year | Sales (lakh units) |
|:---:|:---:|
| 2018 | 40 |
| 2019 | 55 |
| 2020 | 70 |
| 2021 | 60 |
| 2022 | 85 |

**Question:** What is the average annual sales over these five years?

**Solution:**
- Total sales = $40 + 55 + 70 + 60 + 85 = 310$ lakh units.
- Number of years = 5.
- Average = $310 / 5 = 62$ lakh units per year.

**Answer:** 62 lakh units.

#### Worked Example 1.4 (comparing two bars)

**Question:** By how much did sales in 2022 exceed sales in 2018?

**Solution:** $85 - 40 = 45$ lakh units.

**Answer:** 45 lakh units.

### 1.5 Pie charts

A **pie chart** is a circle divided into slices (sectors), like a real pie cut into pieces. The **entire circle** represents the **total (100% or $360^\circ$)**, and each slice represents one category's share of that total.

Pie charts are used when you want to see **parts of a whole** — for example, how a monthly budget is split across rent, food, transport, and savings, or how a company's total revenue is divided among four regions.

#### Key formulas for pie charts

Because a full circle has $360^\circ$ and represents $100\%$ of the data:

1. **Central angle of a slice** (in degrees):
   $$\text{Angle} = \frac{\text{Part}}{\text{Whole}} \times 360^\circ$$
2. **Percentage share of a slice:**
   $$\text{Percentage} = \frac{\text{Part}}{\text{Whole}} \times 100\%$$
3. **Converting between angle and percentage:**
   - Since $100\%$ corresponds to $360^\circ$, **$1\%$ equals $3.6^\circ$**.
   - To convert percentage to degrees: $\text{Angle} = \text{Percentage} \times 3.6^\circ$.
   - To convert degrees to percentage: $\text{Percentage} = \frac{\text{Angle}}{3.6^\circ}$.

```
        Monthly Budget (Total = Rs. 50,000)
               _.-""""""-._
            .-'  Savings   '-.
          .'   72 deg (20%)   '.
         /  Rent                \
        | 144 deg (40%)          |
        |---------*--------------|
        |  Food       \ Other    |
         \ 108 deg     \ 36 deg /
          '. (30%)      (10%) .'
            '-.____      _.-'
                   """"""
```

#### Worked Example 1.5 (pie chart)

A family's total monthly expenditure is Rs. 50,000, distributed in a pie chart as: Rent = $144^\circ$, Food = $108^\circ$, Savings = $72^\circ$, and Other = $36^\circ$.

**Question:** How much money (in Rs.) is spent on Food, and what percentage of the total is spent on Rent?

**Solution:**
- First check that the angles add up to $360^\circ$: $144^\circ + 108^\circ + 72^\circ + 36^\circ = 360^\circ$.
- **Amount spent on Food:**
  $$\text{Food} = \frac{108^\circ}{360^\circ} \times 50,000 = \frac{3}{10} \times 50,000 = \text{Rs. } 15,000.$$
- **Percentage spent on Rent:**
  $$\text{Rent \%} = \frac{144^\circ}{360^\circ} \times 100\% = 0.4 \times 100\% = 40\%.$$

**Answer:** Rs. 15,000 on Food; 40% on Rent.

#### Common trap with pie charts

Do not compare **absolute amounts** across *two different* pie charts by looking only at slice percentages or angles. A $20\%$ slice of a Rs. 1,00,000 pie (Rs. 20,000) is larger than a $50\%$ slice of a Rs. 30,000 pie (Rs. 15,000). Always check whether the two charts have the same total!

### 1.6 Line graphs

A **line graph** plots data points on a grid (horizontal x-axis and vertical y-axis) and connects consecutive points with straight line segments. The horizontal axis almost always represents **time** (years, months, days, hours).

Line graphs are ideal for showing **how a quantity changes over time** — whether it is rising, falling, staying flat, or fluctuating.

- **Steep upward line:** rapid increase.
- **Gentle upward line:** slow increase.
- **Horizontal (flat) line:** no change.
- **Downward line:** decrease.

```
Temperature (deg C)
  40 |              * (Wed)
  35 |         * (Tue)   \
  30 |    * (Mon)         * (Thu)
  25 |                         * (Fri)
     +--------------------------------
        Mon  Tue  Wed  Thu  Fri
```

#### Worked Example 1.6 (line graph)

A city's noon temperature from Monday to Friday is recorded on a line graph:
- Mon: $30^\circ\text{C}$, Tue: $35^\circ\text{C}$, Wed: $40^\circ\text{C}$, Thu: $30^\circ\text{C}$, Fri: $25^\circ\text{C}$.

**Question:** Between which two consecutive days was the temperature drop steepest, and what was the percentage decrease during that drop?

**Solution:**
- Let us check each day-to-day change:
  - Mon to Tue: $35 - 30 = +5^\circ\text{C}$ (increase).
  - Tue to Wed: $40 - 35 = +5^\circ\text{C}$ (increase).
  - Wed to Thu: $30 - 40 = -10^\circ\text{C}$ (drop of $10^\circ\text{C}$).
  - Thu to Fri: $25 - 30 = -5^\circ\text{C}$ (drop of $5^\circ\text{C}$).
- The steepest drop is from **Wednesday to Thursday** ($10^\circ\text{C}$).
- **Percentage decrease from Wed to Thu:**
  $$\frac{40 - 30}{40} \times 100\% = \frac{10}{40} \times 100\% = 25\%.$$

**Answer:** Wednesday to Thursday; 25% decrease.

### 1.7 Histograms

A **histogram** looks similar to a bar graph, but it represents **continuous numerical data grouped into intervals (bins)** rather than separate categories.

| Feature | Bar Graph | Histogram |
|---|---|---|
| **Data type** | Categorical (e.g., countries, products) | Continuous numerical intervals (e.g., 0–10, 10–20) |
| **Gaps between bars** | Yes, bars are separated | No gaps between adjacent bins |
| **Order of bars** | Can be rearranged | Fixed in numerical order |
| **What represents frequency** | Height of bar | **Area** of bar (equals height when bin widths are equal) |

```
Number of students
  12 |        +---+
  10 |        |   |
   8 |   +----+   +---+
   6 |   |    |   |   |
   4 |---+    |   |   +---+
   2 |   |    |   |   |   |
     +---+----+---+---+---+---
        0-10 10-20 20-30 30-40  Marks
```

#### Worked Example 1.7 (histogram)

The marks of 30 students in a quiz are shown in a histogram with equal bin widths of 10:
- `0–10`: 4 students
- `10–20`: 8 students
- `20–30`: 12 students
- `30–40`: 6 students

**Question:** What percentage of students scored at least 20 marks?

**Solution:**
- Students scoring at least 20 marks = those in `20–30` and `30–40` = $12 + 6 = 18$ students.
- Total students = $4 + 8 + 12 + 6 = 30$.
- Percentage = $\frac{18}{30} \times 100\% = 60\%$.

**Answer:** 60%.

### 1.8 Scatter plots

A scatter plot shows pairs of values as dots on a plane. Each dot has an x-coordinate and a y-coordinate. It is used to see whether two variables are related.

- If dots go upward from left to right: **positive correlation** (as x increases, y increases).
- If dots go downward: **negative correlation**.
- If dots are scattered with no pattern: **no correlation**.

### 1.9 Two-dimensional and three-dimensional plots

- **Two-dimensional (2D) plots:** A graph drawn on a flat plane with an x-axis and a y-axis. Bar graphs, line graphs, and scatter plots are 2D plots.
- **Three-dimensional (3D) plots:** A graph drawn with three axes (x, y, z), often shown in perspective. A 3D bar chart shows values across two categorical variables (for example, product and region) using bar heights.

In GA, you will rarely need to compute anything from a true 3D plot. You mainly need to read off a value or compare two bars. The important skill is not to be intimidated by the 3D appearance — treat each bar's height as its value, just like a 2D bar graph.

### 1.10 Maps

A map question shows data plotted on a geographical map (for example, rainfall by state, or population by region). Different shades or colours represent different ranges of values.

To answer a map question:
1. Identify the region asked about.
2. Read its shade/colour.
3. Match to the legend (key) to get the value or range.
4. Perform any required comparison or calculation.

### 1.11 Comparing datasets

Often you are given two tables or two graphs and asked to compare them. The key is to compute the same quantity for both datasets and then compare.

#### Worked Example 1.8

| Year | Factory A output (units) | Factory B output (units) |
|:---:|:---:|:---:|
| 2020 | 200 | 150 |
| 2021 | 240 | 180 |
| 2022 | 300 | 240 |

**Question:** Which factory had the larger increase in output from 2020 to 2022?

**Solution:**
- Factory A increase: $300 - 200 = 100$ units.
- Factory B increase: $240 - 150 = 90$ units.

Factory A's increase (100) is larger than Factory B's (90).

**Answer:** Factory A.

### 1.12 Percentage change

Percentage change measures how much a quantity has increased or decreased relative to its starting value.

$$ \text{Percentage change} = \frac{\text{New value} - \text{Old value}}{\text{Old value}} \times 100\% $$

If the result is positive, it is a percentage **increase**. If negative, it is a percentage **decrease**.

#### Worked Example 1.9

**Question:** A company's revenue was ₹400 lakh in 2021 and ₹500 lakh in 2022. What is the percentage increase?

**Solution:**
- Increase = $500 - 400 = ₹100$ lakh.
- Percentage increase = $\frac{100}{400} \times 100\% = 25\%$.

**Answer:** 25%.

#### Worked Example 1.10

**Question:** Production fell from 800 units to 680 units. What is the percentage decrease?

**Solution:**
- Decrease = $800 - 680 = 120$ units.
- Percentage decrease = $\frac{120}{800} \times 100\% = 15\%$.

**Answer:** 15%.

#### Important distinction

"Percentage change" and "percentage points" are different:
- If a share rises from 20% to 25%, the **increase is 5 percentage points**, but the **percentage increase is** $\frac{25-20}{20} \times 100\% = 25\%$.

### 1.13 Ratios in data interpretation

A ratio compares two quantities of the same kind, written as $a : b$ or $\frac{a}{b}$.

#### Worked Example 1.11

From the rice/wheat table (Section 1.3): in 2020, rice = 120, wheat = 105.

**Question:** Find the ratio of rice production to wheat production in 2020.

**Solution:** Ratio = $120 : 105$. Divide both by 15: $120/15 = 8$, $105/15 = 7$. So the ratio is $8 : 7$.

**Answer:** $8 : 7$.

#### Worked Example 1.12

In 2022, rice = 130, wheat = 115.

**Question:** Find the ratio of rice to wheat in 2022.

**Solution:** $130 : 115$. Divide both by 5: $26 : 23$.

**Answer:** $26 : 23$.

### 1.14 Trends and patterns

A **trend** is the general direction in which data moves over time:
- **Upward trend:** values generally increase.
- **Downward trend:** values generally decrease.
- **Flat/stable trend:** values stay roughly the same.
- **Fluctuating trend:** values go up and down without a clear direction.

To spot a trend, look at the first and last values and the general shape of the line or bars, not just one jump.

### 1.15 Estimation from graphs

You often do not need the exact value. You can estimate by comparing bar heights or slice sizes to gridlines.

#### Worked Example 1.13

A bar reaches roughly halfway between the 40 and 60 gridlines.

**Estimate:** The value is about 50. If the exact calculation gives 52 or 48, your estimate was good enough to pick the right option.

#### Estimation strategy for MCQs

1. Estimate each option's implied value.
2. Eliminate options that are clearly too high or too low based on the graph.
3. Calculate exactly only for the remaining plausible option(s).

### 1.16 Extracting information from complex visual data

Sometimes a figure combines elements (for example, a table with a bar graph, or two overlaid line graphs). The method is unchanged:

1. Identify exactly what the question asks.
2. Identify which part of the figure holds the needed numbers.
3. Extract those numbers.
4. Calculate.

Do not try to understand the whole figure at once. Extract only what you need.

#### Worked Example 1.14 (combined data)

| Product | 2021 sales (lakh) | 2022 sales (lakh) |
|:---|:---:|:---:|
| P | 100 | 120 |
| Q | 80 | 90 |
| R | 60 | 85 |

**Question:** Which product had the highest percentage growth from 2021 to 2022?

**Solution:**
- P: $\frac{120-100}{100} \times 100 = 20\%$
- Q: $\frac{90-80}{80} \times 100 = 12.5\%$
- R: $\frac{85-60}{60} \times 100 = \frac{25}{60} \times 100 \approx 41.7\%$

Product R has the highest growth.

**Answer:** Product R (about 41.7%).

### 1.17 Worked Examples — mixed data interpretation

#### Worked Example 1.15

The following table shows the number of students (in hundreds) appearing for an exam from five centres:

| Centre | 2019 | 2020 | 2021 | 2022 |
|:---|:---:|:---:|:---:|:---:|
| North | 120 | 130 | 140 | 150 |
| South | 100 | 110 | 115 | 120 |
| East | 90 | 95 | 100 | 105 |
| West | 110 | 115 | 120 | 130 |

**(a)** What was the total number of students from all centres in 2021?

**Solution (a):** Total in 2021 = $140 + 115 + 100 + 120 = 475$ hundreds = 47,500 students.

**(b)** Which centre had the highest increase from 2019 to 2022?

**Solution (b):**
- North: $150 - 120 = 30$
- South: $120 - 100 = 20$
- East: $105 - 90 = 15$
- West: $130 - 110 = 20$

North had the highest increase (30 hundreds).

**(c)** What is the ratio of North centre students in 2020 to South centre students in 2020?

**Solution (c):** North 2020 = 130; South 2020 = 110. Ratio = $130 : 110 = 13 : 11$.

### 1.18 Common mistakes in data interpretation

1. **Reading the wrong year or category.** Always trace row and column carefully.
2. **Confusing "increase in value" with "percentage increase."** A rise from 100 to 110 is +10 in value but +10% in percentage; a rise from 10 to 20 is +10 in value but +100% in percentage.
3. **Forgetting the units.** A table in "millions" and an answer in plain units differ by a factor of a million.
4. **Comparing percentages from different totals.** 20% of a large total can be bigger than 50% of a small total.
5. **Assuming the first bar is the largest.** Always read the axis/gridlines.

---

### Part 1 Practice Set (Q1–Q10)

**Data for Q1–Q3:** Annual production of two crops (in thousand tonnes):

| Year | Crop A | Crop B |
|:---:|:---:|:---:|
| 2018 | 200 | 150 |
| 2019 | 220 | 160 |
| 2020 | 240 | 180 |
| 2021 | 260 | 200 |
| 2022 | 280 | 220 |

**Q1.** What was the total production of Crop A in 2019 and 2020 combined?
- (a) 440 (b) 460 (c) 480 (d) 500

**Q2.** In which year was Crop B production exactly 180 thousand tonnes?
- (a) 2019 (b) 2020 (c) 2021 (d) 2022

**Q3.** What is the ratio of Crop A to Crop B production in 2021?
- (a) 13:10 (b) 14:11 (c) 13:11 (d) 12:11

**Data for Q4–Q6:** Monthly household expenditure (pie chart shares of total ₹50,000):

| Item | Share |
|:---|:---:|
| Food | 30% |
| Rent | 25% |
| Education | 20% |
| Transport | 15% |
| Other | 10% |

**Q4.** How much is spent on Rent?
- (a) ₹10,000 (b) ₹12,500 (c) ₹15,000 (d) ₹20,000

**Q5.** What is the angle of the "Food" slice?
- (a) 90° (b) 100° (c) 108° (d) 120°

**Q6.** How much more is spent on Food than on Transport?
- (a) ₹5,000 (b) ₹6,000 (c) ₹7,500 (d) ₹10,000

**Data for Q7–Q8:** Profit (₹ lakh) over years:

| Year | Profit |
|:---:|:---:|
| 2018 | 40 |
| 2019 | 60 |
| 2020 | 50 |
| 2021 | 80 |
| 2022 | 100 |

**Q7.** Between which two consecutive years did profit increase the most?
- (a) 2018–19 (b) 2019–20 (c) 2020–21 (d) 2021–22

**Q8.** What is the percentage increase in profit from 2020 to 2022?
- (a) 50% (b) 60% (c) 100% (d) 200%

**Q9.** A quantity rises from 200 to 260. What is the percentage increase?
- (a) 20% (b) 25% (c) 30% (d) 35%

**Q10.** A bar reaches approximately the 75 mark on a scale marked 0, 50, 100. The best estimate of its value is:
- (a) 65 (b) 75 (c) 85 (d) 100


---

## Part 2 — Numerical Computation and Estimation

### 2.1 Basic arithmetic

The four operations are addition, subtraction, multiplication, and division. In GATE quantitative questions, you will often combine several operations in one expression.

#### Order of operations (BODMAS/PEMDAS)

When an expression has multiple operations, do them in this order:

1. **B**rackets / Parentheses
2. **O**rders / **E**xponents (powers and roots)
3. **D**ivision and **M**ultiplication (from left to right)
4. **A**ddition and **S**ubtraction (from left to right)

#### Worked Example 2.1

**Question:** Evaluate $12 + 4 \times (6 - 2) \div 2$.

**Solution:**
- Brackets first: $6 - 2 = 4$. Expression becomes $12 + 4 \times 4 \div 2$.
- Division and multiplication left to right: $4 \times 4 = 16$, then $16 \div 2 = 8$. Expression becomes $12 + 8$.
- Addition: $12 + 8 = 20$.

**Answer:** 20.

### 2.2 Fractions and decimals

A **fraction** $\frac{a}{b}$ means $a$ divided by $b$. The top number $a$ is the **numerator**; the bottom number $b$ is the **denominator**.

#### Converting between fractions and decimals

- To convert a fraction to a decimal, divide the numerator by the denominator.
  - Example: $\frac{3}{4} = 3 \div 4 = 0.75$.
- To convert a decimal to a fraction, write it over a power of 10 and simplify.
  - Example: $0.75 = \frac{75}{100} = \frac{3}{4}$.

#### Adding and subtracting fractions

Use a common denominator.

$$ \frac{a}{b} + \frac{c}{d} = \frac{ad + bc}{bd} $$

#### Worked Example 2.2

**Question:** Evaluate $\frac{1}{2} + \frac{1}{3}$.

**Solution:** Common denominator is 6.
$$ \frac{1}{2} + \frac{1}{3} = \frac{3}{6} + \frac{2}{6} = \frac{5}{6} $$

**Answer:** $\frac{5}{6}$.

#### Multiplying and dividing fractions

- Multiply: $\frac{a}{b} \times \frac{c}{d} = \frac{ac}{bd}$.
- Divide: $\frac{a}{b} \div \frac{c}{d} = \frac{a}{b} \times \frac{d}{c} = \frac{ad}{bc}$.

### 2.3 Ratios and proportions

A **ratio** compares two quantities of the same kind, written $a : b$ or $\frac{a}{b}$. The order matters: $a : b$ is generally not the same as $b : a$.

#### Simplifying a ratio

Divide both terms by their greatest common divisor.

**Example:** $12 : 18$. Divide both by 6: $2 : 3$.

#### Proportion

A proportion states that two ratios are equal:

$$ \frac{a}{b} = \frac{c}{d} \quad \Longleftrightarrow \quad ad = bc $$

This is called **cross-multiplication**.

#### Worked Example 2.3

**Question:** If $\frac{x}{4} = \frac{3}{6}$, find $x$.

**Solution:** Cross-multiply: $6x = 4 \times 3 = 12$. So $x = 2$.

**Answer:** $x = 2$.

#### Worked Example 2.4 (ratio word problem)

**Question:** A sum of money is divided between A and B in the ratio 3 : 5. If the total is ₹800, how much does each get?

**Solution:**
- Total parts = $3 + 5 = 8$ parts.
- One part = $800 / 8 = ₹100$.
- A gets 3 parts = $3 \times 100 = ₹300$.
- B gets 5 parts = $5 \times 100 = ₹500$.

**Answer:** A gets ₹300, B gets ₹500.

### 2.4 Percentages (deep dive)

**Percent** means "per hundred." The symbol % means "divided by 100."

$$ x\% = \frac{x}{100} $$

This is the single most important idea: a percentage is just a fraction with denominator 100.

#### Finding x% of a number

$$ x\% \text{ of } N = \frac{x}{100} \times N $$

#### Worked Example 2.5

**Question:** What is 20% of 350?

**Solution:** $20\%$ of $350 = \frac{20}{100} \times 350 = 0.20 \times 350 = 70$.

**Answer:** 70.

#### Worked Example 2.6

**Question:** 15 is what percent of 60?

**Solution:** Let the percent be $p$. Then $\frac{p}{100} \times 60 = 15$.
So $p = \frac{15}{60} \times 100 = \frac{1}{4} \times 100 = 25\%$.

**Answer:** 25%.

#### Converting between percent, fraction, and decimal

| Percent | Fraction | Decimal |
|:---:|:---:|:---:|
| 1% | $\frac{1}{100}$ | 0.01 |
| 10% | $\frac{1}{10}$ | 0.10 |
| 25% | $\frac{1}{4}$ | 0.25 |
| 50% | $\frac{1}{2}$ | 0.50 |
| 75% | $\frac{3}{4}$ | 0.75 |
| 100% | 1 | 1.00 |

### 2.5 Percentage increase and decrease

#### Percentage increase

When a quantity grows from an old value to a new value:

$$ \text{Percentage increase} = \frac{\text{New} - \text{Old}}{\text{Old}} \times 100\% $$

#### Percentage decrease

When a quantity falls:

$$ \text{Percentage decrease} = \frac{\text{Old} - \text{New}}{\text{Old}} \times 100\% $$

#### Worked Example 2.7

**Question:** The price of an item rises from ₹400 to ₹500. What is the percentage increase?

**Solution:** Increase = $500 - 400 = ₹100$.
Percentage increase = $\frac{100}{400} \times 100\% = 25\%$.

**Answer:** 25%.

#### Worked Example 2.8

**Question:** A population falls from 8000 to 7000. What is the percentage decrease?

**Solution:** Decrease = $8000 - 7000 = 1000$.
Percentage decrease = $\frac{1000}{8000} \times 100\% = 12.5\%$.

**Answer:** 12.5%.

#### Increasing or decreasing a number by a percentage

- To **increase** $N$ by $x\%$: new value $= N \times (1 + \frac{x}{100})$.
- To **decrease** $N$ by $x\%$: new value $= N \times (1 - \frac{x}{100})$.

#### Worked Example 2.9

**Question:** Increase 300 by 20%.

**Solution:** $300 \times (1 + \frac{20}{100}) = 300 \times 1.20 = 360$.

**Answer:** 360.

#### Worked Example 2.10

**Question:** After a 10% discount, a shirt costs ₹450. What was the original price?

**Solution:** Let the original price be $P$. After a 10% discount, the customer pays 90% of $P$:
$$ 0.90 \times P = 450 \quad \Longrightarrow \quad P = \frac{450}{0.90} = 500 $$

**Answer:** ₹500.

#### Common trap: increase then decrease by the same percent

If you increase a number by $x\%$ and then decrease the result by $x\%$, you do **not** get back the original number.

**Example:** Start with 100. Increase by 20% → 120. Decrease 120 by 20% → $120 - 24 = 96$. You end at 96, not 100.

This happens because the 20% decrease is applied to a larger base (120), not the original base (100).

### 2.6 Powers and exponents

A power is repeated multiplication. In $a^n$:

- $a$ is the **base**.
- $n$ is the **exponent** (or power).
- $a^n$ means multiply $a$ by itself $n$ times.

**Example:** $2^3 = 2 \times 2 \times 2 = 8$.

#### Special cases

- $a^1 = a$
- $a^0 = 1$ (for $a \neq 0$)
- $a^{-n} = \frac{1}{a^n}$ (a negative exponent means reciprocal)

**Example:** $2^{-3} = \frac{1}{2^3} = \frac{1}{8}$.

### 2.7 Laws of exponents

These laws let you simplify expressions with powers. All assume the same base where shown.

| Law | Formula | Meaning |
|:---|:---|:---|
| Product | $a^m \times a^n = a^{m+n}$ | Add exponents when multiplying |
| Quotient | $\frac{a^m}{a^n} = a^{m-n}$ | Subtract exponents when dividing |
| Power of a power | $(a^m)^n = a^{m \times n}$ | Multiply exponents |
| Power of a product | $(ab)^n = a^n b^n$ | Apply exponent to each factor |
| Power of a quotient | $(\frac{a}{b})^n = \frac{a^n}{b^n}$ | Apply exponent to numerator and denominator |

#### Worked Example 2.11

**Question:** Simplify $2^3 \times 2^4$.

**Solution:** Product law: $2^{3+4} = 2^7 = 128$.

**Answer:** 128.

#### Worked Example 2.12

**Question:** Simplify $\frac{5^6}{5^2}$.

**Solution:** Quotient law: $5^{6-2} = 5^4 = 625$.

**Answer:** 625.

#### Worked Example 2.13

**Question:** Simplify $(3^2)^3$.

**Solution:** Power of a power: $3^{2 \times 3} = 3^6 = 729$.

**Answer:** 729.

### 2.8 Logarithms (deep dive)

#### The idea behind logarithms

A logarithm answers the question: **"To what power must we raise a base to get a number?"**

If $2^3 = 8$, then we say the logarithm of 8 to base 2 is 3, written:

$$ \log_2 8 = 3 $$

Read this as "log base 2 of 8 equals 3."

#### Formal definition

For a base $b > 0$, $b \neq 1$, and a number $x > 0$:

$$ \log_b x = y \quad \Longleftrightarrow \quad b^y = x $$

Here:
- $b$ is the **base**.
- $x$ is the **argument** (the number we are taking the log of).
- $y$ is the **value** (the exponent).

#### Worked Example 2.14

**Question:** Evaluate $\log_2 32$.

**Solution:** We ask: $2$ raised to what power equals 32?
- $2^1 = 2$
- $2^2 = 4$
- $2^3 = 8$
- $2^4 = 16$
- $2^5 = 32$

So $\log_2 32 = 5$.

**Answer:** 5.

#### Worked Example 2.15

**Question:** Evaluate $\log_{10} 1000$.

**Solution:** $10^3 = 1000$, so $\log_{10} 1000 = 3$.

**Answer:** 3.

#### Worked Example 2.16

**Question:** Evaluate $\log_5 1$.

**Solution:** $5^0 = 1$, so $\log_5 1 = 0$. (The logarithm of 1 to any base is 0.)

**Answer:** 0.

#### Worked Example 2.17

**Question:** Evaluate $\log_4 4$.

**Solution:** $4^1 = 4$, so $\log_4 4 = 1$. (The logarithm of a base to itself is 1.)

**Answer:** 1.

#### Common bases

- $\log_{10} x$ is the **common logarithm**, often written simply as $\log x$.
- $\log_e x$ is the **natural logarithm**, written $\ln x$, where $e \approx 2.718$.

In GA, base 10 and base 2 are the most common. You will rarely need $e$.

#### Important domain note

The argument of a logarithm must be positive ($x > 0$). You cannot take $\log_b 0$ or $\log_b(\text{negative number})$, because no real power of a positive base gives 0 or a negative number.

### 2.9 Laws of logarithms

These laws mirror the laws of exponents. They are useful for simplifying and solving log equations.

| Law | Formula |
|:---|:---|
| Product | $\log_b(m \times n) = \log_b m + \log_b n$ |
| Quotient | $\log_b(\frac{m}{n}) = \log_b m - \log_b n$ |
| Power | $\log_b(m^n) = n \cdot \log_b m$ |
| Change of base | $\log_b x = \frac{\log_k x}{\log_k b}$ for any valid base $k$ |
| Reciprocal | $\log_b x = \frac{1}{\log_x b}$ |
| Identity | $\log_b b = 1$ and $\log_b 1 = 0$ |

#### Worked Example 2.18

**Question:** Simplify $\log_2 8 + \log_2 4$.

**Solution:** Product law (in reverse): $\log_2(8 \times 4) = \log_2 32 = 5$.
Alternatively: $\log_2 8 = 3$ and $\log_2 4 = 2$, so $3 + 2 = 5$.

**Answer:** 5.

#### Worked Example 2.19

**Question:** Simplify $\log_2(32 / 4)$.

**Solution:** Quotient law: $\log_2 32 - \log_2 4 = 5 - 2 = 3$.
Check: $32/4 = 8$, and $\log_2 8 = 3$. ✓

**Answer:** 3.

#### Worked Example 2.20

**Question:** Simplify $\log_2(8^3)$.

**Solution:** Power law: $3 \cdot \log_2 8 = 3 \times 3 = 9$.
Check: $8^3 = (2^3)^3 = 2^9$, so $\log_2(2^9) = 9$. ✓

**Answer:** 9.

#### Worked Example 2.21 (change of base)

**Question:** Evaluate $\log_2 8$ using base 10.

**Solution:** Change of base: $\log_2 8 = \frac{\log_{10} 8}{\log_{10} 2}$. Since $8 = 2^3$, $\log_{10} 8 = 3 \log_{10} 2$, so the ratio is $\frac{3 \log_{10} 2}{\log_{10} 2} = 3$.

**Answer:** 3.

### 2.10 Permutations (from first principles)

#### What a permutation is

A **permutation** is an arrangement of objects in which **order matters**.

Think of it as: "In how many different orders can we place these objects?"

#### The fundamental counting principle

If there are $m$ ways to do one thing and $n$ ways to do another, then there are $m \times n$ ways to do both.

#### Permutations of n distinct objects

Suppose you have $n$ distinct objects and you want to arrange all of them in a row.

- For the first position, you have $n$ choices.
- For the second position, you have $n-1$ choices (one object is already used).
- For the third position, you have $n-2$ choices.
- ...
- For the last position, you have 1 choice.

By the fundamental counting principle, total arrangements $= n \times (n-1) \times (n-2) \times \dots \times 1 = n!$ (n factorial).

$$ n! = n \times (n-1) \times (n-2) \times \dots \times 2 \times 1 $$

By convention, $0! = 1$.

#### Worked Example 2.22

**Question:** In how many ways can 4 distinct books be arranged on a shelf?

**Solution:** $4! = 4 \times 3 \times 2 \times 1 = 24$.

**Answer:** 24 ways.

#### Permutations of n objects taken r at a time

Suppose you have $n$ distinct objects and you want to arrange only $r$ of them in a row ($r \le n$).

- First position: $n$ choices.
- Second position: $n-1$ choices.
- ...
- $r$-th position: $n - r + 1$ choices.

Total $= n \times (n-1) \times \dots \times (n - r + 1)$.

This is written as ${}^nP_r$ or $P(n, r)$:

$$ {}^nP_r = \frac{n!}{(n - r)!} $$

#### Worked Example 2.23

**Question:** In how many ways can 3 students be seated in 5 chairs?

**Solution:** We are arranging 3 students chosen from 5 chairs, order matters (which student sits in which chair).
${}^5P_3 = \frac{5!}{(5-3)!} = \frac{5!}{2!} = \frac{120}{2} = 60$.

**Answer:** 60 ways.

#### Worked Example 2.24

**Question:** How many 3-letter words can be formed from the letters A, B, C, D, E if no letter is repeated?

**Solution:** Choose and arrange 3 letters from 5: ${}^5P_3 = 60$.

**Answer:** 60 words.

### 2.11 Combinations (from first principles)

#### What a combination is

A **combination** is a selection of objects in which **order does not matter**.

Think of it as: "In how many ways can we choose a group of these objects?" Once chosen, the group is the same regardless of the order in which we picked them.

#### The key difference in thinking

- **Permutation:** "Arrange these" → order matters → ABC and BCA are different.
- **Combination:** "Choose these" → order does not matter → {A, B, C} and {B, C, A} are the same group.

#### Deriving the combination formula

To choose $r$ objects from $n$ distinct objects where order does not matter:

1. First, count the permutations: ${}^nP_r = \frac{n!}{(n-r)!}$ arrangements.
2. But each group of $r$ objects was counted $r!$ times (once for each order of arranging those $r$ objects).
3. So divide by $r!$ to remove the ordering:

$$ {}^nC_r = \frac{{}^nP_r}{r!} = \frac{n!}{r!(n - r)!} $$

This is read as "n choose r."

#### Worked Example 2.25

**Question:** In how many ways can you choose 3 students from a class of 5 to form a committee?

**Solution:** Order does not matter (a committee is just a group). ${}^5C_3 = \frac{5!}{3!(5-3)!} = \frac{5!}{3!2!} = \frac{120}{6 \times 2} = \frac{120}{12} = 10$.

**Answer:** 10 ways.

#### Worked Example 2.26

**Question:** How many ways can you choose 2 fruits from {Apple, Banana, Cherry, Date}?

**Solution:** ${}^4C_2 = \frac{4!}{2!2!} = \frac{24}{2 \times 2} = \frac{24}{4} = 6$.

The 6 choices are: {A,B}, {A,C}, {A,D}, {B,C}, {B,D}, {C,D}.

**Answer:** 6 ways.

#### Useful identity

$$ {}^nC_r = {}^nC_{n-r} $$

**Meaning:** Choosing $r$ objects to include is the same as choosing $n-r$ objects to leave out.

**Example:** ${}^5C_3 = {}^5C_2 = 10$.

### 2.12 Permutation vs Combination — the distinction

This is one of the most commonly tested ideas, so learn to tell them apart by asking one question:

> **Does order matter?**

| | Permutation | Combination |
|:---|:---|:---|
| Order matters? | **Yes** | **No** |
| Keyword | arrange, order, sequence, rank, position | choose, select, group, committee, team, hand |
| Example | Arranging 3 books on a shelf | Choosing 3 books to take home |
| Formula | ${}^nP_r = \frac{n!}{(n-r)!}$ | ${}^nC_r = \frac{n!}{r!(n-r)!}$ |
| Result | Larger number | Smaller number |

#### Worked Example 2.27 (contrast)

**Situation:** You have 4 people: A, B, C, D.

- **Permutation question:** "In how many ways can 2 of them be seated in 2 chairs (left and right)?"
  - AB and BA are different (who sits left matters).
  - ${}^4P_2 = \frac{4!}{2!} = 12$.

- **Combination question:** "In how many ways can 2 of them be chosen for a team?"
  - AB and BA are the same team.
  - ${}^4C_2 = \frac{4!}{2!2!} = 6$.

Notice: permutation count (12) = combination count (6) × 2! (the 2! orders of the chosen pair).

#### Quick decision test

Ask: "If I swap two selected items, is it a different situation?"
- If YES → Permutation.
- If NO → Combination.

### 2.13 Arithmetic progressions (AP)

An **arithmetic progression** is a sequence in which each term differs from the previous one by a fixed amount, called the **common difference** $d$.

#### General form

$$ a, a+d, a+2d, a+3d, \dots $$

where $a$ is the first term.

#### The nth term

$$ a_n = a + (n - 1)d $$

#### Worked Example 2.28

**Question:** Find the 10th term of the AP: 3, 7, 11, 15, ...

**Solution:** Here $a = 3$, $d = 4$.
$$ a_{10} = 3 + (10 - 1) \times 4 = 3 + 36 = 39 $$

**Answer:** 39.

#### Sum of first n terms

$$ S_n = \frac{n}{2} \times [2a + (n - 1)d] $$

Equivalently, $S_n = \frac{n}{2} \times (\text{first term} + \text{last term})$.

#### Worked Example 2.29

**Question:** Find the sum of the first 10 terms of: 3, 7, 11, 15, ...

**Solution:** $a = 3$, $d = 4$, $n = 10$.
$$ S_{10} = \frac{10}{2} \times [2(3) + (10-1)4] = 5 \times [6 + 36] = 5 \times 42 = 210 $$

**Answer:** 210.

### 2.14 Geometric progressions (GP)

A **geometric progression** is a sequence in which each term is obtained by multiplying the previous one by a fixed number, called the **common ratio** $r$.

#### General form

$$ a, ar, ar^2, ar^3, \dots $$

where $a$ is the first term.

#### The nth term

$$ a_n = a \cdot r^{n-1} $$

#### Worked Example 2.30

**Question:** Find the 5th term of the GP: 2, 6, 18, 54, ...

**Solution:** Here $a = 2$, $r = 3$.
$$ a_5 = 2 \cdot 3^{5-1} = 2 \cdot 3^4 = 2 \cdot 81 = 162 $$

**Answer:** 162.

#### Sum of first n terms (when $r \neq 1$)

$$ S_n = a \times \frac{r^n - 1}{r - 1} $$

#### Worked Example 2.31

**Question:** Find the sum of the first 4 terms of: 2, 6, 18, 54, ...

**Solution:** $a = 2$, $r = 3$, $n = 4$.
$$ S_4 = 2 \times \frac{3^4 - 1}{3 - 1} = 2 \times \frac{81 - 1}{2} = 2 \times \frac{80}{2} = 2 \times 40 = 80 $$

Check by adding: $2 + 6 + 18 + 54 = 80$. ✓

**Answer:** 80.

### 2.15 Other numerical series

GATE series questions ask you to find the next term or the missing term. There is no single formula; you must spot the pattern. Common patterns:

1. **Constant difference:** add the same number each time (arithmetic progression).
   - Example: 2, 5, 8, 11, ... (add 3)
2. **Constant ratio:** multiply by the same number each time (geometric progression).
   - Example: 3, 6, 12, 24, ... (multiply by 2)
3. **Increasing difference:** the difference itself increases.
   - Example: 1, 3, 6, 10, 15... (differences: 2, 3, 4, 5)
4. **Square/cube related:** terms near perfect squares or cubes.
   - Example: 1, 4, 9, 16, 25... ($n^2$)
   - Example: 2, 9, 28, 65... ($n^3 + 1$)
5. **Two interleaved series:** odd-position terms follow one rule, even-position terms another.
   - Example: 2, 5, 4, 7, 6, 9... (odd positions: 2,4,6; even positions: 5,7,9)

#### Worked Example 2.32

**Question:** Find the next term: 2, 6, 12, 20, 30, __

**Solution:** Look at differences:
- $6 - 2 = 4$
- $12 - 6 = 6$
- $20 - 12 = 8$
- $30 - 20 = 10$

Differences are 4, 6, 8, 10 — increasing by 2. Next difference = 12.
Next term = $30 + 12 = 42$.

Alternatively, terms are $n(n+1)$: $1\times2=2$, $2\times3=6$, $3\times4=12$, $4\times5=20$, $5\times6=30$, so next is $6\times7=42$.

**Answer:** 42.

#### Worked Example 2.33

**Question:** Find the next term: 1, 8, 27, 64, __

**Solution:** These are perfect cubes: $1^3, 2^3, 3^3, 4^3$. Next is $5^3 = 125$.

**Answer:** 125.

### 2.16 Estimation and approximation

Estimation means finding an answer that is close enough, quickly.

#### Rounding for estimation

Round numbers to one significant figure or to the nearest convenient value before computing.

**Example:** Estimate $198 \times 52$.
- Round: $198 \approx 200$, $52 \approx 50$.
- $200 \times 50 = 10,000$.
- Exact: $198 \times 52 = 10,296$. Our estimate of 10,000 is very close.

#### Compatible numbers

Choose numbers that are easy to compute together.

**Example:** Estimate $\frac{195}{39}$.
- $39 \approx 40$, $195 \approx 200$.
- $\frac{200}{40} = 5$.
- Exact: $195 / 39 = 5$.

### 2.17 Order of magnitude

The **order of magnitude** of a number is the power of 10 closest to it. It tells you the "size" of a number roughly.

**Example:** 4,800 is of order $10^3$ (thousands). 0.0032 is of order $10^{-3}$.

Use order-of-magnitude reasoning to eliminate absurd options. If a calculation should give a result in the thousands, an option like 48 or 480,000 can be rejected immediately.

### 2.18 Mental calculation techniques

1. **Multiply by 5:** multiply by 10, then divide by 2. (e.g., $48 \times 5 = 480 / 2 = 240$)
2. **Multiply by 25:** multiply by 100, then divide by 4. (e.g., $48 \times 25 = 4800 / 4 = 1200$)
3. **Multiply by 11:** for a two-digit number, add the digits and place the sum between them (if sum < 10). (e.g., $34 \times 11 = 374$)
4. **Squares ending in 5:** $(n5)^2 = n(n+1)$ followed by 25. (e.g., $35^2 = 3\times4=12$, then 25 → 1225)
5. **Percent shortcuts:** 10% = divide by 10; 1% = divide by 100; 5% = half of 10%; 15% = 10% + 5%.
6. **Doubling and halving:** $a \times b = (a/2) \times (2b)$. Useful when one number is even. (e.g., $14 \times 35 = 7 \times 70 = 490$)

### 2.19 Calculation shortcuts

- $(a+b)^2 = a^2 + 2ab + b^2$ and $(a-b)^2 = a^2 - 2ab + b^2$.
- $a^2 - b^2 = (a-b)(a+b)$ — difference of squares.
- To multiply two numbers close to 100: $(100 - x)(100 - y) = 10000 - 100(x+y) + xy$.

#### Worked Example 2.34

**Question:** Compute $98 \times 97$ using a shortcut.

**Solution:** Both close to 100. $98 = 100 - 2$, $97 = 100 - 3$.
$(100-2)(100-3) = 10000 - 100(5) + 6 = 10000 - 500 + 6 = 9506$.

**Answer:** 9506.

### 2.20 Worked Examples — mixed numerical computation

#### Worked Example 2.35

**Question:** A number is increased by 20% and the result is then decreased by 20%. If the final value is 96, what was the original number?

**Solution:** Let original be $x$.
- After 20% increase: $1.20x$.
- After 20% decrease: $1.20x \times 0.80 = 0.96x$.
- $0.96x = 96 \Rightarrow x = 100$.

**Answer:** 100.

#### Worked Example 2.36

**Question:** Evaluate $\log_2 8 + \log_2 4 - \log_2 2$.

**Solution:** $\log_2 8 = 3$, $\log_2 4 = 2$, $\log_2 2 = 1$.
$3 + 2 - 1 = 4$.

**Answer:** 4.

#### Worked Example 2.37

**Question:** In how many ways can the letters of the word "GATE" be arranged?

**Solution:** "GATE" has 4 distinct letters. Arrangements = $4! = 24$.

**Answer:** 24.

#### Worked Example 2.38

**Question:** Find the sum of the first 20 odd numbers: 1, 3, 5, ..., 39.

**Solution:** This is an AP with $a = 1$, $d = 2$, last term = 39. Number of terms: $1 + (n-1)2 = 39 \Rightarrow 2(n-1) = 38 \Rightarrow n = 20$.
Sum $= \frac{20}{2} \times (1 + 39) = 10 \times 40 = 400$.

**Answer:** 400.

### 2.21 Common mistakes in numerical computation

1. **Wrong order of operations.** Doing addition before multiplication.
2. **Confusing percentage increase with percentage points.**
3. **Forgetting that order matters in permutations but not in combinations.**
4. **Using $n!$ instead of ${}^nP_r$ or ${}^nC_r$.** Check whether you arrange all $n$ or only $r$.
5. **Taking log of a non-positive number.**
6. **Assuming increase by x% then decrease by x% returns to original.** It does not.
7. **Misreading the common difference or ratio in a series.**

---

### Part 2 Practice Set (Q11–Q30)

**Q11.** Evaluate $15 + 6 \times (4 + 2) \div 3$.
- (a) 42 (b) 27 (c) 21 (d) 17

**Q12.** Simplify $\frac{2}{3} + \frac{1}{6}$.
- (a) $\frac{3}{9}$ (b) $\frac{5}{6}$ (c) $\frac{1}{2}$ (d) $\frac{3}{6}$

**Q13.** A sum is divided between A and B in the ratio 3 : 5. Total is ₹640. How much does B get?
- (a) ₹240 (b) ₹300 (c) ₹400 (d) ₹500

**Q14.** What is 40% of 320?
- (a) 128 (b) 140 (c) 160 (d) 120

**Q15.** 36 is what percent of 144?
- (a) 20% (b) 25% (c) 30% (d) 40%

**Q16.** The price of an item rises from ₹500 to ₹600. What is the percentage increase?
- (a) 10% (b) 16.67% (c) 20% (d) 25%

**Q17.** After a 20% discount, an article costs ₹800. What was the original price?
- (a) ₹960 (b) ₹1000 (c) ₹1040 (d) ₹1100

**Q18.** Simplify $3^2 \times 3^5$.
- (a) $3^7$ (b) $3^{10}$ (c) $9^7$ (d) $3^3$

**Q19.** Simplify $\frac{4^6}{4^2}$.
- (a) $4^3$ (b) $4^4$ (c) $4^8$ (d) $2^4$

**Q20.** Evaluate $\log_3 81$.
- (a) 3 (b) 4 (c) 5 (d) 81

**Q21.** Evaluate $\log_5 1 + \log_5 5$.
- (a) 0 (b) 1 (c) 2 (d) 5

**Q22.** Simplify $\log_2(16 \times 4)$.
- (a) 4 (b) 5 (c) 6 (d) 8

**Q23.** In how many ways can 5 distinct books be arranged on a shelf?
- (a) 20 (b) 60 (c) 120 (d) 720

**Q24.** In how many ways can 3 students be chosen from 8 to form a committee?
- (a) 56 (b) 336 (c) 8! (d) 24

**Q25.** How many 3-letter words can be formed from {A, B, C, D, E} without repetition?
- (a) 10 (b) 20 (c) 60 (d) 120

**Q26.** Find the 12th term of the AP: 5, 9, 13, 17, ...
- (a) 49 (b) 51 (c) 53 (d) 55

**Q27.** Find the sum of the first 5 terms of the GP: 3, 6, 12, 24, ...
- (a) 63 (b) 93 (c) 96 (d) 120

**Q28.** Find the next term: 3, 8, 15, 24, 35, __
- (a) 44 (b) 48 (c) 50 (d) 63

**Q29.** Estimate $204 \times 49$ by rounding to one significant figure.
- (a) 8000 (b) 10000 (c) 12000 (d) 15000

**Q30.** A number is increased by 10% and then decreased by 10%. The final value is 89.1. What was the original number?
- (a) 90 (b) 99 (c) 100 (d) 110


---

## Part 3 — Mensuration and Geometry

### 3.1 Points, lines, angles, and planes

#### Basic definitions

- **Point:** A location in space. It has no size, only position. Represented by a dot and named by a capital letter (e.g., point A).
- **Line:** A straight path that extends forever in both directions. It has length but no thickness.
- **Line segment:** A part of a line with two endpoints. It has a definite length.
- **Ray:** A part of a line that starts at one point and extends forever in one direction.
- **Plane:** A flat surface that extends forever in all directions (like an infinite sheet of paper).

#### Angles

An **angle** is formed by two rays with a common endpoint, called the **vertex**. Angles are measured in degrees ($^\circ$).

| Type of angle | Measure |
|:---|:---|
| Acute angle | Less than $90^\circ$ |
| Right angle | Exactly $90^\circ$ |
| Obtuse angle | Between $90^\circ$ and $180^\circ$ |
| Straight angle | Exactly $180^\circ$ |
| Reflex angle | Between $180^\circ$ and $360^\circ$ |

#### Angle relationships

- **Complementary angles:** Two angles whose sum is $90^\circ$.
- **Supplementary angles:** Two angles whose sum is $180^\circ$.
- **Angles on a straight line:** Add to $180^\circ$.
- **Angles around a point:** Add to $360^\circ$.
- **Vertically opposite angles:** When two lines cross, the opposite angles are equal.

#### Parallel lines and a transversal

When a line (transversal) cuts two parallel lines:
- **Corresponding angles** are equal.
- **Alternate interior angles** are equal.
- **Consecutive interior angles** add to $180^\circ$.

### 3.2 Triangles and their properties

A **triangle** is a closed figure with three sides and three angles. The sum of angles in any triangle is $180^\circ$.

#### Classification by sides

| Type | Description |
|:---|:---|
| Scalene | All three sides of different lengths |
| Isosceles | Two sides equal |
| Equilateral | All three sides equal; all angles $60^\circ$ |

#### Classification by angles

| Type | Description |
|:---|:---|
| Acute-angled | All angles less than $90^\circ$ |
| Right-angled | One angle exactly $90^\circ$ |
| Obtuse-angled | One angle greater than $90^\circ$ |

#### Important triangle properties

1. **Exterior angle:** An exterior angle of a triangle equals the sum of the two opposite interior angles.
2. **Triangle inequality:** The sum of any two sides is greater than the third side.
3. **Pythagoras theorem (right-angled triangle):** If $a$ and $b$ are the legs and $c$ is the hypotenuse:
   $$ a^2 + b^2 = c^2 $$

#### Area of a triangle

$$ \text{Area} = \frac{1}{2} \times \text{base} \times \text{height} $$

#### Worked Example 3.1

**Question:** Find the area of a triangle with base 10 cm and height 6 cm.

**Solution:** $\text{Area} = \frac{1}{2} \times 10 \times 6 = 30$ cm².

**Answer:** 30 cm².

#### Worked Example 3.2

**Question:** A right-angled triangle has legs 6 cm and 8 cm. Find the hypotenuse.

**Solution:** $c^2 = 6^2 + 8^2 = 36 + 64 = 100$. So $c = 10$ cm.

**Answer:** 10 cm.

### 3.3 Quadrilaterals

A **quadrilateral** is a closed figure with four sides. The sum of its angles is $360^\circ$.

| Quadrilateral | Properties | Area |
|:---|:---|:---|
| **Parallelogram** | Opposite sides parallel and equal | base × height |
| **Rectangle** | All angles $90^\circ$; opposite sides equal | length × breadth |
| **Square** | All sides equal; all angles $90^\circ$ | side² |
| **Rhombus** | All sides equal; opposite sides parallel | $\frac{1}{2} \times d_1 \times d_2$ (diagonals) |
| **Trapezium** | One pair of opposite sides parallel | $\frac{1}{2} \times (a+b) \times h$ |

#### Worked Example 3.3

**Question:** Find the area of a rectangle of length 12 cm and breadth 5 cm.

**Solution:** Area = $12 \times 5 = 60$ cm².

**Answer:** 60 cm².

### 3.4 Polygons

A **polygon** is a closed figure with straight sides. A polygon with $n$ sides is called an n-gon.

- **Regular polygon:** All sides equal and all angles equal.
- **Sum of interior angles of an n-gon:** $(n - 2) \times 180^\circ$.
- **Sum of exterior angles of any convex polygon:** $360^\circ$.
- **Each interior angle of a regular n-gon:** $\frac{(n-2) \times 180^\circ}{n}$.

#### Worked Example 3.4

**Question:** Find the sum of interior angles of a hexagon (6 sides).

**Solution:** $(6 - 2) \times 180^\circ = 4 \times 180^\circ = 720^\circ$.

**Answer:** $720^\circ$.

#### Worked Example 3.5

**Question:** Find each interior angle of a regular pentagon (5 sides).

**Solution:** $\frac{(5-2) \times 180^\circ}{5} = \frac{3 \times 180^\circ}{5} = \frac{540^\circ}{5} = 108^\circ$.

**Answer:** $108^\circ$.

### 3.5 Circles

A **circle** is the set of all points at a fixed distance (the **radius**, $r$) from a fixed point (the **center**). The **diameter** $d = 2r$.

#### Key circle formulas

| Quantity | Formula |
|:---|:---|
| Circumference (perimeter) | $C = 2\pi r = \pi d$ |
| Area | $A = \pi r^2$ |

Use $\pi \approx 3.1416$ or $\frac{22}{7}$ unless told otherwise.

#### Worked Example 3.6

**Question:** Find the circumference and area of a circle of radius 7 cm (use $\pi = \frac{22}{7}$).

**Solution:**
- Circumference = $2 \times \frac{22}{7} \times 7 = 44$ cm.
- Area = $\frac{22}{7} \times 7^2 = \frac{22}{7} \times 49 = 22 \times 7 = 154$ cm².

**Answer:** Circumference = 44 cm, Area = 154 cm².

#### Worked Example 3.7

**Question:** The circumference of a circle is 44 cm. Find its radius.

**Solution:** $2\pi r = 44$. Using $\pi = \frac{22}{7}$:
$2 \times \frac{22}{7} \times r = 44 \Rightarrow \frac{44}{7} r = 44 \Rightarrow r = 7$ cm.

**Answer:** 7 cm.

### 3.6 Perimeter and area — quick reference

| Shape | Perimeter | Area |
|:---|:---|:---|
| Triangle | sum of 3 sides | $\frac{1}{2} \times \text{base} \times \text{height}$ |
| Rectangle | $2(l + b)$ | $l \times b$ |
| Square | $4a$ | $a^2$ |
| Parallelogram | $2(a+b)$ | base × height |
| Trapezium | sum of 4 sides | $\frac{1}{2}(a+b)h$ |
| Circle | $2\pi r$ | $\pi r^2$ |

### 3.7 Surface area and volume

**Surface area** is the total area of all the outer surfaces of a 3D object. **Volume** is the amount of space inside it.

Units: surface area in square units (cm², m²); volume in cubic units (cm³, m³).

### 3.8 Cubes and cuboids

#### Cube
A cube has side length $a$. All faces are squares.

- Surface area = $6a^2$
- Volume = $a^3$
- Diagonal = $a\sqrt{3}$

#### Cuboid
A cuboid has length $l$, breadth $b$, height $h$.

- Surface area = $2(lb + bh + hl)$
- Volume = $l \times b \times h$
- Diagonal = $\sqrt{l^2 + b^2 + h^2}$

#### Worked Example 3.8

**Question:** Find the surface area and volume of a cube of side 4 cm.

**Solution:**
- Surface area = $6 \times 4^2 = 6 \times 16 = 96$ cm².
- Volume = $4^3 = 64$ cm³.

**Answer:** Surface area = 96 cm², Volume = 64 cm³.

#### Worked Example 3.9

**Question:** Find the volume of a cuboid 5 cm × 4 cm × 3 cm.

**Solution:** Volume = $5 \times 4 \times 3 = 60$ cm³.

**Answer:** 60 cm³.

### 3.9 Cylinders

A cylinder has radius $r$ and height $h$.

- Curved surface area = $2\pi rh$
- Total surface area = $2\pi r(h + r)$
- Volume = $\pi r^2 h$

#### Worked Example 3.10

**Question:** Find the volume of a cylinder of radius 7 cm and height 10 cm (use $\pi = \frac{22}{7}$).

**Solution:** Volume = $\frac{22}{7} \times 7^2 \times 10 = \frac{22}{7} \times 49 \times 10 = 22 \times 7 \times 10 = 1540$ cm³.

**Answer:** 1540 cm³.

### 3.10 Cones

A cone has radius $r$, height $h$, and slant height $l = \sqrt{r^2 + h^2}$.

- Curved surface area = $\pi r l$
- Total surface area = $\pi r(l + r)$
- Volume = $\frac{1}{3}\pi r^2 h$

#### Worked Example 3.11

**Question:** Find the volume of a cone of radius 3 cm and height 4 cm (use $\pi = \frac{22}{7}$).

**Solution:** Volume = $\frac{1}{3} \times \frac{22}{7} \times 3^2 \times 4 = \frac{1}{3} \times \frac{22}{7} \times 9 \times 4 = \frac{22 \times 3 \times 4}{7} = \frac{264}{7} \approx 37.71$ cm³.

**Answer:** $\frac{264}{7}$ cm³ ≈ 37.71 cm³.

### 3.11 Spheres

A sphere has radius $r$.

- Surface area = $4\pi r^2$
- Volume = $\frac{4}{3}\pi r^3$

#### Worked Example 3.12

**Question:** Find the volume of a sphere of radius 7 cm (use $\pi = \frac{22}{7}$).

**Solution:** Volume = $\frac{4}{3} \times \frac{22}{7} \times 7^3 = \frac{4}{3} \times \frac{22}{7} \times 343 = 4 \times 22 \times \frac{343}{21} = \frac{4 \times 22 \times 49}{3} = \frac{4312}{3} \approx 1437.33$ cm³.

**Answer:** $\frac{4312}{3}$ cm³ ≈ 1437.33 cm³.

### 3.12 Coordinate geometry basics

#### The Cartesian plane

A point is located by a pair $(x, y)$, where $x$ is the horizontal coordinate and $y$ is the vertical coordinate. The origin is $(0, 0)$.

#### Distance between two points

The distance between $(x_1, y_1)$ and $(x_2, y_2)$ is:

$$ d = \sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2} $$

#### Worked Example 3.13

**Question:** Find the distance between $(1, 2)$ and $(4, 6)$.

**Solution:** $d = \sqrt{(4-1)^2 + (6-2)^2} = \sqrt{3^2 + 4^2} = \sqrt{9 + 16} = \sqrt{25} = 5$.

**Answer:** 5 units.

#### Section formula (midpoint)

The midpoint of $(x_1, y_1)$ and $(x_2, y_2)$ is:

$$ \left(\frac{x_1+x_2}{2}, \frac{y_1+y_2}{2}\right) $$

#### Slope of a line

The slope of the line joining $(x_1, y_1)$ and $(x_2, y_2)$ is:

$$ m = \frac{y_2 - y_1}{x_2 - x_1} $$

### 3.13 Two-dimensional and three-dimensional geometry

- **Two-dimensional (2D) geometry:** Shapes drawn on a flat plane — triangles, rectangles, circles, polygons. Concerned with perimeter and area.
- **Three-dimensional (3D) geometry:** Solid objects — cubes, cuboids, cylinders, cones, spheres. Concerned with surface area and volume.

The link: a 3D object's surface is made of 2D shapes. For example, a cube's surface is 6 squares; a cylinder's surface is 2 circles and 1 rectangle (when unrolled).

### 3.14 Diagram derivations where appropriate

#### Deriving the area of a triangle from a rectangle

Take a rectangle of base $b$ and height $h$. Cut it along a diagonal into two triangles. Each triangle is exactly half the rectangle.
$$ \text{Area of triangle} = \frac{1}{2} \times \text{Area of rectangle} = \frac{1}{2} \times b \times h $$

#### Deriving the volume of a cone from a cylinder

A cone and a cylinder with the same base radius $r$ and height $h$: the cone's volume is exactly one-third of the cylinder's volume.
$$ \text{Volume of cone} = \frac{1}{3} \times (\pi r^2 h) $$

This is a standard result you should memorise for GA.

### 3.15 Worked Examples — mixed mensuration

#### Worked Example 3.14

**Question:** A cuboid is 8 cm long, 6 cm broad, and 4 cm high. Find its total surface area.

**Solution:** $2(lb + bh + hl) = 2(8\times6 + 6\times4 + 4\times8) = 2(48 + 24 + 32) = 2(104) = 208$ cm².

**Answer:** 208 cm².

#### Worked Example 3.15

**Question:** The side of a square is 14 cm. Find the area of the circle inscribed in it (use $\pi = \frac{22}{7}$).

**Solution:** The inscribed circle has diameter = side of square = 14 cm, so radius $r = 7$ cm.
Area = $\pi r^2 = \frac{22}{7} \times 7^2 = 154$ cm².

**Answer:** 154 cm².

### 3.16 Common mistakes in mensuration and geometry

1. **Mixing up surface area and volume.** Surface area is in square units; volume is in cubic units.
2. **Using diameter instead of radius** in circle/cylinder/sphere formulas. Always check whether the given value is radius or diameter.
3. **Forgetting the $\frac{1}{3}$** in cone and pyramid volume formulas.
4. **Confusing total surface area with curved surface area** (for cylinders and cones, total includes the base(s)).
5. **Applying Pythagoras theorem to non-right triangles.** It only works for right-angled triangles.
6. **Using the wrong sum of angles** (triangle = 180°, quadrilateral = 360°).

---

### Part 3 Practice Set (Q31–Q40)

**Q31.** Find the area of a triangle with base 14 cm and height 8 cm.
- (a) 56 cm² (b) 112 cm² (c) 28 cm² (d) 100 cm²

**Q32.** A right-angled triangle has legs 9 cm and 12 cm. Find the hypotenuse.
- (a) 15 cm (b) 18 cm (c) 21 cm (d) 24 cm

**Q33.** Find the area of a rectangle of length 15 cm and breadth 6 cm.
- (a) 21 cm² (b) 42 cm² (c) 90 cm² (d) 100 cm²

**Q34.** Find the sum of interior angles of a pentagon.
- (a) 360° (b) 540° (c) 720° (d) 900°

**Q35.** Find each interior angle of a regular hexagon.
- (a) 108° (b) 120° (c) 135° (d) 150°

**Q36.** Find the circumference of a circle of radius 7 cm (use $\pi = \frac{22}{7}$).
- (a) 44 cm (b) 22 cm (c) 154 cm (d) 21 cm

**Q37.** Find the area of a circle of radius 7 cm (use $\pi = \frac{22}{7}$).
- (a) 44 cm² (b) 154 cm² (c) 308 cm² (d) 22 cm²

**Q38.** Find the volume of a cube of side 6 cm.
- (a) 36 cm³ (b) 144 cm³ (c) 216 cm³ (d) 360 cm³

**Q39.** Find the total surface area of a cuboid 5 cm × 4 cm × 3 cm.
- (a) 60 cm² (b) 94 cm² (c) 120 cm² (d) 47 cm²

**Q40.** Find the volume of a cylinder of radius 7 cm and height 5 cm (use $\pi = \frac{22}{7}$).
- (a) 220 cm³ (b) 770 cm³ (c) 1540 cm³ (d) 385 cm³


---

## Part 4 — Elementary Statistics and Probability

### 4.1 Mean, median, mode, and range

These are the basic ways to summarise a set of numbers with a single value.

#### Mean (average)

The mean is the sum of all values divided by the number of values.

$$ \text{Mean} = \frac{\text{sum of all values}}{\text{number of values}} $$

#### Worked Example 4.1

**Question:** Find the mean of 4, 7, 9, 10, 10.

**Solution:** Sum = $4+7+9+10+10 = 40$. Number of values = 5.
Mean = $40 / 5 = 8$.

**Answer:** 8.

#### Median

The **median** is the middle value when the data is arranged in order.
- If there is an odd number of values, the median is the middle one.
- If there is an even number of values, the median is the average of the two middle values.

#### Worked Example 4.2

**Question:** Find the median of 4, 7, 9, 10, 10.

**Solution:** Already in order: 4, 7, 9, 10, 10. Five values (odd), middle is the 3rd = 9.

**Answer:** 9.

#### Worked Example 4.3

**Question:** Find the median of 4, 7, 9, 10.

**Solution:** In order: 4, 7, 9, 10. Four values (even), middle two are 7 and 9.
Median = $(7 + 9) / 2 = 8$.

**Answer:** 8.

#### Mode

The **mode** is the value that occurs most frequently.

#### Worked Example 4.4

**Question:** Find the mode of 4, 7, 9, 10, 10.

**Solution:** 10 occurs twice; all others once. Mode = 10.

**Answer:** 10.

#### Range

The **range** is the difference between the highest and lowest values.

$$ \text{Range} = \text{highest} - \text{lowest} $$

#### Worked Example 4.5

**Question:** Find the range of 4, 7, 9, 10, 10.

**Solution:** Highest = 10, lowest = 4. Range = $10 - 4 = 6$.

**Answer:** 6.

### 4.2 Basic measures of dispersion

Dispersion tells you how spread out the data is. At GA level, you mainly need range and a basic sense of spread. A full treatment of variance and standard deviation belongs to the DA Probability and Statistics section, not GA.

#### A simple measure: range (already defined)

Range = highest − lowest.

> **GA versus DA level:** The DA syllabus has a separate, much more extensive Probability and Statistics section covering variance, standard deviation, correlation, regression, probability distributions, Bayes' theorem, etc. In GA, you only need mean, median, mode, range, and elementary probability (sample space, events, addition/multiplication rules, simple counting-based probability). Do not confuse the two levels.

### 4.3 Basic probability

**Probability** measures how likely an event is to happen. It is a number between 0 and 1.

$$ P(E) = \frac{\text{number of favourable outcomes}}{\text{total number of equally likely outcomes}} $$

- If an event is certain, $P = 1$.
- If an event is impossible, $P = 0$.

#### Worked Example 4.6

**Question:** A die is rolled. What is the probability of getting a 4?

**Solution:** Possible outcomes = {1, 2, 3, 4, 5, 6} (6 outcomes). Favourable outcome = {4} (1 outcome).
$P(4) = \frac{1}{6}$.

**Answer:** $\frac{1}{6}$.

#### Worked Example 4.7

**Question:** A die is rolled. What is the probability of getting an even number?

**Solution:** Even outcomes = {2, 4, 6} (3 outcomes). Total = 6.
$P(\text{even}) = \frac{3}{6} = \frac{1}{2}$.

**Answer:** $\frac{1}{2}$.

### 4.4 Sample space and events

#### Sample space

The **sample space** (denoted $S$) is the set of all possible outcomes of an experiment.

**Example:** Tossing a coin: $S = \{\text{Head, Tail}\}$.

#### Event

An **event** is any subset of the sample space. It is the outcome (or set of outcomes) we are interested in.

**Example:** Rolling a die and getting a number greater than 4: Event $E = \{5, 6\}$.

### 4.5 Complementary events

The **complement** of an event $E$, written $E'$ or "not $E$," is the event that $E$ does not happen.

$$ P(E) + P(\text{not } E) = 1 \quad \Longrightarrow \quad P(\text{not } E) = 1 - P(E) $$

#### Worked Example 4.8

**Question:** A die is rolled. What is the probability of NOT getting a 6?

**Solution:** $P(6) = \frac{1}{6}$. So $P(\text{not } 6) = 1 - \frac{1}{6} = \frac{5}{6}$.

**Answer:** $\frac{5}{6}$.

### 4.6 Independent events

Two events are **independent** if the occurrence of one does not affect the probability of the other.

For independent events $A$ and $B$:

$$ P(A \text{ and } B) = P(A) \times P(B) $$

#### Worked Example 4.9

**Question:** Two coins are tossed. What is the probability of getting Heads on both?

**Solution:** $P(\text{Heads on coin 1}) = \frac{1}{2}$, $P(\text{Heads on coin 2}) = \frac{1}{2}$. The coins are independent.
$P(\text{both Heads}) = \frac{1}{2} \times \frac{1}{2} = \frac{1}{4}$.

**Answer:** $\frac{1}{4}$.

### 4.7 Mutually exclusive events

Two events are **mutually exclusive** if they cannot happen at the same time.

For mutually exclusive events $A$ and $B$:

$$ P(A \text{ or } B) = P(A) + P(B) $$

#### Worked Example 4.10

**Question:** A die is rolled. What is the probability of getting a 2 or a 5?

**Solution:** Getting 2 and getting 5 are mutually exclusive (you cannot get both on one roll).
$P(2) = \frac{1}{6}$, $P(5) = \frac{1}{6}$.
$P(2 \text{ or } 5) = \frac{1}{6} + \frac{1}{6} = \frac{2}{6} = \frac{1}{3}$.

**Answer:** $\frac{1}{3}$.

### 4.8 Addition rule of probability

For any two events $A$ and $B$:

$$ P(A \text{ or } B) = P(A) + P(B) - P(A \text{ and } B) $$

We subtract $P(A \text{ and } B)$ because outcomes where both happen are counted twice (once in $P(A)$ and once in $P(B)$).

If $A$ and $B$ are mutually exclusive, $P(A \text{ and } B) = 0$, so the rule reduces to $P(A) + P(B)$.

### 4.9 Multiplication rule of probability

For any two events $A$ and $B$:

$$ P(A \text{ and } B) = P(A) \times P(B \mid A) $$

where $P(B \mid A)$ is the probability of $B$ given that $A$ has already happened (conditional probability).

If $A$ and $B$ are independent, $P(B \mid A) = P(B)$, so $P(A \text{ and } B) = P(A) \times P(B)$.

#### Worked Example 4.11

**Question:** A bag has 3 red and 2 blue balls. Two balls are drawn one after the other **without replacement**. What is the probability that both are red?

**Solution:**
- $P(\text{1st red}) = \frac{3}{5}$.
- After drawing one red, 2 red and 2 blue remain (4 balls). $P(\text{2nd red} \mid \text{1st red}) = \frac{2}{4} = \frac{1}{2}$.
- $P(\text{both red}) = \frac{3}{5} \times \frac{1}{2} = \frac{3}{10}$.

**Answer:** $\frac{3}{10}$.

### 4.10 Simple counting-based probability

Many probability questions at GA level are solved by counting favourable outcomes and total outcomes, using permutations and combinations.

$$ P(E) = \frac{\text{number of favourable outcomes}}{\text{total number of outcomes}} $$

#### Worked Example 4.12

**Question:** From a group of 4 boys and 3 girls, 2 students are chosen at random. What is the probability that both are girls?

**Solution:**
- Total ways to choose 2 from 7 = ${}^7C_2 = \frac{7 \times 6}{2} = 21$.
- Favourable ways to choose 2 girls from 3 = ${}^3C_2 = 3$.
- $P = \frac{3}{21} = \frac{1}{7}$.

**Answer:** $\frac{1}{7}$.

### 4.11 GA level versus DA Probability & Statistics level

The General Aptitude section covers only **elementary** statistics and probability:

| GA (this chapter) | DA Probability & Statistics section |
|:---|:---|
| Mean, median, mode, range | Variance, standard deviation |
| Sample space, events | Probability distributions (binomial, Poisson, normal) |
| Complementary, independent, mutually exclusive events | Conditional probability, Bayes' theorem |
| Addition and multiplication rules | Correlation, regression |
| Simple counting-based probability | Expectation, random variables |

Do not bring advanced DA methods into GA questions. A GA probability question will have a small sample space (coins, dice, cards, a small group of people) and can be solved by direct counting.

### 4.12 Worked Examples — mixed statistics and probability

#### Worked Example 4.13

**Question:** Find the mean, median, mode, and range of: 3, 7, 7, 2, 9.

**Solution:**
- Arrange: 2, 3, 7, 7, 9.
- Mean = $(2+3+7+7+9)/5 = 28/5 = 5.6$.
- Median = middle (3rd) = 7.
- Mode = 7 (occurs twice).
- Range = $9 - 2 = 7$.

**Answer:** Mean = 5.6, Median = 7, Mode = 7, Range = 7.

#### Worked Example 4.14

**Question:** A card is drawn from a standard 52-card deck. What is the probability that it is a king?

**Solution:** There are 4 kings in 52 cards.
$P(\text{king}) = \frac{4}{52} = \frac{1}{13}$.

**Answer:** $\frac{1}{13}$.

#### Worked Example 4.15

**Question:** Two dice are rolled. What is the probability that the sum is 7?

**Solution:** Total outcomes = $6 \times 6 = 36$.
Favourite pairs that sum to 7: (1,6), (2,5), (3,4), (4,3), (5,2), (6,1) = 6 outcomes.
$P(\text{sum 7}) = \frac{6}{36} = \frac{1}{6}$.

**Answer:** $\frac{1}{6}$.

### 4.13 Common mistakes in statistics and probability

1. **Forgetting to arrange data before finding the median.**
2. **Confusing mean with median.** Mean is affected by extreme values; median is not.
3. **Adding probabilities of non-mutually-exclusive events without subtracting the overlap.** Use the full addition rule.
4. **Multiplying probabilities of dependent events as if they were independent.** Use conditional probability for "without replacement."
5. **Forgetting that probability is always between 0 and 1.** If you get a value outside this range, you made an error.
6. **Confusing "with replacement" and "without replacement."** The denominators change in the latter.

---

### Part 4 Practice Set (Q41–Q50)

**Q41.** Find the mean of 5, 8, 12, 15, 10.
- (a) 9 (b) 10 (c) 11 (d) 12

**Q42.** Find the median of 3, 9, 4, 7, 5.
- (a) 4 (b) 5 (c) 7 (d) 9

**Q43.** Find the mode of 2, 4, 4, 6, 8, 4, 10.
- (a) 4 (b) 6 (c) 8 (d) 10

**Q44.** Find the range of 3, 9, 4, 7, 5.
- (a) 4 (b) 5 (c) 6 (d) 7

**Q45.** A die is rolled. What is the probability of getting a number greater than 4?
- (a) $\frac{1}{6}$ (b) $\frac{1}{3}$ (c) $\frac{1}{2}$ (d) $\frac{2}{3}$

**Q46.** A coin is tossed twice. What is the probability of getting at least one Head?
- (a) $\frac{1}{4}$ (b) $\frac{1}{2}$ (c) $\frac{3}{4}$ (d) 1

**Q47.** A bag contains 5 red and 3 blue balls. One ball is drawn at random. What is the probability it is blue?
- (a) $\frac{3}{5}$ (b) $\frac{3}{8}$ (c) $\frac{5}{8}$ (d) $\frac{1}{2}$

**Q48.** From 5 boys and 4 girls, 2 students are chosen at random. What is the probability that both are girls?
- (a) $\frac{1}{6}$ (b) $\frac{2}{9}$ (c) $\frac{1}{3}$ (d) $\frac{3}{14}$

**Q49.** Two dice are rolled. What is the probability that the sum is 7?
- (a) $\frac{1}{6}$ (b) $\frac{1}{12}$ (c) $\frac{1}{9}$ (d) $\frac{1}{36}$

**Q50.** A card is drawn from a 52-card deck. What is the probability it is a heart or a king?
- (a) $\frac{4}{13}$ (b) $\frac{1}{13}$ (c) $\frac{1}{4}$ (d) $\frac{16}{52}$


---

## Part 5 — Mixed Practice and Examination Strategy

### 5.1 How to approach mixed quantitative questions

In the actual GATE paper, quantitative questions are not grouped by topic. You might get a percentage question followed by a geometry question followed by a probability question. So:

1. **Identify the topic first.** Is it percentages? Geometry? Probability? Data interpretation? This decides which formula to use.
2. **Read carefully.** Quantitative traps are usually in the wording (e.g., "percentage of" vs "percentage increase," "with replacement" vs "without replacement").
3. **Estimate before calculating.** A quick estimate often lets you eliminate 2–3 options immediately.
4. **Use the on-screen calculator only when needed.** Simple arithmetic should be mental or on paper to save time.

### 5.2 Time management

General Aptitude has about 10 questions for 15 marks. A reasonable budget is about 1.5 to 2 minutes per quantitative question. If a calculation is getting long, estimate and move on; come back if time permits.

### 5.3 Elimination strategy for MCQs

- Estimate the order of magnitude (is the answer in tens, hundreds, thousands?).
- Check parity (even/odd) where relevant.
- Check units.
- Substitute the options back into the question when the calculation is hard but verification is easy.

### 5.4 Final checklist before the exam

- [ ] Know the formulas for percentage change, profit/loss, ratios.
- [ ] Know ${}^nP_r$, ${}^nC_r$, and when to use each.
- [ ] Know AP and GP nth-term and sum formulas.
- [ ] Know area/perimeter/volume formulas for common shapes.
- [ ] Know mean, median, mode, range.
- [ ] Know basic probability: sample space, addition, multiplication, complementary events.
- [ ] Practise mental math and estimation.

Now we move to the complete answer key with detailed explanations for all 50 practice questions.


---

## Part 6 — Complete Answer Key with Explanations

### Part 1 Solutions (Q1–Q10)

**Q1.** Answer: **(b) 460**

Crop A production in 2019 = 220 thousand tonnes; in 2020 = 240 thousand tonnes.
Total = $220 + 240 = 460$ thousand tonnes.

**Q2.** Answer: **(b) 2020**

Scan the Crop B column: 150 (2018), 160 (2019), 180 (2020), 200 (2021), 220 (2022). The value 180 appears in year 2020.

**Q3.** Answer: **(a) 13:10**

In 2021: Crop A = 260, Crop B = 200.
Ratio = $260 : 200$. Divide both by 20: $13 : 10$.

**Q4.** Answer: **(b) ₹12,500**

Rent share = 25% of total ₹50,000.
$25\%$ of $50,000 = \frac{25}{100} \times 50000 = ₹12,500$.

**Q5.** Answer: **(c) 108°**

Food share = 30%. Angle = $30 \times 3.6^\circ = 108^\circ$.

**Q6.** Answer: **(c) ₹7,500**

Food = 30% × ₹50,000 = ₹15,000. Transport = 15% × ₹50,000 = ₹7,500. Difference = ₹15,000 − ₹7,500 = ₹7,500.

**Q7.** Answer: **(c) 2020–21**

Year-on-year changes:
- 2018–19: $60-40 = +20$
- 2019–20: $50-60 = -10$
- 2020–21: $80-50 = +30$
- 2021–22: $100-80 = +20$

Largest increase = +30 from 2020 to 2021.

**Q8.** Answer: **(c) 100%**

Profit in 2020 = 50, profit in 2022 = 100.
Increase = $100 - 50 = 50$.
Percentage increase = $\frac{50}{50} \times 100\% = 100\%$.

**Q9.** Answer: **(c) 30%**

Increase = $260 - 200 = 60$. Percentage increase = $\frac{60}{200} \times 100\% = 30\%$.

**Q10.** Answer: **(b) 75**


### Part 2 Solutions (Q11–Q30)

**Q11.** Answer: **(b) 27**

Brackets first: $4 + 2 = 6$. Expression: $15 + 6 \times 6 \div 3$.
Multiplication/division left to right: $6 \times 6 = 36$, then $36 \div 3 = 12$.
Addition: $15 + 12 = 27$.

**Q12.** Answer: **(b) $\frac{5}{6}$**

Common denominator is 6: $\frac{2}{3} = \frac{4}{6}$. So $\frac{4}{6} + \frac{1}{6} = \frac{5}{6}$.

**Q13.** Answer: **(c) ₹400**

Total parts = $3 + 5 = 8$. One part = $640 / 8 = ₹80$. B gets 5 parts = $5 \times 80 = ₹400$.

**Q14.** Answer: **(a) 128**

$40\%$ of $320 = \frac{40}{100} \times 320 = 0.4 \times 320 = 128$.

**Q15.** Answer: **(b) 25%**

$\frac{36}{144} \times 100\% = \frac{1}{4} \times 100\% = 25\%$.

**Q16.** Answer: **(c) 20%**

Increase = $600 - 500 = ₹100$. Percentage increase = $\frac{100}{500} \times 100\% = 20\%$.

**Q17.** Answer: **(b) ₹1000**

After a 20% discount, the customer pays 80% of the original price. $0.80 \times P = 800 \Rightarrow P = 800 / 0.80 = ₹1000$.

**Q18.** Answer: **(a) $3^7$**

Product law: $3^2 \times 3^5 = 3^{2+5} = 3^7$.

**Q19.** Answer: **(b) $4^4$**

Quotient law: $\frac{4^6}{4^2} = 4^{6-2} = 4^4$.

**Q20.** Answer: **(b) 4**

$3^4 = 81$, so $\log_3 81 = 4$.

**Q21.** Answer: **(b) 1**

$\log_5 1 = 0$ and $\log_5 5 = 1$. Sum = $0 + 1 = 1$.

**Q22.** Answer: **(c) 6**

$\log_2(16 \times 4) = \log_2 16 + \log_2 4 = 4 + 2 = 6$.

**Q23.** Answer: **(c) 120**

Arranging 5 distinct books = $5! = 120$.

**Q24.** Answer: **(a) 56**

Choosing 3 from 8, order does not matter: ${}^8C_3 = \frac{8!}{3!5!} = \frac{8 \times 7 \times 6}{3 \times 2 \times 1} = 56$.

**Q25.** Answer: **(c) 60**

Arranging 3 letters chosen from 5, order matters: ${}^5P_3 = \frac{5!}{2!} = 60$.

**Q26.** Answer: **(a) 49**

AP: $a = 5$, $d = 4$. 12th term $= 5 + (12-1) \times 4 = 5 + 44 = 49$.

**Q27.** Answer: **(b) 93**

GP: $a = 3$, $r = 2$. Sum of first 5 terms $= 3 \times \frac{2^5 - 1}{2 - 1} = 3 \times 31 = 93$.
Check by adding: $3 + 6 + 12 + 24 + 48 = 93$.

**Q28.** Answer: **(b) 48**

Terms: 3, 8, 15, 24, 35. Differences: 5, 7, 9, 11. Next difference = 13. Next term = $35 + 13 = 48$.
(Equivalently, terms are $n^2 - 1$; next is $7^2 - 1 = 48$.)

**Q29.** Answer: **(b) 10000**

$204 \approx 200$, $49 \approx 50$. $200 \times 50 = 10,000$.

**Q30.** Answer: **(a) 90**

Let original be $x$. After 10% increase: $1.10x$. After 10% decrease: $1.10x \times 0.90 = 0.99x$.
$0.99x = 89.1 \Rightarrow x = 89.1 / 0.99 = 90$.


### Part 3 Solutions (Q31–Q40)

**Q31.** Answer: **(a) 56 cm²**

Area = $\frac{1}{2} \times 14 \times 8 = 56$ cm².

**Q32.** Answer: **(a) 15 cm**

Pythagoras: $c = \sqrt{9^2 + 12^2} = \sqrt{81 + 144} = \sqrt{225} = 15$ cm.

**Q33.** Answer: **(c) 90 cm²**

Area = $15 \times 6 = 90$ cm².

**Q34.** Answer: **(b) 540°**

Sum of interior angles of a pentagon = $(5-2) \times 180^\circ = 3 \times 180^\circ = 540^\circ$.

**Q35.** Answer: **(b) 120°**

Regular hexagon (6 sides): each angle $= \frac{(6-2) \times 180^\circ}{6} = \frac{720^\circ}{6} = 120^\circ$.

**Q36.** Answer: **(a) 44 cm**

Circumference = $2\pi r = 2 \times \frac{22}{7} \times 7 = 44$ cm.

**Q37.** Answer: **(b) 154 cm²**

Area = $\pi r^2 = \frac{22}{7} \times 7^2 = 154$ cm².

**Q38.** Answer: **(c) 216 cm³**

Volume = $6^3 = 216$ cm³.

**Q39.** Answer: **(b) 94 cm²**

Total surface area = $2(lb + bh + hl) = 2(5\times4 + 4\times3 + 3\times5) = 2(20 + 12 + 15) = 2(47) = 94$ cm².

**Q40.** Answer: **(b) 770 cm³**

Volume = $\pi r^2 h = \frac{22}{7} \times 7^2 \times 5 = 22 \times 7 \times 5 = 770$ cm³.


### Part 4 Solutions (Q41–Q50)

**Q41.** Answer: **(b) 10**

Mean = $(5+8+12+15+10) / 5 = 50 / 5 = 10$.

**Q42.** Answer: **(b) 5**

Arrange: 3, 4, 5, 7, 9. Middle (3rd) = 5.

**Q43.** Answer: **(a) 4**

4 occurs three times, more than any other value.

**Q44.** Answer: **(c) 6**

Range = highest − lowest = $9 - 3 = 6$.

Range = highest − lowest = $9 - 3 = 6$.

**Q45.** Answer: **(b) $\frac{1}{3}$**

Numbers greater than 4 on a die: {5, 6} = 2 outcomes. Total = 6. $P = \frac{2}{6} = \frac{1}{3}$.

**Q46.** Answer: **(c) $\frac{3}{4}$**

At least one Head = 1 − P(no Heads) = $1 - P(\text{TT}) = 1 - \frac{1}{4} = \frac{3}{4}$.
Outcomes: HH, HT, TH, TT. Three have at least one Head. $P = \frac{3}{4}$.

**Q47.** Answer: **(b) $\frac{3}{8}$**

Total balls = 8. Blue balls = 3. $P(\text{blue}) = \frac{3}{8}$.

**Q48.** Answer: **(a) $\frac{1}{6}$**

Total ways to choose 2 from 9 = ${}^9C_2 = \frac{9 \times 8}{2} = 36$.
Favourable ways to choose 2 girls from 4 = ${}^4C_2 = 6$.
$P = \frac{6}{36} = \frac{1}{6}$.

**Q49.** Answer: **(a) $\frac{1}{6}$**

Favourite pairs summing to 7: (1,6),(2,5),(3,4),(4,3),(5,2),(6,1) = 6 outcomes. Total = 36.
$P = \frac{6}{36} = \frac{1}{6}$.

**Q50.** Answer: **(a) $\frac{4}{13}$**

$P(\text{heart}) = \frac{13}{52}$, $P(\text{king}) = \frac{4}{52}$, $P(\text{king of hearts}) = \frac{1}{52}$.
By addition rule: $P(\text{heart or king}) = \frac{13}{52} + \frac{4}{52} - \frac{1}{52} = \frac{16}{52} = \frac{4}{13}$.

---

## Appendix A — Formula Reference Tables

### A.1 Percentages

| Quantity | Formula |
|:---|:---|
| $x\%$ of $N$ | $\frac{x}{100} \times N$ |
| What percent is $a$ of $b$? | $\frac{a}{b} \times 100\%$ |
| Percentage increase | $\frac{\text{New} - \text{Old}}{\text{Old}} \times 100\%$ |
| Percentage decrease | $\frac{\text{Old} - \text{New}}{\text{Old}} \times 100\%$ |
| Increase $N$ by $x\%$ | $N \times (1 + \frac{x}{100})$ |
| Decrease $N$ by $x\%$ | $N \times (1 - \frac{x}{100})$ |
| Find original after $x\%$ increase | $\frac{\text{final}}{1 + x/100}$ |
| Find original after $x\%$ decrease | $\frac{\text{final}}{1 - x/100}$ |

### A.2 Ratios

| Quantity | Formula |
|:---|:---|
| Ratio $a : b$ | $\frac{a}{b}$ |
| Proportion $\frac{a}{b} = \frac{c}{d}$ | $ad = bc$ (cross-multiply) |
| Divide amount $T$ in ratio $a : b$ | First part $= \frac{a}{a+b} \times T$; second part $= \frac{b}{a+b} \times T$ |

### A.3 Exponents and logarithms

| Quantity | Formula |
|:---|:---|
| Product | $a^m \times a^n = a^{m+n}$ |
| Quotient | $\frac{a^m}{a^n} = a^{m-n}$ |
| Power of a power | $(a^m)^n = a^{mn}$ |
| Negative exponent | $a^{-n} = \frac{1}{a^n}$ |
| Zero exponent | $a^0 = 1$ ($a \neq 0$) |
| Log definition | $\log_b x = y \iff b^y = x$ |
| Log of 1 | $\log_b 1 = 0$ |
| Log of base | $\log_b b = 1$ |
| Product rule | $\log_b(mn) = \log_b m + \log_b n$ |
| Quotient rule | $\log_b(\frac{m}{n}) = \log_b m - \log_b n$ |
| Power rule | $\log_b(m^n) = n \log_b m$ |
| Change of base | $\log_b x = \frac{\log_k x}{\log_k b}$ |

### A.4 Permutations and combinations

| Quantity | Formula |
|:---|:---|
| Factorial | $n! = n \times (n-1) \times \dots \times 1$; $0! = 1$ |
| Permutation ${}^nP_r$ | $\frac{n!}{(n-r)!}$ |
| Combination ${}^nC_r$ | $\frac{n!}{r!(n-r)!}$ |
| Identity | ${}^nC_r = {}^nC_{n-r}$ |
| Relation | ${}^nP_r = {}^nC_r \times r!$ |

### A.5 Progressions

| Quantity | Arithmetic Progression (AP) | Geometric Progression (GP) |
|:---|:---|:---|
| $n$th term | $a_n = a + (n-1)d$ | $a_n = ar^{n-1}$ |
| Sum of $n$ terms | $S_n = \frac{n}{2}[2a + (n-1)d]$ | $S_n = a\frac{r^n-1}{r-1}$ ($r \neq 1$) |

### A.6 Mensuration

| Shape | Perimeter / Circumference | Area | Surface area | Volume |
|:---|:---|:---|:---|:---|
| Triangle | sum of 3 sides | $\frac{1}{2} \times b \times h$ | — | — |
| Rectangle | $2(l+b)$ | $l \times b$ | — | — |
| Square | $4a$ | $a^2$ | — | — |
| Circle | $2\pi r$ | $\pi r^2$ | — | — |
| Cube | — | — | $6a^2$ | $a^3$ |
| Cuboid | — | — | $2(lb+bh+hl)$ | $lbh$ |
| Cylinder | — | — | $2\pi r(h+r)$ | $\pi r^2 h$ |
| Cone | — | — | $\pi r(l+r)$ | $\frac{1}{3}\pi r^2 h$ |
| Sphere | — | — | $4\pi r^2$ | $\frac{4}{3}\pi r^3$ |

### A.7 Elementary statistics and probability

| Quantity | Formula |
|:---|:---|
| Mean | $\frac{\text{sum of values}}{\text{number of values}}$ |
| Range | $\text{highest} - \text{lowest}$ |
| Probability of event $E$ | $\frac{\text{favourable outcomes}}{\text{total outcomes}}$ |
| Complement | $P(\text{not } E) = 1 - P(E)$ |
| Addition rule | $P(A \cup B) = P(A) + P(B) - P(A \cap B)$ |
| Mutually exclusive | $P(A \cup B) = P(A) + P(B)$ |
| Independent events | $P(A \cap B) = P(A) \times P(B)$ |


---

## Appendix B — Mental Calculation and Estimation Card

### B.1 Percent mental math

- **10%**: divide by 10. (10% of 240 = 24)
- **1%**: divide by 100. (1% of 240 = 2.4)
- **5%**: half of 10%. (5% of 240 = 12)
- **15%**: 10% + 5%. (15% of 240 = 24 + 12 = 36)
- **25%**: divide by 4. (25% of 240 = 60)
- **50%**: divide by 2.
- **75%**: 50% + 25%.
- **20%**: 10% × 2, or divide by 5.

### B.2 Multiplication shortcuts

- **× 5**: × 10, then ÷ 2. ($48 \times 5 = 480 / 2 = 240$)
- **× 25**: × 100, then ÷ 4. ($48 \times 25 = 4800 / 4 = 1200$)
- **× 11**: for two-digit $ab$, write $a(a+b)b$ if $a+b < 10$. ($34 \times 11 = 374$)
- **Square ending in 5**: $(n5)^2 = n(n+1)$ then append 25. ($35^2 = 12$ then 25 = 1225)
- **Doubling & halving**: $a \times b = (a/2) \times (2b)$. ($14 \times 35 = 7 \times 70 = 490$)

### B.3 Estimation rules

- Round each number to one significant figure before computing.
- Use compatible numbers (e.g., $195/39 \approx 200/40 = 5$).
- Check order of magnitude to eliminate absurd options.
- If the exact answer should be in the thousands, reject options in the tens or hundreds of thousands.

### B.4 Quick fraction-decimal-percent equivalents

| Fraction | Decimal | Percent |
|:---|:---:|:---:|
| $\frac{1}{2}$ | 0.5 | 50% |
| $\frac{1}{4}$ | 0.25 | 25% |
| $\frac{3}{4}$ | 0.75 | 75% |
| $\frac{1}{5}$ | 0.2 | 20% |
| $\frac{1}{10}$ | 0.1 | 10% |
| $\frac{1}{3}$ | 0.333... | $33\frac{1}{3}\%$ |
| $\frac{2}{3}$ | 0.666... | $66\frac{2}{3}\%$ |
| $\frac{1}{8}$ | 0.125 | 12.5% |

---

## References

1. GATE 2027 Official Syllabus — General Aptitude (GA), IIT Madras (Organizing Institute). Sections on Quantitative Aptitude: data interpretation, numerical computation and estimation, mensuration and geometry, elementary statistics and probability.
   - Source: Official GATE 2027 information brochure / syllabus document.

2. Quantitative Aptitude for Competitive Examinations — R. S. Aggarwal. S. Chand & Sons. (Standard reference for percentages, ratios, permutations, combinations, progressions, mensuration.)

3. Higher Algebra — Hall & Knight. (For logarithms, progressions, permutations and combinations theory.)

4. NCERT Mathematics, Classes 9–10 — National Council of Educational Research and Training, India. (For mensuration formulas, geometry, probability basics.)

5. GATE previous year papers and official mock tests — for question patterns and examination orientation.

---

*End of chapter. This document is a self-contained beginner's guide to GATE General Aptitude — Quantitative Aptitude. All practice questions are original GATE-style questions written for this guide; they are not drawn from any specific previous-year GATE paper.*


