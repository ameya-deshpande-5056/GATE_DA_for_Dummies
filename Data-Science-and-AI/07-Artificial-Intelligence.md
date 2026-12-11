# Artificial Intelligence — GATE DA Complete Beginner's Guide

> **Exam Target:** GATE Data Science and Artificial Intelligence (DA) 2027  
> **Prerequisites:** Basic discrete mathematics (sets, graphs, trees), elementary probability, and basic programming intuition (stacks, queues, recursion). Every prerequisite needed for a topic is explained briefly where it is used.

---

## Table of Contents

1. [Introduction to Artificial Intelligence](#1-introduction-to-artificial-intelligence)
2. [Uninformed Search](#2-uninformed-search)
3. [Informed Search](#3-informed-search)
4. [Adversarial Search](#4-adversarial-search)
5. [Propositional Logic](#5-propositional-logic)
6. [Predicate Logic (First-Order Logic)](#6-predicate-logic-first-order-logic)
7. [Reasoning Under Uncertainty](#7-reasoning-under-uncertainty)
8. [Exact Inference Through Variable Elimination](#8-exact-inference-through-variable-elimination)
9. [Approximate Inference Through Sampling](#9-approximate-inference-through-sampling)
10. [GATE-Style Practice Questions (65 Questions)](#10-gate-style-practice-questions-65-questions)
11. [Detailed Solutions](#11-detailed-solutions)
12. [References](#12-references)

---

## Official Syllabus Scope vs. Supporting Material

The official GATE DA syllabus for **Artificial Intelligence** covers:
- **Search:** Informed, uninformed, adversarial.
- **Logic:** Propositional, predicate.
- **Reasoning under uncertainty:** Conditional independence representation, exact inference through variable elimination, and approximate inference through sampling.

Throughout this chapter, any brief background on intelligent agents, PEAS, or elementary probability rules is clearly included as **supporting prerequisite knowledge** so that an absolute beginner can follow every derivation from first principles.

---

## 1. Introduction to Artificial Intelligence

### A. Introduction

Suppose you open a maps application on your phone and ask for the shortest route from your home to an exam center. Within a second, the app considers thousands of roads, intersections, one-way streets, and traffic conditions, and hands you a step-by-step route. Or suppose a chess program evaluates millions of board positions to choose a winning move, or a medical diagnosis system estimates the probability of a disease given a patient's symptoms.

All of these systems are examples of **Artificial Intelligence (AI)**: the study and design of computational systems that can perceive their environment, reason about what they observe, and take actions to achieve goals.

**Why do we need formal problem-solving in AI?**  
In everyday life, humans rely on intuition to solve puzzles or navigate cities. Computers, however, do not have intuition; they need an exact mathematical model of the world and a systematic procedure to explore possibilities. In GATE DA, the first major pillar of AI is **problem-solving by search**—turning a real-world task into a clean graph or tree of states and systematically finding a path from where we start to where we want to be.

### B. Prerequisites

Before diving into AI search, you only need to know two basic ideas from data structures:
- A **graph** consists of **nodes** (also called vertices) connected by **edges**. If edges have arrows (one-way connections), it is a **directed graph**.
- A **tree** is a special graph with a single starting node called the **root**, where every node (except the root) has exactly one parent and there are no cycles (loops).

### C. Intuitive Explanation: The Maze Analogy

Imagine you are placed inside a maze with a blindfold. You only know:
1. Where you are standing right now (**initial state**).
2. Which directions are open around you—North, South, East, or West (**actions**).
3. That taking a step in an open direction moves you to a new spot (**transition**).
4. What the exit looks like so you can recognize it if you reach it (**goal state**).

To escape the maze, you cannot teleport to the exit. You must try moves step by step, remember which intersections you have already visited so you do not walk in circles, and keep track of how many steps you have taken (**path cost**). This exact process is what an AI **search algorithm** does.

### D. Formal Explanation: Intelligent Agents and Search Problems

#### Intelligent Agents (Supporting Context)
An **agent** is anything that can perceive its **environment** through **sensors** and act upon that environment through **actuators**.
- A **percept** is the agent's sensory input at any given instant.
- An **agent function** maps any sequence of percepts to an action.
- A **rational agent** is one that chooses actions expected to maximize its **performance measure**, given what it has perceived so far and its built-in knowledge.

```
         +-----------------------------+
         |         Environment         |
         +-----------------------------+
            |                       ^
   Percepts |                       | Actions
            v                       |
         +-----------------------------+
         |  Sensors   -->   Actuators  |
         |        Intelligent          |
         |           Agent             |
         +-----------------------------+
```

When an agent does not know the immediate sequence of actions needed to reach a goal, it behaves as a **problem-solving agent** and formulates a **search problem**.

#### Formal Definition of a Search Problem
A search problem is formally defined by five components:

1. **State Space ($S$):** The set of all possible configurations (situations) the environment can be in.
   - *Example (8-puzzle):* Every possible arrangement of the 8 numbered tiles and the 1 blank space on a $3 \times 3$ board.
2. **Initial State ($s_0 \in S$):** The state in which the agent starts.
3. **Actions ($\text{Actions}(s)$):** The set of legal moves available to the agent in state $s$.
   - *Example:* In the 8-puzzle, if the blank is in the center, the actions are $\{\text{Up}, \text{Down}, \text{Left}, \text{Right}\}$.
4. **Transition Model ($\text{Result}(s, a)$):** A function that takes a state $s$ and an action $a$, and returns the new state $s'$ resulting from performing action $a$ in state $s$.
   - Together, the initial state, actions, and transition model implicitly define the **state space graph**, where vertices are states and directed edges are actions.
5. **Goal Test ($\text{GoalTest}(s)$):** A condition that checks whether a given state $s$ is a **goal state**. There may be a single goal state or multiple goal states.
6. **Path Cost ($c(s, a, s')$):** A numeric cost assigned to taking action $a$ in state $s$ to reach state $s'$ (step cost). Usually, step costs are non-negative ($c(s, a, s') \ge 0$). The **path cost** of a path $(s_0, a_1, s_1, \dots, a_k, s_k)$ is the sum of its step costs:
   $$g(\text{path}) = \sum_{i=1}^{k} c(s_{i-1}, a_i, s_i)$$
   An **optimal solution** is a path from the initial state to a goal state that has the **minimum possible path cost**.

#### Search Trees vs. Search Graphs

Beginners often confuse the **state space**, the **search tree**, and the **search graph**. Let us separate them clearly:

- **State Space (Graph):** The complete map of the problem. Each physical state appears **at most once** as a vertex.
- **Search Tree:** A tree built *dynamically* by the search algorithm as it explores paths starting from the initial state (the root). Each **node** in a search tree represents a *path* from the start state to some state, not just the state itself!
  - Therefore, the **same state** can appear **multiple times** in a search tree if there are multiple paths to reach it (or if the algorithm walks in a cycle).
  - Expanding a node means applying all legal actions to its state to generate **child nodes** (successors).
- **Search Graph (Graph Search):** When a search algorithm maintains a **closed list** (also called an **explored set**) to remember states it has already expanded, it avoids re-exploring the same state via cycles or redundant paths. This is called **graph search**, as opposed to **tree search** (which has no explored set).

```
State Space Graph (4 states):       Corresponding Search Tree (Tree Search):
      [A] ---> [B]                                [A]
       |        |                                /   \
       v        v                              [B]   [C]
      [C] ---> [D]                             /       \
                                             [D]       [D]   <-- State D appears twice!
```

Every search algorithm uses a **frontier** (also called the **open list** or **fringe**): the collection of generated nodes that have not yet been expanded. What distinguishes one search algorithm from another is **which node from the frontier it chooses to expand next**.

### E. Common Mistakes in Search Basics
1. **Confusing a State with a Node:** A *state* is a configuration of the world (e.g., "City = Pune"). A *node* in a search tree is a data structure containing:
   - `state`: the state it corresponds to,
   - `parent`: pointer to the parent node,
   - `action`: the action that produced it,
   - `path-cost` $g(n)$: total cost from the root to this node.
2. **Assuming Step Cost is Always $1$:** Step cost is $1$ only in unweighted problems. In weighted graphs (like road maps), step costs are distances or times.
3. **Forgetting Cycles in Tree Search:** Without an explored set, a search tree on a graph with cycles (like $A \leftrightarrow B$) becomes **infinite**.

---

## 2. Uninformed Search

### A. Introduction

**Uninformed search** (also called **blind search**) refers to search strategies that have **no additional information** about states beyond what is given in the problem definition. All they can do is generate successors and distinguish a goal state from a non-goal state. They have no idea whether one non-goal state is "closer" or "more promising" than another.

**Why learn uninformed search?**  
Many problems do not have an obvious way to estimate distance to the goal, or the state space is small enough that systematic blind exploration is sufficient. Moreover, informed search algorithms (like A*) are direct extensions of uninformed search (specifically Uniform Cost Search).

### B. Prerequisites & Evaluation Criteria

To compare search algorithms fairly in GATE DA, we evaluate every algorithm on four standard criteria using the following parameters:
- $b$: **Branching factor** — the maximum number of successors (children) of any node.
- $d$: **Depth** of the shallowest (least-step) goal node.
- $m$: **Maximum depth** of the search tree (may be $\infty$ if the tree has infinite paths).

The four evaluation criteria are:
1. **Completeness:** Is the algorithm guaranteed to find a solution if at least one exists?
2. **Optimality:** Is the algorithm guaranteed to find the *lowest-cost* (optimal) solution?
3. **Time Complexity:** How many nodes are generated/expanded in the worst case (expressed in terms of $b, d, m$)?
4. **Space Complexity:** How many nodes must be stored in memory (frontier + explored set) at the same time in the worst case?

---

### C. Breadth-First Search (BFS)

#### Intuition
Imagine dropping a pebble into a still pond. Ripples spread outward evenly in circles—first reaching everything 1 unit away, then 2 units away, then 3 units away. **Breadth-First Search** explores the search tree level by level: it expands the root (depth 0), then all nodes at depth 1, then all nodes at depth 2, and so on. Because it checks all shallower paths before any deeper path, the very first goal it finds is guaranteed to have the fewest number of steps.

#### Data Structure & Working Procedure
- **Data Structure:** **FIFO Queue** (First-In, First-Out). New child nodes are added to the back of the queue, and the next node to expand is removed from the front.
- **Procedure (Graph-Search BFS):**
  1. Put the initial state node into the FIFO queue `frontier`. If it is a goal, return it immediately.
  2. Maintain an `explored` set (initially empty) or mark states as `visited` when **generated** (pushed into the queue).
  3. While `frontier` is not empty:
     - Pop the oldest node $n$ from the front of `frontier`.
     - Add $n.\text{state}$ to `explored`.
     - For each legal action $a$ from $n.\text{state}$, generate child $n'$.
     - If $n'.\text{state}$ is not in `explored` and not in `frontier`:
       - **Early Goal Test:** If $n'.\text{state}$ is a goal, return $n'$ immediately!
       - Otherwise, push $n'$ to the back of `frontier`.

> **Important GATE Detail (Goal Test Timing in BFS):**  
> In standard BFS (when all step costs are equal), we can test for the goal **when a node is generated** (pushed onto the queue) rather than waiting until it is popped for expansion. This saves expanding the entire last level!

#### Step-by-Step Traversal Example
Consider the following unweighted tree/graph starting at $S$, with goal $G$:

```
          S
        /   \
       A     B
      / \     \
     C   D     G
    /
   E
```
Assume alphabetical tie-breaking (when pushing children, left-to-right / alphabetical order).

| Step | Node Popped | Action / Children Generated | Queue (`frontier`) after step | Visited / Explored |
| :--- | :--- | :--- | :--- | :--- |
| Init | — | Start at $S$ | `[S]` | `{S}` |
| 1 | `S` | Generate `A`, `B` (neither is goal) | `[A, B]` | `{S, A, B}` |
| 2 | `A` | Generate `C`, `D` (neither is goal) | `[B, C, D]` | `{S, A, B, C, D}` |
| 3 | `B` | Generate `G` $\rightarrow$ **Goal found!** | `[C, D, G]` | `{S, A, B, C, D, G}` |

Path returned: $S \to B \to G$ (depth $d = 2$). Notice `C`, `D`, and `E` were never expanded!

#### Complexity & Properties
- **Completeness:** **Yes** (provided $b$ is finite and $d$ is finite).
- **Optimality:** **Yes, ONLY if all step costs are identical** (e.g., all step costs $= 1$, or path cost is a non-decreasing function of depth). If edge weights vary (e.g., $S \to G$ costs 100, while $S \to A \to B \to G$ costs $1+1+1=3$), BFS returns $S \to G$ (1 step) and **fails to be optimal**.
- **Time Complexity:** In the worst case, a goal is the last node at depth $d$. BFS generates $1 + b + b^2 + \dots + b^d = O(b^d)$ nodes. (If goal test is done on expansion rather than generation, it generates $O(b^{d+1})$ nodes.)
- **Space Complexity:** **$O(b^d)$**. Every node generated up to depth $d$ stays in memory (`frontier` + `explored`).
- **Advantages:** Guaranteed to find the shortest path (in number of edges); never gets stuck in infinite loops if graph search is used.
- **Limitations:** **Memory is the biggest bottleneck.** With $b = 10$ and $d = 12$, storing $10^{12}$ nodes requires terabytes of RAM, making BFS unusable for deep search spaces.

---

### D. Depth-First Search (DFS)

#### Intuition
Imagine exploring a cave system by always taking the first tunnel you see and walking as deep as possible until you hit a dead end. Only when you hit a dead end do you **backtrack** to the most recent intersection and try the next tunnel. **Depth-First Search** always expands the **deepest** node in the current frontier.

#### Data Structure & Working Procedure
- **Data Structure:** **LIFO Stack** (Last-In, First-Out), or **recursion** (which uses the system call stack).
- **Procedure:**
  1. Push the initial node onto `frontier` (a stack).
  2. While `frontier` is not empty:
     - Pop the top node $n$ from `frontier`.
     - If $n.\text{state}$ is a goal, return $n$.
     - If $n.\text{state}$ has not been visited yet (in Graph-Search DFS):
       - Mark $n.\text{state}$ as visited.
       - Push all unvisited children of $n$ onto `frontier`. (Note: If we want left-to-right exploration, we push children in reverse order so the leftmost child sits on top of the stack.)

#### Step-by-Step Traversal Example
Using the same tree (Start $S$, Goal $G$, left-to-right exploration):

```
          S
        /   \
       A     B
      / \     \
     C   D     G
    /
   E
```

| Step | Node Popped | Children Pushed (right-to-left so left is on top) | Stack (`frontier`, top on left) |
| :--- | :--- | :--- | :--- |
| Init | — | Start at $S$ | `[S]` |
| 1 | `S` | Push `B`, then `A` | `[A, B]` |
| 2 | `A` | Push `D`, then `C` | `[C, D, B]` |
| 3 | `C` | Push `E` | `[E, D, B]` |
| 4 | `E` | Dead end (no children) | `[D, B]` |
| 5 | `D` | Dead end (no children) | `[B]` |
| 6 | `B` | Push `G` | `[G]` |
| 7 | `G` | **Goal found!** | `[]` |

Notice how DFS explored the entire left subtree (`S -> A -> C -> E -> D`) before ever looking at `B -> G`.

#### Complexity & Properties
- **Completeness:**
  - **Tree-Search DFS:** **No.** If the state space has cycles or infinite paths (infinite $m$), DFS can dive down an infinite branch forever and never find a goal that sits at depth 1 on another branch.
  - **Graph-Search DFS (with visited set):** **Yes**, *only if* the state space is finite.
- **Optimality:** **No.** DFS returns the *first* goal it happens to stumble upon, which could be at depth 1000 even if another goal sits at depth 2.
- **Time Complexity:** **$O(b^m)$**, where $m$ is the maximum depth of the tree. Note that $m$ can be much larger than $d$ (or even $\infty$).
- **Space Complexity:**
  - **Tree-Search DFS (backtracking):** **$O(bm)$**! It only needs to store a single path from the root to the current node, plus the unexpanded siblings at each level along that path. This is **linear** in depth—vastly smaller than BFS's $O(b^d)$.
  - **Graph-Search DFS:** **$O(|V|)$** (can be exponential in $m$ if all visited states are stored in memory).
- **Advantages:** Very low memory usage ($O(bm)$) in tree/backtracking form; fast if solutions are dense or deep in the left-most branches.
- **Limitations:** Not optimal; incomplete on infinite trees or graphs with cycles (without visited tracking).

---

### E. BFS vs. DFS: Clear Comparison

| Feature | Breadth-First Search (BFS) | Depth-First Search (DFS) |
| :--- | :--- | :--- |
| **Exploration Order** | Level by level (shallowest first) | Branch by branch (deepest first) |
| **Data Structure** | FIFO Queue | LIFO Stack (or Recursion) |
| **Completeness** | Yes (if $b$ is finite) | No in infinite spaces / Tree Search with cycles; Yes in finite Graph Search |
| **Optimality** | Yes (if all step costs are equal) | No |
| **Time Complexity** | $O(b^d)$ | $O(b^m)$ |
| **Space Complexity** | $O(b^d)$ (Exponential — major bottleneck) | $O(bm)$ for Tree Search (Linear in depth!) |
| **Best Used When** | Shortest-step solution is needed and $d$ is small | Memory is limited, or all solutions are deep |

---

### F. Uniform Cost Search (UCS)

#### Intuition
BFS finds the path with the fewest *edges*, not necessarily the cheapest *cost*. Suppose you want to drive from City $S$ to City $G$. A direct highway might be 100 km, while a two-road detour via City $A$ might be $20 + 25 = 45$ km. BFS would pick the 100 km direct road because it is 1 edge!  
**Uniform Cost Search (UCS)** generalizes BFS to **weighted graphs** (where edges have different non-negative costs). Instead of expanding the shallowest node, UCS always expands the node with the **lowest cumulative path cost $g(n)$** from the start state. (In fact, UCS is Dijkstra's shortest-path algorithm adapted for AI search, stopping as soon as the goal is popped for expansion.)

#### Data Structure & Working Procedure
- **Data Structure:** **Priority Queue** (Min-Heap) ordered by path cost $g(n)$.
- **Procedure:**
  1. Insert the start node $S$ with $g(S) = 0$ into the priority queue `frontier`.
  2. Maintain an `explored` set (initially empty).
  3. While `frontier` is not empty:
     - Pop the node $n$ with the **smallest** $g(n)$ from `frontier`.
     - **Goal Test on Expansion:** If $n.\text{state}$ is a goal, return $n$! *(Crucial: Do NOT stop when a goal is first generated!)*
     - Add $n.\text{state}$ to `explored`.
     - For each neighbor $n'$ of $n$ with step cost $c(n, a, n')$:
       - New cost $g_{\text{new}} = g(n) + c(n, a, n')$.
       - If $n'.\text{state}$ is not in `explored` and not in `frontier`: insert $n'$ with cost $g_{\text{new}}$.
       - Else if $n'.\text{state}$ is already in `frontier` with a **higher** cost $g_{\text{old}} > g_{\text{new}}$: **replace** (update) it in `frontier` with the cheaper node ($g_{\text{new}}$).

> **GATE Trap — Why must UCS test for the goal on *expansion* (pop), not *generation* (push)?**  
> Suppose $S \to G$ has cost $10$, and $S \to A$ has cost $1$, $A \to G$ has cost $2$. When $S$ is expanded, $G$ is generated with $g=10$ and $A$ with $g=1$. If we stopped when $G$ was generated, we would return cost $10$ instead of the optimal cost $1 + 2 = 3$! By waiting until $G$ is **popped** from the priority queue, we are guaranteed that no cheaper path to $G$ exists (assuming all step costs are $> 0$).

#### Step-by-Step Traversal Example
Consider this weighted directed graph (Start: $S$, Goal: $G$):
- $S \xrightarrow{2} A$, $S \xrightarrow{5} B$
- $A \xrightarrow{2} B$, $A \xrightarrow{8} G$
- $B \xrightarrow{1} G$

| Step | Popped Node $(g)$ | Action / Frontier Update | Priority Queue `frontier` | `explored` |
| :--- | :--- | :--- | :--- | :--- |
| Init | — | Insert $S(0)$ | `{S:0}` | `{}` |
| 1 | `S(0)` | Pop $S$. Generate $A(2), B(5)$ | `{A:2, B:5}` | `{S}` |
| 2 | `A(2)` | Pop $A$. Generate $B(2+2=4 < 5 \implies \text{update } B \text{ to } 4!)$, $G(2+8=10)$ | `{B:4, G:10}` | `{S, A}` |
| 3 | `B(4)` | Pop $B$. Generate $G(4+1=5 < 10 \implies \text{update } G \text{ to } 5!)$ | `{G:5}` | `{S, A, B}` |
| 4 | `G(5)` | Pop $G$. **Goal test passes!** Return path $S \to A \to B \to G$ with cost $5$. | `{}` | `{S, A, B}` |

#### Complexity & Properties
- **Completeness:** **Yes**, provided every step cost is $\ge \epsilon > 0$ (strictly positive lower bound $\epsilon$, so the algorithm cannot take infinitely many zero-cost steps).
- **Optimality:** **Yes** (if step costs are non-negative; for completeness + optimality without infinite 0-cost loops, require $c \ge \epsilon > 0$).
- **Time & Space Complexity:** **$O\!\left(b^{1 + \lfloor C^*/\epsilon \rfloor}\right)$**, where $C^*$ is the cost of the optimal solution and $\epsilon$ is the minimum step cost.
  - *Intuition:* In the worst case, UCS explores all nodes whose path cost is $\le C^*$. Each step adds at least $\epsilon$, so the maximum depth explored is roughly $C^*/\epsilon$ (plus 1 for checking the goal). When all step costs are equal ($c = \epsilon$), this reduces to $O(b^{d+1})$.
- **Advantages:** Guaranteed optimal for arbitrary positive edge weights.
- **Limitations:** Explores uniformly in all directions (blind to where the goal is); high memory usage like BFS.

---

### G. Depth-Limited Search (DLS)

#### Intuition
DFS fails on infinite trees because it can fall down an infinite branch forever. What if we simply put a **depth limit $\ell$** on DFS—telling it, "Never go deeper than $\ell$ steps; treat any node at depth $\ell$ as if it has no children"? That is **Depth-Limited Search (DLS)**.

#### Working Procedure & Data Structure
- **Data Structure:** LIFO Stack / Recursion with a `depth` parameter.
- **Procedure:** Identical to Tree-Search DFS, except whenever a node is at `depth == l`, we do **not** expand its children.
- DLS can return three possible outcomes:
  1. A **solution** (goal found at depth $\le \ell$),
  2. **Failure** (entire tree up to depth $\ell$ was searched and no goal exists anywhere in the whole tree),
  3. **Cutoff** (no goal found within depth $\ell$, *and* at least one node at depth $\ell$ had unexpanded children—meaning a goal might still exist deeper than $\ell$).

#### Complexity & Properties
- **Completeness:** **No** (if the shallowest goal is at depth $d > \ell$, DLS will never find it!).
- **Optimality:** **No** (even within limit $\ell$, it behaves like DFS and may find a deeper/costlier goal at depth $\ell$ before a shallower goal at depth $2$).
- **Time Complexity:** **$O(b^\ell)$**.
- **Space Complexity:** **$O(b\ell)$** (linear in the depth limit $\ell$).
- **Advantages:** Prevents infinite loops in DFS while keeping linear memory $O(b\ell)$.
- **Limitations:** How do you choose $\ell$ without knowing the goal depth $d$? Too small $\implies$ incomplete; too large $\implies$ slow and non-optimal.

---

### H. Iterative Deepening Depth-First Search (IDS / IDDFS)

#### Intuition
Here is a brilliant idea that combines the **best of BFS** (completeness, optimality, shallowest goal) with the **best of DFS** (tiny linear memory $O(bd)$):
Run **Depth-Limited Search** repeatedly with increasing depth limits:
- First try $\ell = 0$. If no goal,
- Try $\ell = 1$. If no goal,
- Try $\ell = 2$. If no goal,
- Try $\ell = 3$, and so on, until a goal is found!

**Wait—doesn't repeating the search from the root over and over waste a huge amount of time?**  
Surprisingly, **no!** In a tree with branching factor $b$ (say $b = 10$), almost all the nodes are at the **bottom level**!
- Depth $0$: $1$ node
- Depth $1$: $10$ nodes
- Depth $2$: $100$ nodes
- Depth $3$: $1000$ nodes
Even if you regenerate depths $0, 1, 2$ multiple times, the total overhead is tiny compared to the $b^d$ nodes at depth $d$.

#### Let's Verify the Overhead Mathematically
In IDS, nodes at depth $d$ are generated $1$ time, nodes at depth $d-1$ are generated $2$ times, ..., and nodes at depth $1$ are generated $d$ times:
$$N(\text{IDS}) = d \cdot b^1 + (d-1) b^2 + \dots + 2 b^{d-1} + 1 \cdot b^d$$
For $b = 10$ and $d = 5$:
- $N(\text{BFS}) = 10 + 100 + 1{,}000 + 10{,}000 + 100{,}000 = 111{,}110$
- $N(\text{IDS}) = 5(10) + 4(100) + 3(1{,}000) + 2(10{,}000) + 1(100{,}000) = 123{,}450$

That is only about **11% extra nodes** compared to BFS, while reducing memory from $O(10^5)$ to $O(50)$!

#### Step-by-Step Traversal Example
Using our earlier tree (Start $S$, Goal $G$, left-to-right):
- **Iteration $\ell = 0$:** Visit `S`. (Cutoff)
- **Iteration $\ell = 1$:** Visit `S`, `A`, `B`. (Cutoff)
- **Iteration $\ell = 2$:** Visit `S`, `A`, `C`, `D`, `B`, `G` $\rightarrow$ **Goal found!**

#### Complexity & Properties
- **Completeness:** **Yes** (assuming finite $b$).
- **Optimality:** **Yes** (if all step costs are identical, just like BFS).
- **Time Complexity:** **$O(b^d)$**.
- **Space Complexity:** **$O(bd)$** (linear!).
- **Advantages:** The **preferred uninformed search method** when the search space is large and the depth of the solution is unknown (and step costs are uniform).
- **Limitations:** Still blind; regenerates upper levels (though asymptotically negligible for $b \ge 2$). Note that if $b = 1$ (a single chain), IDS takes $O(d^2)$ time because $1 + 2 + \dots + d = d(d+1)/2$.

---

### I. Master Comparison Table of Uninformed Search Algorithms

Assume finite branching factor $b$, shallowest goal depth $d$, maximum tree depth $m$, depth limit $\ell$, optimal cost $C^*$, and minimum step cost $\epsilon > 0$.

| Algorithm | Data Structure | Complete? | Optimal? | Time Complexity | Space Complexity |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **BFS** | FIFO Queue | Yes (finite $b$) | Yes (if step costs equal) | $O(b^d)$ | $O(b^d)$ |
| **DFS (Tree)** | LIFO Stack | No (if infinite/cycles) | No | $O(b^m)$ | $O(bm)$ |
| **DFS (Graph)** | LIFO Stack + Visited | Yes (finite state space) | No | $O(\|V\| + \|E\|)$ | $O(\|V\|)$ |
| **UCS** | Min-Priority Queue | Yes (if $c \ge \epsilon > 0$) | Yes (if $c \ge 0$) | $O(b^{1 + \lfloor C^*/\epsilon \rfloor})$ | $O(b^{1 + \lfloor C^*/\epsilon \rfloor})$ |
| **DLS** | LIFO Stack (depth $\le \ell$) | No (if $d > \ell$) | No | $O(b^\ell)$ | $O(b\ell)$ |
| **IDS (IDDFS)** | Repeated DLS | Yes (finite $b$) | Yes (if step costs equal) | $O(b^d)$ | $O(bd)$ |

---
## 3. Informed Search

### A. Introduction

Suppose you are in Delhi and want to drive to Mumbai. An **uninformed search** algorithm like Uniform Cost Search spreads out evenly in *all* directions—north toward Chandigarh, east toward Lucknow, and south toward Mumbai—even though you know Mumbai is to the southwest!

**Informed search** (also called **heuristic search**) uses **problem-specific knowledge** beyond the definition of the problem itself to estimate which states look more promising. This extra knowledge allows the algorithm to head straight toward the goal, dramatically reducing the number of nodes explored.

### B. Prerequisites

Before learning informed search, make sure you are comfortable with:
- **Path cost $g(n)$:** The exact, known cost of the path from the start state $S$ to node $n$.
- **Priority Queue (Min-Heap):** A data structure that always pops the node with the smallest evaluation value $f(n)$.

### C. Intuitive Explanation: Heuristics

A **heuristic** is a rule of thumb or an educated guess. In AI search, a **heuristic function**, denoted $h(n)$, is a function that takes a node $n$ and returns a non-negative number estimating the **cheapest remaining cost from $n$ to a goal state**:
$$h(n) = \text{estimated cost of the cheapest path from state at } n \text{ to a goal state}$$

- If $n$ is already a goal state, then $h(n) = 0$.
- *Real-world analogy:* When navigating between cities on a road map, the actual driving distance along winding roads is hard to know in advance, but the **straight-line (Euclidean) distance** from your current city to the destination is easy to compute from GPS coordinates. Straight-line distance is a classic heuristic! Notice that the straight-line distance is *never greater* than the true road distance, because a straight line is the shortest possible path between two points.

### D. Formal Explanation: Evaluation Functions, Admissibility, and Consistency

Informed search algorithms use an **evaluation function $f(n)$** to decide which node in the frontier to expand next (always expanding the node with the **smallest $f(n)$**).

Three key quantities appear in informed search:
1. **Path cost $g(n)$:** Actual cost from start $S$ to node $n$.
2. **Heuristic cost $h(n)$:** Estimated cost from node $n$ to the nearest goal.
3. **Total estimated cost $f(n)$:** In A* search, $f(n) = g(n) + h(n)$, the estimated total cost of the cheapest solution passing *through* node $n$.

Let $h^*(n)$ denote the **true optimal (minimum) cost** from node $n$ to a goal state. Two crucial properties of a heuristic $h(n)$ determine whether A* is guaranteed to find the optimal path:

#### 1. Admissible Heuristic (Optimistic)
A heuristic $h(n)$ is **admissible** if it **never overestimates** the true minimum cost to reach a goal:
$$0 \le h(n) \le h^*(n) \quad \text{for every node } n$$
- An admissible heuristic is **optimistic**—it always believes the goal is at least as close as (or closer than) it truly is.
- *Example:* Straight-line distance on a road map is admissible because no road can be shorter than a straight line.
- *Example (8-puzzle):* Both $h_1(n) = \text{number of misplaced tiles}$ and $h_2(n) = \text{sum of Manhattan distances of tiles from their goal positions}$ are admissible.

#### 2. Consistent (Monotonic) Heuristic
A heuristic $h(n)$ is **consistent** (or **monotonic**) if, for every node $n$ and every successor $n'$ generated by any action $a$ with step cost $c(n, a, n')$:
$$h(n) \le c(n, a, n') + h(n') \quad \text{and} \quad h(\text{goal}) = 0$$
This is simply the **triangle inequality**! It says that the estimated distance from $n$ to the goal cannot be greater than the step cost to a neighbor $n'$ plus the estimated distance from $n'$ to the goal.

**Theorem (Consistency $\implies$ Admissibility):**  
Every consistent heuristic is **automatically admissible**.  
*Proof by induction on path length $k$ to the goal:*  
- Base case ($k=0$): $n$ is a goal, so $h(n) = 0 \le 0 = h^*(n)$.
- Inductive step: Suppose an optimal path from $n$ to a goal starts with $n \to n'$, where $n'$ is $k-1$ steps from the goal, so $h^*(n) = c(n, a, n') + h^*(n')$. By induction, $h(n') \le h^*(n')$. By consistency:
  $$h(n) \le c(n, a, n') + h(n') \le c(n, a, n') + h^*(n') = h^*(n)$$
*(Note: The converse is **not** always true—a heuristic can be admissible without being consistent, though most natural admissible heuristics are also consistent.)*

**Why does consistency matter for $f(n)$?**  
Along any path $n \to n'$, if $h$ is consistent, then $f(n)$ is **non-decreasing**:
$$f(n') = g(n') + h(n') = g(n) + c(n, a, n') + h(n') \ge g(n) + h(n) = f(n)$$
This guarantees that the **first time A* pops a node $n$ from the priority queue, it has already found the optimal path $g(n)$ to $n$**, so Graph-Search A* never needs to re-open closed nodes!

---

### E. Greedy Best-First Search (GBFS)

#### Intuition and Evaluation Function
**Greedy Best-First Search** tries to expand the node that *appears* closest to the goal right now, completely ignoring how much cost it took to get there:
$$f(n) = h(n)$$

#### Working Procedure
Identical to Best-First Search with a priority queue ordered by $h(n)$ alone.

#### Properties
- **Completeness:** **No** in Tree Search (can get stuck in infinite loops); **Yes** in finite Graph Search (if an explored set is maintained).
- **Optimality:** **No!** Because it ignores $g(n)$, it can rush down a path that looks promising locally ($h$ is small) even if the path cost $g$ is huge.
- **Time & Space Complexity:** **$O(b^m)$** in the worst case (though a good heuristic can reduce this dramatically in practice).

#### Numerical Example Showing GBFS Failing Optimality
Consider:
- $S \xrightarrow{1} A \xrightarrow{1} G$ (total cost $= 2$), with $h(S)=5, h(A)=3, h(G)=0$.
- $S \xrightarrow{10} B \xrightarrow{1} G$ (total cost $= 11$), with $h(B)=1$.

GBFS expands $S$, sees $h(B)=1 < h(A)=3$, so it greedily expands $B$ and then $G$, returning path $S \to B \to G$ with cost **11** instead of the optimal cost **2**!

---

### F. A* Search

#### Intuition and Evaluation Function
**A* Search** (pronounced "A-star") fixes Greedy Best-First Search's shortsightedness by combining **both** the actual cost spent so far and the estimated cost remaining:
$$f(n) = g(n) + h(n)$$
- $g(n)$: Cost from start $S$ to $n$ (keeps A* grounded in reality, like UCS).
- $h(n)$: Estimated cost from $n$ to goal $G$ (steers A* toward the goal, like GBFS).
- $f(n)$: Estimated total cost of the cheapest solution through $n$.

*(Notice: If $h(n) = 0$ for all $n$, then $f(n) = g(n)$, and A* reduces exactly to **Uniform Cost Search**!)*

#### Working Procedure (Graph-Search A*)
1. Insert start node $S$ into the priority queue `frontier` with $g(S) = 0, f(S) = h(S)$.
2. Maintain an `explored` (closed) set.
3. While `frontier` is not empty:
   - Pop node $n$ with the **minimum $f(n)$** (if tied, break ties consistently—often preferring smaller $h(n)$ or alphabetical order).
   - **Goal Test on Expansion:** If $n.\text{state}$ is a goal, return $n$ and its cost $g(n)$.
   - Add $n.\text{state}$ to `explored`.
   - For each neighbor $n'$ of $n$ with step cost $c(n, a, n')$:
     - Compute $g_{\text{new}} = g(n) + c(n, a, n')$ and $f_{\text{new}} = g_{\text{new}} + h(n')$.
     - If $n'.\text{state}$ is not in `explored` and not in `frontier`: insert $n'$ with $(g_{\text{new}}, f_{\text{new}})$.
     - Else if $n'.\text{state}$ is in `frontier` with $g_{\text{old}} > g_{\text{new}}$: update it in `frontier` with $(g_{\text{new}}, f_{\text{new}})$.
     - *(Note: If $h$ is admissible but **inconsistent**, a better path to an already-explored node might be discovered later, requiring re-insertion into `frontier`. If $h$ is consistent, an explored node is never re-opened.)*

#### Complete Graph-Based Numerical Example of A*

Consider the weighted directed graph below. We want to find the optimal path from **$S$** to **$G$**.

```
          2            3
     +--------> A --------+
     |          |         |
     |        1 |         v
    [S]         +-------> C -----> [G]
     |                    ^    4
     |    5               |
     +--------> B --------+
                     2
```

**Edge Costs:**
- $S \to A: 2$, $\quad S \to B: 5$
- $A \to C: 1$
- $B \to C: 2$
- $C \to G: 4$
*(Let us also add a direct high-cost edge $A \to G: 10$ to test whether A* avoids a suboptimal goal!)*

**Heuristic Values $h(n)$:**
- $h(S) = 6$, $\quad h(A) = 4$, $\quad h(B) = 5$, $\quad h(C) = 3$, $\quad h(G) = 0$.

First, let's check if $h$ is **consistent**:
- $S \to A$: $h(S)=6 \le 2 + 4 = 6$ (OK)
- $S \to B$: $h(S)=6 \le 5 + 5 = 10$ (OK)
- $A \to C$: $h(A)=4 \le 1 + 3 = 4$ (OK)
- $A \to G$: $h(A)=4 \le 10 + 0 = 10$ (OK)
- $B \to C$: $h(B)=5 \le 2 + 3 = 5$ (OK)
- $C \to G$: $h(C)=3 \le 4 + 0 = 4$ (OK)
Yes! $h$ is consistent (and therefore admissible).

Now let's trace **A* Search** step by step:

| Step | Popped Node | $g(n)$ | $h(n)$ | $f(n)$ | Neighbor Updates | Frontier `(node: f = g+h)` | Explored |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Init | — | — | — | — | Insert $S$: $g=0, h=6, f=6$ | `{S: 6 (g=0)}` | `{}` |
| 1 | `S` | 0 | 6 | 6 | • $A$: $g=0+2=2, f=2+4=6$<br>• $B$: $g=0+5=5, f=5+5=10$ | `{A: 6 (g=2), B: 10 (g=5)}` | `{S}` |
| 2 | `A` | 2 | 4 | 6 | • $C$: $g=2+1=3, f=3+3=6$<br>• $G$: $g=2+10=12, f=12+0=12$ | `{C: 6 (g=3), B: 10 (g=5), G: 12 (g=12)}` | `{S, A}` |
| 3 | `C` | 3 | 3 | 6 | • $G$: $g=3+4=7, f=7+0=7$. Since $7 < 12$, **update $G$** in frontier! | `{G: 7 (g=7), B: 10 (g=5)}` | `{S, A, C}` |
| 4 | `G` | 7 | 0 | 7 | **Goal $G$ is popped!** Stop and return path $S \to A \to C \to G$. | `{B: 10 (g=5)}` | `{S, A, C}` |

**Result:**
- Optimal path: **$S \to A \to C \to G$**
- Optimal cost: **$2 + 1 + 4 = 7$**
- Notice that node $B$ (with $f=10$) was **never even expanded**, because $f(G)=7 < f(B)=10$!

#### Optimality & Completeness of A*
- **Completeness:** **Yes**, provided $b$ is finite and step costs are $\ge \epsilon > 0$.
- **Optimality:**
  - **Tree-Search A*:** Optimal if $h(n)$ is **admissible**.
  - **Graph-Search A*:** Optimal if $h(n)$ is **consistent** (or if we allow re-expanding closed nodes when $h$ is only admissible).
- **Optimally Efficient:** Among all optimal algorithms that expand nodes using the same heuristic $h$, no other algorithm is guaranteed to expand fewer nodes than A* (up to tie-breaking on $f(n) = C^*$).
- **Time & Space Complexity:** Exponential in the worst case ($O(b^d)$ if heuristic error is proportional to path length). **Space is A*'s main practical weakness**, because it keeps all generated nodes in memory. (Variants like **IDA***—Iterative Deepening A*—solve the memory issue using $f$-cost cutoffs.)

---

### G. Comparisons: Informed vs. Uninformed & GBFS vs. A*

#### 1. Uninformed Search vs. Informed Search

| Dimension | Uninformed Search (Blind) | Informed Search (Heuristic) |
| :--- | :--- | :--- |
| **Knowledge Used** | Only problem definition (states, actions, costs, goal test) | Problem definition **plus** heuristic function $h(n)$ |
| **Directionality** | Explores blindly in all directions | Guided toward the goal |
| **Examples** | BFS, DFS, UCS, DLS, IDS | Greedy Best-First Search, A*, IDA* |
| **Nodes Expanded** | Typically very large | Typically much smaller (depends on quality of $h$) |
| **Optimality** | UCS is optimal; BFS only if uniform step costs | A* is optimal if $h$ is admissible (tree) / consistent (graph) |

#### 2. Greedy Best-First Search (GBFS) vs. A* Search

| Dimension | Greedy Best-First Search | A* Search |
| :--- | :--- | :--- |
| **Evaluation Function** | $f(n) = h(n)$ | $f(n) = g(n) + h(n)$ |
| **What It Minimizes** | Estimated remaining cost to goal | Estimated total path cost from start to goal |
| **Ignores Past Cost $g(n)$?** | Yes | No |
| **Optimal?** | **No** | **Yes** (with admissible/consistent $h$) |
| **Complete?** | No (Tree) / Yes (finite Graph) | Yes (if $b$ finite and step costs $\ge \epsilon > 0$) |

---

## 4. Adversarial Search

### A. Introduction

In single-agent search (BFS, UCS, A*), the environment is passive—nothing fights back. In **adversarial search**, we model **competitive multi-agent environments** (games like Chess, Tic-Tac-Toe, or Checkers) where an opponent is actively trying to make us lose!

In GATE DA, we focus on **two-player, deterministic, turn-taking, zero-sum games with perfect information**:
- **Two-player:** Only two players, called **MAX** and **MIN**.
- **Zero-sum:** One player's gain is the other player's exact loss (e.g., $+1$ for a MAX win means $-1$ for MIN; $0$ for a draw).
- **Deterministic:** No chance/dice—each move leads to a predictable next board state.
- **Perfect information:** Both players can see the entire board at all times (unlike poker).

### B. Intuitive Explanation: MAX and MIN

Imagine playing Tic-Tac-Toe:
- **MAX** moves first and wants to **maximize** the final score.
- **MIN** moves second and wants to **minimize** the final score.

Because MIN is also smart and wants to win, MAX cannot assume MIN will make mistakes. Instead, MAX must ask: *"If I make move $A$, what is the worst-case reply MIN can force on me? And if I make move $B$, what is the worst-case reply MIN can force on me?"* MAX then picks the move whose **worst-case outcome is as high as possible**.

### C. Formal Explanation: Game Trees and the Minimax Algorithm

A game can be formalized as a **game tree** with:
- **Initial State ($s_0$):** Starting board configuration.
- **$\text{Player}(s)$:** Which player has the turn in state $s$ (MAX or MIN).
- **$\text{Actions}(s)$:** Legal moves in state $s$.
- **$\text{Result}(s, a)$:** Resulting board state.
- **Terminal Test ($\text{Terminal}(s)$):** Checks if the game is over (a **terminal state**, i.e., a leaf of the game tree).
- **Utility Function ($\text{Utility}(s)$):** Numerical score assigned to a terminal state $s$ from **MAX's perspective** (e.g., $+1$ win, $0$ draw, $-1$ loss).

#### Minimax Value
The **Minimax value** of a node $s$, written $\text{Minimax}(s)$, is the utility MAX can guarantee if both players play optimally from $s$ onward:
$$\text{Minimax}(s) = \begin{cases} \text{Utility}(s) & \text{if } \text{Terminal}(s) \\ \max_{a \in \text{Actions}(s)} \text{Minimax}(\text{Result}(s, a)) & \text{if } \text{Player}(s) = \text{MAX} \\ \min_{a \in \text{Actions}(s)} \text{Minimax}(\text{Result}(s, a)) & \text{if } \text{Player}(s) = \text{MIN} \end{cases}$$

Minimax performs a **depth-first** traversal of the game tree down to the terminal leaves, computes utilities, and backs them up level by level.

#### Worked Example: Minimax on a Game Tree
Consider the game tree below. The root $A$ is a **MAX** node, $B$ and $C$ are **MIN** nodes, and the leaves $D, E, F, G, H, I$ are terminal states with utilities shown:

```
                  [A]  MAX
                /     \
             [B]       [C]  MIN
            / | \     / | \
           3  12  8  2  4  6   (Terminal utilities)
           D  E   F  G  H  I
```

Let's compute the Minimax values bottom-up:
1. **At MIN node $B$:** Children have utilities $3, 12, 8$. MIN picks the **minimum**:
   $$\text{Minimax}(B) = \min(3, 12, 8) = 3$$
2. **At MIN node $C$:** Children have utilities $2, 4, 6$. MIN picks the **minimum**:
   $$\text{Minimax}(C) = \min(2, 4, 6) = 2$$
3. **At MAX root $A$:** Children have backed-up values $B = 3$ and $C = 2$. MAX picks the **maximum**:
   $$\text{Minimax}(A) = \max(3, 2) = 3$$

**Optimal Decision:** MAX chooses the move to **$B$**, guaranteeing a utility of at least **$3$**.

#### Complexity of Minimax
- **Completeness:** Yes (if the game tree is finite).
- **Optimality:** Yes (against an optimal opponent).
- **Time Complexity:** **$O(b^m)$**, where $b$ is the branching factor and $m$ is the maximum depth.
- **Space Complexity:** **$O(bm)$** (since it uses depth-first search).

---

### D. Alpha-Beta ($\alpha$-$\beta$) Pruning

#### Intuition
Minimax explores *every* leaf in the game tree, which is way too slow for real games (in chess, $b \approx 35, m \approx 80$). **Alpha-Beta Pruning** computes the **exact same optimal decision** as Minimax, but **prunes (skips)** branches that cannot possibly influence the final decision!

Think of it this way:
Suppose MAX already found a move that guarantees a score of **$3$**. Now MAX considers a second move, which goes to a MIN node $C$. The very first child of $C$ gives a score of **$2$**.
- Since $C$ is a MIN node, $C$'s final value can only be **$\le 2$** (MIN will never pick something bigger than $2$ when $2$ is already available!).
- But MAX already has a guaranteed **$3$** from the first branch! So MAX will **never** choose $C$, no matter what the remaining children of $C$ are (even if they are $1000$ or $-1000$).
- Therefore, we can **immediately prune** the rest of $C$'s children!

#### Formal Definitions of $\alpha$, $\beta$, and Pruning Conditions

During DFS traversal, we pass two bounds down the tree:
- **$\alpha$ (Alpha):** The value of the **best (highest) choice** we have found so far along the path for **MAX**. Initially $\alpha = -\infty$.
- **$\beta$ (Beta):** The value of the **best (lowest) choice** we have found so far along the path for **MIN**. Initially $\beta = +\infty$.

**Update Rules:**
- At a **MAX node** $v$: as we evaluate each child $c$, we update $v = \max(v, \text{child\_val})$ and $\alpha = \max(\alpha, v)$.
  - **Pruning Condition at MAX node:** If **$v \ge \beta$** (equivalently, $\alpha \ge \beta$), **prune** all remaining children of $v$! (Why? Because an ancestor MIN node already has a choice $\le \beta$, so MIN will never let play reach $v$.)
- At a **MIN node** $v$: as we evaluate each child $c$, we update $v = \min(v, \text{child\_val})$ and $\beta = \min(\beta, v)$.
  - **Pruning Condition at MIN node:** If **$v \le \alpha$** (equivalently, $\alpha \ge \beta$), **prune** all remaining children of $v$! (Why? Because an ancestor MAX node already has a choice $\ge \alpha$, so MAX will never let play reach $v$.)

> **GATE Rule of Thumb:**  
> **Always prune when $\alpha \ge \beta$!** (Remember: $\alpha$ is updated *only* by MAX nodes; $\beta$ is updated *only* by MIN nodes; both are passed down to children, and neither is passed back up to parents—only the node's final value $v$ is returned to the parent.)

#### Step-by-Step Alpha-Beta Pruning Example (3 Levels)

Let's trace Alpha-Beta pruning left-to-right on this 3-level tree (MAX root $A$, MIN nodes $B, C$, MAX nodes $D, E, F, G$):

```
                       [A]  MAX
                    /       \
                 [B]         [C]  MIN
                /   \       /   \
              [D]   [E]   [F]   [G]  MAX
              / \   / \   / \   / \
             3   5 6   9 1   2 0  -1   (Leaves)
```

Let's trace every single step:
1. **Start at $A$ (MAX):** $\alpha = -\infty, \beta = +\infty$. Go to child $B$.
2. **At $B$ (MIN):** Inherit $\alpha = -\infty, \beta = +\infty$. Go to child $D$.
3. **At $D$ (MAX):** Inherit $\alpha = -\infty, \beta = +\infty$.
   - Leaf `3`: $v_D = 3$, $\alpha = \max(-\infty, 3) = 3$. Check $3 \ge +\infty$? No.
   - Leaf `5`: $v_D = \max(3, 5) = 5$, $\alpha = 5$.
   - Return **$v_D = 5$** to $B$.
4. **Back at $B$ (MIN):**
   - $v_B = \min(+\infty, 5) = 5$.
   - Update $\beta = \min(+\infty, 5) = 5$. (Note: $B$ now has $\alpha = -\infty, \beta = 5$.)
   - Check $\alpha \ge \beta$ ($-\infty \ge 5$)? No. Go to child $E$.
5. **At $E$ (MAX):** Inherit $\alpha = -\infty, \beta = 5$ from $B$.
   - Leaf `6`: $v_E = 6$, $\alpha = \max(-\infty, 6) = 6$.
   - **Check pruning condition ($\alpha \ge \beta$):** $6 \ge 5$ is **TRUE!**
   - **PRUNE leaf `9`!** (Why? $E$ is a MAX node and already guarantees $\ge 6$, while parent MIN node $B$ already has a path of $5$ via $D$, so $B$ will never pick $E$.)
   - Return $v_E = 6$ to $B$.
6. **Back at $B$ (MIN):** $v_B = \min(5, 6) = 5$. Return **$v_B = 5$** to $A$.
7. **Back at $A$ (MAX):**
   - $v_A = \max(-\infty, 5) = 5$.
   - Update $\alpha = \max(-\infty, 5) = 5$. (Note: $A$ now has $\alpha = 5, \beta = +\infty$.)
   - Go to child $C$.
8. **At $C$ (MIN):** Inherit $\alpha = 5, \beta = +\infty$ from $A$. Go to child $F$.
9. **At $F$ (MAX):** Inherit $\alpha = 5, \beta = +\infty$ from $C$.
   - Leaf `1`: $v_F = 1$, $\alpha = \max(5, 1) = 5$. Check $5 \ge +\infty$? No.
   - Leaf `2`: $v_F = \max(1, 2) = 2$.
   - Return **$v_F = 2$** to $C$.
10. **Back at $C$ (MIN):**
    - $v_C = \min(+\infty, 2) = 2$.
    - Update $\beta = \min(+\infty, 2) = 2$.
    - **Check pruning condition ($\alpha \ge \beta$):** $5 \ge 2$ is **TRUE!**
    - **PRUNE the entire subtree $G$ (leaves `0` and `-1`)!** (Why? $C$ is a MIN node and already guarantees $\le 2$, while root MAX node $A$ already has a guaranteed $5$ via $B$, so $A$ will never pick $C$.)
    - Return $v_C = 2$ to $A$.
11. **Back at $A$ (MAX):** $v_A = \max(5, 2) = 5$.

**Final Result:**
- Minimax value of root $A$ is **$5$** (optimal move: $A \to B$).
- **3 leaves were pruned** (`9`, `0`, and `-1`) out of 8 leaves!

#### Complexity of Alpha-Beta Pruning
- **Worst Case (bad move ordering):** **$O(b^m)$** — no pruning occurs if the worst moves are examined first.
- **Best Case (perfect move ordering — best moves examined first):** **$O(b^{m/2})$**! This effectively **doubles the searchable depth** in the same amount of time (e.g., from depth 4 to depth 8).

---
## 5. Propositional Logic

### A. Introduction

Search algorithms help an AI find *actions* to reach a goal. However, an intelligent agent also needs a way to **represent knowledge** about the world and **reason** (draw new conclusions from known facts). For example, in a medical system:
- Fact 1: *If a patient has fever and a sore throat, they might have a throat infection.*
- Fact 2: *This patient has fever.*
- Fact 3: *This patient has a sore throat.*
- Conclusion: *This patient might have a throat infection.*

**Propositional Logic** (also called **Boolean Logic** or **Sentential Logic**) is the simplest formal language for representing facts that are either **True** or **False** and deriving new truths from them.

### B. Prerequisites

No advanced math is required—only basic familiarity with True/False statements and elementary set/algebraic manipulation.

### C. Intuitive Explanation: Propositions and Connectives

A **proposition** (or **atomic sentence**) is a declarative statement that is unambiguously either **True ($T$ / $1$)** or **False ($F$ / $0$)**, never both or neither.
- *Examples of propositions:*
  - "Delhi is the capital of India." (True)
  - "$2 + 3 = 6$." (False)
- *Not propositions:*
  - "What time is it?" (A question, not True/False)
  - "Close the door!" (A command)
  - "$x + 1 = 5$" (Depends on $x$, so it has no fixed truth value unless $x$ is specified.)

We represent propositions using **propositional variables** (logical variables) like $P, Q, R$, and combine them using **logical connectives** (like "not", "and", "or", "if...then", "if and only if") to build **compound propositions** (formulas).

### D. Formal Explanation: Connectives and Truth Table Reference

The five standard logical connectives are:

1. **Negation ($\neg P$ or $\sim P$):** "Not $P$." Reverses the truth value of $P$.
2. **Conjunction ($P \land Q$):** "$P$ and $Q$." True **only** when both $P$ and $Q$ are True.
3. **Disjunction ($P \lor Q$):** "$P$ or $Q$" (inclusive OR). False **only** when both $P$ and $Q$ are False. (Note: It is True if *both* $P$ and $Q$ are True!)
4. **Implication ($P \to Q$ or $P \Rightarrow Q$):** "If $P$, then $Q$." Here $P$ is the **antecedent** (premise) and $Q$ is the **consequent** (conclusion).
   - **Crucial Beginner Rule:** $P \to Q$ is **False ONLY when $P$ is True and $Q$ is False** (a broken promise!). Whenever $P$ is False, $P \to Q$ is automatically True (**vacuously true**).
   - *Analogy:* "If it rains ($P$), I will carry an umbrella ($Q$)." The only time I lied to you is if it *actually rained* ($P=T$) and I *did not* carry an umbrella ($Q=F$). If it didn't rain ($P=F$), I kept my promise whether I carried an umbrella or not!
5. **Biconditional ($P \leftrightarrow Q$ or $P \Leftrightarrow Q$):** "$P$ if and only if $Q$" (abbreviated **iff**). True when $P$ and $Q$ have the **same** truth value (both True, or both False).

#### Complete Truth Table Reference

| $P$ | $Q$ | $\neg P$ | $P \land Q$ | $P \lor Q$ | $P \to Q$ | $P \leftrightarrow Q$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **T** | **T** | F | T | T | T | T |
| **T** | **F** | F | F | T | **F** | F |
| **F** | **T** | T | F | T | T | F |
| **F** | **F** | T | F | F | T | T |

#### Operator Precedence (Order of Evaluation)
From highest priority to lowest priority:
$$\neg \quad > \quad \land \quad > \quad \lor \quad > \quad \to \quad > \quad \leftrightarrow$$
When in doubt, always use parentheses!

---

### E. Translating English Statements into Propositional Logic

Many GATE questions test whether you can accurately translate tricky English phrasing into logic. Let $P =$ "You study hard" and $Q =$ "You pass GATE".

| English Phrasing | Logical Translation | Why / Trap to Watch Out For |
| :--- | :--- | :--- |
| "If $P$, then $Q$." | $P \to Q$ | Standard implication |
| "$P$ implies $Q$." / "$Q$ if $P$." | $P \to Q$ | Notice "$Q$ if $P$" means "If $P$, then $Q$"! |
| "$P$ **only if** $Q$." | $P \to Q$ | **Classic Trap!** "$P$ only if $Q$" means $P$ cannot happen without $Q$ ($P \to Q$), NOT $Q \to P$! |
| "$P$ is **sufficient** for $Q$." | $P \to Q$ | Knowing $P$ is enough to guarantee $Q$ |
| "$Q$ is **necessary** for $P$." | $P \to Q$ | $P$ cannot be true without $Q$ being true |
| "$P$ **unless** $Q$." | $\neg Q \to P$ (equiv. $P \lor Q$) | If $Q$ does not happen, $P$ happens |
| "$P$ if and only if $Q$." / "$P$ is necessary and sufficient for $Q$." | $P \leftrightarrow Q$ | Equivalent to $(P \to Q) \land (Q \to P)$ |

#### Related Conditionals for $P \to Q$:
- **Converse:** $Q \to P$ *(NOT equivalent to $P \to Q$!)*
- **Inverse:** $\neg P \to \neg Q$ *(NOT equivalent to $P \to Q$!)*
- **Contrapositive:** $\neg Q \to \neg P$ *(**ALWAYS equivalent** to $P \to Q$!)*

---

### F. Tautology, Contradiction, Contingency, Satisfiability, and Equivalence

1. **Interpretation (Model):** An assignment of True/False values to every propositional variable in a formula. With $n$ variables, there are $2^n$ possible interpretations.
2. **Tautology (Valid Formula):** A formula that is **True under ALL** possible interpretations (e.g., $P \lor \neg P$).
3. **Contradiction (Unsatisfiable Formula):** A formula that is **False under ALL** possible interpretations (e.g., $P \land \neg P$).
4. **Contingency:** A formula that is True under *some* interpretations and False under *others* (e.g., $P \land Q$).
5. **Satisfiable:** A formula that is **True under AT LEAST ONE** interpretation. (Both tautologies and contingencies are satisfiable; only contradictions are unsatisfiable.)
6. **Logical Equivalence ($A \equiv B$):** Two formulas $A$ and $B$ are logically equivalent if they have the **exact same truth value under every interpretation** (equivalently, $A \leftrightarrow B$ is a tautology).

#### Complete Logical Equivalence Reference Table

| Law Name | Equivalence |
| :--- | :--- |
| **Identity Laws** | $P \land T \equiv P$, $\quad P \lor F \equiv P$ |
| **Domination Laws** | $P \lor T \equiv T$, $\quad P \land F \equiv F$ |
| **Idempotent Laws** | $P \lor P \equiv P$, $\quad P \land P \equiv P$ |
| **Double Negation** | $\neg(\neg P) \equiv P$ |
| **Commutative Laws** | $P \lor Q \equiv Q \lor P$, $\quad P \land Q \equiv Q \land P$ |
| **Associative Laws** | $(P \lor Q) \lor R \equiv P \lor (Q \lor R)$, $\quad (P \land Q) \land R \equiv P \land (Q \land R)$ |
| **Distributive Laws** | $P \land (Q \lor R) \equiv (P \land Q) \lor (P \land R)$<br>$P \lor (Q \land R) \equiv (P \lor Q) \land (P \lor R)$ |
| **De Morgan's Laws** | $\neg(P \land Q) \equiv \neg P \lor \neg Q$<br>$\neg(P \lor Q) \equiv \neg P \land \neg Q$ |
| **Absorption Laws** | $P \lor (P \land Q) \equiv P$, $\quad P \land (P \lor Q) \equiv P$ |
| **Implication Elimination** | $P \to Q \equiv \neg P \lor Q$ |
| **Contrapositive** | $P \to Q \equiv \neg Q \to \neg P$ |
| **Biconditional Elimination** | $P \leftrightarrow Q \equiv (P \to Q) \land (Q \to P)$ |

---

### G. Logical Inference and Inference Rules

- **Entailment ($\text{KB} \models \alpha$):** A knowledge base $\text{KB}$ **entails** a sentence $\alpha$ if, in **every** interpretation where $\text{KB}$ is True, $\alpha$ is also True.
  - *Connection to Satisfiability:* $\text{KB} \models \alpha$ if and only if $(\text{KB} \land \neg \alpha)$ is **unsatisfiable** (proof by contradiction / refutation!).
- **Inference ($\text{KB} \vdash \alpha$):** Deriving $\alpha$ from $\text{KB}$ using syntactic **inference rules**. An inference rule is **sound** if it only derives entailed sentences, and **complete** if it can derive *every* entailed sentence.

#### Standard Inference Rules

| Rule Name | Premises | Conclusion | Example |
| :--- | :--- | :--- | :--- |
| **Modus Ponens** | $P \to Q$, $\quad P$ | $Q$ | If it rains, ground is wet. It rains. $\therefore$ Ground is wet. |
| **Modus Tollens** | $P \to Q$, $\quad \neg Q$ | $\neg P$ | If it rains, ground is wet. Ground is NOT wet. $\therefore$ It did not rain. |
| **Hypothetical Syllogism** | $P \to Q$, $\quad Q \to R$ | $P \to R$ | Chain rule for implications. |
| **Disjunctive Syllogism** | $P \lor Q$, $\quad \neg P$ | $Q$ | Either A or B. Not A. $\therefore$ B. |
| **And-Elimination** | $P \land Q$ | $P$ (and $Q$) | Both hold $\implies$ each holds. |
| **Resolution** | $P \lor Q$, $\quad \neg P \lor R$ | $Q \lor R$ | Complementary literals $P$ and $\neg P$ cancel out! |

#### Worked Example: Proving an Argument Using Inference Rules
Suppose we are given:
1. $P \to Q$
2. $Q \to R$
3. $\neg R$
4. $P \lor S$

Prove $S$:
- Step 1: From (1) and (2) by **Hypothetical Syllogism**, derive $P \to R$.
- Step 2: From $P \to R$ and (3) $\neg R$ by **Modus Tollens**, derive $\neg P$.
- Step 3: From (4) $P \lor S$ and $\neg P$ by **Disjunctive Syllogism**, derive **$S$**. $\blacksquare$

---

## 6. Predicate Logic (First-Order Logic)

### A. Introduction

Suppose we want to represent the simple fact: *"All humans are mortal."*  
In **Propositional Logic**, we cannot talk about *objects* ("humans") or *properties* ("is mortal") in general. We would need separate variables for every person: $\text{Human\_Alice} \to \text{Mortal\_Alice}$, $\text{Human\_Bob} \to \text{Mortal\_Bob}$, and so on—infinitely many rules!

**Predicate Logic** (also called **First-Order Logic (FOL)**) solves this by breaking statements down into **objects**, **properties/relations (predicates)**, **functions**, and **quantifiers** ("for all", "there exists").

### B. Formal Building Blocks of Predicate Logic

1. **Domain of Discourse ($D$):** The non-empty set of all objects we are talking about (e.g., all people, all integers, all cities).
2. **Constants:** Specific named objects in the domain (e.g., `alice`, `bob`, `0`, `delhi`).
3. **Variables:** Placeholders that stand for arbitrary objects in the domain (e.g., $x, y, z$).
4. **Functions:** Map objects to other objects (e.g., $\text{MotherOf}(x)$, $\text{Plus}(x, y)$). A function returns an **object**, not a True/False value!
5. **Predicates:** Express properties of objects or relationships between objects. A predicate returns **True or False**.
   - Unary predicate (1 argument): $\text{Human}(x)$ — "$x$ is a human."
   - Binary predicate (2 arguments): $\text{Loves}(x, y)$ — "$x$ loves $y$."
   - Note: A predicate with concrete constants, like $\text{Human}(\text{alice})$, is a proposition (True or False).

### C. Quantifiers, Scope, and Free vs. Bound Variables

To express statements about *all* or *some* objects in the domain without listing them one by one, we use two **quantifiers**:

1. **Universal Quantifier ($\forall x \, P(x)$):** "For **all** $x$ in the domain, $P(x)$ is True."
   - Equivalent to a giant conjunction: $P(a_1) \land P(a_2) \land P(a_3) \land \dots$
   - False if there is **even one** counterexample $x$ where $P(x)$ is False.
2. **Existential Quantifier ($\exists x \, P(x)$):** "**There exists at least one** $x$ in the domain such that $P(x)$ is True."
   - Equivalent to a giant disjunction: $P(a_1) \lor P(a_2) \lor P(a_3) \lor \dots$
   - True if **at least one** object makes $P(x)$ True.

#### Scope, Free Variables, and Bound Variables
- The **scope** of a quantifier is the sub-formula to which the quantifier applies (indicated by parentheses).
- A variable $x$ is **bound** if it falls inside the scope of $\forall x$ or $\exists x$.
- A variable is **free** if it is *not* bound by any quantifier.
- *Example:* In $\forall x \, (\text{Loves}(x, y))$, $x$ is **bound** by $\forall x$, while $y$ is **free**. A formula with no free variables is called a **closed sentence** (and has a definite True/False value in a given interpretation).

---

### D. Quantifier Negation (De Morgan's Laws for Quantifiers)

Negating a quantifier flips it to the opposite quantifier and pushes the $\neg$ inside:
$$\neg (\forall x \, P(x)) \equiv \exists x \, \neg P(x)$$
$$\neg (\exists x \, P(x)) \equiv \forall x \, \neg P(x)$$

*Intuition:*
- "It is NOT true that all students passed" $\equiv$ "There exists at least one student who did NOT pass."
- "There does NOT exist a student who cheated" $\equiv$ "All students did NOT cheat."

---

### E. Nested Quantifiers (Order Matters!)

When two quantifiers appear together:
- **Same quantifier:** Order does **not** matter:
  - $\forall x \forall y \, P(x, y) \equiv \forall y \forall x \, P(x, y)$
  - $\exists x \exists y \, P(x, y) \equiv \exists y \exists x \, P(x, y)$
- **Mixed quantifiers ($\forall$ and $\exists$):** Order **MATTERS DRAMATICALLY!**
  Let $\text{Loves}(x, y)$ mean "$x$ loves $y$":
  - $\forall x \exists y \, \text{Loves}(x, y)$: "For every person $x$, there is *someone* $y$ (possibly different for each $x$) whom $x$ loves." (*Everyone loves somebody.*)
  - $\exists y \forall x \, \text{Loves}(x, y)$: "There is *one specific person* $y$ such that every person $x$ loves $y$." (*There is somebody whom everyone loves.*)
  - Notice that $\exists y \forall x \, P(x, y) \implies \forall x \exists y \, P(x, y)$, **but the converse is NOT true!**

---

### F. Translating Natural Language into Predicate Logic (Classic GATE Traps!)

| English Sentence | Correct Translation | Common Mistake (WRONG!) |
| :--- | :--- | :--- |
| "All humans are mortal." | $\forall x \, (\text{Human}(x) \to \text{Mortal}(x))$ | $\forall x \, (\text{Human}(x) \land \text{Mortal}(x))$ *(This wrongly says EVERYTHING in the universe is a human!)* |
| "Some students are smart." | $\exists x \, (\text{Student}(x) \land \text{Smart}(x))$ | $\exists x \, (\text{Student}(x) \to \text{Smart}(x))$ *(This is vacuously True if there is just ONE non-student in the universe!)* |
| "No bird can swim." | $\forall x \, (\text{Bird}(x) \to \neg \text{Swims}(x))$ or $\neg \exists x \, (\text{Bird}(x) \land \text{Swims}(x))$ | $\neg \forall x \, (\text{Bird}(x) \to \text{Swims}(x))$ *(This only means "Not all birds swim", i.e., some might!)* |

> **Golden Rule for GATE Translation:**  
> - **$\forall$ pairs naturally with $\to$** (restricting the universal claim to the subset).  
> - **$\exists$ pairs naturally with $\land$** (asserting an object has both properties).

---

### G. Basic Logical Inference in Predicate Logic

To apply propositional inference rules (like Modus Ponens) to quantified sentences, we use **instantiation** and **generalization** rules:

1. **Universal Instantiation (UI):** From $\forall x \, P(x)$, we can infer $P(c)$ for **any** constant $c$ (or ground term) in the domain.
   - *Example:* From $\forall x \, (\text{Human}(x) \to \text{Mortal}(x))$, infer $\text{Human}(\text{Socrates}) \to \text{Mortal}(\text{Socrates})$.
2. **Existential Instantiation (EI):** From $\exists x \, P(x)$, we can infer $P(k)$ for a **brand-new constant $k$** (called a **Skolem constant**) that has not appeared anywhere else in the knowledge base.
3. **Existential Generalization (EG):** From $P(c)$ for a specific constant $c$, we can infer $\exists x \, P(x)$.
4. **Universal Generalization (UG):** If $P(x)$ is proved for an *arbitrary* (unrestricted) $x$, we can infer $\forall x \, P(x)$.

**Unification (Brief Intuition):** When matching two predicate expressions like $\text{Knows}(\text{John}, x)$ and $\text{Knows}(\text{John}, \text{Jane})$, **unification** finds the substitution $\{x / \text{Jane}\}$ that makes them identical so inference rules (like Generalized Modus Ponens) can fire.

---

### H. Propositional Logic vs. Predicate Logic: Clear Comparison

| Feature | Propositional Logic | Predicate Logic (First-Order Logic) |
| :--- | :--- | :--- |
| **Basic Unit** | Atomic propositions ($P, Q$) | Objects, predicates $P(x)$, functions $f(x)$ |
| **Expressive Power** | Cannot express properties of objects or general rules | Expresses objects, relations, and general rules via $\forall, \exists$ |
| **Quantifiers** | None | Universal ($\forall$) and Existential ($\exists$) |
| **Decidability of Validity** | **Decidable** (truth tables always terminate in $2^n$ rows) | **Semi-decidable** (valid formulas can be proved, but invalid ones may run forever in infinite domains) |
| **Example** | $R \to W$ ("If it rains, ground is wet") | $\forall x \, (\text{Human}(x) \to \text{Mortal}(x))$ |

---
## 7. Reasoning Under Uncertainty

### A. Introduction

In pure logic, every statement is either **100% True** or **100% False**. Unfortunately, the real world is messy:
- A medical test can give a false positive or false negative.
- A self-driving car's camera can be partially blocked by fog (**partial observability**).
- A rule like "If a patient has a cavity, they have a toothache" is not always true—some cavities do not hurt yet, and some toothaches are caused by gum disease, not cavities (**uncertainty / nondeterminism**).

If we tried to write a strict logical rule for every possible exception, the knowledge base would become impossibly huge and brittle. Instead, AI uses **probability theory** to represent *degrees of belief* between $0$ and $1$, and **Bayesian Networks** to represent complex probability distributions compactly.

### B. Prerequisites: Essential Probability Rules

If you are rusty on probability, here are the four rules we will use repeatedly in Sections 7, 8, and 9:

1. **Random Variable:** A variable (like $R$ for Rain) that can take values from a domain (e.g., $\{T, F\}$ or $\{+r, -r\}$). We write $P(R = T)$ or $P(+r)$ for the probability that $R$ is True.
2. **Conditional Probability:** The probability of $A$ given that we know $B$ is true:
   $$P(A \mid B) = \frac{P(A, B)}{P(B)} \quad (\text{provided } P(B) > 0)$$
   Here $P(A, B)$ means $P(A \land B)$, the **joint probability** of $A$ and $B$.
3. **Product Rule & Chain Rule:** Rearranging the definition gives $P(A, B) = P(A \mid B) P(B)$. Extending to $n$ variables $X_1, \dots, X_n$:
   $$P(X_1, X_2, \dots, X_n) = \prod_{i=1}^{n} P(X_i \mid X_1, \dots, X_{i-1})$$
4. **Marginalization (Sum Rule):** To eliminate a variable $B$ from a joint distribution $P(A, B)$, sum over all possible values $b$ of $B$:
   $$P(A) = \sum_{b} P(A, B = b)$$
5. **Bayes' Theorem:**
   $$P(A \mid B) = \frac{P(B \mid A) P(A)}{P(B)}$$

---

### C. Why Naive Joint Distributions Fail, and How Bayesian Networks Help

Suppose we have $n = 20$ binary random variables (e.g., 20 symptoms and diseases). To store the full **Joint Probability Distribution (JPD)** $P(X_1, X_2, \dots, X_{20})$ as a giant table, we would need $2^{20} - 1 \approx 1{,}048{,}575$ numbers! For $n = 100$ variables, $2^{100}$ is more than the number of atoms in the observable universe.

**Why don't we actually need $2^n - 1$ numbers?**  
Because in the real world, **most variables do not directly influence every other variable!** A toothache is directly caused by a cavity, not by whether it rained in Tokyo today. **Bayesian Networks** exploit **conditional independence** to factorize a massive joint distribution into small, local tables.

---

### D. Formal Definition of a Bayesian Network

A **Bayesian Network** (also called a **Belief Network** or **Bayes Net**) has two components:

1. **A Directed Acyclic Graph (DAG):**
   - **Nodes:** Each node represents a random variable $X_i$.
   - **Directed Edges ($X \to Y$):** An arrow from $X$ to $Y$ represents a direct probabilistic dependency ($X$ is a **parent** of $Y$; informally, "$X$ directly influences $Y$").
   - **Acyclic:** There are **no directed cycles** (you cannot follow arrows and return to the same node).

2. **Conditional Probability Tables (CPTs):**
   - Each node $X_i$ has a **CPT** specifying $P(X_i \mid \text{Parents}(X_i))$ for every possible combination of values of its parents.
   - If a node has **no parents**, its CPT is simply its **prior probability** distribution $P(X_i)$.

#### The Fundamental Factorization Formula (Chain Rule for BNs)
In a Bayesian network, each node $X_i$ is **conditionally independent of all its non-descendants, given its parents $\text{Parents}(X_i)$**. As a result, the full joint probability distribution is simply the **product of all CPTs**:
$$P(X_1, X_2, \dots, X_n) = \prod_{i=1}^{n} P(X_i \mid \text{Parents}(X_i))$$

#### Parameter Count Example
Suppose a Bayesian network has 5 binary variables: $B$ (Burglary), $E$ (Earthquake), $A$ (Alarm), $J$ (JohnCalls), $M$ (MaryCalls):
```
    [B]       [E]
      \       /
       v     v
         [A]
        /   \
       v     v
     [J]     [M]
```
- Full JPD without independence: $2^5 - 1 = 31$ independent parameters.
- Bayesian Network CPTs:
  - $P(B)$: $1$ parameter (since $P(\neg B) = 1 - P(B)$)
  - $P(E)$: $1$ parameter
  - $P(A \mid B, E)$: $2^2 = 4$ parameters (one for each of the 4 combinations of $B, E$)
  - $P(J \mid A)$: $2$ parameters
  - $P(M \mid A)$: $2$ parameters
  - **Total parameters:** $1 + 1 + 4 + 2 + 2 = \mathbf{10}$ parameters! (In larger networks with 100 variables and max 3 parents each, this drops from $2^{100}$ to $\le 100 \times 2^3 = 800$!)

And the joint probability of any complete assignment (say $B=T, E=F, A=T, J=T, M=F$) is simply:
$$P(+b, -e, +a, +j, -m) = P(+b) \cdot P(-e) \cdot P(+a \mid +b, -e) \cdot P(+j \mid +a) \cdot P(-m \mid +a)$$

---

### E. Marginal Independence vs. Conditional Independence vs. Conditional Dependence

This is one of the **most frequently tested conceptual topics in GATE DA**. Let us understand all three ideas with crystal clarity.

#### 1. Marginal (Unconditional) Independence: $X \perp Y$
Two variables $X$ and $Y$ are **marginally independent** if knowing the value of $Y$ tells you nothing about $X$ (when nothing else is observed):
$$P(X, Y) = P(X) P(Y) \quad \Longleftrightarrow \quad P(X \mid Y) = P(X)$$

#### 2. Conditional Independence: $X \perp Y \mid Z$
Two variables $X$ and $Y$ are **conditionally independent given $Z$** if, **once we know the value of $Z$**, knowing $Y$ gives us **no additional information** about $X$:
$$P(X, Y \mid Z) = P(X \mid Z) P(Y \mid Z) \quad \Longleftrightarrow \quad P(X \mid Y, Z) = P(X \mid Z)$$

#### 3. Conditional Dependence ("Explaining Away")
Two variables $X$ and $Y$ that are **marginally independent** ($X \perp Y$) can become **dependent** when a common effect $Z$ is observed ($X \not\perp Y \mid Z$)!

---

### F. The Three Canonical Bayesian Network Structures (With Diagrams & Intuition)

Every complex Bayesian network is built from just **three basic 3-node patterns**. Mastering these three patterns tells you immediately whether any two variables are independent or dependent!

#### Pattern 1: Causal Chain ($X \to Z \to Y$)
```
    [X] ---> [Z] ---> [Y]
  (Rain)   (Wet)   (Slippery)
```
- *Example:* Rain ($X$) makes the road Wet ($Z$), which makes the road Slippery ($Y$).
- **Are $X$ and $Y$ marginally independent?** **No!** If it rains ($X$), the road is more likely to be slippery ($Y$). So $X \not\perp Y$.
- **Are $X$ and $Y$ conditionally independent given $Z$?** **Yes!** Once you *already know* the road is Wet ($Z = T$), knowing whether it rained ($X$) does not change the probability that the road is Slippery ($Y$)! The middle node $Z$ **blocks** the path between $X$ and $Y$.
- **Verdict:** $X \perp Y \mid Z$, but $X \not\perp Y$.

#### Pattern 2: Common Cause / Fork ($X \leftarrow Z \to Y$)
```
           [Z]  (Flu)
          /   \
         v     v
       [X]     [Y]
    (Fever)  (Cough)
```
- *Example:* Flu ($Z$) causes both Fever ($X$) and Cough ($Y$).
- **Are $X$ and $Y$ marginally independent?** **No!** If a patient has a Fever ($X$), they are more likely to have the Flu ($Z$), which makes Cough ($Y$) more likely! So $X \not\perp Y$.
- **Are $X$ and $Y$ conditionally independent given $Z$?** **Yes!** Once you *know for sure* whether the patient has the Flu ($Z$), Fever ($X$) and Cough ($Y$) become independent! Again, observing the common cause $Z$ **blocks** the path.
- **Verdict:** $X \perp Y \mid Z$, but $X \not\perp Y$.

#### Pattern 3: Common Effect / Collider / V-Structure ($X \to Z \leftarrow Y$)
```
    [X]             [Y]
 (Burglary)    (Earthquake)
      \             /
       v           v
            [Z]
          (Alarm)
```
- *Example:* Either a Burglary ($X$) or an Earthquake ($Y$) can trigger the house Alarm ($Z$).
- **Are $X$ and $Y$ marginally independent?** **Yes!** Burglaries and earthquakes are completely unrelated natural/criminal events. Knowing a burglary happened tells you nothing about whether an earthquake happened. So **$X \perp Y$**!
- **Are $X$ and $Y$ conditionally independent given $Z$?** **NO! They become DEPENDENT!**
  - *Why? ("Explaining Away"):* Suppose the **Alarm goes off ($Z = T$)**. Now you know either a burglary or an earthquake (or both) likely occurred. If you then turn on the TV and learn **an Earthquake just happened ($Y = T$)**, the earthquake *explains away* why the alarm rang, so the probability of a Burglary ($X = T$) **drops sharply**!
  - Therefore, $P(X \mid Z, Y) \neq P(X \mid Z)$. Observing the collider $Z$ (or any descendant of $Z$) **opens** the path between $X$ and $Y$!
- **Verdict:** $X \perp Y$, **but $X \not\perp Y \mid Z$** (conditional dependence!).

#### Summary Table: Independence in the Three Canonical Structures

| Structure | Diagram | Unconditional ($Z$ unobserved) | Conditional ($Z$ observed) |
| :--- | :--- | :--- | :--- |
| **Chain** | $X \to Z \to Y$ | Dependent ($X \not\perp Y$) | **Independent** ($X \perp Y \mid Z$) |
| **Common Cause (Fork)** | $X \leftarrow Z \to Y$ | Dependent ($X \not\perp Y$) | **Independent** ($X \perp Y \mid Z$) |
| **Common Effect (Collider)** | $X \to Z \leftarrow Y$ | **Independent** ($X \perp Y$) | Dependent ($X \not\perp Y \mid Z$) — *Explaining Away!* |

*(Supporting Enrichment — **d-separation**: In general, a path between $X$ and $Y$ in a DAG is **blocked** by a set of observed nodes $E$ if at least one triple on the path is (a) a Chain or Fork whose middle node IS in $E$, or (b) a Collider whose middle node AND all of its descendants are NOT in $E$. If **every** undirected path between $X$ and $Y$ is blocked by $E$, then $X$ and $Y$ are **d-separated** given $E$, guaranteeing $X \perp Y \mid E$.)*

---
## 8. Exact Inference Through Variable Elimination

### A. Introduction

Once we have built a Bayesian Network, we want to use it to answer questions (**probabilistic inference**). For example: *"Given that the grass is wet, what is the exact probability that it rained?"*

To answer a query, we partition all variables in the network into three groups:
1. **Query variables ($Q$):** The variables whose probability distribution we want to compute (e.g., $R$ for Rain).
2. **Evidence variables ($E$):** The variables whose values we have observed (e.g., $W = +w$ for Grass Wet).
3. **Hidden variables ($H$):** All remaining variables in the network that are neither queried nor observed (e.g., $S$ for Sprinkler).

Our goal is to compute the **posterior probability distribution** $P(Q \mid E = e)$:
$$P(Q \mid e) = \frac{P(Q, e)}{P(e)} = \alpha \sum_{h} P(Q, e, h)$$
where $\alpha = \frac{1}{P(e)}$ is the **normalization constant** that makes the probabilities of all values of $Q$ sum to $1$.

#### Why Naive Enumeration is Too Slow
If we compute $\sum_h P(Q, e, h)$ by summing over every combination of hidden variables in the full joint distribution, we repeat the same multiplications over and over again! **Variable Elimination (VE)** speeds this up dramatically by:
1. Representing each CPT as a **factor**,
2. **Restricting** factors to the observed evidence $E = e$,
3. Eliminating hidden variables **one by one** (multiplying only the factors that mention that variable, and then summing that variable out immediately),
4. Multiplying the remaining factors and **normalizing**.

---

### B. Formal Building Blocks: Factors and Factor Operations

#### 1. What is a Factor?
A **factor** $f(X_1, \dots, X_k)$ is simply a multi-dimensional table (array) that maps every assignment of its variables $(X_1, \dots, X_k)$ to a non-negative real number.
- A CPT $P(B \mid A)$ is a factor $f(A, B)$.
- When evidence $E = e$ is observed, we **restrict** any factor containing $E$ by keeping only the rows where $E = e$ (removing $E$ from the factor's variable list).

#### 2. Pointwise Product (Factor Multiplication): $f_1 \times f_2$
To multiply two factors $f_1(X, Y)$ and $f_2(Y, Z)$ that share variable(s) $Y$:
- The resulting factor $f_3(X, Y, Z)$ is defined over the **union** of their variables $\{X, Y, Z\}$.
- For each assignment $(x, y, z)$, we simply multiply the matching entries:
  $$f_3(x, y, z) = f_1(x, y) \cdot f_2(y, z)$$

#### 3. Summing Out (Marginalizing) a Variable: $\sum_y f(X, Y)$
To eliminate a variable $Y$ from a factor $f(X, Y)$:
- The resulting factor $f'(X)$ contains all variables of $f$ **except** $Y$.
- For each assignment $x$, add up the entries for all possible values of $Y$:
  $$f'(x) = \sum_{y} f(x, y) = f(x, +y) + f(x, -y)$$

---

### C. Complete Numerical Worked Example of Variable Elimination

Consider a 3-node Bayesian Network: **Rain ($R$)** $\to$ **Sprinkler ($S$)** $\to$ **WetGrass ($W$)**, where $R$ also directly causes $W$:

```
        [R] (Rain)
       /   \
      v     v
    [S] --> [W]
(Sprinkler) (WetGrass)
```

All variables are binary: $+r / -r$, $+s / -s$, $+w / -w$.

**CPTs:**
1. **$P(R)$:** $\quad P(+r) = 0.2, \quad P(-r) = 0.8$
2. **$P(S \mid R)$:**
   - $P(+s \mid +r) = 0.01, \quad P(-s \mid +r) = 0.99$
   - $P(+s \mid -r) = 0.40, \quad P(-s \mid -r) = 0.60$
3. **$P(W \mid R, S)$:**
   - $P(+w \mid +r, +s) = 0.99$
   - $P(+w \mid +r, -s) = 0.80$
   - $P(+w \mid -r, +s) = 0.90$
   - $P(+w \mid -r, -s) = 0.00$
   *(Note: $P(-w \mid \dots) = 1 - P(+w \mid \dots)$, though we won't even need $-w$ if evidence is $+w$!)*

**Query:** Compute **$P(R \mid W = +w)$** using Variable Elimination.
- Query variable: $Q = R$
- Evidence variable: $E = \{W = +w\}$
- Hidden variable: $H = \{S\}$

Let's execute **every single step** without skipping anything:

#### Step 1: Construct Initial Factors from CPTs
- $f_1(R) = P(R)$:

| $R$ | $f_1(R)$ |
| :---: | :---: |
| $+r$ | $0.2$ |
| $-r$ | $0.8$ |

- $f_2(R, S) = P(S \mid R)$:

| $R$ | $S$ | $f_2(R, S)$ |
| :---: | :---: | :---: |
| $+r$ | $+s$ | $0.01$ |
| $+r$ | $-s$ | $0.99$ |
| $-r$ | $+s$ | $0.40$ |
| $-r$ | $-s$ | $0.60$ |

- $f_3(R, S, W) = P(W \mid R, S)$

#### Step 2: Restrict Factors to Evidence ($W = +w$)
Only $f_3$ mentions $W$. Keeping only the rows where $W = +w$ gives a new 2-variable factor $f_3'(R, S)$:

| $R$ | $S$ | $f_3'(R, S) = P(+w \mid R, S)$ |
| :---: | :---: | :---: |
| $+r$ | $+s$ | $0.99$ |
| $+r$ | $-s$ | $0.80$ |
| $-r$ | $+s$ | $0.90$ |
| $-r$ | $-s$ | $0.00$ |

#### Step 3: Eliminate Hidden Variable $S$
Which current factors mention $S$? Both $f_2(R, S)$ and $f_3'(R, S)$!
- **3a. Multiply $f_2(R, S) \times f_3'(R, S)$** to get $f_4(R, S)$:
  - $(+r, +s)$: $0.01 \times 0.99 = 0.0099$
  - $(+r, -s)$: $0.99 \times 0.80 = 0.7920$
  - $(-r, +s)$: $0.40 \times 0.90 = 0.3600$
  - $(-r, -s)$: $0.60 \times 0.00 = 0.0000$

- **3b. Sum out $S$ from $f_4(R, S)$** to get $f_5(R) = \sum_S f_4(R, S)$:
  - For $+r$: $f_5(+r) = 0.0099 + 0.7920 = 0.8019$
  - For $-r$: $f_5(-r) = 0.3600 + 0.0000 = 0.3600$

| $R$ | $f_5(R)$ |
| :---: | :---: |
| $+r$ | $0.8019$ |
| $-r$ | $0.3600$ |

#### Step 4: Multiply Remaining Factors Over Query Variable $R$
The remaining factors are $f_1(R)$ and $f_5(R)$. Multiply them pointwise to get $f_6(R) = P(R, +w)$:
- For $+r$: $f_6(+r) = f_1(+r) \cdot f_5(+r) = 0.2 \times 0.8019 = \mathbf{0.16038}$
- For $-r$: $f_6(-r) = f_1(-r) \cdot f_5(-r) = 0.8 \times 0.3600 = \mathbf{0.28800}$

*(Notice: The sum $0.16038 + 0.28800 = 0.44838$ is the exact marginal probability $P(W = +w)$!)*

#### Step 5: Normalize to Get $P(R \mid W = +w)$
Divide each entry of $f_6(R)$ by the sum $Z = 0.16038 + 0.28800 = 0.44838$:
$$P(+r \mid +w) = \frac{0.16038}{0.44838} \approx \mathbf{0.3577}$$
$$P(-r \mid +w) = \frac{0.28800}{0.44838} \approx \mathbf{0.6423}$$
Check: $0.3577 + 0.6423 = 1.0000$.

---

### D. Elimination Order and Computational Considerations

- **Does elimination order affect the final answer?** **No!** Because addition and multiplication commute/associate appropriately, *any* elimination order gives the exact same final probabilities.
- **Does elimination order affect speed and memory?** **YES, hugely!**
  - When we multiply all factors mentioning variable $X$, we create a temporary factor whose size is exponential in the number of variables in that factor.
  - A **good ordering** (eliminating leaf/low-degree variables first, or using the **min-fill / min-degree** heuristic) keeps intermediate factors small.
  - A **bad ordering** (eliminating a highly connected hub node first!) can create a giant factor containing almost every variable in the network!
- **Worst-Case Complexity:**
  - For **polytrees** (singly connected networks with at most one undirected path between any two nodes), Variable Elimination runs in **linear time** in the size of the network!
  - For general multiply-connected networks, exact inference is **NP-hard** (specifically #P-hard), and VE's complexity is exponential in the **treewidth** (induced width) of the graph under the chosen ordering.

---

## 9. Approximate Inference Through Sampling

### A. Introduction

When a Bayesian network has hundreds of variables and many loops (high treewidth), **exact inference** (like Variable Elimination) becomes exponentially slow and runs out of memory.

**Approximate inference** trades a tiny bit of accuracy for massive speed by using **random sampling (Monte Carlo simulation)**: instead of computing exact sums over all hidden states, we **generate random samples** from the network and estimate probabilities by **counting frequencies**—just like flipping a coin 1,000 times to estimate its bias.

By the **Law of Large Numbers**, as the number of samples $N \to \infty$, the sample frequency converges to the true probability.

---

### B. Prior Sampling (Direct Sampling)

#### How It Works
Sample every variable in **topological order** (parents before children):
1. For each variable $X_i$ in topological order:
   - Look up the already-sampled values of $\text{Parents}(X_i)$.
   - Draw a random value $x_i$ according to the conditional distribution $P(X_i \mid \text{parents}(X_i))$.
2. One full pass produces one complete sample $(x_1, x_2, \dots, x_n)$ drawn from the **exact joint distribution** $P(X_1, \dots, X_n)$.

#### Estimating Probabilities
To estimate $P(Q = q)$ from $N$ samples:
$$\hat{P}(Q = q) = \frac{\text{Number of samples where } Q = q}{N}$$
- **Limitation for Conditional Queries $P(Q \mid e)$:** If we want $P(Q \mid e)$ and the evidence $e$ is rare (e.g., $P(e) = 0.001$), almost none of our samples will match $e$.

---

### C. Rejection Sampling

#### How It Works
Rejection sampling uses Prior Sampling to answer a conditional query $P(Q \mid E = e)$:
1. Generate $N$ complete samples using **Prior Sampling**.
2. **Reject (discard)** every sample where the evidence variables do **not** match $E = e$.
3. Among the remaining $N_e$ **accepted** samples, count how many have $Q = q$:
   $$\hat{P}(Q = q \mid e) = \frac{\text{Count}(Q = q, E = e)}{\text{Count}(E = e)}$$

#### Small Numerical Example (Rejection Sampling)
Suppose we want to estimate $P(+r \mid +w)$ in our Rain–Sprinkler–WetGrass network and we draw $N = 10$ prior samples:
1. $(-r, -s, -w)$ $\to$ **Reject** ($W \neq +w$)
2. $(-r, +s, +w)$ $\to$ Accept ($R = -r$)
3. $(+r, -s, +w)$ $\to$ Accept ($R = +r$)
4. $(-r, -s, -w)$ $\to$ **Reject**
5. $(-r, -s, -w)$ $\to$ **Reject**
6. $(-r, +s, +w)$ $\to$ Accept ($R = -r$)
7. $(+r, -s, +w)$ $\to$ Accept ($R = +r$)
8. $(-r, -s, -w)$ $\to$ **Reject**
9. $(-r, +s, +w)$ $\to$ Accept ($R = -r$)
10. $(-r, -s, -w)$ $\to$ **Reject**

Out of 10 samples, 5 were rejected and 5 were accepted ($+w$). Among the 5 accepted, 2 had $+r$ and 3 had $-r$:
$$\hat{P}(+r \mid +w) = \frac{2}{5} = 0.40$$
- **Main Weakness:** If $P(e)$ is very small (e.g., $0.0001$), **99.99% of samples are thrown away!**

---

### D. Likelihood Weighting

#### Intuition and How It Works
Why waste time generating samples that don't match the evidence $E = e$? **Likelihood Weighting** **fixes** every evidence variable to its observed value $e$, and samples **only** the non-evidence variables!

Wait—if we force $E = e$, the sample is no longer drawn from the true joint distribution! To correct for this bias, we give each sample a **weight $w$** equal to the product of the conditional probabilities of each evidence variable given its sampled parents:
1. Initialize weight $w = 1.0$.
2. For each variable $X_i$ in **topological order**:
   - **If $X_i$ is an evidence variable** (fixed to $x_i$):
     - Set $X_i = x_i$ (do not sample it).
     - Multiply weight: $w \leftarrow w \times P(X_i = x_i \mid \text{parents}(X_i))$.
   - **If $X_i$ is NOT an evidence variable**:
     - Sample $X_i$ randomly from $P(X_i \mid \text{parents}(X_i))$.
3. Estimate $P(Q = q \mid e)$ by taking the **weighted average**:
   $$\hat{P}(Q = q \mid e) = \frac{\sum_{\text{samples with } Q=q} w_i}{\sum_{\text{all samples}} w_i}$$

#### Small Numerical Example (Likelihood Weighting)
Using the same Rain–Sprinkler–WetGrass network with evidence $W = +w$:
- **Sample 1:**
  - Sample $R$ from $P(R)$ $\to$ get $-r$.
  - Sample $S$ from $P(S \mid -r)$ $\to$ get $+s$.
  - $W$ is evidence ($+w$): weight $w_1 = P(+w \mid -r, +s) = 0.90$.
  - Sample 1 is $(-r, +s, +w)$ with weight **$0.90$**.
- **Sample 2:**
  - Sample $R$ $\to$ get $+r$.
  - Sample $S$ from $P(S \mid +r)$ $\to$ get $-s$.
  - $W$ is evidence ($+w$): weight $w_2 = P(+w \mid +r, -s) = 0.80$.
  - Sample 2 is $(+r, -s, +w)$ with weight **$0.80$**.
- **Sample 3:**
  - Sample $R$ $\to$ get $-r$.
  - Sample $S$ from $P(S \mid -r)$ $\to$ get $-s$.
  - $W$ is evidence ($+w$): weight $w_3 = P(+w \mid -r, -s) = 0.00$.
  - Sample 3 is $(-r, -s, +w)$ with weight **$0.00$**.

From these 3 weighted samples:
- Weight for $+r$: $w_2 = 0.80$
- Weight for $-r$: $w_1 + w_3 = 0.90 + 0.00 = 0.90$
- Estimate: $\hat{P}(+r \mid +w) = \frac{0.80}{0.80 + 0.90} = \frac{0.80}{1.70} \approx \mathbf{0.471}$.

- **Main Advantage:** **Zero samples are rejected!** Every sample contributes.
- **Limitation:** If evidence is at the **leaves** (bottom) of a very deep network, non-evidence variables near the root are sampled without knowing the evidence, so many samples end up with tiny weights close to $0$ (weight degeneracy).

---

### E. Gibbs Sampling (Introductory Level — MCMC)

**Gibbs Sampling** is a **Markov Chain Monte Carlo (MCMC)** algorithm that handles evidence at the leaves much better than Likelihood Weighting.

#### How It Works
1. Fix all evidence variables $E = e$, and initialize all non-evidence variables $Z = \{Q, H\}$ to arbitrary random values.
2. Repeat for many iterations:
   - Pick one non-evidence variable $Z_i$ (e.g., cycling through them).
   - **Resample $Z_i$** from its conditional distribution given **all other variables** in the network: $P(Z_i \mid \text{MarkovBlanket}(Z_i))$.
     - *(The **Markov Blanket** of a node $Z_i$ in a Bayesian network consists of: (1) its **parents**, (2) its **children**, and (3) its **children's other parents**! Given its Markov blanket, $Z_i$ is conditionally independent of every other node in the entire network.)*
   - Record the new state as a sample (after discarding an initial **burn-in** period so the chain forgets its random starting state).
3. Estimate $P(Q = q \mid e)$ by counting the fraction of recorded states where $Q = q$.

---

### F. Sampling Errors, Number of Samples, and Convergence Intuition

- **Sampling Error:** Because samples are random, $\hat{P}$ fluctuates around the true $P$.
- **Convergence Rate:** By the Central Limit Theorem and Hoeffding's inequality, the standard error of a Monte Carlo estimate shrinks as **$O\!\left(\frac{1}{\sqrt{N}}\right)$**.
  - Equivalently, to achieve an error tolerance of at most $\epsilon$ (with high probability), you need **$N = O\!\left(\frac{1}{\epsilon^2}\right)$** samples!
  - *Example:* To cut the estimation error in **half** (e.g., from $\pm 0.02$ to $\pm 0.01$), you need **$4\times$ as many samples**! To get $10\times$ more accuracy, you need $100\times$ more samples.
- Notice a remarkable fact: the required number of samples $O(1/\epsilon^2)$ **does not depend on the total number of variables $n$** in the network (for direct/unconditional queries), which is why sampling scales to huge networks where Variable Elimination crashes!

---

### G. Exact Inference vs. Approximate Inference: Clear Comparison

| Dimension | Exact Inference (Variable Elimination) | Approximate Inference (Sampling) |
| :--- | :--- | :--- |
| **Output Accuracy** | **100% exact** (up to floating-point precision) | **Approximate** (has random sampling error $\sim 1/\sqrt{N}$) |
| **Determinism** | Deterministic (same answer every run) | Stochastic (varies slightly across runs) |
| **Scalability** | Intractable (#P-hard) for large, densely connected graphs (high treewidth) | Scales well to very large networks |
| **Runtime Control** | Must run to completion to get an answer | **Anytime algorithm** (can stop at any $N$ and get an estimate; more samples $\to$ better accuracy) |

#### Comparison of Sampling Methods

| Method | Evidence Handling | Key Strength | Key Limitation |
| :--- | :--- | :--- | :--- |
| **Prior Sampling** | None (unconditional) | Simple; exact samples from JPD | Useless for rare evidence queries |
| **Rejection Sampling** | Discards mismatched samples | Easy to implement; unbiased | Wastes huge fraction of samples when $P(e)$ is small |
| **Likelihood Weighting** | Fixes evidence; weights by $P(e \mid \text{parents})$ | Never rejects a sample | Weight degeneracy if evidence is at the leaves |
| **Gibbs Sampling (MCMC)** | Fixes evidence; resamples via Markov Blanket | Incorporates downstream evidence | Consecutive samples are correlated; needs burn-in |

---
## 10. GATE-Style Practice Questions (65 Questions)

> **Note:** All 65 questions below are **original GATE-style practice questions** designed to cover every syllabus topic across four difficulty levels:
> - **Level 1 (Q1–Q15):** Basic Understanding
> - **Level 2 (Q16–Q35):** Application
> - **Level 3 (Q36–Q55):** GATE-Level (MCQ, MSQ, NAT)
> - **Level 4 (Q56–Q65):** Challenging Problems
>
> Complete solutions are provided in [Section 11](#11-detailed-solutions).

---

### Level 1: Basic Understanding (Q1–Q15)

**Q1. [MCQ — Search Basics]**  
Which of the following is NOT one of the five components that formally define a search problem?  
(A) Initial state  
(B) Transition model  
(C) Heuristic function  
(D) Path cost function  

**Q2. [MCQ — Uninformed Search]**  
Which data structure is used to manage the frontier in Breadth-First Search (BFS) and Depth-First Search (DFS), respectively?  
(A) Stack, Queue  
(B) Queue, Stack  
(C) Priority Queue, Stack  
(D) Queue, Priority Queue  

**Q3. [MCQ — Uninformed Search]**  
In a search tree with branching factor $b = 4$ and shallowest goal depth $d = 3$, what is the space complexity of Tree-Search DFS if the maximum depth of the tree is $m = 10$?  
(A) $O(4^3)$  
(B) $O(4^{10})$  
(C) $O(4 \times 10)$  
(D) $O(4 \times 3)$  

**Q4. [MCQ — Uninformed Search]**  
Which uninformed search algorithm is guaranteed to be BOTH complete and optimal when step costs are arbitrary positive constants ($\ge \epsilon > 0$)?  
(A) Breadth-First Search  
(B) Depth-First Search  
(C) Iterative Deepening Search  
(D) Uniform Cost Search  

**Q5. [MCQ — Informed Search]**  
A heuristic function $h(n)$ is called **admissible** if for every node $n$:  
(A) $h(n) \ge h^*(n)$  
(B) $0 \le h(n) \le h^*(n)$  
(C) $h(n) = g(n) + h^*(n)$  
(D) $h(n) \le c(n, a, n')$  

**Q6. [MCQ — Informed Search]**  
What evaluation function does Greedy Best-First Search use?  
(A) $f(n) = g(n)$  
(B) $f(n) = h(n)$  
(C) $f(n) = g(n) + h(n)$  
(D) $f(n) = g(n) - h(n)$  

**Q7. [MCQ — Adversarial Search]**  
In a two-player zero-sum game tree, what is the initial value of $\alpha$ and $\beta$ at the root before Alpha-Beta pruning begins?  
(A) $\alpha = 0, \beta = 0$  
(B) $\alpha = +\infty, \beta = -\infty$  
(C) $\alpha = -\infty, \beta = +\infty$  
(D) $\alpha = -1, \beta = +1$  

**Q8. [MCQ — Propositional Logic]**  
Under which truth assignment of $P$ and $Q$ is the implication $P \to Q$ **False**?  
(A) $P = T, Q = T$  
(B) $P = T, Q = F$  
(C) $P = F, Q = T$  
(D) $P = F, Q = F$  

**Q9. [MCQ — Propositional Logic]**  
The proposition $(P \lor \neg P)$ is an example of a:  
(A) Contradiction  
(B) Contingency  
(C) Tautology  
(D) Unsatisfiable formula  

**Q10. [MCQ — Predicate Logic]**  
What is the correct negation of the quantified statement $\forall x \, P(x)$?  
(A) $\forall x \, \neg P(x)$  
(B) $\neg \exists x \, P(x)$  
(C) $\exists x \, \neg P(x)$  
(D) $\exists x \, P(x)$  

**Q11. [MCQ — Reasoning Under Uncertainty]**  
A Bayesian network is structurally a:  
(A) Undirected cyclic graph  
(B) Directed acyclic graph (DAG)  
(C) Complete undirected graph  
(D) Directed graph with self-loops  

**Q12. [MCQ — Reasoning Under Uncertainty]**  
In a Bayesian network with structure $X \to Z \to Y$ (Causal Chain), when $Z$ is observed, $X$ and $Y$ are:  
(A) Marginally independent  
(B) Conditionally independent given $Z$  
(C) Conditionally dependent given $Z$  
(D) Identically distributed  

**Q13. [MCQ — Variable Elimination]**  
In probabilistic inference $P(Q \mid E = e)$ on a Bayesian network, variables that are neither in $Q$ nor in $E$ are called:  
(A) Query variables  
(B) Evidence variables  
(C) Hidden variables  
(D) Deterministic variables  

**Q14. [MCQ — Approximate Inference]**  
Which sampling algorithm fixes evidence variables to their observed values and assigns each sample a weight $w = \prod_{e \in E} P(e \mid \text{Parents}(e))$?  
(A) Prior sampling  
(B) Rejection sampling  
(C) Likelihood weighting  
(D) Gibbs sampling  

**Q15. [MCQ — Approximate Inference]**  
In Monte Carlo sampling, to reduce the estimation error $\epsilon$ by a factor of $2$ (i.e., half the error), the number of samples $N$ must be multiplied by approximately:  
(A) $2$  
(B) $4$  
(C) $8$  
(D) $\sqrt{2}$  

---

### Level 2: Application (Q16–Q35)

**Q16. [MCQ — Uninformed Search]**  
In a tree with uniform branching factor $b = 3$, how many total nodes are generated by BFS up to depth $d = 2$ (including the root at depth $0$)?  
(A) $9$  
(B) $12$  
(C) $13$  
(D) $27$  

**Q17. [NAT — Uninformed Search]**  
Consider a weighted graph with edges: $S \xrightarrow{3} A$, $S \xrightarrow{10} G$, $A \xrightarrow{4} B$, $B \xrightarrow{1} G$. Uniform Cost Search starts at $S$ with goal $G$. What is the path cost of the solution returned by UCS?  

**Q18. [MCQ — Informed Search]**  
If $h(n) = 0$ for every node $n$ in A* Search, then A* behaves identically to:  
(A) Breadth-First Search  
(B) Depth-First Search  
(C) Greedy Best-First Search  
(D) Uniform Cost Search  

**Q19. [MCQ — Informed Search]**  
Consider an edge $A \to B$ with step cost $c(A, B) = 4$. If $h(B) = 7$, what is the **maximum** possible value of $h(A)$ for $h$ to remain **consistent**?  
(A) $3$  
(B) $4$  
(C) $7$  
(D) $11$  

**Q20. [NAT — Adversarial Search]**  
Consider a 2-level game tree where the root $R$ is a MAX node with two MIN children $A$ and $B$. $A$ has terminal leaves $(4, 9, 2)$ and $B$ has terminal leaves $(7, 5, 8)$. What is the Minimax value of the root $R$?  

**Q21. [MCQ — Adversarial Search]**  
In Alpha-Beta pruning, a **MIN** node $v$ prunes its remaining unvisited children as soon as its current value $v$ satisfies:  
(A) $v \ge \beta$  
(B) $v \le \alpha$  
(C) $v > \alpha$  
(D) $\alpha < \beta$  

**Q22. [MCQ — Propositional Logic]**  
Which of the following propositional formulas is logically equivalent to "You can take the exam ($E$) only if you have a hall ticket ($H$)"?  
(A) $H \to E$  
(B) $E \to H$  
(C) $\neg E \to H$  
(D) $E \leftrightarrow H$  

**Q23. [MCQ — Propositional Logic]**  
Using De Morgan's Law and Double Negation, the formula $\neg(P \lor \neg Q)$ is logically equivalent to:  
(A) $\neg P \land Q$  
(B) $\neg P \lor Q$  
(C) $P \land \neg Q$  
(D) $\neg P \land \neg Q$  

**Q24. [MCQ — Propositional Logic]**  
Given premises $(P \to Q)$ and $\neg Q$, which inference rule allows us to conclude $\neg P$?  
(A) Modus Ponens  
(B) Modus Tollens  
(C) Disjunctive Syllogism  
(D) Hypothetical Syllogism  

**Q25. [MCQ — Predicate Logic]**  
Which of the following is the correct Predicate Logic translation of *"Some students like AI"*?  
(A) $\forall x \, (\text{Student}(x) \to \text{Likes}(x, \text{AI}))$  
(B) $\exists x \, (\text{Student}(x) \to \text{Likes}(x, \text{AI}))$  
(C) $\exists x \, (\text{Student}(x) \land \text{Likes}(x, \text{AI}))$  
(D) $\forall x \, (\text{Student}(x) \land \text{Likes}(x, \text{AI}))$  

**Q26. [MCQ — Predicate Logic]**  
Which variables are **free** in the formula $\forall x \, (P(x, y) \land \exists z \, Q(y, z))$?  
(A) $x$ only  
(B) $y$ only  
(C) $x$ and $z$  
(D) $y$ and $z$  

**Q27. [NAT — Reasoning Under Uncertainty]**  
A Bayesian network has 4 binary variables $A, B, C, D$ with edges $A \to B$, $A \to C$, $B \to D$, and $C \to D$. How many independent probability parameters are needed to specify all CPTs of this network?  

**Q28. [MCQ — Reasoning Under Uncertainty]**  
In the collider structure $A \to C \leftarrow B$, which of the following statements is TRUE?  
(A) $A \perp B$ and $A \perp B \mid C$  
(B) $A \not\perp B$ and $A \perp B \mid C$  
(C) $A \perp B$ and $A \not\perp B \mid C$  
(D) $A \not\perp B$ and $A \not\perp B \mid C$  

**Q29. [NAT — Variable Elimination]**  
Suppose factor $f_1(A, B)$ has values $f_1(+a, +b)=0.2, f_1(+a, -b)=0.8, f_1(-a, +b)=0.5, f_1(-a, -b)=0.5$, and factor $f_2(B)$ has $f_2(+b)=0.3, f_2(-b)=0.7$. If we multiply $f_1 \times f_2$ and sum out $B$ to get $f_3(A)$, what is $f_3(+a)$?  

**Q30. [NAT — Approximate Inference]**  
In Rejection Sampling for $P(+a \mid +b)$, $20$ prior samples are generated. $12$ samples have $B = -b$ and are rejected. Among the remaining samples with $B = +b$, $6$ have $A = +a$. What is the estimated probability $\hat{P}(+a \mid +b)$?  

**Q31. [MCQ — Uninformed Search]**  
Why is Iterative Deepening Search (IDS) generally preferred over BFS for large state spaces with uniform step costs?  
(A) IDS has better asymptotic time complexity than BFS.  
(B) IDS uses $O(bd)$ space instead of $O(b^d)$ space while remaining complete and optimal.  
(C) IDS never expands any node more than once.  
(D) IDS works even when edge weights are negative.  

**Q32. [MCQ — Informed Search]**  
If $h_1(n)$ and $h_2(n)$ are two admissible heuristics for a search problem, which of the following is ALSO guaranteed to be admissible?  
(A) $h_1(n) + h_2(n)$  
(B) $\max(h_1(n), h_2(n))$  
(C) $2 \cdot h_1(n)$  
(D) $h_1(n) \cdot h_2(n)$  

**Q33. [MCQ — Propositional Logic]**  
Applying the Resolution rule to the clauses $(P \lor Q \lor R)$ and $(\neg Q \lor S)$ produces:  
(A) $P \lor R \lor S$  
(B) $P \land R \land S$  
(C) $P \lor Q \lor \neg Q \lor R \lor S$  
(D) $R \lor S$  

**Q34. [MCQ — Predicate Logic]**  
Which of the following is the negation of $\exists x \forall y \, P(x, y)$?  
(A) $\forall x \exists y \, \neg P(x, y)$  
(B) $\exists x \forall y \, \neg P(x, y)$  
(C) $\forall x \forall y \, \neg P(x, y)$  
(D) $\exists x \exists y \, \neg P(x, y)$  

**Q35. [MCQ — Approximate Inference]**  
In Gibbs sampling on a Bayesian network, a variable $X$ is resampled conditioned on its **Markov Blanket**, which consists of:  
(A) Only the parents of $X$  
(B) Parents and children of $X$  
(C) Parents, children, and children's other parents of $X$  
(D) All ancestors of $X$  

---

### Level 3: GATE-Level Problems (Q36–Q55)

**Q36. [MSQ — Uninformed Search]**  
Which of the following statements about Uniform Cost Search (UCS) is/are TRUE?  
(A) UCS tests for the goal state when a node is popped from the priority queue for expansion, not when it is generated.  
(B) UCS is guaranteed to be optimal even if the graph contains negative edge weights.  
(C) If all step costs are equal to $1$, UCS explores nodes in the same order of depth as BFS.  
(D) UCS has $O(bm)$ space complexity.  

**Q37. [NAT — Informed Search (A*)]**  
Consider a directed graph with start node $S$ and goal node $G$:
- Edges: $S \xrightarrow{1} A$, $S \xrightarrow{4} B$, $A \xrightarrow{2} C$, $B \xrightarrow{1} C$, $C \xrightarrow{5} G$, $A \xrightarrow{10} G$.
- Heuristic values: $h(S)=7, h(A)=6, h(B)=4, h(C)=4, h(G)=0$.  
Using Graph-Search A*, what is the total cost $g(G)$ of the optimal path found from $S$ to $G$?  

**Q38. [MCQ — Informed Search (A*)]**  
In Q37 above, how many nodes (including $S$ and $G$) are **popped (expanded)** from the priority queue before A* terminates at $G$?  
(A) $3$  
(B) $4$  
(C) $5$  
(D) $6$  

**Q39. [MCQ — Informed Search]**  
Suppose in Graph-Search A* (which does NOT re-open closed nodes), the heuristic $h(n)$ is **admissible** but **NOT consistent**. Which of the following can happen?  
(A) A* is still guaranteed to find the optimal solution without re-opening closed nodes.  
(B) A* might pop a node via a suboptimal path first, mark it closed, and later miss a cheaper path through that node.  
(C) $f(n)$ is guaranteed to be strictly increasing along every path.  
(D) A* will run into an infinite loop even on a finite graph.  

**Q40. [NAT — Adversarial Search (Alpha-Beta Pruning)]**  
Consider a 3-level game tree (Root $A$ is MAX; level 1 nodes $B, C$ are MIN; level 2 nodes $D, E, F, G$ are MAX) evaluated left-to-right:
- $D$ has leaves $(5, 2)$
- $E$ has leaves $(7, 9)$
- $F$ has leaves $(3, 1)$
- $G$ has leaves $(8, 6)$  
How many **leaf nodes** are **pruned** (never evaluated) by Alpha-Beta pruning?  

**Q41. [MCQ — Adversarial Search]**  
In Q40 above, what is the final Minimax value at the root $A$?  
(A) $3$  
(B) $5$  
(C) $6$  
(D) $7$  

**Q42. [MSQ — Adversarial Search]**  
Which of the following statements about Alpha-Beta pruning is/are TRUE?  
(A) Alpha-Beta pruning can return a different optimal move than Minimax if move ordering is poor.  
(B) In the best case (optimal move ordering), Alpha-Beta pruning reduces the time complexity from $O(b^m)$ to $O(b^{m/2})$.  
(C) Alpha ($\alpha$) is updated only at MAX nodes, and Beta ($\beta$) is updated only at MIN nodes.  
(D) A node is pruned whenever $\alpha \ge \beta$.  

**Q43. [MCQ — Propositional Logic]**  
Let $P, Q, R$ be propositional variables. Which of the following formulas is a **tautology**?  
(A) $(P \to Q) \to (Q \to P)$  
(B) $((P \to Q) \land P) \to Q$  
(C) $(P \lor Q) \to (P \land Q)$  
(D) $(P \to Q) \leftrightarrow (\neg P \to \neg Q)$  

**Q44. [MCQ — Propositional Logic]**  
Consider the knowledge base $\text{KB} = \{ (P \lor Q), (\neg P \lor R), \neg Q \}$. Which of the following is entailed by $\text{KB}$?  
(A) $\neg R$  
(B) $P \land \neg R$  
(C) $R$  
(D) $\neg P$  

**Q45. [MCQ — Predicate Logic]**  
Which of the following pairs of statements are **NOT** logically equivalent?  
(A) $\neg \forall x \, P(x)$ and $\exists x \, \neg P(x)$  
(B) $\forall x \, (P(x) \land Q(x))$ and $(\forall x \, P(x)) \land (\forall x \, Q(x))$  
(C) $\exists x \, (P(x) \lor Q(x))$ and $(\exists x \, P(x)) \lor (\exists x \, Q(x))$  
(D) $\forall x \, (P(x) \lor Q(x))$ and $(\forall x \, P(x)) \lor (\forall x \, Q(x))$  

**Q46. [MCQ — Predicate Logic]**  
Let the domain of discourse be all integers $\mathbb{Z}$, and let $P(x, y)$ mean "$x + y = 0$". Which of the following statements is **TRUE**?  
(A) $\exists y \forall x \, P(x, y)$  
(B) $\forall x \exists y \, P(x, y)$  
(C) $\forall x \forall y \, P(x, y)$  
(D) $\neg \exists x \exists y \, P(x, y)$  

**Q47. [MSQ — Reasoning Under Uncertainty]**  
Consider the Bayesian Network: $A \to B \to C \leftarrow D$. Which of the following conditional independence statements hold?  
(A) $A \perp D$  
(B) $A \perp D \mid C$  
(C) $A \perp C \mid B$  
(D) $B \perp D$  

**Q48. [NAT — Reasoning Under Uncertainty]**  
In a Bayesian network with $A \to B$, $P(+a) = 0.3$, $P(+b \mid +a) = 0.8$, and $P(+b \mid -a) = 0.1$. Compute the exact marginal probability $P(+b)$ (round to 2 decimal places).  

**Q49. [NAT — Variable Elimination]**  
Using the same network as Q48 ($A \to B$ with $P(+a)=0.3, P(+b \mid +a)=0.8, P(+b \mid -a)=0.1$), compute the posterior probability $P(+a \mid +b)$ using Variable Elimination / Bayes' rule (round to 3 decimal places).  

**Q50. [NAT — Variable Elimination]**  
In a 3-node chain $X \to Y \to Z$ where all variables are binary:
- $P(+x) = 0.4$
- $P(+y \mid +x) = 0.5, \quad P(+y \mid -x) = 0.2$
- $P(+z \mid +y) = 0.9, \quad P(+z \mid -y) = 0.1$  
After eliminating $Y$ (summing out $Y$ from $P(Y \mid X) P(+z \mid Y)$), what is the value of the resulting factor $f(X)$ at $X = +x$ (i.e., $P(+z \mid +x)$)?  

**Q51. [NAT — Approximate Inference (Likelihood Weighting)]**  
In a 2-node network $A \to B$, we observe $B = +b$ and want to estimate $P(+a \mid +b)$ using Likelihood Weighting. Given CPTs $P(+b \mid +a) = 0.8$ and $P(+b \mid -a) = 0.2$, suppose 4 samples are generated:
- Sample 1: $A = +a, B = +b$
- Sample 2: $A = -a, B = +b$
- Sample 3: $A = -a, B = +b$
- Sample 4: $A = +a, B = +b$  
What is the Likelihood Weighting estimate $\hat{P}(+a \mid +b)$?  

**Q52. [MCQ — Approximate Inference]**  
Why can Likelihood Weighting still perform poorly when evidence variables are located at the **leaf nodes** of a deep Bayesian network?  
(A) It rejects too many samples that do not match the evidence.  
(B) Non-evidence ancestor nodes are sampled from their priors without conditioning on the leaf evidence, leading to many samples with near-zero weights.  
(C) It violates the topological order of the DAG.  
(D) It requires computing the exact normalization constant $P(e)$ beforehand.  

**Q53. [MCQ — Propositional Logic]**  
Consider the statement: *"If the server crashes ($C$) or the network fails ($N$), then the website is down ($W$)."* Which of the following is the **contrapositive** of this statement?  
(A) $\neg W \to (\neg C \lor \neg N)$  
(B) $\neg W \to (\neg C \land \neg N)$  
(C) $(\neg C \land \neg N) \to \neg W$  
(D) $W \to (C \lor N)$  

**Q54. [MCQ — Search Comparison]**  
Which search algorithm is **complete** on infinite graphs (with finite branching factor $b$ and step costs $\ge \epsilon > 0$), **optimal**, and uses only **$O(bd)$** space when all step costs are equal to $1$?  
(A) Breadth-First Search  
(B) Depth-First Search  
(C) Uniform Cost Search  
(D) Iterative Deepening Search  

**Q55. [MCQ — Reasoning Under Uncertainty]**  
In a Bayesian network, what is the Markov Blanket of node $B$ in the graph $A \to B \to C \leftarrow D$?  
(A) $\{A, C\}$  
(B) $\{A, C, D\}$  
(C) $\{A\}$  
(D) $\{C, D\}$  

---

### Level 4: Challenging Problems (Q56–Q65)

**Q56. [NAT — Uninformed Search]**  
In Iterative Deepening Search on a uniform tree with branching factor $b = 2$ and shallowest goal at depth $d = 4$, suppose a goal is the *very last* node visited at depth $4$. How many total node visits (including the root in each iteration $\ell = 0, 1, 2, 3, 4$) occur across all 5 iterations?  

**Q57. [MCQ — Informed Search]**  
Consider a graph where $S \xrightarrow{1} A \xrightarrow{3} G$ and $S \xrightarrow{2} B \xrightarrow{2} G$, with $h(S)=3, h(A)=1, h(B)=3, h(G)=0$. Notice $h^*(A)=3$ and $h^*(B)=2$. Which of the following is true about $h$?  
(A) $h$ is both admissible and consistent.  
(B) $h$ is admissible, but NOT consistent.  
(C) $h$ is NOT admissible, because $h(B) > h^*(B)$.  
(D) $h$ is consistent, because $h(G) = 0$.  

**Q58. [NAT — Adversarial Search]**  
In a full binary game tree of depth $m = 4$ (root at depth 0, 16 leaves at depth 4), what is the **minimum** number of leaf nodes that Alpha-Beta pruning must evaluate in the best-case move ordering? *(Recall the best-case leaf count formula for depth $m$ and branching factor $b$: $b^{\lceil m/2 \rceil} + b^{\lfloor m/2 \rfloor} - 1$.)*  

**Q59. [MCQ — Propositional Logic]**  
How many **models** (truth assignments that make the formula True) exist for the formula $(P \to Q) \land (Q \to R)$ over the three variables $P, Q, R$?  
(A) $3$  
(B) $4$  
(C) $5$  
(D) $6$  

**Q60. [MCQ — Predicate Logic]**  
Which of the following formulas correctly expresses: *"Every student has passed at least one exam, and no student has passed all exams"*? (Use $S(x)$: $x$ is a student, $E(y)$: $y$ is an exam, $P(x, y)$: $x$ passed $y$.)  
(A) $\forall x \, (S(x) \to (\exists y \, (E(y) \land P(x, y)) \land \neg \forall y \, (E(y) \to P(x, y))))$  
(B) $\forall x \, (S(x) \land \exists y \, (E(y) \land P(x, y)) \land \neg \forall y \, (E(y) \land P(x, y)))$  
(C) $\exists x \, (S(x) \to \forall y \, (E(y) \to P(x, y)))$  
(D) $\forall x \, (S(x) \to (\exists y \, (E(y) \to P(x, y)) \land \exists y \, (E(y) \land \neg P(x, y))))$  

**Q61. [MSQ — Reasoning Under Uncertainty]**  
In the 5-node Bayesian Network: $B \to A$, $E \to A$, $A \to J$, $A \to M$, which of the following statements are **TRUE**?  
(A) $J \perp M \mid A$  
(B) $B \perp E$  
(C) $B \perp E \mid J$  
(D) $B \perp J \mid A$  

**Q62. [NAT — Variable Elimination]**  
In the network $B \to A$, $E \to A$ (with $A$ as a collider), suppose we query $P(B \mid A = +a)$ when:
- $P(+b) = 0.01, \quad P(+e) = 0.02$
- $P(+a \mid +b, +e) = 0.95, \quad P(+a \mid +b, -e) = 0.94, \quad P(+a \mid -b, +e) = 0.29, \quad P(+a \mid -b, -e) = 0.001$.  
Using Variable Elimination to eliminate $E$, what is the unnormalized factor $f(+b) = P(+b, +a)$? (Compute to 5 decimal places.)  

**Q63. [NAT — Variable Elimination]**  
Continuing Q62, if we also compute $f(-b) = P(-b, +a) = 0.99 \times (0.02 \times 0.29 + 0.98 \times 0.001) \approx 0.0067122$, what is the normalized posterior probability $P(+b \mid +a)$? (Round to 3 decimal places.)  

**Q64. [MCQ — Variable Elimination Complexity]**  
Why is Variable Elimination sensitive to the **elimination ordering** of hidden variables?  
(A) Different orderings produce different final posterior probabilities.  
(B) Different orderings can create intermediate factors of vastly different sizes (different induced treewidths), changing time and space from linear to exponential.  
(C) Some orderings cannot eliminate evidence variables.  
(D) Variable elimination only works if variables are eliminated in topological order.  

**Q65. [MCQ — Exact vs. Approximate Inference]**  
Which of the following is the most accurate statement comparing Variable Elimination (VE) and Gibbs Sampling on a large, densely connected Bayesian network with 500 variables?  
(A) VE is always faster because it avoids random number generation.  
(B) Gibbs Sampling is guaranteed to return the exact probability after 1,000 samples.  
(C) VE may run out of memory due to exponential intermediate factor sizes, whereas Gibbs Sampling uses memory linear in the network size and provides an anytime approximation.  
(D) Gibbs Sampling cannot handle evidence at the leaf nodes.  

---

## 11. Detailed Solutions

### Level 1 Solutions (Q1–Q15)

**Q1. Answer: (C)**  
A search problem is formally defined by 5 components: Initial state, Actions, Transition model, Goal test, and Path cost function. A heuristic function $h(n)$ is extra domain knowledge used only by *informed* search algorithms, not part of the basic search problem definition.

**Q2. Answer: (B)**  
BFS uses a **FIFO Queue** (expands oldest/shallowest nodes first). DFS uses a **LIFO Stack** (or recursion, which uses the call stack, expanding deepest/newest nodes first).

**Q3. Answer: (C)**  
Tree-Search DFS stores only the current path from the root to depth $m$ plus up to $b$ siblings at each level, giving space complexity $O(bm) = O(4 \times 10)$.

**Q4. Answer: (D)**  
Uniform Cost Search (UCS) is both complete and optimal for arbitrary positive step costs ($\ge \epsilon > 0$). BFS and IDS are only optimal when all step costs are equal.

**Q5. Answer: (B)**  
An admissible heuristic never overestimates the true optimal cost $h^*(n)$ to reach a goal, and is non-negative: $0 \le h(n) \le h^*(n)$.

**Q6. Answer: (B)**  
Greedy Best-First Search uses $f(n) = h(n)$, ignoring the path cost $g(n)$ already incurred.

**Q7. Answer: (C)**  
At the root, no moves have been explored yet, so MAX's best guaranteed value is $\alpha = -\infty$ and MIN's best guaranteed value is $\beta = +\infty$.

**Q8. Answer: (B)**  
The implication $P \to Q$ is False **only** when the premise $P$ is True and the conclusion $Q$ is False. In all other three cases, it is True.

**Q9. Answer: (C)**  
$(P \lor \neg P)$ is True whether $P=T$ or $P=F$, so it is a **tautology** (valid formula).

**Q10. Answer: (C)**  
By De Morgan's Law for quantifiers, $\neg (\forall x \, P(x)) \equiv \exists x \, \neg P(x)$.

**Q11. Answer: (B)**  
A Bayesian network is a **Directed Acyclic Graph (DAG)** paired with Conditional Probability Tables (CPTs) at each node.

**Q12. Answer: (B)**  
In a causal chain $X \to Z \to Y$, observing the middle node $Z$ blocks the influence between $X$ and $Y$, making them **conditionally independent given $Z$** ($X \perp Y \mid Z$).

**Q13. Answer: (C)**  
Variables that are neither queried ($Q$) nor observed as evidence ($E$) are called **hidden variables** ($H$), which are summed out during inference.

**Q14. Answer: (C)**  
**Likelihood weighting** fixes evidence variables and multiplies the sample weight by $P(e \mid \text{Parents}(e))$ for each evidence variable $e$.

**Q15. Answer: (B)**  
Since sampling error scales as $O(1/\sqrt{N})$, we need $N = O(1/\epsilon^2)$. Halving $\epsilon$ ($\epsilon \to \epsilon/2$) requires $(2)^2 = \mathbf{4}$ times as many samples.

---

### Level 2 Solutions (Q16–Q35)

**Q16. Answer: (C)**  
Nodes at depth $0$: $3^0 = 1$. Depth $1$: $3^1 = 3$. Depth $2$: $3^2 = 9$.  
Total $= 1 + 3 + 9 = \mathbf{13}$.

**Q17. Answer: $8$**  
Let's trace UCS from $S(0)$:
1. Pop $S(0)$: push $A(3), G(10)$.
2. Pop $A(3)$: push $B(3+4=7)$. Frontier: $\{B:7, G:10\}$.
3. Pop $B(7)$: reach $G$ with cost $7+1=8 < 10$. Update $G$ to $8$. Frontier: $\{G:8\}$.
4. Pop $G(8)$: Goal test passes! Optimal path cost is **$8$** ($S \to A \to B \to G$).

**Q18. Answer: (D)**  
When $h(n) = 0$ for all $n$, $f(n) = g(n) + 0 = g(n)$, which is the exact evaluation function of **Uniform Cost Search**.

**Q19. Answer: (D)**  
Consistency requires $h(A) \le c(A, B) + h(B) = 4 + 7 = \mathbf{11}$. So the maximum allowed value of $h(A)$ is $11$.

**Q20. Answer: $5$**  
- MIN node $A$: $\min(4, 9, 2) = 2$.
- MIN node $B$: $\min(7, 5, 8) = 5$.
- MAX root $R$: $\max(2, 5) = \mathbf{5}$.

**Q21. Answer: (B)**  
At a MIN node, if its current value $v \le \alpha$ (where $\alpha$ is the best value MAX can already guarantee at an ancestor), MAX will never allow play to reach this MIN node, so remaining children are pruned.

**Q22. Answer: (B)**  
"$P$ only if $Q$" translates to $P \to Q$. Thus "$E$ only if $H$" is **$E \to H$** (if you take the exam, you must have a hall ticket).

**Q23. Answer: (A)**  
$\neg(P \lor \neg Q) \equiv \neg P \land \neg(\neg Q) \equiv \neg P \land Q$.

**Q24. Answer: (B)**  
From $P \to Q$ and $\neg Q$, concluding $\neg P$ is **Modus Tollens**.

**Q25. Answer: (C)**  
"Some students like AI" asserts there exists at least one object $x$ that is *both* a student and likes AI: $\exists x \, (\text{Student}(x) \land \text{Likes}(x, \text{AI}))$. (Option B with $\to$ is a classic trap that becomes vacuously true if any non-student exists!)

**Q26. Answer: (B)**  
$x$ is bound by $\forall x$, and $z$ is bound by $\exists z$. Neither quantifier binds $y$, so **$y$** is the only free variable.

**Q27. Answer: $9$**  
Count independent parameters per node (each binary node with $k$ parents needs $2^k$ parameters):
- $A$ (0 parents): $2^0 = 1$
- $B$ (parent $A$): $2^1 = 2$
- $C$ (parent $A$): $2^1 = 2$
- $D$ (parents $B, C$): $2^2 = 4$  
Total $= 1 + 2 + 2 + 4 = \mathbf{9}$ independent parameters.

**Q28. Answer: (C)**  
$A \to C \leftarrow B$ is a **collider**. Parents of a collider are marginally independent ($A \perp B$), but become **dependent** when the collider $C$ is observed ($A \not\perp B \mid C$, "explaining away").

**Q29. Answer: $0.62$**  
$f_3(+a) = \sum_B f_1(+a, B) f_2(B) = f_1(+a, +b)f_2(+b) + f_1(+a, -b)f_2(-b) = (0.2)(0.3) + (0.8)(0.7) = 0.06 + 0.56 = \mathbf{0.62}$.

**Q30. Answer: $0.75$**  
Out of $20$ samples, $12$ are rejected, leaving $20 - 12 = 8$ accepted samples with $B = +b$. Of those $8$, $6$ have $A = +a$.  
$\hat{P}(+a \mid +b) = \frac{6}{8} = \mathbf{0.75}$.

**Q31. Answer: (B)**  
Both BFS and IDS have $O(b^d)$ time complexity, but IDS reduces space complexity from exponential $O(b^d)$ to linear **$O(bd)$** while remaining complete and optimal for uniform step costs.

**Q32. Answer: (B)**  
Since $h_1(n) \le h^*(n)$ and $h_2(n) \le h^*(n)$, their maximum $\max(h_1(n), h_2(n)) \le h^*(n)$ is also admissible (and dominates both!). The sum $h_1 + h_2$ can exceed $h^*(n)$ and become inadmissible.

**Q33. Answer: (A)**  
Resolving $Q$ and $\neg Q$ cancels them out and combines the remaining literals: **$P \lor R \lor S$**.

**Q34. Answer: (A)**  
Push $\neg$ past each quantifier, flipping $\exists \to \forall$ and $\forall \to \exists$:  
$\neg(\exists x \forall y \, P(x, y)) \equiv \forall x \, \neg(\forall y \, P(x, y)) \equiv \forall x \exists y \, \neg P(x, y)$.

**Q35. Answer: (C)**  
In a Bayesian network, the Markov Blanket of $X$ is the set of its **parents, its children, and its children's other parents (co-parents)**.

---
### Level 3 Solutions (Q36–Q55)

**Q36. Answer: (A), (C)**  
- (A) is **True**: UCS must test for the goal on *expansion* (pop) to guarantee optimality.
- (B) is **False**: Like Dijkstra's algorithm, UCS fails with negative edge weights.
- (C) is **True**: When all step costs are $1$, $g(n) = \text{depth}(n)$, so UCS expands nodes in level-by-level order like BFS.
- (D) is **False**: UCS has exponential space complexity $O(b^{1 + \lfloor C^*/\epsilon \rfloor})$, not $O(bm)$.

**Q37. Answer: $8$**  
Trace of Graph-Search A*:
1. Pop $S(g=0, h=7, f=7)$: generate $A(g=1, f=1+6=7)$, $B(g=4, f=4+4=8)$.
2. Pop $A(g=1, f=7)$: generate $C(g=3, f=3+4=7)$, $G(g=11, f=11+0=11)$.
3. Pop $C(g=3, f=7)$: reach $G$ with $g=3+5=8, f=8 < 11 \implies$ update $G$ to $(g=8, f=8)$.
4. Pop $G(g=8, f=8)$ (breaking tie $f(G)=f(B)=8$ by smaller $h$): Goal reached with optimal cost **$8$** ($S \to A \to C \to G$).

**Q38. Answer: (B)**  
Under standard A* tie-breaking (preferring smaller $h(n)$ when $f$-values tie, so $G$ with $h=0$ is popped before $B$ with $h=4$), **$4$** nodes are popped: $S, A, C, G$.

**Q39. Answer: (B)**  
If $h$ is admissible but *inconsistent*, $f(n)$ is not guaranteed to be monotonic along paths. A node $n$ can be popped via a suboptimal path first and placed in the closed set; if closed nodes are not re-opened, A* can miss a cheaper path to $n$ discovered later.

**Q40. Answer: $3$**  
- $D$ (MAX) evaluates $5, 2 \implies 5$. $B$ (MIN) gets $\beta = 5$.
- $E$ (MAX) inherits $\beta = 5$, sees $7 \implies \alpha = 7 \ge \beta = 5 \implies$ **prunes `9`** (1 leaf). $B$ returns $5$ to $A$, so $A$ sets $\alpha = 5$.
- $C$ (MIN) inherits $\alpha = 5$. $F$ (MAX) evaluates $3, 1 \implies 3$. $C$ sets $\beta = 3$.
- Now at $C$, $\alpha = 5 \ge \beta = 3 \implies$ **prunes subtree $G$ (`8` and `6`)** (2 leaves).
- Total leaves pruned $= 1 + 2 = \mathbf{3}$.

**Q41. Answer: (B)**  
From Q40, $B$ returns $5$ and $C$ returns $\le 3$, so MAX root $A$ gets $\max(5, \le 3) = \mathbf{5}$.

**Q42. Answer: (B), (C), (D)**  
- (A) is **False**: Alpha-Beta pruning *always* returns the exact same optimal move as Minimax; move ordering only affects how many nodes are pruned.
- (B), (C), and (D) are all **True**.

**Q43. Answer: (B)**  
$((P \to Q) \land P) \to Q$ is the logical form of **Modus Ponens**, which is always True under every interpretation (a tautology). (A) fails when $P=F, Q=T$; (C) fails when $P=T, Q=F$; (D) fails when $P=F, Q=T$.

**Q44. Answer: (C)**  
From $(P \lor Q)$ and $\neg Q$, Disjunctive Syllogism gives $P$. From $P$ and $(\neg P \lor R)$ (equivalent to $P \to R$), Modus Ponens/Resolution gives **$R$**.

**Q45. Answer: (D)**  
Universal quantification distributes over $\land$, **not** over $\lor$! For example, let $P(x)$ = "$x$ is even" and $Q(x)$ = "$x$ is odd" over integers: $\forall x \, (P(x) \lor Q(x))$ is True (every integer is even or odd), while $(\forall x \, P(x)) \lor (\forall x \, Q(x))$ is False (not all integers are even, and not all are odd).

**Q46. Answer: (B)**  
$\forall x \exists y \, (x + y = 0)$ says "For every integer $x$, there exists an integer $y$ (namely $y = -x$) such that $x + y = 0$," which is **True**. (A) says there is a single $y$ that cancels every $x$, which is False.

**Q47. Answer: (A), (C), (D)**  
- (A) $A \perp D$: True, because $C$ is an unobserved collider on the path $A \to B \to C \leftarrow D$.
- (B) $A \perp D \mid C$: False! Observing collider $C$ opens the path, making $A$ and $D$ dependent.
- (C) $A \perp C \mid B$: True, because $A \to B \to C$ is a causal chain and $B$ is observed.
- (D) $B \perp D$: True, because $C$ is an unobserved collider on $B \to C \leftarrow D$.

**Q48. Answer: $0.31$**  
$P(+b) = P(+a)P(+b \mid +a) + P(-a)P(+b \mid -a) = (0.3)(0.8) + (0.7)(0.1) = 0.24 + 0.07 = \mathbf{0.31}$.

**Q49. Answer: $0.774$**  
$P(+a \mid +b) = \frac{P(+a, +b)}{P(+b)} = \frac{0.24}{0.31} \approx \mathbf{0.774}$.

**Q50. Answer: $0.5$**  
$f(+x) = \sum_{y \in \{+y, -y\}} P(y \mid +x) P(+z \mid y) = (0.5)(0.9) + (0.5)(0.1) = 0.45 + 0.05 = \mathbf{0.5}$.

**Q51. Answer: $0.8$**  
Each sample's weight is $P(+b \mid A)$:
- Sample 1 ($+a$): $w_1 = 0.8$
- Sample 2 ($-a$): $w_2 = 0.2$
- Sample 3 ($-a$): $w_3 = 0.2$
- Sample 4 ($+a$): $w_4 = 0.8$  
$\hat{P}(+a \mid +b) = \frac{0.8 + 0.8}{0.8 + 0.2 + 0.2 + 0.8} = \frac{1.6}{2.0} = \mathbf{0.8}$.

**Q52. Answer: (B)**  
Likelihood weighting samples non-evidence ancestors without looking at downstream leaf evidence, so many sampled trajectories conflict with the leaf evidence and receive tiny weights.

**Q53. Answer: (B)**  
Original: $(C \lor N) \to W$.  
Contrapositive: $\neg W \to \neg(C \lor N) \equiv \neg W \to (\neg C \land \neg N)$ (by De Morgan's Law).

**Q54. Answer: (D)**  
With uniform step costs $= 1$, **Iterative Deepening Search** is complete, optimal, and uses only $O(bd)$ space (whereas BFS and UCS use $O(b^d)$ space).

**Q55. Answer: (B)**  
For node $B$ in $A \to B \to C \leftarrow D$:
- Parent of $B$: $A$
- Child of $B$: $C$
- Co-parent (other parent of child $C$): $D$  
Thus $\text{MarkovBlanket}(B) = \mathbf{\{A, C, D\}}$.

---

### Level 4 Solutions (Q56–Q65)

**Q56. Answer: $57$**  
In each iteration $\ell$, IDS visits all nodes from depth $0$ to $\ell$:
- $\ell = 0$: $1$ node
- $\ell = 1$: $1 + 2 = 3$ nodes
- $\ell = 2$: $1 + 2 + 4 = 7$ nodes
- $\ell = 3$: $1 + 2 + 4 + 8 = 15$ nodes
- $\ell = 4$: $1 + 2 + 4 + 8 + 16 = 31$ nodes  
Total visits $= 1 + 3 + 7 + 15 + 31 = \mathbf{57}$.

**Q57. Answer: (C)**  
Since $h(B) = 3 > h^*(B) = 2$, $h$ overestimates the true optimal cost from $B$ to $G$, so $h$ is **NOT admissible** (and therefore also not consistent).

**Q58. Answer: $7$**  
Using $b = 2, m = 4$:
$$\text{Best-case leaves} = b^{\lceil m/2 \rceil} + b^{\lfloor m/2 \rfloor} - 1 = 2^2 + 2^2 - 1 = 4 + 4 - 1 = \mathbf{7}$$

**Q59. Answer: (B)**  
There are $2^3 = 8$ total interpretations for $(P, Q, R)$. Let's count models making $(P \to Q) \land (Q \to R)$ True:
- If $P = T$: $P \to Q$ forces $Q = T$, and $Q \to R$ forces $R = T$. ($1$ model: $(T, T, T)$)
- If $P = F$: $P \to Q$ is automatically True, so we only need $Q \to R$ to be True, which holds for $(T, T), (F, T), (F, F)$ ($3$ models).  
Total $= 1 + 3 = \mathbf{4}$ models.

**Q60. Answer: (A)**  
"Every student" $\to \forall x (S(x) \to \dots)$.  
"has passed at least one exam" $\to \exists y (E(y) \land P(x, y))$.  
"and no student has passed all exams" $\to \neg \forall y (E(y) \to P(x, y))$ (for each student $x$, it is not true that for all exams $y$, $x$ passed $y$).  
Only **(A)** gets every quantifier-connective pairing right!

**Q61. Answer: (A), (B), (D)**  
- (A) $J \perp M \mid A$: **True** ($J \leftarrow A \to M$ is a fork with $A$ observed).
- (B) $B \perp E$: **True** ($B \to A \leftarrow E$ is a collider and neither $A$ nor its descendants $J, M$ are observed).
- (C) $B \perp E \mid J$: **False!** $J$ is a *descendant* of the collider $A$, so observing $J$ also activates the collider path and creates dependence between $B$ and $E$!
- (D) $B \perp J \mid A$: **True** ($B \to A \to J$ is a chain with $A$ observed).

**Q62. Answer: $0.00940$ (or $0.009402$)**  
$$f(+b) = P(+b) \sum_{e \in \{+e, -e\}} P(e) P(+a \mid +b, e)$$
$$= 0.01 \times \big[(0.02)(0.95) + (0.98)(0.94)\big]$$
$$= 0.01 \times [0.019 + 0.9212] = 0.01 \times 0.9402 = \mathbf{0.009402}$$

**Q63. Answer: $0.583$**  
$$P(+b \mid +a) = \frac{f(+b)}{f(+b) + f(-b)} = \frac{0.009402}{0.009402 + 0.0067122} = \frac{0.009402}{0.0161142} \approx \mathbf{0.583}$$

**Q64. Answer: (B)**  
Every valid elimination ordering produces the exact same posterior probabilities, but a poor ordering can create intermediate factors with exponentially many variables (high induced treewidth), causing time and memory blowup.

**Q65. Answer: (C)**  
In large, densely connected networks (high treewidth), Variable Elimination can exhaust memory due to exponential intermediate factors, whereas Gibbs Sampling requires only memory proportional to the network size and acts as an anytime algorithm.

---

## 12. References

1. **Russell, S., & Norvig, P.** (2020). *Artificial Intelligence: A Modern Approach* (4th Edition). Pearson. (Primary reference for Search, Adversarial Search, Logic, Bayesian Networks, Variable Elimination, and Sampling.)
2. **Official GATE Data Science and Artificial Intelligence (DA) Syllabus.** Indian Institute of Science (IISc) / IITs. Available via official GATE organizing institute portals (e.g., https://gate2025.iitr.ac.in/ and https://gate2026.iitg.ac.in/).
3. **Koller, D., & Friedman, N.** (2009). *Probabilistic Graphical Models: Principles and Techniques*. MIT Press. (Reference for d-separation, Variable Elimination, and MCMC / Gibbs sampling.)
4. **UC Berkeley CS188: Introduction to Artificial Intelligence** — Lecture Notes & Course Materials: https://inst.eecs.berkeley.edu/~cs188/
5. **MIT OpenCourseWare 6.034: Artificial Intelligence** — Patrick Henry Winston: https://ocw.mit.edu/courses/6-034-artificial-intelligence-fall-2010/
