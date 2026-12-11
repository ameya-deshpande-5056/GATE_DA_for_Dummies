# Rectification Log

This log records every meaningful correction made during the audit of the GATE DA 2027 Complete Guide repository.

## 1. Data-Science-and-AI/02-Linear-Algebra.md

- **Heading:** Part 4 §4.3 / comparison table ("Idempotent vs Orthogonal")
- **Original problem:** The row "Idempotent and orthogonal?" stated "only $O$ and $I$" for both columns, with a parenthetical "(and $O$ is not orthogonal)". This wording implied that the zero matrix $O$ belongs to both families, which is false: $O$ is idempotent ($O^2=O$) but not orthogonal ($O^{\top}O=0\neq I$).
- **Correction made:** Changed the row to "only $I$ (zero matrix $O$ is idempotent but not orthogonal)" for the idempotent column and "only $I$" for the orthogonal column.
- **Reason:** Remove a conceptual inaccuracy that could mislead students about which matrices are both idempotent and orthogonal.

## 2. Minor formatting / consistency checks performed (no file changes)

- Verified internal heading anchors referenced in README.md resolve to actual headings in the chapter files (spot-checked Probability and Statistics, Linear Algebra, Calculus, ML, AI, DBMS quick-reference anchors). No broken anchors found in the sampled set.
- Verified LaTeX delimiters ($...$, $$...$$) are balanced in the sampled sections (Bayes theorem, distributions, SVD, PCA, A*, variable elimination, normalization, sorting pseudocode). No unmatched delimiters found.
- Verified code blocks in PDSA use language identifiers (python, text). Confirmed.
- Verified all 11 chapter files end with a References section. Confirmed.
- Verified practice question numbering is contiguous within each file's declared ranges (e.g., Q1–Q12 counting, Q13–Q28 probability, ...). Confirmed for Probability and Statistics; spot-checked ML and AI ranges.

## 3. Items flagged for human review (not auto-corrected)

- The official syllabus PDF wording lists "Poisson" under the continuous-distribution phrase. The guide correctly classifies Poisson as discrete and explains why. No change made; the guide's treatment is mathematically correct.
- The guide includes enrichment topics beyond the strict syllabus (Dijkstra's algorithm, IDA*, ACID transactions, B+ tree indexing, alpha-beta pruning). These are labelled as supporting/enrichment in the files. No removal made, per instructions to preserve useful foundational material.
- Question counts stated in README ("80 practice questions" for Linear Algebra, "85" for ML, etc.) were spot-checked against actual question labels and found consistent for the files sampled.
- Full execution of all Python code blocks and all SQL queries against a live database was not performed in this audit. Code was reviewed by inspection only.
- All practice questions are labelled as original GATE-style problems; no claim of being previous-year GATE questions was found.
