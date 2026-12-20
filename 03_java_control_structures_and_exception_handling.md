# 🧭 Java Control Structures & Exception Handling: Steering Flow and Surviving Chaos

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=2800&pause=1000&color=64748B&center=true&vCenter=true&width=820&lines=Decisions+%E2%86%92+Loops+%E2%86%92+Strings+%E2%86%92+Packages+%E2%86%92+Methods+%E2%86%92+Exceptions;Stoic+Resilience+in+Bytecode%3A+Anticipate+Failure%2C+Preserve+Order;From+for%2Fwhile%2Ffor-each+to+Throwable%2C+throw%2Fthrows+%26+Custom+Exceptions" alt="Typing SVG" />
</p>

> **Title:** Java Control Structures & Exception Handling: Steering Flow and Surviving Chaos  
> **Index:** `01` (source transcript labeled `03_java_control_structures_and_exception_handling.md`)  
> **Subject:** Conditional Statements, Loops (`for`, `while`, `do-while`, Enhanced `for-each`), Strings & Immutability, Packages & Imports, Functions vs. Methods, Necessity of Exception Handling, `Throwable` Hierarchy (`Error` vs. `Exception`), Checked vs. Unchecked Exceptions, `throw` & `throws`, `finally` & `try-with-resources`, Custom Exception Classes  
> **Essence:** *Control structures give a program judgment and rhythm; exception handling gives it Stoic composure when reality refuses to obey.*

