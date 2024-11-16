# Functional Requirements 

**Submission Extraction**
* The system must extract individual student submissions from a provided ZIP file directory.
* The system must then organize the extracted files into separate directories for each student.

**Compiling Submitted Code**

* The system must compile the student-submitted code for testing, ensuring that `.java` files  and `.class` files are submitted.
* The system should then, award marks based on if the code compiles.

**Automated Testing**
* The system must run a predefined set of tests on the compiled code to evaluate its functionality based on a given rubric, with corresponding test classes for each .java file in the submission and collect and store the pass / fail status.

**Grading and Feedback**
* The system must grade submissions by analyzing the test outcomes.
* The system must allocate marks based on which tests passed based on the weighting of each test.

**Feedback Generation**
* The system must store feedback based on the tests which failed and provide a corresponding feedback message.

**Report Generation**
* The system must generate a report containing the marks awarded to the submission and show feedback messages for the tests which failed.

**Data Management**
* The system should store data related to submissions, grades and student information.

# Non Functional Requirements 
**Performance**

The system should process submissions efficiently and handle large batches of submissions without significant delay.

**Scalability**

The system should be able to handle an increasing number of student submissions ( or large zip files containing student submissions).

**Portability**

The system should be usable across multiple operating systems( Windows, MacOS, Linux, etc...). 

**Reliability**

The system should have robust error handling and logging mechanisms.

**Usability**

The system should be user friendly to system administrators, lecturers and teaching assistants.

**Maintainability**

The system should be easy to maintain and update.

# Use Cases

**Upload Student Submission(s)**

Users add a student submission to the system by adding it to `submissions.zip`.

**Extract Student Information**

Users can extract the first name, last name and student ID from a submission in `submissions.zip` and store them in the system.

**Allocate Marks for Student Submission(s)**

Users can allocate marks to submissions in `submissions.zip` by running the main in `App.java` which runs a thorough test suite on the java files in the submission and displays the marks allocated to each submission in the terminal output based on the result of the test suite.

**Generate Report for Student Submission(s)**

Users can generate feedback reports for individual submissions in pdf format containing the student name, id, marks per class and tables containing the details of mark allocation per test per class.

