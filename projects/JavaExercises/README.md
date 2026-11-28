# Java Algorithmic Suite & State Machine Exercises

A comprehensive collection of object-oriented Java systems, numerical algorithms, syntax parsers, and transactional business simulations. Each exercise demonstrates clean object-oriented architecture, modular class encapsulation, and robust edge-case validation.

---

## 📂 Source Code Overview

```text
projects/JavaExercises/
├── IterativeMatrixCalculator.java # Object-oriented matrix linear algebra engine with iterative compounding
├── FoodVendingMachine.java        # Multi-unit automated vending machine network with transactional inventory
├── minesweeper.java               # 2D discrete grid 8-connected Moore neighborhood proximity scanner
├── Ecommerce.java                 # Hierarchical CLI-driven e-commerce and warehouse inventory lifecycle
├── integral.java                  # Symbolic polynomial integration and expression canonicalizer
├── ParenthesesBalancer.java       # Stack-based syntax parser and maximal balanced prefix extractor
├── substring.java                 # Multi-string common and inverted pattern sequence matcher
└── README.md                      # Comprehensive technical documentation
```

---

## 🧩 Problem Specifications & System Architecture

### 1. Iterative Matrix Calculator (`IterativeMatrixCalculator.java`)
**Core Concept:** Object-Oriented Linear Algebra with Iterative Operation Compounding.

- **Class Design & Encapsulation:**
  ```java
  public class Matrix {
      private int rows;
      private int coloumns;
      private int[][] matrix;

      public Matrix(int rows, int columns);
      public void setValue(int row, int column, int value);
      public int getValue(int row, int column);
      public Matrix add(Matrix m);
      public Matrix subtract(Matrix m);
      public Matrix multiply(Matrix m);
  }
  ```
- **Sequential Iterative Compounding:**
  - Evaluates expressions of the form $\mathbf{M}_3 = \mathbf{M}_1 \circ \mathbf{M}_2$, where $\circ \in \{+, -, \times\}$.
  - The program executes the operation across $n$ repeated cycles: for each step $i \in \{1, \dots, n\}$, the cumulative result matrix becomes the left operand and is combined with the original second operand $\mathbf{M}_2$.
- **Dimensional Verification & Error Handling:**
  - **Multiplication Compatibility:** Requires $\operatorname{cols}(\mathbf{M}_1) = \operatorname{rows}(\mathbf{M}_2)$; returns `null` if dimensions are incompatible.
  - **Addition/Subtraction Compatibility:** Requires $\operatorname{rows}(\mathbf{M}_1) = \operatorname{rows}(\mathbf{M}_2) \land \operatorname{cols}(\mathbf{M}_1) = \operatorname{cols}(\mathbf{M}_2)$.
  - If any step during the $n$-cycle iteration fails dimensional compatibility, the system immediately outputs `ERROR` and halts execution without crashing.
- **Example Execution:**
  ```text
  Input:
  3            # n = 3 iterations
  2 2          # Matrix 1 dimensions (2x2)
  1 2
  3 4
  2 2          # Matrix 2 dimensions (2x2)
  2 0
  0 1
  *            # Operator: Multiplication

  Output:
  8 2
  24 4
  ```

---

### 2. Automated Food Vending Machine Network (`FoodVendingMachine.java`)
**Core Concept:** Multi-Unit Inventory Management and Transactional Point-of-Sale Simulation.

- **Domain Model Entities:**
  - **`Product`:** Encapsulates product identity (`int id`), naming (`String name`), and monetary unit price (`int price`).
  - **`VendingMachine`:** Represents an independent automated kiosk tracking:
    - `int id`: Unique machine identifier.
    - `int saleCount`: Aggregate count of items successfully dispensed.
    - `int saleAmount`: Cumulative monetary revenue earned by this kiosk.
    - `HashMap<Product, Integer> products`: Inventory mapping associating product models with real-time stock levels.
- **Transactional Dispensing Method:**
  ```java
  public boolean buy(Product product) {
      if (products.containsKey(product) && products.get(product) > 0) {
          products.put(product, products.get(product) - 1);
          this.saleCount++;
          this.saleAmount += product.getPrice();
          return true;
      }
      return false; // Insufficient stock
  }
  ```
- **Stocking & Batch Purchase Workflow:**
  1. Registers $m$ unique catalog products with pricing.
  2. Stocks $n$ distinct vending machines with duplicate-tolerant SKU entries via `addProduct(Product p, int amount)`.
  3. Executes $b$ purchase attempts specifying target machine ID and requested product ID.
  4. Formats audit logs reporting total sales and revenue per machine: `id:saleCount,saleAmount`.
- **Example Execution:**
  ```text
  Input:
  3                  # 3 catalog products:
  1 \n hibye \n 100  # (id: 1, name: hibye, price: 100)
  2 \n gumdrop \n 200# (id: 2, name: gumdrop, price: 200)
  3 \n apple juice \n 10
  3                  # 3 vending machines
  5 1 2 3 1 1        # Machine 1 stocked with 5 items (IDs: 1, 2, 3, 1, 1)
  3 3 2 3            # Machine 2 stocked with 3 items (IDs: 3, 2, 3)
  2 3 1              # Machine 3 stocked with 2 items (IDs: 3, 1)
  7                  # 7 purchase orders:
  2 2, 2 2, 1 3, 1 1, 3 3, 3 3, 1 1

  Output:
  1:3,210            # Machine 1 sold 3 items for 210
  2:1,200            # Machine 2 sold 1 item for 200
  3:1,10             # Machine 3 sold 1 item for 10
  ```

