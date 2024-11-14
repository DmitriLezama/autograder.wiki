## Class Diagram
![image](https://github.com/user-attachments/assets/f8d38567-c804-41d8-9c4d-e00772ee9191)
---
## Use Cases

### Upload Student Submission(s) 
Users add a student submission to the system by adding it to `submissions.zip`.

### Extract Student Information
Users can extract the first name, last name and student ID from a submission in `submissions.zip` and store them in the system.

### Allocate Marks for Student Submission(s)
Users can allocate marks to submissions in `submissions.zip` by running the main in `App.java` which runs a thorough test suite on the java files in the submission and displays the marks allocated to each submission in the terminal output based on the result of the test suite.

### Generate Report for Student Submission(s)
Users can generate feedback reports for individual submissions in pdf format containing their name, student id, marks per class and tables containing the details of mark allocation per test per class.

---
## Adherence to SOLID Principles

### S - Single Responsibility Principle (SRP)
A class should have only one reason to change, meaning it should handle only one responsibility, allowing easier maintenance. The `Yaml` class adheres to this by handling the logic of parsing a `.yaml` file and providing no other utility.
```java
public class Yaml {
    Map<String, Map<String, Integer>> result = new HashMap<>();
    Map<String, Integer> currentSection = null;

    public Map<String, Map<String, Integer>> loadAs(InputStream inputStream) throws IOException {
        String content = new String(inputStream.readAllBytes());
        for (String line : content.split("\n")) {
            String trimmed = line.trim();
            if (trimmed.endsWith(":")) {
                result.put(trimmed.substring(0, trimmed.length() - 1), currentSection = new HashMap<>());
            } else if (trimmed.contains(":") && currentSection != null) {
                String[] parts = trimmed.split(":");
                currentSection.put(parts[0].trim(), Integer.parseInt(parts[1].trim()));
            }
        }
        return result;
    }
}
```

### O - Open/Closed Principle
Classes should be open for extension but closed for modification, enabling new functionality without altering existing code. The `GradingFacade` is closed for modification since as it contains a `GradeFactory` instance which handles the logic for creating different subclasses of `GradeTemplate` while being open for modification.
```java
public class GradingFacade implements Facade {
    private final AbstractGradeFactory gradeFactory = new GradeFactory();
    private final PDF pdf = new PDFGenerator();

    public void processSubmissions(String zipFilePath) {
        List<String> studentSubmissions = SubmissionExtractor.extractSubmissions(zipFilePath);
        for (String studentSubmission : studentSubmissions) {
            Submission.resetInstance(studentSubmission);
            AssignmentDetails result = this.processSubmission(studentSubmission);
            System.out.println(result.toString());
            pdf.generate(result);
        }
    }

    public AssignmentDetails processSubmission(String submissionDirectory) {
        List<Result> results = new AssignmentTestRunner().runAllTests();
        AssignmentGrade assignmentGrade = new AssignmentGrade(gradeFactory.createItems(results));
        StudentDetails student = new StudentDetails(submissionDirectory);
        return new AssignmentDetails(student, assignmentGrade);
    }
}
```

### L - Liskov Substitution Principle
Subtypes must be replaceable with their base types without affecting the correctness of the program.

### I - Interface Segregation Principle
Clients should not be forced to implement interfaces they don’t use; instead, use smaller, more specific interfaces.

### D - Dependency Inversion Principle
High-level modules should depend on abstractions, not concrete implementations, promoting decoupling and flexibility.
