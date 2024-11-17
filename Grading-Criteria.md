The grading system evaluates student submissions across five components: **ChatBot**, **ChatBotPlatform**, **ChatBotGenerator**, **ChatBotSimulation**, and **Program Quality**, with a total mark allocation as follows:

-   **ChatBot**: 36 marks
-   **ChatBotPlatform**: 20 marks
-   **ChatBotGenerator**: 7 marks
-   **ChatBotSimulation**: 12 marks
-   **Program Quality**: 25 marks

Marks are distributed based on correctness, functionality, and adherence to specifications, using weighted test cases for key functional requirements.

## Weighting Allocation
In each grading class, the `allocateWeightings()` method assigns weightings to individual tests. This determines how much each test case contributes to the component’s total score. Critical functionality tests are given proportionally higher weightings.

## Feedback Generation
The system's feedback indicates whether a test case **Pass** or **Fail** in the pdf report. The `feedbackMap` in each grading class maps the marks earned and feedback explanation for each test case. 


> **Note**: Detailed explanations for each test case are provided in the accompanying PDF to help students understand what was required for each test.

## Example Test:

The **ChatBotGeneratorTest** class evaluates the functionality of the `generateChatBotLLM` method using a series of targeted test cases. Marks are allocated based on whether the method passes specific requirements, with feedback noted as "Pass" or "Fail."

**Test Breakdown**

**Static Method Check (1 Mark)**

This test ensures that `generateChatBotLLM` is declared as a static method.  
**Test**: `testMethodIsStatic_generateChatBotLLM()`  
**Mark Allocation**: 1 mark for passing.

**Invalid Codes (1 Mark)**

This test checks that invalid codes default to returning "ChatGPT-3.5."  
**Test**: `testGenerateChatBotLLM_ReturnsChatGPT35ForInvalidCodes()`  
**Mark Allocation**: 1 mark for passing.

**Valid Codes (5 Marks)**

This section verifies that valid chatbot codes return the correct chatbot names. Each successful test case earns 1 mark.  
**Tests**:

-   `testGenerateChatBotLLM_ReturnsLLaMaForCode1()`
-   `testGenerateChatBotLLM_ReturnsMistral7BForCode2()`
-   `testGenerateChatBotLLM_ReturnsBardForCode3()`
-   `testGenerateChatBotLLM_ReturnsClaudeForCode4()`
-   `testGenerateChatBotLLM_ReturnsSolarForCode5()`  
    **Mark Allocation**: 1 mark for each passing test.

---

## Mark Allocation Table

| Test Case                                                | Marks | Feedback  |
| -------------------------------------------------------- | ----- | --------- |
| `testMethodIsStatic_generateChatBotLLM`                  | 1     | Pass/Fail |
| `testGenerateChatBotLLM_ReturnsLLaMaForCode1`            | 1     | Pass/Fail |
| `testGenerateChatBotLLM_ReturnsMistral7BForCode2`        | 1     | Pass/Fail |
| `testGenerateChatBotLLM_ReturnsBardForCode3`             | 1     | Pass/Fail |
| `testGenerateChatBotLLM_ReturnsClaudeForCode4`           | 1     | Pass/Fail |
| `testGenerateChatBotLLM_ReturnsSolarForCode5`            | 1     | Pass/Fail |
| `testGenerateChatBotLLM_ReturnsChatGPT35ForInvalidCodes` | 1     | Pass/Fail |
| **Total**                                                | **7** |           |
