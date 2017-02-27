### val ViewGroup.views

Returns all childern views

```kotlin
linearLayout.views.forEach { it.isVisible = false }
```

### operator infix fun ViewGroup.plus(view: View)
Adds a child view to ViewGroup

```kotlin
linearLayout + editText
```

### operator infix fun ViewGroup.minus(view: View) 
Removes a child view from ViewGroup

```kotlin
linearLayout - editText
```
### operator fun ViewGroup.get(index: Int): View
Returns the view at the specified position in the ViewGroup

```kotlin
val view = linearLayout[2]
```