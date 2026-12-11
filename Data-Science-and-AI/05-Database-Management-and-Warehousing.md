# Database Management and Warehousing

> **Syllabus Scope (GATE DA):** This chapter covers the complete **Database Management and Warehousing** section of the official GATE Data Science and Artificial Intelligence (DA) syllabus: *ER-model, relational model: relational algebra, tuple calculus, SQL, integrity constraints, normal forms, file organization, indexing, data types, data transformation (normalization, discretization, sampling, compression), data warehouse modelling: schema for multidimensional data models, concept hierarchies, measures: categorization and computations.* Supporting prerequisite concepts (such as basic database architecture, transaction fundamentals, and set-theory notation) are explained inline so this chapter is completely self-contained.

---

## Table of Contents

1. [Topic 1: Database Fundamentals](#topic-1-database-fundamentals)
2. [Topic 2: Entity-Relationship (ER) Model](#topic-2-entity-relationship-er-model)
3. [Topic 3: The Relational Model and Integrity Constraints](#topic-3-the-relational-model-and-integrity-constraints)
4. [Topic 4: Relational Algebra](#topic-4-relational-algebra)
5. [Topic 5: Tuple Relational Calculus (TRC)](#topic-5-tuple-relational-calculus-trc)
6. [Topic 6: Structured Query Language (SQL)](#topic-6-structured-query-language-sql)
7. [Topic 7: Normalization](#topic-7-normalization)
8. [Topic 8: File Organization and Indexing](#topic-8-file-organization-and-indexing)
9. [Topic 9: Data Types and Data Transformation](#topic-9-data-types-and-data-transformation)
10. [Topic 10: Data Warehousing and Multidimensional Modelling](#topic-10-data-warehousing-and-multidimensional-modelling)
11. [Quick Reference Guides](#quick-reference-guides)
12. [Practice Exercises and 65 Original GATE-Style Questions](#practice-exercises-and-65-original-gate-style-questions)
13. [Complete Answer Key and Step-by-Step Solutions](#complete-answer-key-and-step-by-step-solutions)
14. [References](#references)

---

## Running Example: The Apex University Database

Throughout this chapter, we will build and query a single, consistent real-world example: **Apex University**. Every student, course, instructor, department, and enrollment will feel familiar, allowing you to focus on the database concepts rather than deciphering unfamiliar business domains.

---

## Topic 1: Database Fundamentals

### A. Introduction

- **What is the concept?** Data, databases, and Database Management Systems (DBMS) are the foundational building blocks of modern information storage.
- **Why do we need it?** Before databases, organizations stored information in flat text files or spreadsheets (called **file-processing systems**). As data grew, flat files caused massive duplication, inconsistent updates, security gaps, and slow searches.
- **Where is it used?** Everywhere: university portals, hospital patient records, banking transactions, e-commerce catalogs, airline reservations, and machine learning feature stores.
- **What problem does it solve?** A DBMS provides a safe, structured, fast, and concurrent way for thousands of users or applications to store, retrieve, update, and protect data without corrupting it.

### B. Prerequisites

No prior technical knowledge is required for this topic. You only need to be familiar with the idea of a **table** (like a spreadsheet with rows and columns).

### C. Intuitive Explanation

Imagine **Apex University** in the 1970s using paper folders or separate Excel spreadsheets:
1. The **Admissions Office** has a file `students_admissions.csv` with `(StudentID, Name, Address, Phone)`.
2. The **Library** has `library_members.csv` with `(StudentID, Name, Address, BooksBorrowed)`.
3. The **Accounts Office** has `fee_records.csv` with `(StudentID, Name, TuitionPaid)`.

Now suppose a student named **Aarav** changes his phone number and address. He updates the Admissions Office, which changes `students_admissions.csv`. However, the Library's file still has his old address! This mismatch is called **data inconsistency**. Furthermore, storing Aarav's name and address in three separate places wastes storage (**data redundancy**). Worse still, if two clerks try to edit the same spreadsheet at the exact same second, one person's changes might overwrite the other's.

A **Database Management System (DBMS)** solves this by acting like a **smart, centralized librarian**:
- Instead of three disconnected spreadsheets, there is **one unified database** where Aarav's address is stored in one place.
- If someone asks for Aarav's library books, the librarian looks up Aarav's ID, connects it to his book records, and hands over the exact answer.
- If two clerks try to update records at the same time, the librarian coordinates them so nobody's work is lost.
- If a clerk without permission tries to view faculty salaries, the librarian blocks access.

### D. Formal Explanation

#### 1. Data, Database, and DBMS
- **Data:** Raw, unorganized facts and figures that have no standalone context (e.g., `101`, `"Aarav"`, `8.75`). When data is processed and given context (e.g., "Student 101 named Aarav has a GPA of 8.75"), it becomes **information**.
- **Database:** An organized, persistent collection of interrelated data modeled to reflect some aspect of the real world (called the **mini-world** or **universe of discourse**).
- **Database Management System (DBMS):** A collection of software programs that enables users to define, create, maintain, and control access to a database. Examples include PostgreSQL, MySQL, Oracle Database, Microsoft SQL Server, and SQLite.

#### 2. Why DBMS Exists (Advantages over File Systems)
1. **Controlled Redundancy:** Minimizes unnecessary duplication of data.
2. **Data Consistency:** Updating a fact in one place ensures all users see the updated value.
3. **Data Independence:** Applications do not need to know *how* bytes are physically arranged on a hard disk; they only ask *what* data they want.
4. **Concurrency Control:** Allows multiple users to read and write simultaneously without corrupting data (e.g., preventing two students from booking the last seat in a lab).
5. **Security and Authorization:** Enforces fine-grained permissions (e.g., students can view grades, only instructors can edit them).
6. **Backup and Recovery:** Automatically restores the database to a consistent state after a power failure or crash.
7. **Data Integrity:** Enforces rules (e.g., GPA must be between $0.0$ and $10.0$; a course enrollment cannot reference a non-existent student).

#### 3. Database Users
Different people interact with a database in different ways:
- **Database Administrators (DBAs):** Manage the entire DBMS—installing software, granting user permissions, tuning performance, and scheduling backups.
- **Database Designers:** Analyze requirements and design the structure (tables, relationships, constraints) before data is loaded.
- **Application Programmers:** Write software (web apps, mobile apps, Python scripts) that sends queries to the DBMS.
- **End Users:**
  - *Naive/Parametric Users:* Use pre-built forms/menus (e.g., a student checking exam results on a portal).
  - *Sophisticated Users:* Write ad-hoc queries directly in SQL or analytics tools (e.g., data scientists, business analysts).

#### 4. Basic Database Architecture (Three-Schema Architecture)
The ANSI/SPARC **Three-Schema Architecture** separates user applications from the physical database using three levels of abstraction:

```
+-------------------------------------------------------------------+
|  External Level (View Level)                                      |
|  [Student Portal View]    [Instructor Grade View]    [Admin View] |
+-------------------------------------------------------------------+
                 ^   External-Conceptual Mapping   ^
+-------------------------------------------------------------------+
|  Conceptual Level (Logical Level)                                 |
|  Defines ALL tables, attributes, data types, and relationships    |
|  (e.g., Student, Course, Enrolled tables and their constraints)   |
+-------------------------------------------------------------------+
                 ^   Conceptual-Physical Mapping   ^
+-------------------------------------------------------------------+
|  Internal Level (Physical Level)                                  |
|  Describes how data is stored on disk: B+ trees, heap files,      |
|  byte offsets, compression, and memory buffers                    |
+-------------------------------------------------------------------+
```

This separation enables **Data Independence**:
- **Logical Data Independence:** Ability to change the conceptual schema (e.g., adding a new column `Email` to `Student`) without rewriting existing external views or application code.
- **Physical Data Independence:** Ability to change the internal storage (e.g., moving files from an HDD to an SSD or adding a B+ tree index) without changing the conceptual schema or queries.

#### 5. Relational vs. Non-Relational (NoSQL) Databases
- **Relational Databases (RDBMS):** Store data in structured **tables** (relations) with fixed columns and strict data types. Tables link to each other via keys. They excel at structured data, complex joins, and strict transactional integrity (e.g., PostgreSQL, MySQL). *Note: GATE DA focuses primarily on Relational Databases and Data Warehouses.*
- **Non-Relational Databases (NoSQL):** Designed for unstructured, semi-structured, or massively distributed data where a rigid table structure is inconvenient. Common types include:
  - *Document stores* (e.g., MongoDB — stores JSON-like documents).
  - *Key-Value stores* (e.g., Redis — ultra-fast dictionary lookups).
  - *Column-family stores* (e.g., Cassandra — massive write-heavy distributed logs).
  - *Graph databases* (e.g., Neo4j — social networks and knowledge graphs).

#### 6. Tables, Rows, Columns, Primary Keys, and Foreign Keys
In a relational database:
- **Table:** A collection of related data organized in a grid (e.g., `Student`).
- **Row (Record / Tuple):** A single horizontal entry representing one real-world entity (e.g., one specific student).
- **Column (Field / Attribute):** A vertical category representing one property of that entity (e.g., `Name` or `GPA`).
- **Primary Key (PK):** A column (or minimal set of columns) that **uniquely identifies** every row in a table and cannot be `NULL` (missing). Example: `StudentID`.
- **Foreign Key (FK):** A column in one table that references the Primary Key of another (or the same) table, creating a link between them.

### E. Formulas and Derivations

There are no mathematical derivations in Topic 1; however, note the structural relationship between keys:
$$\text{Table } B.\text{FK} \longrightarrow \text{Table } A.\text{PK}$$
Every non-null value of the foreign key in Table $B$ must exist as a primary key value in Table $A$.

### F. Worked Examples

#### Example 1 (Basic): Identifying Tables, Rows, Columns, and Keys
Consider two tables from Apex University:

**Table: `Department`**
| DeptID | DeptName | Building |
| :--- | :--- | :--- |
| `CS` | Computer Science | Turing Block |
| `DS` | Data Science | Shannon Block |

**Table: `Student`**
| StudentID | Name | DeptID | GPA |
| :--- | :--- | :--- | :--- |
| `101` | Aarav | `DS` | `8.9` |
| `102` | Diya | `CS` | `9.2` |
| `103` | Kabir | `DS` | `7.8` |

**Analysis:**
- **Tables:** `Department` and `Student`.
- **Columns in `Student`:** `StudentID`, `Name`, `DeptID`, `GPA` (4 columns).
- **Rows in `Student`:** 3 rows (one each for Aarav, Diya, Kabir).
- **Primary Key of `Department`:** `DeptID` (unique and non-null: `CS`, `DS`).
- **Primary Key of `Student`:** `StudentID` (unique and non-null: `101`, `102`, `103`). Notice `Name` or `DeptID` cannot be the PK because two students could share the same name or department.
- **Foreign Key in `Student`:** `DeptID`, which references `Department(DeptID)`. This links Aarav (`101`) to Data Science (`Shannon Block`) without repeating `"Data Science"` and `"Shannon Block"` on every student row!

#### Example 2 (Conceptual / GATE-style): Data Independence
Suppose the DBA at Apex University creates a B+ tree index on `Student(Name)` to speed up name searches, and moves the `Student` table from one disk partition to another. Which level of data independence protects existing SQL queries from breaking?
- **Answer:** **Physical Data Independence**. Changing file locations or adding indexes affects only the **Internal (Physical) Level**. The **Conceptual Level** (`Student(StudentID, Name, DeptID, GPA)`) remains unchanged, so all queries continue to work without modification.

### G. Common Mistakes

1. **Confusing a Database with a DBMS:** A database is the *data itself* (the books and records); a DBMS is the *software* (the librarian/engine) that manages the data.
2. **Choosing a non-unique column as Primary Key:** Beginners often pick `Name` or `Email` (if optional) as a primary key. Two students can have the same name `"Aarav"`, so `Name` fails uniqueness. Always choose or create a guaranteed unique identifier like `StudentID`.
3. **Confusing Logical and Physical Data Independence:** Adding a new column is a *conceptual* change (tests *logical* data independence). Adding an index or changing compression is a *physical* change (tests *physical* data independence).

---

## Topic 2: Entity-Relationship (ER) Model

### A. Introduction

- **What is the concept?** The Entity-Relationship (ER) model is a high-level, visual blueprint for designing a database before writing any SQL code.
- **Why do we need it?** Jumping straight into creating tables often leads to missing links, redundant columns, and awkward designs. An ER model lets database designers and non-technical stakeholders (like university registrars) agree on what data exists and how pieces connect.
- **Where is it used?** During the **conceptual database design** phase of every relational database project.
- **What problem does it solve?** It bridges the gap between human-readable business rules ("Every student enrolls in courses, and each department offers courses") and formal relational tables.

### B. Prerequisites

You should understand what an object/thing is, what properties describe it, and the basic idea of a table with Primary and Foreign Keys (Topic 1).

### C. Intuitive Explanation

Think of building a house. You do not start by laying bricks randomly; you draw an **architectural blueprint** first.
In database design:
- **Entities** are the nouns of your system (e.g., `Student`, `Course`, `Instructor`).
- **Attributes** are the adjectives/properties describing those nouns (e.g., `Name`, `GPA`, `Credits`).
- **Relationships** are the verbs connecting those nouns (e.g., Student *enrolls in* Course; Instructor *teaches* Course).

Once the blueprint (ER diagram) is approved, we follow a mechanical recipe to translate it into actual database tables.

### D. Formal Explanation

#### 1. Entities and Entity Sets
- **Entity:** A distinguishable real-world object (physical or conceptual) about which we store data. Example: Student Aarav (`StudentID = 101`), or Course `DA101`.
- **Entity Set:** A collection of similar entities that share the same attributes. Example: The set of all students at Apex University (`STUDENT`). In an ER diagram, an entity set is drawn as a **rectangle**.

#### 2. Attributes and Their Types
An **attribute** is a property that describes an entity. In an ER diagram, attributes are drawn as **ovals (ellipses)** connected to their entity.
Types of attributes:
1. **Simple (Atomic) vs. Composite:**
   - *Simple:* Cannot be divided further (e.g., `Age`, `GPA`).
   - *Composite:* Can be subdivided into smaller meaningful parts (e.g., `FullName` $\rightarrow$ `FirstName`, `LastName`; `Address` $\rightarrow$ `Street`, `City`, `PinCode`).
2. **Single-Valued vs. Multi-Valued:**
   - *Single-valued:* Holds only one value for a given entity (e.g., `DateOfBirth`).
   - *Multi-valued:* Can hold multiple values for one entity (e.g., `PhoneNumbers` — a student might have two phone numbers). Drawn as a **double oval**.
3. **Stored vs. Derived:**
   - *Stored:* Physically saved in the database (e.g., `DateOfBirth`).
   - *Derived:* Computed from other attributes when needed (e.g., `Age`, calculated from `DateOfBirth` and the current date). Drawn as a **dashed oval**.
4. **Key Attribute:** An attribute (or combination) whose value uniquely identifies each entity in an entity set (e.g., `StudentID`). Drawn with its name **underlined**.

#### 3. Relationships and Relationship Sets
- **Relationship:** An association among two or more entities. Example: Aarav (`101`) is enrolled in `DA101`.
- **Relationship Set:** A collection of relationships of the same type (e.g., `ENROLLED_IN` between `STUDENT` and `COURSE`). Drawn as a **diamond**.
- **Degree of a Relationship:** The number of participating entity sets:
  - *Unary (Recursive):* 1 entity set relates to itself (e.g., `COURSE` *has prerequisite* `COURSE`).
  - *Binary:* 2 entity sets (most common, e.g., `STUDENT` — `ENROLLED_IN` — `COURSE`).
  - *Ternary:* 3 entity sets (e.g., `INSTRUCTOR` — `TEACHES` — `COURSE` in `SEMESTER`).
- **Descriptive Attribute:** A relationship set can also have its own attributes! For example, `Grade` belongs to the `ENROLLED_IN` relationship between a specific `STUDENT` and a specific `COURSE`, not to the student alone or the course alone.

#### 4. Cardinality Ratios (Mapping Cardinalities)
Cardinality specifies the **maximum** number of relationship instances an entity can participate in (for a binary relationship between entity sets $A$ and $B$):

1. **One-to-One ($1:1$):** An entity in $A$ is associated with at most one entity in $B$, and an entity in $B$ is associated with at most one entity in $A$.
   - *Example:* One `INSTRUCTOR` *heads* at most one `DEPARTMENT`, and one `DEPARTMENT` is headed by at most one `INSTRUCTOR`.
2. **One-to-Many ($1:N$) or Many-to-One ($N:1$):** An entity in $A$ can be associated with any number ($0$ or more) of entities in $B$, but an entity in $B$ can be associated with at most one entity in $A$.
   - *Example:* One `DEPARTMENT` *offers* many `COURSE`s, but each `COURSE` is offered by at most one `DEPARTMENT`.
3. **Many-to-Many ($M:N$):** An entity in $A$ can be associated with any number of entities in $B$, and an entity in $B$ can be associated with any number of entities in $A$.
   - *Example:* One `STUDENT` can enroll in many `COURSE`s, and one `COURSE` can have many `STUDENT`s.

#### 5. Participation Constraints
While cardinality specifies the **maximum** participation, participation constraints specify the **minimum** participation:
- **Total Participation (Mandatory, double line `===`):** Every entity in the entity set *must* participate in at least one relationship instance (minimum $= 1$).
  - *Example:* Every `COURSE` *must* be offered by a `DEPARTMENT` (no orphan courses).
- **Partial Participation (Optional, single line `---`):** Some entities in the entity set may *not* participate in any relationship instance (minimum $= 0$).
  - *Example:* Not every `INSTRUCTOR` heads a `DEPARTMENT` (most instructors are not department heads).

*(Note: In `(min, max)` notation written on edges, `(1, 1)` means mandatory and at most one; `(0, N)` means optional and many.)*

#### 6. Strong vs. Weak Entity Sets
- **Strong Entity Set:** Has its own primary key that uniquely identifies every entity independently (e.g., `STUDENT` with `StudentID`). Drawn as a **single rectangle**.
- **Weak Entity Set:** Does **not** have enough attributes of its own to form a primary key. It depends on an **identifying (owner) strong entity set** for its existence and identification.
  - *Example:* `SECTION` (e.g., Section A, Section B of a course) or `DEPENDENT` (children of an employee). Section `"A"` alone is meaningless without knowing *which* `COURSE` (`DA101`) it belongs to!
  - Drawn as a **double rectangle**.
  - Its **identifying relationship** is drawn as a **double diamond**, and the weak entity always has **total participation** in it.
  - Its **partial key (discriminator)**—such as `SectionNo`—is drawn with a **dashed underline**.
  - The full Primary Key of the weak entity is: $(\text{Owner's Primary Key}) \cup (\text{Partial Key})$, e.g., `(CourseID, SectionNo)`.

#### 7. ER Diagram Example (Apex University)

```
       (DeptID) [underlined]                     (CourseID) [underlined]
          |                                         |
   +--------------+     1                  N   +----------+
   |  DEPARTMENT  |---------< OFFERS >=========|  COURSE  |
   +--------------+                            +----------+
          |                                      ||      \
     (DeptName)                                  || 1     \ N
                                                 ||        \
                                        < HAS_SECTION >   < ENROLLED_IN >---(Grade)
                                          (double dia)      /
                                                 || N      / M
                                                 ||       /
                                        +================+      +-----------+
                                        |    SECTION     |      |  STUDENT  |
                                        +================+      +-----------+
                                                 |                |       |
                                         (SectionNo) [dashed]  (StudentID) (Name)
                                                               [underlined]
```
*Legend:* `===` denotes Total Participation; `---` denotes Partial Participation; double-bordered `SECTION` and `HAS_SECTION` represent a weak entity set and its identifying relationship.

### E. Converting ER Models into Relational Schemas (Step-by-Step Recipe)

GATE frequently tests how many tables are required and what their keys are when converting an ER diagram to relational tables. Follow these exact rules:

1. **Strong Entity Set $E$:**
   - Create a table $E$ containing all simple attributes of $E$.
   - For a *composite* attribute, include only its simple components (e.g., `FirstName`, `LastName` instead of `FullName`).
   - Ignore *derived* attributes (e.g., `Age` is not stored).
   - The key attribute of $E$ becomes the **Primary Key** of table $E$.

2. **Multi-Valued Attribute $M$ of Entity $E$:**
   - Create a **new separate table** containing $(\text{PK of } E, M)$.
   - The Primary Key of this new table is the combination $(\text{PK of } E, M)$, and $\text{PK of } E$ is a Foreign Key referencing $E$.

3. **Weak Entity Set $W$ (owned by Strong Entity $E$):**
   - Create a table $W$ containing all simple attributes of $W$ **plus** the Primary Key of owner $E$.
   - Primary Key of $W$ = $(\text{PK of } E, \text{Partial Key of } W)$.
   - $\text{PK of } E$ is a Foreign Key referencing $E$ (usually with `ON DELETE CASCADE`).

4. **Binary $1:1$ Relationship $R$ between $A$ and $B$:**
   - **No separate table needed.** Add the Primary Key of one entity as a Foreign Key in the other.
   - *Best practice:* If $B$ has **total participation** and $A$ has partial participation, place $\text{PK of } A$ inside $B$ (so the FK is never `NULL`). Include any descriptive attributes of $R$ in that same table.

5. **Binary $1:N$ Relationship $R$ (1 on $A$, $N$ on $B$):**
   - **No separate table needed** (assuming $B$'s participation is total, or `NULL`s are acceptable if partial).
   - Add the Primary Key of the "$1$" side ($A$) as a Foreign Key into the "$N$" side ($B$). Include descriptive attributes of $R$ in $B$.

6. **Binary $M:N$ Relationship $R$ between $A$ and $B$:**
   - **Must create a new separate table** $R$ (often called a junction/bridge table).
   - Columns of $R$ = $(\text{PK of } A, \text{PK of } B, \text{descriptive attributes of } R)$.
   - Primary Key of $R$ = $(\text{PK of } A, \text{PK of } B)$.
   - $\text{PK of } A$ references $A$; $\text{PK of } B$ references $B$.

### F. Worked Examples

#### Example 1 (Basic): Converting `DEPARTMENT` and `COURSE` ($1:N$)
- `DEPARTMENT(DeptID, DeptName)` — PK: `DeptID`
- `COURSE(CourseID, Title, Credits)` — PK: `CourseID`
- Relationship `OFFERS` ($1$ `DEPARTMENT` offers $N$ `COURSE`s).
- **Conversion:** Following Rule 5, add `DeptID` to the "$N$" side (`COURSE`):
  - `DEPARTMENT(DeptID, DeptName)` — PK: `DeptID`
  - `COURSE(CourseID, Title, Credits, DeptID)` — PK: `CourseID`, FK: `DeptID` $\to$ `DEPARTMENT(DeptID)`
  - Total tables = **2**.

#### Example 2 (Intermediate): Converting `STUDENT` and `COURSE` ($M:N$) with `Grade`
- `STUDENT(StudentID, Name)` — PK: `StudentID`
- `COURSE(CourseID, Title)` — PK: `CourseID`
- Relationship `ENROLLED_IN` ($M:N$) with descriptive attribute `Grade`.
- **Conversion:** Following Rule 6, we must create a third table:
  - `STUDENT(StudentID, Name)` — PK: `StudentID`
  - `COURSE(CourseID, Title)` — PK: `CourseID`
  - `ENROLLED_IN(StudentID, CourseID, Grade)` — PK: `(StudentID, CourseID)`, FK: `StudentID` $\to$ `STUDENT`, `CourseID` $\to$ `COURSE`.
  - Total tables = **3**.

#### Example 3 (GATE-Level): Minimum Number of Tables for an ER Diagram
Suppose an ER diagram has:
- Strong entities $E_1$ (with a multi-valued attribute `Skills`) and $E_2$.
- Weak entity $W$ owned by $E_2$.
- A $1:N$ relationship $R_1$ from $E_1$ to $E_2$ (with total participation of $E_2$).
- An $M:N$ relationship $R_2$ between $E_1$ and $E_2$.
What is the **minimum number of tables** needed to represent this ER model?

**Step-by-Step Solution:**
1. Strong entity $E_1$ $\to$ **1 table** (`E1`).
2. Multi-valued attribute `Skills` of $E_1$ $\to$ **1 table** (`E1_Skills`).
3. Strong entity $E_2$ $\to$ **1 table** (`E2`).
4. Weak entity $W$ owned by $E_2$ $\to$ **1 table** (`W`, absorbing PK of $E_2$).
5. $1:N$ relationship $R_1$ from $E_1$ to $E_2$ $\to$ **0 extra tables** (merged into `E2` as a FK referencing `E1`).
6. $M:N$ relationship $R_2$ between $E_1$ and $E_2$ $\to$ **1 table** (`R2`).
- **Total minimum tables** = $1 + 1 + 1 + 1 + 0 + 1 =$ **5 tables**.

### G. Common Mistakes

1. **Creating a separate table for a $1:N$ relationship:** You *can* create one, so the question usually asks for the **minimum** number of tables. For $1:N$ (and $1:1$), always merge the relationship into the $N$-side table!
2. **Putting the Foreign Key on the wrong side of $1:N$:** Putting `CourseID` inside `DEPARTMENT` would mean a department can only offer *one* course. Always put the "$1$" side's PK into the "$N$" side's table.
3. **Forgetting a table for Multi-Valued Attributes:** A column in a relational table (in 1NF) can only hold a single atomic value. Multi-valued attributes *always* require their own separate table.
4. **Assuming a Weak Entity's Partial Key is its Primary Key:** `SectionNo` alone cannot be the PK of `SECTION`; it must be combined with the owner's PK `(CourseID, SectionNo)`.

---

## Topic 3: The Relational Model and Integrity Constraints

### A. Introduction

- **What is the concept?** Proposed by E.F. Codd in 1970, the Relational Model is the mathematical foundation of relational databases. It represents all data as mathematical **relations** (tables) and defines strict rules (**integrity constraints**) to keep data valid.
- **Why do we need it?** An ER diagram is just a picture. To store data on a computer and query it mathematically, we need a formal structure with unambiguous rules.
- **Where is it used?** Every SQL database (PostgreSQL, MySQL, Oracle, SQLite) is built on the relational model.
- **What problem does it solve?** It eliminates pointer-chasing (used in older hierarchical/network databases) and guarantees that data obeys real-world business rules automatically.

### B. Prerequisites

Basic familiarity with sets (a collection of distinct items, e.g., $\{1, 2, 3\}$) and Cartesian products (pairing elements from two sets).

### C. Intuitive Explanation

Think of the relational model as a strict, mathematically rigorous version of a spreadsheet:
- **Every column** has a fixed rule about what type of values are allowed (e.g., `GPA` must be a number between $0$ and $10$ — you cannot write `"hello"`).
- **Every row** is unique — no two identical rows can exist in a pure mathematical relation.
- **The order of rows or columns does not matter** mathematically.
- **Keys and Constraints** act as automated security guards at the database door: if someone tries to insert a student with a `NULL` ID, or enroll a non-existent student ID `999`, the security guard immediately rejects the operation.

### D. Formal Explanation

#### 1. Core Terminology
- **Domain ($D$):** A set of atomic (indivisible) allowed values for an attribute. Example: $\text{Domain}(\text{Grade}) = \{A, B, C, D, F\}$.
- **Attribute ($A_i$):** The name of a column in a relation, associated with a domain $D_i$.
- **Relation Schema ($R$):** Written as $R(A_1, A_2, \dots, A_n)$, it defines the name of the relation and its list of attributes.
  - **Degree (Arity):** The number of attributes ($n$) in a relation.
- **Tuple ($t$):** A single row (ordered list of $n$ values) where the $i$-th value comes from domain $D_i$ (or is `NULL`).
- **Relation Instance ($r(R)$):** A finite set of tuples $\{t_1, t_2, \dots, t_m\}$ at a given moment in time. Mathematically, $r(R) \subseteq D_1 \times D_2 \times \dots \times D_n$.
  - **Cardinality:** The number of tuples ($m$) currently in the relation instance.

#### 2. Keys in the Relational Model
Let $R$ be a relation schema and $K \subseteq R$ be a set of attributes.

1. **Superkey:** Any set of attributes $K$ that uniquely identifies every tuple in any valid instance of $R$. (If $t_1 \neq t_2$, then $t_1[K] \neq t_2[K]$.)
   - *Note:* The set of *all* attributes $R$ is always a trivial superkey.
2. **Candidate Key:** A **minimal superkey** — a superkey such that no proper subset of it is also a superkey. (If you remove any single attribute from a candidate key, it loses its uniqueness property.)
3. **Primary Key (PK):** One candidate key chosen by the database designer to be the main identifier of tuples in $R$.
4. **Alternate Key:** Any candidate key that was *not* chosen as the Primary Key.
5. **Foreign Key (FK):** A set of attributes in relation $R_1$ (the *referencing* relation) that references the Primary Key (or a Candidate Key) of relation $R_2$ (the *referenced* relation).

#### 3. Integrity Constraints
Integrity constraints are rules enforced by the DBMS on every insert, update, and delete:

1. **Domain Constraint:** Every value of attribute $A_i$ must be an atomic value from its domain $\text{dom}(A_i)$ (or `NULL` if allowed). Example: `Credits` must be an integer $> 0$.
2. **Key Constraint:** All tuples in a relation must have distinct values for any candidate key.
3. **Entity Integrity Constraint:** **No Primary Key attribute can be `NULL`.** Why? Because the Primary Key is used to identify individual tuples; if it were `NULL`, we could not identify or distinguish that tuple.
4. **Referential Integrity Constraint:** A tuple in a referencing relation $R_1$ with a Foreign Key referencing $R_2$ must either:
   - Have a Foreign Key value that **matches** an existing Primary Key value in $R_2$, **OR**
   - Be **`NULL`** (provided the FK is not part of $R_1$'s Primary Key and `NOT NULL` is not specified).

#### 4. Handling Referential Integrity Violations
Suppose `Student(StudentID, Name, DeptID)` has `DeptID` referencing `Department(DeptID)`. What happens if someone tries to **delete** department `'CS'` from `Department` while students are still in `'CS'`?
The DBMS can respond in four ways:
1. **`RESTRICT` / `NO ACTION` (Default):** Reject the deletion with an error.
2. **`CASCADE`:** Automatically delete all students in `'CS'` as well (dangerous if unintended!).
3. **`SET NULL`:** Set `DeptID = NULL` for all students previously in `'CS'`.
4. **`SET DEFAULT`:** Set `DeptID` to a predefined default department (e.g., `'UNDECIDED'`).

### E. Formulas and Derivations

#### Counting Maximum Superkeys
Suppose a relation $R$ has $n$ attributes, and a single attribute $A$ is the **only** candidate key.
Every superkey must contain $A$, and may either include or exclude each of the remaining $n - 1$ attributes.
$$\text{Number of Superkeys} = 2^{n - 1}$$

More generally, if $R$ has $n$ attributes and a candidate key $K$ of size $k$, the number of superkeys containing $K$ is $2^{n - k}$. (When there are multiple candidate keys $K_1, K_2$, use the **Inclusion-Exclusion Principle**: $|S(K_1) \cup S(K_2)| = |S(K_1)| + |S(K_2)| - |S(K_1 \cup K_2)|$.)

### F. Worked Examples

#### Example 1 (Basic): Superkeys, Candidate Keys, and Alternate Keys
Consider `Student(StudentID, Email, Name, DeptID)` where both `StudentID` and `Email` are guaranteed unique for every student, and no two students share either.
- **Candidate Keys:** `{StudentID}` and `{Email}` (each is minimal and unique).
- **Primary Key:** `{StudentID}` (chosen by the designer).
- **Alternate Key:** `{Email}` (the other candidate key).
- **Examples of Superkeys (not candidate keys):** `{StudentID, Name}`, `{StudentID, Email}`, `{StudentID, Name, DeptID}`.

#### Example 2 (GATE-Level): Counting Superkeys with Inclusion-Exclusion
Let $R(A, B, C, D, E)$ have 5 attributes, and suppose the **only** candidate keys are $\{A\}$ and $\{B, C\}$. How many superkeys does $R$ have?

**Step-by-Step Solution:**
1. Superkeys containing $\{A\}$: $A$ is fixed; remaining $5 - 1 = 4$ attributes ($B, C, D, E$) can be chosen in $2^4 = 16$ ways.
2. Superkeys containing $\{B, C\}$: $B, C$ are fixed; remaining $5 - 2 = 3$ attributes ($A, D, E$) can be chosen in $2^3 = 8$ ways.
3. Superkeys containing **both** $\{A\}$ and $\{B, C\}$ (i.e., $\{A, B, C\}$): $A, B, C$ are fixed; remaining $5 - 3 = 2$ attributes ($D, E$) can be chosen in $2^2 = 4$ ways.
4. By Inclusion-Exclusion:
   $$\text{Total Superkeys} = 16 + 8 - 4 = 20$$

#### Example 3 (Conceptual): Testing Integrity Constraints
Suppose `Department(DeptID, DeptName)` has `{('CS', 'Computer Science'), ('DS', 'Data Science')}` and `Student(StudentID, Name, DeptID)` has `PK = StudentID`, `FK = DeptID -> Department(DeptID)`.
Check whether each operation is valid:
1. Insert `(101, 'Aarav', 'EE')` into `Student`: **Violates Referential Integrity** (`'EE'` does not exist in `Department`).
2. Insert `(NULL, 'Diya', 'CS')` into `Student`: **Violates Entity Integrity** (PK `StudentID` cannot be `NULL`).
3. Insert `(104, 'Meera', NULL)` into `Student`: **Valid** (unless `DeptID` has a `NOT NULL` constraint; a foreign key is allowed to be `NULL`).

### G. Common Mistakes

1. **Thinking a Foreign Key cannot be `NULL`:** A Foreign Key *can* be `NULL` unless it is part of the Primary Key or explicitly marked `NOT NULL`.
2. **Forgetting Inclusion-Exclusion when counting superkeys:** Simply adding $2^{n-|K_1|} + 2^{n-|K_2|}$ double-counts superkeys that contain both $K_1$ and $K_2$!
3. **Confusing Degree and Cardinality:** **Degree** = number of columns (attributes); **Cardinality** = number of rows (tuples).
4. **Confusing Candidate Key with Superkey:** Every candidate key is a superkey, but a superkey is only a candidate key if it is **minimal** (no extra redundant attributes).

---

## Topic 4: Relational Algebra

### A. Introduction

- **What is the concept?** Relational Algebra (RA) is a **procedural query language** consisting of a set of mathematical operations that take one or two relations (tables) as input and produce a new relation (table) as output.
- **Why do we need it?** SQL is what programmers write, but inside a DBMS, the **query optimizer** translates SQL into a Relational Algebra tree so it can choose the fastest execution plan.
- **Where is it used?** Query optimization inside every RDBMS, and it is one of the highest-weightage theoretical topics in GATE.
- **What problem does it solve?** It gives us a precise, unambiguous algebra for specifying *how* to compute the answer to a query step by step.

### B. Prerequisites

Understanding of relations (tables), tuples (rows), attributes (columns), and basic set operations ($\cup$, $-$, $\cap$, $\times$) from Topic 3.

### C. Intuitive Explanation

Think of Relational Algebra like an **assembly line for tables**:
- You feed raw tables (`Student`, `Course`, `Enrolled`) into a sequence of machines.
- One machine (**Selection, $\sigma$**) acts like a **row filter**, keeping only rows that pass a condition (e.g., `GPA > 8.5`).
- Another machine (**Projection, $\pi$**) acts like a **column slicer**, keeping only the columns you want (e.g., `Name`, `GPA`) and automatically removing duplicate rows.
- Another machine (**Join, $\bowtie$**) **stitches** two tables together wherever a matching key connects them.

Because the output of every machine is *another table*, you can **chain** machines together: $\pi_{\text{Name}}(\sigma_{\text{GPA} > 8.5}(\text{Student}))$.

### D. Formal Explanation & Example Tables

Let us define three small example tables from **Apex University** to demonstrate **every** Relational Algebra operator:

**Table `S` (`Student`):**
| SID | Name | Dept | GPA |
| :--- | :--- | :--- | :--- |
| `101` | Aarav | `DS` | `8.9` |
| `102` | Diya | `CS` | `9.2` |
| `103` | Kabir | `DS` | `7.8` |
| `104` | Meera | `CS` | `8.5` |

**Table `E` (`Enrolled`):**
| SID | CID | Grade |
| :--- | :--- | :--- |
| `101` | `DA101` | `A` |
| `101` | `CS101` | `B` |
| `102` | `CS101` | `A` |
| `103` | `DA101` | `C` |

**Table `C` (`Course`):**
| CID | Title |
| :--- | :--- |
| `DA101` | Intro to Data Science |
| `CS101` | Algorithms |

**Table `DS_Club` and `AI_Club`** (for set operations):
- `DS_Club(SID, Name)`: `{(101, Aarav), (103, Kabir)}`
- `AI_Club(SID, Name)`: `{(101, Aarav), (102, Diya)}`

---

#### 1. Basic (Fundamental) Operators

Relational Algebra has **6 fundamental operators** ($\sigma, \pi, \cup, -, \times, \rho$). All other operators can be derived from these six!

##### (a) Selection ($\sigma$) — Horizontal Filter
- **Syntax:** $\sigma_{p}(R)$, where $p$ is a boolean predicate (condition) using $=, \neq, <, \le, >, \ge$ and logical connectives $\land$ (AND), $\lor$ (OR), $\neg$ (NOT).
- **Behavior:** Selects all tuples from $R$ that satisfy $p$. Keeps all columns; reduces (or keeps equal) the number of rows.
- **Example:** Find students in `DS` with `GPA > 8.0`:
  $$\sigma_{\text{Dept}='DS' \land \text{GPA} > 8.0}(S)$$
- **Result:**
  | SID | Name | Dept | GPA |
  | :--- | :--- | :--- | :--- |
  | `101` | Aarav | `DS` | `8.9` |

##### (b) Projection ($\pi$) — Vertical Slicer (with Duplicate Elimination!)
- **Syntax:** $\pi_{A_1, A_2, \dots, A_k}(R)$
- **Behavior:** Keeps only the specified attributes $A_1, \dots, A_k$ and **automatically eliminates duplicate rows** (because a mathematical relation is a *set* of tuples, not a multiset).
- **Example:** List all distinct departments in `S`:
  $$\pi_{\text{Dept}}(S)$$
- **Result:**
  | Dept |
  | :--- |
  | `DS` |
  | `CS` |
  *(Notice: Only 2 rows! Even though 4 students exist, duplicates are removed.)*

##### (c) Union ($\cup$)
- **Syntax:** $R \cup S$
- **Precondition (Union Compatibility):** $R$ and $S$ must have the **same degree** (same number of attributes), and corresponding attributes must have **compatible domains**.
- **Behavior:** Returns all tuples that are in $R$, in $S$, or in both (duplicates removed).
- **Example:** $\text{DS\_Club} \cup \text{AI\_Club}$
- **Result:**
  | SID | Name |
  | :--- | :--- |
  | `101` | Aarav |
  | `103` | Kabir |
  | `102` | Diya |

##### (d) Set Difference ($-$)
- **Syntax:** $R - S$ (must be union-compatible).
- **Behavior:** Returns all tuples that are in $R$ **but not** in $S$. (Note: $R - S \neq S - R$ in general!)
- **Example:** Students in `DS_Club` who are *not* in `AI_Club`: $\text{DS\_Club} - \text{AI\_Club}$
- **Result:**
  | SID | Name |
  | :--- | :--- |
  | `103` | Kabir |

##### (e) Cartesian Product (Cross Product, $\times$)
- **Syntax:** $R \times S$
- **Behavior:** Pairs **every** tuple of $R$ with **every** tuple of $S$.
  - If $R$ has $m$ rows and $c_1$ columns, and $S$ has $n$ rows and $c_2$ columns, then $R \times S$ has **$m \times n$ rows** and **$c_1 + c_2$ columns**.
  - If $R$ and $S$ share an attribute name (like `SID` in `S` and `E`), attributes are disambiguated as `S.SID` and `E.SID`.
- **Example:** $\text{DS\_Club} \times C$ ($2 \text{ rows} \times 2 \text{ rows} = 4 \text{ rows}$):
  | SID | Name | CID | Title |
  | :--- | :--- | :--- | :--- |
  | `101` | Aarav | `DA101` | Intro to Data Science |
  | `101` | Aarav | `CS101` | Algorithms |
  | `103` | Kabir | `DA101` | Intro to Data Science |
  | `103` | Kabir | `CS101` | Algorithms |

##### (f) Rename ($\rho$)
- **Syntax:** $\rho_{X}(R)$ renames relation $R$ to $X$; $\rho_{X(B_1, \dots, B_n)}(R)$ also renames its attributes to $B_1, \dots, B_n$.
- **Why needed?** Essential when joining a table with **itself** (self-join) so attribute names do not collide.
- **Example:** $\rho_{\text{S1}}(S)$ gives a copy of `S` named `S1`.

---

#### 2. Derived Operators (Expressible Using the 6 Basic Operators)

##### (g) Intersection ($\cap$)
- **Syntax:** $R \cap S$ (must be union-compatible).
- **Definition:** $R \cap S = R - (R - S)$
- **Example:** $\text{DS\_Club} \cap \text{AI\_Club}$
- **Result:**
  | SID | Name |
  | :--- | :--- |
  | `101` | Aarav |

##### (h) Theta Join ($\bowtie_{\theta}$)
- **Syntax:** $R \bowtie_{\theta} S = \sigma_{\theta}(R \times S)$, where $\theta$ is any comparison condition ($=, <, >, \le, \ge, \neq$).
- **Example:** Pair each student with enrollments where the student's `SID` matches, and `GPA > 9.0`:
  $$S \bowtie_{S.\text{SID} = E.\text{SID} \land S.\text{GPA} > 9.0} E$$
- **Result:**
  | S.SID | Name | Dept | GPA | E.SID | CID | Grade |
  | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
  | `102` | Diya | `CS` | `9.2` | `102` | `CS101` | `A` |

##### (i) Equijoin
- A special case of Theta Join where the condition $\theta$ uses **only equality ($=$)** comparisons (e.g., $S \bowtie_{S.\text{SID} = E.\text{SID}} E$). Both `S.SID` and `E.SID` appear in the output.

##### (j) Natural Join ($\bowtie$)
- **Syntax:** $R \bowtie S$
- **Behavior:**
  1. Automatically matches tuples where **all attributes with the same name** in $R$ and $S$ have **equal values**.
  2. **Removes duplicate join columns** (keeps only one copy of each shared attribute).
  3. If $R$ and $S$ share **no** common attribute names, $R \bowtie S = R \times S$ (Cartesian product!).
- **Example:** $S \bowtie E$ (common attribute is `SID`):
  | SID | Name | Dept | GPA | CID | Grade |
  | :--- | :--- | :--- | :--- | :--- | :--- |
  | `101` | Aarav | `DS` | `8.9` | `DA101` | `A` |
  | `101` | Aarav | `DS` | `8.9` | `CS101` | `B` |
  | `102` | Diya | `CS` | `9.2` | `CS101` | `A` |
  | `103` | Kabir | `DS` | `7.8` | `DA101` | `C` |
  *(Notice: Meera `104` is not in `E`, so she does not appear in the natural join!)*

##### (k) Division ($\div$) — "For All" Queries
- **When to use:** Whenever a query asks for **"every" / "all"** (e.g., *"Find students who are enrolled in **ALL** courses"*).
- **Syntax:** $R(A, B) \div S(B)$ where schema of $S \subseteq$ schema of $R$.
- **Behavior:** Returns all values $a \in \pi_A(R)$ such that for **every** tuple $b \in S$, the pair $(a, b)$ exists in $R$.
- **Derivation in Basic Operators:**
  $$R \div S = \pi_{A}(R) - \pi_{A}\big((\pi_{A}(R) \times S) - R\big)$$
  *Intuition of the formula:*
  1. $\pi_A(R) \times S$ generates all *ideal* pairs if every $a$ were paired with every $b$.
  2. Subtracting $R$ leaves the *missing* pairs.
  3. Projecting onto $A$ gives the *disqualified* $a$'s (those missing at least one $b$).
  4. Subtracting the disqualified $a$'s from $\pi_A(R)$ leaves only the $a$'s that have **all** $b$'s!
- **Example:** Find `SID` of students enrolled in **all** courses in `C`:
  $$\pi_{\text{SID}, \text{CID}}(E) \div \pi_{\text{CID}}(C)$$
  Here $\pi_{\text{CID}}(C) = \{\text{DA101}, \text{CS101}\}$.
  - Student `101` has both `DA101` and `CS101` $\to$ **Included!**
  - Student `102` only has `CS101` $\to$ Excluded.
  - Student `103` only has `DA101` $\to$ Excluded.
- **Result:**
  | SID |
  | :--- |
  | `101` |

*(Note: Outer Joins — Left $\text{⟕}$, Right $\text{⟖}$, Full $\text{⟗}$ — are extended relational algebra operators that preserve unmatched tuples by padding missing columns with `NULL`.)*

### E. Important Properties & Equivalences (GATE Favorites)

1. **Size bounds of Natural Join $R \bowtie S$** (where $|R| = m$ rows, $|S| = n$ rows):
   - **Minimum rows:** $0$ (if no tuples match).
   - **Maximum rows:** $m \times n$ (if all tuples have the exact same value on the join attribute, or if there are no common attributes).
   - **If the join attribute is a Foreign Key in $R$ referencing a Primary Key in $S$** (and FK is `NOT NULL`): Every tuple in $R$ matches *exactly one* tuple in $S$, so $|R \bowtie S| = |R| = m$.
2. **Commutativity & Associativity:**
   - $\sigma_{p_1}(\sigma_{p_2}(R)) \equiv \sigma_{p_2}(\sigma_{p_1}(R)) \equiv \sigma_{p_1 \land p_2}(R)$
   - $R \bowtie S \equiv S \bowtie R$ (up to column order)
   - $(R \bowtie S) \bowtie T \equiv R \bowtie (S \bowtie T)$
   - **Projection does NOT distribute over Set Difference:** $\pi_A(R - S) \neq \pi_A(R) - \pi_A(S)$ in general! (Projection *does* distribute over Union: $\pi_A(R \cup S) \equiv \pi_A(R) \cup \pi_A(S)$.)

### F. Worked Examples

#### Example 1 (GATE-Level): Finding the Maximum Value WITHOUT Aggregate Functions
Relational Algebra (basic) has no `MAX()` function! How do you find the **highest GPA** in `Student(SID, Name, Dept, GPA)`?

**Trick:** Find all GPAs that are *not* the maximum (i.e., there exists some other student with a strictly higher GPA), and subtract them from all GPAs!
1. Rename `Student` to `S1` and `S2`: $\rho_{S1}(S)$ and $\rho_{S2}(S)$.
2. Find non-maximum GPAs: $\pi_{S1.\text{GPA}}\big(\sigma_{S1.\text{GPA} < S2.\text{GPA}}(\rho_{S1}(S) \times \rho_{S2}(S))\big)$.
3. Subtract from all GPAs:
   $$\pi_{\text{GPA}}(S) - \pi_{S1.\text{GPA}}\big(\sigma_{S1.\text{GPA} < S2.\text{GPA}}(\rho_{S1}(S) \times \rho_{S2}(S))\big)$$
On our table `S`, `7.8`, `8.5`, and `8.9` are all $< 9.2$, so they are removed, leaving `{9.2}`!

#### Example 2 (GATE-Level): Join Cardinality
Suppose $R(A, B)$ has $10$ tuples and $S(B, C)$ has $15$ tuples, where $B$ is the **Primary Key** of $S$ and a **Foreign Key** in $R$ (with no `NULL`s). What is the exact number of tuples in $R \bowtie S$?
- **Answer:** **10 tuples.** Each of the 10 tuples in $R$ has a non-null $B$ value that must match *at most one* (in fact, *exactly one*, by referential integrity) tuple in $S$ since $B$ is the PK of $S$.

### G. Common Mistakes

1. **Forgetting duplicate elimination in $\pi$:** Unlike SQL `SELECT`, Relational Algebra $\pi$ **always** removes duplicates.
2. **Writing $\pi_A(R - S) = \pi_A(R) - \pi_A(S)$:** Suppose $R = \{(1, x)\}$ and $S = \{(1, y)\}$ with attributes $(A, B)$. Then $R - S = \{(1, x)\}$, so $\pi_A(R - S) = \{1\}$. Meanwhile, $\pi_A(R) - \pi_A(S) = \{1\} - \{1\} = \emptyset$! Never distribute $\pi$ over $-$.
3. **Misapplying Division ($\div$):** Before dividing $R \div S$, you must project $R$ onto only the grouping attribute and the divisor attribute (e.g., $\pi_{\text{SID}, \text{CID}}(E) \div \pi_{\text{CID}}(C)$). If you leave `Grade` inside $E$, division pairs `(SID, Grade)` with `CID`, which gives the wrong answer!

---

## Topic 5: Tuple Relational Calculus (TRC)

### A. Introduction

- **What is the concept?** Tuple Relational Calculus (TRC) is a **non-procedural (declarative)** query language based on formal first-order predicate logic.
- **Why do we need it?** In Relational Algebra, you specify *how* to compute the answer (step-by-step operators). In TRC, you only specify *what* properties the desired tuples must satisfy, leaving the "how" to the DBMS.
- **Where is it used?** TRC is the theoretical inspiration behind SQL's `WHERE` clause and `EXISTS` subqueries.
- **What problem does it solve?** It lets us express complex queries—especially those involving "there exists" ($\exists$) and "for all" ($\forall$)—cleanly using mathematical logic.

### B. Prerequisites

Basic familiarity with logical operators ($\land$ AND, $\lor$ OR, $\neg$ NOT, $\implies$ IMPLIES) and quantifiers ($\exists$ "there exists", $\forall$ "for all").

### C. Intuitive Explanation

Compare giving directions to a taxi driver:
- **Relational Algebra (Procedural):** "Drive 200m straight, turn left at the signal, take the second right, and stop."
- **Tuple Relational Calculus (Declarative):** "Take me to a student $t$ who is in the `DS` department and has `GPA > 8.0`."

In TRC, you imagine a variable $t$ representing a single row (tuple). You write a logical rule $P(t)$ that acts like a true/false test. The result of the query is simply the set of all tuples $t$ for which $P(t)$ evaluates to **True**.

### D. Formal Explanation

#### 1. Syntax of a TRC Query
A TRC query has the form:
$$\{t \mid P(t)\}$$
Read as: *"The set of all tuples $t$ such that predicate $P(t)$ is true."*

- **$t$** is a **tuple variable** (ranges over tuples of a relation).
- **$t[A]$** (or $t.A$) denotes the value of attribute $A$ in tuple $t$.
- **$t \in R$** asserts that tuple $t$ belongs to relation $R$.
- **$P(t)$** is a **formula (predicate)** built from:
  1. **Atomic formulas:** $t \in R$, $t[A] \ \text{op} \ s[B]$, or $t[A] \ \text{op} \ c$ (where $\text{op} \in \{=, \neq, <, \le, >, \ge\}$ and $c$ is a constant).
  2. **Boolean connectives:** $\neg P$, $P_1 \land P_2$, $P_1 \lor P_2$, and $P_1 \implies P_2$ (remember: $P_1 \implies P_2 \equiv \neg P_1 \lor P_2$).
  3. **Quantifiers:**
     - **Existential ($\exists s \in R\,(P(s))$):** True if *at least one* tuple $s$ in $R$ makes $P(s)$ true.
     - **Universal ($\forall s \in R\,(P(s))$):** True if *every* tuple $s$ in $R$ makes $P(s)$ true.

#### 2. Free vs. Bound Variables
- A tuple variable is **bound** if it is quantified by $\exists$ or $\forall$ within its scope.
- A tuple variable is **free** if it is *not* bound by any quantifier.
- **Rule for valid TRC queries:** In $\{t \mid P(t)\}$, **$t$ must be the ONLY free variable** in $P(t)$. All other tuple variables ($s, u, \dots$) must be bound by $\exists$ or $\forall$.

#### 3. Safe Expressions
Consider the TRC query:
$$\{t \mid \neg(t \in \text{Student})\}$$
This asks for *"all tuples in the universe that are NOT in the Student table"*—an **infinite** set of tuples! Such a query is **unsafe**.
- **Safe Expression:** A TRC expression $\{t \mid P(t)\}$ is **safe** if every value that appears in the result belongs to the **domain of $P$**, $\text{dom}(P)$—the finite set of all constants appearing in $P$ or in the database relations referenced by $P$.
- *Practical rule:* Always constrain $t$ to belong to a finite relation (e.g., $t \in \text{Student} \land \dots$), and when using $\forall s$, guard it with implication ($s \in R \implies \dots$).

*(Note: **Codd's Theorem** states that Relational Algebra and **Safe** Tuple Relational Calculus have the **exact same expressive power**—any query in one can be translated into the other!)*

#### 4. Relational Algebra vs. Tuple Relational Calculus

| Feature | Relational Algebra (RA) | Tuple Relational Calculus (TRC) |
| :--- | :--- | :--- |
| **Paradigm** | Procedural (*how* to compute) | Declarative / Non-procedural (*what* to compute) |
| **Order of Operations** | Explicit execution order | No execution order specified |
| **Core Mechanism** | Operators ($\sigma, \pi, \bowtie, \div$) | Tuple variables, predicates, quantifiers ($\exists, \forall$) |
| **Role in DBMS** | Internal query execution & optimization | Basis for SQL syntax & formal specification |
| **Expressive Power** | Equivalent to Safe TRC (Codd's Theorem) | Equivalent to RA (when restricted to safe queries) |

### E. Translating Queries into TRC

1. **Simple Selection ($\sigma_{\text{Dept}='DS' \land \text{GPA}>8.0}(S)$):**
   $$\{t \mid t \in S \land t[\text{Dept}] = \text{'DS'} \land t[\text{GPA}] > 8.0\}$$

2. **Projection ($\pi_{\text{Name}, \text{GPA}}(S)$):**
   To project only `Name` and `GPA`, we say $t$ has a matching tuple $s \in S$:
   $$\{t[\text{Name}, \text{GPA}] \mid t \in S\} \quad \text{or formally} \quad \{t \mid \exists s \in S\,(t[\text{Name}] = s[\text{Name}] \land t[\text{GPA}] = s[\text{GPA}])\}$$

3. **Join ($S \bowtie E$):**
   Find names of students enrolled in course `'DA101'`:
   $$\{t[\text{Name}] \mid t \in S \land \exists e \in E\,(e[\text{SID}] = t[\text{SID}] \land e[\text{CID}] = \text{'DA101'})\}$$

4. **Universal Quantification ("For All" / Division):**
   Find `SID` of students enrolled in **all** courses in `C`:
   $$\{t[\text{SID}] \mid t \in S \land \forall c \in C\,\big(\exists e \in E\,(e[\text{SID}] = t[\text{SID}] \land e[\text{CID}] = c[\text{CID}])\big)\}$$
   *Read aloud:* "Find `t.SID` for student `t` such that for every course `c` in `C`, there exists an enrollment `e` in `E` linking student `t` to course `c`."

### F. Worked Examples

#### Example 1 (GATE-Level): Identifying What a TRC Query Computes
What does the following TRC query return on our Apex University tables `S(SID, Name, Dept, GPA)` and `E(SID, CID, Grade)`?
$$\{t[\text{Name}] \mid t \in S \land \neg \exists e \in E\,(e[\text{SID}] = t[\text{SID}])\}$$

**Step-by-Step Analysis:**
1. $t \in S$ means $t$ is a student.
2. $\exists e \in E\,(e[\text{SID}] = t[\text{SID}])$ means *"there exists an enrollment for student $t$."*
3. $\neg \exists e \in E\,(\dots)$ means *"there does NOT exist any enrollment for student $t$."*
4. Therefore, the query returns the **names of students who are not enrolled in any course**.
5. On our sample tables, `101`, `102`, `103` are in `E`, while `104` (Meera) is not. Output: `{'Meera'}`.

#### Example 2 (GATE-Level): Converting $\forall$ to $\neg \exists$
Rewrite the "enrolled in all courses" query using only $\exists$ (no $\forall$), using the logical identity $\forall x\,P(x) \equiv \neg \exists x\,\neg P(x)$:
$$\{t[\text{SID}] \mid t \in S \land \neg \exists c \in C\,\big(\neg \exists e \in E\,(e[\text{SID}] = t[\text{SID}] \land e[\text{CID}] = c[\text{CID}])\big)\}$$
*Read aloud:* "Students $t$ for whom there is **no course $c$** that they are **not enrolled in**." (This double negation is the exact trick used in SQL `NOT EXISTS ... NOT EXISTS`!)

### G. Common Mistakes

1. **Using $\land$ instead of $\implies$ with $\forall$:** Writing $\forall c\,(c \in C \land \dots)$ claims that *every tuple in the universe* belongs to $C$ (which is false and unsafe!). Always write $\forall c\,(c \in C \implies \dots)$ or restrict the domain as $\forall c \in C\,(\dots)$.
2. **Leaving extra free variables:** Writing $\{t[\text{Name}] \mid t \in S \land e \in E \land t[\text{SID}] = e[\text{SID}]\}$ is invalid because $e$ is unbound. You must write $\exists e \in E$.
3. **Confusing safe and unsafe expressions:** Any query with $\neg(t \in R)$ outside a bounded relation is unsafe because it returns infinitely many tuples.

---

## Topic 6: Structured Query Language (SQL)

### A. Introduction

- **What is the concept?** SQL (Structured Query Language) is the universal standard language for creating, modifying, and querying relational databases.
- **Why do we need it?** Relational Algebra and Tuple Relational Calculus are mathematical languages. SQL turns them into a practical, English-like programming language that developers, data scientists, and analysts use every day.
- **Where is it used?** PostgreSQL, MySQL, SQLite, Oracle, SQL Server, BigQuery, Snowflake, and DuckDB.
- **What problem does it solve?** It lets you define tables, enforce constraints, insert/update data safely, and ask complex analytical questions in a few lines of declarative code.

### B. Prerequisites

Understanding of tables, primary keys, foreign keys (Topic 3), and basic selection/projection/join ideas (Topic 4).

### C. Intuitive Explanation

Think of SQL as having four sub-languages:
1. **DDL (Data Definition Language):** Building and remodeling the shelves (`CREATE`, `ALTER`, `DROP`).
2. **DML (Data Manipulation Language):** Putting books on shelves, editing them, or removing them (`INSERT`, `UPDATE`, `DELETE`).
3. **DQL (Data Query Language):** Asking questions to find specific books (`SELECT`).
4. **TCL (Transaction Control Language):** Saving or undoing a batch of changes safely (`COMMIT`, `ROLLBACK`).

*(Plus **DCL — Data Control Language**: `GRANT`, `REVOKE` for user permissions.)*

---

### D. Consistent Example Database: Apex University

Every SQL example in this section uses the following three tables:

**`Department`**
| DeptID | DeptName | Budget |
| :--- | :--- | :--- |
| `'CS'` | `'Computer Science'` | `500000` |
| `'DS'` | `'Data Science'` | `600000` |
| `'EE'` | `'Electrical Eng'` | `400000` |

**`Student`**
| SID | Name | DeptID | GPA |
| :--- | :--- | :--- | :--- |
| `101` | `'Aarav'` | `'DS'` | `8.9` |
| `102` | `'Diya'` | `'CS'` | `9.2` |
| `103` | `'Kabir'` | `'DS'` | `7.8` |
| `104` | `'Meera'` | `'CS'` | `8.5` |
| `105` | `'Rohan'` | `NULL` | `7.5` |

**`Enrolled`**
| SID | CID | Grade |
| :--- | :--- | :--- |
| `101` | `'DA101'` | `'A'` |
| `101` | `'CS101'` | `'B'` |
| `102` | `'CS101'` | `'A'` |
| `103` | `'DA101'` | `'C'` |

---

### E. DDL: `CREATE`, `ALTER`, `DROP`, and Constraints

#### 1. `CREATE TABLE` with Constraints
- **Syntax:**
  ```sql
  CREATE TABLE TableName (
      col1 DATATYPE [CONSTRAINTS],
      col2 DATATYPE [CONSTRAINTS],
      PRIMARY KEY (col1),
      FOREIGN KEY (col2) REFERENCES OtherTable(OtherCol)
  );
  ```
- **Common Constraints:**
  - `PRIMARY KEY`: Uniquely identifies each row; implicitly `UNIQUE` + `NOT NULL`.
  - `FOREIGN KEY ... REFERENCES`: Enforces referential integrity against another table's PK/Unique key.
  - `NOT NULL`: Disallows `NULL` values in this column.
  - `UNIQUE`: All non-null values in this column must be distinct.
  - `CHECK (condition)`: Enforces a custom rule (e.g., `GPA BETWEEN 0.0 AND 10.0`).
  - `DEFAULT value`: Supplies a fallback value if none is provided on `INSERT`.

- **Example:**
  ```sql
  CREATE TABLE Department (
      DeptID   VARCHAR(5) PRIMARY KEY,
      DeptName VARCHAR(50) NOT NULL UNIQUE,
      Budget   INT CHECK (Budget > 0)
  );

  CREATE TABLE Student (
      SID    INT PRIMARY KEY,
      Name   VARCHAR(50) NOT NULL,
      DeptID VARCHAR(5),
      GPA    DECIMAL(3, 2) DEFAULT 0.0 CHECK (GPA >= 0.0 AND GPA <= 10.0),
      FOREIGN KEY (DeptID) REFERENCES Department(DeptID) ON DELETE SET NULL
  );
  ```
- **Execution Logic:** The DBMS stores the schema metadata in its system catalog. No rows are added yet; an empty table structure is created.

#### 2. `ALTER TABLE`
- **Syntax:** `ALTER TABLE TableName ADD/DROP/MODIFY ...;`
- **Example:** Add an `Email` column to `Student`:
  ```sql
  ALTER TABLE Student ADD Email VARCHAR(100);
  ```
- **Execution Logic:** Modifies the table schema in place. Existing rows receive `NULL` (or the `DEFAULT` value) for the newly added column.

#### 3. `DROP TABLE`
- **Syntax:** `DROP TABLE TableName;`
- **Example:** `DROP TABLE Enrolled;`
- **Execution Logic:** Permanently deletes **both** the data and the table structure from the database. *(Contrast with `DELETE FROM Enrolled;`, which removes all rows but keeps the empty table structure.)*

---

### F. DML: `INSERT`, `UPDATE`, `DELETE`

#### 1. `INSERT INTO`
- **Syntax:** `INSERT INTO TableName (col1, col2, ...) VALUES (val1, val2, ...);`
- **Example:**
  ```sql
  INSERT INTO Student (SID, Name, DeptID, GPA)
  VALUES (106, 'Ananya', 'DS', 9.0);
  ```
- **Execution Logic:** Checks all constraints (`PRIMARY KEY`, `FOREIGN KEY`, `CHECK`, `NOT NULL`). If all pass, appends the new row.

#### 2. `UPDATE`
- **Syntax:** `UPDATE TableName SET col1 = val1 WHERE condition;`
- **Example:**
  ```sql
  UPDATE Student
  SET GPA = GPA + 0.2
  WHERE DeptID = 'DS';
  ```
- **Execution Logic:** Scans `Student`, finds rows matching `WHERE DeptID = 'DS'` (Aarav and Kabir), and updates their `GPA`s to `9.1` and `8.0`. *(Warning: Omitting `WHERE` updates **every** row in the table!)*

#### 3. `DELETE`
- **Syntax:** `DELETE FROM TableName WHERE condition;`
- **Example:**
  ```sql
  DELETE FROM Student WHERE SID = 105;
  ```
- **Execution Logic:** Removes all rows matching `WHERE` (Rohan), after verifying that no Foreign Key constraints in child tables (`Enrolled`) are violated.

---

### G. DQL: `SELECT`, `WHERE`, `ORDER BY`, `DISTINCT`

#### Crucial Rule: Logical Execution Order of a `SELECT` Query
Even though you *write* a query starting with `SELECT`, the DBMS logically evaluates clauses in this exact order:

```
1. FROM / JOIN   (Assemble the base rows)
2. WHERE         (Filter individual rows BEFORE grouping)
3. GROUP BY      (Collapse rows into groups)
4. HAVING        (Filter groups AFTER aggregation)
5. SELECT        (Compute expressions and pick output columns)
6. DISTINCT      (Remove duplicate output rows)
7. ORDER BY      (Sort the final result)
8. LIMIT         (Keep only the top k rows)
```
Understanding this order explains why you **cannot** use a `SELECT` column alias inside `WHERE`, and why `WHERE` cannot contain aggregate functions like `AVG(GPA)`!

#### 1. `SELECT`, `WHERE`, `DISTINCT`, `ORDER BY`
- **Example:** Find distinct departments of students with `GPA >= 8.0`, sorted alphabetically:
  ```sql
  SELECT DISTINCT DeptID
  FROM Student
  WHERE GPA >= 8.0
  ORDER BY DeptID ASC;
  ```
- **Output:**
  | DeptID |
  | :--- |
  | `'CS'` |
  | `'DS'` |
- **Execution Logic:**
  1. `FROM Student` loads the 5 rows.
  2. `WHERE GPA >= 8.0` keeps Aarav (`DS`), Diya (`CS`), Meera (`CS`).
  3. `SELECT DeptID` extracts `DS, CS, CS`.
  4. `DISTINCT` removes the duplicate `CS`, leaving `DS, CS`.
  5. `ORDER BY DeptID ASC` sorts them as `CS`, then `DS`.

*(Note: Unlike Relational Algebra $\pi$, SQL `SELECT` does **not** remove duplicates unless you explicitly write `SELECT DISTINCT`.)*

---

### H. Aggregate Functions, `GROUP BY`, and `HAVING`

#### 1. Aggregate Functions
Aggregate functions summarize multiple rows into a single value:
- `COUNT(*)`: Counts **all** rows, including rows with `NULL` values.
- `COUNT(col)`: Counts only rows where `col` is **NOT `NULL`**.
- `SUM(col)`, `AVG(col)`, `MIN(col)`, `MAX(col)`: Ignore `NULL` values (except `COUNT(*)`).

- **Example (NULL Trap!):**
  ```sql
  SELECT COUNT(*) AS TotalRows, COUNT(DeptID) AS WithDept
  FROM Student;
  ```
- **Output:**
  | TotalRows | WithDept |
  | :--- | :--- |
  | `5` | `4` |
  *(Rohan has `DeptID = NULL`, so `COUNT(DeptID)` skips him!)*

#### 2. `GROUP BY` and `HAVING`
- **Syntax:**
  ```sql
  SELECT group_col, AGG_FUNC(col)
  FROM TableName
  WHERE row_condition
  GROUP BY group_col
  HAVING group_condition;
  ```
- **Golden Rule of `GROUP BY`:** Every column in the `SELECT` list that is **not** inside an aggregate function (`COUNT`, `AVG`, etc.) **must** appear in the `GROUP BY` clause.
- **Example:** Find each department's average GPA, only for departments whose average GPA is strictly above `8.5`:
  ```sql
  SELECT DeptID, AVG(GPA) AS AvgGPA
  FROM Student
  WHERE DeptID IS NOT NULL
  GROUP BY DeptID
  HAVING AVG(GPA) > 8.5;
  ```
- **Output:**
  | DeptID | AvgGPA |
  | :--- | :--- |
  | `'CS'` | `8.85` |
- **Execution Logic:**
  1. `WHERE DeptID IS NOT NULL` drops Rohan (`105`).
  2. `GROUP BY DeptID` forms two groups: `'DS'` (`8.9, 7.8` $\to$ avg `8.35`) and `'CS'` (`9.2, 8.5` $\to$ avg `8.85`).
  3. `HAVING AVG(GPA) > 8.5` filters out `'DS'` (`8.35 <= 8.5`), keeping only `'CS'`.

---

### I. Joins in SQL

#### 1. `INNER JOIN` (Default `JOIN`)
Returns only rows that have matching values in **both** tables.
- **Example:**
  ```sql
  SELECT S.Name, E.CID, E.Grade
  FROM Student S
  INNER JOIN Enrolled E ON S.SID = E.SID;
  ```
- **Output:**
  | Name | CID | Grade |
  | :--- | :--- | :--- |
  | `'Aarav'` | `'DA101'` | `'A'` |
  | `'Aarav'` | `'CS101'` | `'B'` |
  | `'Diya'` | `'CS101'` | `'A'` |
  | `'Kabir'` | `'DA101'` | `'C'` |
  *(Meera `104` and Rohan `105` are omitted because they have no rows in `Enrolled`.)*

#### 2. `LEFT OUTER JOIN` (`LEFT JOIN`)
Returns **all** rows from the left table (`Student`), plus matching rows from the right table (`Enrolled`). Unmatched left rows get `NULL` for right-table columns.
- **Example:**
  ```sql
  SELECT S.Name, E.CID
  FROM Student S
  LEFT JOIN Enrolled E ON S.SID = E.SID;
  ```
- **Output:**
  | Name | CID |
  | :--- | :--- |
  | `'Aarav'` | `'DA101'` |
  | `'Aarav'` | `'CS101'` |
  | `'Diya'` | `'CS101'` |
  | `'Kabir'` | `'DA101'` |
  | `'Meera'` | `NULL` |
  | `'Rohan'` | `NULL` |

*(Similarly, `RIGHT JOIN` preserves all rows from the right table, and `FULL OUTER JOIN` preserves all rows from both tables. `NATURAL JOIN` automatically joins on all same-named columns and removes duplicate join columns.)*

---

### J. Subqueries and Nested Queries

A **subquery** is a `SELECT` query nested inside another query.

#### 1. Non-Correlated Subquery (`IN`, `ANY`, `ALL`)
The inner query runs **once**, and its result is passed to the outer query.
- **Example (`IN`):** Find names of students enrolled in `'DA101'`:
  ```sql
  SELECT Name
  FROM Student
  WHERE SID IN (SELECT SID FROM Enrolled WHERE CID = 'DA101');
  ```
- **Output:** `'Aarav'`, `'Kabir'`.
- **Execution Logic:** Inner query returns `(101, 103)`. Outer query checks which students have `SID` in `(101, 103)`.

#### 2. Correlated Subquery (`EXISTS`, `NOT EXISTS`)
The inner query references a column from the outer query, so it logically runs **once per outer row**.
- **Example (`NOT EXISTS`):** Find students who are **not** enrolled in any course:
  ```sql
  SELECT S.Name
  FROM Student S
  WHERE NOT EXISTS (
      SELECT * FROM Enrolled E WHERE E.SID = S.SID
  );
  ```
- **Output:** `'Meera'`, `'Rohan'`.
- **Execution Logic:** For each student `S`, the DBMS checks if *any* row in `Enrolled` has `E.SID = S.SID`. If zero rows match, `NOT EXISTS` is `TRUE` and `S.Name` is returned.

#### 3. `ANY` and `ALL`
- `x > ANY (subquery)`: True if `x` is greater than **at least one** value returned by the subquery (equivalent to `x > MIN(...)`).
- `x > ALL (subquery)`: True if `x` is greater than **every** value returned by the subquery (equivalent to `x > MAX(...)`).
- **Example:** Find students whose GPA is strictly higher than *every* student in `'DS'` (`8.9, 7.8`):
  ```sql
  SELECT Name, GPA
  FROM Student
  WHERE GPA > ALL (SELECT GPA FROM Student WHERE DeptID = 'DS');
  ```
- **Output:** `('Diya', 9.2)`.

---

### K. Set Operations and `NULL` Values

#### 1. Set Operations (`UNION`, `INTERSECT`, `EXCEPT`)
- Both `SELECT` statements must have the **same number of columns** and compatible types.
- `UNION`, `INTERSECT`, and `EXCEPT` **automatically remove duplicates** (just like Relational Algebra!). Use `UNION ALL` to keep duplicates.
- **Example:** `SELECT SID FROM Student WHERE DeptID = 'DS' INTERSECT SELECT SID FROM Enrolled;` $\to$ Output: `101, 103`.

#### 2. `NULL` Values and Three-Valued Logic (GATE Favorite!)
In SQL, `NULL` means *"unknown / missing."* Any arithmetic or comparison with `NULL` (such as `NULL = NULL`, `NULL <> 5`, `GPA > NULL`) evaluates to **`UNKNOWN`**, **NOT** `TRUE` or `FALSE`!

| $A$ | $B$ | $A \text{ AND } B$ | $A \text{ OR } B$ | $\text{NOT } A$ |
| :--- | :--- | :--- | :--- | :--- |
| `TRUE` | `UNKNOWN` | `UNKNOWN` | `TRUE` | `FALSE` |
| `FALSE` | `UNKNOWN` | `FALSE` | `UNKNOWN` | `TRUE` |
| `UNKNOWN` | `UNKNOWN` | `UNKNOWN` | `UNKNOWN` | `UNKNOWN` |

- **In a `WHERE` clause:** Only rows where the condition evaluates to **`TRUE`** are kept; both `FALSE` and `UNKNOWN` are dropped!
- **Always use `IS NULL` or `IS NOT NULL`**, never `= NULL`.
- **The `NOT IN` + `NULL` Trap:** If a subquery returns `(101, NULL)`, then `SID NOT IN (101, NULL)` means `SID <> 101 AND SID <> NULL`, which evaluates to `UNKNOWN` for **every** row—returning **0 rows**! (`NOT EXISTS` does **not** suffer from this trap.)

---

### L. Views and Basic Transaction Concepts

#### 1. Views (`CREATE VIEW`)
A **view** is a **virtual table** defined by a stored `SELECT` query. It does not store data physically (unless materialized); it computes results dynamically when queried.
- **Example:**
  ```sql
  CREATE VIEW DS_Students AS
  SELECT SID, Name, GPA
  FROM Student
  WHERE DeptID = 'DS';
  ```
- **Why use views?** Security (hide sensitive columns like `Budget` or `Email`), simplicity (save complex joins as a reusable virtual table), and logical data independence.

#### 2. Basic Transaction Concepts (ACID)
A **transaction** is a single logical unit of work (e.g., transferring money between two bank accounts, or registering a student for a course and decrementing seat count).
- **Commands:**
  - `BEGIN` (or `START TRANSACTION`): Starts a transaction.
  - `COMMIT`: Permanently saves all changes made in the transaction.
  - `ROLLBACK`: Undoes all changes since `BEGIN`, restoring the previous consistent state.
- **ACID Properties:**
  1. **Atomicity ("All or Nothing"):** Either every operation in the transaction succeeds (`COMMIT`), or none do (`ROLLBACK`).
  2. **Consistency:** A transaction takes the database from one valid state (satisfying all constraints) to another valid state.
  3. **Isolation:** Concurrent transactions do not interfere with each other's intermediate uncommitted work.
  4. **Durability:** Once a transaction commits, its changes survive power failures or system crashes.

### M. Common SQL Mistakes

1. **Using `=` instead of `IS NULL`:** `WHERE DeptID = NULL` always returns 0 rows because `NULL = NULL` is `UNKNOWN`.
2. **Putting aggregate functions in `WHERE`:** `WHERE AVG(GPA) > 8.0` is a syntax error because `WHERE` filters *individual rows* before `GROUP BY` runs. Use `HAVING` for aggregate conditions.
3. **Using `NOT IN` when the subquery can return `NULL`:** Always filter `WHERE col IS NOT NULL` inside the subquery, or prefer `NOT EXISTS`.
4. **Selecting ungrouped columns with `GROUP BY`:** Writing `SELECT Name, DeptID, COUNT(*) FROM Student GROUP BY DeptID;` is invalid because `Name` is neither aggregated nor in `GROUP BY`.

---

## Topic 7: Normalization

### A. Introduction

- **What is the concept?** Normalization is a systematic process of organizing columns and tables in a relational database to eliminate data redundancy and prevent update, insertion, and deletion anomalies.
- **Why do we need it?** If you dump everything into one giant spreadsheet-style table, you repeat the same facts over and over, wasting disk space and creating dangerous bugs when data is added, edited, or deleted.
- **Where is it used?** Logical database design for all OLTP (transactional) relational databases.
- **What problem does it solve?** It decomposes a "bad" table into smaller, clean tables using **Functional Dependencies (FDs)** without losing any data (**lossless join**) and ideally without losing any constraint checks (**dependency preservation**).

### B. Prerequisites

Understanding of relations, attributes, superkeys, candidate keys, primary keys, and foreign keys (Topic 3).

### C. Intuitive Explanation: The Three Anomalies

Suppose Apex University puts everything into one giant table `Univ_Bad(SID, SName, DeptID, DeptHead, CID, Grade)`:

| SID | SName | DeptID | DeptHead | CID | Grade |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `101` | Aarav | `DS` | Dr. Rao | `DA101` | `A` |
| `101` | Aarav | `DS` | Dr. Rao | `CS101` | `B` |
| `103` | Kabir | `DS` | Dr. Rao | `DA101` | `C` |

Notice how `"DS"` and `"Dr. Rao"` are repeated three times, and `"Aarav"` is repeated twice! This causes three **anomalies**:
1. **Insertion Anomaly:** Suppose Apex University creates a brand-new `'AI'` department headed by `Dr. Nair`, with 0 students enrolled yet. You **cannot** insert `'AI'` into `Univ_Bad` because `SID` and `CID` (part of the Primary Key) would be `NULL`!
2. **Deletion Anomaly:** Suppose Kabir (`103`) drops `DA101`, and Aarav graduates (deleted). If no student is left in `'DS'`, deleting the last `'DS'` student row accidentally **wipes out** the fact that `Dr. Rao` heads `'DS'`!
3. **Update (Modification) Anomaly:** If `Dr. Rao` is replaced by `Dr. Sen` as head of `'DS'`, you must update *every* row for `'DS'`. If you miss one row, the database contradicts itself!

**Normalization** fixes all three anomalies by splitting `Univ_Bad` cleanly into `Student`, `Department`, and `Enrolled`.

---

### D. Formal Explanation

#### 1. Functional Dependencies (FDs)
A **Functional Dependency** $X \to Y$ (read "$X$ functionally determines $Y$") means: whenever two tuples have the same value for attribute set $X$, they **must** have the same value for attribute set $Y$.
- Example: `SID -> SName, DeptID` (knowing a student's `SID` uniquely determines their name and department).
- Example: `DeptID -> DeptHead` (knowing a department ID uniquely determines its head).
- **Trivial FD:** $X \to Y$ is trivial if $Y \subseteq X$ (e.g., `SID, SName -> SID` is always true).
- **Non-trivial FD:** $Y \not\subseteq X$.

**Armstrong's Axioms** (Sound & Complete Inference Rules for FDs):
1. **Reflexivity:** If $Y \subseteq X$, then $X \to Y$.
2. **Augmentation:** If $X \to Y$, then $XZ \to YZ$ for any $Z$.
3. **Transitivity:** If $X \to Y$ and $Y \to Z$, then $X \to Z$.
*(Derived rules: **Union** $\{X \to Y, X \to Z\} \implies X \to YZ$; **Decomposition** $X \to YZ \implies X \to Y, X \to Z$.)*

#### 2. Attribute Closure ($X^+$)
The **closure** of a set of attributes $X$ under a set of FDs $F$, written $X^+$, is the set of **all** attributes functionally determined by $X$.

**Algorithm to compute $X^+$:**
1. Initialize $\text{result} = X$.
2. Repeat until $\text{result}$ stops growing:
   - For each FD $A \to B$ in $F$: if $A \subseteq \text{result}$, then set $\text{result} = \text{result} \cup B$.
3. Return $\text{result}$.

**Key Rule:** $X$ is a **Superkey** of relation $R$ if and only if **$X^+ = R$** (it determines every attribute in $R$). $X$ is a **Candidate Key** if $X^+ = R$ and no proper subset of $X$ has closure equal to $R$.

#### 3. Candidate Key Identification Shortcut (L-M-R Method)
Classify every attribute in $R$:
- **L (Left-only / Neither):** Attributes that **never** appear on the Right-Hand Side (RHS) of any non-trivial FD. **Every candidate key MUST contain all L attributes!**
- **R (Right-only):** Attributes that appear **only** on the RHS (never on LHS). They can never help determine anything new, so skip them when forming keys (unless all attributes are R).
- **M (Middle / Both):** Attributes appearing on both LHS and RHS. Start with $L$: if $L^+ = R$, then $L$ is the **unique** candidate key! Otherwise, test adding $M$ attributes one by one, then pairs, etc.

#### 4. Properties of Decomposition
When decomposing relation $R$ into $R_1$ and $R_2$ (with $R_1 \cup R_2 = R$):

1. **Lossless-Join Decomposition (Mandatory!):** Joining $R_1 \bowtie R_2$ must reconstruct the **exact** original relation $R$ with **no spurious (fake) extra tuples**.
   - **Formal Condition (for 2-way split $R \to R_1, R_2$):** The decomposition is lossless **if and only if** the common attributes $R_1 \cap R_2$ form a **superkey** of at least one of $R_1$ or $R_2$:
     $$(R_1 \cap R_2) \to R_1 \quad \text{OR} \quad (R_1 \cap R_2) \to R_2$$
2. **Dependency Preservation (Desirable):** Every FD in $F$ can be checked within a single decomposed table $R_i$ (or inferred from the union of FDs projected onto each $R_i$, $(F_1 \cup F_2)^+ = F^+$), without needing expensive joins across tables just to validate constraints.

---

### E. Normal Forms (1NF $\to$ 2NF $\to$ 3NF $\to$ BCNF)

Let's define a **Prime Attribute** as any attribute that belongs to **at least one Candidate Key**. A **Non-Prime Attribute** belongs to *no* candidate key.

1. **First Normal Form (1NF):**
   - **Rule:** Every attribute must hold only **atomic (indivisible)** values—no multi-valued attributes, repeating groups, or nested tables.
2. **Second Normal Form (2NF):**
   - **Rule:** Must be in 1NF, AND **no partial dependency** is allowed.
   - *Partial dependency:* A **non-prime** attribute depends on only a **proper subset** of a candidate key ($X \to A$ where $X \subsetneq \text{CK}$ and $A$ is non-prime).
   - *(Note: If every candidate key has only 1 attribute, 1NF automatically implies 2NF!)*
3. **Third Normal Form (3NF):**
   - **Rule:** Must be in 2NF, AND for every non-trivial FD $X \to A$:
     - Either **$X$ is a Superkey**, **OR**
     - **$A$ is a Prime Attribute** (part of some candidate key).
   - *What 3NF eliminates:* **Transitive dependencies** of non-prime attributes on a key (e.g., $\text{Key} \to B \to C$ where $B, C$ are non-prime).
   - *Guarantee:* Every relation can **always** be decomposed into 3NF with **both** Lossless Join and Dependency Preservation.
4. **Boyce-Codd Normal Form (BCNF):**
   - **Rule:** For every non-trivial FD $X \to A$:
     - **$X$ MUST be a Superkey.** (No exceptions—even if $A$ is prime!)
   - *3NF vs. BCNF:* BCNF is strictly stronger than 3NF ($\text{BCNF} \subset \text{3NF} \subset \text{2NF} \subset \text{1NF}$).
   - *Trade-off:* Every relation can be decomposed into BCNF with a **Lossless Join**, but **Dependency Preservation is NOT always possible** in BCNF.

---

### F. Worked Examples: Progressive Normalization

#### Example 1 (Progressive Transformation: Unnormalized $\to$ 1NF $\to$ 2NF $\to$ 3NF $\to$ BCNF)
Consider `Univ_Raw(SID, SName, DeptID, DeptHead, CID, Grade, Phones)` where a student can have multiple phone numbers (`Phones`), and FDs are:
- $\text{SID} \to \text{SName}, \text{DeptID}$
- $\text{DeptID} \to \text{DeptHead}$
- $(\text{SID}, \text{CID}) \to \text{Grade}$

1. **To 1NF (Remove multi-valued attribute `Phones`):**
   - Split off `Student_Phones(SID, Phone)` with PK `(SID, Phone)`.
   - Remaining table: `Univ_1NF(SID, SName, DeptID, DeptHead, CID, Grade)`.
   - Candidate Key of `Univ_1NF` is **`(SID, CID)`** (since `SID` $\to$ `SName, DeptID` $\to$ `DeptHead`, and `(SID, CID)` $\to$ `Grade`).

2. **To 2NF (Remove partial dependencies on `(SID, CID)`):**
   - `SID -> SName, DeptID, DeptHead` depends only on `SID` (a proper subset of CK `(SID, CID)`!).
   - Decompose into:
     - `Enrolled(SID, CID, Grade)` — PK: `(SID, CID)`. (In 2NF & BCNF!)
     - `Student_Dept(SID, SName, DeptID, DeptHead)` — PK: `SID`. (In 2NF!)

3. **To 3NF (Remove transitive dependencies):**
   - In `Student_Dept(SID, SName, DeptID, DeptHead)`, we have `SID -> DeptID` and `DeptID -> DeptHead` (`DeptID` is not a superkey, and `DeptHead` is non-prime). This violates 3NF!
   - Decompose `Student_Dept` into:
     - `Student(SID, SName, DeptID)` — PK: `SID`, FK: `DeptID` $\to$ `Department`.
     - `Department(DeptID, DeptHead)` — PK: `DeptID`.

4. **Check BCNF:**
   - `Student_Phones(SID, Phone)`: Only trivial FDs $\to$ **BCNF**.
   - `Enrolled(SID, CID, Grade)`: `(SID, CID) -> Grade`, LHS is superkey $\to$ **BCNF**.
   - `Student(SID, SName, DeptID)`: `SID -> SName, DeptID`, LHS is superkey $\to$ **BCNF**.
   - `Department(DeptID, DeptHead)`: `DeptID -> DeptHead`, LHS is superkey $\to$ **BCNF**.

All 4 final tables are lossless, dependency-preserving, and in BCNF!

#### Example 2 (GATE-Level): 3NF but NOT BCNF
Consider `Teach(SID, Course, Instructor)` with FDs:
- `(SID, Course) -> Instructor`
- `Instructor -> Course`
1. **Candidate Keys:** `(SID, Course)` and `(SID, Instructor)` (because `(SID, Instructor)+ = {SID, Instructor, Course}`).
2. **Prime Attributes:** `SID`, `Course`, `Instructor` (all attributes are prime!).
3. **Check 3NF:**
   - `(SID, Course) -> Instructor`: LHS is a superkey. OK.
   - `Instructor -> Course`: `Course` is a **prime attribute**, so 3NF allows it! Thus, `Teach` **IS in 3NF**.
4. **Check BCNF:**
   - `Instructor -> Course`: `Instructor` alone is **NOT** a superkey (`Instructor+ = {Instructor, Course}`, missing `SID`). Thus, `Teach` is **NOT in BCNF**.
   *(And notice: if you decompose `Teach` into `R1(Instructor, Course)` and `R2(SID, Instructor)` to achieve BCNF, you lose the ability to check `(SID, Course) -> Instructor` without joining `R1` and `R2`!)*

### G. Common Mistakes

1. **Checking only Primary Key instead of ALL Candidate Keys for 2NF/3NF:** Always find *all* candidate keys first. An attribute is prime if it is in *any* candidate key.
2. **Forgetting that 2NF/3NF/BCNF rules apply only to non-trivial FDs:** A trivial FD like `AB -> A` never violates any normal form.
3. **Assuming Lossless Join automatically preserves dependencies:** BCNF always gives a lossless join, but may sacrifice dependency preservation.

---

## Topic 8: File Organization and Indexing

### A. Introduction

- **What is the concept?** File organization is how table rows are physically stored in disk blocks; indexing is an auxiliary data structure (like a book's index) that lets the DBMS jump straight to the right disk block without reading the entire table.
- **Why do we need it?** Reading from a disk (HDD/SSD) is thousands of times slower than reading from RAM. A table with 10 million rows might occupy 100,000 disk blocks. Scanning all 100,000 blocks for one student (`SID = 101`) is unacceptably slow; a B+ tree index finds it in **3 or 4 disk block reads**.
- **Where is it used?** Storage engines of every RDBMS (e.g., InnoDB in MySQL, heap/B-tree in PostgreSQL).
- **What problem does it solve?** It minimizes the number of **disk block I/Os** (the main bottleneck in databases) for searches, range queries, and updates.

### B. Prerequisites

Basic understanding of binary search, trees, and disk storage (data is read/written in fixed-size chunks called **blocks** or **pages**, typically 4 KB–16 KB).

### C. Intuitive Explanation

Imagine a 1,000-page encyclopedia with **no index** and **no alphabetical order** (a **Heap File**). To find "Aarav," you must flip through pages 1, 2, 3, ..., up to 1,000!
Now suppose the encyclopedia is sorted alphabetically by name (a **Sequential File**). You can use binary search ($\log_2 1000 \approx 10$ flips).
Better yet, suppose there is a **20-page Index** at the back (or a **multi-level Table of Contents** $\to$ **B+ Tree**). You look at page 1 of the index ("A–C is on Index Page 2"), jump to Index Page 2 ("Aarav is on Book Page 42"), and open Book Page 42 directly. Total lookups: **3**!

---

### D. Formal Explanation

#### 1. File Organization Types
1. **Heap (Unordered) File:** Records are placed wherever there is free space.
   - *Insertion:* Very fast ($O(1)$—append to last block).
   - *Search:* Slow ($O(B)$ linear scan over $B$ blocks).
2. **Sequential (Ordered) File:** Records are stored physically sorted by a **search key** (e.g., `SID`).
   - *Search:* Fast via binary search ($O(\log_2 B)$).
   - *Insertion/Deletion:* Expensive because maintaining physical order requires shifting records or using overflow blocks.
3. **Hash-Based Organization:** A hash function $h(K)$ maps search key $K$ directly to a disk bucket address.
   - *Equality Search (`SID = 101`):* $O(1)$ (1–2 block reads).
   - *Range Search (`GPA BETWEEN 8.0 AND 9.0`):* **Terrible!** Hashing scatters nearby values into random buckets, so it must scan all buckets.

#### 2. Index Classification
An index consists of `(search_key, pointer)` pairs stored in disk blocks:

| Dimension | Type A | Type B |
| :--- | :--- | :--- |
| **Ordering & Uniqueness** | **Primary Index:** Built on the **ordering key** (usually PK) of a physically sorted file. | **Secondary Index:** Built on any **non-ordering** field (e.g., `Name` or `GPA`) of a file. |
| **Completeness** | **Dense Index:** Has an index entry for **every search key value** (or every record) in the data file. | **Sparse Index:** Has an index entry for **only some** values—typically **one entry per data block** (anchor record). *Requires the data file to be sorted on that key!* |
| **Depth** | **Single-Level Index:** One flat index file (searched with binary search). | **Multilevel Index:** An index built *on top of* another index (a tree of index blocks) to shrink search I/Os from $O(\log_2 B_i)$ to $O(\log_f B_i)$. |

*(Note: A **Clustering Index** is built on a non-key ordering field of a sorted file, e.g., file sorted by `DeptID` where multiple students share `'DS'`.)*

#### 3. B-Tree vs. B+ Tree (GATE's Most Tested Indexing Topic!)
Both are **balanced, multi-way search trees** designed for disk blocks (high fan-out = shallow height).

**B-Tree (order $p$):**
- Every node (internal and leaf) stores **both** search keys **and** data/record pointers.
- Since internal nodes waste space holding record pointers, fewer keys fit per block $\to$ lower fan-out $\to$ slightly taller tree.

**B+ Tree (order $p$) — The Industry Standard:**
- **Internal (non-leaf) nodes** store **only** routing keys and child block pointers (no record pointers!). This maximizes fan-out $p$, making the tree very short (3–4 levels for billions of rows!).
- **Leaf nodes** store **all** search keys + their record pointers (or actual data rows), **AND** leaf nodes are linked together in a **doubly/singly linked list** (`Next` pointer).
- **Why B+ Trees beat B-Trees:**
  1. Higher fan-out $\implies$ fewer disk I/Os for point queries.
  2. Linked leaf nodes $\implies$ blazingly fast **range queries** (`GPA >= 8.0 AND GPA <= 9.0`): find `8.0` once, then scan sideways along the leaf chain!

```
                    [ 50 ]                      <-- Root (Internal: keys + child ptrs only)
                   /      \
         [ 20 | 35 ]      [ 70 | 90 ]           <-- Internal Nodes
        /     |     \    /     |     \
    [10,15]->[20,30]->[35,45]->[50,60]->[70,80]->[90,95]  <-- Linked Leaf Nodes (with Record Ptrs)
```

---

### E. Formulas and Derivations (Order & Block I/O Calculations)

Let:
- $B$ = Disk block size (bytes)
- $K$ = Size of a search key (bytes)
- $P_{\text{block}}$ = Size of a block pointer (bytes)
- $P_{\text{rec}}$ = Size of a record pointer (bytes)

#### 1. Order ($p$) of a B+ Tree Internal Node
An internal node of order $p$ has **at most $p$ block pointers** and **$p - 1$ search keys**:
$$p \cdot P_{\text{block}} + (p - 1) \cdot K \le B$$
Solve for the largest integer $p$. (Minimum children for a non-root internal node is $\lceil p / 2 \rceil$.)

#### 2. Order ($p_{\text{leaf}}$) of a B+ Tree Leaf Node
A leaf node has **$p_{\text{leaf}}$ `(key, record_pointer)` pairs** plus **1 block pointer** (to the next leaf node):
$$p_{\text{leaf}} \cdot (K + P_{\text{rec}}) + P_{\text{block}} \le B$$
Solve for the largest integer $p_{\text{leaf}}$. (Minimum keys in a non-root leaf node is $\lceil p_{\text{leaf}} / 2 \rceil$.)

#### 3. Block Accesses for Single-Level Sparse vs. Dense Index
Suppose a sorted file has $N$ records, $bfr$ records per block, so $B_{\text{data}} = \lceil N / bfr \rceil$ data blocks.
- **Sparse Index:** Needs 1 entry per data block ($B_{\text{data}}$ entries).
- **Dense Index:** Needs 1 entry per record ($N$ entries).
- If an index fits in $B_{\text{idx}}$ blocks, binary search on the index takes $\lceil \log_2 B_{\text{idx}} \rceil$ block reads, plus **1** block read to fetch the actual data record.

### F. Worked Examples

#### Example 1 (GATE-Level): Calculating B+ Tree Node Order
A B+ tree has disk block size $B = 1024$ bytes, search key size $K = 12$ bytes, block pointer $P_{\text{block}} = 8$ bytes, and record pointer $P_{\text{rec}} = 10$ bytes. Find the maximum order of an internal node ($p$) and a leaf node ($p_{\text{leaf}}$).

**Step-by-Step Solution:**
1. **Internal Node Order ($p$):**
   $$p \cdot 8 + (p - 1) \cdot 12 \le 1024$$
   $$8p + 12p - 12 \le 1024 \implies 20p \le 1036 \implies p \le 51.8$$
   So **$p = 51$** (at most 51 child pointers and 50 keys).

2. **Leaf Node Order ($p_{\text{leaf}}$):**
   $$p_{\text{leaf}} \cdot (12 + 10) + 8 \le 1024$$
   $$22 \cdot p_{\text{leaf}} \le 1016 \implies p_{\text{leaf}} \le 46.18$$
   So **$p_{\text{leaf}} = 46$** (at most 46 `(key, record_ptr)` pairs per leaf).

#### Example 2 (Intermediate): B+ Tree Insertion and Split
Suppose a B+ tree leaf node can hold at most 3 keys, and currently contains `[10, 20, 30]`. We insert `25`.
1. Inserting `25` gives `[10, 20, 25, 30]` (4 keys — overflow!).
2. Split into two leaves: left leaf `[10, 20]` and right leaf `[25, 30]`.
3. **Copy up** the smallest key of the right leaf (`25`) into the parent internal node (unlike a B-tree, which *moves up* the middle key and removes it from the leaf!).

### G. Common Mistakes

1. **Using a Sparse Index on an Unsorted File:** A sparse index **only** works if the data file is physically sorted on the index key. A secondary index on an unsorted column *must* be dense.
2. **Confusing B-Tree and B+ Tree Splits:** In a **B+ tree**, leaf keys are **copied** up to the parent (so `25` stays in the leaf *and* appears in the parent). In a **B-tree**, the middle key is **moved** up and removed from the leaf.
3. **Forgetting the `+1` Data Block Read:** After finding the pointer in an index, you still need **1 more disk read** to fetch the actual data block!

---

## Topic 9: Data Types and Data Transformation

### A. Introduction

- **What is the concept?** Every column in a database has a **data type** defining what values it can store. **Data transformation** is the process of converting raw data into a clean, scaled, summarized, or compressed format suitable for analytics, machine learning, and data warehousing.
- **Why do we need it?** First, strict data types catch invalid entries (like storing `"abc"` in `GPA`) and save storage. Second, raw real-world data often has wildly different scales (e.g., `Age` from $18$ to $25$ vs. `FamilyIncome` from $100{,}000$ to $5{,}000{,}000$), too many rows, or noisy continuous values that must be transformed before feeding into algorithms or dashboards.
- **Where is it used?** Table schema design (SQL), ETL pipelines, feature engineering for Machine Learning, and columnar data warehouses.

### B. Prerequisites

Basic arithmetic, mean ($\mu$), standard deviation ($\sigma$), and familiarity with SQL columns (Topic 6).

### C. Intuitive Explanation

> **Critical Distinction: Database Normalization vs. Data Normalization**
> Beginners often confuse these two completely different concepts because they share the word *"normalization"*:
> - **Database Normalization (Topic 7):** Splitting tables using functional dependencies to remove redundancy and anomalies (1NF, 2NF, 3NF, BCNF).
> - **Data Normalization (Data Preprocessing, this topic):** Rescaling numbers in a column (e.g., turning `GPA` out of 10 and `SAT` out of 1600 both onto a $0$-to-$1$ scale) so they can be compared fairly!

---

### D. Formal Explanation: Common Database Data Types

1. **Numeric Types:**
   - **Exact Integers:** `SMALLINT` (2 bytes), `INT` / `INTEGER` (4 bytes), `BIGINT` (8 bytes). Used for IDs, counts, ages.
   - **Exact Fixed-Point:** `DECIMAL(p, s)` or `NUMERIC(p, s)` where $p$ = total digits (precision) and $s$ = digits after decimal (scale). Example: `DECIMAL(4, 2)` stores up to `99.99` with **zero rounding error**—mandatory for money and exact GPAs!
   - **Approximate Floating-Point:** `FLOAT` / `REAL` (4 bytes), `DOUBLE PRECISION` (8 bytes). Fast scientific math, but can have tiny binary rounding errors (never use `FLOAT` for currency!).
2. **String (Character) Types:**
   - **`CHAR(n)`:** Fixed-length string, right-padded with spaces to length $n$. Good for fixed codes like `DeptID CHAR(2)` (`'CS'`).
   - **`VARCHAR(n)`:** Variable-length string up to $n$ characters; stores only actual length + 1–2 length bytes. Good for `Name VARCHAR(50)`.
   - **`TEXT`:** Unbounded variable-length string for long descriptions or essays.
3. **Date and Time Types:**
   - **`DATE`:** Calendar date (`YYYY-MM-DD`, e.g., `'2026-12-11'`).
   - **`TIME`:** Time of day (`HH:MM:SS`).
   - **`TIMESTAMP` / `DATETIME`:** Combined date + time (optionally with timezone `TIMESTAMPTZ`).
4. **Boolean Type:**
   - **`BOOLEAN`:** Stores logical truth values `TRUE`, `FALSE` (and `NULL` in SQL).

---

### E. Data Transformation Techniques & Formulas

#### 1. Data Normalization / Standardization (Feature Scaling)

**Method A: Min-Max Normalization**
Linearly rescales a value $v$ from its original range $[\min_A, \max_A]$ into a target range $[\text{new\_min}_A, \text{new\_max}_A]$ (most commonly $[0, 1]$):
$$v' = \frac{v - \min_A}{\max_A - \min_A} \cdot (\text{new\_max}_A - \text{new\_min}_A) + \text{new\_min}_A$$
For the standard $[0, 1]$ range, this simplifies to:
$$v' = \frac{v - \min_A}{\max_A - \min_A}$$
- *Pros:* Preserves exact relative distances and bounds all values strictly inside $[0, 1]$.
- *Cons:* Very sensitive to **outliers** (one extreme value squashes all normal values near 0).

**Method B: Z-Score Standardization**
Centers the data around mean $0$ with standard deviation $1$:
$$v' = \frac{v - \mu_A}{\sigma_A}$$
where $\mu_A$ is the mean and $\sigma_A$ is the standard deviation of attribute $A$.
- *Pros:* Much less affected by outliers than Min-Max; useful when $\min$ and $\max$ are unknown.
- *Cons:* Output is not bounded to a fixed interval like $[0, 1]$.

#### 2. Discretization (Binning)
Converts a **continuous** numerical attribute (like `Marks` or `Age`) into a finite set of **categorical intervals** (bins), such as `'Low'`, `'Medium'`, `'High'`, or letter grades `'A', 'B', 'C'`.
- **Equal-Width (Distance) Binning:** Divides the range $[\min, \max]$ into $k$ intervals of equal size:
  $$\text{Width } w = \frac{\max - \min}{k}$$
  *Drawback:* Skewed data leaves some bins nearly empty and others overcrowded.
- **Equal-Frequency (Depth) Binning:** Divides sorted data into $k$ bins such that each bin contains approximately the **same number of records** ($N / k$).
  *Advantage:* Handles skewed data well.
- **Supervised / Entropy-Based Discretization:** Splits intervals using class labels (information gain / decision-tree splits) so bins align with target predictions.

#### 3. Sampling
Selects a smaller representative subset from a huge dataset to speed up analysis or testing:
- **Simple Random Sampling Without Replacement (SRSWOR):** Every item has equal probability of selection; once picked, it cannot be picked again.
- **Simple Random Sampling With Replacement (SRSWR):** Picked items are returned to the pool and can be selected multiple times (used in bootstrapping).
- **Stratified Sampling:** Divides the population into non-overlapping groups (**strata**, e.g., `DeptID = 'CS'`, `'DS'`, `'EE'`) and draws a random sample from **each** stratum proportionally. Guarantees rare groups are not missed!
- **Systematic Sampling:** Picks every $k$-th record after a random start.
- **Cluster Sampling:** Divides population into clusters (e.g., classrooms), randomly selects a few clusters, and takes *all* records from those clusters.

#### 4. Basic Compression Concepts
- **Lossless Compression:** Original data can be reconstructed **bit-for-bit** (mandatory for databases and text).
  - **Run-Length Encoding (RLE):** Replaces consecutive repeated values with `(value, count)`. Example: `CS, CS, CS, DS, DS` $\to$ `(CS, 3), (DS, 2)`. Very effective on sorted columns in columnar databases!
  - **Dictionary Encoding:** Replaces repeated long strings with small integer IDs using a lookup dictionary (`'Computer Science' -> 0`, `'Data Science' -> 1`).
  - **Delta Encoding:** Stores differences between consecutive values instead of full numbers (e.g., timestamps `1000, 1002, 1005` $\to$ `1000, +2, +3`).
- **Lossy Compression:** Discards minor details for higher compression (used for images, audio, video—never for relational table keys or balances).

### F. Worked Examples

#### Example 1 (Basic/GATE-Level): Min-Max Normalization & Z-Score
Given student scores on a quiz: $\{10, 20, 30, 40, 50\}$.
1. **Min-Max normalize $v = 40$ to $[0, 1]$:**
   - $\min = 10$, $\max = 50$.
   - $v' = \frac{40 - 10}{50 - 10} = \frac{30}{40} = \mathbf{0.75}$.
2. **Min-Max normalize $v = 40$ to $[1, 5]$:**
   - $v' = 0.75 \cdot (5 - 1) + 1 = 3.0 + 1 = \mathbf{4.0}$.
3. **Z-score standardize $v = 40$:**
   - Mean $\mu = \frac{10+20+30+40+50}{5} = 30$.
   - Population variance $\sigma^2 = \frac{(-20)^2 + (-10)^2 + 0^2 + 10^2 + 20^2}{5} = \frac{1000}{5} = 200 \implies \sigma = \sqrt{200} \approx 14.14$.
   - $v' = \frac{40 - 30}{14.14} \approx \mathbf{+0.707}$.

#### Example 2 (Intermediate): Equal-Width vs. Equal-Frequency Binning
Data (sorted): `4, 8, 15, 21, 21, 24, 25, 28, 34` ($N = 9$ values, $k = 3$ bins).
- **Equal-Width:** $w = \frac{34 - 4}{3} = 10$.
  - Bin 1 $[4, 14)$: `4, 8`
  - Bin 2 $[14, 24)$: `15, 21, 21`
  - Bin 3 $[24, 34]$: `24, 25, 28, 34`
- **Equal-Frequency:** $N/k = 9/3 = 3$ items per bin.
  - Bin 1: `4, 8, 15`
  - Bin 2: `21, 21, 24`
  - Bin 3: `25, 28, 34`

### G. Common Mistakes

1. **Confusing Database Normalization with Min-Max/Z-Score Normalization:** Always check context—FDs/3NF/BCNF vs. preprocessing/feature scaling.
2. **Using `FLOAT` for financial or exact decimal data:** Floating-point binary representation cannot represent `0.1` or `0.2` exactly (`0.1 + 0.2 != 0.3` in IEEE 754 float!). Use `DECIMAL(p, s)`.
3. **Forgetting to check whether population $\sigma$ or sample $s$ is used in Z-score:** In GATE, check the wording; if sample standard deviation is specified, divide by $N-1$.

---

## Topic 10: Data Warehousing and Multidimensional Modelling

### A. Introduction

- **What is the concept?** A **Data Warehouse (DW)** is a central repository of integrated, historical data collected from multiple operational databases, specifically designed for fast analytical querying and decision-making rather than day-to-day transactions.
- **Why do we need it?** Running heavy analytical queries (like *"Compare Apex University's average GPA across all departments and campuses over the last 10 years"*) on a live operational database would lock tables and crash student registration!
- **Where is it used?** Business Intelligence (BI), executive dashboards, data mining, and ML analytics (Snowflake, BigQuery, Amazon Redshift).

### B. Prerequisites

Understanding of relational tables, joins, primary/foreign keys (Topics 3 & 6), and aggregation (`GROUP BY`, `SUM`, `AVG`).

### C. Intuitive Explanation

Think of a supermarket:
- The **checkout cash registers** are **OLTP (Operational Databases)**: they handle thousands of tiny, fast transactions per minute ("scan milk, deduct 1 from inventory, print receipt"). Data is normalized (3NF/BCNF) and constantly updated.
- The **corporate headquarters analytics room** is the **Data Warehouse (OLAP)**: at midnight, data from all stores is cleaned and loaded into a **multidimensional cube** so executives can ask *"How did dairy sales in North India compare this Diwali vs. last Diwali?"*

---

### D. Formal Explanation

#### 1. Four Defining Properties of a Data Warehouse (Bill Inmon)
1. **Subject-Oriented:** Organized around major subjects (e.g., *Students, Courses, Revenue*) rather than individual apps.
2. **Integrated:** Combines data from heterogeneous sources with consistent naming, units, and encoding (e.g., unifying `'M'/'F'` and `'Male'/'Female'`).
3. **Time-Variant:** Stores historical snapshots over long periods (5–10+ years); every record has a time dimension.
4. **Non-Volatile:** Once data enters the warehouse, it is **read-only** (loaded and queried, not updated or deleted row-by-row).

#### 2. Operational Database (OLTP) vs. Data Warehouse (OLAP)

| Feature | OLTP (Operational DB) | OLAP (Data Warehouse) |
| :--- | :--- | :--- |
| **Purpose** | Day-to-day operations | Decision support & analytics |
| **Users** | Clerks, students, apps (thousands) | Analysts, managers, data scientists (dozens) |
| **Data** | Current, detailed, mutable | Historical, summarized + detailed, read-only |
| **Schema Design** | Normalized (ER, 3NF/BCNF) | Denormalized (Star / Snowflake schema) |
| **Query Pattern** | Short, frequent reads/writes (`INSERT/UPDATE`) | Complex, long-running `SELECT` + `GROUP BY` |
| **Optimization** | Write throughput & ACID | Read throughput & aggregations |

#### 3. ETL (Extract, Transform, Load)
The pipeline that feeds a data warehouse:
1. **Extract:** Pulls raw data from operational databases, CSVs, logs, and APIs.
2. **Transform:** Cleans missing values, converts units/data types, deduplicates, standardizes codes, and computes derived keys.
3. **Load:** Writes the cleaned data into the warehouse's Fact and Dimension tables.

---

### E. Multidimensional Data Models & Schemas

In a data warehouse, data is modeled as a **Data Cube** made of **Facts** (numeric measurements) and **Dimensions** (perspectives/context like *Time, Location, Course*).

#### 1. Fact Tables vs. Dimension Tables
- **Fact Table:** Central table storing numeric **measures** (e.g., `TuitionFeePaid`, `CreditsEarned`, `EnrollmentCount`) and **Foreign Keys** pointing to every Dimension table. Usually very tall (millions/billions of rows) and narrow.
- **Dimension Table:** Surrounding tables storing descriptive attributes (context) for filtering and grouping (e.g., `Dim_Time(TimeKey, Day, Month, Quarter, Year)`, `Dim_Student(StudentKey, Name, Gender, City)`, `Dim_Course(CourseKey, Title, Dept, Faculty)`). Usually shorter and wider.

#### 2. Three Multidimensional Schemas

##### (a) Star Schema (Most Common)
One central **Fact Table** connected directly to **denormalized Dimension Tables**—resembling a star.
```
       +-------------+         +---------------+
       |  Dim_Time   |         |  Dim_Course   |
       | (TimeKey,   |         | (CourseKey,   |
       |  Month, Yr) |         |  Title, Dept) |
       +------+------+         +-------+-------+
               \                      /
                \                    /
                 v                  v
               +-----------------------+
               |   Fact_Enrollment     |
               | (TimeKey, CourseKey,  |
               |  StudentKey, Credits, |
               |  FeePaid)             |
               +-----------+-----------+
                           ^
                           |
                 +---------+---------+
                 |    Dim_Student    |
                 | (StudentKey,      |
                 |  Name, City)      |
                 +-------------------+
```
- *Pros:* Very simple; queries need only **1 join** per dimension (fast!).
- *Cons:* Dimension tables are denormalized (e.g., `Dept` repeated for every course), causing some redundancy.

##### (b) Snowflake Schema
A variant of the Star Schema where **dimension tables are normalized** into sub-dimension tables (e.g., `Dim_Course` links to `Dim_Department`, which links to `Dim_Faculty`).
- *Pros:* Saves storage space and reduces dimension redundancy.
- *Cons:* Requires **more joins** during queries, slowing down OLAP performance.

##### (c) Fact Constellation (Galaxy Schema)
Multiple **Fact Tables** sharing **conformed (common) Dimension Tables** (e.g., `Fact_Enrollment` and `Fact_LibraryUsage` both share `Dim_Time` and `Dim_Student`).

---

### F. Concept Hierarchies & Measures

#### 1. Concept Hierarchies
A **concept hierarchy** defines a sequence of mappings from low-level (detailed) concepts to higher-level (general) concepts:
- **Time Hierarchy:** `Day` $\to$ `Month` $\to$ `Quarter` $\to$ `Year`
- **Location Hierarchy:** `Campus` $\to$ `City` $\to$ `State` $\to$ `Country`
- **Academic Hierarchy:** `Course` $\to$ `Department` $\to$ `School/Faculty`

#### 2. Measures: Additivity Classification (GATE Favorite!)
A **measure** is a numeric value inside a fact table. Based on whether it can be summed across dimensions:
1. **Additive Measures:** Can be meaningfully summed across **ALL** dimensions.
   - *Examples:* `FeePaid`, `UnitsSold`, `CreditsEarned`.
2. **Semi-Additive Measures:** Can be summed across **some** dimensions, but **NOT all** (especially **not** across Time!).
   - *Examples:* `AccountBalance`, `InventoryStock`, `Headcount`. You can sum `AccountBalance` across all branches on Jan 1, *but* summing your bank balance on Jan 1 + Jan 2 + Jan 3 makes no sense! (Use `AVG` or `LAST` over Time.)
3. **Non-Additive Measures:** Cannot be summed across **any** dimension.
   - *Examples:* `GPA`, `UnitPrice`, `Temperature`, `Percentage` / `Ratio`. (To aggregate `GPA` or `ProfitMargin`, you must store the additive numerator and denominator—e.g., `TotalGradePoints` and `TotalCredits`—and divide after summing!)

#### 3. Measure Categorization by Computation Complexity (Gray et al.)
When rolling up from smaller sub-cubes to larger cubes:
1. **Distributive:** Can be computed in a distributed manner—apply the function to each partition, then combine those partial results with the same (or simple) function.
   - *Examples:* `COUNT()`, `SUM()`, `MIN()`, `MAX()`. (e.g., $\text{SUM}(\text{all}) = \text{SUM}(\text{SUM}(P_1), \text{SUM}(P_2))$.)
2. **Algebraic:** Can be computed by an algebraic function with $M$ arguments ($M$ is a small fixed constant), where each argument is obtained by a **distributive** aggregate function.
   - *Examples:* `AVG()` ($= \text{SUM} / \text{COUNT}$, needs 2 distributive values), `Standard Deviation`, `Weighted Average`.
3. **Holistic:** There is **no** constant bound $M$ on the storage size needed to describe a sub-aggregate; you must keep the full raw data to combine partitions.
   - *Examples:* `MEDIAN()`, `MODE()`, `RANK()`, `COUNT(DISTINCT)`.

---

### G. OLAP Operations on a Data Cube

Imagine a 3D cube for Apex University enrollments with dimensions `(Time, Department, Campus)` and measure `EnrollmentCount`:

1. **Roll-Up (Drill-Up):** Aggregates data by **climbing up** a concept hierarchy (e.g., `Month` $\to$ `Year`) or **dropping** a dimension. Moves from detailed to summarized view.
2. **Drill-Down:** Reverse of Roll-Up—navigates from summarized data to **more detailed** data by stepping down a concept hierarchy (`Year` $\to$ `Quarter` $\to$ `Month`) or adding a new dimension.
3. **Slice:** Fixes **one** dimension to a single value, reducing the cube's dimensionality by 1 (e.g., `Time = '2026'` gives a 2D table of `Department × Campus`).
4. **Dice:** Selects a **sub-cube** by specifying ranges/subsets on **two or more** dimensions (e.g., `Time IN ('2025', '2026') AND Dept IN ('CS', 'DS') AND Campus = 'Main'`).
5. **Pivot (Rotate):** Rotates the data axes in the view to provide an alternative presentation (e.g., swapping `Department` from rows to columns and `Campus` from columns to rows).

```
        Campus
       /  Main   North
      +-------+-------+
  CS  |  120  |   80  |   <-- Slice for Year = 2026
  DS  |  150  |   90  |
      +-------+-------+
        Department
```

### H. Worked Examples

#### Example 1 (GATE-Level): Classifying Measures
Classify each measure in a University Data Warehouse:
1. `TuitionFeeCollected` $\to$ **Additive** & **Distributive** (can `SUM` across all dimensions).
2. `LibraryBooksOnShelf` (daily snapshot) $\to$ **Semi-Additive** (can sum across branches, NOT across days).
3. `PassPercentage` $\to$ **Non-Additive** & **Algebraic** (cannot sum percentages; compute from $\text{SUM}(\text{Passed}) / \text{SUM}(\text{Appeared})$).
4. `MedianGPA` $\to$ **Non-Additive** & **Holistic** (cannot compute global median from partition medians alone).

### I. Common Mistakes

1. **Averaging averages (`AVG` of `AVG`):** Never average pre-computed averages across unequal group sizes! Always store `SUM` and `COUNT` (distributive) to compute `AVG` (algebraic).
2. **Summing semi-additive measures over Time:** Summing daily `Headcount` across 30 days gives 30$\times$ the actual headcount!
3. **Confusing Star vs. Snowflake:** Star = **denormalized** dimension tables (1 hop from fact); Snowflake = **normalized** dimension tables (multiple hops).

---

## Quick Reference Guides

### 1. Relational Algebra Operator Reference

| Operator | Symbol | Type | Purpose |
| :--- | :--- | :--- | :--- |
| **Selection** | $\sigma_{p}(R)$ | Basic (Unary) | Filters rows satisfying predicate $p$ |
| **Projection** | $\pi_{A_1,\dots,A_k}(R)$ | Basic (Unary) | Keeps specified columns & removes duplicates |
| **Rename** | $\rho_{X}(R)$ | Basic (Unary) | Renames relation (and optionally attributes) |
| **Union** | $R \cup S$ | Basic (Binary) | Tuples in $R$ or $S$ (union-compatible) |
| **Set Difference** | $R - S$ | Basic (Binary) | Tuples in $R$ but not $S$ (union-compatible) |
| **Cartesian Product** | $R \times S$ | Basic (Binary) | All pairs of tuples from $R$ and $S$ |
| **Intersection** | $R \cap S$ | Derived | Tuples in both $R$ and $S$: $R - (R - S)$ |
| **Theta Join** | $R \bowtie_{\theta} S$ | Derived | $\sigma_{\theta}(R \times S)$ |
| **Natural Join** | $R \bowtie S$ | Derived | Equijoin on all common attributes, duplicate columns dropped |
| **Division** | $R \div S$ | Derived | "For all" queries: $\pi_A(R) - \pi_A((\pi_A(R) \times S) - R)$ |

### 2. SQL Syntax Reference

| Command / Clause | Purpose | Example |
| :--- | :--- | :--- |
| `CREATE TABLE` | Define table & constraints | `CREATE TABLE T (id INT PRIMARY KEY, name VARCHAR(50));` |
| `ALTER TABLE` | Modify table schema | `ALTER TABLE T ADD age INT;` |
| `DROP TABLE` | Delete table & schema | `DROP TABLE T;` |
| `INSERT INTO` | Add rows | `INSERT INTO T VALUES (1, 'Aarav');` |
| `UPDATE ... SET` | Modify rows | `UPDATE T SET age = 20 WHERE id = 1;` |
| `DELETE FROM` | Remove rows | `DELETE FROM T WHERE id = 1;` |
| `SELECT ... FROM` | Query data | `SELECT DISTINCT name FROM T WHERE age > 18;` |
| `GROUP BY ... HAVING` | Aggregate & filter groups | `SELECT dept, AVG(gpa) FROM S GROUP BY dept HAVING AVG(gpa) > 8;` |
| `INNER / LEFT JOIN` | Combine tables | `SELECT * FROM S LEFT JOIN E ON S.sid = E.sid;` |
| `EXISTS / NOT EXISTS` | Correlated existence check | `SELECT * FROM S WHERE NOT EXISTS (SELECT 1 FROM E WHERE E.sid = S.sid);` |
| `CREATE VIEW` | Save virtual table | `CREATE VIEW TopS AS SELECT * FROM S WHERE gpa > 9;` |
| `COMMIT / ROLLBACK` | Finalize or undo transaction | `BEGIN; UPDATE ...; COMMIT;` |

### 3. Normal Forms Comparison Table

| Normal Form | Formal Condition | Eliminates | Lossless Join Possible? | Dependency Preservation Always Possible? |
| :--- | :--- | :--- | :--- | :--- |
| **1NF** | All attribute values are atomic | Multi-valued & composite attributes | Yes | Yes |
| **2NF** | 1NF + no partial dependency of non-prime on CK | Partial dependencies | Yes | Yes |
| **3NF** | 2NF + $\forall$ non-trivial $X \to A$: $X$ is SK **or** $A$ is prime | Transitive dependencies | **Yes (Always)** | **Yes (Always)** |
| **BCNF** | $\forall$ non-trivial $X \to A$: $X$ is a Superkey | All FD-based redundancy | **Yes (Always)** | **No (Not always)** |

---

## Practice Exercises and 65 Original GATE-Style Questions

> **Note:** All questions below are **original GATE-style practice questions** designed to mirror GATE DA difficulty and patterns. Complete step-by-step solutions are in the next section—try solving them before checking!

### Part A: Query-Writing & SQL Output-Prediction Exercises (Questions 1–10)

Use the **Apex University** tables (`Student(SID, Name, DeptID, GPA)`, `Department(DeptID, DeptName, Budget)`, `Enrolled(SID, CID, Grade)`) from Topic 6:

- **Q1 (Query Writing - SQL):** Write an SQL query to find the `Name` of all students who are enrolled in `'CS101'` and have `GPA > 8.5`.
- **Q2 (Query Writing - SQL):** Write an SQL query to list each `DeptID` (excluding `NULL`) and the number of students in that department, only for departments having at least 2 students.
- **Q3 (Query Writing - SQL):** Write an SQL query using `LEFT JOIN` to find the `Name` of students who are **not** enrolled in any course.
- **Q4 (Query Writing - RA):** Write a Relational Algebra expression to find the `Name` of students in `'DS'` who got grade `'A'` in some course.
- **Q5 (Query Writing - TRC):** Write a Tuple Relational Calculus query to find the `SID` and `Name` of students whose `GPA` is strictly greater than `9.0`.
- **Q6 (Output Prediction - SQL):** What is the output of:
  ```sql
  SELECT COUNT(*), COUNT(DeptID), AVG(GPA) FROM Student WHERE SID > 103;
  ```
  *(Given `Student` has `(104, 'Meera', 'CS', 8.5)` and `(105, 'Rohan', NULL, 7.5)` for `SID > 103`.)*
- **Q7 (Output Prediction - SQL `NULL` Trap):** What is the output of:
  ```sql
  SELECT Name FROM Student WHERE DeptID NOT IN (SELECT DeptID FROM Student WHERE SID = 105);
  ```
- **Q8 (Output Prediction - SQL `GROUP BY`):** What is the output of:
  ```sql
  SELECT Grade, COUNT(*) FROM Enrolled GROUP BY Grade ORDER BY Grade ASC;
  ```
- **Q9 (Output Prediction - SQL Self-Join):** Given `Student` rows `(101, 'Aarav', 'DS', 8.9)`, `(102, 'Diya', 'CS', 9.2)`, `(103, 'Kabir', 'DS', 7.8)`, `(104, 'Meera', 'CS', 8.5)`, `(105, 'Rohan', NULL, 7.5)`, how many rows does this query return?
  ```sql
  SELECT S1.Name, S2.Name FROM Student S1 JOIN Student S2 ON S1.DeptID = S2.DeptID AND S1.SID < S2.SID;
  ```
- **Q10 (Output Prediction - SQL Set Operation):** What is the output of:
  ```sql
  SELECT SID FROM Student WHERE DeptID = 'CS'
  EXCEPT
  SELECT SID FROM Enrolled WHERE Grade = 'A';
  ```

---

### Part B: 55 Original GATE-Style MCQs, MSQs, and NATs (Questions 11–65)

*(Question types: **MCQ** = Single Choice, **MSQ** = Multiple Select, **NAT** = Numerical Answer Type)*

#### Level 1: Basic Understanding (Q11–Q25)
- **Q11 (MCQ):** Which level of the ANSI/SPARC three-schema architecture describes how records are physically stored in disk blocks and indexed?
  (A) External Level (B) Conceptual Level (C) Internal Level (D) View Level
- **Q12 (MCQ):** Adding a new column `Phone` to an existing `Student` table without breaking existing user views demonstrates:
  (A) Physical Data Independence (B) Logical Data Independence (C) Referential Integrity (D) Atomicity
- **Q13 (MCQ):** In an ER diagram, a weak entity set is always connected to its identifying strong entity set with:
  (A) Partial participation (B) Total participation (C) Many-to-many cardinality (D) A derived attribute
- **Q14 (MCQ):** A multi-valued attribute of a strong entity in an ER diagram is converted into:
  (A) Multiple columns in the same table (B) A separate table with the entity's PK and the attribute (C) A derived attribute (D) A `NULL` column
- **Q15 (MCQ):** Which integrity constraint states that no attribute of a Primary Key can contain a `NULL` value?
  (A) Domain Constraint (B) Referential Integrity (C) Entity Integrity (D) Key Constraint
- **Q16 (NAT):** A relation `Student` has 6 attributes and 150 rows. What is the **degree** of this relation?
- **Q17 (MCQ):** Which Relational Algebra operator automatically eliminates duplicate rows from its output?
  (A) Selection ($\sigma$) (B) Projection ($\pi$) (C) Cartesian Product ($\times$) (D) Rename ($\rho$)
- **Q18 (MCQ):** In SQL, which clause is used to filter **groups** created by `GROUP BY`?
  (A) `WHERE` (B) `HAVING` (C) `ORDER BY` (D) `DISTINCT`
- **Q19 (MCQ):** Which SQL command removes all rows from a table while keeping the table schema intact?
  (A) `DROP TABLE` (B) `ALTER TABLE` (C) `DELETE FROM` (D) `REMOVE TABLE`
- **Q20 (MCQ):** A relation $R$ is automatically in 2NF if it is in 1NF and:
  (A) Has no foreign keys (B) Every candidate key has only a single attribute (C) Has at least two candidate keys (D) Has no `NULL` values
- **Q21 (MCQ):** Which file organization gives $O(1)$ average lookup for exact-match equality queries (`SID = 101`) but performs poorly on range queries (`GPA BETWEEN 8 AND 9`)?
  (A) Sequential file (B) Heap file (C) Hash-based organization (D) B+ tree
- **Q22 (MCQ):** Which SQL data type is best suited for storing exact monetary amounts like `1999.95` without binary rounding errors?
  (A) `FLOAT` (B) `DOUBLE` (C) `DECIMAL(10, 2)` (D) `VARCHAR(10)`
- **Q23 (MCQ):** Which property of a Data Warehouse means that once data is loaded into it, it is not updated or deleted row-by-row?
  (A) Subject-Oriented (B) Integrated (C) Time-Variant (D) Non-Volatile
- **Q24 (MCQ):** In a Data Warehouse, which schema has normalized dimension tables?
  (A) Star Schema (B) Snowflake Schema (C) Fact Constellation (D) Flat Schema
- **Q25 (MCQ):** Which OLAP operation fixes one dimension to a single value (e.g., `Year = 2026`), reducing the cube's dimensionality by 1?
  (A) Roll-up (B) Drill-down (C) Slice (D) Pivot

#### Level 2: Application (Q26–Q40)
- **Q26 (NAT):** An ER diagram has 3 strong entities $E_1, E_2, E_3$, one weak entity $W$ owned by $E_1$, one $1:N$ relationship between $E_1$ and $E_2$ (with total participation of $E_2$), and one $M:N$ relationship between $E_2$ and $E_3$. What is the **minimum** number of relational tables required?
- **Q27 (NAT):** Relation $R(A, B, C, D)$ has only one candidate key $\{A, B\}$. How many **superkeys** does $R$ have?
- **Q28 (NAT):** Relation $R$ has 8 tuples and relation $S$ has 5 tuples. How many tuples are in $R \times S$?
- **Q29 (MCQ):** Which TRC expression finds names of students in `S(SID, Name, Dept)` who are **not** enrolled in `E(SID, CID)`?
  (A) $\{t[\text{Name}] \mid t \in S \land \exists e \in E\,(e[\text{SID}] \neq t[\text{SID}])\}$
  (B) $\{t[\text{Name}] \mid t \in S \land \neg \exists e \in E\,(e[\text{SID}] = t[\text{SID}])\}$
  (C) $\{t[\text{Name}] \mid \neg(t \in S) \land \exists e \in E\,(e[\text{SID}] = t[\text{SID}])\}$
  (D) $\{t[\text{Name}] \mid t \in S \land \forall e \in E\,(e[\text{SID}] = t[\text{SID}])\}$
- **Q30 (MCQ):** In SQL three-valued logic, what does `(5 > 3) OR (NULL = 10)` evaluate to?
  (A) `TRUE` (B) `FALSE` (C) `UNKNOWN` (D) Syntax Error
- **Q31 (MCQ):** Which ACID property ensures that a transaction is "all or nothing"?
  (A) Atomicity (B) Consistency (C) Isolation (D) Durability
- **Q32 (NAT):** Given $R(A, B, C, D)$ with FDs $A \to B$, $B \to C$, $C \to D$. How many candidate keys does $R$ have?
- **Q33 (MCQ):** Given $R(A, B, C, D)$ with candidate key $\{A\}$ and FDs $A \to B$, $B \to C$, $C \to D$. What is the **highest** normal form $R$ satisfies?
  (A) 1NF (B) 2NF (C) 3NF (D) BCNF
- **Q34 (MCQ):** A **sparse index** can be built on a data file if and only if:
  (A) The data file is stored as a heap file (B) The data file is physically sorted on the search key (C) The search key has no duplicates (D) The index is a hash index
- **Q35 (NAT):** Using Min-Max normalization to $[0, 1]$, what is the normalized value of $v = 25$ in a dataset with $\min = 10$ and $\max = 60$?
- **Q36 (NAT):** Given values $\{2, 4, 6, 8, 10\}$ (population $\mu = 6, \sigma = \sqrt{8} \approx 2.828$), what is the Z-score of $v = 10$ (rounded to 2 decimal places)?
- **Q37 (MCQ):** A dataset has 12 sorted values: `1, 3, 5, 7, 9, 11, 13, 15, 17, 19, 21, 23`. If we use **equal-frequency binning** with $k = 4$ bins, how many values are in each bin?
  (A) 2 (B) 3 (C) 4 (D) 6
- **Q38 (MCQ):** Which sampling method divides the population into subgroups (e.g., departments) and samples proportionally from **every** subgroup?
  (A) Simple Random Sampling (B) Cluster Sampling (C) Stratified Sampling (D) Systematic Sampling
- **Q39 (MCQ):** In a Bank Data Warehouse, `AccountBalance` (recorded daily) is best classified as:
  (A) Additive (B) Semi-Additive (C) Non-Additive (D) Holistic
- **Q40 (MCQ):** Which aggregate measure is **holistic**?
  (A) `SUM()` (B) `AVG()` (C) `MAX()` (D) `MEDIAN()`

#### Level 3: GATE-Level (Q41–Q55)
- **Q41 (NAT):** Relation $R(A, B, C, D, E)$ has candidate keys $\{A\}$ and $\{D, E\}$. What is the total number of **superkeys** of $R$?
- **Q42 (NAT):** Relation $R(A, B)$ has 20 tuples and $S(B, C)$ has 10 tuples. $B$ is the Primary Key of $S$ and a `NOT NULL` Foreign Key in $R$ referencing $S(B)$. How many tuples are in $R \bowtie S$?
- **Q43 (NAT):** In Q42, what is the **maximum** possible number of tuples in $R \bowtie S$ if $B$ is *neither* a key of $R$ nor a key of $S$ (no constraints)?
- **Q44 (MSQ):** Which of the following Relational Algebra identities are **ALWAYS** true for arbitrary relations $R, S$ with compatible schemas?
  (A) $\sigma_{p_1 \land p_2}(R) \equiv \sigma_{p_1}(\sigma_{p_2}(R))$
  (B) $\pi_A(R \cup S) \equiv \pi_A(R) \cup \pi_A(S)$
  (C) $\pi_A(R - S) \equiv \pi_A(R) - \pi_A(S)$
  (D) $R \cap S \equiv R - (R - S)$
- **Q45 (MCQ):** Consider $R(A, B)$ and $S(B)$. Which Relational Algebra expression computes $R \div S$?
  (A) $\pi_A(R) - \pi_A((\pi_A(R) \times S) - R)$
  (B) $\pi_A(R) - \pi_A(R - (\pi_A(R) \times S))$
  (C) $\pi_A(R \times S) - \pi_A(R)$
  (D) $\pi_A(R \bowtie S)$
- **Q46 (MCQ):** Which of the following TRC expressions is **UNSAFE**?
  (A) $\{t \mid t \in R \land t[A] = 5\}$
  (B) $\{t \mid t \in R \lor t \in S\}$
  (C) $\{t \mid \neg(t \in R)\}$
  (D) $\{t \mid t \in R \land \exists s \in S\,(t[A] = s[A])\}$
- **Q47 (MCQ):** A table `T(x)` has 4 rows: `1, 2, 3, NULL`. What does `SELECT COUNT(*) FROM T WHERE x <> 2;` return?
  (A) 1 (B) 2 (C) 3 (D) 4
- **Q48 (NAT):** Consider $R(A, B, C, D)$ with FDs $AB \to C$, $C \to D$, $D \to A$. How many **candidate keys** does $R$ have?
- **Q49 (MCQ):** In Q48 ($R(A, B, C, D)$ with $AB \to C, C \to D, D \to A$), what is the **highest** normal form of $R$?
  (A) 1NF (B) 2NF (C) 3NF (D) BCNF
- **Q50 (MCQ):** Relation $R(A, B, C, D)$ with FDs $A \to B$, $B \to C$, $C \to D$ is decomposed into $R_1(A, B, C)$ and $R_2(C, D)$. Which statement is true?
  (A) Lossless and Dependency-Preserving
  (B) Lossless but NOT Dependency-Preserving
  (C) Lossy and Dependency-Preserving
  (D) Lossy and NOT Dependency-Preserving
- **Q51 (NAT):** A B+ tree has block size $B = 512$ bytes, search key $K = 8$ bytes, block pointer $P_{\text{block}} = 4$ bytes, and record pointer $P_{\text{rec}} = 6$ bytes. What is the maximum number of **keys** in an **internal** node?
- **Q52 (NAT):** For the same B+ tree in Q51 ($B = 512, K = 8, P_{\text{block}} = 4, P_{\text{rec}} = 6$), what is the maximum number of `(key, record_pointer)` pairs in a **leaf** node?
- **Q53 (MCQ):** A sorted data file has $10{,}000$ records, with $20$ records per disk block ($500$ data blocks). A sparse primary index has $50$ entries per index block. How many **total disk block reads** are needed in the worst case to find a record using binary search on the single-level sparse index?
  (A) 4 (B) 5 (C) 9 (D) 10
- **Q54 (MCQ):** Which compression technique encodes `AAAAABBBCC` as `(A,5)(B,3)(C,2)`?
  (A) Delta encoding (B) Dictionary encoding (C) Run-Length Encoding (D) Lossy compression
- **Q55 (MCQ):** Climbing from `City` to `State` to `Country` in a Data Cube is an example of:
  (A) Drill-down (B) Roll-up (C) Slice (D) Dice

#### Level 4: Challenging Problems (Q56–Q65)
- **Q56 (NAT):** Consider an ER diagram with entities `Emp(EID, Name)` and `Proj(PID, Title)` in an $M:N$ relationship `Works_On(Hours)`, plus a $1:1$ relationship `Manages` between `Emp` and `Dept(DID, DName)` where `Dept` has total participation. What is the **minimum** number of tables, and what is the **Primary Key** of the table representing `Works_On`? (Enter the minimum number of tables.)
- **Q57 (MCQ):** Which SQL query is equivalent to the Relational Algebra division $\pi_{A,B}(R) \div \pi_B(S)$ (assuming $S$ is non-empty)?
  (A) `SELECT DISTINCT R1.A FROM R R1 WHERE NOT EXISTS (SELECT * FROM S WHERE NOT EXISTS (SELECT * FROM R R2 WHERE R2.A = R1.A AND R2.B = S.B));`
  (B) `SELECT DISTINCT R1.A FROM R R1 WHERE EXISTS (SELECT * FROM S WHERE R1.B = S.B);`
  (C) `SELECT R.A FROM R JOIN S ON R.B = S.B;`
  (D) `SELECT R.A FROM R WHERE R.B IN (SELECT B FROM S);`
- **Q58 (NAT):** Relation `R(A, B)` has tuples `{(1, 2), (1, 3), (2, 2)}` and `S(A, B)` has `{(1, 2), (2, 4)}`. How many tuples are in $\pi_A(R) - \pi_A(S)$?
- **Q59 (NAT):** A table `Scores(ID, Dept, Val)` has rows `(1, 'CS', 10), (2, 'CS', 20), (3, 'DS', NULL), (4, 'DS', 30)`. What does the following query return?
  ```sql
  SELECT SUM(Val) / COUNT(*) FROM Scores;
  ```
- **Q60 (MCQ):** Relation $R(A, B, C, D)$ has FDs $A \to B$, $B \to C$, $C \to A$. Which decomposition into BCNF is **lossless**?
  (A) $R_1(A, B), R_2(C, D)$ (B) $R_1(A, B), R_2(B, C), R_3(A, D)$ (C) $R_1(A, D), R_2(B, C)$ (D) $R_1(A, B, C), R_2(D)$
- **Q61 (NAT):** A relation $R(A, B, C, D)$ has FDs $AB \to C$ and $C \to D$. If $R$ is decomposed into $R_1(A, B, C)$ and $R_2(C, D)$, how many of the following properties hold? (i) Lossless join, (ii) Dependency preserving, (iii) Both $R_1$ and $R_2$ are in BCNF.
- **Q62 (NAT):** A 3-level B+ tree has root fan-out $p_{\text{root}} = 10$ (10 children), internal node fan-out $p = 50$ (50 children each), and each leaf holds $40$ records. What is the **maximum** number of records this 3-level B+ tree can index?
- **Q63 (NAT):** In a B+ tree of order $p = 4$ (max 3 keys per node), keys `10, 20, 30, 40` are inserted into an initially empty tree in that exact order. How many **total nodes** (root + leaves) exist after inserting `40`?
- **Q64 (MCQ):** Suppose a Star Schema has `Fact_Sales(TimeKey, StoreKey, ProdKey, Revenue)` with 10 million rows, and `Dim_Time` has 1,000 rows, `Dim_Store` has 500 rows, `Dim_Prod` has 2,000 rows. A query computes total revenue per `ProdKey` for `Year = 2026`. Which table(s) must be joined?
  (A) Only `Fact_Sales` and `Dim_Time` (B) `Fact_Sales`, `Dim_Time`, and `Dim_Store` (C) All 4 tables (D) Only `Dim_Time` and `Dim_Prod`
- **Q65 (MSQ):** Which of the following statements about Data Warehousing and OLAP are **TRUE**?
  (A) `AVG()` is an algebraic measure.
  (B) `COUNT(DISTINCT)` is a distributive measure.
  (C) Star schema queries generally require fewer joins than Snowflake schema queries.
  (D) A Fact Constellation schema allows multiple fact tables to share dimension tables.

---

## Complete Answer Key and Step-by-Step Solutions

### Part A: Query-Writing & Output-Prediction Solutions (Q1–Q10)

- **Q1:**
  ```sql
  SELECT S.Name
  FROM Student S
  JOIN Enrolled E ON S.SID = E.SID
  WHERE E.CID = 'CS101' AND S.GPA > 8.5;
  ```
- **Q2:**
  ```sql
  SELECT DeptID, COUNT(*) AS StudentCount
  FROM Student
  WHERE DeptID IS NOT NULL
  GROUP BY DeptID
  HAVING COUNT(*) >= 2;
  ```
- **Q3:**
  ```sql
  SELECT S.Name
  FROM Student S
  LEFT JOIN Enrolled E ON S.SID = E.SID
  WHERE E.SID IS NULL;
  ```
- **Q4:**
  $$\pi_{\text{Name}}\big(\sigma_{\text{DeptID}='DS' \land \text{Grade}='A'}(S \bowtie E)\big)$$
- **Q5:**
  $$\{t[\text{SID}, \text{Name}] \mid t \in \text{Student} \land t[\text{GPA}] > 9.0\}$$
- **Q6:** **`2 | 1 | 8.0`**
  *Explanation:* Rows with `SID > 103` are `(104, 'Meera', 'CS', 8.5)` and `(105, 'Rohan', NULL, 7.5)`. `COUNT(*)` counts both rows (`2`); `COUNT(DeptID)` ignores `NULL` (`1`); `AVG(GPA) = (8.5 + 7.5) / 2 = 8.0`.
- **Q7:** **0 rows (empty result).**
  *Explanation:* `SELECT DeptID FROM Student WHERE SID = 105` returns `(NULL)`. In SQL, `DeptID NOT IN (NULL)` evaluates to `DeptID <> NULL`, which is `UNKNOWN` for every row. `WHERE` drops all `UNKNOWN` rows.
- **Q8:**
  | Grade | COUNT(*) |
  | :--- | :--- |
  | `'A'` | `2` |
  | `'B'` | `1` |
  | `'C'` | `1` |
- **Q9:** **2 rows**: `('Aarav', 'Kabir')` and `('Diya', 'Meera')`.
  *Explanation:* `DS` has `(101, 103)` with $101 < 103$ (1 pair); `CS` has `(102, 104)` with $102 < 104$ (1 pair); Rohan's `NULL` never equals `NULL`.
- **Q10:** **`104`** (Meera).
  *Explanation:* `CS` students are `{102, 104}`. Students with `Grade = 'A'` are `{101, 102}`. Set difference `{102, 104} - {101, 102} = {104}`.

---

### Part B: Level 1 Solutions (Q11–Q25)

- **Q11: (C) Internal Level.** Physical storage, file organization, and indexes live at the Internal Level.
- **Q12: (B) Logical Data Independence.** Changing the conceptual schema (adding a column) without breaking external views is logical data independence.
- **Q13: (B) Total participation.** A weak entity cannot exist without its owner strong entity.
- **Q14: (B)** Multi-valued attributes always require a separate table with `(Owner_PK, Attribute)`.
- **Q15: (C) Entity Integrity.** States that no Primary Key attribute may be `NULL`.
- **Q16: `6`.** Degree = number of attributes (columns); Cardinality = number of rows (150).
- **Q17: (B) Projection ($\pi$).** Always eliminates duplicate tuples.
- **Q18: (B) `HAVING`.** `WHERE` filters rows before grouping; `HAVING` filters groups after aggregation.
- **Q19: (C) `DELETE FROM`.** `DROP TABLE` deletes the schema too.
- **Q20: (B)** If every candidate key has size 1, no proper subset of a CK can exist, so partial dependencies are impossible.
- **Q21: (C) Hash-based organization.** $O(1)$ equality search, terrible range search.
- **Q22: (C) `DECIMAL(10, 2)`.** Exact fixed-point arithmetic avoids binary floating-point rounding errors.
- **Q23: (D) Non-Volatile.** Data in a warehouse is read-only after loading.
- **Q24: (B) Snowflake Schema.** Normalizes dimension tables into sub-dimensions.
- **Q25: (C) Slice.** Fixes one dimension to a single value.

---

### Part B: Level 2 Solutions (Q26–Q40)

- **Q26: `5`.** 3 strong entities (`3`) + 1 weak entity (`1`) + $1:N$ relationship (`0`, merged into $E_2$) + $M:N$ relationship (`1`) $= 5$ tables.
- **Q27: `4`.** $n = 4$ attributes, candidate key size $k = 2$. Remaining $4 - 2 = 2$ attributes can be included/excluded in $2^2 = 4$ ways.
- **Q28: `40`.** $|R \times S| = |R| \cdot |S| = 8 \times 5 = 40$.
- **Q29: (B).** $\neg \exists e \in E\,(e[\text{SID}] = t[\text{SID}])$ means no enrollment exists for student $t$.
- **Q30: (A) `TRUE`.** `5 > 3` is `TRUE`; `NULL = 10` is `UNKNOWN`; `TRUE OR UNKNOWN` is `TRUE`.
- **Q31: (A) Atomicity.** All operations succeed or all are rolled back.
- **Q32: `1`.** $A$ never appears on the RHS (L-only), and $A^+ = \{A, B, C, D\}$. Thus `{A}` is the unique candidate key.
- **Q33: (B) 2NF.** Single-attribute CK `{A}` $\implies$ 2NF. However, `B -> C` has non-superkey `B` and non-prime `C`, violating 3NF.
- **Q34: (B).** A sparse index stores one anchor entry per block, which only works if the data file is sorted on that key.
- **Q35: `0.3`.** $v' = \frac{25 - 10}{60 - 10} = \frac{15}{50} = 0.3$.
- **Q36: `1.41`.** $z = \frac{10 - 6}{\sqrt{8}} = \frac{4}{2.8284} \approx 1.41$.
- **Q37: (B) `3`.** Equal-frequency binning puts $N / k = 12 / 4 = 3$ values in each bin.
- **Q38: (C) Stratified Sampling.** Samples proportionally from every stratum.
- **Q39: (B) Semi-Additive.** Can be summed across branches/customers, but not across time.
- **Q40: (D) `MEDIAN()`.** Cannot be computed from fixed-size partition summaries; `SUM`, `MAX` are distributive, `AVG` is algebraic.

---

### Part B: Level 3 Solutions (Q41–Q55)

- **Q41: `20`.** Superkeys containing $\{A\}$: $2^{5-1} = 16$. Superkeys containing $\{D, E\}$: $2^{5-2} = 8$. Superkeys containing $\{A, D, E\}$: $2^{5-3} = 4$. By Inclusion-Exclusion: $16 + 8 - 4 = 20$.
- **Q42: `20`.** Every tuple in $R$ has a non-null FK $B$ matching exactly one PK tuple in $S$, so $|R \bowtie S| = |R| = 20$.
- **Q43: `200`.** If all 20 tuples in $R$ and all 10 tuples in $S$ share the exact same $B$ value, every pair matches: $20 \times 10 = 200$.
- **Q44: (A), (B), (D).** (C) is false because projection does *not* distribute over set difference.
- **Q45: (A).** Standard derivation of division $R \div S$.
- **Q46: (C).** $\{t \mid \neg(t \in R)\}$ returns infinitely many tuples not in $R$.
- **Q47: (B) `2`.** `1 <> 2` is `TRUE`; `2 <> 2` is `FALSE`; `3 <> 2` is `TRUE`; `NULL <> 2` is `UNKNOWN` (dropped). Only `1` and `3` pass.
- **Q48: `3`.** $B$ never appears on any RHS, so every CK contains $B$. Check pairs with $B$:
  - $(AB)^+ = ABCD$ (CK)
  - $(BC)^+ = BCDA$ (CK)
  - $(BD)^+ = BDAC$ (CK)
  - $B^+ = B$ (not SK). Thus 3 candidate keys: `{AB, BC, BD}`.
- **Q49: (C) 3NF.** All attributes $A, B, C, D$ are prime! Every FD's RHS is prime, so 3NF holds. `C -> D` has non-superkey LHS `C`, so BCNF fails.
- **Q50: (A) Lossless and Dependency-Preserving.** $R_1 \cap R_2 = \{C\}$, and $C^+ = CD \supseteq R_2$ (lossless). $A \to B, B \to C$ are in $R_1$; $C \to D$ is in $R_2$ (dependency-preserving).
- **Q51: `42`.** Internal node: $p \cdot 4 + (p - 1) \cdot 8 \le 512 \implies 12p - 8 \le 512 \implies 12p \le 520 \implies p = 43$ pointers. Max keys $= p - 1 = 42$.
- **Q52: `36`.** Leaf node: $p_{\text{leaf}} \cdot (8 + 6) + 4 \le 512 \implies 14 p_{\text{leaf}} \le 508 \implies p_{\text{leaf}} = 36$.
- **Q53: (B) `5`.** $500$ data blocks $\implies 500$ sparse index entries $\implies 500 / 50 = 10$ index blocks. Worst-case binary search on 10 index blocks takes $\lfloor \log_2 10 \rfloor + 1 = 4$ reads, plus $1$ data block read $= 5$ total reads.
- **Q54: (C) Run-Length Encoding.**
- **Q55: (B) Roll-up.** Climbing up a concept hierarchy (`City` $\to$ `State` $\to$ `Country`).

---

### Part B: Level 4 Solutions (Q56–Q65)

- **Q56: `4`.** `Emp(EID, Name)`, `Proj(PID, Title)`, `Works_On(EID, PID, Hours)` (PK `(EID, PID)`), and `Dept(DID, DName, ManagerEID)` (absorbs $1:1$ `Manages` since `Dept` has total participation).
- **Q57: (A).** Double `NOT EXISTS`: find `R1.A` such that there is no `S` row for which `R1.A` lacks a matching `(R1.A, S.B)` pair in `R`.
- **Q58: `0`.** $\pi_A(R) = \{1, 2\}$ and $\pi_A(S) = \{1, 2\}$. $\{1, 2\} - \{1, 2\} = \emptyset$ (0 tuples).
- **Q59: `15`.** `SUM(Val)` ignores `NULL`: $10 + 20 + 30 = 60$. `COUNT(*)` counts all 4 rows (`4`). $60 / 4 = 15$.
- **Q60: (B).** In $R_1(A, B), R_2(B, C), R_3(A, D)$: $R_1 \cap R_2 = B \to C$ (superkey of $R_2$), so $R_{12} = (A, B, C)$ is lossless. Then $R_{12} \cap R_3 = A$, and $A^+ = ABC \supseteq R_{12}$, so joining with $R_3$ is also lossless! ((D) has $R_1 \cap R_2 = \emptyset$, which is lossy!)
- **Q61: `3` (all 3 hold).** (i) $R_1 \cap R_2 = C \to D$ ($R_2$), lossless. (ii) $AB \to C$ in $R_1$, $C \to D$ in $R_2$, dependency-preserving. (iii) $R_1$ has CK $AB$ ($AB \to C$ is BCNF); $R_2$ has CK $C$ ($C \to D$ is BCNF).
- **Q62: `20000`.** Max leaves $= 10 \times 50 = 500$ leaves. Max records $= 500 \times 40 = 20{,}000$.
- **Q63: `3`.** Insert `10, 20, 30` into 1 leaf `[10, 20, 30]`. Inserting `40` overflows to `[10, 20, 30, 40]`, which splits into `[10, 20]` and `[30, 40]` and copies `30` up into a new root `[30]`. Total nodes = 1 root + 2 leaves = `3`.
- **Q64: (A) Only `Fact_Sales` and `Dim_Time`.** `ProdKey` is already in `Fact_Sales` (no `Dim_Prod` attributes needed), and `Year = 2026` only needs `Dim_Time`.
- **Q65: (A), (C), (D).** `COUNT(DISTINCT)` is holistic (not distributive), so (B) is false.

---

## References

1. **GATE Data Science and Artificial Intelligence (DA) Official Syllabus:** [https://gate2025.iitr.ac.in/doc/2025/Syllabi/DA_2025_Syllabus.pdf](https://gate2025.iitr.ac.in/doc/2025/Syllabi/DA_2025_Syllabus.pdf)
2. **Database System Concepts** (7th Edition) — Abraham Silberschatz, Henry F. Korth, and S. Sudarshan (McGraw-Hill). [https://www.db-book.com/](https://www.db-book.com/)
3. **Fundamentals of Database Systems** (7th Edition) — Ramez Elmasri and Shamkant B. Navathe (Pearson).
4. **Database Management Systems** (3rd Edition) — Raghu Ramakrishnan and Johannes Gehrke (McGraw-Hill).
5. **Data Mining: Concepts and Techniques** (3rd Edition) — Jiawei Han, Micheline Kamber, and Jian Pei (Morgan Kaufmann) — *for Data Transformation, Discretization, and Data Warehousing / OLAP*.
6. **PostgreSQL Official Documentation (SQL, Data Types, Indexes, Transactions):** [https://www.postgresql.org/docs/current/](https://www.postgresql.org/docs/current/)
