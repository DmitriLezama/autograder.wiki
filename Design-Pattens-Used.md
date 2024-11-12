* [Strategy](https://github.com/DmitriLezama/autograder/wiki/Design-Pattens-Used#strategy-pattern)
* [Command](https://github.com/DmitriLezama/autograder/wiki/Design-Patterns-Used#command-pattern)
* [Facade](https://github.com/DmitriLezama/autograder/wiki/Design-Pattens-Used#facade-pattern)
* [Factory](https://github.com/DmitriLezama/autograder/wiki/Design-Pattens-Used#factory-pattern)
* [Template](https://github.com/DmitriLezama/autograder/wiki/Design-Pattens-Used#template-pattern)
* [Singleton](https://github.com/DmitriLezama/autograder/wiki/Design-Pattens-Used#singleton-pattern)

## Strategy Pattern
The Strategy pattern is a behavioral design pattern for selecting an algorithm's behavior at runtime by defining a family of algorithms and making them interchangeable by encapsulation allowing the algorithm to vary independently from the clients that use them.The pattern is used to load the mark scheme weightings from a `mark_scheme.yaml` file by allowing for multiple ways to load the weightings.
### Abstraction
The `MarkSchemeLoaderStrategy` interface defines a `loadWeightings()` method for loading mark scheme weightings from `mark_scheme.yaml`.Any class which loads weightings must implement this interface.
```java
public interface MarkSchemeLoaderStrategy {
    public abstract Map<String, Map<String, Integer>> loadWeightings();
}
```
### Realization
`MarkSchemeLoader` is a realization of the interface and provides the specific logic for loading mark scheme weightings.
```java
public class MarkSchemeLoader implements MarkSchemeLoaderStrategy {
    public Map<String, Map<String, Integer>> loadWeightings() {
        try (InputStream inputStream = getClass().getClassLoader().getResourceAsStream(Constants.MARK_SCHEME)) {
            if (inputStream == null) {
                throw new IllegalStateException("Could not find mark scheme resource: " + Constants.MARK_SCHEME);
            }
            return new Yaml().loadAs(inputStream);
        } catch (Exception e) {
            throw new IllegalStateException("Failed to load mark scheme weightings", e);
        }
    }
}
```

## Command Pattern
The command pattern is a behavioral design pattern that turns a request into an object containing all request details, allowing for parameterization of the request.The pattern is used for the compilation of java source files.The compiling of each file is a request made.
### Abstraction
The `CompileCommand` interface specifies the compile method which returns if the file was compiled 
```java
public interface CompileCommand {
    public abstract boolean compile();
}
```
### Realization
The `JavaCompileCommand` class is a realization of the interface and provides the specific logic for conpiling Java source files in a directory.
```java
public class JavaCompileCommand implements CompileCommand {
@Override
    public boolean compile() {
        JavaCompiler compiler = ToolProvider.getSystemJavaCompiler();
        if (compiler == null)
            return false;

        File directory = new File(submissionDirectory);
        List<String> javaFiles = new ArrayList<>();

        if (!directory.exists() || !directory.isDirectory())
            return false;
        for (File file : directory.listFiles())
            if (file.isFile() && file.getName().endsWith(".java"))
                javaFiles.add(file.getPath());

        if (javaFiles.isEmpty()) {
            System.out.println("No Java source files found for compilation.");
            return false;
        }

        List<String> compilerArgs = new ArrayList<String>();
        compilerArgs.add("-classpath");
        compilerArgs.add(submissionDirectory);
        compilerArgs.addAll(javaFiles);
        String[] argsArray = compilerArgs.toArray(new String[0]);
        int compilationResult = compiler.run(null, null, null, argsArray);
        return compilationResult == 0;
    }
```

## Facade Pattern
The Facade Pattern is a structural design pattern that offers a simplified interface to a complex set of classes, libraries, or frameworks. It acts as a high-level interface that makes the subsystem easier to use by hiding its internal complexities. This pattern promotes loose coupling between the client and the subsystem, improving code readability and maintainability. The pattern is used to provide a simple interface for grading student submissions 
### Abstraction
The `Facade` interface specifies the `processSubmissions()` method. Realizations which process submissions must implement this method
```java
public interface Facade {
    public void processSubmissions(String zipFilePath);
}
```
### Realization
`GradingFacade` is a realization which provides the simplified interface for the processing of submission. Here, `processSubmissions(String zipFilePath)` processes the submissions in `submissions.zip` 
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
```
## Factory Pattern
The Factory Pattern is a creational design pattern that provides an interface for creating objects in a superclass but allows subclasses to alter the type of objects that will be created. It encapsulates the object creation process, enabling the system to be independent of how its objects are created, composed, and represented. The pattern is used in this project to create different subclasses of `GradeTemplate`
### Abstraction
The `Factory<T>` interface specifies the `<T>createItems(List<Result> results)` and the `T createItem(Result result, int index)` methods. Any Factory class which creates item lists or an item should implement these methods
```java
public interface Factory<T> {
    public abstract List<T> createItems(List<Result> results);
    public abstract T createItem(Result result, int index);

```
The generic type allows the factory to create objects of any specified type promoting reusability.
### Realization
`GradeFactory` is a realization which provides the concrete implementation for creating subclasses of `GradeTemplate` 
```java
public class GradeFactory extends AbstractGradeFactory {
    @Override
    public Grade createItem(Result result, int index) {
        switch (index) {
            case Constants.PROGRAM_GRADE_INDEX:
                return new ProgramGrade(result);
            case Constants.CHATBOT_GENERATOR_GRADE_INDEX:
                return new ChatBotGeneratorGrade(result);
            case Constants.CHATBOT_GRADE_INDEX:
                return new ChatBotGrade(result);
            case Constants.CHATBOT_PLATFORM_GRADE_INDEX:
                return new ChatBotPlatformGrade(result);
            case Constants.CHATBOT_SIMULATION_GRADE_INDEX:
                return new ChatBotSimulationGrade(result);
            default:
                throw new IllegalArgumentException("Unexpected index: " + index);
        }
    }
}
```

## Template Pattern
The Template Pattern is a behavioral design pattern that defines the program skeleton of an algorithm in an operation, deferring some steps to subclasses. It lets subclasses redefine certain steps of an algorithm without changing its structure. This pattern is particularly useful when multiple classes share a common algorithm structure but differ in specific steps. The template is used in the project to define a template for each type of grade to be made.

### Abstraction
`GradeTemplate` is the abstract class specifying the shared details of each specific grade. Each subclass of the template will inherit all its state and methods and will be able to slightly override them
```java
package com.gophers.structures.grades;

import java.util.HashMap;
import java.util.List;
import java.util.Map;
import org.junit.runner.Result;
import org.junit.runner.notification.Failure;
import com.gophers.interfaces.Grade;

public abstract class GradeTemplate implements Grade {
    protected Map<String, Integer> testMarks;
    protected Map<String, Boolean> feedbackMap;
    private int totalMarks;
    private int marksEarned;

    public GradeTemplate(Result result, int totalMarks) {
        this.feedbackMap = new HashMap<String, Boolean>();
        this.totalMarks = totalMarks;
        this.allocateWeightings();
        this.allocateFeedback();
        this.setMarksEarned(result);
    }

    private void setMarksEarned(Result result) {
        this.marksEarned = this.totalMarks;
        if (!result.wasSuccessful())
            adjustMarksForFailures(result.getFailures());
    }

    private void adjustMarksForFailures(List<Failure> failures) {
        for (Failure failure : failures) {
            String methodName = failure.getDescription().getMethodName();
            this.marksEarned -= testMarks.getOrDefault(methodName, 0);
            feedbackMap.put(methodName, false);
        }
    }

    public int getMarks() {
        return this.marksEarned;
    }

    public int getTotalMarks() {
        return this.totalMarks;
    }

    public Map<String, Boolean> getTestFeedback() {
        return feedbackMap;
    }

    protected abstract void allocateWeightings();

    protected abstract void allocateFeedback();
}
```
### Realization
There are many realizations for `GradeTemplate` one of which is `ChatBotGeneratorGrade` where `allocateWeightings()` and `allocateFeedback()` is overridden from the superclass to implement behavior specific to grading a ChatBotGenerator class in a submission.
```java
package com.gophers.structures.grades;

import org.junit.runner.Result;

import com.gophers.services.handlers.GradeConfigLoader;
import com.gophers.utilities.Constants;

public class ChatBotGeneratorGrade extends GradeTemplate {
	private static final int totalMarks = 7;

	public ChatBotGeneratorGrade(Result result) {
		super(result, totalMarks);
	}

	@Override
	protected void allocateWeightings() {
		super.testMarks = GradeConfigLoader.getWeightings(Constants.CHATBOT_GENERATOR_GRADE);
	}

	@Override
	protected void allocateFeedback() {
		for (String key : super.testMarks.keySet()) {
			super.feedbackMap.put(key, true);
		}
	}
}
## Singleton Pattern
The Singleton pattern is a structural pattern which ensures a class only has one instance throughout the application's lifecycle and provides a global access point to the instance. The pattern is used in this project to ensure only a single submission exists at any given time, preventing grading clashes by handling each submission separately
### Implementation
the `Submission` class ensures that only one instance is available to the application at any time by holding that instance as a private static variable and only creates a new instance if the current instance is null
```java
public class Submission {
    private static boolean isCompiled;
    private static Submission instance;
    private static String submissionDirectory;
    private static URLClassLoader classLoader;

     public static Submission getInstance(String submissionDirectory) {
        if (instance == null)
            instance = new Submission(submissionDirectory);
        return instance;
    }
```
it also provides a `resetInstance()` to make sure that when a submission is completely processed, it can be replaced with another submission.

