## System Architecture

The system is built using a [layered architecture](https://miro.medium.com/v2/resize:fit:380/1*IqmVEFuKDbQJdkND5GZxDQ.png) consisting of **Structures**, **Services**, and **Interfaces**.

**Structures** correspond to the domain or data layer in Domain-Driven Design (DDD). They are responsible for holding the application's state and entities, as well as modeling real-world objects, such as domain objects like `AssignmentDetails`.

**Services** represent the service layer, containing the business logic of the application. This includes components like the `TestRunner`, which runs tests for assignments.

**Interfaces** serve as the abstraction layer, defining abstract contracts that enable loose coupling and provide necessary functionality. For example, the `TestRunner` interface outlines the required behaviors for any test runner implementation.

## Submission Grading

**Submission Extraction**
- The `SubmissionExtractor` class handles the extraction of submissions from the uploaded `submission.zip` file. The submissions are extracted and organized into directories, each corresponding to an individual student's submission..

**Submission Testing**
- The `AssignmentTestRunner` class runs predefined test cases on each submission. These tests evaluate the correctness and behavior of the code based on the assignment specifications.

**Submission Grading**
- The results of `AssignmentTestRunner` are passed to the `GradeFactory`, where grades are allocated for each test case based on whether it passed or failed. These grades are then stored in `AssignmentGrade` along with more descriptive feedback for each test case. `StudentDetails` are also extracted from the submission and stored in an `AssignmentDetails` object, along with the `AssignmentGrade`.

**Feedback Generation**
- The `PDFGenerator` class creates a detailed report for each submission using the `AssignmentDetails`. This report includes the overall score obtained as well as detailed feedback on passed and failed test cases.

## Development Cycle

This software system was developed using an iterative approach, organized into distinct phases: Development, Testing, and Refactoring.

The **Development** phase focuses on introducing new functionality through extensions.  
The **Testing** phase ensures the correctness and performance of pre-existing functionality.  
The **Refactoring** phase aims to improve the modularity and extensibility of the codebase.

Development and testing phases can occur in parallel, as long as interfaces are agreed upon and adhered to. Refactoring is typically done concurrently or one at a time, with careful attention to the main branch.

For more details on this workflow, refer to our [internal docs](https://docs.google.com/document/d/1U_f2KmwbQ1FwOutIOmsL3G9XE6dF1APOnVC6Vo66Txo/edit?usp=sharing).