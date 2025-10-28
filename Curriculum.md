# C# Learning Curriculum

## Overview
This document provides a structured learning path for mastering C# fundamentals and advanced concepts through hands-on practice with GitHub Copilot.

---

## Module 1: Project Setup and Basic Configuration

### 1.1 Console Application Setup
**Objective:** Create a new C# Console Application (.NET 8 or higher)

**Key Concepts:**
- Project structure and organization
- Using directives (`using System;`)
- Namespace declarations
  - Traditional block syntax: `namespace SampleNamespace { ... }`
  - File-scoped namespace syntax: `namespace SampleNamespace;`
- Top-level statements (introduced in .NET 6)
- Program entry point (`Main` method)

**Copilot Command:**
```
"Create a new C# Console Application (.NET 8 or higher). In the main file (Program.cs), set up the basic structure including 'using' directives, namespaces, and main methods."
```

**Learning Activities:**
1. Create a basic "Hello World" application
2. Experiment with both namespace syntax styles
3. Understand the difference between top-level statements and traditional Main method

---

## Module 2: Type System and Basic Structures

### 2.1 Value Types vs Reference Types
**Objective:** Understand memory allocation and behavior differences

**Key Concepts:**
- **Value Types** (`struct`, `enum`)
  - Stack allocation
  - Copy-by-value behavior
  - No garbage collection overhead
- **Reference Types** (`class`, `interface`, `array`, `delegate`)
  - Heap allocation
  - Copy-by-reference behavior
  - Garbage collection

**Copilot Command:**
```
"Create a 'Class' and a 'Struct' in the project. Write examples showing the fundamental differences between Classes and Structs, specifically demonstrating 'Reference Types' and 'Value Types'. Also add a 'Record Class' for data models."
```

**Learning Activities:**
1. Create a `Person` class (reference type)
   - Test reference equality
   - Demonstrate how changes affect all references
2. Create a `Coordinate` struct (value type)
   - Test value copying behavior
   - Show independent modifications
3. Compare memory behavior with practical examples

### 2.2 Record Types
**Objective:** Master modern data modeling with records

**Key Concepts:**
- Value equality vs reference equality
- Immutability patterns
- `with` expressions (non-destructive mutation)
- Positional syntax
- Auto-generated `ToString()`, `Equals()`, `GetHashCode()`

**Copilot Command:**
```
"Create a 'Product' record class demonstrating value equality. Show that two separate instances are equal if all their properties match. Demonstrate the 'with' expression for creating modified copies."
```

**Learning Activities:**
1. Define a `Product` record with properties
2. Test value equality between instances
3. Use `with` to create modified copies
4. Compare behavior with regular classes

---

## Module 3: Object-Oriented Programming Principles

### 3.1 Classes and Objects
**Objective:** Master class definition and instantiation

**Key Concepts:**
- Class members (fields, properties, methods)
- Access modifiers (`public`, `private`, `protected`, `internal`)
- Constructors and object initialization
- Static vs instance members

**Learning Activities:**
1. Create classes with various member types
2. Implement constructors with different parameters
3. Use object initializers
4. Work with static members

### 3.2 Inheritance
**Objective:** Understand code reuse through inheritance

**Key Concepts:**
- Base and derived classes
- Single inheritance model
- `virtual` and `override` keywords
- Abstract classes and methods
- `sealed` keyword to prevent inheritance
- `base` keyword for accessing base class members

**Copilot Command:**
```
"Create a base class 'WorkItem' and a derived class 'ChangeRequest' to demonstrate inheritance. Define a virtual method in the base class and override it in the derived class to show polymorphism."
```

**Learning Activities:**
1. Create `WorkItem` base class with virtual methods
2. Create `ChangeRequest` derived class
3. Override base class methods
4. Test polymorphic behavior
5. Experiment with abstract classes

### 3.3 Polymorphism
**Objective:** Master runtime type behavior

**Key Concepts:**
- Virtual methods and overriding
- Method hiding with `new` keyword
- Runtime vs compile-time type resolution
- Upcasting and downcasting

**Learning Activities:**
1. Create inheritance hierarchy with virtual methods
2. Compare `override` vs `new` behavior
3. Test runtime type resolution
4. Work with base class references to derived objects

### 3.4 Interfaces
**Objective:** Define contracts for implementation