---

### 3. Minesweeper Matrix Proximity Scanner (`minesweeper.java`)
**Core Concept:** 2D Spatial Grid Parsing & 8-Connected Moore Neighborhood Kernel.

- **Grid Dynamics:**
  - Ingests an $M \times N$ matrix of ASCII characters where `'0'` represents an empty cell and `'*'` represents an armed explosive mine.
  - For each empty cell $(r, c)$, computes the local mine density within its 8-connected Moore neighborhood:
    $$\mathcal{N}(r, c) = \sum_{dr=-1}^1 \sum_{dc=-1}^1 \mathbb{I}\left[\operatorname{Grid}[r+dr, c+dc] = \text{'*'}\right] \quad \text{for } (dr, dc) \neq (0, 0)$$
  - Boundary coordinates automatically clamp within $[0, M-1] \times [0, N-1]$ to avoid index-out-of-bounds exceptions.
- **Example Execution:**
  ```text
  Input (5 rows, 10 columns):
  5
  10
  *00000000*
  000000*000
  00000000**
  000***00*0
  000*000000

  Output:
  *10001111*
  110001*233
  00123323**
  002***12*3
  002*421111
  ```

---

### 4. Hierarchical E-Commerce Retail Platform (`Ecommerce.java`)
**Core Concept:** Finite State Command Dispatching, Warehouse Inventory, and Order Processing.

- **Interactive Command Loop:** Models a multi-tier retail platform (akin to Amazon) parsing structured hierarchical terminal commands:
  - `add <entity>`: Registers new `customer` profiles, restocks `good` SKUs into designated warehouses (`repository`), or provisions warehouse capacity.
  - `remove <entity>`: Handles inventory de-allocation and account teardown.
  - `buy <customer_id> <good_id> <amount>`: Validates customer wallet balances and stock availability, calculating tiered discounts and logging transaction history.
  - `report`: Emits structured telemetry across warehouse fill-rates, customer purchase summaries, and total platform revenue.
  - `terminate`: Gracefully exits the application state machine.

---

### 5. Symbolic Calculus & Expression Canonicalizer (`integral.java`)
**Core Concept:** String Tokenization, Indefinite Symbolic Integration, and Canonical Polynomial Reduction.

- **Mathematical Transformation Engine:**
  - Ingests raw algebraic polynomial strings: $\sum a_i x^{p_i}$.
  - Applies indefinite calculus integration rules term-by-term:
    $$\int a x^p \, dx = \left(\frac{a}{p + 1}\right) x^{p+1}$$
- **Canonical Standardization Rules:**
  1. Combines like-power terms dynamically into an aggregated coefficient map.
  2. Suppresses degenerate terms (zero coefficients $0x^p \to 0$, unit coefficients $1x \to x$, zero exponents $x^0 \to 1$).
  3. Sorts terms in strict descending order of polynomial degree.
  4. Formats floating-point coefficients to up to two decimal places while trimming extraneous trailing zeros.
- **Example:**
  - Input: `4x^2-5x^4+x-2`
  - Output: `-x^5+1.33x^3+0.5x^2-2x`

---

### 6. Contiguous Balanced Parentheses Parser (`ParenthesesBalancer.java`)
**Core Concept:** Stack-Based Syntax Verification and Maximal Valid Prefix Extraction.

- **Grammar & Nesting Constraints:**
  - Validates contiguous opening `'('` and closing `')'` parenthesis pairs using a Last-In, First-Out (FILO) stack approach.
  - Evaluates the input sequence starting strictly at index 0, tracking the longest valid contiguous balanced substring.
  - Automatically terminates evaluation upon encountering an irrecoverable syntax violation (e.g., closing parenthesis with an empty stack).

---

### 7. Longest Common & Inverted Substring Matcher (`substring.java`)
**Core Concept:** String Permutation, Inversion Invariance, and Substring Search.

- **Pattern Matching Pipeline:**
  - Given $n$ input strings, finds the longest contiguous sequence $S$ such that for every input string $T_i$, either $S \subseteq T_i$ or $\operatorname{reverse}(S) \subseteq T_i$.
  - Preserves the forward orientation as defined in the primary reference string $T_1$.
- **Example:**
  - Input: `3` strings: `ABCDEF`, `FEDCAB`, `GHCDEFJK`
  - Output: `CDEF` (matches `CDEF` in string 1, reverse `FEDC` in string 2, and `CDEF` in string 3).

---

## 🛠️ Build & Execution Instructions

Compile and run any exercise with OpenJDK 8+:

```bash
# Compile individual exercises
javac IterativeMatrixCalculator.java
javac FoodVendingMachine.java
javac minesweeper.java
javac Ecommerce.java
javac integral.java
javac ParenthesesBalancer.java
javac substring.java

# Run Iterative Matrix Calculator
java Matrix

# Run Food Vending Machine
java Main

# Run Minesweeper
java Main
```
