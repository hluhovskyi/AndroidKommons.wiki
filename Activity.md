### val Activity.rootView: View
Returns root view of Activity

```kotlin

override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    setContentView(R.layout.activity_main)
        
    rootView.setBackgroundColor(R.color.light_grey)
}
```
### fun <V : View> Activity.getViewById(@IdRes id: Int): V
Finds and casts a view that was identified by the _id_ attribute
```kotlin
val refreshLayout: SwipeRefreshLayout
val recyclerView: RecyclerView
    
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    setContentView(R.layout.activity_main)
        
    refreshLayout = getViewById(R.id.refresh_layout)
    recyclerView = getViewById(R.id.recycler_view)
}
```

### inline fun <reified T : Activity> Activity.startActivityForResult( ... )

```kotlin
startActivityForResult<VideoActivity>(requestCode = VIDEO_ACTIVITY_REQUEST_CODE,
                                      flags = Intent.FLAG_ACTIVITY_CLEAR_TOP,
                                      action = VIDEO_ACTIVITY_ACTION_PICK) {

    putExtra(VIDEO_ACTIVITY_LENGTH, preferedLength)
    putExtra(VIDEO_ACTIVITY_FORMAT, preferedFormat)
}
```

### fun Activity.showSoftInput(editText: EditText)

```kotlin
private lateinit var showKeyboard: View
private lateinit var messageInput: EditText

override fun onCreate(savedInstanceState: Bundle?) {
    ...
    showKeyboard.setOnClickListener { 
        showSoftInput(messageInput)
    }
    ...
}
```

### fun Activity.hideSoftInput() 

```kotlin
private lateinit var hideKeyboard: View

override fun onCreate(savedInstanceState: Bundle?) {
    ...
    hideKeyboard.setOnClickListener { 
        hideSoftInput()
    }
    ...
}
```

### fun Activity.toggleSoftInput() 

```kotlin
private lateinit var toggleKeyboard: View

override fun onCreate(savedInstanceState: Bundle?) {
    ...
    toggleKeyboard.setOnClickListener { 
        toggleSoftInput()
    }
    ...
}
```

### fun Activity.setSoftInputMode( ... ) 

```kotlin
override fun onResume() {
    super.onResume()
    setSoftInputMode(adjustment = SoftInputAdjustment.SOFT_INPUT_ADJUST_RESIZE, 
                     visibility = SoftInputVisibility.SOFT_INPUT_STATE_ALWAYS_VISIBLE)
}
    
override fun onPause() {
    super.onPause()
    setSoftInputMode(adjustment = SoftInputAdjustment.SOFT_INPUT_ADJUST_PAN,
                     visibility = SoftInputVisibility.SOFT_INPUT_STATE_UNSPECIFIED)
}
```
