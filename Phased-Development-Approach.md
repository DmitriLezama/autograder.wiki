## Phased Development Approach

This section explains the overall phased approach used in developing the automated judge system. It provides an understanding of the project's flow from initial data gathering to the feedback phase. Each phase is crucial for creating a robust, iterative system.

---

### Phase 1: Raw Data Gathering

In this phase, the system begins by extracting student submissions, which are typically submitted as zipped files. These submissions are unzipped and organized into a consistent directory structure (e.g., `submissions/student1/`). The `SubmissionManager` class, in collaboration with `ZipFileExtractor`, follows the **Strategy Pattern** to manage the extraction and validation process.

- **Key Classes:** `SubmissionManager`, `ZipFileExtractor`

#### Steps:
1. Obtain paths for all submissions.
2. Unzip and organize files into specific folders.
3. Return a list of file paths for subsequent processing.

---

### Phase 2: Handling Submission Data

In this phase, each submission folder is processed individually. The contents of these folders are read, validated, and prepared for grading. This includes reading the Java files and ensuring they adhere to the expected data schema.

- **Key Classes:** `Submission`, `JavaCompileCommand`

#### Steps:
1. Load each submission folder.
2. Compile the submitted code.
3. Prepare data for grading by converting the submission to objects compatible with the grading process.

---

### Phase 3: Grading Submissions

During the grading phase, the submitted Java code is compiled and executed. Results are captured, and grades are assigned according to a predefined rubric. The rubric divides grading across components like `ChatBot`, `ChatBotPlatform`, etc. Marks for each component are retrieved using `GradeManager.getGrade()`.

- **Key Classes:** `GradeTemplate`, `ChatBotGrade`, `GradeManager`

#### Steps:
1. Compile and execute each submission.
2. Use `GradeTemplate` and its subclasses to calculate marks for each part of the submission.
3. Store grades in `AssignmentGrade`.

---

### Phase 4: PDF Generation

Once grades are finalized, a PDF is generated for each student, detailing their student ID, name, and the marks obtained for each component. The `PDFGenerator` class uses data from `AssignmentDetails` to populate a predefined PDF template, leveraging the iText library.

- **Key Classes:** `PDFGenerator`, `AssignmentDetails`, `AssignmentGrade`

#### Steps:
1. Collect data from `AssignmentDetails` and `AssignmentGrade`.
2. Use `PDFGenerator` to fill fields in the template.
3. Generate and store the PDF alongside the student’s submission.

---

### Phase 5: Refactoring

This phase focuses on enhancing code maintainability, improving testing capabilities, and ensuring a modular design. The **Command Pattern** was introduced for compilation to encapsulate compilation logic, facilitating future modifications.

- **Key Enhancements:**
  - Modularized `SubmissionManager` to improve structure.
  - Refactored classes like `AssignmentGrade` to include helpful methods, such as `toString()` for debugging.
  - Adopted the **Facade Pattern** to simplify interactions across components.

---

### Phase 6: Feedback Refactor

In this final phase, the feedback system was revamped to provide more modular and detailed feedback. Feedback became clearer and easier to modify by breaking it into smaller, well-organized components.

- **Key Enhancements:**
  - Redesigned feedback to include detailed and structured comments for each section.
  - Removed the dependency on SnakeYAML, simplifying grading configuration.
  - Integrated feedback directly into `AssignmentGrade` to align with new feedback standards.

---

Each of these phases contributes to building a robust, efficient automated judge system, emphasizing modularity, maintainability, and detailed feedback.
