**Lessons:**

* _23-02-2025_ - [Lesson 02 - Introduction and Modern VMs](#lesson-02)
* _27-02-2025_ - [Lesson 03 - JVM componentes and Type System](#lesson-03)
* _02-03-2025_ - [Lesson 04 - Kotlin Type System and Data Classes](#lesson-04)
* _06-03-2025_ - [Lesson 05 - OOP, Inheritance, and JVM Bytecode](#lesson-05)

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

## <a name="lesson-04">Lesson 04 - Kotlin Type System and Data Classes</a>

_02-03-2025_ - C.0.08

### Class Summary:

- Continuation of type system study comparing Kotlin, JVM, and Java type systems
- Demonstrated how Kotlin’s high-level constructs translate to JVM bytecode through compiler work
- Explored the concept of data classes and their automatic code generation capabilities
- Illustrated the differences between classes and data classes in object handling (identity vs value semantics)
- Introduced the taxonomy of types available in Kotlin and their practical applications

### Topics:

#### Type System Foundations

- Type systems serve as the constitutional rules of programming languages
- All imperative languages have types that restrict possible operations
- Each language has its own type system with specific rules and available type categories

#### Three-Language Comparison Framework

- Kotlin: High-level language with rich type system
- JVM: Lower-level virtual machine type system
- Java: Direct mapping to JVM but more human-friendly than raw JVM instructions
- Java and JVM have nearly direct relationship since they were developed together

#### Kotlin Class Declaration Analysis

- Single line of Kotlin code (class Rectangle(private val height: Int, var width: Int)) contains multiple pieces of information:
  - Class creation with constructor
  - Constructor parameters definition
  - Property declarations with different mutability (val vs var)
  - Visibility modifiers (private)
- Properties have dual meaning: constructor parameters AND object properties initialized with those values

#### Java Equivalent Implementation

- Java requires significantly more verbose code for same functionality
- Must explicitly declare private fields
- Must implement getter and setter methods following naming conventions (getHeight(), setWidth())
- Constructor must manually assign parameters to fields
- Demonstrates the “no free lunch” principle: less writing requires more knowledge

#### Property vs Field Concepts

- Kotlin properties are logical access concepts (read/write operations)
- Java fields are data storage members with separate behavior methods
- Java best practice: private fields with public getter/setter methods for controlled access
- Allows validation and control (e.g., preventing negative values)

#### Compiler Translation Demonstration

- Compiled both Kotlin and Java versions to bytecode using javap tool
- Resulted in nearly identical JVM bytecode
- Shows compiler’s role in translating high-level constructs to lower-level equivalents
- Kotlin compiler generates significant boilerplate code automatically

#### Data Classes Deep Dive

- Adding data keyword to class dramatically increases generated methods
- Automatically implements:
  - toString() method showing class name and all property values
  - equals() method for value-based comparison instead of identity-based
  - copy() method for creating modified copies
  - Additional utility methods

#### Object Identity vs Value Semantics

- Regular classes: objects compared by identity (reference equality)
- Data classes: objects compared by content/value equality
- Demonstrated with examples showing false for regular classes, true for data classes with same values
- Use data classes when objects should be treated as value containers rather than unique entities

#### Type Taxonomy in Kotlin

- Available type categories: classes, data classes, enums, interfaces, objects, function types
- Each serves different purposes like tools in a toolbox
- Choice depends on intended use case and desired behavior
- Kotlin offers more options than Java’s limited taxonomy (classes, interfaces, enums only)

#### Global Functions and JVM Translation

- Kotlin allows global functions outside classes
- JVM doesn’t support global functions natively
- Compiler translates global functions to static methods in generated classes
- Shows how compiler bridges differences between language capabilities

#### Property Implementation Strategies

- Kotlin properties can be computed (val area get() = height * width)
- Compiler optimizes: computed properties don’t generate backing fields
- Value calculated at call time rather than stored
- Demonstrates compiler intelligence in code generation optimization

## Resources:

- [Lab2](https://github.com/isel-leic-ave/2026-lae-41n/blob/main/lesson04-type-system/lab2-guide.md)
- [Lesson Code in Github](https://github.com/isel-leic-ave/2026-lae-41n/tree/main/lesson04-type-system)
- [Lesson 04 recording](https://iselpt-my.sharepoint.com/:v:/g/personal/lfalcao_cc_isel_pt/IQA62u4Yn7kZQLfiQ3FCdwsmAZpYeL1ZCwyN9HL2Ej0GwGU?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=n5DQgG)

---


## <a name="lesson-05">Lesson 05 - OOP, Inheritance, and JVM Bytecode</a>

_06-03-2025_ - C.0.08

### Class Summary:

- Explanation of object-oriented programming fundamentals in Java
- Class hierarchy concepts and inheritance mechanisms
- Casting operations: upcasting (safe) and downcasting (requires runtime verification)
- JVM bytecode examination: evaluation stack architecture and instruction execution
- Analysis of checkcast instruction for runtime type verification

### Topics:

### Object-Oriented Programming Foundations

- Java and JVM languages support object-oriented programming paradigm
  - Became dominant during 1980s-2000s period
  - Not a universal solution but offers specific advantages
  - Modern technologies complement rather than replace OOP
- Objects serve as primary components in OOP systems
  - Objects are instances of classes
  - Classes act as blueprints defining object characteristics and behaviors

### Class Definition and Purpose

- Classes represent real-world concepts (both physical and abstract entities)
  - Example: Student class represents physical entities with specific attributes
  - Example: Invoice class represents abstract business concepts
- Classes define data characteristics and possible operations
- Each object follows the same structure but contains different values

### Three Pillars of Object-Oriented Languages

1. Abstract Data Types
   - Ability to define custom data types through classes
   - Includes interfaces, enumerations, and other type constructs
   - Each type serves different scopes and purposes
2. Inheritance Capability
   - Primary purpose: eliminate code duplication
   - Enables creation of specialized classes from general ones
   - Example: Person class as base, Student and Professor as specialized classes
3. Third pillar (to be covered in future lessons)

### Inheritance Mechanisms

- Inheritance relationship: “extends” keyword creates parent-child relationships
  - Child classes inherit all properties and methods from parent classes
  - Child classes can add their own specific characteristics
  - Strong relationship: “all B’s are A’s” but “not all A’s are B’s”
- Type compatibility rules
  - Objects can be assigned to variables of parent types (upcasting)
  - Parent type variables can only access parent class members
  - Two types involved: variable type (compile-time) and object type (runtime)

### Casting Operations Analysis

- Upcasting (safe operations)
  - Converting from child type to parent type
  - Always safe because child objects contain all parent characteristics
  - No runtime verification required
  - Example: assigning C object to A variable
- Downcasting (potentially unsafe operations)
  - Converting from parent type to child type
  - Requires explicit cast operator
  - Compiler cannot verify safety at compile-time
  - Runtime verification mandatory through checkcast instruction

### Multiple Inheritance Discussion

- Java supports only single inheritance of implementation
  - C++ supported multiple inheritance but caused significant problems
  - Diamond problem: inheriting same parent class through multiple paths
  - Modern languages (Java, Kotlin, Python, C#) avoid multiple inheritance
  - Interface inheritance remains supported (different concept)

### JVM Bytecode Architecture

- Stack-based virtual machine design
  - Evaluation stack serves as primary computation mechanism
  - Instructions either push values onto stack or pop values from stack
  - Stack follows LIFO (Last In, First Out) principle
- Instruction categories and delta values
  - Load instructions (iconst, ldc): positive delta (add to stack)
  - Store instructions: negative delta (remove from stack)
  - Arithmetic operations (iadd): neutral delta (consume operands, produce result)
  - Method invocations: delta = parameters - return_values

### Bytecode Instruction Examples

- Constant loading: iconst_2, iconst_3 place immediate values on stack
- Variable operations: istore_0, iload_0 transfer between stack and local variable table
- Arithmetic: iadd consumes two integers, produces sum result
- Method calls: invokestatic requires parameters on stack, may leave return value
- Stack manipulation: pop removes unused return values, swap reorders stack elements

### Runtime Type Verification

- Checkcast instruction implementation
  - Generated by compiler for explicit downcasting operations
  - Verifies object type matches expected cast type at runtime
  - Delta of zero: leaves object reference on stack if successful
  - Throws ClassCastException if verification fails
- Local variable table structure
  - Each method maintains table of local variables and parameters
  - Variables identified by numeric indices (0, 1, 2, etc.)
  - Enables efficient bytecode generation and execution

## Resources:

- [Lesson Code in Github](https://github.com/isel-leic-ave/2026-lae-41n/tree/main/lesson05-boxing-unboxing)
- [Lesson 05 recording](https://iselpt-my.sharepoint.com/:v:/g/personal/lfalcao_cc_isel_pt/IQD80NO0uLaIQ6ApBf_bptvCAVRmI_gtzpe3vYGBSUNKqa0?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=u18ELV)