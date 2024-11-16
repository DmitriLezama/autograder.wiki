# Major Requirements

**1. The system should accept a zipped file containing all student submissions for Object-Oriented Programming I Assignment 1.**
* Expected structure of `submissions.zip`:

    ```java
    submissions/
        Firstname_Lastname_816000000_A1/
        Firstname_Lastname_816000001_A1/
    ```
**2. The system should extract and process zero or more Java files in each student’s zipped submission.**
* Expected structure of student submission:

    ```java
    Firstname_Lastname_816000000_A1/
        ChatBot.java
        ChatBotGenerator.java
        ChatBotPlatform.java
        ChatBotSimulation.java
    ```

**3. The autograder should evaluate the functionality and correctness of each student's submission based on assignment specifications.**

**4. The autograder should calculate an overall score for each student's submission based on the assignment rubric.**

**5. The autograder should generate a PDF for each student's submission, containing the overall score obtained and detailed feedback on the passed and failed test cases.**

# Use Cases

## Submission Processing

**Pre-condition:**<br/>
A ZIP file containing student submissions.

**Description:**<br/>
The autograder processes submissions using the `GradingFacade`. The `GradingFacade` accepts the provided ZIP file and extracts submissions using the `SubmissionExtractor` class. The `SubmissionExtractor` then organizes the extracted files into individual folders for each submission.<br/><br/>

## Submission Grading

**Pre-condition:**<br/>
Student submissions have been successfully extracted and organized.

**Description:**<br/>
The autograder uses the `GradingFacade` to grade student submissions. The `GradingFacade` validates the Java files in each student submission against predefined test cases using the `AssignmentTestRunner` class. Grades are then assigned based on the passed test cases. An overall score for each class is calculated and stored in the `AssignmentGrade`.<br/><br/>

## Feedback Generation

**Pre-condition:**<br/>
Student submissions have been processed and graded.

**Description:**<br/>
The autograder generates an individual PDF report for each student submission using the `PDFGenerator` class. The PDF contains the overall score for the submission and a breakdown of scores for each class. Detailed descriptions of all test cases are provided, indicating which test passed and failed for the submission.<br/><br/>

# Target Students
* **Primary Users:** Course instructor and markers for Object-Oriented Programming I.
* **Other Beneficiaries:** Undergraduate students in the Object-Oriented Programming I course, who receive detailed feedback on their assignment submissions.