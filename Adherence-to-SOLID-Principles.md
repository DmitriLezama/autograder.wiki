## Class Diagram
[to be implemented]

## SOLID Principles 
The SOLID principles are a set of five design principles that help software developers create maintainable, scalable, and flexible systems. These principles are widely regarded as best practices for object-oriented design. The acronym SOLID stands for:

**Single Responsibility Principle:**

The principle states that a class should have only a only single responsibility and makes classes easier to maintain, prevents unexpected side-effects of future changes and makes code easier to understand. All system classes in this model adhere to the principle as each class has no more that one responsibility. Some of these responsibilities may be utilities or services for clients to use. 

**Open/Closed Principle:**

"The principle states that software should be designed to allow new functionality to be added without modifying existing code. This prevents changes to a class from impacting dependent components. The autograder adheres to this principle by using predefined interfaces that specify the system's behavior. The system can be extended by creating new implementations of these interfaces, ensuring that the core autograder code remains unchanged. This approach enables the addition of new features while maintaining system stability."