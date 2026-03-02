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
- [Lesson 02 Video](https://iselpt-my.sharepoint.com/:v:/g/personal/lfalcao_cc_isel_pt/IQCMFZfaIvtsTZr8SvsOpE0yAWiI9Ipx2WC1lulKibACfAk?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=Addy7e)

---
