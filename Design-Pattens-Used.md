# Strategy Pattern
The strategy pattern is a behavioral design pattern for selecting an algorithm's behavior at runtime by defining a family of algorithms and making them interchangeable by encapsulation allowing the algorithm to vary independently from the clients that use them.
## Design Pattern use in project
The strategy pattern is used to load the mark scheme weightings from a `mark_scheme/.yaml` file by allowing for multiple ways to load the weightings
## Interface
The `MarkSchemeLoaderStrategy` interface defines a `loadWeightings()` method for loading mark scheme weightings from the `mark_scheme.yaml` file. Any class which loads weightings must implement this interface.
## Implementation of Interface
`MarkSchemeLoader` is a realization of the `MarkSchemeLoaderStrategy` and provides the specific logic for loading mark scheme weightings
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

#