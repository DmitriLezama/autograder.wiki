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
Users can generate feedback reports for individual submissions in pdf format containing the student name, id, marks per class and tables containing the details of mark allocation per test per class.

---

## Handling Student Submissions
Student submissions must strictly adhere to the naming format 
```
FirstName_LastName_9DigitStudentID_A1.zip
```
For each valid submission, the student's first name, last name, and student ID are extracted directly from the file name.

Submissions that do not follow this exact naming convention will receive a grade of zero and throw an IllegalArgumentException when detected.

Submissions are expected to contain the `.java` and `.class` files in the root directory of the submission for the following classes: 
* Chatbot
* ChatbotGenerator
* ChatbotPlatform
* ChatbotSimulation

If files are missing or not in the root directory of the submission when extracted, the submission is awarded 0 marks for the missing class. For the files which are present, the corresponding test suite is performed on the class and marks are awarded.
Submissions are awarded 0 marks if:
* The submission is not a `.zip` file
* The submission is empty
* The submission contains no `.class` and `.java` files
* All tests in the test suite fail


---
## Adherence to SOLID Principles
---
### S - Single Responsibility Principle (SRP)
A class should have only one reason to change, meaning it should handle only one responsibility, allowing easier maintenance. The `Yaml` class handles only the responsibility of parsing a `.yaml` file, ensuring that it remains focused on one specific task, which makes it easier to maintain and test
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
---
### O - Open/Closed Principle
Classes should be open for extension but closed for modification, enabling new functionality without altering existing code.`GradingFacade` is closed for modification as it contains a `GradeFactory` instance which handles the logic for creating different realizations of `GradeTemplate` while being open for extension.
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
---
### L - Liskov Substitution Principle
Subtypes must be replaceable with their base types without affecting the correctness of the program. This principle is upheld in the following example. In `App.java`, the `GradingFacade()` instance is declared with the static type `Facade`. Since `GradingFacade` implements the `Facade` interface and provides the expected behavior (such as the `processSubmissions()` method), it can be used anywhere that a `Facade` is expected.  
```java
public class App {
    public static void main(String[] args) {
        Facade facade = new GradingFacade();
        facade.processSubmissions(Constants.SUBMISSIONS);
    }
```

---
### I - Interface Segregation Principle
Clients should not be forced to implement interfaces they don’t use; instead, use smaller, more specific interfaces. The interfaces in this project do not force implementations of unwanted methods and express clear separation of concerns.

Grade Interface:
```java
public interface Grade {
    public abstract int getMarks();

    public abstract int getTotalMarks();

    public abstract Map<String, Integer> getTestFeedback();
}

```
PDF Interface:
```java
public interface PDF {
    public abstract void generate(AssignmentDetails assignmentDetails);
}
```
"The Grade and PDF interfaces are designed to be specific to the functionalities they represent, ensuring that implementations only need to deal with the methods relevant to them and avoid unnecessary complexity."

---
### D - Dependency Inversion Principle
High-level modules should depend on abstractions, not concrete implementations, promoting decoupling and flexibility. `App.java` contains a `GradingFacade` instance but does not depend on it since the static type of the object is `Facade`, meaning that `App` depends on the abstraction and is decoupled from the concrete `GradingFacade` class. 
```java
public class App {
    public static void main(String[] args) {
        Facade facade = new GradingFacade();
        facade.processSubmissions(Constants.SUBMISSIONS);
    }
}
```
[Home](https://github.com/DmitriLezama/autograder/wiki)