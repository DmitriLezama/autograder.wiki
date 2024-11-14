While unit testing was done on submissions to award marks, unit and performance testing was also done on system components to ensure correct functionality, reliability and scalability.

## Test Cases for Submissions
The test suite awards marks in accordance with the assignment mark scheme to ensure that the class is correctly implemented and follows good coding practices.

### Example Test Case:
The marking scheme for the ChatBot class specifies the following:
| Method Signature          | Return Type  | Purpose                                                                                                     | Marks |
|---------------------------|--------------|-------------------------------------------------------------------------------------------------------------|-------|
| ChatBot()                 | Constructor  | Creates a ChatBot object with the default LLM set to ChatGPT-3.5 represented by the chatBotName, using the ChatBotGenerator class method. | 3     |
| ChatBot(int LLMCode)      | Constructor  | Overloaded constructor. Creates a ChatBot object with a specific LLM, represented by the chatBotName, using the ChatBotGenerator class method. | 3      |

which can be mapped to the following tests:
```java
   @Test
    public void testDefaultConstructor_CorrectName() throws Exception {
        Field chatBotNameField = chatBotClass.getDeclaredField("chatBotName");
        chatBotNameField.setAccessible(true);
        assertTrue("Default ChatBot should be named ChatGPT-3.5", 
                    TextProcessor.matchString("ChatGPT-3.5", (String) chatBotNameField.get(defaultBot)));
    }

    @Test
    public void testDefaultConstructor_InitialResponseCount() throws Exception {
        Field numResponsesGeneratedField = chatBotClass.getDeclaredField("numResponsesGenerated");
        numResponsesGeneratedField.setAccessible(true);
        assertEquals("Initial value of numResponsesGenerated should be 0", 0,
                numResponsesGeneratedField.get(defaultBot));
    }

    @Test // 1 mark
    public void testOverloadedConstructor_ObjectNotNull() {
        assertNotNull("ChatBot instance should not be null", bardBot);
    }

    @Test
    public void testOverloadedConstructor_ValidLLMCodes() throws Exception {
        Constructor<?> overloadedConstructor = chatBotClass.getConstructor(int.class);
        Field chatBotNameField = chatBotClass.getDeclaredField("chatBotName");
        chatBotNameField.setAccessible(true);
        Object llamaBot = overloadedConstructor.newInstance(1);
        assertTrue("ChatBot name should be LLaMa", 
                TextProcessor.matchString("LLaMa", (String) chatBotNameField.get(llamaBot)));
        Object mistralBot = overloadedConstructor.newInstance(2);
        assertTrue("ChatBot name should be Mistral7B", 
                TextProcessor.matchString("Mistral7B", (String) chatBotNameField.get(mistralBot)));
        assertTrue("ChatBot name should be Bard", 
                TextProcessor.matchString("Bard", (String) chatBotNameField.get(bardBot)));
        Object solarBot = overloadedConstructor.newInstance(5);
        assertTrue("ChatBot name should be Solar", 
                TextProcessor.matchString("Solar", (String) chatBotNameField.get(solarBot)));
    }

    @Test
    public void testOverloadedConstructor_InvalidLLMCode() throws Exception {
        Field chatBotNameField = chatBotClass.getDeclaredField("chatBotName");
        chatBotNameField.setAccessible(true);
        Constructor<?> overloadedConstructor = chatBotClass.getConstructor(int.class);
        Object invalidBot = overloadedConstructor.newInstance(999);
        assertTrue("ChatBot should be named ChatGPT-3.5",
                TextProcessor.matchString("ChatGPT-3.5", (String) chatBotNameField.get(invalidBot)));
    }
```
The weightings for each of these tests is acquired from a `mark_scheme.yaml` file which is read using a `MarkSchemeLoader` instance

```yaml
    testDefaultConstructor_ObjectNotNull: 1
    testDefaultConstructor_CorrectName: 1
    testDefaultConstructor_InitialResponseCount: 1
    testOverloadedConstructor_ObjectNotNull: 1
    testOverloadedConstructor_ValidLLMCodes: 1
    testOverloadedConstructor_InvalidLLMCode: 1
```


## Unit Testing

The Autograder employs **JUnit** for unit testing, ensuring that each component functions as intended. The tests cover a wide range of scenarios, including successful operations, handling of erroneous inputs, and boundary conditions.

### Key Unit Tests

- **CompileCommandUnitTest.java**: Verifies the compilation process with valid and invalid Java files, as well as handling non-existent directories.
  
- **GradeUnitTest.java**: Ensures that grade allocations and feedback mechanisms operate correctly.
  
- **ChatBotTest.java**: Tests the functionalities of the `ChatBot` class, including response generation and message tracking.

### Sample Unit Test

Here's a unit test for assessing the `CompileCommand` interface:

