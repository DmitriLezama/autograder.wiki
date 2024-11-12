# Functional Requirements 
## Submission Extraction
* The system must extract individual student submissions from a provided ZIP file directory
* The system must then organize the extracted files into separate directories for each student
## Compiling Submitted Code
* The system must compile the student-submitted code for testing, ensuring that java files  and .class files are submitted
* The system should then, award marks based on if the code compiles

## Automated Testing
* The system must run a predefined set of tests on the compiled code to evaluate its functionality based on a given rubric, with corresponding test classes for each .java file in the submission and collect and store the pass / fail status

## Grading and Feedback
* The system must grade submissions by analyzing the test outcomes
* The system must allocate marks based on which tests passed based on the weighting of each test 

## Feedback Generation
* The system must store feedback based on the tests which failed and provide a corresponding feedback message.

## Report Generation
* The system must generate a report containing the marks awarded to the submission and show feedback messages for the tests which failed 

## Data Management
* The system should store data related to submissions, grades and student information

 
