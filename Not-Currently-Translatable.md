We track Kotlin constructs that we know don't translate yet here.

## Early Returns/Breaks/Exceptions inside of expressions

```kotlin
fun cannotTranslate(value: Int? = null) {
    // Can't translate this early return!
    otherFunction(value ?: return)
}
fun ok(value: Int? = null) {
    // This has a special case however
    val valueNotNull = value ?: return
}
```