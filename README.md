# Design Patterns

This repository is dedicated to explaining and applying common design patterns for software development in both Java and Python. Design patterns are proven solutions to recurring design problems. They help developers build flexible, maintainable, and scalable applications.

## Overview

Design patterns are grouped into three main categories:

- **Creational Patterns**: Manage object creation and encapsulate the instantiation process.
- **Structural Patterns**: Organize classes and objects into larger structures while keeping them flexible and efficient.
- **Behavioral Patterns**: Define common communication patterns between objects and classes.

This README introduces each category and explains how the patterns are typically implemented in Java and Python.

---

## 1. Creational Patterns

### Singleton

- Java: Use a private constructor, a static instance field, and a public static accessor method.
- Python: Use a module-level object, a class with a single shared instance, or metaclass logic.

Why use it: Ensures a class has only one instance and provides a global access point.

### Factory Method

- Java: Define an interface or abstract class with a factory method that returns products.
- Python: Use class methods or functions to encapsulate object creation logic.

Why use it: Decouples client code from concrete class instantiation and supports polymorphism.

### Abstract Factory

- Java: Provide an interface for creating families of related objects without specifying concrete classes.
- Python: Implement families of related factories using classes or factory functions.

Why use it: Ensures compatibility among products from the same family and abstracts creation details.

### Builder

- Java: Use a nested `Builder` class to construct complex objects step-by-step.
- Python: Use a fluent builder class or factory functions with optional arguments.

Why use it: Simplifies construction of complex objects and improves code readability.

### Prototype

- Java: Clone objects using the `Cloneable` interface or custom copy constructors.
- Python: Use the `copy` module or implement custom `__copy__` / `__deepcopy__` methods.

Why use it: Creates new objects by copying existing ones, reducing creation cost.

---

## 2. Structural Patterns

### Adapter

- Java: Implement adapters by wrapping one interface with another implementation.
- Python: Create wrapper classes or use duck typing to adapt objects to new interfaces.

Why use it: Enables incompatible interfaces to work together.

### Decorator

- Java: Wrap objects with decorator classes that implement the same interface.
- Python: Use wrapper classes or function decorators to add behavior dynamically.

Why use it: Adds responsibilities to objects at runtime without modifying existing code.

### Facade

- Java: Provide a simplified interface to a complex subsystem.
- Python: Create a simple wrapper module or class that exposes only essential operations.

Why use it: Hides complexity and improves usability for common tasks.

### Proxy

- Java: Use proxy classes to control access to another object.
- Python: Implement wrapper classes that forward requests and manage access.

Why use it: Adds control, laziness, logging, or access management around an object.

### Composite

- Java: Compose objects into tree structures and treat them uniformly through a common interface.
- Python: Create recursive container objects that behave like leaves and composites.

Why use it: Represents part-whole hierarchies and enables uniform treatment of objects.

---

## 3. Behavioral Patterns

### Strategy

- Java: Define a family of algorithms using interfaces and inject the chosen implementation.
- Python: Use callable objects, functions, or classes implementing a common interface.

Why use it: Allows selecting algorithms at runtime and keeps behavior separate from clients.

### Observer

- Java: Use observer interfaces and observable subjects to notify listeners of state changes.
- Python: Use callback lists, signals, or event dispatcher implementations.

Why use it: Implements event-driven communication and loose coupling between objects.

### Command

- Java: Encapsulate actions as command objects with an execute method.
- Python: Use callable classes or functions to represent commands.

Why use it: Supports undo/redo, queuing, scheduling, and decouples requesters from handlers.

### Iterator

- Java: Provide iterator objects with `hasNext()` and `next()`.
- Python: Implement `__iter__()` and `__next__()` or use generator functions.

Why use it: Enables sequential access to a collection without exposing its internals.

### Template Method

- Java: Define a base class with a fixed algorithm flow and abstract steps.
- Python: Use base classes with overridable methods or functions with callback hooks.

Why use it: Standardizes control flow while delegating specific steps to subclasses.

### Chain of Responsibility

- Java: Build a chain of handler objects that pass requests along until one handles them.
- Python: Connect handler objects or functions in sequence to process requests.

Why use it: Decouples sender and receiver and supports dynamic request routing.

---

## Java vs Python Design Pattern Differences

- **Static typing vs dynamic typing**: Java relies on interfaces and explicit types; Python often leverages duck typing and simpler abstractions.
- **Boilerplate**: Java implementations are more verbose. Python can be more concise using functions, decorators, and dynamic features.
- **Inheritance and interfaces**: Java frequently uses interfaces and abstract classes. Python can use abstract base classes but often achieves the same goals with plain classes and protocols.
- **Language idioms**: Some patterns are built into Python. For example, Python’s iterator protocol and decorators reduce the need for explicit iterator/decorator classes.

---

## How to Use This Repository

- Add pattern examples under language-specific folders such as `java/` and `python/`.
- Include sample implementations, UML diagrams, and usage notes.
- Document when each pattern is appropriate and the trade-offs involved.

## Recommended Patterns for Common Situations

- Use **Singleton** for shared resources with single-instance requirements.
- Use **Factory** to isolate creation logic from application code.
- Use **Decorator** to extend behavior without modifying existing classes.
- Use **Strategy** for interchangeable algorithms.
- Use **Observer** for event-driven and publish/subscribe systems.

---

## Further Reading

- "Design Patterns: Elements of Reusable Object-Oriented Software" by Erich Gamma, Richard Helm, Ralph Johnson, and John Vlissides
- "Head First Design Patterns" by Eric Freeman and Elisabeth Robson
- Python documentation on `abc`, `functools`, and `collections`
- Java documentation on `java.util`, interfaces, and patterns

---

## License

This repository is open for educational use and example code contributions.
