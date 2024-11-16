## Grading Criteria and Rubric

The system evaluates student submissions based on four main components, with each component assigned a specific number of marks. The grading process ensures that each component is assessed for correctness, functionality, and adherence to requirements.

---

### Grading Rubric

| Component           | Marks |
|---------------------|-------|
| **ChatBot**         | 36    |
| **ChatBotPlatform** | 20    |
| **ChatBotGenerator**| 7     |
| **ChatBotSimulation** | 12  |

- **ChatBot:** Worth 36 marks.
- **ChatBotPlatform:** Worth 20 marks.
- **ChatBotGenerator:** Worth 7 marks.
- **ChatBotSimulation:** Worth 12 marks.

Each component is evaluated based on a rubric that assesses various factors, including correctness, functionality, and adherence to requirements.

---

### Weightings

Each grading class (e.g., `ChatBotGrade`) uses the `allocateWeightings()` method to assign weightings to individual tests within the component. These weightings determine the contribution of each test case to the overall score for that component.

---

### Feedback Generation

Feedback is automatically generated based on the results of the tests. If a specific component fails, a `TestFeedback` object provides a detailed explanation, including:

- **Reason for Failure:** Why the test failed.
- **Improvement Suggestions:** Specific advice on how to address the issues.

This feedback mechanism is designed to help students understand their mistakes and improve their submissions.

---

This grading rubric and feedback approach ensure that students receive detailed, constructive evaluations for each component of their submission.