```java:src/test/java/com/gophers/unit/CompileCommandUnitTest.java
package com.gophers.unit;

import com.gophers.interfaces.CompileCommand;
import com.gophers.services.helpers.JavaCompileCommand;
import org.junit.Test;
import static org.junit.Assert.assertFalse;
import static org.junit.Assert.assertTrue;

public class CompileCommandUnitTest {
    @Test
    public void testCompileWithValidJavaFile() {
        String filePath = "src/main/resources/studentSubmissions/Brandon_Chandoo_816034693_A1";
        CompileCommand compiler = new JavaCompileCommand(filePath);
        boolean result = compiler.compile();
        assertTrue("Compilation failed", result);
    }

    @Test
    public void testCompileWithInvalidJavaFile() {
        String filePath = "src/main/resources/studentSubmissions/John_Doe_816123456_A1";
        CompileCommand compiler = new JavaCompileCommand(filePath);
        boolean result = compiler.compile();
        assertFalse("Compilation succeeded", result);
    }

    @Test
    public void testCompileWithNonExistentDirectory() {
        CompileCommand compiler = new JavaCompileCommand("nonExistentDirectory");
        boolean result = compiler.compile();
        assertFalse("Compilation succeeded", result);
    }
}
```

## Performance Testing

To guarantee that the Autograder operates efficiently, especially when handling multiple submissions simultaneously, several performance tests are conducted. These tests measure the system's responsiveness and scalability under various loads.

### Performance Test Components

- **GradeFactoryPerformanceTest.java**: Assesses the time taken to instantiate grade objects from test results.
  
- **FacadePerformanceTest.java**: Evaluates the performance of the `GradingFacade` when processing a large number of submissions.
  
- **PDFPerformanceTest.java**: Measures the efficiency of PDF report generation.

### Example Performance Test

Below is an example of a performance test for the `GradingFacade`'s `processSubmissions` method:

```java:src/test/java/com/gophers/performance/FacadePerformanceTest.java
package com.gophers.performance;

import static org.junit.Assert.assertTrue;
import java.io.OutputStream;
import java.io.PrintStream;
import org.junit.Test;
import com.gophers.interfaces.Facade;
import com.gophers.services.handlers.GradingFacade;
import com.gophers.utilities.ExecutionTimer;
import com.gophers.utilities.PerformanceTestResult;
import com.gophers.utilities.TestConstants;

public class FacadePerformanceTest {
    private static final PrintStream originalOut = System.out;

    @Test
    public void testFacadePerformance() throws Exception {
        System.setOut(new PrintStream(OutputStream.nullOutputStream()));
        Facade facade = new GradingFacade();
        PerformanceTestResult result = ExecutionTimer.testExecutionTime(
                () -> {
                    facade.processSubmissions("submissions.zip");
                },
                TestConstants.MAX_ALLOWABLE_THRESHOLD_MS,
                "Facade - Process Submissions");
        System.setOut(originalOut);
        assertTrue("Execution of processSubmissions took too long", result.isSuccess());
    }
}
```

### Execution Timer Utility

The `ExecutionTimer` utility facilitates the measurement of method execution times, enabling precise performance evaluations:

```java:src/test/java/com/gophers/utilities/ExecutionTimer.java
package com.gophers.utilities;

public class ExecutionTimer {
    public static <T> PerformanceTestResult testExecutionTime(Runnable task, long threshold, String testName) {
        long startTime = System.nanoTime();
        task.run();
        long endTime = System.nanoTime();
        long elapsedTime = (endTime - startTime) / 1_000_000;
        boolean success = elapsedTime <= threshold;
        System.out.println("Execution Time of " + testName + ": " + elapsedTime + " ms");
        return new PerformanceTestResult(testName, success, elapsedTime);
    }
}
```

## Continuous Integration

To maintain high code quality and ensure that all tests are executed consistently, a **Continuous Integration (CI)** pipeline is integrated into the development workflow. This pipeline automatically runs all unit and performance tests upon each commit, providing immediate feedback and preventing regressions.

### CI Pipeline Features

- **Automated Testing**: Every push to the repository triggers the execution of the full test suite.
  
- **Build Verification**: Ensures that all tests pass before changes are merged, maintaining the integrity of the codebase.
  
- **Performance Monitoring**: Detects any deviations in performance metrics, enabling prompt optimizations.

## Test Coverage

Comprehensive test coverage is achieved through the combination of unit and performance tests, targeting all critical components and interfaces within the Autograder system. Regular assessments and updates to the test suite ensure ongoing reliability and performance.

### Tools and Frameworks

- **JUnit**: Utilized for writing and executing unit tests.
  
- **Maven**: Manages project dependencies and builds, facilitating the execution of tests.
  
- **Custom Utilities**: Classes like `ExecutionTimer` and `PerformanceTestResult` support detailed performance evaluations.

## Running the Tests

To execute the test suites, follow the installation and setup instructions provided in the [Installation](./Readme.md#installation) section. Once set up, run the tests using Maven commands:

```sh
mvn test
```

For performance tests, ensure that the appropriate thresholds are configured in the `TestConstants` class to accurately reflect the performance requirements.

## Conclusion

The **Testing and Evaluation** framework of the Autograder is meticulously designed to ensure that every submission is evaluated accurately and efficiently. Through robust unit and performance testing, the system guarantees high reliability and swift feedback, fostering an effective learning environment for students.