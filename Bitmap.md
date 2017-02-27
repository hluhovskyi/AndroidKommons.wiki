### inline fun <R> Bitmap.use(block: (Bitmap) -> R): R 
Executes the given block function on this Bitmap and then closes it down correctly whether an exception is thrown or not

```kotlin
val applicationLogo: Bitmap = ...
        
val ratio = applicationLogo.use {
    it.width / it.height
}
```