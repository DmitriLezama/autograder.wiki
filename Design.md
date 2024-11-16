## Class Diagram
[to be added]

## SOLID Principles
 
The **SOLID principles** are design guidelines that ensures software is maintainable, scalable, and flexible. It consist of five principles which address different aspects of object-oriented design to improve code quality.

---

**Single Responsibility Principle:**

The SRP dictates that classes should only have one reason to change, meaning they only have one responsibility. In this system, each class is designed to handle a specific task, ensuring that it adheres to SRP by maintaining clear and focused responsibilities.

---

**Open/Closed Principle:**

The OCP states that classes should be open for extension but closed for modification. The system follows this by utilizing interfaces, enabling the addition of new functionality without altering existing code. For instance, the `MarkSchemeLoaderStrategy` interface enables the mark scheme to be parsed from additional file formats, such as a `.json` file.

---

**Liskov Substitution Principle:**

The LSP asserts that objects of a superclass should be replaceable with objects of its subclasses without affecting the application's functionality. This principle is upheld throughout the system and can be seen with the `GradeTemplate` abstract class. Any subclass of GradeTemplate can seamlessly replace a GradeTemplate object without disrupting the program's behavior, ensuring correctness and maintaining expected functionality.

---

**Interface Segregation Principle:**

The ISP emphasizes that interfaces should not force subtypes to implement methods they do not use. The interfaces within this system are modular, avoiding unnecessary generalizations and ensuring subtypes only implement methods they require.

---

**Dependency Inversion Principle:**

The DIP states that low level modules should not depend on high level modules but rather they should both depend on abstractions. All implemented modules depend on interfaces which acts as the abstraction between module levels. Additionally, the DIP states that abstractions should not depend on details but details should depend on abstractions. The system interfaces are written to define the necessary behavior and the corresponding realizations must implement them.