**Key Concepts:**
- Interface definition (naming convention: `IInterfaceName`)
- Implicit interface implementation
- Explicit interface implementation
- Multiple interface implementation
- Default interface methods (C# 8.0+)

**Copilot Command:**
```
"Define an 'ISaveable' interface. Create a 'Document' class implementing this interface, demonstrating both implicit and explicit interface implementations."
```

**Learning Activities:**
1. Define `ISaveable` interface with methods
2. Implement interface implicitly in a class
3. Implement interface explicitly
4. Demonstrate multiple interface implementation
5. Work with default interface methods

---

## Module 4: Advanced C# Features and Syntax

### 4.1 Anonymous Types
**Objective:** Work with dynamically shaped objects

**Key Concepts:**
- Anonymous type creation with `var`
- Read-only properties
- Type inference
- Projection initializers
- Usage in LINQ queries

**Copilot Command:**
```
"Write code examples demonstrating: 1. Anonymous types and projection initializers. 2. Tuple deconstruction and 'discard' usage. 3. Pattern matching with type checking and relational patterns."
```

**Learning Activities:**
1. Create anonymous objects with `new { Property = value }`
2. Use projection initializers: `new { x, y }`
3. Apply in LINQ queries
4. Understand limitations (method scope only)

### 4.2 Tuples and Deconstruction
**Objective:** Work with multiple return values efficiently

**Key Concepts:**
- Tuple syntax: `(string, int)`
- Named tuple elements
- Tuple deconstruction: `var (name, age) = person;`
- Discards: `_` for unused values
- Custom `Deconstruct` methods

**Copilot Command:**
```
"Create a method that returns multiple values using Tuples. Demonstrate deconstructing the tuple elements, using '_' (discard) for values we don't need."
```

**Learning Activities:**
1. Define methods returning tuples
2. Use named tuple elements
3. Deconstruct tuples into variables
4. Use discards for unwanted values
5. Implement custom `Deconstruct` method

### 4.3 Pattern Matching
**Objective:** Master modern conditional logic

**Key Concepts:**
- `is` expressions with patterns
- `switch` expressions
- Constant patterns
- Declaration patterns
- Type patterns
- Relational patterns (`<`, `>`, `<=`, `>=`)
- Logical patterns (`and`, `or`, `not`)
- Property patterns
- Discard pattern (`_`)

**Copilot Command:**
```
"Demonstrate pattern matching using 'switch' and 'is' expressions: a) Check if a variable is not null. b) Use relational patterns (< 32, > 212) to test a numeric value (e.g., temperature). c) Use discard pattern (_) to handle all unmatched cases."
```

**Learning Activities:**
1. Use `is not null` for null checking
2. Implement switch expressions with various patterns
3. Apply relational patterns for numeric ranges
4. Combine patterns with logical operators
5. Use property patterns for object testing

### 4.4 Records and With Expressions
**Objective:** Master immutable data patterns

**Key Concepts:**
- Record declaration
- Immutability by default
- `with` expressions for copying
- Value-based equality
- Positional records
- Record inheritance

**Copilot Command:**
```
"Create a record class instance and use the 'with' expression to create a new copy with modified properties (non-destructive mutation)."
```

**Learning Activities:**
1. Define records with properties
2. Use `with` to create modified copies
3. Test value equality
4. Work with positional records
5. Explore record inheritance

### 4.5 Generics
**Objective:** Write type-safe, reusable code

**Key Concepts:**
- Type parameters: `<T>`
- Generic classes: `GenericList<T>`
- Generic methods
- Type constraints: `where T : class`
- Generic interfaces
- Covariance and contravariance

**Copilot Command:**
```
"Create a generic list class (GenericList<T>) demonstrating how the type parameter 'T' acts as a placeholder until a type argument (like int or string) is specified."
```

**Learning Activities:**
1. Define generic classes with type parameters
2. Create generic methods
3. Apply type constraints
4. Implement generic interfaces
5. Work with collection generics

---

## Module 5: Discards and Advanced Patterns

### 5.1 Discards
**Objective:** Handle unused values explicitly

**Key Concepts:**
- Underscore `_` as discard variable
- Tuple deconstruction discards
- `out` parameter discards
- Standalone discards
- Pattern matching discards

**Learning Activities:**
1. Use discards in tuple deconstruction
2. Ignore `out` parameters: `DateTime.TryParse(..., out _)`
3. Standalone discards: `_ = arg ?? throw ...`
4. Apply in pattern matching

---

## Learning Methodology

### Approach
1. **Read Concept** - Understand the theory and syntax
2. **Use Copilot** - Generate initial code examples
3. **Experiment** - Modify and test the code
4. **Break It** - Intentionally create errors to understand boundaries
5. **Fix It** - Debug and resolve issues
6. **Extend It** - Add your own variations

### Best Practices
- ✅ Start each module by reading the concepts
- ✅ Use Copilot commands as provided
- ✅ Write comments explaining what you learn
- ✅ Create test cases for each concept
- ✅ Compare different approaches
- ✅ Keep code organized in separate files per topic
- ✅ Update Progress.md after completing each section

### Testing Strategy
- Write simple test methods for each concept
- Use `Console.WriteLine()` to verify behavior
- Compare expected vs actual results
- Test edge cases and error conditions

---

## Additional Topics to Explore

### Next Level Concepts
- LINQ (Language Integrated Query)
- Async/Await patterns
- Delegates and Events
- Exception handling
- Collections and data structures
- File I/O operations
- Dependency Injection
- Unit testing

### Resources
- Microsoft C# Documentation
- .NET API Browser
- C# Language Specification
- GitHub Copilot inline suggestions

---

## Completion Checklist

- [ ] Module 1: Project Setup
- [ ] Module 2: Type System
- [ ] Module 3: OOP Principles
- [ ] Module 4: Advanced Features
- [ ] Module 5: Discards and Patterns

---

**Last Updated:** October 28, 2025
**Target .NET Version:** .NET 8 or higher
