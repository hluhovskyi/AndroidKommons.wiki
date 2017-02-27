### inline fun <R> TypedArray.use(block: (TypedArray) -> R): R
Executes the given block function on this TypedArray and then closes it down correctly whether an exception is thrown or not.

```kotlin
val typedArray = context.obtainStyledAttributes( ... )
 
val result = typedArray.use {  
    if (it.hasValue(R.attr.layout_gravity)) {
        val gravity = it.getInt(R.attr.layout_gravity, Gravity.TOP)
        ...
    }
    ...
    Result.SUCCESS
}
```