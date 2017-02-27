### var View.isVisible: Boolean

If variable is _true_ sets the View.VISIBLE visiblity state of this view, otherwise sets View.GONE

```kotlin
override fun onCreate(savedInstanceState: Bundle) {
    ...
    firstView.isVisible = true
    secondView.isVisible = false
    ...
}
```

### fun <V : View> View.getViewById(@IdRes id: Int): V 

```kotlin

private lateinit var container: View
private lateinit var recyclerView: RecyclerView

override fun onCreate(savedInstanceState: Bundle) {
    ...
    recyclerView = container.getViewById(R.id.recycler)
    ...
}
```

### fun View.setAllPadding(padding: Int) 

```kotlin
private lateinit var container: View
private lateinit var recyclerView: RecyclerView

override fun onCreate(savedInstanceState: Bundle) {
    ...
    container.setOptionalPadding(top = 16, bottom = 16)
    recyclerView.setOptionalPadding(left = 32, right = 32)
    ...
}
```

### fun View.setOptionalPadding( ... )

```kotlin
private lateinit var container: View

override fun onCreate(savedInstanceState: Bundle) {
    ...
    container.setAllPadding(32)
    ...
}
```

### inline fun <T : View> T.postLet(crossinline block: (T) -> Unit)

### inline fun <T : View> T.postDelayedLet(delay: Long, crossinline block: (T) -> Unit) 

### inline fun <T : View> T.postApply(crossinline block: T.() -> Unit) 

### inline fun <T : View> T.postDelayedApply(delay: Long, crossinline block: T.() -> Unit)