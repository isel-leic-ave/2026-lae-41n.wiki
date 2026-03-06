**Lessons:**

* _23-02-2025_ - [Lesson 02 - Introduction and Modern VMs](#lesson-02)
* _27-02-2025_ - [Lesson 03 - JVM componentes and Type System](#lesson-03)

***

## <a name="lesson-02">Lesson 02 - Introduction and Modern VMs</a>

_23-02-2025_ - C.0.08

### Class Summary:

- Initial course setup and GitHub Classroom platform introduction
- Introduction to fundamental concepts of virtual machines and compilation
- Comparison between compiled and interpreted languages using Java, Kotlin, and JavaScript examples
- Explanation of the Java Virtual Machine (JVM) as a solution for code portability
- Practical demonstration of compilation and execution of simple programs
- Introduction to JVM type system and .class file generation

### Topics:

### Course Setup

- GitHub Classroom configuration for individual labs
  - Link available on course webpage
  - Individual repositories created automatically
  - Confirmation email sent to accept repository access
- Lab evaluation structure
  - Individual work doesn’t count directly toward grade
  - Knowledge acquired will be assessed later
  - Goal is understanding, not just completing tasks
- Group project based on code optimization from previous LDS projects

### Programming Language Diversity

- Languages mentioned by students: Java, Python, Assembly, Scala, C, HTML, CSS, SQL, Kotlin
- Reasons for multiple programming languages:
  - Different objectives (SQL for queries, HTML for structure, CSS for presentation)
  - Suitability for specific problem types
  - Natural evolution - newer languages improve limitations of older ones
  - Example: Kotlin as significant improvement over Java (less code for same functionality)

### Compilation vs Interpretation

- Fundamental differences in development experience:
  - **Compiled languages (Java, Kotlin)**: Source code → Compiler → Executable code
  - **Interpreted languages (JavaScript)**: Source code executed directly by interpreter
- Compilation advantages:
  - Error detection at compile time (before execution)
  - Greater safety compared to runtime-only error detection

### Portability Problem

- Historical challenge: Combination of multiple variables
  - L languages × A architectures × S operating systems = L×A��S compilers needed
- Practical example: Java download shows different versions
  - Windows x64, Linux x64, Linux ARM64, macOS ARM64, macOS x64
- Limitation: Programs compiled for one platform don’t work on another
  - Need to recompile for each target architecture
  - Portability only at source code level

### Virtual Machine Solution

- Innovative concept: Virtual machine as intermediate layer
  - Source code → Compiler → Virtual machine bytecode
  - Virtual machine implemented for each real platform
- Model advantages:
  - “Write once, run anywhere” - single compilation, universal execution
  - Binary-level portability (not just source code)
  - Significant reduction in number of compilers needed

### Java Virtual Machine (JVM)

- Java ecosystem components:
  - **Java Language**: Programming syntax
  - **Java Framework**: Standard libraries
  - **JVM**: Virtual machine for execution
- Difference between JDK and JRE:
  - **JRE (Java Runtime Environment)**: For running Java applications
  - **JDK (Java Development Kit)**: JRE + development tools (including compiler)
- Multiple distributions available: Corretto (Amazon), Oracle, Eclipse, Microsoft, IBM

### Evolution to Multiple JVM Languages

- Languages that compile to JVM: Java, Kotlin, Scala, Clojure
- Each language has specific compiler for JVM bytecode
- Interoperability: Compiled code from different languages can interact
- Microsoft CLR as alternative: Microsoft’s response after litigation with Sun Microsystems

### Practical Demonstration

- Simple Kotlin program compilation
  - Automatic generation of .class files
  - Rule: One .class file per defined type
- JVM type system:
  - Minimum loading granularity is the type
  - Each type must be in separate file
- Kotlin vs Java comparison:
  - Kotlin allows global functions (more concise)
  - Java requires encapsulation in classes
  - Kotlin compiler automatically generates classes for global functions

### JIT (Just-In-Time) Compilation

- Two translation phases:
  1. **Compile time**: Source code → JVM bytecode
  2. **Runtime**: Bytecode → Native code (via JIT compiler)
- Evolution from interpretation to JIT compilation for better performance
- Modern JavaScript also uses JIT compilation

### Demonstrated Interoperability

- Practical example: Class compiled in Kotlin used in Java code
- Source language irrelevance after compilation
- Full access to Java framework from any JVM language
## Resources:

- [Lab1](https://github.com/isel-leic-ave/2026-lae-41n/blob/main/Lesson02/lab1-guide.md)
- [Lesson Code in Github](https://github.com/isel-leic-ave/2026-lae-41n/tree/main/Lesson02)
- [Lesson 02 Recording](https://iselpt-my.sharepoint.com/:v:/g/personal/lfalcao_cc_isel_pt/IQCMFZfaIvtsTZr8SvsOpE0yASSPkT_wOemRrFIYVjYGWTs?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=xYqGax)

---


## <a name="lesson-03">Lesson 03 - JVM componentes and Type System</a>

_27-02-2025_ - C.2.07

### Class Summary

- Lesson 03 of LAE (Languages and Execution Environments) focused on the dynamic loading of types in the JVM
- Explored the JVM class loading mechanism and its implications for program execution
- Examined bytecode structure using javap disassembler tool
- Introduced type systems as fundamental concepts governing programming languages
- Distinguished between primitive and non-primitive types in Java and JVM contexts

### Topics

### Dynamic Class Loading in JVM

- **ClassLoader demonstration with compilation example**
  - Compiled App.java containing multiple types (X, Y classes)
  - Each type generates separate .class files (X.class, Y.class)
  - JVM’s minimum distribution unit is the .class file containing type metadata
- **Runtime loading behavior**
  - Classes are loaded dynamically only when needed during execution
  - Error only occurs when attempting to access missing class (e.g., when pressing enter)
  - Demonstrated by removing X.class file - program runs until X class is actually referenced
- **Entry point mechanics**
  - JVM requires class name (not filename) as parameter to java command
  - Any class can serve as entry point if it contains public static void main(String[] args)
  - JVM searches for main method in specified class to begin execution

### Advantages and Disadvantages of Dynamic Loading

- **Benefits of dynamic loading**
  - Smaller executable size - only loads necessary classes
  - Allows runtime flexibility and modular updates
  - Can update library classes without recompiling dependent code (if compatibility maintained)
- **Compatibility requirements**
  - Method signatures must remain unchanged (name, parameters, return type)
  - Breaking signature compatibility causes NoSuchMethodError at runtime
- **Runtime error risks**
  - Some errors only manifest when specific code paths are executed
  - Applications can run for months before encountering missing class errors
  - Contrast with static linking where all dependencies verified at compile time

### JVM Internal Components

- **ClassLoader responsibilities**
  - Loads .class files into memory when required
  - Programmers can access ClassLoader programmatically for custom behavior
  - Used for security validation (local vs. remote code policies)
- **Verifier role**
  - Validates that loaded classes conform to compile-time contracts
  - Ensures method signatures match expected interfaces
  - Performs runtime verification of type compatibility

### Bytecode Analysis with javap

- **Tool introduction and usage**
  - javap is command-line disassembler included with JDK
  - Shows actual JVM bytecode rather than high-level language representations
  - Critical for understanding what actually exists in .class files vs. IDE interpretations
- **Kotlin compilation example**
  - Kotlin allows global functions but JVM requires all functions in classes
  - Compiler creates synthetic class (AppKt) containing main method wrapper
  - Demonstrates translation between language type systems
- **Command options**
  - Basic usage: javap ClassName shows method signatures
  - -c flag displays bytecode instructions
  - -v (verbose) shows complete metadata including constant pool tables

### Type Systems Introduction

- **Definition and importance**
  - Type system serves as the “constitution” of a programming language
  - Defines rules governing the language and available types
  - Different languages have different type system complexity levels
- **Universal type categories**
  - All programming languages distinguish between primitive and non-primitive types
  - Primitive types designed for performance optimization
  - Non-primitive types provide more complex functionality
- **Value vs. Reference semantics**
  - Primitive types manipulated by value (copying actual data)
  - Non-primitive types use references (copying memory addresses)
  - Immutable types (like String in Kotlin) can behave like primitives for optimization
- **JVM vs. language type systems**
  - JVM has its own type system separate from source languages
  - Compilers must translate between language and JVM type systems
  - Example: Kotlin treats String as primitive, JVM treats it as non-primitive reference type

---

## Resources:

- [Lesson Code in Github](https://github.com/isel-leic-ave/2026-lae-41n/tree/main/Lesson03)

- [Lesson 03 recording](https://iselpt-my.sharepoint.com/:v:/g/personal/lfalcao_cc_isel_pt/IQBkcRsep-lxSpjyWdQ_dFakAbAc53IWSk2_6U1jyvCx4lw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=SMTISl)

---