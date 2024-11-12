## Design Patterns Used
1. Strategy Pattern Implementation
### Interface
The `MarkSchemeLoaderStrategy` interface defines a `loadWeightings()` method for loading mark scheme weightings from the `mark_scheme.yaml` file. Any class which loads weightings must implement this interface.
### Implementation
The `MarkSchemeLoader` is the realization of the `MarkSchemeLoaderStrategy` and provides the specific logic for loading mark scheme weightings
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