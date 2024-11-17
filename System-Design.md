## System Architecture

The system is built using a [layered architecture](https://miro.medium.com/v2/resize:fit:380/1*IqmVEFuKDbQJdkND5GZxDQ.png) consisting of **Structures**, **Services**, and **Interfaces**.

**Structures** correspond to the domain or data layer in Domain-Driven Design (DDD). They are responsible for holding the application's state and entities, as well as modeling real-world objects, such as domain objects like `AssignmentDetails`.

**Services** represent the service layer, containing the business logic of the application. This includes components like the `TestRunner`, which runs tests for assignments.

**Interfaces** serve as the abstraction layer, defining abstract contracts that enable loose coupling and provide necessary functionality. For example, the `TestRunner` interface outlines the required behaviors for any test runner implementation.

## Submission Grading

## Development Cycle
