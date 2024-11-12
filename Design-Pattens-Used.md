# Strategy Pattern
The Strategy pattern is a behavioral design pattern for selecting an algorithm's behavior at runtime by defining a family of algorithms and making them interchangeable by encapsulation allowing the algorithm to vary independently from the clients that use them.
## Usage in Project
The pattern is used to load the mark scheme weightings from a `mark_scheme.yaml` file by allowing for multiple ways to load the weightings.
## Interface
The `MarkSchemeLoaderStrategy` interface defines a `loadWeightings()` method for loading mark scheme weightings from the `mark_scheme.yaml` file. Any class which loads weightings must implement this interface.
```java
public interface MarkSchemeLoaderStrategy {
    public abstract Map<String, Map<String, Integer>> loadWeightings();
}
```
## Implementation
`MarkSchemeLoader` is a realization of the interface and provides the specific logic for loading mark scheme weightings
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

# Command Pattern
The command pattern is a behavior design pattern that turns a request into an object containing all request details allowing for parameterization of the request.
## Usage in Project
The pattern is used for the compilation of java source files, for which the compilation of each file is a request made.
## Interface
The `CompileCommand` interface specifies the compile method which returns if the file was compiled 
```java
public interface CompileCommand {
    public abstract boolean compile();
}
```
## Implementation
The `JavaCompileCommand` class is a realization of the interface and provides the specific logic for conpiling Java source files within a specific directory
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

#Facade
The Facade Pattern is a structural design pattern that offers a simplified interface to a complex set of classes, libraries, or frameworks. It acts as a high-level interface that makes the subsystem easier to use by hiding its internal complexities. This pattern promotes loose coupling between the client and the subsystem, improving code readability and maintainability.
## Usage in Project
The pattern is used to provide a simple interface for grading student submissions 
## Interface
The `Facade` interface specifies the `processSubmissions()` method. Realizations which process submissions must implement this method
```java
public interface Facade {
    public void processSubmissions(String zipFilePath);
}
```
## Implementation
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
# Factory 
The Factory Pattern is a creational design pattern that provides an interface for creating objects in a superclass but allows subclasses to alter the type of objects that will be created. It encapsulates the object creation process, enabling the system to be independent of how its objects are created, composed, and represented.
## Usage in Project
The pattern is used in this project to create different subclasses of `GradeTemplate`
## Interface
The `Factory<T>` interface specifies the `<T>createItems(List<Result> results)` and the `T createItem(Result result, int index)` methods. Any Factory class which creates item lists or an item should implement these methods
```java
public interface Factory<T> {
    public abstract List<T> createItems(List<Result> results);
    public abstract T createItem(Result result, int index);

```
The generic type allows the factory to create objects of any specified type promoting reusability.
## Implementation of Interface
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