![Index](https://img.shields.io/badge/Index-01-0F172A?style=for-the-badge)
![Language](https://img.shields.io/badge/Language-Java-ED8B00?style=for-the-badge)
![Philosophy](https://img.shields.io/badge/Lens-Greek%20Philosophy-7C3AED?style=for-the-badge)
![Format](https://img.shields.io/badge/Format-GFM-059669?style=for-the-badge)

---

## 🧭 Table of Contents

1. [Conditional Statements: Encoding Questions Into Execution](#1-conditional-statements-encoding-questions-into-execution)
2. [Loops & Flow Jumps: `for`, `while`, `do-while` & Enhanced `for-each`](#2-loops--flow-jumps-for-while-do-while--enhanced-for-each)
3. [Strings: Necklaces of Immutable Beads](#3-strings-necklaces-of-immutable-beads)
4. [Packages & Imports: The Record Office of Namespaces](#4-packages--imports-the-record-office-of-namespaces)
5. [Functions, Methods, Scope & Overloading](#5-functions-methods-scope--overloading)
6. [The Necessity of Exception Handling: Why Programs Cannot Assume Perfection](#6-the-necessity-of-exception-handling-why-programs-cannot-assume-perfection)
7. [Types of Errors & Exceptions in Depth (With Hierarchy Chart)](#7-types-of-errors--exceptions-in-depth-with-hierarchy-chart)
8. [Checked vs. Unchecked Exceptions: Compile-Time Contracts vs. Runtime Alarms](#8-checked-vs-unchecked-exceptions-compile-time-contracts-vs-runtime-alarms)
9. [Handling Exceptions With `throw` and `throws` (Plus Multiple `catch`)](#9-handling-exceptions-with-throw-and-throws-plus-multiple-catch)
10. [The `finally` Block & `try-with-resources`: Guaranteed Cleanup Without Traps](#10-the-finally-block--try-with-resources-guaranteed-cleanup-without-traps)
11. [Creating and Implementing Your Own Custom Exception Class](#11-creating-and-implementing-your-own-custom-exception-class)
12. [Quick-Refresh Cheat Sheet](#12-quick-refresh-cheat-sheet)

---

## 1. Conditional Statements: Encoding Questions Into Execution

Straight-line code is a monologue; conditional statements turn a program into an interrogator. Early assembly programs relied on manual comparison flags and raw conditional jumps (`JMP` variants) that quickly turned sprawling logic into spaghetti. High-level conditionals—`if`, `if-else`, `else-if`, and `switch`—express branching intent directly, making invariants readable and auditable.

### Mechanics & Variants
* **`if`**: Evaluates a boolean predicate; executes its block only when `true` (e.g., checking `number > 5` when `number = 10`).
* **`if-else`**: Supplies a binary fork—one branch for `true`, an explicit fallback for `false` (e.g., `number = 3` falls into `else`).
* **`else-if` chains**: Evaluates mutually ordered conditions sequentially until one succeeds or a final `else` catches the remainder (e.g., `number = 5` matches the second branch).
* **`switch`**: Dispatches a single variable across discrete constants (`day = 3` $\rightarrow$ Wednesday), using a **`default`** case as a defensive fallback (e.g., `"weekend"`).
* **Nested conditionals**: Places conditional checks inside other checks for hierarchical policy (e.g., `age >= 18` guarding an inner `age >= 65` check).

```mermaid
flowchart TD
    START["Evaluate Condition"] --> IF{"if (age >= 18)"}
    IF -- "true" --> ADULT["Print: you are an adult"]
    ADULT --> SENIOR{"if (age >= 65)"}
    SENIOR -- "true" --> SEN_MSG["Print: you are a senior citizen"]
    SENIOR -- "false" --> DONE1["Continue"]
    IF -- "false" --> MINOR["Print: you are a minor"]
```

```java
int day = 3;
switch (day) {
    case 1:
        System.out.println("Monday");
        break;
    case 2:
        System.out.println("Tuesday");
        break;
    case 3:
        System.out.println("Wednesday");
        break;
    default:
        System.out.println("weekend");
        break;
}
```

### Trade-Offs, Failure Modes & Gotchas
* **Missing `break` in classic `switch`:** Causes unintended fall-through into subsequent cases.
* **Deeply nested `if` pyramids:** Signal either missing guard clauses or overly tangled domain rules.
* **Omitting `default`:** Leaves silent gaps when unexpected inputs slip past upstream validation.

> **Greek Philosophy Lens — Socratic Questioning (*Elenchus*):** Every `if` is a miniature Socratic inquiry—testing a premise against runtime state before committing to an action.

---

## 2. Loops & Flow Jumps: `for`, `while`, `do-while` & Enhanced `for-each`

Printing numbers from `1` to `10` with ten `System.out.println` calls is a tax on sanity. Loops amortize repetition across a condition, turning fixed or open-ended work into compact, maintainable structures.

### 2.1 The `for` Loop (Known Number of Iterations)
Use the classic `for` loop when you know **how many times** you want to repeat an action. It packs **initialization**, **condition**, and **update** into one header.

```java
for (int i = 1; i <= 5; i++) {
    System.out.println("Count: " + i);
}
// Output: Count: 1, 2, 3, 4, 5
```

### 2.2 The Enhanced `for` Loop / `for-each` (Reading Every Element)
Introduced to eliminate index boilerplate, the enhanced `for` loop walks cleanly through arrays and collections (`Iterable`) from start to finish. Use it when you need **every element** and do not need the index number.

```java
String[] languages = {"Java", "Python", "C++"};

for (String lang : languages) {
    System.out.println("Language: " + lang);
}
// Output: Language: Java, Python, C++
```

> **Gotcha:** Inside an enhanced `for-each` loop, you cannot reassign the array slot via the loop variable (`lang = "Go"` only changes the local reference), and you do not have direct access to the current index.

### 2.3 The `while` Loop (Condition-Driven, Pre-Test)
Use `while` when you do **not** know the iteration count ahead of time. Java evaluates the condition **before** entering the loop—so if the condition starts as `false`, the body runs **0 times**.

```java
int count = 1;
while (count <= 3) {
    System.out.println("while pass: " + count);
    count++;
}
// Output: while pass: 1, 2, 3
```

### 2.4 The `do-while` Loop (Condition-Driven, Post-Test)
Similar to `while`, except the condition is checked **after** the loop body. This guarantees **at least 1 execution**, making it ideal for interactive prompts or menu loops.

```java
int num = 10;
do {
    System.out.println("do-while runs at least once! num = " + num);
    num++;
} while (num <= 5);
// Output: do-while runs at least once! num = 10
```

### 2.5 Nested Loops, `break` & `continue`
* **Nested loops:** Walk multidimensional structures such as matrices or multiplication tables (`i` outer rows, `j` inner columns).
* **`break`:** Terminates the enclosing loop immediately upon a trigger (e.g., stopping at the first number greater than `5`).
* **`continue`:** Skips the remainder of the current iteration and jumps straight to the next pass (e.g., skipping `5` while printing `1..10`).

### Loop Comparison Matrix

| Loop / Control | Test Timing | Guaranteed Runs | Best Used When | Failure Mode / Gotcha |
| :--- | :--- | :--- | :--- | :--- |
| **`for`** | Pre-test | `0` | Iteration count or index is known | Off-by-one bounds (`<=` vs. `<`) |
| **Enhanced `for-each`** | Pre-test | `0` | Reading every item in an array/collection | Cannot modify array slot or see index |
| **`while`** | Pre-test | `0` | Stopping condition is event/state-driven | Infinite loop if state never updates |
| **`do-while`** | Post-test | `1` | Prompts/menus needing one guaranteed run | Unexpected extra pass on invalid state |
| **`break`** | N/A (jump) | N/A | Early search termination | Hidden exit paths in long loop bodies |
| **`continue`** | N/A (jump) | N/A | Skipping specific iterations | Skipping counter increment in `while` |

> **Fun Fact:** Most production "hangs" blamed on slow networks are just a `while` loop whose exit condition was subtly mutated—or never mutated at all.

---

## 3. Strings: Necklaces of Immutable Beads

A `String` behaves like a **bead necklace**: spaces and punctuation are beads too, and `"Hello, World!"` holds 13 characters. Yet Java strings carry a defining architectural constraint: **immutability**. Once constructed, a `String` cannot be mutated in place; operations that appear to alter it produce a new `String`.

### Core Operations & Creation
* **Creation:** String literals (`"Hello, World!"`) or explicit instantiation (`new String("Hello, World!")`).
* **Inspection:** `length()` counts all characters including spaces (`"Java Programming"` $\rightarrow$ `16`); `charAt(0)` fetches the zero-indexed character.
* **Equality:** `equals(...)` compares character content case-sensitively (`"Hello".equals("Hello")` is `true`; `"Hello".equals("World")` is `false`).
* **Composition & Slicing:** `+` or `concat(...)` joins strings; `substring(5, 16)` extracts `"Programming"` (end index exclusive); `split(",")` tokenizes into an array; `String.join(", ", parts)` reassembles with a delimiter.
* **Normalization:** `toUpperCase()`, `toLowerCase()`, `trim()` / `strip()` (removes leading/trailing whitespace), and `replace(...)`.

```java
String raw = "  apple,banana,cherry  ";
String[] fruits = raw.trim().split(",");
String joined = String.join(", ", fruits).toUpperCase(); // "APPLE, BANANA, CHERRY"
```

### Gotchas
* **Reference vs. value equality:** Using `==` checks memory identity; always use `equals(...)` (or `equalsIgnoreCase(...)`) to compare text content.
* **Repeated concatenation in hot loops:** Because immutability allocates new strings, heavy accumulation benefits from `StringBuilder` or `String.join` rather than naive `+=` chains.

> **Key Insight:** Immutability turns shared text into safe currency—no caller can silently corrupt another caller's string behind its back.

---

## 4. Packages & Imports: The Record Office of Namespaces

Picture a municipal archive where every clerk dumps contracts into one cardboard box. Packages are Java's labeled cabinets: they group related classes and interfaces, prevent name collisions, and participate in access control (public vs. package-level visibility).

### Naming & Import Discipline
* **Declaration:** Place `package com.example;` (or `package shapes;`) at the top of the file, using **reverse domain names** for global uniqueness.
* **Imports:** Bring external types into scope with `import shapes.Circle;` or wildcard `import shapes.*;`.
* **Hygiene:** Prefer explicit imports over wildcards, group logically, and prune unused imports so dependencies remain legible.

### Standard Packages Highlighted in the Source
| Package | Auto-Imported? | Key Types Mentioned | Primary Domain |
| :--- | :--- | :--- | :--- |
| `java.lang` | Yes | `String`, `Math`, `System` | Core language, math, I/O & environment |
| `java.util` | No | `ArrayList`, `HashMap`, `Date` | Collections, data structures, utilities |
| `java.io` | No | `File`, `InputStream`, `OutputStream`, `BufferedReader` | Byte/character streams and file handling |
| `java.net` | No | `Socket`, `URL` | Networking and web resource access |
| `java.sql` | No | `Connection`, `Statement` | Database connectivity and SQL execution |
| `java.time` | No | `LocalDate`, `LocalTime` | Modern date and time modeling |

---

## 5. Functions, Methods, Scope & Overloading

A **function** is a self-contained recipe—return type, name, optional parameters, body, and optional `return` (or `void` when nothing is returned). In Java's object-oriented model, a **method** is a function bound to a class (such as `Calculator.multiply` or `Rectangle.area`) that can read and mutate object state.

### Parameters, Arguments, Scope & Overloading
* **Parameters vs. arguments:** Parameters are the declared input slots; arguments are the concrete values passed at the call site (e.g., `greet("Alice", 30)`).
* **Scope:** **Local scope** confines identifiers to a method or block; **static/class scope** ties members to the class so they are shared across instances.
* **Method overloading:** Same method name, distinct parameter lists—resolved by argument types at call time (e.g., `Display.show(int)` vs. `Display.show(String)`).

```java
public class Display {
    public void show(int value) {
        System.out.println(value);
    }

    public void show(String text) {
        System.out.println(text);
    }
}
```

---

## 6. The Necessity of Exception Handling: Why Programs Cannot Assume Perfection

Without exception handling, a single unexpected input, missing file, dropped database connection, or division by zero terminates the entire JVM thread abruptly—leaving users with raw stack traces and systems with leaked file handles or half-written state.

### Why Exception Handling Is Essential
1. **Graceful Degradation Instead of Crashing:** Programs catch failures, report clear diagnostics, and either retry, fall back, or shut down cleanly.
2. **Separation of Normal Logic from Error Logic:** Instead of cluttering every function call with fragile magic return codes (like `-1` or `null`), `try`/`catch` separates the *happy path* from the *recovery path*.
3. **Resource Safety:** Prevents leaked OS file descriptors, sockets, and JDBC/MySQL database locks when something fails mid-operation.
4. **Clear Failure Contracts:** Method signatures (`throws`) force callers to acknowledge real-world failure modes explicitly.
5. **Debuggability & Auditability:** Preserves stack traces and failure context so root causes can be isolated rapidly.

> **Greek Philosophy Lens — Stoic *Praemeditatio Malorum*:** The Stoics rehearsed adversity *before* it arrived. Exception handling is the software equivalent—deciding calmly in advance how your system will respond when files vanish or networks break.

---

## 7. Types of Errors & Exceptions in Depth (With Hierarchy Chart)

Every throwable condition in Java descends from `java.lang.Throwable`, which splits into two fundamentally different branches: **`Error`** and **`Exception`**.

```mermaid
flowchart TD
    T["java.lang.Throwable"] --> E["java.lang.Error\n(Serious JVM / System Failures)"]
    T --> X["java.lang.Exception\n(Recoverable Application Failures)"]

    E --> OOM["OutOfMemoryError"]
    E --> SOF["StackOverflowError"]
    E --> VME["VirtualMachineError / LinkageError"]

    X --> CHK["Checked Exceptions\n(Compile-Time Verified)"]
    X --> RT["RuntimeException\n(Unchecked / Runtime)"]

    CHK --> IO["IOException"]
    IO --> FNF["FileNotFoundException"]
    CHK --> SQL["SQLException"]
    CHK --> CNF["ClassNotFoundException"]

    RT --> NPE["NullPointerException"]
    RT --> AE["ArithmeticException"]
    RT --> AIOOB["ArrayIndexOutOfBoundsException"]
    RT --> IAE["IllegalArgumentException"]
    IAE --> NFE["NumberFormatException"]
```

### Deep Comparison: `Error` vs. `Exception`

| Dimension | `Error` | `Exception` |
| :--- | :--- | :--- |
| **Root Class** | `java.lang.Error` | `java.lang.Exception` |
| **Nature** | Severe JVM or environment breakdown | Condition a reasonable application can anticipate & handle |
| **Recoverable?** | **No** (generally outside programmer control) | **Yes** (retry, fallback, user feedback, cleanup) |
| **Compiler Check** | Unchecked | Checked *or* Unchecked (`RuntimeException`) |
| **Examples** | `OutOfMemoryError`, `StackOverflowError`, library incompatibilities | `IOException`, `SQLException`, `NullPointerException`, `ArithmeticException` |
| **Best Practice** | **Do not catch** in normal app logic | Catch specifically, log cleanly, recover or propagate |

### Common Concrete Examples
* **`Error`:** Exhausted heap memory (`OutOfMemoryError`), infinite recursion (`StackOverflowError`), incompatible runtime libraries.
* **Checked `Exception`:** Missing file (`FileNotFoundException`), disk/network stream failure (`IOException`), database query failure (`SQLException`), missing dynamically loaded class (`ClassNotFoundException`).
* **Unchecked `RuntimeException`:** Calling a method on `null` (`NullPointerException`), dividing by zero (`ArithmeticException`), reading past array bounds (`ArrayIndexOutOfBoundsException`), passing bad arguments (`IllegalArgumentException` / `NumberFormatException`).

---

## 8. Checked vs. Unchecked Exceptions: Compile-Time Contracts vs. Runtime Alarms

### Checked Exceptions (Compile-Time Verified)
* **What they are:** Direct subclasses of `Exception` (excluding `RuntimeException`).
* **Compiler rule:** You **must** either handle them with `try-catch` or declare them with `throws` in the method signature—otherwise the code will **not compile**.
* **When to use them:** External, recoverable failure modes outside pure logic control—reading files, querying databases, opening network sockets.
* **Benefits:** Compile-time safety, explicit API contracts, encourages defensive programming.
* **Trade-off:** Can add signature clutter (`throws`) if propagated unnecessarily across many layers.

### Unchecked / Runtime Exceptions (Not Compile-Time Checked)
* **What they are:** Subclasses of `RuntimeException`.
* **Compiler rule:** Optional to catch or declare. They surface only while the program is running.
* **When to use them:** Programming bugs, violated preconditions, or invalid API usage—such as `NullPointerException`, `ArrayIndexOutOfBoundsException`, or `ArithmeticException`.
* **Benefits:** Clean, concise method signatures, zero mandatory boilerplate, clear bug signals during development.
* **Trade-off:** If inputs are never validated, failures slip through to runtime silently until a crash hits users.

| Dimension | Checked Exceptions | Unchecked (`RuntimeException`) |
| :--- | :--- | :--- |
| **Checked When?** | Compile time (`javac`) | Runtime (JVM execution) |
| **Mandatory Handling?** | Yes (`try-catch` or `throws`) | No |
| **Root Cause** | External world (files, DB, network) | Code bugs, bad inputs, logic errors |
| **Examples** | `IOException`, `FileNotFoundException`, `SQLException`, `ClassNotFoundException` | `NullPointerException`, `ArithmeticException`, `ArrayIndexOutOfBoundsException`, `IllegalArgumentException` |
| **Mental Model** | **Contracts** for an unpredictable world | **Alarms** for preventable bugs |

---

## 9. Handling Exceptions With `throw` and `throws` (Plus Multiple `catch`)

Java gives you two distinct keywords—often confused by beginners—to create and communicate exceptions: **`throw`** and **`throws`**.

### `throw` vs. `throws` Comparison Matrix

| Feature | `throw` | `throws` |
| :--- | :--- | :--- |
| **Purpose** | **Explicitly triggers** an exception instance right now | **Declares** that a method *might* pass an exception to its caller |
| **Placement** | Inside a **method body** | In the **method signature** |
| **Follows With** | An exception **object** (`new IllegalArgumentException(...)`) | One or more exception **class names** (`IOException, SQLException`) |
| **Count** | Throws **one** exception at a time | Can declare **multiple** exception types separated by commas |

### Example Using Both `throw` and `throws` Together
```java
import java.io.IOException;

public class FileReaderService {
    // 'throws' declares the failure contract to the caller
    public void readConfig(String path) throws IOException {
        if (path == null || path.isBlank()) {
            // 'throw' immediately raises a specific exception object
            throw new IllegalArgumentException("Config path cannot be empty.");
        }
        if (!path.endsWith(".conf")) {
            throw new IOException("Unsupported config file: " + path);
        }
        System.out.println("Reading config from " + path);
    }

    public static void main(String[] args) {
        FileReaderService service = new FileReaderService();
        try {
            service.readConfig("app.txt");
        } catch (IllegalArgumentException e) {
            System.out.println("Input error: " + e.getMessage());
        } catch (IOException e) {
            System.out.println("I/O error: " + e.getMessage());
        }
    }
}
```

### Multiple `catch` Blocks & Multi-Catch Syntax
When a single `try` block can fail in distinct ways—such as parsing user input (`NumberFormatException`) or indexing an array (`ArrayIndexOutOfBoundsException`)—stack multiple `catch` blocks from **most specific to most general** (putting `Exception` first would fail to compile). If two unrelated exceptions share identical recovery logic, you can also combine them with `catch (IOException | SQLException e)`.

---

## 10. The `finally` Block & `try-with-resources`: Guaranteed Cleanup Without Traps

The `try-catch-finally` triad separates speculative work (`try`), targeted recovery (`catch`), and unconditional teardown (`finally`)—such as closing files or releasing MySQL connections to prevent leaks and locks.

```mermaid
sequenceDiagram
    participant TRY as try Block
    participant CATCH as catch Block
    participant FIN as finally Block
    TRY->>CATCH: Exception thrown (e.g., / by 0)
    CATCH->>FIN: Handle & log error
    FIN-->>TRY: Always executes (unless JVM crashes/exits)
```

### Correct vs. Incorrect Usage
* **Correct:** Closing file handles, releasing JDBC connections, logging final teardown state.
* **Trap 1 — Swallowed/overridden exceptions:** An unhandled exception inside `finally` can mask the original `try`/`catch` failure, making root-cause debugging miserable.
* **Trap 2 — `return` inside `finally`:** Overrides `return` statements in `try` and `catch` (e.g., returning `3` even when `try` returns `1` and `catch` returns `2`).
* **Trap 3 — Myth of non-execution:** Beginners sometimes assume `finally` skips when an exception occurs; in reality, it runs whether or not an exception was thrown, short of crash or forcible termination (`System.exit(...)`).

### Modern Best Practice: `try-with-resources`
Since Java 7, any resource implementing `AutoCloseable` (like `Scanner`, `BufferedReader`, or JDBC `Connection`) should be opened inside `try (...)` so Java closes it automatically—even if an exception occurs—without risking hidden errors in a manual `finally` block:

```java
import java.io.File;
import java.io.FileNotFoundException;
import java.util.Scanner;

public class SafeFileReader {
    public static void main(String[] args) {
        try (Scanner scanner = new Scanner(new File("notes.txt"))) {
            while (scanner.hasNextLine()) {
                System.out.println(scanner.nextLine());
            }
        } catch (FileNotFoundException e) {
            System.out.println("File missing: " + e.getMessage());
        }
    }
}
```

> **Greek Philosophy Lens — Stoic *Prohairesis*:** You cannot always control whether a connection drops, but you control whether your resource cleanup executes without resentment.

---

## 11. Creating and Implementing Your Own Custom Exception Class

Built-in exceptions describe generic failures (`IOException`, `IllegalArgumentException`), but domain code often speaks a sharper language—such as `InsufficientFundsException` or `InvalidAgeException`.

### Steps to Create a Custom Exception
1. **Choose the parent class:**
   * Extend **`Exception`** to make a **checked** custom exception (callers must handle or declare it).
   * Extend **`RuntimeException`** to make an **unchecked** custom exception (optional handling).
2. **Add constructors** that forward a descriptive message (and optional root cause `Throwable`) to `super(...)`.
3. **Throw it** in business logic with `throw new YourCustomException("...")`.
4. **Declare & handle it** with `throws` and `try-catch`.

### Complete Example: `InsufficientFundsException`
```java
// 1. Custom checked exception
class InsufficientFundsException extends Exception {
    public InsufficientFundsException(String message) {
        super(message);
    }

    public InsufficientFundsException(String message, Throwable cause) {
        super(message, cause);
    }
}

// 2. Domain class using 'throws' and 'throw'
class BankAccount {
    private double balance;

    public BankAccount(double initialBalance) {
        this.balance = initialBalance;
    }

    public void withdraw(double amount) throws InsufficientFundsException {
        if (amount <= 0) {
            throw new IllegalArgumentException("Withdrawal amount must be positive.");
        }
        if (amount > balance) {
            throw new InsufficientFundsException(
                "Requested " + amount + ", but available balance is " + balance
            );
        }
        balance -= amount;
        System.out.println("Withdrew " + amount + ". Remaining balance: " + balance);
    }
}

// 3. Caller handling the custom exception
public class BankApp {
    public static void main(String[] args) {
        BankAccount account = new BankAccount(500.0);
        try {
            account.withdraw(750.0);
        } catch (InsufficientFundsException e) {
            System.out.println("Transaction declined: " + e.getMessage());
        }
    }
}
```

> **Key Insight:** A good custom exception turns a cryptic stack trace into a sentence your domain team immediately understands.

---

## 12. Quick-Refresh Cheat Sheet

| Concept | Modern Tech / Syntax | Philosophical Anchor | One-Line Memory Hook |
| :--- | :--- | :--- | :--- |
| **Conditionals** | `if`, `else-if`, `switch` + `default` | Socratic Questioning | Ask the sharpest question first; always keep a fallback. |
| **Loops** | `for`, `for-each`, `while`, `do-while` | Measured Rhythm | `for` counts, `for-each` reads, `while` waits, `do-while` runs once. |
| **Flow Jumps** | `break`, `continue` | Disciplined Exit | Leave early when done; skip cleanly when irrelevant. |
| **Strings** | `equals`, `substring`, `split`, `String.join` | Immutability | Compare content with `equals`, never `==`. |
| **Packages & Imports** | `package`, `import`, `java.time`, `java.sql` | Civic Order | Mirror namespaces to folders; trim wildcards. |
| **Methods & Overloading** | `void`, parameters, `show(int)` / `show(String)` | Craft Specialization | Same intent, distinct signatures. |
| **Error vs. Exception** | `Throwable` $\rightarrow$ `Error` vs. `Exception` | Control vs. Chaos | Don't catch JVM `Error`s; recover from `Exception`s. |
| **Checked vs. Unchecked** | `Exception` vs. `RuntimeException` | Contracts vs. Alarms | Checked = external contract; unchecked = logic bug. |
| **`throw` vs. `throws`** | `throw new X()` vs. `void f() throws X` | Action vs. Promise | `throw` fires the flare; `throws` warns the caller. |
| **Cleanup** | `finally`, `try-with-resources` | Stoic Composure | Never mask root causes inside `finally`; prefer `try (...)`. |
| **Custom Exceptions** | `class MyEx extends Exception` | Named Truth | Name domain failures clearly instead of generic errors. |

---

> *“A resilient system is not one where nothing ever breaks—it is one that knows how to answer when it does.”*