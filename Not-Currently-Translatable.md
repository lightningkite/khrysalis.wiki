We track Kotlin constructs that we know don't translate yet here.

## Early Returns/Breaks/Exceptions

```kotlin
fun cannotTranslate(value: Int? = null) {
    // Can't translate this early return!
    otherFunction(value ?: return)
}
```