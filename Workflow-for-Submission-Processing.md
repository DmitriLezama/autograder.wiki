## Workflow for Submission Processing

This section provides a step-by-step breakdown of how a student submission moves through the automated judge system, from initial extraction to the generation of a detailed PDF report.

---

### Step 1: Submission Extraction
- **Description:** Submissions are unzipped, and the contents are organized into a structured directory.
- **Process:** The `SubmissionManager` class manages the extraction, creating a consistent file structure for each submission.

---

### Step 2: Compilation
- **Description:** The code is compiled to check for syntax and other compile-time errors.
- **Tool Used:** `JavaCompileCommand` is used to handle the compilation process for each submission.

---

### Step 3: Testing
- **Description:** Automated tests are executed to validate the functionality and correctness of the code.
- **Tool Used:** `AssignmentTestRunner` uses JUnit to run predefined test cases against the submission.

---

### Step 4: Grading
- **Description:** Grades are assigned to each component of the submission based on test results and grading criteria.
- **Tool Used:** `GradeTemplate` subclasses handle grading for each component (e.g., `ChatBotGrade`, `ChatBotPlatformGrade`).

---

### Step 5: Feedback Generation
- **Description:** Feedback is generated automatically based on test outcomes, highlighting any issues and areas for improvement.
- **Details:** Each component has a corresponding `TestFeedback` object that provides specific feedback if tests fail.

---

### Step 6: PDF Report
- **Description:** A detailed PDF report is generated for each submission, containing the grading results, feedback, and overall scores.
- **Tool Used:** `PDFGenerator` compiles all information into a structured PDF document, ready for student review.

---

This workflow ensures each submission is processed thoroughly, with structured feedback and a final report to aid students in understanding their results.
