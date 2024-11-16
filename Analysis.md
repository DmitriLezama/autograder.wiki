# Major Requirements

* The system must accept a zipped file containing all student submissions for Assignment 1 of Object-Oriented Programming I.
* Expected structure of `submissions.zip`:

    ```java
    submissions/
        John_Smith_816000000_A1/
        Jane_Doe_816000001_A1/
    ```
* The system must extract and process zero or more Java files in each student’s zipped submission.
* Expected structure of student submission:
    ```java
    John_Smith_816000000_A1/
        ChatBot.java
        ChatBotGenerator.java
        ChatBotPlatform.java
        ChatBotSimulation.java
    ```

* The system must evaluate the functionality and correctness of the Java classes in each student submission based on assignment specifications.

* The system must assign an overall score for each student submission based on the assignment rubric.

* The system must generate a PDF for each student submission containing the overall score obtained and detailed feedback on the passed and failed test cases.


# Use Cases

## Submission Processing

**Pre-condition:**
A ZIP file containing student submissions.

**Description:**
The autograder processes submissions using the `GradingFacade`. It accepts the provided ZIP file and extracts the submissions using the `SubmissionExtractor`, organizing them into folders for grading.

## Submission Grading

**Pre-condition:**
Student submissions have been successfully extracted and organized.

**Description:**
The autograder uses the `GradingFacade` to manage the grading of student submissions. The `GradingFacade` validates the Java files in each student submission against predefined test cases using the `AssignmentTestRunner` class. Grades are then assignment based on the passed test cases and an overall score is calculated for each class which is store in `AssignmentGrade`.

## Feedback Generation

**Pre-condition:**
Student submission pas been processed and graded.

**Description:**
The autograder uses the `GradingFacade` to generate an individual PDF report for each student submission using the `PDFGenerator` class. The PDF contains the overall score and breakdown of scores for each class. It also provides detailed description of all test cases, highlighting passed and failed tests.

# Target Students
* The primary users of this system would be the course instructor and markers for Object-Oriented Programming I.
* Undergraduate students taking the Object-Oriented Programming I course also benefit from this system by gain clear and detailed feedback on assignment submission